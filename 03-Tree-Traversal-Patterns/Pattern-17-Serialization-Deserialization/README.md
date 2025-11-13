# Pattern 17: Tree Serialization and Deserialization

## Overview
Tree Serialization and Deserialization is the process of converting a tree data structure into a string format (serialization) and reconstructing the tree from that string (deserialization). This pattern is essential for storing trees, transmitting them over networks, and comparing tree structures. The key challenge is preserving the complete tree structure, including null nodes, to enable accurate reconstruction.

## Key Characteristics
- Convert tree to string format (serialization)
- Reconstruct tree from string (deserialization)
- Must preserve complete structure including nulls
- Common formats: preorder, level-order, with markers
- Time Complexity: O(n) for both operations
- Space Complexity: O(n) for storing serialized format

## When to Use This Pattern
- Saving tree to file or database
- Transmitting tree over network
- Creating deep copies of trees
- Comparing tree structures
- Caching tree structures
- Finding duplicate subtrees
- Tree persistence and storage

## Template Code

```python
from collections import deque

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

class Codec:
    """Preorder DFS approach"""

    def serialize(self, root):
        """
        Encodes a tree to a single string using preorder
        """
        result = []

        def dfs(node):
            if not node:
                result.append("null")
                return

            result.append(str(node.val))
            dfs(node.left)
            dfs(node.right)

        dfs(root)
        return ",".join(result)

    def deserialize(self, data):
        """
        Decodes your encoded data to tree
        """
        values = deque(data.split(","))

        def dfs():
            val = values.popleft()

            if val == "null":
                return None

            node = TreeNode(int(val))
            node.left = dfs()
            node.right = dfs()

            return node

        return dfs()

class CodecBFS:
    """Level-order BFS approach"""

    def serialize(self, root):
        """Serialize using level-order traversal"""
        if not root:
            return ""

        result = []
        queue = deque([root])

        while queue:
            node = queue.popleft()

            if node:
                result.append(str(node.val))
                queue.append(node.left)
                queue.append(node.right)
            else:
                result.append("null")

        return ",".join(result)

    def deserialize(self, data):
        """Deserialize from level-order format"""
        if not data:
            return None

        values = data.split(",")
        root = TreeNode(int(values[0]))
        queue = deque([root])
        i = 1

        while queue:
            node = queue.popleft()

            if i < len(values) and values[i] != "null":
                node.left = TreeNode(int(values[i]))
                queue.append(node.left)
            i += 1

            if i < len(values) and values[i] != "null":
                node.right = TreeNode(int(values[i]))
                queue.append(node.right)
            i += 1

        return root
```

```java
import java.util.*;

class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode(int val) { this.val = val; }
}

// Preorder DFS approach
public class Codec {
    private static final String NULL_MARKER = "null";
    private static final String DELIMITER = ",";

    // Encodes a tree to a single string
    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        serializeHelper(root, sb);
        return sb.toString();
    }

    private void serializeHelper(TreeNode node, StringBuilder sb) {
        if (node == null) {
            sb.append(NULL_MARKER).append(DELIMITER);
            return;
        }

        sb.append(node.val).append(DELIMITER);
        serializeHelper(node.left, sb);
        serializeHelper(node.right, sb);
    }

    // Decodes your encoded data to tree
    public TreeNode deserialize(String data) {
        Queue<String> queue = new LinkedList<>(Arrays.asList(data.split(DELIMITER)));
        return deserializeHelper(queue);
    }

    private TreeNode deserializeHelper(Queue<String> queue) {
        String val = queue.poll();

        if (val.equals(NULL_MARKER)) {
            return null;
        }

        TreeNode node = new TreeNode(Integer.parseInt(val));
        node.left = deserializeHelper(queue);
        node.right = deserializeHelper(queue);

        return node;
    }
}

// Level-order BFS approach
public class CodecBFS {
    public String serialize(TreeNode root) {
        if (root == null) return "";

        StringBuilder sb = new StringBuilder();
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();

            if (node == null) {
                sb.append("null,");
            } else {
                sb.append(node.val).append(",");
                queue.offer(node.left);
                queue.offer(node.right);
            }
        }

        return sb.toString();
    }

    public TreeNode deserialize(String data) {
        if (data.isEmpty()) return null;

        String[] values = data.split(",");
        TreeNode root = new TreeNode(Integer.parseInt(values[0]));
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        int i = 1;

        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();

            if (i < values.length && !values[i].equals("null")) {
                node.left = new TreeNode(Integer.parseInt(values[i]));
                queue.offer(node.left);
            }
            i++;

            if (i < values.length && !values[i].equals("null")) {
                node.right = new TreeNode(Integer.parseInt(values[i]));
                queue.offer(node.right);
            }
            i++;
        }

        return root;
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

Preorder Serialization:
"1,2,null,null,3,4,null,null,5,null,null"

Process:
  Visit 1 → "1"
  Visit 2 (left) → "1,2"
  Visit null (2's left) → "1,2,null"
  Visit null (2's right) → "1,2,null,null"
  Visit 3 (1's right) → "1,2,null,null,3"
  Visit 4 (3's left) → "1,2,null,null,3,4"
  Visit null (4's left) → "1,2,null,null,3,4,null"
  Visit null (4's right) → "1,2,null,null,3,4,null,null"
  Visit 5 (3's right) → "1,2,null,null,3,4,null,null,5"
  Visit null (5's left) → "1,2,null,null,3,4,null,null,5,null"
  Visit null (5's right) → "1,2,null,null,3,4,null,null,5,null,null"

Level-order Serialization:
"1,2,3,null,null,4,5,null,null,null,null"

Process:
  Level 0: [1]
  Level 1: [2, 3]
  Level 2: [null, null, 4, 5]
  Level 3: [null, null, null, null]

Deserialization (Preorder):
  Read "1" → Create node 1
  Read "2" → Create node 2, set as 1.left
  Read "null" → 2.left = null
  Read "null" → 2.right = null
  Read "3" → Create node 3, set as 1.right
  Read "4" → Create node 4, set as 3.left
  ... and so on
```

## Problems from Spreadsheet

### 1. LC 297: Serialize and Deserialize Binary Tree
**Difficulty:** Hard

**Problem:** Design algorithm to serialize and deserialize binary tree.

**Approach:**
- **Preorder DFS:** Visit root, left, right, mark nulls
- **Level-order BFS:** Level by level, include nulls
- Both preserve structure completely
- Preorder more intuitive for recursion
- Level-order more compact for balanced trees

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
class Codec:
    def serialize(self, root):
        """Preorder serialization"""
        def dfs(node):
            if not node:
                return "null"

            return (str(node.val) + "," +
                   dfs(node.left) + "," +
                   dfs(node.right))

        return dfs(root)

    def deserialize(self, data):
        """Preorder deserialization"""
        def dfs(values):
            val = next(values)

            if val == "null":
                return None

            node = TreeNode(int(val))
            node.left = dfs(values)
            node.right = dfs(values)

            return node

        return dfs(iter(data.split(",")))

class CodecBFS:
    def serialize(self, root):
        """BFS serialization"""
        if not root:
            return ""

        result = []
        queue = deque([root])

        while queue:
            node = queue.popleft()

            if node:
                result.append(str(node.val))
                queue.append(node.left)
                queue.append(node.right)
            else:
                result.append("null")

        # Remove trailing nulls
        while result and result[-1] == "null":
            result.pop()

        return ",".join(result)

    def deserialize(self, data):
        """BFS deserialization"""
        if not data:
            return None

        values = data.split(",")
        root = TreeNode(int(values[0]))
        queue = deque([root])
        i = 1

        while queue and i < len(values):
            node = queue.popleft()

            # Left child
            if values[i] != "null":
                node.left = TreeNode(int(values[i]))
                queue.append(node.left)
            i += 1

            # Right child
            if i < len(values) and values[i] != "null":
                node.right = TreeNode(int(values[i]))
                queue.append(node.right)
            i += 1

        return root
```

```java
public class Codec {
    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        serializeHelper(root, sb);
        return sb.toString();
    }

    private void serializeHelper(TreeNode node, StringBuilder sb) {
        if (node == null) {
            sb.append("null,");
            return;
        }

        sb.append(node.val).append(",");
        serializeHelper(node.left, sb);
        serializeHelper(node.right, sb);
    }

    public TreeNode deserialize(String data) {
        Queue<String> nodes = new LinkedList<>(Arrays.asList(data.split(",")));
        return deserializeHelper(nodes);
    }

    private TreeNode deserializeHelper(Queue<String> nodes) {
        String val = nodes.poll();

        if (val.equals("null")) {
            return null;
        }

        TreeNode node = new TreeNode(Integer.parseInt(val));
        node.left = deserializeHelper(nodes);
        node.right = deserializeHelper(nodes);

        return node;
    }
}
```

---

### 2. LC 572: Subtree of Another Tree
**Difficulty:** Easy

**Problem:** Check if tree s is subtree of tree t.

**Approach:**
- **Method 1:** Serialize both trees, check if s's serialization is substring of t's
- **Method 2:** For each node in t, check if subtree matches s
- **Method 3:** Use tree hashing
- Serialization approach is elegant but uses more space

**Time Complexity:** O(m * n) for matching, O(m + n) for serialization
**Space Complexity:** O(m + n)

**Code:**
```python
# Approach 1: Serialization
def isSubtree(root, subRoot):
    def serialize(node):
        if not node:
            return "null"
        return f"#{node.val},{serialize(node.left)},{serialize(node.right)}"

    # Use # to avoid false matches (e.g., "12" vs "1","2")
    return serialize(subRoot) in serialize(root)

# Approach 2: Direct comparison
def isSubtree(root, subRoot):
    def is_same(p, q):
        if not p and not q:
            return True
        if not p or not q:
            return False
        return (p.val == q.val and
                is_same(p.left, q.left) and
                is_same(p.right, q.right))

    def dfs(node):
        if not node:
            return False

        if is_same(node, subRoot):
            return True

        return dfs(node.left) or dfs(node.right)

    return dfs(root)

# Approach 3: Tree hashing
def isSubtree(root, subRoot):
    from collections import defaultdict

    def hash_tree(node, memo):
        if not node:
            return "#"

        left_hash = hash_tree(node.left, memo)
        right_hash = hash_tree(node.right, memo)

        tree_hash = f"{node.val},{left_hash},{right_hash}"
        memo[tree_hash].append(node)

        return tree_hash

    memo = defaultdict(list)
    target_hash = hash_tree(subRoot, defaultdict(list))
    hash_tree(root, memo)

    return target_hash in memo
```

```java
// Serialization approach
public boolean isSubtree(TreeNode root, TreeNode subRoot) {
    return serialize(root).contains(serialize(subRoot));
}

private String serialize(TreeNode node) {
    if (node == null) {
        return "null";
    }

    return "#" + node.val + "," + serialize(node.left) + "," + serialize(node.right);
}

// Direct comparison approach
public boolean isSubtree(TreeNode root, TreeNode subRoot) {
    if (root == null) {
        return false;
    }

    if (isSame(root, subRoot)) {
        return true;
    }

    return isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot);
}

private boolean isSame(TreeNode p, TreeNode q) {
    if (p == null && q == null) {
        return true;
    }

    if (p == null || q == null) {
        return false;
    }

    return p.val == q.val && isSame(p.left, q.left) && isSame(p.right, q.right);
}
```

---

### 3. LC 652: Find Duplicate Subtrees
**Difficulty:** Medium

**Problem:** Find all duplicate subtrees (return one node from each duplicate set).

**Approach:**
- Serialize each subtree using postorder
- Use hashmap to track serialization frequencies
- When serialization seen second time, add to result
- Postorder ensures subtrees processed before parent

**Time Complexity:** O(n²) worst case (due to string operations), O(n) with hashing
**Space Complexity:** O(n)

**Code:**
```python
def findDuplicateSubtrees(root):
    from collections import defaultdict

    subtrees = defaultdict(int)
    result = []

    def serialize(node):
        if not node:
            return "null"

        # Postorder: process children first
        serialization = (f"{serialize(node.left)},"
                        f"{serialize(node.right)},"
                        f"{node.val}")

        subtrees[serialization] += 1

        # Add to result on second occurrence
        if subtrees[serialization] == 2:
            result.append(node)

        return serialization

    serialize(root)
    return result

# Optimized with tuple hashing
def findDuplicateSubtrees_optimized(root):
    from collections import defaultdict

    trees = defaultdict(int)
    result = []

    def dfs(node):
        if not node:
            return None

        # Use tuple for better hashing
        key = (node.val, dfs(node.left), dfs(node.right))

        trees[key] += 1

        if trees[key] == 2:
            result.append(node)

        return key

    dfs(root)
    return result
```

```java
public List<TreeNode> findDuplicateSubtrees(TreeNode root) {
    Map<String, Integer> map = new HashMap<>();
    List<TreeNode> result = new ArrayList<>();
    serialize(root, map, result);
    return result;
}

private String serialize(TreeNode node, Map<String, Integer> map, List<TreeNode> result) {
    if (node == null) {
        return "null";
    }

    String left = serialize(node.left, map, result);
    String right = serialize(node.right, map, result);

    String serialization = left + "," + right + "," + node.val;

    map.put(serialization, map.getOrDefault(serialization, 0) + 1);

    if (map.get(serialization) == 2) {
        result.add(node);
    }

    return serialization;
}
```

---

## Additional Practice Problems

### 4. LC 449: Serialize and Deserialize BST
**Difficulty:** Medium

**Why It's Good Practice:**
- BST-specific optimization (no need for null markers)
- Can use preorder alone (BST property allows reconstruction)
- More compact serialization
- Understanding BST properties

**Code:**
```python
class Codec:
    def serialize(self, root):
        """Preorder without null markers (BST property)"""
        result = []

        def dfs(node):
            if not node:
                return
            result.append(str(node.val))
            dfs(node.left)
            dfs(node.right)

        dfs(root)
        return ",".join(result)

    def deserialize(self, data):
        """Reconstruct using BST property"""
        if not data:
            return None

        values = list(map(int, data.split(",")))

        def build(lower, upper):
            if not values:
                return None

            if values[0] < lower or values[0] > upper:
                return None

            val = values.pop(0)
            node = TreeNode(val)
            node.left = build(lower, val)
            node.right = build(val, upper)

            return node

        return build(float('-inf'), float('inf'))
```

---

### 5. LC 428: Serialize and Deserialize N-ary Tree
**Difficulty:** Hard

**Why It's Good Practice:**
- Extension to N-ary trees
- Need to track number of children
- Different serialization strategy
- More complex deserialization

**Code:**
```python
class Node:
    def __init__(self, val=None, children=None):
        self.val = val
        self.children = children if children is not None else []

class Codec:
    def serialize(self, root):
        if not root:
            return ""

        result = []

        def dfs(node):
            if not node:
                return

            result.append(str(node.val))
            result.append(str(len(node.children)))

            for child in node.children:
                dfs(child)

        dfs(root)
        return ",".join(result)

    def deserialize(self, data):
        if not data:
            return None

        values = iter(data.split(","))

        def dfs():
            val = int(next(values))
            num_children = int(next(values))

            node = Node(val)
            node.children = [dfs() for _ in range(num_children)]

            return node

        return dfs()
```

---

### 6. LC 331: Verify Preorder Serialization
**Difficulty:** Medium

**Why It's Good Practice:**
- Validate serialization without building tree
- Understanding tree structure properties
- Practice with degree counting
- Space-efficient validation

**Code:**
```python
def isValidSerialization(preorder):
    """
    Use slot counting: each node provides slots for children
    """
    slots = 1  # Root slot

    for node in preorder.split(","):
        slots -= 1  # Consume a slot

        if slots < 0:
            return False

        if node != "#":
            slots += 2  # Non-null provides 2 child slots

    return slots == 0
```

---

### 7. Encode and Decode Strings
**Difficulty:** Medium

**Why It's Good Practice:**
- Related serialization problem
- Handling delimiter conflicts
- Different encoding strategies
- Foundation for tree serialization

**Code:**
```python
class Codec:
    def encode(self, strs):
        """Encode list of strings to single string"""
        return "".join(f"{len(s)}:{s}" for s in strs)

    def decode(self, s):
        """Decode single string to list of strings"""
        result = []
        i = 0

        while i < len(s):
            # Find length
            j = s.find(":", i)
            length = int(s[i:j])

            # Extract string
            result.append(s[j+1:j+1+length])
            i = j + 1 + length

        return result
```

---

## Common Pitfalls

1. **Not marking null nodes:** Must include nulls to preserve structure
2. **Delimiter conflicts:** Choose delimiter that won't appear in values (or escape it)
3. **Wrong traversal order:** Must use same order for serialize and deserialize
4. **Not handling edge cases:** Empty tree, single node, negative values
5. **String concatenation performance:** Use StringBuilder/list for efficiency
6. **Forgetting to trim trailing nulls:** Can optimize space in level-order
7. **Integer overflow:** Consider value ranges in serialization

## Tips and Tricks

1. **Choosing Traversal:**
   ```
   Preorder: Most intuitive, matches construction order
   Level-order: More compact for balanced trees
   Postorder: Good for bottom-up processing
   Inorder: Not sufficient alone (needs preorder/postorder)
   ```

2. **Null Marker:**
   ```python
   # Common choices
   "null", "None", "#", "X", "-1" (if values positive)

   # Add prefix to avoid substring false matches
   f"#{val}" instead of just f"{val}"
   ```

3. **Delimiter Choice:**
   ```python
   ",": Most common, but watch for negative numbers
   " ": Space, good for readability
   Custom encoding: length-prefixed strings
   ```

4. **Optimization Techniques:**
   ```python
   # BST: No null markers needed
   # Complete tree: Can use array indexing
   # N-ary tree: Store child count
   # Trim trailing nulls in level-order
   ```

5. **Testing Strategy:**
   ```python
   # Test cases
   - Empty tree
   - Single node
   - Left-skewed tree
   - Right-skewed tree
   - Perfect balanced tree
   - Negative values
   - Large values
   ```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Serialize (DFS) | O(n) | O(h) recursion |
| Deserialize (DFS) | O(n) | O(h) recursion |
| Serialize (BFS) | O(n) | O(w) queue |
| Deserialize (BFS) | O(n) | O(w) queue |
| Find Duplicate Subtrees | O(n²) | O(n) |
| Subtree Matching | O(m * n) | O(m + n) |

*where n = nodes, h = height, w = width, m = subtree size*

## Pattern Variations

### Compact BST Serialization
```python
def serialize_bst_compact(root):
    """No nulls needed for BST"""
    result = []

    def preorder(node):
        if not node:
            return
        result.append(str(node.val))
        preorder(node.left)
        preorder(node.right)

    preorder(root)
    return ",".join(result)
```

### Binary Serialization
```python
def serialize_binary(root):
    """Use binary format instead of strings"""
    import struct

    result = []

    def dfs(node):
        if not node:
            result.append(struct.pack('i', -1))  # null marker
            return

        result.append(struct.pack('i', node.val))
        dfs(node.left)
        dfs(node.right)

    dfs(root)
    return b''.join(result)
```

### With Parent Pointers
```python
class NodeWithParent:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
        self.parent = None

def serialize_with_parent(root):
    """Serialize tree with parent pointers"""
    nodes = []

    def dfs(node):
        if not node:
            return -1

        idx = len(nodes)
        parent_idx = dfs_parent_index(node.parent) if node.parent else -1

        nodes.append((node.val, parent_idx))

        dfs(node.left)
        dfs(node.right)

        return idx

    dfs(root)
    return nodes
```

### Merkle Tree Serialization
```python
def serialize_merkle(root):
    """Serialize with cryptographic hashes"""
    import hashlib

    def hash_subtree(node):
        if not node:
            return hashlib.sha256(b"null").hexdigest()

        left_hash = hash_subtree(node.left)
        right_hash = hash_subtree(node.right)

        combined = f"{node.val},{left_hash},{right_hash}"
        return hashlib.sha256(combined.encode()).hexdigest()

    return hash_subtree(root)
```

## Advanced Topics

### Succinct Tree Representation
- Space-efficient encoding using bit vectors
- O(n) space with O(1) navigation
- Level-Order Unary Degree Sequence (LOUDS)

### Tree Isomorphism
- Compare tree structures ignoring node values
- Canonical serialization
- Hash-based comparison

### Persistent Trees
- Store multiple versions efficiently
- Path copying for updates
- Functional data structures

## Related Patterns
- Pattern 12: BFS Level Order (for level-order serialization)
- Pattern 13: DFS Preorder (most common serialization order)
- Pattern 15: DFS Postorder (for duplicate subtree detection)
- Pattern 16: Lowest Common Ancestor (uses tree structure understanding)

---

**Previous Pattern:** [Pattern 16: Lowest Common Ancestor](../Pattern-16-Lowest-Common-Ancestor/README.md)
