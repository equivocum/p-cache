# 02. Instruction Reference

> Complete reference for all 7 program instructions with line-number references, state changes, and security checks.

---

## Table of Contents

- [Instruction Overview](#instruction-overview)
- [initialize](#initialize)
- [initialize_tree_account_for_spl_token](#initialize_tree_account_for_spl_token)
- [transact](#transact)
- [transact_spl](#transact_spl)
- [update_deposit_limit](#update_deposit_limit)
- [update_deposit_limit_for_spl_token](#update_deposit_limit_for_spl_token)
- [update_global_config](#update_global_config)
- [Data Structures](#data-structures)
- [Architecture Diagram Reference](#architecture-diagram-reference)

---

## Instruction Overview

| # | Instruction | Purpose | Accounts | Parameters |
|---|-------------|---------|----------|------------|
| 1 | `initialize` | Create SOL tree + config | 5 | None |
| 2 | `initialize_tree_account_for_spl_token` | Create per-token tree | 5 | `max_deposit_amount: u64` |
| 3 | `transact` | SOL deposit/withdrawal | 11 | `proof, ext_data_minified, encrypted_output1, encrypted_output2` |
| 4 | `transact_spl` | SPL deposit/withdrawal | 16 | `proof, ext_data_minified, encrypted_output1, encrypted_output2` |
| 5 | `update_deposit_limit` | Update SOL deposit limit | 2 | `new_limit: u64` |
| 6 | `update_deposit_limit_for_spl_token` | Update SPL deposit limit | 3 | `new_limit: u64` |
| 7 | `update_global_config` | Update fee rates | 2 | `deposit_fee_rate: Option<u16>, withdrawal_fee_rate: Option<u16>, fee_error_margin: Option<u16>` |

### Access Control Summary

| Instruction | Access Control | Admin Key Required |
|-------------|----------------|-------------------|
| `initialize` | Admin-only (if set) | Yes |
| `initialize_tree_account_for_spl_token` | Admin-only (if set) | Yes |
| `transact` | None (anyone) | No |
| `transact_spl` | None (anyone) | No |
| `update_deposit_limit` | `has_one = authority` | No |
| `update_deposit_limit_for_spl_token` | `has_one = authority` | No |
| `update_global_config` | `has_one = authority` | No |

---

## initialize

**Purpose**: Create the SOL Merkle tree, tree token account, and global configuration.

**Source Code**: `lib.rs:68-100`

### Account Struct

```rust
// lib.rs:768-801
#[derive(Accounts)]
pub struct Initialize<'info> {
    #[account(
        init,
        payer = authority,
        space = 8 + std::mem::size_of::<MerkleTreeAccount>(),
        seeds = [b"merkle_tree"],
        bump
    )]
    pub tree_account: AccountLoader<'info, MerkleTreeAccount>,
    
    #[account(
        init,
        payer = authority,
        space = 8 + std::mem::size_of::<TreeTokenAccount>(),
        seeds = [b"tree_token"],
        bump
    )]
    pub tree_token_account: Account<'info, TreeTokenAccount>,
    
    #[account(
        init,
        payer = authority,
        space = 8 + std::mem::size_of::<GlobalConfig>(),
        seeds = [b"global_config"],
        bump
    )]
    pub global_config: Account<'info, GlobalConfig>,
    
    #[account(mut)]
    pub authority: Signer<'info>,
    
    pub system_program: Program<'info, System>,
}
```

### Parameters

None.

### State Changes

| Account | Change | Line |
|---------|--------|------|
| `tree_account` | Initialized with authority, next_index=0, root_index=0, max_deposit=1T, height=26, root_history=100 | `lib.rs:73-82` |
| `tree_token_account` | Initialized with authority, bump | `lib.rs:84-86` |
| `global_config` | Initialized with authority, deposit_fee_rate=0, withdrawal_fee_rate=25, fee_error_margin=500 | `lib.rs:89-94` |

### Security Checks

| Check | Line | Description |
|-------|------|-------------|
| Admin key | `lib.rs:69-71` | `require!(authority.key().eq(&admin_key), ErrorCode::Unauthorized)` |

### Merkle Tree Initialization

```rust
// lib.rs:82
MerkleTree::initialize::<Poseidon>(tree_account)?;
```

This calls `merkle_tree.rs:9-24` which:
1. Sets subtrees to zero bytes (lines 14-16)
2. Sets initial root to zero hash (line 20)
3. Sets root_history[0] to initial root (line 21)

---

## initialize_tree_account_for_spl_token

**Purpose**: Create a separate Merkle tree for a specific SPL token.

**Source Code**: `lib.rs:151-185`

### Account Struct

```rust
// lib.rs:831-855
#[derive(Accounts)]
pub struct InitializeTreeAccountForSplToken<'info> {
    #[account(
        init,
        payer = authority,
        space = 8 + std::mem::size_of::<MerkleTreeAccount>(),
        seeds = [b"merkle_tree", mint.key().as_ref()],
        bump
    )]
    pub tree_account: AccountLoader<'info, MerkleTreeAccount>,
    
    pub mint: Account<'info, Mint>,
    
    #[account(
        seeds = [b"global_config"],
        bump = global_config.bump
    )]
    pub global_config: Account<'info, GlobalConfig>,
    
    #[account(mut)]
    pub authority: Signer<'info>,
    
    pub system_program: Program<'info, System>,
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `max_deposit_amount` | `u64` | Maximum deposit amount for this token |

### State Changes

| Account | Change | Line |
|---------|--------|------|
| `tree_account` | Initialized with authority, max_deposit_amount, height=26, root_history=100 | `lib.rs:165-174` |

### Security Checks

| Check | Line | Description |
|-------|------|-------------|
| Admin key | `lib.rs:155-157` | `require!(authority.key().eq(&admin_key), ErrorCode::Unauthorized)` |
| Allowed token | `lib.rs:160-163` | `require!(ALLOW_ALL_SPL_TOKENS \|\| ALLOWED_TOKENS.contains(&mint.key()), ErrorCode::InvalidMintAddress)` |

---

## transact

**Purpose**: Execute a ZK Join-Split transaction for SOL deposits and withdrawals.

**Source Code**: `lib.rs:213-364`

### Account Struct

```rust
// lib.rs:588-662
#[derive(Accounts)]
#[instruction(proof: Proof, ext_data_minified: ExtDataMinified, encrypted_output1: Vec<u8>, encrypted_output2: Vec<u8>)]
pub struct Transact<'info> {
    #[account(
        mut,
        seeds = [b"merkle_tree"],
        bump = tree_account.load()?.bump
    )]
    pub tree_account: AccountLoader<'info, MerkleTreeAccount>,
    
    #[account(
        init,
        payer = signer,
        space = 8 + std::mem::size_of::<NullifierAccount>(),
        seeds = [b"nullifier0", proof.input_nullifiers[0].as_ref()],
        bump
    )]
    pub nullifier0: Account<'info, NullifierAccount>,
    
    #[account(
        init,
        payer = signer,
        space = 8 + std::mem::size_of::<NullifierAccount>(),
        seeds = [b"nullifier1", proof.input_nullifiers[1].as_ref()],
        bump
    )]
    pub nullifier1: Account<'info, NullifierAccount>,
    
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
    
    #[account(
        mut,
        seeds = [b"tree_token"],
        bump = tree_token_account.bump
    )]
    pub tree_token_account: Account<'info, TreeTokenAccount>,
    
    #[account(
        seeds = [b"global_config"],
        bump = global_config.bump
    )]
    pub global_config: Account<'info, GlobalConfig>,
    
    #[account(mut)]
    pub recipient: UncheckedAccount<'info>,
    
    #[account(mut)]
    pub fee_recipient_account: UncheckedAccount<'info>,
    
    #[account(mut)]
    pub signer: Signer<'info>,
    
    pub system_program: Program<'info, System>,
}
```

### Parameters

| Parameter | Type | Size | Description |
|-----------|------|------|-------------|
| `proof` | `Proof` | 480 bytes | Groth16 proof with public inputs |
| `ext_data_minified` | `ExtDataMinified` | 16 bytes | Minified external data |
| `encrypted_output1` | `Vec<u8>` | Variable | First encrypted output |
| `encrypted_output2` | `Vec<u8>` | Variable | Second encrypted output |

### Execution Flow (Step-by-Step)

#### 1. Reconstruct ExtData (lib.rs:218)

```rust
let ext_data = ExtData::from_minified(&ctx, ext_data_minified);
```

**SOL ExtData reconstruction** (lib.rs:567-574):
- `recipient` = `ctx.accounts.recipient.key()`
- `ext_amount` = `minified.ext_amount`
- `fee` = `minified.fee`
- `fee_recipient` = `ctx.accounts.fee_recipient_account.key()`
- `mint_address` = `utils::SOL_ADDRESS` (111...112)

#### 2. Verify Root (lib.rs:221-224)

```rust
require!(
    MerkleTree::is_known_root(&tree_account, proof.root),
    ErrorCode::UnknownRoot
);
```

Checks if `proof.root` is in the last 100 roots.

#### 3. Verify ExtData Hash (lib.rs:227-240)

```rust
let calculated_ext_data_hash = utils::calculate_complete_ext_data_hash(...)?;
require!(
    Fr::from_le_bytes_mod_order(&calculated_ext_data_hash) == 
    Fr::from_be_bytes_mod_order(&proof.ext_data_hash),
    ErrorCode::ExtDataHashMismatch
);
```

**Critical**: Uses LE for calculated, BE for proof.

#### 4. Verify Public Amount (lib.rs:242-245)

```rust
require!(
    utils::check_public_amount(ext_data.ext_amount, ext_data.fee, proof.public_amount),
    ErrorCode::InvalidPublicAmountData
);
```

#### 5. Validate Fee (lib.rs:251-257)

```rust
utils::validate_fee(
    ext_amount,
    fee,
    global_config.deposit_fee_rate,
    global_config.withdrawal_fee_rate,
    global_config.fee_error_margin,
)?;
```

#### 6. Verify Groth16 Proof (lib.rs:260)

```rust
require!(verify_proof(proof.clone(), VERIFYING_KEY), ErrorCode::InvalidProof);
```

#### 7. Deposit or Withdrawal (lib.rs:266-342)

**If deposit (ext_amount > 0)**:
```rust
// lib.rs:275-284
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

**If withdrawal (ext_amount < 0)**:
```rust
// lib.rs:309-315
**tree_token_account_info.try_borrow_mut_lamports()? = new_tree_token_balance;
**recipient_account_info.try_borrow_mut_lamports()? = new_recipient_balance;
```

**Fee transfer** (if fee > 0):
```rust
// lib.rs:335-341
**tree_token_account_info.try_borrow_mut_lamports()? = new_tree_token_balance;
**fee_recipient_account_info.try_borrow_mut_lamports()? = new_fee_recipient_balance;
```

#### 8. Append Commitments to Merkle Tree (lib.rs:345-346)

```rust
MerkleTree::append::<Poseidon>(proof.output_commitments[0], tree_account)?;
MerkleTree::append::<Poseidon>(proof.output_commitments[1], tree_account)?;
```

#### 9. Emit Events (lib.rs:351-361)

```rust
emit!(CommitmentData {
    index: next_index_to_insert,
    commitment: proof.output_commitments[0],
    encrypted_output: encrypted_output1.to_vec(),
});

emit!(CommitmentData {
    index: second_index,
    commitment: proof.output_commitments[1],
    encrypted_output: encrypted_output2.to_vec(),
});
```

### Security Checks Summary

| Check | Line | Error | Description |
|-------|------|-------|-------------|
| Root in history | `lib.rs:221-224` | `UnknownRoot` | Root must be in last 100 roots |
| ExtData hash | `lib.rs:237-240` | `ExtDataHashMismatch` | Hash must match proof |
| Public amount | `lib.rs:242-245` | `InvalidPublicAmountData` | Amount must match |
| Fee validation | `lib.rs:251-257` | `InvalidFeeAmount` | Fee within tolerance |
| Proof verification | `lib.rs:260` | `InvalidProof` | Groth16 proof valid |
| Deposit limit | `lib.rs:269-272` | `DepositLimitExceeded` | Amount ≤ max_deposit |
| Sufficient funds | `lib.rs:301-304` | `InsufficientFundsForWithdrawal` | Tree has enough SOL |

---

## transact_spl

**Purpose**: Execute a ZK Join-Split transaction for SPL token deposits and withdrawals.

**Source Code**: `lib.rs:371-520`

### Account Struct

```rust
// lib.rs:664-765
#[derive(Accounts)]
#[instruction(proof: Proof, ext_data_minified: ExtDataMinified, encrypted_output1: Vec<u8>, encrypted_output2: Vec<u8>)]
pub struct TransactSpl<'info> {
    #[account(
        mut,
        seeds = [b"merkle_tree", mint.key().as_ref()],
        bump = tree_account.load()?.bump
    )]
    pub tree_account: AccountLoader<'info, MerkleTreeAccount>,
    
    // ... nullifier accounts (same as transact)
    
    #[account(
        seeds = [b"global_config"],
        bump = global_config.bump
    )]
    pub global_config: Account<'info, GlobalConfig>,
    
    #[account(mut)]
    pub signer: Signer<'info>,
    
    pub mint: Account<'info, Mint>,
    
    #[account(mut)]
    pub signer_token_account: Account<'info, TokenAccount>,
    
    pub recipient: UncheckedAccount<'info>,
    
    #[account(
        mut,
        token::mint = mint,
        token::authority = recipient
    )]
    pub recipient_token_account: Account<'info, TokenAccount>,
    
    #[account(
        init_if_needed,
        payer = signer,
        associated_token::mint = mint,
        associated_token::authority = global_config
    )]
    pub tree_ata: Account<'info, TokenAccount>,
    
    #[account(mut)]
    pub fee_recipient_ata: UncheckedAccount<'info>,
    
    pub token_program: Program<'info, Token>,
    pub associated_token_program: Program<'info, AssociatedToken>,
    pub system_program: Program<'info, System>,
}
```

### Parameters

Same as `transact`.

### ExtData Reconstruction (SPL)

```rust
// lib.rs:577-586
fn from_minified_spl(ctx: &Context<TransactSpl>, minified: ExtDataMinified) -> Self {
    Self {
        recipient: ctx.accounts.recipient_token_account.key(),  // Note: token account, not wallet
        ext_amount: minified.ext_amount,
        fee: minified.fee,
        fee_recipient: ctx.accounts.fee_recipient_ata.key(),    // Note: ATA, not wallet
        mint_address: ctx.accounts.mint.key(),
    }
}
```

**Key Difference**: For SPL, `recipient` is the token account key, not the wallet key.

### CPI Details

**Deposit Transfer** (lib.rs:442-452):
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

**Withdrawal Transfer** (lib.rs:464-475):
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

### Additional Security Checks

| Check | Line | Description |
|-------|------|-------------|
| Token account owner | `lib.rs:377` | `signer_token_account.owner == signer.key()` |
| Token account mint | `lib.rs:381` | `signer_token_account.mint == mint.key()` |
| Allowed mint | `lib.rs:394-397` | Mint must be in ALLOWED_TOKENS list |

---

## update_deposit_limit

**Purpose**: Update the maximum deposit limit for the SOL tree.

**Source Code**: `lib.rs:105-112`

### Account Struct

```rust
// lib.rs:803-815
#[derive(Accounts)]
pub struct UpdateDepositLimit<'info> {
    #[account(
        mut,
        seeds = [b"merkle_tree"],
        bump = tree_account.load()?.bump,
        has_one = authority @ ErrorCode::Unauthorized
    )]
    pub tree_account: AccountLoader<'info, MerkleTreeAccount>,
    
    pub authority: Signer<'info>,
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `new_limit` | `u64` | New maximum deposit amount in lamports |

### State Changes

| Account | Change | Line |
|---------|--------|------|
| `tree_account` | `max_deposit_amount` = new_limit | `lib.rs:108` |

---

## update_deposit_limit_for_spl_token

**Purpose**: Update deposit limit for a specific SPL token tree.

**Source Code**: `lib.rs:191-206`

### Account Struct

```rust
// lib.rs:857-872
#[derive(Accounts)]
pub struct UpdateDepositLimitForSplToken<'info> {
    #[account(
        mut,
        seeds = [b"merkle_tree", mint.key().as_ref()],
        bump = tree_account.load()?.bump,
        has_one = authority @ ErrorCode::Unauthorized
    )]
    pub tree_account: AccountLoader<'info, MerkleTreeAccount>,
    
    pub mint: Account<'info, Mint>,
    
    pub authority: Signer<'info>,
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `new_limit` | `u64` | New maximum deposit amount |

---

## update_global_config

**Purpose**: Update fee configuration parameters.

**Source Code**: `lib.rs:117-144`

### Account Struct

```rust
// lib.rs:817-829
#[derive(Accounts)]
pub struct UpdateGlobalConfig<'info> {
    #[account(
        mut,
        seeds = [b"global_config"],
        bump = global_config.bump,
        has_one = authority @ ErrorCode::Unauthorized
    )]
    pub global_config: Account<'info, GlobalConfig>,
    
    pub authority: Signer<'info>,
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `deposit_fee_rate` | `Option<u16>` | Deposit fee in basis points (0-10000) |
| `withdrawal_fee_rate` | `Option<u16>` | Withdrawal fee in basis points (0-10000) |
| `fee_error_margin` | `Option<u16>` | Fee tolerance in basis points (0-10000) |

### Validation (lib.rs:125-141)

```rust
if let Some(deposit_rate) = deposit_fee_rate {
    require!(deposit_rate <= 10000, ErrorCode::InvalidFeeRate);
    global_config.deposit_fee_rate = deposit_rate;
}

if let Some(withdrawal_rate) = withdrawal_fee_rate {
    require!(withdrawal_rate <= 10000, ErrorCode::InvalidFeeRate);
    global_config.withdrawal_fee_rate = withdrawal_rate;
}

if let Some(fee_error_margin_val) = fee_error_margin {
    require!(fee_error_margin_val <= 10000, ErrorCode::InvalidFeeRate);
    global_config.fee_error_margin = fee_error_margin_val;
}
```

---

## Data Structures

### Proof

**Source Code**: `lib.rs:539-549`

```rust
#[derive(AnchorSerialize, AnchorDeserialize, Clone)]
pub struct Proof {
    pub proof_a: [u8; 64],              // G1 point (negated)
    pub proof_b: [u8; 128],             // G2 point
    pub proof_c: [u8; 64],              // G1 point
    pub root: [u8; 32],                 // Merkle root
    pub public_amount: [u8; 32],        // ext_amount - fee
    pub ext_data_hash: [u8; 32],        // SHA-256 of ExtData
    pub input_nullifiers: [[u8; 32]; 2],
    pub output_commitments: [[u8; 32]; 2],
}
```

### ExtData

**Source Code**: `lib.rs:551-558`

```rust
#[derive(AnchorSerialize, AnchorDeserialize, Clone)]
pub struct ExtData {
    pub recipient: Pubkey,
    pub ext_amount: i64,
    pub fee: u64,
    pub fee_recipient: Pubkey,
    pub mint_address: Pubkey,
}
```

### ExtDataMinified

**Source Code**: `lib.rs:560-564`

```rust
#[derive(AnchorSerialize, AnchorDeserialize, Clone)]
pub struct ExtDataMinified {
    pub ext_amount: i64,
    pub fee: u64,
}
```

---

## Architecture Diagram Reference

For visual diagrams of instruction flows, see:

**ARCHITECTURE.md → Section 3-5: Deposit/Withdrawal Flows**

- **Section 3**: Complete SOL deposit sequence
- **Section 4**: Complete SOL withdrawal sequence
- **Section 5**: SPL token deposit/withdrawal differences

---

## Next Steps

- **[03_SECURITY.md](03_SECURITY.md)** - Learn about nullifier security mechanism
- **[04_ZK_CIRCUIT.md](04_ZK_CIRCUIT.md)** - Understand ZK proof verification
- **[06_CPI_PATTERNS.md](06_CPI_PATTERNS.md)** - See CPI call details
