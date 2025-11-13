# Pattern 15: DFS Postorder Traversal

## Overview
DFS Postorder Traversal visits nodes in the order: Left → Right → Root. This pattern processes children before the parent, making it perfect for bottom-up computations. Postorder is ideal for tree deletion, calculating tree properties that depend on subtrees (height, diameter), and problems where you need child information before processing the parent.

## Key Characteristics
- Visit order: Left → Right → Root
- Process children before parent (bottom-up)
- Perfect for aggregating information from subtrees
- Time Complexity: O(n) where n is number of nodes
- Space Complexity: O(h) where h is height (recursion stack)

## When to Use This Pattern
- Calculating tree height/depth
- Tree deletion (delete children before parent)
- Computing diameter of tree
- Calculating subtree sums
- Finding maximum path sum
- Subtree problems (validating subtrees)
- Bottom-up tree processing
- Tree deletion and cleanup

## Template Code

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def postorder_recursive(root):
    """
    Recursive postorder traversal
    """
    result = []

    def dfs(node):
        if not node:
            return

        # Recurse on left subtree (Left)
        dfs(node.left)

        # Recurse on right subtree (Right)
        dfs(node.right)

        # Process current node (Root)
        result.append(node.val)

    dfs(root)
    return result

def postorder_iterative(root):
    """
    Iterative postorder using two stacks
    """
    if not root:
        return []

    result = []
    stack1 = [root]
    stack2 = []

    # Fill stack2 in reverse postorder
    while stack1:
        node = stack1.pop()
        stack2.append(node)

        if node.left:
            stack1.append(node.left)
        if node.right:
            stack1.append(node.right)

    # Pop from stack2 to get postorder
    while stack2:
        result.append(stack2.pop().val)

    return result

def postorder_iterative_one_stack(root):
    """
    Iterative postorder using one stack
    """
    if not root:
        return []

    result = []
    stack = []
    current = root
    last_visited = None

    while current or stack:
        if current:
            stack.append(current)
            current = current.left
        else:
            peek_node = stack[-1]
            # If right child exists and not processed
            if peek_node.right and last_visited != peek_node.right:
                current = peek_node.right
            else:
                result.append(peek_node.val)
                last_visited = stack.pop()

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
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        postorderHelper(root, result);
        return result;
    }

    private void postorderHelper(TreeNode node, List<Integer> result) {
        if (node == null) {
            return;
        }

        postorderHelper(node.left, result);   // Left
        postorderHelper(node.right, result);  // Right
        result.add(node.val);                 // Root
    }

    // Iterative approach (two stacks)
    public List<Integer> postorderIterative(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) return result;

        Stack<TreeNode> stack1 = new Stack<>();
        Stack<TreeNode> stack2 = new Stack<>();
        stack1.push(root);

        while (!stack1.isEmpty()) {
            TreeNode node = stack1.pop();
            stack2.push(node);

            if (node.left != null) stack1.push(node.left);
            if (node.right != null) stack1.push(node.right);
        }

        while (!stack2.isEmpty()) {
            result.add(stack2.pop().val);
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

Postorder Traversal (Left → Right → Root):

Step 1: Go to leftmost leaf → 4         → [4]
Step 2: Backtrack, Visit 5              → [4, 5]
Step 3: Both children done, Visit 2     → [4, 5, 2]
Step 4: Visit right subtree → 3         → [4, 5, 2, 3]
Step 5: Both children done, Visit 1     → [4, 5, 2, 3, 1]

Result: [4, 5, 2, 3, 1]

Why Postorder for Height:
        1
       / \
      2   3
     / \
    4   5

height(4) = 0 (leaf)
height(5) = 0 (leaf)
height(2) = max(height(4), height(5)) + 1 = 1
height(3) = 0 (leaf)
height(1) = max(height(2), height(3)) + 1 = 2

Must compute children before parent!
```

## Problems from Spreadsheet

### 1. LC 104: Maximum Depth of Binary Tree
**Difficulty:** Easy

**Problem:** Find the maximum depth (number of nodes along longest path from root to leaf).

**Approach:**
- Use postorder to calculate depth bottom-up
- For each node, depth = max(left_depth, right_depth) + 1
- Base case: null node has depth 0
- Leaf node has depth 1

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def maxDepth(root):
    if not root:
        return 0

    left_depth = maxDepth(root.left)
    right_depth = maxDepth(root.right)

    return max(left_depth, right_depth) + 1
```

```java
public int maxDepth(TreeNode root) {
    if (root == null) {
        return 0;
    }

    int leftDepth = maxDepth(root.left);
    int rightDepth = maxDepth(root.right);

    return Math.max(leftDepth, rightDepth) + 1;
}
```

---

### 2. LC 110: Balanced Binary Tree
**Difficulty:** Easy

**Problem:** Determine if binary tree is height-balanced (left and right subtree heights differ by at most 1).

**Approach:**
- Use postorder to check balance bottom-up
- Calculate height of each subtree
- If any subtree is unbalanced, propagate up
- Return -1 to indicate unbalanced, else return height

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def isBalanced(root):
    def check_height(node):
        if not node:
            return 0

        left_height = check_height(node.left)
        if left_height == -1:
            return -1

        right_height = check_height(node.right)
        if right_height == -1:
            return -1

        # Check if current node is balanced
        if abs(left_height - right_height) > 1:
            return -1

        return max(left_height, right_height) + 1

    return check_height(root) != -1
```

```java
public boolean isBalanced(TreeNode root) {
    return checkHeight(root) != -1;
}

private int checkHeight(TreeNode node) {
    if (node == null) {
        return 0;
    }

    int leftHeight = checkHeight(node.left);
    if (leftHeight == -1) return -1;

    int rightHeight = checkHeight(node.right);
    if (rightHeight == -1) return -1;

    if (Math.abs(leftHeight - rightHeight) > 1) {
        return -1;
    }

    return Math.max(leftHeight, rightHeight) + 1;
}
```

---

### 3. LC 124: Binary Tree Maximum Path Sum
**Difficulty:** Hard

**Problem:** Find maximum path sum where path can start and end at any node.

**Approach:**
- Use postorder to calculate max path through each node
- For each node, consider: only left, only right, or both sides
- Track global maximum
- Return to parent: max single path (can't use both sides)

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def maxPathSum(root):
    max_sum = [float('-inf')]

    def dfs(node):
        if not node:
            return 0

        # Get max path from children (ignore negative paths)
        left_max = max(0, dfs(node.left))
        right_max = max(0, dfs(node.right))

        # Max path through current node (both sides)
        current_max = node.val + left_max + right_max
        max_sum[0] = max(max_sum[0], current_max)

        # Return max single path for parent
        return node.val + max(left_max, right_max)

    dfs(root)
    return max_sum[0]
```

```java
private int maxSum = Integer.MIN_VALUE;

public int maxPathSum(TreeNode root) {
    maxGain(root);
    return maxSum;
}

private int maxGain(TreeNode node) {
    if (node == null) {
        return 0;
    }

    int leftGain = Math.max(maxGain(node.left), 0);
    int rightGain = Math.max(maxGain(node.right), 0);

    int currentMax = node.val + leftGain + rightGain;
    maxSum = Math.max(maxSum, currentMax);

    return node.val + Math.max(leftGain, rightGain);
}
```

---

### 4. LC 145: Binary Tree Postorder Traversal
**Difficulty:** Easy

**Problem:** Return postorder traversal of binary tree.

**Approach:**
- Standard postorder: Left → Right → Root
- Recursive or iterative implementation
- Iterative uses stack(s) or tracking

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
# Recursive
def postorderTraversal(root):
    result = []

    def dfs(node):
        if not node:
            return
        dfs(node.left)
        dfs(node.right)
        result.append(node.val)

    dfs(root)
    return result

# Iterative (two stacks)
def postorderTraversal(root):
    if not root:
        return []

    result = []
    stack1 = [root]
    stack2 = []

    while stack1:
        node = stack1.pop()
        stack2.append(node)

        if node.left:
            stack1.append(node.left)
        if node.right:
            stack1.append(node.right)

    while stack2:
        result.append(stack2.pop().val)

    return result
```

```java
public List<Integer> postorderTraversal(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Stack<TreeNode> stack1 = new Stack<>();
    Stack<TreeNode> stack2 = new Stack<>();
    stack1.push(root);

    while (!stack1.isEmpty()) {
        TreeNode node = stack1.pop();
        stack2.push(node);

        if (node.left != null) stack1.push(node.left);
        if (node.right != null) stack1.push(node.right);
    }

    while (!stack2.isEmpty()) {
        result.add(stack2.pop().val);
    }

    return result;
}
```

---

### 5. LC 337: House Robber III
**Difficulty:** Medium

**Problem:** Maximum amount to rob from binary tree without robbing adjacent nodes.

**Approach:**
- Postorder to compute max for each subtree
- For each node, return [rob_this, skip_this]
- rob_this = node.val + skip_left + skip_right
- skip_this = max(left options) + max(right options)

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def rob(root):
    def dfs(node):
        if not node:
            return [0, 0]  # [rob_this, skip_this]

        left = dfs(node.left)
        right = dfs(node.right)

        # Rob current node: must skip children
        rob_current = node.val + left[1] + right[1]

        # Skip current node: take max from children
        skip_current = max(left) + max(right)

        return [rob_current, skip_current]

    return max(dfs(root))
```

```java
public int rob(TreeNode root) {
    int[] result = robHelper(root);
    return Math.max(result[0], result[1]);
}

private int[] robHelper(TreeNode node) {
    if (node == null) {
        return new int[]{0, 0};
    }

    int[] left = robHelper(node.left);
    int[] right = robHelper(node.right);

    int robCurrent = node.val + left[1] + right[1];
    int skipCurrent = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);

    return new int[]{robCurrent, skipCurrent};
}
```

---

### 6. LC 366: Find Leaves of Binary Tree
**Difficulty:** Medium

**Problem:** Remove leaves level by level, returning nodes at each removal.

**Approach:**
- Use postorder to calculate "height from bottom"
- Leaves have height 0
- Group nodes by their height
- Process from leaves upward

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def findLeaves(root):
    result = []

    def get_height(node):
        if not node:
            return -1

        left_height = get_height(node.left)
        right_height = get_height(node.right)

        current_height = max(left_height, right_height) + 1

        # Ensure result has enough lists
        if len(result) <= current_height:
            result.append([])

        result[current_height].append(node.val)

        return current_height

    get_height(root)
    return result
```

```java
public List<List<Integer>> findLeaves(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    getHeight(root, result);
    return result;
}

private int getHeight(TreeNode node, List<List<Integer>> result) {
    if (node == null) {
        return -1;
    }

    int leftHeight = getHeight(node.left, result);
    int rightHeight = getHeight(node.right, result);

    int currentHeight = Math.max(leftHeight, rightHeight) + 1;

    if (result.size() <= currentHeight) {
        result.add(new ArrayList<>());
    }

    result.get(currentHeight).add(node.val);

    return currentHeight;
}
```

---

### 7. LC 543: Diameter of Binary Tree
**Difficulty:** Easy

**Problem:** Find length of longest path between any two nodes (may not pass through root).

**Approach:**
- Use postorder to calculate height and diameter
- For each node, diameter through it = left_height + right_height
- Track global maximum diameter
- Return height to parent

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def diameterOfBinaryTree(root):
    diameter = [0]

    def height(node):
        if not node:
            return 0

        left_height = height(node.left)
        right_height = height(node.right)

        # Diameter through current node
        diameter[0] = max(diameter[0], left_height + right_height)

        return max(left_height, right_height) + 1

    height(root)
    return diameter[0]
```

```java
private int diameter = 0;

public int diameterOfBinaryTree(TreeNode root) {
    height(root);
    return diameter;
}

private int height(TreeNode node) {
    if (node == null) {
        return 0;
    }

    int leftHeight = height(node.left);
    int rightHeight = height(node.right);

    diameter = Math.max(diameter, leftHeight + rightHeight);

    return Math.max(leftHeight, rightHeight) + 1;
}
```

---

### 8. LC 863: All Nodes Distance K in Binary Tree
**Difficulty:** Medium

**Problem:** Find all nodes at distance K from target node.

**Approach:**
- Use postorder to build parent pointers
- Then do BFS from target with distance tracking
- Or use DFS with distance propagation

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def distanceK(root, target, k):
    # Build parent pointers
    parent = {}

    def build_parent(node, par=None):
        if not node:
            return
        parent[node] = par
        build_parent(node.left, node)
        build_parent(node.right, node)

    build_parent(root)

    # BFS from target
    from collections import deque
    queue = deque([(target, 0)])
    visited = {target}
    result = []

    while queue:
        node, dist = queue.popleft()

        if dist == k:
            result.append(node.val)
            continue

        # Check all neighbors
        for neighbor in [node.left, node.right, parent[node]]:
            if neighbor and neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))

    return result
```

```java
public List<Integer> distanceK(TreeNode root, TreeNode target, int k) {
    Map<TreeNode, TreeNode> parent = new HashMap<>();
    buildParent(root, null, parent);

    Queue<TreeNode> queue = new LinkedList<>();
    Set<TreeNode> visited = new HashSet<>();
    queue.offer(target);
    visited.add(target);

    int distance = 0;

    while (!queue.isEmpty()) {
        if (distance == k) {
            List<Integer> result = new ArrayList<>();
            for (TreeNode node : queue) {
                result.add(node.val);
            }
            return result;
        }

        int size = queue.size();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();

            for (TreeNode neighbor : Arrays.asList(node.left, node.right, parent.get(node))) {
                if (neighbor != null && !visited.contains(neighbor)) {
                    visited.add(neighbor);
                    queue.offer(neighbor);
                }
            }
        }

        distance++;
    }

    return new ArrayList<>();
}

private void buildParent(TreeNode node, TreeNode par, Map<TreeNode, TreeNode> parent) {
    if (node == null) return;
    parent.put(node, par);
    buildParent(node.left, node, parent);
    buildParent(node.right, node, parent);
}
```

---

### 9. LC 1110: Delete Nodes And Return Forest
**Difficulty:** Medium

**Problem:** Delete nodes with given values and return forest of remaining trees.

**Approach:**
- Use postorder to process children before parent
- If node should be deleted, add non-null children to result
- Return null if node deleted, else return node

**Time Complexity:** O(n)
**Space Complexity:** O(h)

**Code:**
```python
def delNodes(root, to_delete):
    to_delete_set = set(to_delete)
    result = []

    def dfs(node, is_root):
        if not node:
            return None

        # Check if node should be deleted
        should_delete = node.val in to_delete_set

        # If current node is root and not deleted, add to result
        if is_root and not should_delete:
            result.append(node)

        # Process children (they become roots if parent deleted)
        node.left = dfs(node.left, should_delete)
        node.right = dfs(node.right, should_delete)

        # Return None if deleted, else return node
        return None if should_delete else node

    dfs(root, True)
    return result
```

```java
public List<TreeNode> delNodes(TreeNode root, int[] to_delete) {
    List<TreeNode> result = new ArrayList<>();
    Set<Integer> toDeleteSet = new HashSet<>();
    for (int val : to_delete) {
        toDeleteSet.add(val);
    }

    dfs(root, true, toDeleteSet, result);
    return result;
}

private TreeNode dfs(TreeNode node, boolean isRoot, Set<Integer> toDelete, List<TreeNode> result) {
    if (node == null) {
        return null;
    }

    boolean shouldDelete = toDelete.contains(node.val);

    if (isRoot && !shouldDelete) {
        result.add(node);
    }

    node.left = dfs(node.left, shouldDelete, toDelete, result);
    node.right = dfs(node.right, shouldDelete, toDelete, result);

    return shouldDelete ? null : node;
}
```

---

### 10. LC 2458: Height of Binary Tree After Subtree Removal Queries
**Difficulty:** Hard

**Problem:** Find tree height after removing subtree rooted at given nodes.

**Approach:**
- Use multiple postorder passes to precompute information
- Calculate heights and depths for all nodes
- For each query, compute result using precomputed data

**Time Complexity:** O(n + q) where q is number of queries
**Space Complexity:** O(n)

**Code:**
```python
def treeQueries(root, queries):
    # Precompute heights
    heights = {}

    def get_height(node):
        if not node:
            return -1
        if node in heights:
            return heights[node]

        left_h = get_height(node.left)
        right_h = get_height(node.right)
        heights[node] = max(left_h, right_h) + 1
        return heights[node]

    get_height(root)

    # Compute max height when each node is removed
    max_height_without = {}

    def dfs(node, depth, max_so_far):
        if not node:
            return

        max_height_without[node.val] = max_so_far

        # Calculate max depth in sibling path
        left_height = heights.get(node.left, -1)
        right_height = heights.get(node.right, -1)

        dfs(node.left, depth + 1, max(max_so_far, depth + 1 + right_height))
        dfs(node.right, depth + 1, max(max_so_far, depth + 1 + left_height))

    dfs(root, 0, 0)

    return [max_height_without[q] for q in queries]
```

---

## Additional Practice Problems

### 11. LC 111: Minimum Depth of Binary Tree
**Difficulty:** Easy

**Why It's Good Practice:**
- Similar to max depth but with different logic
- Practice with early termination
- Understanding of leaf node conditions

**Code:**
```python
def minDepth(root):
    if not root:
        return 0

    # Leaf node
    if not root.left and not root.right:
        return 1

    # If one subtree is missing, consider only the other
    if not root.left:
        return minDepth(root.right) + 1
    if not root.right:
        return minDepth(root.left) + 1

    # Both subtrees exist
    return min(minDepth(root.left), minDepth(root.right)) + 1
```

---

### 12. LC 508: Most Frequent Subtree Sum
**Difficulty:** Medium

**Why It's Good Practice:**
- Postorder with aggregation
- Practice with frequency counting
- Good for understanding subtree sums

**Code:**
```python
def findFrequentTreeSum(root):
    from collections import Counter
    counter = Counter()

    def postorder(node):
        if not node:
            return 0

        left_sum = postorder(node.left)
        right_sum = postorder(node.right)

        total = node.val + left_sum + right_sum
        counter[total] += 1

        return total

    postorder(root)

    if not counter:
        return []

    max_freq = max(counter.values())
    return [s for s, freq in counter.items() if freq == max_freq]
```

---

### 13. LC 1026: Maximum Difference Between Node and Ancestor
**Difficulty:** Medium

**Why It's Good Practice:**
- Postorder with min/max tracking
- Practice passing information up the tree
- Good for understanding ancestor-descendant relationships

**Code:**
```python
def maxAncestorDiff(root):
    def dfs(node, curr_min, curr_max):
        if not node:
            return curr_max - curr_min

        curr_min = min(curr_min, node.val)
        curr_max = max(curr_max, node.val)

        left_diff = dfs(node.left, curr_min, curr_max)
        right_diff = dfs(node.right, curr_min, curr_max)

        return max(left_diff, right_diff)

    return dfs(root, root.val, root.val)
```

---

## Common Pitfalls

1. **Processing node before children:** Postorder requires processing children first
2. **Not returning values to parent:** Must return computed values for parent to use
3. **Incorrect iterative implementation:** Postorder iterative is more complex than preorder
4. **Not handling null nodes:** Always check for null in recursive base case
5. **Modifying tree during traversal:** Be careful with deletion/modification problems
6. **Forgetting global variables:** Use list/array for mutable references in closures

## Tips and Tricks

1. **Recursive Template:**
   ```python
   def postorder(node):
       if not node:
           return base_case_value

       left_result = postorder(node.left)   # Left
       right_result = postorder(node.right) # Right

       # Process current node using children results
       current_result = compute(node, left_result, right_result)

       return current_result  # Return to parent
   ```

2. **When to Use Postorder:**
   - Need child information before processing parent
   - Computing tree properties (height, diameter, sum)
   - Deleting nodes (delete children first)
   - Bottom-up calculations

3. **Common Patterns:**
   ```python
   # Height calculation
   height = max(left_height, right_height) + 1

   # Sum calculation
   total = node.val + left_sum + right_sum

   # Binary decision
   return [option1, option2]  # Let parent choose
   ```

4. **Optimization Techniques:**
   - Early termination when possible
   - Memoization for repeated subtrees
   - Pass information down and up simultaneously

5. **Testing Edge Cases:**
   - Single node (leaf)
   - Left-skewed tree
   - Right-skewed tree
   - Balanced tree
   - Null root

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Postorder | O(n) | O(h) |
| Height Calculation | O(n) | O(h) |
| Diameter | O(n) | O(h) |
| Path Sum | O(n) | O(h) |
| Subtree Problems | O(n) | O(h) |
| Iterative (Two Stacks) | O(n) | O(n) |

*where n = number of nodes, h = height of tree*

## Pattern Variations

### Postorder with Multiple Return Values
```python
def multi_value_postorder(root):
    def dfs(node):
        if not node:
            return (0, 0, 0)  # Multiple values

        left_vals = dfs(node.left)
        right_vals = dfs(node.right)

        # Compute multiple results
        val1 = compute1(node, left_vals, right_vals)
        val2 = compute2(node, left_vals, right_vals)
        val3 = compute3(node, left_vals, right_vals)

        return (val1, val2, val3)

    return dfs(root)
```

### Postorder with Global State
```python
def postorder_with_global(root):
    result = []

    def dfs(node):
        if not node:
            return

        dfs(node.left)
        dfs(node.right)

        # Update global state
        result.append(node.val)

    dfs(root)
    return result
```

### Reverse Postorder (Root → Right → Left)
```python
def reverse_postorder(root):
    result = []

    def dfs(node):
        if not node:
            return

        result.append(node.val)  # Root first
        dfs(node.right)          # Right
        dfs(node.left)           # Left

    dfs(root)
    return result
```

## Related Patterns
- Pattern 12: BFS Level Order (alternative traversal)
- Pattern 13: DFS Preorder (top-down processing)
- Pattern 14: DFS Inorder (for BST operations)
- Pattern 16: Lowest Common Ancestor (uses postorder concepts)

---

**Next Pattern:** [Pattern 16: Lowest Common Ancestor](../Pattern-16-Lowest-Common-Ancestor/README.md)
