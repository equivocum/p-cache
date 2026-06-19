# 00. Protocol Overview

> **Privacy Cash (ZK Cash)** — A Solana privacy protocol enabling shielded SOL and SPL token transactions using zero-knowledge Groth16 proofs.

---

## Table of Contents

- [What Privacy Cash Does](#what-privacy-cash-does)
- [How It Works](#how-it-works)
- [Key Concepts](#key-concepts)
- [Architecture Diagram Reference](#architecture-diagram-reference)
- [Technology Stack](#technology-stack)
- [Protocol Participants](#protocol-participants)

---

## What Privacy Cash Does

Privacy Cash is a Tornado Cash Nova-inspired privacy protocol for Solana. It allows users to:

1. **Shield** (Deposit): Convert transparent SOL/SPL tokens into private commitments (UTXOs)
2. **Transact**: Privately transfer value using zero-knowledge proofs without revealing the source
3. **Unshield** (Withdraw): Convert commitments back to transparent SOL/SPL tokens at a different address

### Privacy Guarantee

- **Sender privacy**: The deposit address is not linked to the withdrawal address
- **Amount privacy**: Transaction amounts are hidden inside zero-knowledge proofs
- **Linkability**: Only the owner of a commitment can spend it (via nullifier)

---

## How It Works

### High-Level Flow

```
User deposits SOL/tokens
        ↓
Creates UTXO commitment (Poseidon hash)
        ↓
Generates Groth16 proof (off-chain)
        ↓
Submits proof to Solana program
        ↓
Program verifies proof + nullifier checks
        ↓
Appends commitment to Merkle tree
        ↓
User withdraws to different address
```

### Key Steps

#### 1. Deposit (Shield)

```
Input: 2 empty UTXOs (zeros)
Output: 2 new UTXOs with amounts

Commitment = Poseidon(amount, pubKey, blinding, mintAddress)
```

- User creates a stealth keypair (Poseidon-based)
- Creates output commitments with desired amounts
- Generates ZK proof that:
  - Input commitments are valid Merkle leaves
  - Input nullifiers are correctly derived
  - Output commitments are correctly computed
  - Balance is preserved (sumInputs + publicAmount = sumOutputs)

#### 2. Withdrawal (Unshield)

```
Input: 2 UTXOs from Merkle tree
Output: 1 UTXO with remainder

Nullifier = Poseidon(commitment, pathIndex, signature)
```

- User provides Merkle proof for input commitments
- ZK proof demonstrates knowledge of private inputs
- Nullifiers are marked as spent (prevents double-spend)
- Funds transferred to recipient address

---

## Key Concepts

### UTXO Model

Unlike account-based models (like ETH), Privacy Cash uses UTXOs:

| Concept | Description |
|---------|-------------|
| **UTXO** | Unspent transaction output — a commitment to an amount |
| **Commitment** | Poseidon hash that locks value |
| **Nullifier** | Unique identifier to prevent double-spending |
| **Merkle Tree** | Sparse Merkle tree storing all commitments |

### Nullifier Mechanism

```
Nullifier = Poseidon(commitment, pathIndex, signature)
```

- Created during withdrawal
- Prevents spending the same commitment twice
- Stored on-chain as PDA accounts
- 4-PDA cross-check prevents nullifier swapping attacks

### Merkle Tree

- **Height**: 26 (supports ~67M transactions)
- **Hash Function**: Poseidon (BN254)
- **Root History**: Last 100 roots for rollback protection
- **Type**: Sparse Merkle Tree

---

## Architecture Diagram Reference

For visual architecture diagrams, refer to:

- **Full Architecture**: `ARCHITECTURE.md` - Contains 15 sections with Mermaid diagrams

### Key Diagrams

| Section | Diagram | Description |
|---------|---------|-------------|
| 1 | System Overview | Three-layer architecture (Client, Circuit, On-Chain) |
| 2 | On-Chain Account Structure | All PDA accounts, seeds, and fields |
| 3 | Deposit Flow (SOL) | Complete deposit sequence |
| 4 | Withdrawal Flow (SOL) | Complete withdrawal sequence |
| 5 | SPL Token Flow | SPL deposit/withdrawal differences |
| 6 | Nullifier Mechanism | 4-PDA anti-swap pattern |
| 7 | ZK Circuit Architecture | Circuit inputs and constraints |
| 8 | Instruction Overview | All 7 instructions |
| 9 | Pinocchio-Ready Account Tables | Exact account ordering for porting |
| 10 | Cryptographic Primitives | Poseidon, Groth16, BN254 |
| 11 | Fee Model | Fee calculation and validation |
| 12 | Allowed SPL Tokens | Mainnet/devnet token lists |
| 13 | CPI Call Details | All cross-program invocations |
| 14 | Borsh Serialization Layouts | Byte-level data structures |

---

## Technology Stack

### Cryptographic Primitives

| Primitive | Algorithm | Usage |
|-----------|-----------|-------|
| Hashing | Poseidon (BN254) | Commitment, nullifier, signature, Merkle node |
| ZK Proofs | Groth16 (BN254) | Off-chain proving, on-chain verification |
| ExtData Hash | SHA-256 (Solana native) | Binding constraint |
| Public Amount | BN254 field arithmetic | Balance invariant check |
| Key Generation | Poseidon(privKey) = pubKey | NOT Ed25519; circuit-compatible |

### On-Chain Components

| Component | Purpose |
|-----------|---------|
| Anchor Program | Core program logic and account validation |
| Merkle Tree | Sparse Merkle tree for commitment storage |
| Groth16 Verifier | BN254 pairing-based proof verification |
| Nullifier Accounts | Double-spend prevention |

### Off-Client Components

| Component | Purpose |
|-----------|---------|
| UTXO Module | Create and manage UTXOs |
| Keypair Module | Generate stealth keypairs |
| Merkle Tree Client | Mirror on-chain tree |
| Prover Module | Generate Groth16 proofs |

---

## Protocol Participants

### Users

- **Depositors**: Convert transparent tokens to private commitments
- **Withdrawers**: Convert commitments back to transparent tokens
- **Relayers**: Can submit transactions on behalf of users (optional)

### Admin

- **Authority**: Can initialize trees, update config, set deposit limits
- **Admin Key**: Feature-flag dependent (None for localnet, multisig for mainnet)

### Smart Contracts

- **System Program**: SOL transfers
- **Token Program**: SPL token transfers
- **ATA Program**: Associated token account creation

---

## Next Steps

For detailed information, see:

- **[01_ACCOUNTS.md](01_ACCOUNTS.md)** - All account structures and PDA seeds
- **[02_INSTRUCTIONS.md](02_INSTRUCTIONS.md)** - Complete instruction reference
- **[03_SECURITY.md](03_SECURITY.md)** - Security model and mechanisms
- **[04_ZK_CIRCUIT.md](04_ZK_CIRCUIT.md)** - ZK circuit integration details
