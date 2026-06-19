# 01. Account Structures

> Complete reference for all on-chain account structures, PDA seeds, sizes, and ownership rules.

---

## Table of Contents

- [Account Overview](#account-overview)
- [MerkleTreeAccount](#merkletreeaccount)
- [TreeTokenAccount](#treetokenaccount)
- [GlobalConfig](#globalconfig)
- [NullifierAccount](#nullifieraccount)
- [Tree ATA (Associated Token Account)](#tree-ata-associated-token-account)
- [PDA Seeds Reference](#pda-seeds-reference)
- [Account Sizes Reference](#account-sizes-reference)
- [Ownership Rules](#ownership-rules)
- [Architecture Diagram Reference](#architecture-diagram-reference)

---

## Account Overview

Privacy Cash uses 5 main account types:

| Account | Purpose | Owner | Size |
|---------|---------|-------|------|
| `MerkleTreeAccount` | Sparse Merkle tree state | Program | 4,136 bytes |
| `TreeTokenAccount` | SOL pool vault | Program | 41 bytes |
| `GlobalConfig` | Protocol configuration | Program | 47 bytes |
| `NullifierAccount` | Double-spend prevention | Program | 9 bytes |
| Tree ATA | SPL token pool vault | Token Program | 165 bytes |

---

## MerkleTreeAccount

**Purpose**: Stores the sparse Merkle tree state for commitment storage.

**Source Code**: `lib.rs:896-910`

```rust
#[account(zero_copy)]
pub struct MerkleTreeAccount {
    pub authority: Pubkey,                    // 32 bytes
    pub next_index: u64,                      // 8 bytes
    pub subtrees: [[u8; 32]; 26],            // 832 bytes
    pub root: [u8; 32],                       // 32 bytes
    pub root_history: [[u8; 32]; 100],        // 3,200 bytes
    pub root_index: u64,                      // 8 bytes
    pub max_deposit_amount: u64,              // 8 bytes
    pub height: u8,                           // 1 byte
    pub root_history_size: u8,                // 1 byte
    pub bump: u8,                             // 1 byte
    pub _padding: [u8; 5],                    // 5 bytes (alignment)
}
```

### Field Breakdown

| Field | Type | Size | Description |
|-------|------|------|-------------|
| `authority` | `Pubkey` | 32 bytes | Admin who created the tree |
| `next_index` | `u64` | 8 bytes | Next leaf index to append |
| `subtrees` | `[[u8; 32]; 26]` | 832 bytes | Sparse Merkle subtrees (height=26) |
| `root` | `[u8; 32]` | 32 bytes | Current Merkle root |
| `root_history` | `[[u8; 32]; 100]` | 3,200 bytes | Last 100 roots (circular buffer) |
| `root_index` | `u64` | 8 bytes | Current index in root_history |
| `max_deposit_amount` | `u64` | 8 bytes | Per-transaction deposit cap |
| `height` | `u8` | 1 byte | Tree height (always 26) |
| `root_history_size` | `u8` | 1 byte | Root history size (always 100) |
| `bump` | `u8` | 1 byte | PDA bump seed |
| `_padding` | `[u8; 5]` | 5 bytes | Alignment for zero_copy |

### Size Calculation

```
Data: 32 + 8 + 832 + 32 + 3,200 + 8 + 8 + 1 + 1 + 1 + 5 = 4,128 bytes
Discriminator: 8 bytes
Total: 4,136 bytes
```

### PDA Seeds

- **SOL Tree**: `["merkle_tree"]`
- **SPL Tree**: `["merkle_tree", mint.key().as_ref()]`

### Ownership

- **Owner**: Program (Anchor program ID)
- **Authority**: The admin who initialized the tree
- **Access**: Can be mutated by instructions with `has_one = authority`

### Zero-Copy Constraints

This account uses `#[account(zero_copy)]` which requires:
- `#[repr(C)]` layout
- Exact field ordering as defined
- 5-byte padding at end for alignment
- Fields must be read via `load_init()` or `load_mut()`

### Initialization Values

| Field | Default | Source |
|-------|---------|--------|
| `next_index` | 0 | `lib.rs:75` |
| `root_index` | 0 | `lib.rs:76` |
| `bump` | PDA bump | `lib.rs:77` |
| `max_deposit_amount` | 1,000,000,000,000 (1000 SOL) | `lib.rs:78` |
| `height` | 26 | `lib.rs:79` |
| `root_history_size` | 100 | `lib.rs:80` |

---

## TreeTokenAccount

**Purpose**: SOL pool vault that holds deposited SOL.

**Source Code**: `lib.rs:874-878`

```rust
#[account]
pub struct TreeTokenAccount {
    pub authority: Pubkey,    // 32 bytes
    pub bump: u8,             // 1 byte
}
```

### Field Breakdown

| Field | Type | Size | Description |
|-------|------|------|-------------|
| `authority` | `Pubkey` | 32 bytes | Program authority (usually matches global_config) |
| `bump` | `u8` | 1 byte | PDA bump seed |

### Size Calculation

```
Data: 32 + 1 = 33 bytes
Discriminator: 8 bytes
Total: 41 bytes
```

### PDA Seeds

- **Seeds**: `["tree_token"]`
- **Bump**: Stored in account for verification

### Ownership

- **Owner**: Program
- **Authority**: Set during initialization (typically the admin)

### SOL Transfers

This account receives SOL during deposits and sends SOL during withdrawals.

---

## GlobalConfig

**Purpose**: Protocol configuration and PDA signer for SPL token transfers.

**Source Code**: `lib.rs:880-887`

```rust
#[account]
pub struct GlobalConfig {
    pub authority: Pubkey,              // 32 bytes
    pub deposit_fee_rate: u16,          // 2 bytes
    pub withdrawal_fee_rate: u16,       // 2 bytes
    pub fee_error_margin: u16,          // 2 bytes
    pub bump: u8,                       // 1 byte
}
```

### Field Breakdown

| Field | Type | Size | Description |
|-------|------|------|-------------|
| `authority` | `Pubkey` | 32 bytes | Admin who can update config |
| `deposit_fee_rate` | `u16` | 2 bytes | Basis points (0-10000), default: 0 |
| `withdrawal_fee_rate` | `u16` | 2 bytes | Basis points (0-10000), default: 25 |
| `fee_error_margin` | `u16` | 2 bytes | Basis points (0-10000), default: 500 |
| `bump` | `u8` | 1 byte | PDA bump seed |

### Size Calculation

```
Data: 32 + 2 + 2 + 2 + 1 = 39 bytes
Discriminator: 8 bytes
Total: 47 bytes
```

### PDA Seeds

- **Seeds**: `["global_config"]`
- **Bump**: Stored in account

### PDA Signer Role

This PDA signs SPL token transfers for:
- **Withdrawals**: tree_ata → recipient_token_account
- **Fee collection**: tree_ata → fee_recipient_ata

```rust
// PDA signer seeds for token transfers
let bump = &[ctx.accounts.global_config.bump];
let seeds: &[&[u8]] = &[b"global_config", bump];
```

### Fee Rate Defaults

| Parameter | Default | Basis Points | Percentage |
|-----------|---------|--------------|------------|
| `deposit_fee_rate` | 0 | 0 | 0% |
| `withdrawal_fee_rate` | 25 | 25 | 0.25% |
| `fee_error_margin` | 500 | 500 | 5% |

### Ownership

- **Owner**: Program
- **Authority**: Admin who initialized config

---

## NullifierAccount

**Purpose**: Marks a UTXO as spent (double-spend prevention).

**Source Code**: `lib.rs:889-894`

```rust
#[account]
pub struct NullifierAccount {
    pub bump: u8,    // 1 byte
}
```

### Field Breakdown

| Field | Type | Size | Description |
|-------|------|------|-------------|
| `bump` | `u8` | 1 byte | PDA bump seed |

### Size Calculation

```
Data: 1 byte
Discriminator: 8 bytes
Total: 9 bytes
```

### PDA Seeds

- **Input 0**: `["nullifier0", proof.input_nullifiers[0]]`
- **Input 1**: `["nullifier1", proof.input_nullifiers[1]]`

### Ownership

- **Owner**: Program
- **Creation**: Via `init` constraint (fails if exists)

### Security Mechanism

The **existence** of this account marks the nullifier as spent. No other data is needed.

```rust
// nullifier0 is created via init - fails if already exists
#[account(
    init,
    payer = signer,
    space = 8 + std::mem::size_of::<NullifierAccount>(),
    seeds = [b"nullifier0", proof.input_nullifiers[0].as_ref()],
    bump
)]
pub nullifier0: Account<'info, NullifierAccount>,
```

---

## Tree ATA (Associated Token Account)

**Purpose**: SPL token pool vault that holds deposited tokens.

**Not a custom account** — uses standard SPL Token Account.

### ATA Derivation

- **Authority**: `global_config` PDA
- **Mint**: SPL token mint
- **Seeds**: ATA program seeds with `global_config` as authority

```rust
#[account(
    init_if_needed,
    payer = signer,
    associated_token::mint = mint,
    associated_token::authority = global_config
)]
pub tree_ata: Account<'info, TokenAccount>,
```

### Key Properties

| Property | Value |
|----------|-------|
| Owner | Token Program |
| Authority | `global_config` PDA |
| Mint | SPL token mint |
| Size | 165 bytes (standard ATA) |

### Token Transfers

- **Deposits**: User → tree_ata (user signs)
- **Withdrawals**: tree_ata → recipient (global_config PDA signs)
- **Fees**: tree_ata → fee_recipient_ata (global_config PDA signs)

---

## PDA Seeds Reference

### Complete PDA Seeds Table

| Account | Seeds | Example |
|---------|-------|---------|
| `MerkleTreeAccount` (SOL) | `["merkle_tree"]` | `["merkle_tree"]` |
| `MerkleTreeAccount` (SPL) | `["merkle_tree", mint]` | `["merkle_tree", EPjF...v]` |
| `TreeTokenAccount` | `["tree_token"]` | `["tree_token"]` |
| `GlobalConfig` | `["global_config"]` | `["global_config"]` |
| `NullifierAccount` (input 0) | `["nullifier0", nf[0]]` | `["nullifier0", 0x1234...]` |
| `NullifierAccount` (input 1) | `["nullifier1", nf[1]]` | `["nullifier1", 0x5678...]` |
| Nullifier2 (cross-check) | `["nullifier0", nf[1]]` | `["nullifier0", 0x5678...]` |
| Nullifier3 (cross-check) | `["nullifier1", nf[0]]` | `["nullifier1", 0x1234...]` |

### PDA Derivation Example

```rust
// Find PDA for tree_account (SOL)
let (tree_account_pda, tree_account_bump) = Pubkey::find_program_address(
    &[b"merkle_tree"],
    &program_id,
);

// Find PDA for nullifier0
let (nullifier0_pda, nullifier0_bump) = Pubkey::find_program_address(
    &[b"nullifier0", &input_nullifiers[0]],
    &program_id,
);
```

---

## Account Sizes Reference

### Complete Size Table

| Account | Data Bytes | Discriminator | Total | Notes |
|---------|-----------|---------------|-------|-------|
| `MerkleTreeAccount` | 4,128 | 8 | **4,136** | Zero-copy |
| `TreeTokenAccount` | 33 | 8 | **41** | Regular |
| `GlobalConfig` | 39 | 8 | **47** | Regular |
| `NullifierAccount` | 1 | 8 | **9** | Regular |
| Tree ATA | 165 | — | **165** | Standard ATA |

### Space Allocation in Instructions

```rust
// MerkleTreeAccount (zero-copy)
space = 8 + std::mem::size_of::<MerkleTreeAccount>()  // 4,136

// TreeTokenAccount
space = 8 + std::mem::size_of::<TreeTokenAccount>()    // 41

// GlobalConfig
space = 8 + std::mem::size_of::<GlobalConfig>()         // 47

// NullifierAccount
space = 8 + std::mem::size_of::<NullifierAccount>()     // 9
```

---

## Ownership Rules

### Account Ownership Summary

| Account | Owner Program | Authority | Mutable By |
|---------|---------------|-----------|------------|
| `MerkleTreeAccount` | Program | Admin | `initialize`, `initialize_tree_account_for_spl_token`, `transact`, `transact_spl`, `update_deposit_limit`, `update_deposit_limit_for_spl_token` |
| `TreeTokenAccount` | Program | Admin | `transact` only |
| `GlobalConfig` | Program | Admin | `update_global_config` only |
| `NullifierAccount` | Program | — | Created once (immutable after) |
| Tree ATA | Token Program | `global_config` PDA | `transact_spl` only |

### Access Control Patterns

1. **Admin-only instructions**: `initialize`, `initialize_tree_account_for_spl_token`
2. **Authority-restricted updates**: `update_deposit_limit`, `update_deposit_limit_for_spl_token`, `update_global_config`
3. **No restrictions**: `transact`, `transact_spl` (anyone can call)

### PDA Signer Roles

| PDA | Signs For | Seeds |
|-----|-----------|-------|
| `global_config` | SPL token transfers (withdrawals, fees) | `["global_config", bump]` |
| `tree_account` | Nothing (read-only PDA) | `["merkle_tree"]` |
| `tree_token_account` | Nothing (SOL vault) | `["tree_token"]` |

---

## Architecture Diagram Reference

For visual diagrams of account structures, see:

**ARCHITECTURE.md → Section 2: On-Chain Account Structure**

This section contains:
- Mermaid diagrams showing all account relationships
- Field types and sizes
- PDA seed derivation
- Account ownership visualization

### Key Diagrams

1. **SOL Merkle Tree**: Shows `MerkleTreeAccount` fields and structure
2. **Tree Token Account**: Shows SOL pool vault
3. **Tree ATA**: Shows SPL token pool vault with authority relationship
4. **Global Config**: Shows configuration and PDA signer role
5. **Nullifier Accounts**: Shows the 4-PDA cross-check pattern

---

## Next Steps

- **[02_INSTRUCTIONS.md](02_INSTRUCTIONS.md)** - See how accounts are used in instructions
- **[03_SECURITY.md](03_SECURITY.md)** - Learn about nullifier security mechanism
- **[06_CPI_PATTERNS.md](06_CPI_PATTERNS.md)** - See how PDA signing works
