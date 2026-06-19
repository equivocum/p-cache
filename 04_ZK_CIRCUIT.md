# 04. ZK Circuit Integration

> Complete reference for Groth16 verification, BN254 field arithmetic, and endianness conversions.

---

## Table of Contents

- [ZK Circuit Overview](#zk-circuit-overview)
- [Groth16 Verification](#groth16-verification)
- [BN254 Field Arithmetic](#bn254-field-arithmetic)
- [Endianness Conversions](#endianness-conversions)
- [ExtData Hash Calculation](#extdata-hash-calculation)
- [Public Inputs Mapping](#public-inputs-mapping)
- [Verification Key Structure](#verification-key-structure)
- [Architecture Diagram Reference](#architecture-diagram-reference)

---

## ZK Circuit Overview

### Circuit Structure

The protocol uses **Groth16** zero-knowledge proofs with **BN254** curve.

**Circuit Files**:
- `circuits/transaction2.circom` - Entry point: `Transaction(26, 2, 2)`
- `circuits/transaction.circom` - Main transaction template
- `circuits/merkleProof.circom` - 26-level Poseidon SMT proof
- `circuits/keypair.circom` - Poseidon-based keypair + signature

### Circuit Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| Height | 26 | Merkle tree height (~67M leaves) |
| nIns | 2 | Number of inputs |
| nOuts | 2 | Number of outputs |
| Public Inputs | 7 | Root, publicAmount, extDataHash, nullifiers[2], commitments[2] |

---

## Groth16 Verification

### Verification Key Structure

**Source Code**: `groth16.rs:36-43`

```rust
pub struct Groth16Verifyingkey<'a> {
    pub nr_pubinputs: usize,           // 7
    pub vk_alpha_g1: [u8; 64],         // G1 point
    pub vk_beta_g2: [u8; 128],         // G2 point
    pub vk_gamme_g2: [u8; 128],        // G2 point (note: typo in source)
    pub vk_delta_g2: [u8; 128],        // G2 point
    pub vk_ic: &'a [[u8; 64]],         // Input coefficients (8 elements)
}
```

### Verifier Structure

**Source Code**: `groth16.rs:46-53`

```rust
pub struct Groth16Verifier<'a, const NR_INPUTS: usize> {
    proof_a: &'a [u8; 64],
    proof_b: &'a [u8; 128],
    proof_c: &'a [u8; 64],
    public_inputs: &'a [[u8; 32]; NR_INPUTS],
    prepared_public_inputs: [u8; 64],
    verifyingkey: &'a Groth16Verifyingkey<'a>,
}
```

### Verification Steps

**Step 1: Prepare Inputs** (`groth16.rs:89-110`)

```rust
pub fn prepare_inputs<const CHECK: bool>(&mut self) -> Result<(), Groth16Error> {
    let mut prepared_public_inputs = self.verifyingkey.vk_ic[0];  // Constant term

    for (i, input) in self.public_inputs.iter().enumerate() {
        // Validate input < field size (if CHECK=true)
        if CHECK && !is_less_than_bn254_field_size_be(input) {
            return Err(Groth16Error::PublicInputGreaterThanFieldSize);
        }
        
        // Scalar multiplication: vk_ic[i+1] * input
        let mul_res = alt_bn128_multiplication(
            &[&self.verifyingkey.vk_ic[i + 1][..], &input[..]].concat(),
        )?;
        
        // Point addition: accumulated + mul_res
        prepared_public_inputs = alt_bn128_addition(
            &[&mul_res[..], &prepared_public_inputs[..]].concat()
        )?;
    }

    self.prepared_public_inputs = prepared_public_inputs;
    Ok(())
}
```

**Step 2: Pairing Check** (`groth16.rs:124-146`)

```rust
fn verify_common<const CHECK: bool>(&mut self) -> Result<bool, Groth16Error> {
    self.prepare_inputs::<CHECK>()?;

    // Construct pairing input
    let pairing_input = [
        self.proof_a.as_slice(),
        self.proof_b.as_slice(),
        self.prepared_public_inputs.as_slice(),
        self.verifyingkey.vk_gamme_g2.as_slice(),
        self.proof_c.as_slice(),
        self.verifyingkey.vk_delta_g2.as_slice(),
        self.verifyingkey.vk_alpha_g1.as_slice(),
        self.verifyingkey.vk_beta_g2.as_slice(),
    ].concat();

    // Execute pairing check
    let pairing_res = alt_bn128_pairing(pairing_input.as_slice())?;

    // Check result byte 31 equals 1
    if pairing_res[31] != 1 {
        return Err(Groth16Error::ProofVerificationFailed);
    }
    Ok(true)
}
```

---

## BN254 Field Arithmetic

### Field Size

```
FIELD_SIZE = 218882428718392752222464057452572750885483644004160343436982044186575808495617
```

### Public Amount Calculation

**Source Code**: `utils.rs:92-128`

```rust
pub fn check_public_amount(ext_amount: i64, fee: u64, public_amount_bytes: [u8; 32]) -> bool {
    if ext_amount == i64::MIN {
        return false;  // Cannot negate i64::MIN
    }

    let fee_fr = Fr::from(fee);
    let ext_amount_fr = if ext_amount >= 0 {
        Fr::from(ext_amount as u64)
    } else {
        let abs_ext_amount = match ext_amount.checked_neg() {
            Some(val) => val,
            None => return false,
        };
        Fr::from(abs_ext_amount as u64)
    };

    // return false if the deposit amount is barely enough to cover the fee
    if ext_amount >= 0 && ext_amount_fr <= fee_fr {
        return false;
    }

    // Deposit: public_amount = ext_amount - fee
    // Withdrawal: public_amount = -(abs(ext_amount) + fee)
    let result_public_amount = if ext_amount >= 0 {
        ext_amount_fr - fee_fr
    } else {
        -(ext_amount_fr + fee_fr)
    };

    let provided_amount = Fr::from_be_bytes_mod_order(&public_amount_bytes);
    result_public_amount == provided_amount
}
```

### Field Element Representations

| Operation | Representation | Example |
|-----------|----------------|---------|
| Deposit positive | `Fr::from(ext_amount) - Fr::from(fee)` | 1000 - 2 = 998 |
| Withdrawal negative | `-(Fr::from(abs(ext_amount)) + Fr::from(fee))` | -(1000 + 5) = FIELD_SIZE - 1005 |

---

## Endianness Conversions

### Critical Conversion Points

| Operation | Input Format | Output Format | Code Location |
|-----------|--------------|---------------|---------------|
| ext_data_hash comparison | Calculated: **LE** | Proof: **BE** | `lib.rs:238` |
| public_amount comparison | Calculated: field element | Proof: **BE** bytes | `utils.rs:125` |
| proof_a G1 point | Deserialized from **LE** | Negated, swap to BE | `utils.rs:226-254` |
| Groth16 public inputs | All **BE** 32-byte arrays | Directly passed to pairing | `utils.rs:217-223` |

### change_endianness Function

**Source Code**: `utils.rs:313-321`

```rust
pub fn change_endianness(bytes: &[u8]) -> Vec<u8> {
    let mut vec = Vec::new();
    for b in bytes.chunks(32) {
        for byte in b.iter().rev() {
            vec.push(*byte);
        }
    }
    vec
}
```

**Purpose**: Reverses each 32-byte chunk for BN254 library compatibility.

### Proof A Endianness Pattern

```rust
// utils.rs:226-254
// Step 1: Change endianness (BE → LE) for ark-bn254 deserialization
let g1_point = G1::deserialize_with_mode(
    &*[&change_endianness(&proof.proof_a[0..64]), &[0u8][..]].concat(),
    Compress::No,
    Validate::Yes,
)?;

// Step 2: Negate
let mut proof_a_neg = [0u8; 65];
g1_point.neg().x.serialize_with_mode(&mut proof_a_neg[..32], Compress::No)?;
g1_point.neg().y.serialize_with_mode(&mut proof_a_neg[32..], Compress::No)?;

// Step 3: Change endianness back (LE → BE) for Groth16 verifier
let proof_a: [u8; 64] = change_endianness(&proof_a_neg[..64]).try_into()?;
```

---

## ExtData Hash Calculation

### CompleteExtData Structure

**Source Code**: `utils.rs:286-294`

```rust
#[derive(AnchorSerialize)]
struct CompleteExtData {
    pub recipient: Pubkey,         // 32 bytes
    pub ext_amount: i64,           // 8 bytes
    pub encrypted_output1: Vec<u8>, // 4+N bytes
    pub encrypted_output2: Vec<u8>, // 4+M bytes
    pub fee: u64,                  // 8 bytes
    pub fee_recipient: Pubkey,     // 32 bytes
    pub mint_address: Pubkey,      // 32 bytes
}
```

### Borsh Serialization Layout

```
[recipient: 32 bytes]
[ext_amount: 8 bytes, little-endian]
[encrypted_output1_len: 4 bytes, little-endian u32]
[encrypted_output1_data: encrypted_output1_len bytes]
[encrypted_output2_len: 4 bytes, little-endian u32]
[encrypted_output2_data: encrypted_output2_len bytes]
[fee: 8 bytes, little-endian]
[fee_recipient: 32 bytes]
[mint_address: 32 bytes]
```

### Hash Calculation

**Source Code**: `utils.rs:296-311`

```rust
let complete_ext_data = CompleteExtData {
    recipient,
    ext_amount,
    encrypted_output1: encrypted_output1.to_vec(),
    encrypted_output2: encrypted_output2.to_vec(),
    fee,
    fee_recipient,
    mint_address
};

let mut serialized_ext_data = Vec::new();
complete_ext_data.serialize(&mut serialized_ext_data)?;
let calculated_ext_data_hash = hash(&serialized_ext_data).to_bytes();  // SHA-256

Ok(calculated_ext_data_hash)
```

### Comparison Logic

```rust
// lib.rs:237-240
require!(
    Fr::from_le_bytes_mod_order(&calculated_ext_data_hash) == 
    Fr::from_be_bytes_mod_order(&proof.ext_data_hash),
    ErrorCode::ExtDataHashMismatch
);
```

**Critical**: Calculated hash uses LE, proof hash uses BE.

---

## Public Inputs Mapping

### 7 Public Inputs

**Source Code**: `utils.rs:215-223`

```rust
let mut public_inputs_vec: [[u8; 32]; 7] = [[0u8; 32]; 7];

public_inputs_vec[0] = proof.root;                   // Merkle root
public_inputs_vec[1] = proof.public_amount;          // ext_amount - fee
public_inputs_vec[2] = proof.ext_data_hash;         // SHA-256 of ExtData
public_inputs_vec[3] = proof.input_nullifiers[0];    // First spent nullifier
public_inputs_vec[4] = proof.input_nullifiers[1];    // Second spent nullifier
public_inputs_vec[5] = proof.output_commitments[0];  // First output note
public_inputs_vec[6] = proof.output_commitments[1];  // Second output note
```

### Input Validation

| Input | Validation | Error |
|-------|------------|-------|
| root | Must be in last 100 roots | `UnknownRoot` |
| public_amount | Must match ext_amount - fee | `InvalidPublicAmountData` |
| ext_data_hash | Must match SHA-256 of ExtData | `ExtDataHashMismatch` |
| nullifiers | Must be valid Poseidon hashes | (circuit constraint) |
| commitments | Must be valid Poseidon hashes | (circuit constraint) |

---

## Verification Key Structure

### Hardcoded Verification Key

**Source Code**: `utils.rs:16-78`

The verification key is hardcoded in the program:
- `vk_alpha_g1`: 64 bytes (G1 point)
- `vk_beta_g2`: 128 bytes (G2 point)
- `vk_gamme_g2`: 128 bytes (G2 point)
- `vk_delta_g2`: 128 bytes (G2 point)
- `vk_ic`: 8 × 64 bytes (G1 points for public inputs)

### VK IC Array

```
vk_ic[0] = Constant term
vk_ic[1] = Coefficient for root
vk_ic[2] = Coefficient for public_amount
vk_ic[3] = Coefficient for ext_data_hash
vk_ic[4] = Coefficient for input_nullifiers[0]
vk_ic[5] = Coefficient for input_nullifiers[1]
vk_ic[6] = Coefficient for output_commitments[0]
vk_ic[7] = Coefficient for output_commitments[1]
```

---

## Architecture Diagram Reference

For visual diagrams of ZK circuit architecture, see:

**ARCHITECTURE.md → Section 7: ZK Circuit Architecture**

This section contains:
- Mermaid diagram showing circuit inputs and constraints
- Input processing flow
- Output processing flow
- Global constraints (balance invariant, no duplicate nullifiers)

### Key Diagrams

1. **Public Inputs**: 7 inputs mapped to circuit
2. **Private Inputs**: InAmount, InPrivateKey, InBlinding, etc.
3. **Input Processing**: Keypair, Commitment, Signature, Nullifier derivation
4. **Output Processing**: Commitment derivation
5. **Global Constraints**: Balance invariant, no duplicate nullifiers

---

## Next Steps

- **[08_ENDIANNES.md](08_ENDIANNES.md)** - Detailed endianness reference
- **[05_MERKLE_TREE.md](05_MERKLE_TREE.md)** - Merkle tree implementation
