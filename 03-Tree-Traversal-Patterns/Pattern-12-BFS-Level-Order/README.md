# Pattern 12: BFS Level Order Traversal

## Overview
The BFS (Breadth-First Search) Level Order Traversal pattern processes tree nodes level by level, from left to right. Using a queue data structure, this pattern systematically explores all nodes at the current depth before moving to the next level. This approach is ideal for problems requiring level-wise processing, finding shortest paths in trees, or analyzing tree structure horizontally.

## Key Characteristics
- Processes nodes level by level
- Uses queue (FIFO) data structure
- Explores all neighbors before going deeper
- Time Complexity: O(n) where n is number of nodes
- Space Complexity: O(w) where w is maximum width of tree (can be O(n) in worst case)

## When to Use This Pattern
- Finding level order traversal of tree
- Getting nodes at each level separately
- Finding right side view or left side view
- Computing level-wise properties (average, max, min)
- Finding shortest path in tree
- Zigzag level order traversal
- Connecting nodes at same level

## Template Code

```python
from collections import deque

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def level_order_traversal(root):
    """
    Template for BFS level order traversal
    Returns list of lists, each containing nodes at that level
    """
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        current_level = []

        # Process all nodes at current level
        for i in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            # Add children to queue for next level
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(current_level)

    return result
```

```java
import java.util.*;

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
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) {
            return result;
        }

        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            int levelSize = queue.size();
            List<Integer> currentLevel = new ArrayList<>();

            for (int i = 0; i < levelSize; i++) {
                TreeNode node = queue.poll();
                currentLevel.add(node.val);

                if (node.left != null) {
                    queue.offer(node.left);
                }
                if (node.right != null) {
                    queue.offer(node.right);
                }
            }

            result.add(currentLevel);
        }

        return result;
    }
}
```

## Visual Representation

```
Tree:
        3
       / \
      9   20
         /  \
        15   7

BFS Level Order Process:

Level 0: Queue = [3]
         Process: 3
         Add children: 9, 20
         Result: [[3]]

Level 1: Queue = [9, 20]
         Process: 9, 20
         Add children: 15, 7
         Result: [[3], [9, 20]]

Level 2: Queue = [15, 7]
         Process: 15, 7
         Add children: none
         Result: [[3], [9, 20], [15, 7]]

Final Result: [[3], [9, 20], [15, 7]]
```

## Problems from Spreadsheet

### 1. LC 102: Binary Tree Level Order Traversal
**Difficulty:** Medium

**Problem:** Return the level order traversal of binary tree nodes' values (level by level, left to right).

**Approach:**
- Use queue to store nodes at each level
- Process level by level using queue size
- Add children to queue for next level
- Append each level's values to result

**Time Complexity:** O(n)
**Space Complexity:** O(w) where w is maximum width

**Code:**
```python
from collections import deque

def levelOrder(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(current_level)

    return result
```

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        result.add(level);
    }

    return result;
}
```

---

### 2. LC 103: Binary Tree Zigzag Level Order Traversal
**Difficulty:** Medium

**Problem:** Return zigzag level order traversal (alternating left-to-right and right-to-left).

**Approach:**
- Same BFS approach as level order
- Use boolean flag to track direction
- Reverse level values on odd levels
- Or use deque and alternate insertion direction

**Time Complexity:** O(n)
**Space Complexity:** O(w)

**Code:**
```python
def zigzagLevelOrder(root):
    if not root:
        return []

    result = []
    queue = deque([root])
    left_to_right = True

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        # Reverse if going right to left
        if not left_to_right:
            current_level.reverse()

        result.append(current_level)
        left_to_right = not left_to_right

    return result
```

```java
public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    boolean leftToRight = true;

    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        if (!leftToRight) {
            Collections.reverse(level);
        }

        result.add(level);
        leftToRight = !leftToRight;
    }

    return result;
}
```

---

### 3. LC 199: Binary Tree Right Side View
**Difficulty:** Medium

**Problem:** Return values of nodes you can see from the right side of the tree.

**Approach:**
- Use BFS level order traversal
- For each level, take the last node
- Or use DFS with depth tracking (right first)
- Add rightmost node of each level to result

**Time Complexity:** O(n)
**Space Complexity:** O(w)

**Code:**
```python
def rightSideView(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # If last node in level, add to result
            if i == level_size - 1:
                result.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return result
```

```java
public List<Integer> rightSideView(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();

        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();

            // Add last node of level
            if (i == size - 1) {
                result.add(node.val);
            }

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
    }

    return result;
}
```

---

### 4. LC 515: Find Largest Value in Each Tree Row
**Difficulty:** Medium

**Problem:** Find the largest value in each row of the tree.

**Approach:**
- BFS level order traversal
- Track maximum value for each level
- Compare all nodes in current level
- Add level maximum to result

**Time Complexity:** O(n)
**Space Complexity:** O(w)

**Code:**
```python
def largestValues(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        level_max = float('-inf')

        for _ in range(level_size):
            node = queue.popleft()
            level_max = max(level_max, node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(level_max)

    return result
```

```java
public List<Integer> largestValues(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        int levelMax = Integer.MIN_VALUE;

        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            levelMax = Math.max(levelMax, node.val);

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        result.add(levelMax);
    }

    return result;
}
```

---

### 5. LC 1161: Maximum Level Sum of a Binary Tree
**Difficulty:** Medium

**Problem:** Return the level (1-indexed) with maximum sum. If multiple levels have same max sum, return smallest level number.

**Approach:**
- BFS level order traversal
- Calculate sum for each level
- Track maximum sum and corresponding level
- Return level with maximum sum

**Time Complexity:** O(n)
**Space Complexity:** O(w)

**Code:**
```python
def maxLevelSum(root):
    if not root:
        return 0

    queue = deque([root])
    max_sum = float('-inf')
    max_level = 0
    current_level = 0

    while queue:
        current_level += 1
        level_size = len(queue)
        level_sum = 0

        for _ in range(level_size):
            node = queue.popleft()
            level_sum += node.val

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        if level_sum > max_sum:
            max_sum = level_sum
            max_level = current_level

    return max_level
```

```java
public int maxLevelSum(TreeNode root) {
    if (root == null) return 0;

    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    int maxSum = Integer.MIN_VALUE;
    int maxLevel = 0;
    int currentLevel = 0;

    while (!queue.isEmpty()) {
        currentLevel++;
        int size = queue.size();
        int levelSum = 0;

        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            levelSum += node.val;

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        if (levelSum > maxSum) {
            maxSum = levelSum;
            maxLevel = currentLevel;
        }
    }

    return maxLevel;
}
```

---

## Additional Practice Problems

### 6. LC 107: Binary Tree Level Order Traversal II
**Difficulty:** Medium

**Why It's Good Practice:**
- Variation of standard level order traversal
- Return levels from bottom to top
- Practice with reversing result or using stack
- Good for understanding BFS variations

**Code:**
```python
def levelOrderBottom(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(current_level)

    # Reverse to get bottom-up order
    return result[::-1]
```

---

### 7. LC 637: Average of Levels in Binary Tree
**Difficulty:** Easy

**Why It's Good Practice:**
- Simple BFS application with aggregation
- Practice calculating statistics per level
- Good starter problem for BFS pattern

**Code:**
```python
def averageOfLevels(root):
    if not root:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        level_sum = 0

        for _ in range(level_size):
            node = queue.popleft()
            level_sum += node.val

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(level_sum / level_size)

    return result
```

---

### 8. LC 513: Find Bottom Left Tree Value
**Difficulty:** Medium

**Why It's Good Practice:**
- Finding specific position in tree using BFS
- Practice with level tracking
- Multiple solution approaches (BFS vs DFS)

**Code:**
```python
def findBottomLeftValue(root):
    queue = deque([root])
    leftmost = root.val

    while queue:
        level_size = len(queue)

        for i in range(level_size):
            node = queue.popleft()

            # First node of each level
            if i == 0:
                leftmost = node.val

            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

    return leftmost
```

---

## Common Pitfalls

1. **Forgetting to capture level size:** Must store `len(queue)` before the loop, as queue size changes during iteration
2. **Not checking for null root:** Always check if root is None/null before starting BFS
3. **Adding null children to queue:** Check if children exist before adding to queue
4. **Using wrong data structure:** BFS requires queue (FIFO), not stack (LIFO)
5. **Modifying queue while iterating:** Use level_size to control iteration, not queue size directly

## Tips and Tricks

1. **Standard BFS Template:**
   ```python
   queue = deque([root])
   while queue:
       level_size = len(queue)  # Capture before loop!
       for i in range(level_size):
           node = queue.popleft()
           # Process node
           # Add children
   ```

2. **Level Tracking:**
   ```python
   level = 0
   while queue:
       level += 1
       # Process level
   ```

3. **Finding Specific Positions:**
   - First node in level: `i == 0`
   - Last node in level: `i == level_size - 1`
   - Any position: track index in loop

4. **Variations:**
   - Right side view: Take last node of each level
   - Left side view: Take first node of each level
   - Zigzag: Alternate reversal of levels
   - Bottom-up: Reverse final result or use stack

5. **Optimization:**
   - For right side view, can traverse right-to-left
   - For single value per level, no need to store all nodes
   - Use appropriate data structure (list vs single value)

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Level Order | O(n) | O(w) |
| With Level Processing | O(n) | O(w) |
| Zigzag Traversal | O(n) | O(w) |
| Right/Left Side View | O(n) | O(w) |
| Level Statistics | O(n) | O(w) |

*where n = number of nodes, w = maximum width of tree*

## Pattern Variations

### Right to Left BFS
```python
def rightToLeftBFS(root):
    queue = deque([root])
    while queue:
        level_size = len(queue)
        for _ in range(level_size):
            node = queue.popleft()
            # Add right child first for right-to-left processing
            if node.right:
                queue.append(node.right)
            if node.left:
                queue.append(node.left)
```

### BFS with Depth Tracking
```python
def bfsWithDepth(root):
    queue = deque([(root, 0)])  # (node, depth)
    while queue:
        node, depth = queue.popleft()
        # Process with depth information
        if node.left:
            queue.append((node.left, depth + 1))
        if node.right:
            queue.append((node.right, depth + 1))
```

### Level-wise Aggregation
```python
def levelAggregation(root, operation):
    """Generic level aggregation (sum, max, min, avg, etc.)"""
    result = []
    queue = deque([root])

    while queue:
        level_values = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level_values.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)

        result.append(operation(level_values))

    return result
```

## Related Patterns
- Pattern 13: DFS Preorder (alternative traversal approach)
- Pattern 14: DFS Inorder (for BST-specific operations)
- Pattern 15: DFS Postorder (for bottom-up processing)
- Pattern 16: Lowest Common Ancestor (uses traversal concepts)

---

**Next Pattern:** [Pattern 13: DFS Preorder](../Pattern-13-DFS-Preorder/README.md)
