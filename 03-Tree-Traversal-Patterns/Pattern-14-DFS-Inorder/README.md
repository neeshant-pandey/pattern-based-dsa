# Pattern 14: DFS Inorder Traversal

## Overview
DFS Inorder Traversal visits nodes in the order: Left → Root → Right. This pattern is especially powerful for Binary Search Trees (BST) as it visits nodes in sorted order. Inorder traversal is essential for BST validation, finding kth smallest/largest elements, and any problem requiring sorted access to tree values.

## Key Characteristics
- Visit order: Left → Root → Right
- Produces sorted sequence for BST
- Process node between left and right children
- Time Complexity: O(n) where n is number of nodes
- Space Complexity: O(h) where h is height (recursion stack or explicit stack)

## When to Use This Pattern
- Binary Search Tree (BST) validation
- Finding kth smallest/largest in BST
- Converting BST to sorted array/list
- Finding successor/predecessor in BST
- Checking if tree is BST
- Finding mode or most frequent values in BST
- Any problem requiring sorted traversal

## Template Code

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def inorder_recursive(root):
    """
    Recursive inorder traversal
    """
    result = []

    def dfs(node):
        if not node:
            return

        # Recurse on left subtree (Left)
        dfs(node.left)

        # Process current node (Root)
        result.append(node.val)

        # Recurse on right subtree (Right)
        dfs(node.right)

    dfs(root)
    return result

def inorder_iterative(root):
    """
    Iterative inorder using stack
    """
    result = []
    stack = []
    current = root

    while current or stack:
        # Go to leftmost node
        while current:
            stack.append(current)
            current = current.left

        # Process node
        current = stack.pop()
        result.append(current.val)

        # Move to right subtree
        current = current.right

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
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        inorderHelper(root, result);
        return result;
    }

    private void inorderHelper(TreeNode node, List<Integer> result) {
        if (node == null) {
            return;
        }

        inorderHelper(node.left, result);    // Left
        result.add(node.val);                // Root
        inorderHelper(node.right, result);   // Right
    }

    // Iterative approach
    public List<Integer> inorderIterative(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        Stack<TreeNode> stack = new Stack<>();
        TreeNode current = root;

        while (current != null || !stack.isEmpty()) {
            while (current != null) {
                stack.push(current);
                current = current.left;
            }

            current = stack.pop();
            result.add(current.val);
            current = current.right;
        }

        return result;
    }
}
```

## Visual Representation

```
BST Example:
        4
       / \
      2   6
     / \ / \
    1  3 5  7

Inorder Traversal (Left → Root → Right):

Step 1: Go to leftmost → 1              → [1]
Step 2: Backtrack to 2, visit 2         → [1, 2]
Step 3: Visit 2's right → 3             → [1, 2, 3]
Step 4: Backtrack to 4, visit 4         → [1, 2, 3, 4]
Step 5: Visit 4's right subtree → 5     → [1, 2, 3, 4, 5]
Step 6: Visit 6                         → [1, 2, 3, 4, 5, 6]
Step 7: Visit 6's right → 7             → [1, 2, 3, 4, 5, 6, 7]

Result: [1, 2, 3, 4, 5, 6, 7] (Sorted!)

Stack Visualization (Iterative):
Push all left nodes: [4, 2, 1]
Pop 1, process: [4, 2]            Output: [1]
Pop 2, process: [4]               Output: [1, 2]
Push 3: [4, 3]
Pop 3, process: [4]               Output: [1, 2, 3]
Pop 4, process: []                Output: [1, 2, 3, 4]
Push 6, 5: [6, 5]
Pop 5, process: [6]               Output: [1, 2, 3, 4, 5]
Pop 6, process: []                Output: [1, 2, 3, 4, 5, 6]
Push 7: [7]
Pop 7, process: []                Output: [1, 2, 3, 4, 5, 6, 7]
```

## Problems from Spreadsheet

### 1. LC 94: Binary Tree Inorder Traversal
**Difficulty:** Easy

**Problem:** Return inorder traversal of binary tree's node values.

**Approach:**
- Standard inorder traversal: Left → Root → Right
- Can use recursive or iterative approach
- Iterative uses stack to simulate recursion
- Good foundation problem for pattern

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
# Recursive
def inorderTraversal(root):
    result = []

    def dfs(node):
        if not node:
            return
        dfs(node.left)
        result.append(node.val)
        dfs(node.right)

    dfs(root)
    return result

# Iterative
def inorderTraversal(root):
    result = []
    stack = []
    current = root

    while current or stack:
        while current:
            stack.append(current)
            current = current.left

        current = stack.pop()
        result.append(current.val)
        current = current.right

    return result
```

```java
public List<Integer> inorderTraversal(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Stack<TreeNode> stack = new Stack<>();
    TreeNode current = root;

    while (current != null || !stack.isEmpty()) {
        while (current != null) {
            stack.push(current);
            current = current.left;
        }

        current = stack.pop();
        result.add(current.val);
        current = current.right;
    }

    return result;
}
```

---

### 2. LC 98: Validate Binary Search Tree
**Difficulty:** Medium

**Problem:** Determine if a binary tree is a valid BST.

**Approach:**
- Inorder traversal of BST produces sorted sequence
- Track previous value during traversal
- If current <= previous, not a valid BST
- Or use range-based validation with min/max

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def isValidBST(root):
    """Approach 1: Inorder traversal"""
    prev = [None]  # Use list to maintain reference

    def inorder(node):
        if not node:
            return True

        # Check left subtree
        if not inorder(node.left):
            return False

        # Check current node
        if prev[0] is not None and node.val <= prev[0]:
            return False
        prev[0] = node.val

        # Check right subtree
        return inorder(node.right)

    return inorder(root)

def isValidBST_range(root):
    """Approach 2: Range validation"""
    def validate(node, min_val, max_val):
        if not node:
            return True

        if node.val <= min_val or node.val >= max_val:
            return False

        return (validate(node.left, min_val, node.val) and
                validate(node.right, node.val, max_val))

    return validate(root, float('-inf'), float('inf'))
```

```java
private Integer prev = null;

public boolean isValidBST(TreeNode root) {
    return inorder(root);
}

private boolean inorder(TreeNode node) {
    if (node == null) {
        return true;
    }

    if (!inorder(node.left)) {
        return false;
    }

    if (prev != null && node.val <= prev) {
        return false;
    }
    prev = node.val;

    return inorder(node.right);
}
```

---

### 3. LC 173: Binary Search Tree Iterator
**Difficulty:** Medium

**Problem:** Implement iterator for BST with next() and hasNext() in O(h) space.

**Approach:**
- Use controlled inorder traversal
- Stack stores path to current node
- next() returns next smallest element
- Push all left nodes initially and on each next()

**Time Complexity:** O(1) amortized for next()
**Space Complexity:** O(h)

**Code:**
```python
class BSTIterator:
    def __init__(self, root):
        self.stack = []
        self._push_left(root)

    def _push_left(self, node):
        while node:
            self.stack.append(node)
            node = node.left

    def next(self):
        node = self.stack.pop()
        self._push_left(node.right)
        return node.val

    def hasNext(self):
        return len(self.stack) > 0
```

```java
class BSTIterator {
    private Stack<TreeNode> stack;

    public BSTIterator(TreeNode root) {
        stack = new Stack<>();
        pushLeft(root);
    }

    private void pushLeft(TreeNode node) {
        while (node != null) {
            stack.push(node);
            node = node.left;
        }
    }

    public int next() {
        TreeNode node = stack.pop();
        pushLeft(node.right);
        return node.val;
    }

    public boolean hasNext() {
        return !stack.isEmpty();
    }
}
```

---

### 4. LC 230: Kth Smallest Element in BST
**Difficulty:** Medium

**Problem:** Find kth smallest element in BST (1-indexed).

**Approach:**
- Inorder traversal gives sorted order
- Count elements during traversal
- Return element when count reaches k
- Can optimize with early termination

**Time Complexity:** O(h + k)
**Space Complexity:** O(h)

**Code:**
```python
def kthSmallest(root, k):
    """Approach 1: Iterative inorder"""
    stack = []
    current = root
    count = 0

    while current or stack:
        while current:
            stack.append(current)
            current = current.left

        current = stack.pop()
        count += 1

        if count == k:
            return current.val

        current = current.right

    return -1

def kthSmallest_recursive(root, k):
    """Approach 2: Recursive"""
    result = [0, None]  # [count, value]

    def inorder(node):
        if not node or result[1] is not None:
            return

        inorder(node.left)

        result[0] += 1
        if result[0] == k:
            result[1] = node.val
            return

        inorder(node.right)

    inorder(root)
    return result[1]
```

```java
public int kthSmallest(TreeNode root, int k) {
    Stack<TreeNode> stack = new Stack<>();
    TreeNode current = root;
    int count = 0;

    while (current != null || !stack.isEmpty()) {
        while (current != null) {
            stack.push(current);
            current = current.left;
        }

        current = stack.pop();
        count++;

        if (count == k) {
            return current.val;
        }

        current = current.right;
    }

    return -1;
}
```

---

### 5. LC 501: Find Mode in Binary Search Tree
**Difficulty:** Easy

**Problem:** Find all mode(s) (most frequently occurring elements) in BST.

**Approach:**
- Use inorder traversal (sorted order)
- Track current value, count, and max count
- In BST, duplicate values are adjacent in inorder
- Update modes when count matches max count

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def findMode(root):
    modes = []
    current_val = None
    current_count = 0
    max_count = 0

    def inorder(node):
        nonlocal current_val, current_count, max_count

        if not node:
            return

        inorder(node.left)

        # Update counts
        if node.val == current_val:
            current_count += 1
        else:
            current_val = node.val
            current_count = 1

        # Update modes
        if current_count > max_count:
            max_count = current_count
            modes.clear()
            modes.append(current_val)
        elif current_count == max_count:
            modes.append(current_val)

        inorder(node.right)

    inorder(root)
    return modes
```

```java
private Integer prev = null;
private int count = 1;
private int maxCount = 0;

public int[] findMode(TreeNode root) {
    List<Integer> modes = new ArrayList<>();
    inorder(root, modes);
    return modes.stream().mapToInt(i -> i).toArray();
}

private void inorder(TreeNode node, List<Integer> modes) {
    if (node == null) return;

    inorder(node.left, modes);

    if (prev != null) {
        if (node.val == prev) {
            count++;
        } else {
            count = 1;
        }
    }

    if (count > maxCount) {
        maxCount = count;
        modes.clear();
        modes.add(node.val);
    } else if (count == maxCount) {
        modes.add(node.val);
    }

    prev = node.val;

    inorder(node.right, modes);
}
```

---

### 6. LC 530: Minimum Absolute Difference in BST
**Difficulty:** Easy

**Problem:** Find minimum absolute difference between values of any two nodes.

**Approach:**
- Inorder traversal gives sorted sequence
- Minimum difference must be between adjacent elements
- Track previous value during traversal
- Calculate difference with each node

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def getMinimumDifference(root):
    min_diff = float('inf')
    prev = [None]

    def inorder(node):
        nonlocal min_diff

        if not node:
            return

        inorder(node.left)

        if prev[0] is not None:
            min_diff = min(min_diff, node.val - prev[0])

        prev[0] = node.val

        inorder(node.right)

    inorder(root)
    return min_diff
```

```java
private int minDiff = Integer.MAX_VALUE;
private Integer prev = null;

public int getMinimumDifference(TreeNode root) {
    inorder(root);
    return minDiff;
}

private void inorder(TreeNode node) {
    if (node == null) return;

    inorder(node.left);

    if (prev != null) {
        minDiff = Math.min(minDiff, node.val - prev);
    }
    prev = node.val;

    inorder(node.right);
}
```

---

## Additional Practice Problems

### 7. LC 99: Recover Binary Search Tree
**Difficulty:** Medium

**Why It's Good Practice:**
- Advanced inorder traversal application
- Two nodes are swapped, need to identify and fix them
- Practice with tracking multiple previous values
- Good for understanding BST properties

**Code:**
```python
def recoverTree(root):
    first = second = prev = None

    def inorder(node):
        nonlocal first, second, prev

        if not node:
            return

        inorder(node.left)

        # Detect violations
        if prev and prev.val > node.val:
            if not first:
                first = prev
            second = node

        prev = node

        inorder(node.right)

    inorder(root)

    # Swap values
    if first and second:
        first.val, second.val = second.val, first.val
```

---

### 8. LC 285: Inorder Successor in BST
**Difficulty:** Medium

**Why It's Good Practice:**
- Finding next element in inorder sequence
- Practice with controlled inorder traversal
- Understanding successor concept in BST
- Can solve iteratively or recursively

**Code:**
```python
def inorderSuccessor(root, p):
    successor = None

    while root:
        if p.val < root.val:
            successor = root
            root = root.left
        else:
            root = root.right

    return successor
```

---

### 9. LC 653: Two Sum IV - Input is a BST
**Difficulty:** Easy

**Why It's Good Practice:**
- Combining inorder traversal with two pointers
- Converting tree problem to array problem
- Practice with BST properties
- Multiple solution approaches

**Code:**
```python
def findTarget(root, k):
    # Convert to sorted array using inorder
    values = []

    def inorder(node):
        if not node:
            return
        inorder(node.left)
        values.append(node.val)
        inorder(node.right)

    inorder(root)

    # Two pointers on sorted array
    left, right = 0, len(values) - 1

    while left < right:
        current_sum = values[left] + values[right]

        if current_sum == k:
            return True
        elif current_sum < k:
            left += 1
        else:
            right -= 1

    return False
```

---

## Common Pitfalls

1. **Wrong traversal order:** Inorder is Left → Root → Right, not Root → Left → Right
2. **Not handling null nodes:** Always check if node is null in iterative approach
3. **Incorrect stack usage:** Must push all left nodes before processing
4. **Forgetting to move right:** After processing node, must move to right subtree
5. **Not tracking previous value:** Many BST problems require comparing with previous
6. **Assuming all trees are BST:** Inorder sorted property only applies to BST

## Tips and Tricks

1. **Recursive Template:**
   ```python
   def inorder(node):
       if not node:
           return
       inorder(node.left)   # Left
       process(node)        # Root
       inorder(node.right)  # Right
   ```

2. **Iterative Template:**
   ```python
   stack = []
   current = root
   while current or stack:
       while current:
           stack.append(current)
           current = current.left
       current = stack.pop()
       process(current)
       current = current.right
   ```

3. **Previous Value Tracking:**
   ```python
   prev = None
   def inorder(node):
       nonlocal prev
       # ... traversal ...
       if prev:
           compare(prev, node)
       prev = node
   ```

4. **Early Termination:**
   ```python
   found = False
   def inorder(node):
       if not node or found:
           return
       # ... can set found = True to stop
   ```

5. **BST Properties:**
   - Inorder traversal gives sorted sequence
   - All left subtree values < root < all right subtree values
   - Minimum difference between adjacent elements in inorder
   - Can validate BST by checking sorted order

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Inorder | O(n) | O(h) |
| BST Validation | O(n) | O(h) |
| Kth Smallest | O(h + k) | O(h) |
| Find Mode | O(n) | O(h) |
| BST Iterator | O(1) amortized | O(h) |
| Minimum Difference | O(n) | O(h) |

*where n = number of nodes, h = height of tree, k = kth element*

## Pattern Variations

### Reverse Inorder (Right → Root → Left)
```python
def reverse_inorder(root):
    """Visit nodes in descending order for BST"""
    result = []

    def dfs(node):
        if not node:
            return
        dfs(node.right)   # Right first
        result.append(node.val)
        dfs(node.left)    # Left last

    dfs(root)
    return result
```

### Morris Inorder (O(1) Space)
```python
def morris_inorder(root):
    """Inorder traversal without recursion or stack"""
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
                predecessor.right = current
                current = current.left
            else:
                predecessor.right = None
                result.append(current.val)
                current = current.right

    return result
```

### Inorder with Range
```python
def inorder_range(root, low, high):
    """Get inorder elements within range [low, high]"""
    result = []

    def dfs(node):
        if not node:
            return

        # Prune left if too small
        if node.val > low:
            dfs(node.left)

        if low <= node.val <= high:
            result.append(node.val)

        # Prune right if too large
        if node.val < high:
            dfs(node.right)

    dfs(root)
    return result
```

## Related Patterns
- Pattern 12: BFS Level Order (alternative traversal)
- Pattern 13: DFS Preorder (for tree construction)
- Pattern 15: DFS Postorder (for bottom-up processing)
- Pattern 16: Lowest Common Ancestor (uses traversal concepts)

---

**Next Pattern:** [Pattern 15: DFS Postorder](../Pattern-15-DFS-Postorder/README.md)
