# Pattern 13: DFS Preorder Traversal

## Overview
DFS (Depth-First Search) Preorder Traversal visits nodes in the order: Root → Left → Right. This pattern processes the current node before recursing on its children, making it ideal for creating copies of trees, serialization, prefix expression evaluation, and problems requiring top-down processing. Preorder is the most intuitive DFS variant as it processes each node as soon as it's encountered.

## Key Characteristics
- Visit order: Root → Left → Right
- Process node before children (top-down)
- Can use recursion or stack (iterative)
- Time Complexity: O(n) where n is number of nodes
- Space Complexity: O(h) where h is height (recursion stack or explicit stack)

## When to Use This Pattern
- Creating a copy of the tree
- Serialization/deserialization (preorder variant)
- Prefix expression tree evaluation
- Tree construction from traversals
- Path-related problems (root to leaf)
- Tree comparison and symmetry checking
- Flattening tree structures
- Top-down tree processing

## Template Code

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def preorder_recursive(root):
    """
    Recursive preorder traversal
    """
    result = []

    def dfs(node):
        if not node:
            return

        # Process current node (Root)
        result.append(node.val)

        # Recurse on left subtree (Left)
        dfs(node.left)

        # Recurse on right subtree (Right)
        dfs(node.right)

    dfs(root)
    return result

def preorder_iterative(root):
    """
    Iterative preorder using stack
    """
    if not root:
        return []

    result = []
    stack = [root]

    while stack:
        node = stack.pop()
        result.append(node.val)

        # Push right first (so left is processed first)
        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)

    return result
```

```java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode(int val) { this.val = val; }
    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}

class Solution {
    // Recursive approach
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        preorderHelper(root, result);
        return result;
    }

    private void preorderHelper(TreeNode node, List<Integer> result) {
        if (node == null) {
            return;
        }

        result.add(node.val);           // Root
        preorderHelper(node.left, result);   // Left
        preorderHelper(node.right, result);  // Right
    }

    // Iterative approach
    public List<Integer> preorderIterative(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) return result;

        Stack<TreeNode> stack = new Stack<>();
        stack.push(root);

        while (!stack.isEmpty()) {
            TreeNode node = stack.pop();
            result.add(node.val);

            if (node.right != null) stack.push(node.right);
            if (node.left != null) stack.push(node.left);
        }

        return result;
    }
}
```

## Visual Representation

```
Tree:
        1
       / \
      2   3
     / \
    4   5

Preorder Traversal (Root → Left → Right):

Step 1: Visit 1 (Root)                → [1]
Step 2: Visit 1's left → Visit 2      → [1, 2]
Step 3: Visit 2's left → Visit 4      → [1, 2, 4]
Step 4: Backtrack, Visit 2's right → 5 → [1, 2, 4, 5]
Step 5: Backtrack, Visit 1's right → 3 → [1, 2, 4, 5, 3]

Result: [1, 2, 4, 5, 3]

Stack Visualization (Iterative):
Initial: [1]
Pop 1, Push 3, 2: [3, 2]          Output: [1]
Pop 2, Push 5, 4: [3, 5, 4]       Output: [1, 2]
Pop 4: [3, 5]                     Output: [1, 2, 4]
Pop 5: [3]                        Output: [1, 2, 4, 5]
Pop 3: []                         Output: [1, 2, 4, 5, 3]
```

## Problems from Spreadsheet

### 1. LC 100: Same Tree
**Difficulty:** Easy

**Problem:** Determine if two binary trees are identical (same structure and node values).

**Approach:**
- Use preorder DFS to traverse both trees simultaneously
- At each step, check if current nodes match
- Recursively check left and right subtrees
- Both null nodes are considered equal

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def isSameTree(p, q):
    # Both null - same
    if not p and not q:
        return True

    # One null, one not - different
    if not p or not q:
        return False

    # Values different - not same
    if p.val != q.val:
        return False

    # Check left and right subtrees
    return isSameTree(p.left, q.left) and isSameTree(p.right, q.right)
```

```java
public boolean isSameTree(TreeNode p, TreeNode q) {
    if (p == null && q == null) {
        return true;
    }

    if (p == null || q == null) {
        return false;
    }

    if (p.val != q.val) {
        return false;
    }

    return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
}
```

---

### 2. LC 101: Symmetric Tree
**Difficulty:** Easy

**Problem:** Check if a binary tree is mirror of itself (symmetric around center).

**Approach:**
- Create helper function to compare two subtrees
- Check if left subtree mirrors right subtree
- For mirroring: left.left == right.right and left.right == right.left
- Use preorder-like recursive comparison

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def isSymmetric(root):
    def isMirror(left, right):
        # Both null - symmetric
        if not left and not right:
            return True

        # One null - not symmetric
        if not left or not right:
            return False

        # Check value and mirror structure
        return (left.val == right.val and
                isMirror(left.left, right.right) and
                isMirror(left.right, right.left))

    return isMirror(root, root) if root else True
```

```java
public boolean isSymmetric(TreeNode root) {
    return root == null || isMirror(root.left, root.right);
}

private boolean isMirror(TreeNode left, TreeNode right) {
    if (left == null && right == null) {
        return true;
    }

    if (left == null || right == null) {
        return false;
    }

    return left.val == right.val &&
           isMirror(left.left, right.right) &&
           isMirror(left.right, right.left);
}
```

---

### 3. LC 105: Construct Binary Tree from Preorder and Inorder
**Difficulty:** Medium

**Problem:** Build binary tree from preorder and inorder traversal arrays.

**Approach:**
- First element in preorder is always root
- Find root in inorder to split left and right subtrees
- Recursively build left and right subtrees
- Use hashmap for O(1) inorder lookups

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def buildTree(preorder, inorder):
    if not preorder or not inorder:
        return None

    # Create hashmap for inorder indices
    inorder_map = {val: idx for idx, val in enumerate(inorder)}

    def build(pre_start, pre_end, in_start, in_end):
        if pre_start > pre_end:
            return None

        # Root is first element in preorder
        root_val = preorder[pre_start]
        root = TreeNode(root_val)

        # Find root in inorder
        in_root_idx = inorder_map[root_val]
        left_size = in_root_idx - in_start

        # Build left and right subtrees
        root.left = build(pre_start + 1,
                         pre_start + left_size,
                         in_start,
                         in_root_idx - 1)

        root.right = build(pre_start + left_size + 1,
                          pre_end,
                          in_root_idx + 1,
                          in_end)

        return root

    return build(0, len(preorder) - 1, 0, len(inorder) - 1)
```

```java
private int preIndex = 0;
private Map<Integer, Integer> inorderMap = new HashMap<>();

public TreeNode buildTree(int[] preorder, int[] inorder) {
    for (int i = 0; i < inorder.length; i++) {
        inorderMap.put(inorder[i], i);
    }
    return build(preorder, 0, inorder.length - 1);
}

private TreeNode build(int[] preorder, int inStart, int inEnd) {
    if (inStart > inEnd) {
        return null;
    }

    int rootVal = preorder[preIndex++];
    TreeNode root = new TreeNode(rootVal);

    int inIndex = inorderMap.get(rootVal);

    root.left = build(preorder, inStart, inIndex - 1);
    root.right = build(preorder, inIndex + 1, inEnd);

    return root;
}
```

---

### 4. LC 114: Flatten Binary Tree to Linked List
**Difficulty:** Medium

**Problem:** Flatten binary tree to linked list in-place, following preorder traversal.

**Approach:**
- Use modified preorder traversal
- Process right subtree first to maintain references
- Connect nodes in reverse preorder
- Or use Morris traversal for O(1) space

**Time Complexity:** O(n)
**Space Complexity:** O(h) recursive, O(1) Morris

**Code:**
```python
def flatten(root):
    """Approach 1: Recursive with previous pointer"""
    def dfs(node):
        if not node:
            return None

        # Save references
        left_subtree = node.left
        right_subtree = node.right

        # Flatten left and right
        left_tail = dfs(left_subtree)
        right_tail = dfs(right_subtree)

        # Rewire connections
        if left_subtree:
            node.right = left_subtree
            node.left = None
            if left_tail:
                left_tail.right = right_subtree

        # Return the tail of flattened tree
        if right_tail:
            return right_tail
        if left_tail:
            return left_tail
        return node

    dfs(root)

def flatten_iterative(root):
    """Approach 2: Iterative using stack"""
    if not root:
        return

    stack = [root]

    while stack:
        node = stack.pop()

        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)

        node.left = None
        if stack:
            node.right = stack[-1]
```

```java
public void flatten(TreeNode root) {
    if (root == null) return;

    Stack<TreeNode> stack = new Stack<>();
    stack.push(root);

    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();

        if (node.right != null) {
            stack.push(node.right);
        }
        if (node.left != null) {
            stack.push(node.left);
        }

        node.left = null;
        if (!stack.isEmpty()) {
            node.right = stack.peek();
        }
    }
}
```

---

### 5. LC 226: Invert Binary Tree
**Difficulty:** Easy

**Problem:** Invert a binary tree (swap left and right children at every node).

**Approach:**
- Use preorder DFS to traverse tree
- At each node, swap left and right children
- Recursively invert left and right subtrees
- Can also use BFS or postorder

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def invertTree(root):
    if not root:
        return None

    # Swap children
    root.left, root.right = root.right, root.left

    # Recursively invert subtrees
    invertTree(root.left)
    invertTree(root.right)

    return root
```

```java
public TreeNode invertTree(TreeNode root) {
    if (root == null) {
        return null;
    }

    // Swap children
    TreeNode temp = root.left;
    root.left = root.right;
    root.right = temp;

    // Recursively invert subtrees
    invertTree(root.left);
    invertTree(root.right);

    return root;
}
```

---

### 6. LC 257: Binary Tree Paths
**Difficulty:** Easy

**Problem:** Return all root-to-leaf paths in any order.

**Approach:**
- Use preorder DFS with path tracking
- Build path string as we traverse
- When leaf is reached, add path to result
- Backtrack by removing last node

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def binaryTreePaths(root):
    if not root:
        return []

    result = []

    def dfs(node, path):
        if not node:
            return

        # Add current node to path
        path.append(str(node.val))

        # Leaf node - add complete path
        if not node.left and not node.right:
            result.append("->".join(path))
        else:
            # Continue DFS
            dfs(node.left, path)
            dfs(node.right, path)

        # Backtrack
        path.pop()

    dfs(root, [])
    return result
```

```java
public List<String> binaryTreePaths(TreeNode root) {
    List<String> result = new ArrayList<>();
    if (root != null) {
        dfs(root, "", result);
    }
    return result;
}

private void dfs(TreeNode node, String path, List<String> result) {
    if (node.left == null && node.right == null) {
        result.add(path + node.val);
        return;
    }

    if (node.left != null) {
        dfs(node.left, path + node.val + "->", result);
    }

    if (node.right != null) {
        dfs(node.right, path + node.val + "->", result);
    }
}
```

---

### 7. LC 988: Smallest String Starting From Leaf
**Difficulty:** Medium

**Problem:** Return lexicographically smallest string starting from a leaf and going to root.

**Approach:**
- Use DFS to traverse all root-to-leaf paths
- Build strings from leaf to root (reverse of normal)
- Compare and track smallest string
- Convert numbers to characters (0='a', 1='b', etc.)

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def smallestFromLeaf(root):
    def dfs(node, path):
        if not node:
            return "~"  # Lexicographically larger than any letter

        # Add current character
        path = chr(ord('a') + node.val) + path

        # Leaf node
        if not node.left and not node.right:
            return path

        # Get smallest from both subtrees
        left = dfs(node.left, path)
        right = dfs(node.right, path)

        return min(left, right)

    return dfs(root, "")
```

```java
private String smallest = "~";

public String smallestFromLeaf(TreeNode root) {
    dfs(root, new StringBuilder());
    return smallest;
}

private void dfs(TreeNode node, StringBuilder path) {
    if (node == null) return;

    path.append((char)('a' + node.val));

    if (node.left == null && node.right == null) {
        String current = path.reverse().toString();
        if (current.compareTo(smallest) < 0) {
            smallest = current;
        }
        path.reverse(); // Reverse back for backtracking
    } else {
        dfs(node.left, path);
        dfs(node.right, path);
    }

    path.deleteCharAt(path.length() - 1);
}
```

---

## Additional Practice Problems

### 8. LC 144: Binary Tree Preorder Traversal
**Difficulty:** Easy

**Why It's Good Practice:**
- Pure preorder traversal implementation
- Practice both recursive and iterative approaches
- Foundation for all preorder-based problems
- Good for understanding stack-based iteration

**Code:**
```python
# Recursive
def preorderTraversal(root):
    result = []

    def dfs(node):
        if not node:
            return
        result.append(node.val)
        dfs(node.left)
        dfs(node.right)

    dfs(root)
    return result

# Iterative
def preorderTraversal(root):
    if not root:
        return []

    result = []
    stack = [root]

    while stack:
        node = stack.pop()
        result.append(node.val)

        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)

    return result
```

---

### 9. LC 112: Path Sum
**Difficulty:** Easy

**Why It's Good Practice:**
- Classic preorder DFS with target tracking
- Practice with path sum accumulation
- Foundation for more complex path problems
- Learn early termination techniques

**Code:**
```python
def hasPathSum(root, targetSum):
    if not root:
        return False

    # Leaf node - check if sum matches
    if not root.left and not root.right:
        return root.val == targetSum

    # Continue DFS with reduced target
    targetSum -= root.val
    return hasPathSum(root.left, targetSum) or hasPathSum(root.right, targetSum)
```

---

### 10. LC 113: Path Sum II
**Difficulty:** Medium

**Why It's Good Practice:**
- Extension of Path Sum with path collection
- Practice backtracking with paths
- Good for understanding path tracking patterns
- Combines preorder DFS with result collection

**Code:**
```python
def pathSum(root, targetSum):
    result = []

    def dfs(node, current_sum, path):
        if not node:
            return

        current_sum += node.val
        path.append(node.val)

        # Leaf node with target sum
        if not node.left and not node.right and current_sum == targetSum:
            result.append(path[:])  # Copy path

        # Continue DFS
        dfs(node.left, current_sum, path)
        dfs(node.right, current_sum, path)

        # Backtrack
        path.pop()

    dfs(root, 0, [])
    return result
```

---

## Common Pitfalls

1. **Wrong traversal order:** Preorder is Root → Left → Right, not Left → Root → Right
2. **Not handling null nodes:** Always check if node is null before accessing properties
3. **Stack order in iterative:** Push right child first, then left (so left is popped first)
4. **Modifying tree during traversal:** Be careful with in-place modifications
5. **Forgetting to backtrack:** When tracking paths, must remove last element
6. **Not copying path:** When saving paths, use `path[:]` or `new ArrayList<>(path)`, not direct reference

## Tips and Tricks

1. **Recursive Template:**
   ```python
   def preorder(node):
       if not node:
           return
       # Process node (Root)
       process(node)
       # Recurse left
       preorder(node.left)
       # Recurse right
       preorder(node.right)
   ```

2. **Iterative Template:**
   ```python
   stack = [root]
   while stack:
       node = stack.pop()
       process(node)
       if node.right: stack.append(node.right)
       if node.left: stack.append(node.left)
   ```

3. **Path Tracking:**
   ```python
   def dfs(node, path):
       path.append(node.val)
       # Process...
       path.pop()  # Backtrack
   ```

4. **When to Use Preorder:**
   - Creating tree copies
   - Prefix operations
   - Top-down processing
   - Tree construction
   - Path from root to leaf

5. **Comparison vs Other Traversals:**
   - Preorder: Process parent before children (top-down)
   - Inorder: Process in sorted order for BST
   - Postorder: Process children before parent (bottom-up)

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Preorder | O(n) | O(h) |
| Tree Copy | O(n) | O(h) |
| Path Finding | O(n) | O(h) |
| Tree Construction | O(n) | O(n) |
| Iterative (Stack) | O(n) | O(h) |

*where n = number of nodes, h = height of tree*

## Pattern Variations

### Preorder with Parent Tracking
```python
def preorderWithParent(root):
    def dfs(node, parent):
        if not node:
            return
        # Process with parent information
        print(f"Node: {node.val}, Parent: {parent.val if parent else None}")
        dfs(node.left, node)
        dfs(node.right, node)

    dfs(root, None)
```

### Preorder with Level Tracking
```python
def preorderWithLevel(root):
    def dfs(node, level):
        if not node:
            return
        print(f"Level {level}: {node.val}")
        dfs(node.left, level + 1)
        dfs(node.right, level + 1)

    dfs(root, 0)
```

### Morris Preorder (O(1) Space)
```python
def morrisPreorder(root):
    result = []
    current = root

    while current:
        if not current.left:
            result.append(current.val)
            current = current.right
        else:
            # Find predecessor
            predecessor = current.left
            while predecessor.right and predecessor.right != current:
                predecessor = predecessor.right

            if not predecessor.right:
                result.append(current.val)
                predecessor.right = current
                current = current.left
            else:
                predecessor.right = None
                current = current.right

    return result
```

## Related Patterns
- Pattern 12: BFS Level Order (breadth-first alternative)
- Pattern 14: DFS Inorder (for BST operations)
- Pattern 15: DFS Postorder (for bottom-up processing)
- Pattern 16: Lowest Common Ancestor (uses DFS concepts)
- Pattern 17: Serialization (often uses preorder)

---

**Next Pattern:** [Pattern 14: DFS Inorder](../Pattern-14-DFS-Inorder/README.md)
