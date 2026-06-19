# 05. Merkle Tree Implementation

> Complete reference for the sparse Merkle tree implementation.

---

## Table of Contents

- [Merkle Tree Overview](#merkle-tree-overview)
- [initialize Function](#initialize-function)
- [append Function](#append-function)
- [is_known_root Function](#is_known_root-function)
- [Root History Management](#root-history-management)
- [Architecture Diagram Reference](#architecture-diagram-reference)

---

## Merkle Tree Overview

### Tree Parameters

| Parameter | Value | Source |
|-----------|-------|--------|
| Height | 26 | `lib.rs:23` |
| Max Capacity | 2^26 = 67,108,864 leaves | `merkle_tree.rs:35` |
| Root History Size | 100 | `lib.rs:80` |
| Hash Function | Poseidon | `lib.rs:2` |
| Field | BN254 | `lib.rs:5` |

### Sparse Merkle Tree Structure

```
Level 26: Root
Level 25: [hash0, hash1]
Level 24: [hash0, hash1, hash2, hash3]
...
Level 0:  [leaf0, leaf1, ..., leaf67M]
```

---

## initialize Function

**Source Code**: `merkle_tree.rs:9-24`

```rust
pub fn initialize<H: Hasher>(tree_account: &mut MerkleTreeAccount) -> Result<()> {
    let height = tree_account.height as usize;
    
    // Initialize empty subtrees
    let zero_bytes = H::zero_bytes();
    for i in 0..height {
        tree_account.subtrees[i] = zero_bytes[i];
    }

    // Set initial root
    let initial_root = H::zero_bytes()[height];
    tree_account.root = initial_root;
    tree_account.root_history[0] = initial_root;
    
    Ok(())
}
```

### What It Does

1. **Sets subtrees to zero bytes**: For each level 0..height, sets `subtrees[i] = zero_bytes[i]`
2. **Sets initial root**: `root = zero_bytes[height]`
3. **Sets root history**: `root_history[0] = initial_root`

### Zero Bytes Explanation

Poseidon hash has precomputed zero bytes for each level:
- `zero_bytes[0]` = hash of zero value
- `zero_bytes[1]` = hash of (zero, zero)
- `zero_bytes[2]` = hash of (zero_bytes[1], zero_bytes[1])
- ...
- `zero_bytes[26]` = root of empty tree

---

## append Function

**Source Code**: `merkle_tree.rs:26-77`

```rust
pub fn append<H: Hasher>(
    leaf: [u8; 32],
    tree_account: &mut MerkleTreeAccount,
) -> Result<Vec<[u8; 32]>> {
    let height = tree_account.height as usize;
    let root_history_size = tree_account.root_history_size as usize;
    
    // Check if tree is full before appending
    let max_capacity = 1u64 << height; // 2^height
    require!(
        tree_account.next_index < max_capacity,
        ErrorCode::MerkleTreeFull
    );

    let mut current_index = tree_account.next_index as usize;
    let mut current_level_hash = leaf;
    let mut left;
    let mut right;
    let mut proof: Vec<[u8; 32]> = vec![[0u8; 32]; height];

    for i in 0..height {
        let subtree = &mut tree_account.subtrees[i];
        let zero_byte = H::zero_bytes()[i];
        
        if current_index % 2 == 0 {
            left = current_level_hash;
            right = zero_byte;
            *subtree = current_level_hash;
            proof[i] = right;
        } else {
            left = *subtree;
            right = current_level_hash;
            proof[i] = left;
        }
        current_level_hash = H::hashv(&[&left, &right]).unwrap();
        current_index /= 2;
    }
    
    tree_account.root = current_level_hash;
    tree_account.next_index = tree_account.next_index
        .checked_add(1)
        .ok_or(ErrorCode::ArithmeticOverflow)?;
    
    let new_root_index = (tree_account.root_index as usize)
        .checked_add(1)
        .ok_or(ErrorCode::ArithmeticOverflow)? % root_history_size;
    tree_account.root_index = new_root_index as u64;
    tree_account.root_history[new_root_index] = current_level_hash;
    
    Ok(proof)
}
```

### Step-by-Step Explanation

#### 1. Check Tree Capacity (lines 33-39)

```rust
// Check if tree is full before appending
let max_capacity = 1u64 << height; // 2^height
require!(
    tree_account.next_index < max_capacity,
    ErrorCode::MerkleTreeFull
);
```

#### 2. Initialize Variables (lines 41-45)

```rust
let mut current_index = tree_account.next_index as usize;
let mut current_level_hash = leaf;
let mut left;
let mut right;
let mut proof: Vec<[u8; 32]> = vec![[0u8; 32]; height];
```

#### 3. Update Tree Level by Level (lines 47-63)

For each level 0..height:
- **If current_index is even**: 
  - `left = current_hash`, `right = zero_byte`
  - Update subtree: `*subtree = current_hash`
  - Proof: `proof[i] = right` (the zero hash)
- **If current_index is odd**:
  - `left = subtree`, `right = current_hash`
  - Proof: `proof[i] = left` (the subtree value)
- **Hash**: `current_level_hash = H::hashv(&[&left, &right]).unwrap()`
- **Move up**: `current_index /= 2`

#### 4. Update Root and Indices (lines 65-74)

```rust
tree_account.root = current_level_hash;
tree_account.next_index = tree_account.next_index
    .checked_add(1)
    .ok_or(ErrorCode::ArithmeticOverflow)?;

// Update root history circular buffer
let new_root_index = (tree_account.root_index as usize)
    .checked_add(1)
    .ok_or(ErrorCode::ArithmeticOverflow)? % root_history_size;
tree_account.root_index = new_root_index as u64;
tree_account.root_history[new_root_index] = current_level_hash;
```

### Example: Appending First Leaf

```
Initial state:
- subtrees = [zero0, zero1, ..., zero25]
- root = zero26

Append leaf0:
- Level 0: left=leaf0, right=zero0 → hash0 = Poseidon(leaf0, zero0)
- Level 1: left=hash0, right=zero1 → hash1 = Poseidon(hash0, zero1)
- ...
- Level 25: left=hash24, right=zero25 → hash25 = Poseidon(hash24, zero25)
- Root = hash25

Update:
- subtrees[0] = leaf0
- root = hash25
- root_history[0] = hash25
- next_index = 1
```

---

## is_known_root Function

**Source Code**: `merkle_tree.rs:79-105`

```rust
pub fn is_known_root(tree_account: &MerkleTreeAccount, root: [u8; 32]) -> bool {
    if root == [0u8; 32] {
        return false;
    }
    
    let root_history_size = tree_account.root_history_size as usize;
    let current_root_index = tree_account.root_index as usize;
    let mut i = current_root_index;
    
    loop {
        if root == tree_account.root_history[i] {
            return true;
        }
        
        if i == 0 {
            i = root_history_size - 1;
        } else {
            i -= 1;
        }
        
        if i == current_root_index {
            break;
        }
    }
    
    false
}
```

### Circular Buffer Traversal

The function searches through the root history circularly:

1. **Start at current_root_index** (most recent root)
2. **Compare with each root** in history
3. **Move backward** (wrapping around at 0)
4. **Stop when loop completes** (back to start)

### Example

```
root_history = [root99, root0, root1, root2, ..., root98]
root_index = 2 (points to root2, the most recent)

Search order:
1. root_history[2] = root2 (current)
2. root_history[1] = root1
3. root_history[0] = root0
4. root_history[99] = root99
5. root_history[98] = root98
...
100. root_history[3] = root3 (oldest)
```

---

## Root History Management

### Circular Buffer Implementation

**Size**: 100 roots (hardcoded)

**Index Tracking**:
- `root_index`: Points to most recently written root
- Increments by 1 after each append
- Wraps around at 99 → 0

### Root History Update

```rust
// merkle_tree.rs:70-74
let new_root_index = (tree_account.root_index as usize)
    .checked_add(1)
    .ok_or(ErrorCode::ArithmeticOverflow)? % root_history_size;
tree_account.root_index = new_root_index as u64;
tree_account.root_history[new_root_index] = current_level_hash;
```

### Purpose

- **Rollback protection**: Prevents using old roots from pre-image collision attacks
- **Recent validity**: Ensures proof is within valid commitment range
- **Historical context**: Allows verifying recent transactions

---

## Architecture Diagram Reference

For visual diagrams of Merkle tree implementation, see:

**ARCHITECTURE.md → Section 7: ZK Circuit Architecture**

This section contains:
- Mermaid diagram showing MerkleProof template
- 26-level Poseidon SMT proof verification
- Circuit constraints for Merkle proof validation

### Key Diagrams

1. **MerkleProof Template**: Shows 26-level verification
2. **Root History**: Circular buffer visualization
3. **Append Operation**: How new leaves are added

---

## Next Steps

- **[04_ZK_CIRCUIT.md](04_ZK_CIRCUIT.md)** - Understand how Merkle proofs are verified in ZK
- **[06_CPI_PATTERNS.md](06_CPI_PATTERNS.md)** - See how Merkle tree is used in transactions
