# Developer Reference

> Comprehensive documentation for Privacy Cash (ZK Cash) protocol on Solana.

---

## Overview

This folder contains everything you need to understand, build with, or port Privacy Cash:

| Document | Purpose |
|----------|---------|
| **ARCHITECTURE.md** | Complete protocol architecture with Mermaid diagrams |
| **INSTRUCTION_DOCUMENTATION.md** | Line-by-line technical reference for all source files |
| **00_OVERVIEW.md** | Protocol overview and tech stack |
| **01_ACCOUNTS.md** | Account structures, PDA seeds, sizes, ownership |
| **02_INSTRUCTIONS.md** | All 7 instructions with account structs and state changes |
| **03_SECURITY.md** | Security model, nullifier mechanism, access control |
| **04_ZK_CIRCUIT.md** | Groth16 verification, field arithmetic, endianness |
| **05_MERKLE_TREE.md** | Sparse Merkle tree implementation |
| **06_CPI_PATTERNS.md** | Cross-program invocations (System, Token, ATA) |
| **07_ENVIRONMENTS.md** | Program IDs, feature flags, allowed tokens |
| **08_ENDIANNES.md** | LE vs BE reference, conversion points |
| **09_ERRORS.md** | ErrorCode enum, common failure modes |
| **10_FAQ.md** | Developer Q&A (30+ questions) |

---

## Quick Start

1. **New to Privacy Cash?** Start with **00_OVERVIEW.md**
2. **Building an integration?** Read **01_ACCOUNTS.md** and **02_INSTRUCTIONS.md**
3. **Porting to Pinocchio?** See **03_SECURITY.md**, **04_ZK_CIRCUIT.md**, and **05_MERKLE_TREE.md**
4. **Debugging errors?** Check **09_ERRORS.md**
5. **Understanding endianness?** See **08_ENDIANNES.md**

---

## Source Code Reference

All documentation references source code lines in:
```
anchor/programs/zkcash/src/
├── lib.rs              # 954 lines — Core program, instructions, accounts
├── groth16.rs          # 186 lines — Groth16 verifier
├── merkle_tree.rs      # 105 lines — Sparse Merkle tree
├── utils.rs            # 330 lines — Utilities, hash, verification
└── errors.rs           # Error definitions
```

---

## Protocol Summary

| Property | Value |
|----------|-------|
| Protocol | Privacy Cash (ZK Cash) |
| Chain | Solana |
| Framework | Anchor 0.31.0 |
| ZK System | Groth16 with BN254 |
| Hash Functions | Poseidon (Merkle tree), SHA-256 (ext_data_hash), Keccak256 (keys) |
| Token Support | SOL + 7 SPL tokens |
| Program IDs | Devnet: `ATZj4jZ4FFzkvAcvk27DW9GRkgSbFnHo49fKKPQXU7VS` |
| Program IDs | Mainnet: `9fhQBbumKEFuXtMBDw8AaQyAjCorLGJQiS3skWZdQyQD` |

---

## Instructions

| # | Instruction | Purpose |
|---|-------------|---------|
| 1 | `initialize` | Create global config PDA |
| 2 | `initialize_tree_account_for_spl_token` | Create tree for SPL token |
| 3 | `transact` | SOL privacy transaction (deposit/withdraw) |
| 4 | `transact_spl` | SPL privacy transaction (deposit/withdraw) |
| 5 | `update_deposit_limit` | Update SOL deposit limit |
| 6 | `update_deposit_limit_for_spl_token` | Update SPL deposit limit |
| 7 | `update_global_config` | Update fee rates and admin |

---

## Audits

| Auditor | Report |
|---------|--------|
| Accretion | [Link](https://github.com/Accretio/accretelabs-audit-zkCash/blob/main/Accretio%20-%20ZkCash%20Final%20Report.pdf) |
| HashCloak | [Link](https://docs.google.com/viewer?url=https://github.com/HashCloak/aura-zkcash-audit/raw/main/zkcash-audit-report.pdf) |
| Zigtur | [Link](https://github.com/zigtur/audits-reports/blob/main/ZKCash%20by%20Zigtur.pdf) |
| Kriko | [Link](https://github.com/0xKriko/audits/blob/main/ZK%20Cash%20Audit%20Report.pdf) |
| Sherlock | [Link](https://audits.sherlock.xyz/watson/contests/320) |
| Veridise | [Link](https://github.com/veridise-audits/zkCash-report/blob/main/Privacy%20Cash%20by%20Veridise.pdf) |

---

## Additional Resources

- **Architecture Mermaid Diagrams**: See ARCHITECTURE.md sections 1-15
- **Line-by-Line Reference**: See INSTRUCTION_DOCUMENTATION.md
- **Porting Plan**: See `/PINOCCHIO_PORTING_PLAN.md`
- **Circuit Artifacts**: See `/artifacts/circuits/`
