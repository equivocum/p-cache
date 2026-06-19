# 03. Security Model

> Complete reference for all security mechanisms in Privacy Cash.

---

## Table of Contents

- [Security Overview](#security-overview)
- [Nullifier Anti-Double-Spend](#nullifier-anti-double-spend)
- [4-PDA Cross-Check Mechanism](#4-pda-cross-check-mechanism)
- [Fee Validation](#fee-validation)
- [Access Control](#access-control)
- [Deposit/Withdrawal Limits](#depositwithdrawal-limits)
- [Reentrancy Protection](#reentrancy-protection)
- [Rent Exemption](#rent-exemption)
- [Architecture Diagram Reference](#architecture-diagram-reference)

---

## Security Overview

Privacy Cash implements multiple security layers:

| Layer | Mechanism | Purpose |
|-------|-----------|---------|
| 1 | Nullifier accounts | Prevent double-spending |
| 2 | 4-PDA cross-check | Prevent nullifier swapping |
| 3 | ZK proof verification | Ensure valid transactions |
| 4 | Fee validation | Prevent fee manipulation |
| 5 | Access control | Restrict admin operations |
| 6 | Deposit limits | Cap transaction sizes |

---

## Nullifier Anti-Double-Spend

### How It Works

Each UTXO commitment has a unique nullifier derived from its private data:

```
Nullifier = Poseidon(commitment, pathIndex, signature)
```

When a user withdraws:
1. Nullifier is revealed in the ZK proof
2. Program attempts to create NullifierAccount PDA
3. If account already exists → transaction fails (double-spend prevented)

### Implementation

```rust
// lib.rs:602-609 - Nullifier 0 creation
#[account(
    init,
    payer = signer,
    space = 8 + std::mem::size_of::<NullifierAccount>(),
    seeds = [b"nullifier0", proof.input_nullifiers[0].as_ref()],
    bump
)]
pub nullifier0: Account<'info, NullifierAccount>,
```

**Critical**: Anchor's `init` constraint automatically fails if the account already exists.

### Nullifier Account Structure

```rust
// lib.rs:889-894
#[account]
pub struct NullifierAccount {
    pub bump: u8,    // Only field - existence marks spent
}
```

**Size**: 9 bytes (8 discriminator + 1 bump)

---

## 4-PDA Cross-Check Mechanism

### The Problem: Nullifier Swapping

Without cross-check, an attacker could swap nullifiers between input slots:

```
Original TX: input0=nf_A, input1=nf_B
Attack TX:   input0=nf_B, input1=nf_A
```

Both would pass the nullifier check individually, but together they represent a double-spend.

### The Solution: Cross-Check PDAs

The protocol creates 4 PDA accounts:

| Account | Seeds | Purpose |
|---------|-------|---------|
| `nullifier0` | `["nullifier0", nf[0]]` | Marks input 0 spent (init) |
| `nullifier1` | `["nullifier1", nf[1]]` | Marks input 1 spent (init) |
| `nullifier2` | `["nullifier0", nf[1]]` | Cross-check: must NOT exist |
| `nullifier3` | `["nullifier1", nf[0]]` | Cross-check: must NOT exist |

### Implementation

```rust
// lib.rs:624-634 - Cross-check PDAs
#[account(
    seeds = [b"nullifier0", proof.input_nullifiers[1].as_ref()],
    bump
)]
pub nullifier2: SystemAccount<'info>,

#[account(
    seeds = [b"nullifier1", proof.input_nullifiers[0].as_ref()],
    bump
)]
pub nullifier3: SystemAccount<'info>,
```

### Why It Works

**Scenario**: Attacker tries to swap nullifiers from a previous transaction

**Previous TX created**:
- `nullifier0` PDA with seeds `["nullifier0", nf_A]`
- `nullifier1` PDA with seeds `["nullifier1", nf_B]`

**Attack TX attempts**:
- `nullifier0` PDA with seeds `["nullifier0", nf_B]` → Succeeds (new account)
- `nullifier1` PDA with seeds `["nullifier1", nf_A]` → Succeeds (new account)
- `nullifier2` with seeds `["nullifier0", nf_A]` → **FAILS** (already exists!)
- `nullifier3` with seeds `["nullifier1", nf_B]` → **FAILS** (already exists!)

### Security Property

The cross-check ensures that even if nullifiers are swapped between input slots, the transaction will fail.

---

## Fee Validation

### Fee Calculation Formula

**For Deposits** (utils.rs:155-179):
```
expected_fee = (ext_amount * deposit_fee_rate) / 10000
min_acceptable_fee = expected_fee * (10000 - fee_error_margin) / 10000
```

**For Withdrawals** (utils.rs:180-208):
```
expected_fee = (abs(ext_amount) * withdrawal_fee_rate) / 10000
min_acceptable_fee = expected_fee * (10000 - fee_error_margin) / 10000
```

### Implementation

```rust
// utils.rs:148-212
pub fn validate_fee(
    ext_amount: i64,
    provided_fee: u64,
    deposit_fee_rate: u16,
    withdrawal_fee_rate: u16,
    fee_error_margin: u16,
) -> Result<()> {
    if ext_amount > 0 {
        let expected_fee = (ext_amount as u128)
            .checked_mul(deposit_fee_rate as u128)
            .ok_or(ErrorCode::ArithmeticOverflow)?
            .checked_div(10000)
            .ok_or(ErrorCode::ArithmeticOverflow)? as u64;
        
        let min_acceptable_fee = if expected_fee > 0 {
            let error_multiplier = 10000u128.checked_sub(fee_error_margin as u128)
                .ok_or(ErrorCode::ArithmeticOverflow)?;
            (expected_fee as u128)
                .checked_mul(error_multiplier)
                .ok_or(ErrorCode::ArithmeticOverflow)?
                .checked_div(10000)
                .ok_or(ErrorCode::ArithmeticOverflow)? as u64
        } else {
            0
        };
        
        require!(
            provided_fee >= min_acceptable_fee,
            ErrorCode::InvalidFeeAmount
        );
    }
    // ... similar for withdrawals
    Ok(())
}
```

### Example Calculation

**Deposit**: ext_amount of 1000 lamports with 0.25% fee rate, 5% error margin
```
expected_fee = 1000 * 25 / 10000 = 2.5 → 2 (floor)
min_acceptable = 2 * (10000 - 500) / 10000 = 2 * 9500 / 10000 = 1.9 → 1 (floor)
User must pay fee >= 1
```

---

## Access Control

### Admin Key Configuration

```rust
// lib.rs:26-32
#[cfg(any(feature = "localnet", feature = "localnet-mint-checked", test))]
pub const ADMIN_PUBKEY: Option<Pubkey> = None;  // No auth required

#[cfg(all(feature = "devnet", not(any(...))))]
pub const ADMIN_PUBKEY: Option<Pubkey> = Some(pubkey!("97rSMQUukMDjA7PYErccyx7ZxbHvSDaeXp2ig5BwSrTf"));

#[cfg(not(any(...)))]
pub const ADMIN_PUBKEY: Option<Pubkey> = Some(pubkey!("AWexibGxNFKTa1b5R5MN4PJr9HWnWRwf8EW9g8cLx3dM"));
```

### Admin-Only Instructions

| Instruction | Check | Line |
|-------------|-------|------|
| `initialize` | `require!(authority.key().eq(&admin_key), ErrorCode::Unauthorized)` | `lib.rs:69-71` |
| `initialize_tree_account_for_spl_token` | Same check | `lib.rs:155-157` |

### Authority-Restricted Updates

| Instruction | Check | Line |
|-------------|-------|------|
| `update_deposit_limit` | `has_one = authority @ ErrorCode::Unauthorized` | `lib.rs:809` |
| `update_deposit_limit_for_spl_token` | Same | `lib.rs:863` |
| `update_global_config` | Same | `lib.rs:823` |

---

## Deposit/Withdrawal Limits

### SOL Tree Limits

```rust
// lib.rs:78
tree_account.max_deposit_amount = 1_000_000_000_000; // 1000 SOL default
```

### Deposit Limit Check

```rust
// lib.rs:269-272
let deposit_amount = ext_amount as u64;
require!(
    deposit_amount <= tree_account.max_deposit_amount,
    ErrorCode::DepositLimitExceeded
);
```

### Withdrawal Limits

**No explicit limit** on withdrawals (lib.rs:287 comment: "No limit on withdrawals").

**Practical limit**: `tree_token_account` must have sufficient lamports.

---

## Reentrancy Protection

### How It Works

Anchor's `init` constraint for nullifiers executes **before** the instruction body:

```rust
// Anchor deserializes accounts first
#[account(
    init,
    payer = signer,
    seeds = [b"nullifier0", proof.input_nullifiers[0].as_ref()],
    bump
)]
pub nullifier0: Account<'info, NullifierAccount>,
```

This means:
1. Nullifier accounts are created during deserialization
2. If any nullifier already exists → transaction fails immediately
3. Instruction body never executes

### Security Property

This prevents reentrancy attacks because:
- Nullifier creation happens atomically before any state changes
- If the same nullifier is used twice, the second attempt fails at account creation

---

## Rent Exemption

### Tree Token Account Rent

```rust
// lib.rs:263-264
let rent = Rent::get()?;
let rent_exempt_minimum = rent.minimum_balance(tree_token_account_info.data_len());
```

### Withdrawal Rent Check

```rust
// lib.rs:295-304
let total_required = ext_amount_abs
    .checked_add(fee)
    .ok_or(ErrorCode::ArithmeticOverflow)?
    .checked_add(rent_exempt_minimum)
    .ok_or(ErrorCode::ArithmeticOverflow)?;

require!(
    tree_token_account_info.lamports() >= total_required,
    ErrorCode::InsufficientFundsForWithdrawal
);
```

### Purpose

Ensures `tree_token_account` remains rent-exempt after withdrawals.

---

## Architecture Diagram Reference

For visual diagrams of security mechanisms, see:

**ARCHITECTURE.md → Section 6: Nullifier Anti-Double-Spend Mechanism**

This section contains:
- Mermaid diagram showing the 4-PDA cross-check
- Attack scenario visualization
- Why the mechanism works

### Key Diagrams

1. **Transaction 1 (Valid)**: Shows successful nullifier creation
2. **Transaction 2 (Attack)**: Shows failed nullifier swap attempt
3. **Why It Works**: Explains the security property

---

## Next Steps

- **[04_ZK_CIRCUIT.md](04_ZK_CIRCUIT.md)** - Understand ZK proof verification
- **[08_ENDIANNES.md](08_ENDIANNES.md)** - Learn about endianness conversions
