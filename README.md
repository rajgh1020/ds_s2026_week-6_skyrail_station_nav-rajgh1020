[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/mHMwxQwH)
# Weekly Coding #5: Skyrail Station Navigator

## Summary
This program implements core binary tree operations for the Skyrail Transit Team's route-planning system.
It supports three tree traversal strategies — preorder, inorder, and postorder — used to visit every node in a station map tree.
It also implements binary search tree (BST) search and insert operations used to manage integer station IDs.
All functions handle edge cases such as empty trees, single-node trees, and duplicate insertions.

---

## Approach
- **Preorder traversal:** Recursively visit the current node first, then recurse into the left subtree, then the right. Base case: return `[]` when `root` is `None`.
- **Inorder traversal:** Recursively visit the left subtree first, then the current node, then the right subtree. Same base case.
- **Postorder traversal:** Recursively visit both subtrees before the current node (left, right, node). Same base case.
- **BST search (`bst_contains`):** Compare the target to the current node's value. If equal, return `True`. If smaller, recurse left; if larger, recurse right. Return `False` when a `None` node is reached.
- **BST insert (`bst_insert`):** If the tree is empty, create and return a new `TreeNode`. If the value equals the current node's value, return the node unchanged (duplicate rule). Otherwise recurse left or right based on comparison and return the (possibly updated) root.

---

## Complexity

### `preorder_values`
- **Time:** O(n)
- **Space:** O(n)
- **Why:** Every node is visited exactly once, so the work is proportional to the number of nodes. The output list also grows to size n, and the recursion stack can reach depth equal to the height of the tree (O(n) in the worst case for a skewed tree, O(log n) for a balanced tree). Total space is O(n) for the output.

### `inorder_values`
- **Time:** O(n)
- **Space:** O(n)
- **Why:** Same reasoning as preorder — every node is visited once and every value is added to the output list. The traversal order is different but the cost is identical.

### `postorder_values`
- **Time:** O(n)
- **Space:** O(n)
- **Why:** Again, every node is visited once. The recursive call stack and output list together use O(n) space.

### `bst_contains`
- **Time:** O(h), where h is the height of the tree (O(log n) balanced, O(n) worst-case skewed)
- **Space:** O(h) for the recursion stack
- **Why:** At each step the algorithm eliminates one subtree entirely, so it only follows one path from root to a leaf (or a match). For a balanced BST with n nodes, h ≈ log₂ n. For a degenerate (sorted-insertion) tree, h = n.

### `bst_insert`
- **Time:** O(h) — same reasoning as `bst_contains`
- **Space:** O(h) for the recursion stack
- **Why:** Insertion follows the same single root-to-leaf path that search does. No extra data structures are used. The height h determines both time and stack depth.

---

## Edge-Case Checklist
- [x] **Empty tree traversal returns `[]`** — all three traversal functions check `if root is None: return []` as the very first step.
- [x] **Single-node traversal works correctly** — a single node has no children, so all recursive calls immediately return `[]`; the result is just `[root.value]`.
- [x] **`bst_contains` returns `False` for an empty tree** — the first line returns `False` when `root is None`.
- [x] **`bst_contains` returns `False` when the target is missing** — the recursion eventually reaches a `None` child and returns `False`.
- [x] **`bst_insert` creates a root when the tree is empty** — passing `None` returns a fresh `TreeNode(value)`.
- [x] **`bst_insert` ignores duplicate values** — when `value == root.value` the function returns the existing node without modification.
- [x] **Deeper insert case tested** — inserting `55` into the sample BST places it correctly as the right child of `50`, verified by checking `inorder_values` and `bst_contains`.

---

## Assistance & Sources
- **AI used? (Y/N):** Y
- **What AI helped with:** Yes, clearing out the confusion on BST operations.
- **Other sources used:** Course lecture notes on tree traversals and BST operations.

---

## Test Results
```
pytest -q
..............................
21 passed in 0.12s
```