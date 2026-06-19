# 08. Endianness Reference

> Complete reference for endianness conversions in Privacy Cash.

---

## Table of Contents

- [Endianness Overview](#endianness-overview)
- [Critical Conversion Points](#critical-conversion-points)
- [change_endianness Function](#change_endianness-function)
- [Proof A Endianness Pattern](#proof-a-endianness-pattern)
- [ExtData Hash Endianness](#extdata-hash-endianness)
- [Public Amount Endianness](#public-amount-endianness)
- [BN254 Field Element Format](#bn254-field-element-format)

---

## Endianness Overview

### Why Endianness Matters

Privacy Cash uses **BN254 curve** for ZK proofs, which has specific endianness requirements:

- **BN254 field elements**: Little-endian (LE) in memory
- **Proof components**: Big-endian (BE) in circuit outputs
- **Solana hashing**: Native byte order (LE)
- **Borsh serialization**: Little-endian (LE)

### Format Summary

| Component | Format | Source |
|-----------|--------|--------|
| BN254 field elements | LE | ark-bn254 library |
| Proof A, B, C | BE | Circuit output |
| Public inputs (root, etc.) | BE | Circuit output |
| ExtData hash (calculated) | LE | Solana SHA-256 |
| ExtData hash (proof) | BE | Circuit output |
| Borsh serialization | LE | Anchor default |

---

## Critical Conversion Points

### Conversion Table

| Operation | Input Format | Output Format | Code Location |
|-----------|--------------|---------------|---------------|
| ext_data_hash comparison | Calculated: **LE** | Proof: **BE** | `lib.rs:238` |
| public_amount comparison | Calculated: field element | Proof: **BE** bytes | `utils.rs:125` |
| proof_a G1 point | Deserialized from **LE** | Negated, swap to BE | `utils.rs:226-254` |
| Groth16 public inputs | All **BE** 32-byte arrays | Directly passed to pairing | `utils.rs:217-223` |

---

## change_endianness Function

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

### Purpose

Reverses each 32-byte chunk for BN254 library compatibility.

### Example

```
Input:  [01, 02, 03, 04, ..., 20] (32 bytes, LE)
Output: [20, 19, 18, ..., 04, 03, 02, 01] (32 bytes, BE)
```

### Usage

- Used in `verify_proof()` on proof_a and proof_a.neg()
- Converts between the proof's BE format and the ark-bn254 library's LE format

---

## Proof A Endianness Pattern

**Source Code**: `utils.rs:226-254`

```rust
// Step 1: Change endianness (BE → LE) for ark-bn254 deserialization
let g1_point = match G1::deserialize_with_mode(
    &*[&change_endianness(&proof.proof_a[0..64]), &[0u8][..]].concat(),
    Compress::No,
    Validate::Yes,
) {
    Ok(point) => point,
    Err(_) => return false,
};

// Step 2: Negate the G1 point
let mut proof_a_neg = [0u8; 65];
if g1_point
    .neg()
    .x
    .serialize_with_mode(&mut proof_a_neg[..32], Compress::No)
    .is_err() {
    return false;
}
if g1_point
    .neg()
    .y
    .serialize_with_mode(&mut proof_a_neg[32..], Compress::No)
    .is_err() {
    return false;
}

// Step 3: Change endianness back (LE → BE) for Groth16 verifier
let proof_a: [u8; 64] = match change_endianness(&proof_a_neg[..64]).try_into() {
    Ok(array) => array,
    Err(_) => return false,
};
```

### Pattern Explanation

1. **Deserialize**: Convert proof_a from BE to LE for ark-bn254 library
2. **Negate**: Compute -proof_a (required for Groth16 verification)
3. **Serialize**: Convert back to BE for the Groth16 verifier

### Why Negation is Needed

Groth16 verification requires:
```
e(-proof_a, proof_b) * e(prepared_inputs, vk_gamme) * e(proof_c, vk_delta) * e(vk_alpha, vk_beta) = 1
```

The negation is handled by converting proof_a to its additive inverse.

---

## ExtData Hash Endianness

### Calculation (LE)

**Source Code**: `utils.rs:296-311`

```rust
let calculated_ext_data_hash = hash(&serialized_ext_data).to_bytes();  // SHA-256
```

Solana's `hash()` returns bytes in native format (LE).

### Comparison (LE vs BE)

**Source Code**: `lib.rs:237-240`

```rust
require!(
    Fr::from_le_bytes_mod_order(&calculated_ext_data_hash) == 
    Fr::from_be_bytes_mod_order(&proof.ext_data_hash),
    ErrorCode::ExtDataHashMismatch
);
```

### Conversion Explanation

- **calculated_ext_data_hash**: 32 bytes from SHA-256 (native LE)
- **Fr::from_le_bytes_mod_order**: Interprets as little-endian
- **proof.ext_data_hash**: From Groth16 proof (typically BE in wallet)
- **Fr::from_be_bytes_mod_order**: Interprets as big-endian

### Why Different Formats

- Solana hashing produces LE bytes
- Circuit outputs BE bytes
- BN254 field elements are internally LE
- Comparison must normalize to Fr representation

---

## Public Amount Endianness

**Source Code**: `utils.rs:125`

```rust
let provided_amount = Fr::from_be_bytes_mod_order(&public_amount_bytes);
```

### Format

- **public_amount_bytes**: 32-byte big-endian from circuit
- **Fr::from_be_bytes_mod_order**: Converts to BN254 field element
- **result_public_amount**: Internal Fr representation (LE)

### Calculation

```rust
// Deposit: public_amount = ext_amount - fee
let result_public_amount = ext_amount_fr - fee_fr;

// Withdrawal: public_amount = -(abs(ext_amount) + fee)
let result_public_amount = -(ext_amount_fr + fee_fr);
```

---

## BN254 Field Element Format

### Field Size

```
FIELD_SIZE = 21888242871839275222246405745257275088548364400416034343698204418657580849561
```

**What it is**: The order of the BN254 scalar field — the maximum value representable in the finite field used for Groth16 proofs.

**Why it matters**:
- ZK circuits (Circom) enforce all intermediate values stay below this prime
- If a value exceeds it, the proof is invalid
- Nullifiers, commitments, and amounts must fit within this field to prevent overflow attacks

**Where it's used**:
- `groth16.rs:85` — Validates public inputs < FIELD_SIZE before pairing check
- `lib.rs:928-931` — Error messages reference `2^248` (a conservative bound well below FIELD_SIZE)

**Note**: The error messages in `lib.rs` use `2^248` as a user-friendly approximation — the actual hard limit is FIELD_SIZE.

### Internal Representation

- BN254 field elements are stored in **little-endian** format
- `ark-bn254` library uses LE internally
- All arithmetic is performed on LE representations

### Conversion Functions

| Function | Input | Output | Use Case |
|----------|-------|--------|----------|
| `Fr::from_le_bytes_mod_order` | LE bytes | Fr element | ExtData hash comparison |
| `Fr::from_be_bytes_mod_order` | BE bytes | Fr element | Public amount, proof inputs |
| `Fr::from(u64)` | u64 | Fr element | Fee, amount calculations |

---

## Architecture Diagram Reference

For visual diagrams of endianness conversions, see:

**ARCHITECTURE.md → Section 10: Cryptographic Primitives Summary**

This section contains:
- Mermaid diagram showing field arithmetic
- Endianness conversion details
- BN254 field size and operations

### Key Diagrams

1. **Field Arithmetic**: Shows LE/BE conversion points
2. **Groth16 Verification**: Shows proof component formats
3. **Key Generation**: Shows Poseidon-based keypair format

---

## Next Steps

- **[04_ZK_CIRCUIT.md](04_ZK_CIRCUIT.md)** - Understand ZK proof verification
- **[03_SECURITY.md](03_SECURITY.md)** - Learn about fee validation
