# 07. Environments & Feature Flags

> Complete reference for program IDs, admin keys, and allowed tokens by environment.

---

## Table of Contents

- [Environment Overview](#environment-overview)
- [Program IDs](#program-ids)
- [Admin Keys](#admin-keys)
- [Feature Flags](#feature-flags)
- [Allowed SPL Tokens](#allowed-spl-tokens)
- [Build Commands](#build-commands)
- [Architecture Diagram Reference](#architecture-diagram-reference)

---

## Environment Overview

| Environment | Program ID | Admin Key | SPL Tokens |
|-------------|------------|-----------|------------|
| localnet | `ATZj4jZ4FFzkvAcvk27DW9GRkgSbFnHo49fKKPQXU7VS` | None | All allowed |
| localnet-mint-checked | `ATZj4jZ4FFzkvAcvk27DW9GRkgSbFnHo49fKKPQXU7VS` | None | Allowed list |
| devnet | `ATZj4jZ4FFzkvAcvk27DW9GRkgSbFnHo49fKKPQXU7VS` | `97rSMQUukMDj...` | Devnet list |
| mainnet | `9fhQBbumKEFuXtMBDw8AaQyAjCorLGJQiS3skWZdQyQD` | `AWexibGxNFK...` | Mainnet list |

---

## Program IDs

### Devnet/Localnet

**Source Code**: `lib.rs:9-10`

```rust
#[cfg(any(feature = "devnet", feature = "localnet", feature = "localnet-mint-checked"))]
declare_id!("ATZj4jZ4FFzkvAcvk27DW9GRkgSbFnHo49fKKPQXU7VS");
```

### Mainnet

**Source Code**: `lib.rs:12-13`

```rust
#[cfg(not(any(feature = "devnet", feature = "localnet", feature = "localnet-mint-checked")))]
declare_id!("9fhQBbumKEFuXtMBDw8AaQyAjCorLGJQiS3skWZdQyQD");
```

---

## Admin Keys

### Localnet / Test

**Source Code**: `lib.rs:25-26`

```rust
#[cfg(any(feature = "localnet", feature = "localnet-mint-checked", test))]
pub const ADMIN_PUBKEY: Option<Pubkey> = None;  // No auth required
```

### Devnet

**Source Code**: `lib.rs:28-29`

```rust
#[cfg(all(feature = "devnet", not(any(feature = "localnet", feature = "localnet-mint-checked", test))))]
pub const ADMIN_PUBKEY: Option<Pubkey> = Some(pubkey!("97rSMQUukMDjA7PYErccyx7ZxbHvSDaeXp2ig5BwSrTf"));
```

### Mainnet

**Source Code**: `lib.rs:31-32`

```rust
#[cfg(not(any(feature = "localnet", feature = "localnet-mint-checked", feature = "devnet", test)))]
pub const ADMIN_PUBKEY: Option<Pubkey> = Some(pubkey!("AWexibGxNFKTa1b5R5MN4PJr9HWnWRwf8EW9g8cLx3dM"));
```

**Note**: Mainnet admin is a Squads multisig.

---

## Feature Flags

### ALLOW_ALL_SPL_TOKENS

**Source Code**: `lib.rs:34-38`

```rust
#[cfg(any(feature = "localnet", test))]
pub const ALLOW_ALL_SPL_TOKENS: bool = true;

#[cfg(not(any(feature = "localnet", test)))]
pub const ALLOW_ALL_SPL_TOKENS: bool = false;
```

### Feature Flag Matrix

| Feature | `ADMIN_PUBKEY` | `ALLOW_ALL_SPL_TOKENS` | Use Case |
|---------|----------------|------------------------|----------|
| `localnet` | None | true | Development/testing |
| `localnet-mint-checked` | None | false | Development with mint checks |
| `devnet` | `97r...Tf` | false | Staging environment |
| mainnet (default) | `AWex...dM` | false | Production |

---

## Allowed SPL Tokens

### Devnet Tokens

**Source Code**: `lib.rs:40-49`

```rust
#[cfg(feature = "devnet")]
pub const ALLOWED_TOKENS: &[Pubkey] = &[
    pubkey!("4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU"), // USDC
    pubkey!("EcFc2cMyZxaKBkFK1XooxiyDyCPneLXiMwSJiVY6eTad"), // USDT
    pubkey!("6zxkY8UygHKBf64LJDXnzcYr9wdvyqScmj7oGPBFw58Z"), // ORE
    pubkey!("Vu3Lcx3chdCHmy9KCCdd19DdJsLejHAZxm1E1bTgE16"),  // ZEC
    pubkey!("5MvqBFU5zeHaEfRuAFW2RhqidHLb7Ejsa6sUwPQQXcj1"), // stORE
    pubkey!("Fv7iYNEmq277whRwAFbCqNY3Qz9r73gwDRLrw5yiNmtf"), // jlUSDC
    pubkey!("8wBeZG358JQxdsPUVaRJY1viRPkx8Auoh8NvpFscbQka")  // jlWSOL
];
```

### Mainnet Tokens

**Source Code**: `lib.rs:51-60`

```rust
#[cfg(not(feature = "devnet"))]
pub const ALLOWED_TOKENS: &[Pubkey] = &[
    pubkey!("EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"), // USDC
    pubkey!("Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB"), // USDT
    pubkey!("oreoU2P8bN6jkk3jbaiVxYnG1dCXcYxwhwyK9jSybcp"), // ORE
    pubkey!("A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS"), // ZEC
    pubkey!("sTorERYB6xAZ1SSbwpK3zoK2EEwbBrc7TZAzg1uCGiH"), // stORE
    pubkey!("9BEcn9aPEmhSPbPQeFGjidRiEKki46fVQDyPpSQXPA2D"), // jlUSDC
    pubkey!("2uQsyo1fXXQkDtcpXnLofWy88PxcvnfH2L8FPSE62FVU")  // jlWSOL
];
```

### Token List Summary

| Token | Mainnet Mint | Devnet Mint |
|-------|--------------|-------------|
| USDC | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` | `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU` |
| USDT | `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` | `EcFc2cMyZxaKBkFK1XooxiyDyCPneLXiMwSJiVY6eTad` |
| ORE | `oreoU2P8bN6jkk3jbaiVxYnG1dCXcYxwhwyK9jSybcp` | `6zxkY8UygHKBf64LJDXnzcYr9wdvyqScmj7oGPBFw58Z` |
| ZEC | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | `Vu3Lcx3chdCHmy9KCCdd19DdJsLejHAZxm1E1bTgE16` |
| stORE | `sTorERYB6xAZ1SSbwpK3zoK2EEwbBrc7TZAzg1uCGiH` | `5MvqBFU5zeHaEfRuAFW2RhqidHLb7Ejsa6sUwPQQXcj1` |
| jlUSDC | `9BEcn9aPEmhSPbPQeFGjidRiEKki46fVQDyPpSQXPA2D` | `Fv7iYNEmq277whRwAFbCqNY3Qz9r73gwDRLrw5yiNmtf` |
| jlWSOL | `2uQsyo1fXXQkDtcpXnLofWy88PxcvnfH2L8FPSE62FVU` | `8wBeZG358JQxdsPUVaRJY1viRPkx8Auoh8NvpFscbQka` |

### SOL (Native)

```
SOL: 11111111111111111111111111111112 (System Program)
```

---

## Build Commands

### Localnet

```bash
anchor build
```

### Devnet

```bash
anchor build -- --features devnet
```

### Mainnet (Verifiable)

```bash
anchor build --verifiable
```

### Deploy Commands

```bash
# Devnet
anchor deploy --provider.cluster devnet

# Mainnet (verifiable)
anchor deploy --verifiable --provider.cluster mainnet
```

### Upgrade Authority

```bash
# Set upgrade authority to Squads multisig
solana program set-upgrade-authority <program_id> \
  --new-upgrade-authority AWexibGxNFKTa1b5R5MN4PJr9HWnWRwf8EW9g8cLx3dM \
  --provider.cluster mainnet
```

---

## Architecture Diagram Reference

For visual diagrams of deployment configuration, see:

**ARCHITECTURE.md → Section 12: Deployment & Network Configuration**

This section contains:
- Mermaid diagram showing program IDs
- Build and deployment commands
- Audit information

### Key Diagrams

1. **Program IDs**: Shows devnet and mainnet program IDs
2. **Deployment**: Shows build → deploy → authority transfer flow
3. **Audits**: Lists completed audit reports

---

## Next Steps

- **[10_FAQ.md](10_FAQ.md)** - Common developer questions about environments
