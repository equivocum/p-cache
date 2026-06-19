# 06. CPI Patterns

> Complete reference for all cross-program invocations (CPIs) in Privacy Cash.

---

## Table of Contents

- [CPI Overview](#cpi-overview)
- [System Program Transfers](#system-program-transfers)
- [Token Program Transfers](#token-program-transfers)
- [PDA Signing](#pda-signing)
- [ATA Creation](#ata-creation)
- [Architecture Diagram Reference](#architecture-diagram-reference)

---

## CPI Overview

### All CPI Call Sites

| Instruction | CPI Type | Program | Authority | Line |
|-------------|----------|---------|-----------|------|
| `transact` | System Transfer | System Program | User (signer) | `lib.rs:275-284` |
| `transact_spl` | Token Transfer (deposit) | Token Program | User (signer) | `lib.rs:442-452` |
| `transact_spl` | Token Transfer (withdrawal) | Token Program | global_config PDA | `lib.rs:464-475` |
| `transact_spl` | Token Transfer (fee) | Token Program | global_config PDA | `lib.rs:484-496` |
| `transact_spl` | ATA Creation | ATA Program | User (payer) | `lib.rs:744-750` |

### CPI Authorization Patterns

| Pattern | Authority | Use Case |
|---------|-----------|----------|
| External signer | User wallet | Deposits |
| PDA signer | global_config | Withdrawals, fees |

---

## System Program Transfers

### SOL Deposit (lib.rs:275-284)

```rust
anchor_lang::system_program::transfer(
    CpiContext::new(
        ctx.accounts.system_program.to_account_info(),
        anchor_lang::system_program::Transfer {
            from: ctx.accounts.signer.to_account_info(),
            to: ctx.accounts.tree_token_account.to_account_info(),
        },
    ),
    ext_amount as u64,
)?;
```

### Details

| Field | Value |
|-------|-------|
| Program | `11111111111111111111111111111112` (System Program) |
| Instruction | Transfer (byte 2) |
| From | `signer` (user wallet, is_signer=true) |
| To | `tree_token_account` PDA |
| Amount | `ext_amount as u64` |
| Signer | User (external signature) |

---

## Token Program Transfers

### SPL Deposit (lib.rs:442-452)

```rust
token::transfer(
    CpiContext::new(
        ctx.accounts.token_program.to_account_info(),
        SplTransfer {
            from: ctx.accounts.signer_token_account.to_account_info(),
            to: ctx.accounts.tree_ata.to_account_info(),
            authority: ctx.accounts.signer.to_account_info(),
        },
    ),
    ext_amount as u64,
)?;
```

### Details

| Field | Value |
|-------|-------|
| Program | Token Program (`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`) |
| Instruction | Transfer (byte 3) |
| From | `signer_token_account` (user's ATA) |
| To | `tree_ata` (ATA of global_config for mint) |
| Amount | `ext_amount as u64` |
| Authority | `signer` (user wallet, is_signer=true) |
| Signer | User (external signature) |

### SPL Withdrawal (lib.rs:464-475)

```rust
let bump = &[ctx.accounts.global_config.bump];
let seeds: &[&[u8]] = &[b"global_config", bump];
let signer_seeds = &[seeds];

token::transfer(
    CpiContext::new_with_signer(
        ctx.accounts.token_program.to_account_info(),
        SplTransfer {
            from: ctx.accounts.tree_ata.to_account_info(),
            to: ctx.accounts.recipient_token_account.to_account_info(),
            authority: ctx.accounts.global_config.to_account_info(),
        },
        signer_seeds,
    ),
    ext_amount_abs,
)?;
```

### Details

| Field | Value |
|-------|-------|
| Program | Token Program |
| Instruction | Transfer |
| From | `tree_ata` (ATA of global_config for mint) |
| To | `recipient_token_account` (validated: mint=mint, authority=recipient) |
| Amount | `|ext_amount| as u64` |
| Authority | `global_config` PDA |
| Signer Seeds | `&[b"global_config", &[global_config.bump]]` |
| Signer | PDA (invoke_signed) |

### SPL Fee Collection (lib.rs:484-496)

```rust
let bump = &[ctx.accounts.global_config.bump];
let seeds: &[&[u8]] = &[b"global_config", bump];
let signer_seeds = &[seeds];

token::transfer(
    CpiContext::new_with_signer(
        ctx.accounts.token_program.to_account_info(),
        SplTransfer {
            from: ctx.accounts.tree_ata.to_account_info(),
            to: ctx.accounts.fee_recipient_ata.to_account_info(),
            authority: ctx.accounts.global_config.to_account_info(),
        },
        signer_seeds,
    ),
    fee,
)?;
```

### Details

| Field | Value |
|-------|-------|
| Program | Token Program |
| Instruction | Transfer |
| From | `tree_ata` (ATA of global_config for mint) |
| To | `fee_recipient_ata` (fee recipient's ATA) |
| Amount | `fee` (already `u64`) |
| Authority | `global_config` PDA |
| Signer Seeds | `&[b"global_config", &[global_config.bump]]` |
| Signer | PDA (invoke_signed) |

---

## PDA Signing

### global_config PDA Signer

**Purpose**: Signs SPL token transfers for withdrawals and fee collection.

**Seeds**:
```rust
let bump = &[ctx.accounts.global_config.bump];
let seeds: &[&[u8]] = &[b"global_config", bump];
```

**Usage Pattern**:
```rust
token::transfer(
    CpiContext::new_with_signer(
        ctx.accounts.token_program.to_account_info(),
        SplTransfer {
            from: ctx.accounts.tree_ata.to_account_info(),
            to: ctx.accounts.recipient_token_account.to_account_info(),
            authority: ctx.accounts.global_config.to_account_info(),
        },
        signer_seeds,  // PDA signer seeds
    ),
    amount,
)?;
```

### Why PDA Signing is Needed

- `tree_ata` has authority = `global_config` PDA
- Only the PDA can sign transfers from `tree_ata`
- Program must provide PDA seeds to prove authority

---

## ATA Creation

### Tree ATA Creation (lib.rs:744-750)

```rust
#[account(
    init_if_needed,
    payer = signer,
    associated_token::mint = mint,
    associated_token::authority = global_config
)]
pub tree_ata: Account<'info, TokenAccount>,
```

### Details

| Field | Value |
|-------|-------|
| Program | ATA Program (`ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL`) |
| Account | `tree_ata` |
| Mint | SPL token mint |
| Authority | `global_config` PDA |
| Payer | `signer` (transaction fee payer) |

### ATA Derivation

The ATA is derived from:
- **Mint**: SPL token mint
- **Authority**: `global_config` PDA

```
tree_ata = findAssociatedTokenAddress(global_config, mint)
```

---

## Architecture Diagram Reference

For visual diagrams of CPI patterns, see:

**ARCHITECTURE.md → Section 14: CPI Call Details**

This section contains:
- Mermaid diagram showing all CPI call sites
- Detailed tables for each CPI
- Account ordering for each CPI

### Key Diagrams

1. **SOL Transact**: Shows deposit and withdrawal CPIs
2. **SPL Transact**: Shows deposit, withdrawal, and fee CPIs
3. **Initialize**: Shows account creation CPIs

---

## Next Steps

- **[02_INSTRUCTIONS.md](02_INSTRUCTIONS.md)** - See how CPIs are used in instructions
- **[08_ENDIANNES.md](08_ENDIANNES.md)** - Learn about endianness in CPI data
