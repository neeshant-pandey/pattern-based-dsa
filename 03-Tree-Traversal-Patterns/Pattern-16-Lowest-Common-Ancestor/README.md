# Pattern 16: Lowest Common Ancestor (LCA)

## Overview
The Lowest Common Ancestor pattern finds the deepest node that is an ancestor of two given nodes in a tree. The LCA is a fundamental tree concept with applications in finding distances between nodes, building efficient query structures, and understanding tree relationships. This pattern typically uses postorder DFS to bubble up information from children to find the point where both target nodes exist in different subtrees.

## Key Characteristics
- Finds deepest common ancestor of two nodes
- Uses postorder DFS (process children before parent)
- Different approaches for BST vs regular binary tree
- Time Complexity: O(n) for binary tree, O(h) for BST
- Space Complexity: O(h) for recursion stack

## When to Use This Pattern
- Finding lowest common ancestor of two nodes
- Computing distance between two nodes
- Finding path between two nodes
- Range queries in trees
- Building tree query structures (Heavy-Light Decomposition, LCA queries)
- Detecting if one node is ancestor of another

## Template Code

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def lca_binary_tree(root, p, q):
    """
    LCA for general binary tree
    Returns the node that is LCA of p and q
    """
    # Base case: null node or found one of the targets
    if not root or root == p or root == q:
        return root

    # Search in left and right subtrees
    left = lca_binary_tree(root.left, p, q)
    right = lca_binary_tree(root.right, p, q)

    # If both sides returned non-null, current node is LCA
    if left and right:
        return root

    # Return whichever side found something (or null if neither)
    return left if left else right

def lca_bst(root, p, q):
    """
    LCA for Binary Search Tree (optimized)
    Uses BST property for faster search
    """
    # Ensure p.val <= q.val for easier logic
    if p.val > q.val:
        p, q = q, p

    current = root

    while current:
        # Both nodes in left subtree
        if current.val > q.val:
            current = current.left
        # Both nodes in right subtree
        elif current.val < p.val:
            current = current.right
        # Found split point - this is LCA
        else:
            return current

    return None
```

```java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode(int val) { this.val = val; }
}

class Solution {
    // LCA for general binary tree
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null || root == p || root == q) {
            return root;
        }

        TreeNode left = lowestCommonAncestor(root.left, p, q);
        TreeNode right = lowestCommonAncestor(root.right, p, q);

        if (left != null && right != null) {
            return root;
        }

        return left != null ? left : right;
    }

    // LCA for BST (iterative)
    public TreeNode lowestCommonAncestorBST(TreeNode root, TreeNode p, TreeNode q) {
        TreeNode current = root;

        while (current != null) {
            if (current.val > p.val && current.val > q.val) {
                current = current.left;
            } else if (current.val < p.val && current.val < q.val) {
                current = current.right;
            } else {
                return current;
            }
        }

        return null;
    }
}
```

## Visual Representation

```
Binary Tree Example:
        3
       / \
      5   1
     / \ / \
    6  2 0  8
      / \
     7   4

LCA(5, 1) = 3
  - 5 found in left subtree
  - 1 found in right subtree
  - Split at node 3 → LCA is 3

LCA(5, 4) = 5
  - 5 found at node 5
  - 4 found in right subtree of 5
  - Node 5 is ancestor of 4 → LCA is 5

LCA(6, 7) = 5
  - Both in left subtree of 3
  - 6 in left subtree of 5
  - 7 in right subtree of 5
  - Split at node 5 → LCA is 5

BST Example:
        6
       / \
      2   8
     / \ / \
    0  4 7  9
      / \
     3   5

LCA(2, 8) = 6
  - 2 < 6, 8 > 6 → Split at 6

LCA(2, 4) = 2
  - Both < 6, go left
  - 4 > 2 → Split at 2

Process:
1. Start at root
2. If both nodes < current → go left
3. If both nodes > current → go right
4. Otherwise → found LCA (split point)
```

## Problems from Spreadsheet

### 1. LC 235: Lowest Common Ancestor of a Binary Search Tree
**Difficulty:** Medium

**Problem:** Find LCA of two nodes in a BST.

**Approach:**
- Leverage BST property: left < root < right
- Start from root, navigate based on values
- If both values < current, go left
- If both values > current, go right
- Otherwise, current is LCA (split point)
- Can be solved iteratively (no recursion needed)

**Time Complexity:** O(h) where h is height
**Space Complexity:** O(1) iterative, O(h) recursive

**Code:**
```python
def lowestCommonAncestor(root, p, q):
    """Iterative solution - most efficient for BST"""
    current = root

    while current:
        # Both nodes in left subtree
        if p.val < current.val and q.val < current.val:
            current = current.left
        # Both nodes in right subtree
        elif p.val > current.val and q.val > current.val:
            current = current.right
        # Found split point
        else:
            return current

    return None

def lowestCommonAncestor_recursive(root, p, q):
    """Recursive solution"""
    # Both in left subtree
    if p.val < root.val and q.val < root.val:
        return lowestCommonAncestor_recursive(root.left, p, q)

    # Both in right subtree
    if p.val > root.val and q.val > root.val:
        return lowestCommonAncestor_recursive(root.right, p, q)

    # Split point or one of the nodes
    return root
```

```java
// Iterative (O(1) space)
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    TreeNode current = root;

    while (current != null) {
        if (p.val < current.val && q.val < current.val) {
            current = current.left;
        } else if (p.val > current.val && q.val > current.val) {
            current = current.right;
        } else {
            return current;
        }
    }

    return null;
}

// Recursive (O(h) space)
public TreeNode lowestCommonAncestorRecursive(TreeNode root, TreeNode p, TreeNode q) {
    if (p.val < root.val && q.val < root.val) {
        return lowestCommonAncestorRecursive(root.left, p, q);
    }

    if (p.val > root.val && q.val > root.val) {
        return lowestCommonAncestorRecursive(root.right, p, q);
    }

    return root;
}
```

**Key Insights:**
- BST property allows O(h) time instead of O(n)
- No need to search both subtrees
- Iterative solution is optimal for BST
- Split point is where paths to p and q diverge

---

### 2. LC 236: Lowest Common Ancestor of a Binary Tree
**Difficulty:** Medium

**Problem:** Find LCA of two nodes in a general binary tree.

**Approach:**
- Use postorder DFS to search both subtrees
- If node is p or q, return it
- If left returns non-null and right returns non-null, current is LCA
- Otherwise, return whichever subtree found something
- Assumes both p and q exist in tree

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def lowestCommonAncestor(root, p, q):
    """
    Postorder DFS approach
    Returns LCA node
    """
    # Base case: null or found target
    if not root or root == p or root == q:
        return root

    # Search in both subtrees
    left = lowestCommonAncestor(root.left, p, q)
    right = lowestCommonAncestor(root.right, p, q)

    # Both found in different subtrees → current is LCA
    if left and right:
        return root

    # Return whichever subtree found something
    return left if left else right

def lowestCommonAncestor_with_path(root, p, q):
    """
    Alternative: Find paths and compare
    """
    def find_path(root, target, path):
        if not root:
            return False

        path.append(root)

        if root == target:
            return True

        if find_path(root.left, target, path) or find_path(root.right, target, path):
            return True

        path.pop()
        return False

    path_p = []
    path_q = []

    find_path(root, p, path_p)
    find_path(root, q, path_q)

    # Find last common node in paths
    lca = None
    for i in range(min(len(path_p), len(path_q))):
        if path_p[i] == path_q[i]:
            lca = path_p[i]
        else:
            break

    return lca
```

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) {
        return root;
    }

    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);

    if (left != null && right != null) {
        return root;
    }

    return left != null ? left : right;
}
```

**Key Insights:**
- Must explore all nodes in worst case (O(n))
- Postorder ensures we get info from children first
- If one node is ancestor of other, it's the LCA
- Return value acts as signal to parent about findings

---

## Additional Practice Problems

### 3. LC 1644: Lowest Common Ancestor of a Binary Tree II
**Difficulty:** Medium

**Why It's Good Practice:**
- Extension where p or q might not exist in tree
- Must verify both nodes are found
- Practice with return value handling
- More robust LCA implementation

**Code:**
```python
def lowestCommonAncestor(root, p, q):
    found = [False, False]  # [found_p, found_q]

    def dfs(node):
        if not node:
            return None

        left = dfs(node.left)
        right = dfs(node.right)

        # Check if current node is p or q
        if node == p:
            found[0] = True
        if node == q:
            found[1] = True

        # Current node is one of targets or LCA
        if node == p or node == q:
            return node

        if left and right:
            return node

        return left if left else right

    result = dfs(root)

    # Return result only if both nodes found
    return result if found[0] and found[1] else None
```

---

### 4. LC 1650: Lowest Common Ancestor of a Binary Tree III
**Difficulty:** Medium

**Why It's Good Practice:**
- Nodes have parent pointers
- Can use two-pointer technique (like linked list intersection)
- Different perspective on LCA problem
- Practice with parent traversal

**Code:**
```python
class Node:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
        self.parent = None

def lowestCommonAncestor(p, q):
    """
    With parent pointers - like finding intersection of linked lists
    """
    # Get depths
    def get_depth(node):
        depth = 0
        while node:
            depth += 1
            node = node.parent
        return depth

    depth_p = get_depth(p)
    depth_q = get_depth(q)

    # Make them same depth
    while depth_p > depth_q:
        p = p.parent
        depth_p -= 1

    while depth_q > depth_p:
        q = q.parent
        depth_q -= 1

    # Move both up until they meet
    while p != q:
        p = p.parent
        q = q.parent

    return p

def lowestCommonAncestor_set(p, q):
    """Alternative: Use set to track ancestors"""
    ancestors = set()

    # Add all ancestors of p
    current = p
    while current:
        ancestors.add(current)
        current = current.parent

    # Find first common ancestor with q
    current = q
    while current:
        if current in ancestors:
            return current
        current = current.parent

    return None
```

---

### 5. LC 1676: Lowest Common Ancestor of a Binary Tree IV
**Difficulty:** Medium

**Why It's Good Practice:**
- LCA of multiple nodes (not just two)
- Generalization of standard LCA
- Practice with set-based matching
- Good for understanding LCA at scale

**Code:**
```python
def lowestCommonAncestor(root, nodes):
    """
    Find LCA of multiple nodes
    """
    nodes_set = set(nodes)

    def dfs(node):
        if not node or node in nodes_set:
            return node

        left = dfs(node.left)
        right = dfs(node.right)

        if left and right:
            return node

        return left if left else right

    return dfs(root)
```

---

### 6. LC 865: Smallest Subtree with all the Deepest Nodes
**Difficulty:** Medium

**Why It's Good Practice:**
- LCA of deepest nodes
- Combines depth calculation with LCA
- Practice with postorder and multiple values
- Understanding LCA in context of depth

**Code:**
```python
def subtreeWithAllDeepest(root):
    def dfs(node):
        if not node:
            return (None, 0)  # (lca, depth)

        left_lca, left_depth = dfs(node.left)
        right_lca, right_depth = dfs(node.right)

        if left_depth > right_depth:
            return (left_lca, left_depth + 1)
        elif right_depth > left_depth:
            return (right_lca, right_depth + 1)
        else:
            # Both same depth - current is LCA
            return (node, left_depth + 1)

    return dfs(root)[0]
```

---

### 7. Distance Between Nodes
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses LCA to compute distance
- Practical application of LCA
- Combines multiple tree concepts
- Good interview problem

**Code:**
```python
def findDistance(root, p, q):
    """
    Find distance between two nodes using LCA
    """
    # Find LCA
    lca = lowestCommonAncestor(root, p, q)

    # Find distance from LCA to each node
    def find_depth(node, target, depth):
        if not node:
            return -1
        if node == target:
            return depth

        left = find_depth(node.left, target, depth + 1)
        if left != -1:
            return left

        return find_depth(node.right, target, depth + 1)

    dist_p = find_depth(lca, p, 0)
    dist_q = find_depth(lca, q, 0)

    return dist_p + dist_q
```

---

## Common Pitfalls

1. **Confusing BST and general tree:** BST has optimized O(h) solution, general tree needs O(n)
2. **Not handling edge cases:** What if p or q don't exist? What if one is ancestor of other?
3. **Wrong return values:** Must carefully return correct node or null based on findings
4. **Not using postorder:** Need child information before processing parent
5. **Assuming both nodes exist:** Some variations require checking if nodes are present
6. **Incorrect BST navigation:** Must check both values against current before deciding direction

## Tips and Tricks

1. **LCA Intuition:**
   ```
   The LCA is where paths to the two nodes diverge
   (or one of the nodes if one is ancestor of other)
   ```

2. **BST Optimization:**
   ```python
   # No need to explore both subtrees in BST
   if p.val < root.val and q.val < root.val:
       # Both in left
   elif p.val > root.val and q.val > root.val:
       # Both in right
   else:
       # Found LCA
   ```

3. **Return Value Meaning:**
   - `null`: Neither p nor q found in subtree
   - `p or q`: Found one of the targets
   - `LCA node`: Found split point

4. **Testing Strategy:**
   - One node is ancestor of other
   - Both nodes at same level
   - Nodes in different subtrees
   - Nodes don't exist (if applicable)

5. **Applications:**
   ```python
   # Distance between nodes
   distance = depth(p) + depth(q) - 2 * depth(LCA)

   # Check if p is ancestor of q
   is_ancestor = (LCA(root, p, q) == p)
   ```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| LCA in BST (iterative) | O(h) | O(1) |
| LCA in BST (recursive) | O(h) | O(h) |
| LCA in Binary Tree | O(n) | O(h) |
| LCA with Path Finding | O(n) | O(n) |
| LCA with Parent Pointers | O(h) | O(h) or O(1) |
| Distance Between Nodes | O(n) | O(h) |

*where n = number of nodes, h = height of tree*

## Pattern Variations

### LCA with Node Counts
```python
def lca_with_count(root, p, q):
    """Returns (LCA, count of p and q found)"""
    def dfs(node):
        if not node:
            return (None, 0)

        left_lca, left_count = dfs(node.left)
        right_lca, right_count = dfs(node.right)

        count = left_count + right_count
        if node == p or node == q:
            count += 1

        # Determine LCA
        if count == 2:
            if left_lca:
                return (left_lca, count)
            if right_lca:
                return (right_lca, count)
            return (node, count)

        return (None, count)

    return dfs(root)[0]
```

### LCA in N-ary Tree
```python
class Node:
    def __init__(self, val):
        self.val = val
        self.children = []

def lca_nary(root, p, q):
    if not root or root == p or root == q:
        return root

    found_count = 0
    lca = None

    for child in root.children:
        result = lca_nary(child, p, q)
        if result:
            if result == p or result == q:
                found_count += 1
            else:
                return result

    if found_count == 2:
        return root

    if found_count == 1:
        return p if root == q else q if root == p else None

    return None
```

### LCA with Path
```python
def lca_with_paths(root, p, q):
    """Returns LCA and paths from LCA to each node"""
    def find_path(node, target, path):
        if not node:
            return False

        path.append(node)

        if node == target:
            return True

        if (find_path(node.left, target, path) or
            find_path(node.right, target, path)):
            return True

        path.pop()
        return False

    path_p, path_q = [], []
    find_path(root, p, path_p)
    find_path(root, q, path_q)

    lca = None
    for i in range(min(len(path_p), len(path_q))):
        if path_p[i] == path_q[i]:
            lca = path_p[i]

    return lca, path_p, path_q
```

## Advanced Applications

### Tarjan's Offline LCA Algorithm
For answering multiple LCA queries efficiently:
- Time: O(n + q) for q queries
- Uses Union-Find data structure
- Process tree in postorder with queries

### Heavy-Light Decomposition
For dynamic tree queries:
- Preprocess tree in O(n log n)
- Answer LCA in O(log n)
- Supports path queries and updates

## Related Patterns
- Pattern 12: BFS Level Order (alternative traversal)
- Pattern 13: DFS Preorder (for path finding)
- Pattern 15: DFS Postorder (foundation of LCA)
- Pattern 17: Serialization (uses tree structure understanding)

---

**Next Pattern:** [Pattern 17: Serialization/Deserialization](../Pattern-17-Serialization-Deserialization/README.md)
