# Privacy Cash — Account State Architecture

> Comprehensive architecture diagram of all on-chain accounts, instruction data structures, their relationships, and connections to instructions.
> All data verified against source code: `anchor/programs/zkcash/src/`.

---

## 1. High-Level Account Architecture

This diagram shows how accounts are organized by role, ownership, and authority relationships.

```mermaid
graph TB
    subgraph PROGRAM["On-Chain Program"]
        direction TB
        MT["MerkleTreeAccount<br/>4,128 bytes data<br/>26 levels, 100 root history<br/>Sparse Merkle tree state"]
        TTA["TreeTokenAccount<br/>33 bytes data<br/>SOL pool vault<br/>Lamports in account balance"]
        GCFG["GlobalConfig<br/>39 bytes data<br/>Fee rates + Authority<br/>PDA signer for SPL transfers"]
        NF["NullifierAccount ×2<br/>1 byte each<br/>Double-spend prevention<br/>Existence = spent"]
        ATA["Tree ATA<br/>165 bytes (SPL TokenAccount)<br/>SPL token pool vault<br/>Created per mint"]
        NFC["NullifierCrossCheck ×2<br/>SystemAccount refs (read-only)<br/>Prevent nullifier swap attacks<br/>Seeds swapped from NF pair<br/>PDA-validated, not ownership-checked"]
    end

    subgraph SOL["SOL Pool (transact)"]
        direction TB
        MT --- TTA
    end

    subgraph SPL["SPL Pool (transact_spl)"]
        direction TB
        MT2["MerkleTreeAccount<br/>seeds: ['merkle_tree', mint]"]
        MT2 --- ATA
    end

    subgraph AUTHORITY["GlobalConfig Authority"]
        direction TB
        GCFG -->|"authority PDA signs"| ATA
        GCFG -->|"authority PDA signs"| feeATA["fee_recipient_ata"]
    end

    subgraph NULLIFIER["4-PDA Cross-Check"]
        direction TB
        NF0["nullifier0<br/>seeds: ['nullifier0', nf[0]]<br/>Owner: Program"]
        NF1["nullifier1<br/>seeds: ['nullifier1', nf[1]]<br/>Owner: Program"]
        NF2["nullifier2 (cross-check)<br/>seeds: ['nullifier0', nf[1]]<br/>Owner: Expected SystemProgram"]
        NF3["nullifier3 (cross-check)<br/>seeds: ['nullifier1', nf[0]]<br/>Owner: Expected SystemProgram"]

        NF0 -- "swapped seeds<br/>prevent swap attacks" --> NF2
        NF1 -- "swapped seeds<br/>prevent swap attacks" --> NF3
    end

    style PROGRAM fill:#e8f5e9,stroke:#2e7d32
    style SOL fill:#e3f2fd,stroke:#1565c0
    style SPL fill:#e3f2fd,stroke:#1565c0
    style AUTHORITY fill:#fff3e0,stroke:#f57c00
    style NULLIFIER fill:#fce4ec,stroke:#c62828
```

---

## 2. Comprehensive Class Diagram

All on-chain account structs with fields, types, sizes, PDA seeds, and instruction data structures.

```mermaid
classDiagram
    class MerkleTreeAccount {
        +Pubkey authority
        +u64 next_index
        +[u8;32] subtrees[26]
        +[u8;32] root
        +[u8;32] root_history[100]
        +u64 root_index
        +u64 max_deposit_amount
        +u8 height
        +u8 root_history_size
        +u8 bump
        +[u8;5] _padding
        +Size: 4,128 bytes data
        +Seeds: ["merkle_tree"] or ["merkle_tree", mint]
        +Owner: Program
    }
    note for MerkleTreeAccount "Zero-copy layout required\nHeight: 26 levels\nMax capacity: 2^26 = 67,108,864 leaves\nRoot history: 100 recent roots (hardcoded)"

    class TreeTokenAccount {
        +Pubkey authority
        +u8 bump
        +Size: 33 bytes data
        +Seeds: ["tree_token"]
        +Owner: Program
    }
    note for TreeTokenAccount "SOL pool vault\nLamports stored in account balance\nNot a SPL TokenAccount"

    class GlobalConfig {
        +Pubkey authority
        +u16 deposit_fee_rate
        +u16 withdrawal_fee_rate
        +u16 fee_error_margin
        +u8 bump
        +Size: 39 bytes data
        +Seeds: ["global_config"]
        +Owner: Program
    }
    note for GlobalConfig "Authority for SPL token transfers\nFee rates in basis points (0-10000)\nDefault: deposit=0, withdrawal=25, margin=500"

    class NullifierAccount {
        +u8 bump
        +Size: 1 byte data
        +Seeds: ["nullifier0", nf[0]] or ["nullifier1", nf[1]]
        +Owner: Program
    }
    note for NullifierAccount "Existence = spent\nInit fails if account already exists\nPayer: signer"

    class NullifierCrossCheck {
        <<SystemAccount>>
        No data fields
        +Seeds: ["nullifier0", nf[1]] or ["nullifier1", nf[0]]
        +Owner: Expected SystemProgram (not enforced in code)
    }
    note for NullifierCrossCheck "4-PDA cross-check pattern\nRead-only reference\nPrevents nullifier swap attacks\nPDA seed validation only (no ownership check)\nSystemAccount type, owner not explicitly constrained"

    class TreeATA {
        <<SPL TokenAccount>>
        Standard SPL TokenAccount fields
        +Size: 165 bytes
        +Authority: GlobalConfig PDA
        +Owner: Token Program
    }
    note for TreeATA "SPL token pool vault\nCreated via init_if_needed\nMint: varies per token"

    class Proof {
        +[u8;64] proof_a
        +[u8;128] proof_b
        +[u8;64] proof_c
        +[u8;32] root
        +[u8;32] public_amount
        +[u8;32] ext_data_hash
        +[u8;32] input_nullifiers[2]
        +[u8;32] output_commitments[2]
        +Size: 480 bytes
        +Used by: transact, transact_spl
    }
    note for Proof "All public inputs are BE 32-byte arrays\nproof_a is G1 point (negated)\nproof_b is G2 point\nproof_c is G1 point"

    class ExtData {
        +Pubkey recipient
        +i64 ext_amount
        +u64 fee
        +Pubkey fee_recipient
        +Pubkey mint_address
        +Size: 112 bytes
        +Used by: reconstructed on-chain
    }
    note for ExtData "Reconstructed from ExtDataMinified\n+ context accounts (recipient, fee_recipient)\nSOL mint: 11111111111111111111111111111112"

    class ExtDataMinified {
        +i64 ext_amount
        +u64 fee
        +Size: 16 bytes
        +Used by: transact, transact_spl
    }
    note for ExtDataMinified "Submitted by client\nRecipient/mint derived from context accounts"

    class CompleteExtData {
        +Pubkey recipient
        +i64 ext_amount
        +Vec~u8~ encrypted_output1
        +Vec~u8~ encrypted_output2
        +u64 fee
        +Pubkey fee_recipient
        +Pubkey mint_address
        +Size: 120 + N + M bytes (variable)
        +Used by: SHA-256 hash for ext_data_hash
    }
    note for CompleteExtData "Field order: recipient, ext_amount,\nencrypted_output1, encrypted_output2,\nfee, fee_recipient, mint_address\nBorsh serialization, SHA-256 hash\n(Locally defined in calculate_complete_ext_data_hash)"

    MerkleTreeAccount <|-- TreeTokenAccount : paired with (SOL pool)
    MerkleTreeAccount <|-- TreeATA : paired with (SPL pool)
    GlobalConfig --> TreeATA : authority PDA signs
    NullifierAccount -- NullifierCrossCheck : 4-PDA cross-check pair
    Proof --> MerkleTreeAccount : output_commitments appended as leaves
    Proof --> NullifierAccount : input_nullifiers used as seeds for init
    CompleteExtData ..> Proof : SHA-256 hash == proof.ext_data_hash
    ExtDataMinified ..> ExtData : reconstructed with context accounts
```

---

## 3. Account Properties Reference

| Account | Data Bytes | Total Bytes | Owner | PDA Seeds | is_signer | is_writable | Created By |
|---------|-----------|-------------|-------|-----------|-----------|-------------|------------|
| `MerkleTreeAccount` | 4,128 | **4,136** | Program | `["merkle_tree"]` or `["merkle_tree", mint]` | No | Yes | `initialize`, `initialize_tree_account_for_spl_token` |
| `TreeTokenAccount` | 33 | **41** | Program | `["tree_token"]` | No | Yes | `initialize` |
| `GlobalConfig` | 39 | **47** | Program | `["global_config"]` | No | Yes | `initialize` |
| `NullifierAccount` | 1 | **9** | Program | `["nullifier0/1", nf]` | No | Yes | `transact`, `transact_spl` |
| `Tree ATA` | 165 | **165** | Token Program | ATA of (global_config, mint) | No | Yes | `transact_spl` (init_if_needed) |
| `NullifierCrossCheck` | 0 (ref) | **0** | Expected uninitialized | `["nullifier0/1", nf_swap]` | No | No | — (read-only reference) |

**Notes:**
- Total bytes includes 8-byte Anchor discriminator (sha256("account:StructName")[..8]) for custom program accounts (MerkleTreeAccount, TreeTokenAccount, GlobalConfig, NullifierAccount). Tree ATA is a standard SPL TokenAccount (165 bytes, no Anchor discriminator).
- NullifierAccount is created per input UTXO (2 per transaction)
- NullifierCrossCheck is PDA-validated only; expected to be an uninitialized account (no ownership enforcement in code)
- TreeATA is created once per SPL token type

---

## 4. Account Read/Modify Matrix

| Instruction | `MerkleTreeAccount` | `TreeTokenAccount` | `GlobalConfig` | `NullifierAccount` | `Tree ATA` |
|-------------|-------------------|--------------------|----------------|--------------------|------------|
| `initialize` | **Create** (write) | **Create** (write) | **Create** (write) | — | — |
| `initialize_tree_account_for_spl_token` | **Create** (write) | — | Read | — | — |
| `transact` | Read + **Append** (2 leaves) | Read + **Transfer** (SOL) | Read | **Create** ×2 + Cross-check ×2 | — |
| `transact_spl` | Read + **Append** (2 leaves) | — | Read + **PDA Sign** | **Create** ×2 + Cross-check ×2 | Create + **Transfer** (SPL) |
| `update_deposit_limit` | **Write** max_deposit_amount | — | — | — | — |
| `update_deposit_limit_for_spl_token` | **Write** max_deposit_amount | — | — | — | — |
| `update_global_config` | — | — | **Write** fee rates | — | — |

---

## 5. PDA Seed Derivation Reference

### MerkleTreeAccount

```
SOL Tree:  seeds = [b"merkle_tree"]
SPL Tree:  seeds = [b"merkle_tree", mint.key().as_ref()]
Bump:      tree_account.load()?.bump (stored in account)
```

### TreeTokenAccount

```
seeds = [b"tree_token"]
Bump:   tree_token_account.bump (stored in account)
```

### GlobalConfig

```
seeds = [b"global_config"]
Bump:   global_config.bump (stored in account)
```

### NullifierAccount

```
nullifier0:  seeds = [b"nullifier0", proof.input_nullifiers[0].as_ref()]
nullifier1:  seeds = [b"nullifier1", proof.input_nullifiers[1].as_ref()]
Bump:        Anchor auto-derived from seeds
```

### NullifierCrossCheck (read-only reference)

```
nullifier2 (cross-check):  seeds = [b"nullifier0", proof.input_nullifiers[1].as_ref()]
nullifier3 (cross-check):  seeds = [b"nullifier1", proof.input_nullifiers[0].as_ref()]
Bump:                      Anchor auto-derived from seeds
```

---

## 6. Account Connection Map

This diagram shows how accounts connect through data flow and authority relationships.

```mermaid
graph LR
    subgraph SOL_FLOW["SOL Flow (transact)"]
        direction TB
        SIGNER["User (signer)"] -->|"SOL deposit"| TTA["TreeTokenAccount<br/>41 bytes"]
        TTA -->|"SOL withdrawal<br/>(direct lamports)"| RECIPIENT["Recipient"]
        TTA -->|"fee transfer<br/>(direct lamports)"| FEE_RECIPIENT["fee_recipient_account"]
    end

    subgraph SPL_FLOW["SPL Flow (transact_spl)"]
        direction TB
        USER_ATA["User's TokenAccount"] -->|"SPL deposit"| TREE_ATA["Tree ATA<br/>165 bytes"]
        TREE_ATA -->|"SPL withdrawal<br/>(PDA signs)"| RECIPIENT_ATA["recipient_token_account"]
        TREE_ATA -->|"SPL fee<br/>(PDA signs)"| FEE_ATA["fee_recipient_ata"]
    end

    subgraph MT_FLOW["Merkle Tree Flow"]
        direction TB
        PROOF["Proof"] -->|"output_commitments[0]"| MT["MerkleTreeAccount<br/>4,128 bytes"]
        PROOF -->|"output_commitments[1]"| MT
        MT -->|"root_history"| ROOT_CHECK["is_known_root()"]
    end

    subgraph NF_FLOW["Nullifier Flow"]
        direction TB
        PROOF2["Proof"] -->|"input_nullifiers[0]"| NF0["nullifier0<br/>(init)"]
        PROOF2 -->|"input_nullifiers[1]"| NF1["nullifier1<br/>(init)"]
        PROOF2 -->|"input_nullifiers[1]"| NF2["nullifier2<br/>(cross-check)"]
        PROOF2 -->|"input_nullifiers[0]"| NF3["nullifier3<br/>(cross-check)"]
    end

    subgraph AUTH_FLOW["Authority Flow"]
        direction TB
        GCFG["GlobalConfig"] -->|"authority PDA"| TREE_ATA
        GCFG -->|"authority PDA"| FEE_ATA
    end

    style SOL_FLOW fill:#e3f2fd,stroke:#1565c0
    style SPL_FLOW fill:#e8f5e9,stroke:#2e7d32
    style MT_FLOW fill:#fff3e0,stroke:#f57c00
    style NF_FLOW fill:#fce4ec,stroke:#c62828
    style AUTH_FLOW fill:#f3e5f5,stroke:#7b1fa2
```

---

## 7. Instruction Data Struct Reference

### Proof (480 bytes — instruction argument)

All fields are big-endian 32-byte arrays.

```
Offset  Size   Field              Encoding
──────  ─────  ─────────────────  ─────────────────────────
0       64     proof_a            G1 point (negated, BE)
64      128    proof_b            G2 point
192     64     proof_c            G1 point
256     32     root               BE field element
288     32     public_amount      BE field element
320     32     ext_data_hash      BE field element
352     64     input_nullifiers   [2][32] BE field elements
416     64     output_commitments [2][32] BE field elements
──────  ─────  ─────────────────  ─────────────────────────
Total:  480 bytes
```

**Used by:** `transact`, `transact_spl`

---

### ExtData (112 bytes — reconstructed on-chain)

Reconstructed from `ExtDataMinified` + context accounts (recipient, fee_recipient, mint).

```
Offset  Size   Field              Encoding
──────  ─────  ─────────────────  ─────────────────────────
0       32     recipient          Pubkey
32      8      ext_amount         i64 LE
40      8      fee                u64 LE
48      32     fee_recipient      Pubkey
80      32     mint_address       Pubkey (SOL = 111...12)
──────  ─────  ─────────────────  ─────────────────────────
Total:  112 bytes
```

**Reconstructed from:** `ExtDataMinified` + context accounts (recipient, fee_recipient_account, mint)

---

### ExtDataMinified (16 bytes — submitted by client)

Only `ext_amount` and `fee` are submitted; recipient/mint are derived from transaction accounts.

```
Offset  Size   Field              Encoding
──────  ─────  ─────────────────  ─────────────────────────
0       8      ext_amount         i64 LE
8       8      fee                u64 LE
──────  ─────  ─────────────────  ─────────────────────────
Total:  16 bytes
```

**Used by:** `transact`, `transact_spl`

---

### CompleteExtData (variable — hashed for ext_data_hash)

This struct is Borsh-serialized and SHA-256 hashed. The hash is compared against `proof.ext_data_hash`.

```
Offset  Size      Field              Encoding
──────  ──────    ─────────────────  ─────────────────────────
0       32        recipient          Pubkey
32      8         ext_amount         i64 LE
40      4+N       encrypted_output1  Vec<u8> (4-byte LE length prefix + N bytes)
44+N    4+M       encrypted_output2  Vec<u8> (4-byte LE length prefix + M bytes)
48+N+M  8         fee                u64 LE
56+N+M  32        fee_recipient      Pubkey
88+N+M  32        mint_address       Pubkey
──────  ──────    ─────────────────  ─────────────────────────
Total:  120 + N + M bytes (variable due to Vec<u8> fields)
```

**Note:** Field order differs from `ExtData` — encrypted outputs are included, fee comes after encrypted outputs.

**Hash comparison:** `Fr::from_le_bytes_mod_order(calculated_hash) == Fr::from_be_bytes_mod_order(proof.ext_data_hash)`

---

## 8. Byte Layout Reference

### MerkleTreeAccount Zero-Copy Layout (4,128 + 8 = 4,136 bytes)

```
Offset  Size    Field              Encoding
──────  ──────  ─────────────────  ─────────────────────────
0       8       discriminator      sha256("account:MerkleTreeAccount")[..8]
8       32      authority          Pubkey
40      8       next_index         u64 LE
48      832     subtrees           [26][32] BE hashes
880     32      root               [32] BE hash
912     3200    root_history       [100][32] BE hashes
4112    8       root_index         u64 LE
4120    8       max_deposit_amount u64 LE
4128    1       height             u8 = 26
4129    1       root_history_size  u8 = 100
4130    1       bump               u8
4131    5       _padding           zeros (alignment)
──────  ──────  ─────────────────  ─────────────────────────
Total:  4,136 bytes (with discriminator)
```

---

### TreeTokenAccount Layout (33 + 8 = 41 bytes)

```
Offset  Size    Field              Encoding
──────  ──────  ─────────────────  ─────────────────────────
0       8       discriminator      sha256("account:TreeTokenAccount")[..8]
8       32      authority          Pubkey
40      1       bump               u8
──────  ──────  ─────────────────  ─────────────────────────
Total:  41 bytes (with discriminator)
```

---

### GlobalConfig Layout (39 + 8 = 47 bytes)

```
Offset  Size    Field              Encoding
──────  ──────  ─────────────────  ─────────────────────────
0       8       discriminator      sha256("account:GlobalConfig")[..8]
8       32      authority          Pubkey
40      2       deposit_fee_rate   u16 LE (basis points)
42      2       withdrawal_fee_rate u16 LE (basis points)
44      2       fee_error_margin   u16 LE (basis points)
46      1       bump               u8
──────  ──────  ─────────────────  ─────────────────────────
Total:  47 bytes (with discriminator)
```

---

### NullifierAccount Layout (1 + 8 = 9 bytes)

```
Offset  Size    Field              Encoding
──────  ──────  ─────────────────  ─────────────────────────
0       8       discriminator      sha256("account:NullifierAccount")[..8]
8       1       bump               u8
──────  ──────  ─────────────────  ─────────────────────────
Total:  9 bytes (with discriminator)
```

---

### Tree ATA (Standard SPL TokenAccount, 165 bytes)

Standard SPL TokenAccount structure (`#[repr(C)]`). No custom fields.

```
Offset  Size    Field              Encoding
──────  ──────  ─────────────────  ─────────────────────────
0       32      mint               Pubkey
32      32      owner              Pubkey (GlobalConfig PDA)
64      8       amount             u64 LE
72      36      delegate           COption<Pubkey> (4B tag + 32B Pubkey)
108     1       state              AccountState (u8 enum)
109     12      is_native          COption<u64> (4B tag + 8B u64)
121     8       delegated_amount   u64 LE
129     36      close_authority    COption<Pubkey> (4B tag + 32B Pubkey)
──────  ──────  ─────────────────  ─────────────────────────
Total:  165 bytes
```

**Owner field (= authority):** GlobalConfig PDA (`["global_config", bump]`)
**Account owner:** Token Program

---

## 9. Account Lifecycle Flows

### Initialize Flow

```
initialize() instruction:
├── Creates MerkleTreeAccount (seeds: ["merkle_tree"])
│   ├── authority = signer.key()
│   ├── next_index = 0
│   ├── root = Poseidon::zero_bytes()[26]
│   ├── root_history[0] = initial_root
│   ├── height = 26
│   └── root_history_size = 100
├── Creates TreeTokenAccount (seeds: ["tree_token"])
│   ├── authority = signer.key()
│   └── bump = ctx.bumps.tree_token_account
└── Creates GlobalConfig (seeds: ["global_config"])
    ├── authority = signer.key()
    ├── deposit_fee_rate = 0 (0%)
    ├── withdrawal_fee_rate = 25 (0.25%)
    ├── fee_error_margin = 500 (5%)
    └── bump = ctx.bumps.global_config
```

### Initialize SPL Tree Flow

```
initialize_tree_account_for_spl_token() instruction:
├── Creates MerkleTreeAccount (seeds: ["merkle_tree", mint])
│   ├── authority = signer.key()
│   ├── next_index = 0
│   ├── root = Poseidon::zero_bytes()[26]
│   ├── root_history[0] = initial_root
│   ├── height = 26
│   ├── root_history_size = 100
│   └── max_deposit_amount = user-specified
└── Validates mint in ALLOWED_TOKENS
```

### Transact (SOL) Flow

```
transact() instruction:
├── Reads MerkleTreeAccount (load_mut)
├── Reads GlobalConfig
├── Creates NullifierAccount ×2 (init)
│   ├── nullifier0: seeds = ["nullifier0", nf[0]]
│   └── nullifier1: seeds = ["nullifier1", nf[1]]
├── Reads NullifierCrossCheck ×2 (SystemAccount)
│   ├── nullifier2: seeds = ["nullifier0", nf[1]]
│   └── nullifier3: seeds = ["nullifier1", nf[0]]
├── Modifies TreeTokenAccount
│   ├── Deposit: SystemProgram::Transfer → TreeTokenAccount
│   └── Withdrawal: Direct lamport manipulation ← TreeTokenAccount
├── Appends 2 commitments to MerkleTreeAccount
│   ├── MerkleTree::append(proof.output_commitments[0])
│   └── MerkleTree::append(proof.output_commitments[1])
└── Emits CommitmentData × 2
```

### Transact SPL Flow

```
transact_spl() instruction:
├── Reads MerkleTreeAccount (load_mut)
├── Reads GlobalConfig
├── Creates NullifierAccount ×2 (init)
├── Reads NullifierCrossCheck ×2 (SystemAccount)
├── Creates Tree ATA (init_if_needed)
│   ├── authority = GlobalConfig PDA
│   └── mint = token mint
├── Transfers SPL tokens
│   ├── Deposit: Token::Transfer → Tree ATA
│   ├── Withdrawal: Token::Transfer ← Tree ATA (GlobalConfig signs)
│   └── Fee: Token::Transfer ← Tree ATA (GlobalConfig signs)
├── Appends 2 commitments to MerkleTreeAccount
└── Emits SplCommitmentData × 2 (includes mint_address)
```

### Admin Flows

```
update_deposit_limit() instruction:
└── Modifies MerkleTreeAccount.max_deposit_amount

update_deposit_limit_for_spl_token() instruction:
└── Modifies MerkleTreeAccount.max_deposit_amount

update_global_config() instruction:
└── Modifies GlobalConfig (deposit_fee_rate, withdrawal_fee_rate, fee_error_margin)
```

---

## 10. Events

### CommitmentData (emitted by `transact`)

```rust
pub struct CommitmentData {
    pub index: u64,           // next_index at time of append
    pub commitment: [u8; 32], // Poseidon(amount, pubKey, blinding, mintAddress)
    pub encrypted_output: Vec<u8>, // encrypted data for recipient
}
```

### SplCommitmentData (emitted by `transact_spl`)

```rust
pub struct SplCommitmentData {
    pub index: u64,           // next_index at time of append
    pub mint_address: Pubkey, // SPL token mint
    pub commitment: [u8; 32], // Poseidon(amount, pubKey, blinding, mintAddress)
    pub encrypted_output: Vec<u8>, // encrypted data for recipient
}
```
