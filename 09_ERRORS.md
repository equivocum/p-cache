# 09. Error Handling

> Complete reference for all error codes and error conditions in Privacy Cash.

---

## Table of Contents

- [Error Overview](#error-overview)
- [ErrorCode Enum](#errorcode-enum)
- [Error Conditions by Instruction](#error-conditions-by-instruction)
- [Common Failure Modes](#common-failure-modes)
- [Error Handling Best Practices](#error-handling-best-practices)

---

## Error Overview

### Error Categories

| Category | Errors | Description |
|----------|--------|-------------|
| Access Control | `Unauthorized` | Admin/authority checks |
| ZK Proof | `InvalidProof`, `UnknownRoot`, etc. | Proof verification failures |
| Arithmetic | `ArithmeticOverflow`, `InvalidExtAmount` | Math overflow/underflow |
| Fee | `InvalidFeeAmount`, `InvalidFeeRate` | Fee validation failures |
| Token | `InvalidTokenAccount`, `InvalidMintAddress` | Token validation failures |
| State | `DepositLimitExceeded`, `InsufficientFunds` | State constraint failures |

---

## ErrorCode Enum

**Source Code**: `lib.rs:912-954`

```rust
#[error_code]
pub enum ErrorCode {
    #[msg("Not authorized to perform this action")]
    Unauthorized,
    #[msg("External data hash does not match the one in the proof")]
    ExtDataHashMismatch,
    #[msg("Root is not known in the tree")]
    UnknownRoot,
    #[msg("Public amount is invalid")]
    InvalidPublicAmountData,
    #[msg("Insufficient funds for withdrawal")]
    InsufficientFundsForWithdrawal,
    #[msg("Insufficient funds for fee")]
    InsufficientFundsForFee,
    #[msg("Proof is invalid")]
    InvalidProof,
    #[msg("Invalid fee: fee must be less than MAX_ALLOWED_VAL (2^248).")]
    InvalidFee,
    #[msg("Invalid ext amount: absolute ext_amount must be less than MAX_ALLOWED_VAL (2^248).")]
    InvalidExtAmount,
    #[msg("Public amount calculation resulted in an overflow/underflow.")]
    PublicAmountCalculationError,
    #[msg("Arithmetic overflow/underflow occurred")]
    ArithmeticOverflow,
    #[msg("Deposit limit exceeded")]
    DepositLimitExceeded,
    #[msg("Invalid fee rate: must be between 0 and 10000 basis points")]
    InvalidFeeRate,
    #[msg("Fee recipient does not match global configuration")]
    InvalidFeeRecipient,
    #[msg("Fee amount is below minimum required (must be at least (1 - fee_error_margin) * expected_fee)")]
    InvalidFeeAmount,
    #[msg("Recipient account does not match the ExtData recipient")]
    RecipientMismatch,
    #[msg("Merkle tree is full: cannot add more leaves")]
    MerkleTreeFull,
    #[msg("Invalid token account: account is not owned by the token program")]
    InvalidTokenAccount,
    #[msg("Invalid mint address: mint address is not allowed")]
    InvalidMintAddress,
    #[msg("Invalid token account mint address")]
    InvalidTokenAccountMintAddress,
}
```

### Unused Error Codes

The following error codes are defined but never raised in the on-chain code:

| Error Code | Source Line | Notes |
|------------|-------------|-------|
| `InvalidFee` | `lib.rs:929` | Defined but unused |
| `PublicAmountCalculationError` | `lib.rs:933` | Defined but unused |
| `InvalidFeeRecipient` | `lib.rs:941` | Defined but unused |
| `RecipientMismatch` | `lib.rs:945` | Defined but unused |

---

## Error Conditions by Instruction

### initialize

| Error | Condition | Line |
|-------|-----------|------|
| `Unauthorized` | Authority != ADMIN_PUBKEY (if set) | `lib.rs:70` |

### initialize_tree_account_for_spl_token

| Error | Condition | Line |
|-------|-----------|------|
| `Unauthorized` | Authority != ADMIN_PUBKEY (if set) | `lib.rs:156` |
| `InvalidMintAddress` | Mint not in ALLOWED_TOKENS (if not localnet) | `lib.rs:162` |

### transact

| Error | Condition | Line |
|-------|-----------|------|
| `UnknownRoot` | Proof root not in last 100 roots | `lib.rs:223` |
| `ExtDataHashMismatch` | Calculated hash != proof hash | `lib.rs:239` |
| `InvalidPublicAmountData` | Public amount doesn't match | `lib.rs:244` |
| `InvalidFeeAmount` | Fee below minimum | `lib.rs:257` (via `utils.rs:178,206`) |
| `InvalidProof` | Groth16 proof verification failed | `lib.rs:260` |
| `DepositLimitExceeded` | Deposit > max_deposit_amount | `lib.rs:271` |
| `InvalidExtAmount` | ext_amount absolute value cannot fit in u64 | `lib.rs:293` |
| `InsufficientFundsForWithdrawal` | Tree has insufficient SOL | `lib.rs:303` |
| `InsufficientFundsForFee` | Tree has insufficient SOL for fee | `lib.rs:328` |
| `MerkleTreeFull` | Merkle tree is full (next_index >= 2^height) | `lib.rs:345-346` (via `merkle_tree.rs:38`) |
| `ArithmeticOverflow` | Any checked math overflow | Various |

### transact_spl

| Error | Condition | Line |
|-------|-----------|------|
| `InvalidTokenAccount` | signer_token_account.owner != signer | `lib.rs:378` |
| `InvalidTokenAccountMintAddress` | signer_token_account.mint != mint | `lib.rs:382` |
| `InvalidMintAddress` | Mint not in ALLOWED_TOKENS | `lib.rs:396` |
| `UnknownRoot` | Proof root not in last 100 roots | `lib.rs:391` |
| `ExtDataHashMismatch` | Calculated hash != proof hash | `lib.rs:411` |
| `InvalidPublicAmountData` | Public amount doesn't match | `lib.rs:416` |
| `InvalidFeeAmount` | Fee below minimum | `lib.rs:423-429` (via `utils.rs:178,206`) |
| `InvalidProof` | Groth16 proof verification failed | `lib.rs:432` |
| `DepositLimitExceeded` | Deposit > max_deposit_amount | `lib.rs:439` |
| `InvalidExtAmount` | ext_amount absolute value cannot fit in u64 | `lib.rs:457` |
| `MerkleTreeFull` | Merkle tree is full (next_index >= 2^height) | `lib.rs:499-500` (via `merkle_tree.rs:38`) |
| `ArithmeticOverflow` | Any checked math overflow | Various |

### update_deposit_limit

| Error | Condition | Line |
|-------|-----------|------|
| `Unauthorized` | Authority != tree_account.authority | `lib.rs:809` |

### update_deposit_limit_for_spl_token

| Error | Condition | Line |
|-------|-----------|------|
| `Unauthorized` | Authority != tree_account.authority | `lib.rs:863` |

### update_global_config

| Error | Condition | Line |
|-------|-----------|------|
| `Unauthorized` | Authority != global_config.authority | `lib.rs:823` |
| `InvalidFeeRate` | Any rate > 10000 | `lib.rs:126,132,138` |

---

## Common Failure Modes

### 1. Nullifier Already Exists

**Error**: System program error (account already exists)

**Cause**: Same nullifier used twice (double-spend attempt)

**Solution**: Generate new UTXOs for each transaction

### 2. Insufficient Funds for Withdrawal

**Error**: `InsufficientFundsForWithdrawal`

**Cause**: Tree doesn't have enough SOL to cover withdrawal + fee + rent

**Solution**: Wait for more deposits or reduce withdrawal amount

### 3. Fee Below Minimum

**Error**: `InvalidFeeAmount`

**Cause**: User-provided fee < minimum acceptable fee

**Solution**: Increase fee to at least `min_acceptable_fee`

### 4. Deposit Limit Exceeded

**Error**: `DepositLimitExceeded`

**Cause**: Deposit amount > max_deposit_amount

**Solution**: Split into multiple transactions or wait for limit update

### 5. Invalid Proof

**Error**: `InvalidProof`

**Cause**: Groth16 proof verification failed

**Solution**: Regenerate proof with correct inputs

### 6. Root Not in History

**Error**: `UnknownRoot`

**Cause**: Proof uses old root not in last 100 roots

**Solution**: Regenerate proof with current root

---

## Error Handling Best Practices

### For Developers

1. **Check error messages**: Anchor includes descriptive messages
2. **Handle checked math**: Always use `checked_add`, `checked_sub`, etc.
3. **Validate inputs**: Check all account constraints before calling instructions
4. **Monitor events**: Use `CommitmentData` events to track successful transactions

### For Users

1. **Sufficient balance**: Ensure wallet has enough for deposit + fees
2. **Recent root**: Use current Merkle root for proof generation
3. **Valid fee**: Calculate minimum acceptable fee
4. **Correct accounts**: Pass all required accounts in correct order

---

## Architecture Diagram Reference

For visual diagrams of error handling, see:

**ARCHITECTURE.md → Section 8: Instruction Overview & Access Control**

This section contains:
- Mermaid diagram showing all instructions
- Access control patterns
- Feature flag configurations

### Key Diagrams

1. **Instruction Overview**: Shows all 7 instructions
2. **Access Control**: Shows admin/authority requirements
3. **Feature Flags**: Shows environment-specific behavior

---

## Next Steps

- **[10_FAQ.md](10_FAQ.md)** - Common developer questions about errors
