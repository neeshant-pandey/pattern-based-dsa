# Pattern 22: Deep Copy / Graph Cloning

## Overview
Deep Copy/Cloning pattern creates an independent copy of a graph structure where nodes and edges are duplicated. This pattern is essential when you need to preserve the original graph while making modifications, or when creating snapshots of graph states. The challenge lies in maintaining the exact structure including cycles and maintaining proper references between cloned nodes.

## Key Characteristics
- Creates completely independent copy of graph
- Preserves all node values and edge connections
- Handles cycles correctly (no infinite loops)
- Uses HashMap to track original → clone mapping
- Works with DFS, BFS, or iterative approaches
- Time Complexity: O(V + E)
- Space Complexity: O(V) for cloned nodes and mapping

## When to Use This Pattern
- Cloning linked lists with random pointers
- Copying graph structures
- Creating independent instances of data structures
- Snapshotting graph states
- Deep copying trees with parent pointers
- Duplicating complex nested structures

## Template Code

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []

def cloneGraph_DFS(node):
    """
    Clone graph using DFS
    Returns deep copy of the graph
    """
    if not node:
        return None

    # Map original nodes to clones
    cloned = {}

    def dfs(node):
        if node in cloned:
            return cloned[node]

        # Create clone
        clone = Node(node.val)
        cloned[node] = clone

        # Clone all neighbors
        for neighbor in node.neighbors:
            clone.neighbors.append(dfs(neighbor))

        return clone

    return dfs(node)

def cloneGraph_BFS(node):
    """
    Clone graph using BFS
    """
    if not node:
        return None

    from collections import deque

    cloned = {node: Node(node.val)}
    queue = deque([node])

    while queue:
        curr = queue.popleft()

        for neighbor in curr.neighbors:
            if neighbor not in cloned:
                # Create clone
                cloned[neighbor] = Node(neighbor.val)
                queue.append(neighbor)

            # Add cloned neighbor
            cloned[curr].neighbors.append(cloned[neighbor])

    return cloned[node]

# Clone with random pointer
class NodeWithRandom:
    def __init__(self, val, next=None, random=None):
        self.val = val
        self.next = next
        self.random = random

def copyRandomList(head):
    """
    Clone linked list with random pointers
    """
    if not head:
        return None

    cloned = {}

    # First pass: create all nodes
    curr = head
    while curr:
        cloned[curr] = NodeWithRandom(curr.val)
        curr = curr.next

    # Second pass: link nodes
    curr = head
    while curr:
        if curr.next:
            cloned[curr].next = cloned[curr.next]
        if curr.random:
            cloned[curr].random = cloned[curr.random]
        curr = curr.next

    return cloned[head]

# In-place cloning (space optimization)
def copyRandomList_InPlace(head):
    """
    Clone with O(1) space using interweaving
    """
    if not head:
        return None

    # Step 1: Create clones and interweave
    curr = head
    while curr:
        clone = NodeWithRandom(curr.val)
        clone.next = curr.next
        curr.next = clone
        curr = clone.next

    # Step 2: Set random pointers
    curr = head
    while curr:
        if curr.random:
            curr.next.random = curr.random.next
        curr = curr.next.next

    # Step 3: Separate lists
    curr = head
    clone_head = head.next
    while curr:
        clone = curr.next
        curr.next = clone.next
        if clone.next:
            clone.next = clone.next.next
        curr = curr.next

    return clone_head
```

```java
import java.util.*;

class Node {
    public int val;
    public List<Node> neighbors;

    public Node(int val) {
        this.val = val;
        this.neighbors = new ArrayList<>();
    }
}

class Solution {
    // DFS approach
    private Map<Node, Node> cloned = new HashMap<>();

    public Node cloneGraph(Node node) {
        if (node == null) {
            return null;
        }

        if (cloned.containsKey(node)) {
            return cloned.get(node);
        }

        // Create clone
        Node clone = new Node(node.val);
        cloned.put(node, clone);

        // Clone neighbors
        for (Node neighbor : node.neighbors) {
            clone.neighbors.add(cloneGraph(neighbor));
        }

        return clone;
    }

    // BFS approach
    public Node cloneGraphBFS(Node node) {
        if (node == null) {
            return null;
        }

        Map<Node, Node> cloned = new HashMap<>();
        Queue<Node> queue = new LinkedList<>();

        cloned.put(node, new Node(node.val));
        queue.offer(node);

        while (!queue.isEmpty()) {
            Node curr = queue.poll();

            for (Node neighbor : curr.neighbors) {
                if (!cloned.containsKey(neighbor)) {
                    cloned.put(neighbor, new Node(neighbor.val));
                    queue.offer(neighbor);
                }

                cloned.get(curr).neighbors.add(cloned.get(neighbor));
            }
        }

        return cloned.get(node);
    }
}

// Clone linked list with random pointer
class NodeWithRandom {
    int val;
    NodeWithRandom next;
    NodeWithRandom random;

    public NodeWithRandom(int val) {
        this.val = val;
    }
}

class RandomListCloner {
    public NodeWithRandom copyRandomList(NodeWithRandom head) {
        if (head == null) {
            return null;
        }

        Map<NodeWithRandom, NodeWithRandom> cloned = new HashMap<>();

        // First pass: create nodes
        NodeWithRandom curr = head;
        while (curr != null) {
            cloned.put(curr, new NodeWithRandom(curr.val));
            curr = curr.next;
        }

        // Second pass: link nodes
        curr = head;
        while (curr != null) {
            if (curr.next != null) {
                cloned.get(curr).next = cloned.get(curr.next);
            }
            if (curr.random != null) {
                cloned.get(curr).random = cloned.get(curr.random);
            }
            curr = curr.next;
        }

        return cloned.get(head);
    }
}
```

## Visual Representation

```
Original Graph:
    1 ─── 2
    │     │
    └─────┘

Cloning Process (DFS):
Start at node 1:
1. Create clone of 1
2. Process neighbors [2]
3. Create clone of 2
4. Process neighbors [1]
5. Node 1 already cloned, return reference

Result: Same structure with new node objects

Clone Map:
original_1 → clone_1
original_2 → clone_2

Linked List with Random:
Original:
1 → 2 → 3 → null
│   │   │
│   └───┼──→ (random pointers)
└───────┘

Clone Process:
Step 1: Clone all nodes
{1: 1', 2: 2', 3: 3'}

Step 2: Link next pointers
1' → 2' → 3' → null

Step 3: Link random pointers
(using mapping from original to clone)

In-place Interweaving:
Original: 1 → 2 → 3
After:    1 → 1' → 2 → 2' → 3 → 3'
```

## Problems from Spreadsheet

### 1. LC 133: Clone Graph
**Difficulty:** Medium

**Problem:** Return a deep copy of an undirected graph.

**Approach:**
- DFS/BFS traversal
- HashMap to track original→clone mapping
- Clone node then recursively clone neighbors

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []

def cloneGraph(node):
    if not node:
        return None

    cloned = {}

    def dfs(node):
        if node in cloned:
            return cloned[node]

        clone = Node(node.val)
        cloned[node] = clone

        for neighbor in node.neighbors:
            clone.neighbors.append(dfs(neighbor))

        return clone

    return dfs(node)
```

**BFS Solution:**
```python
from collections import deque

def cloneGraph(node):
    if not node:
        return None

    cloned = {node: Node(node.val)}
    queue = deque([node])

    while queue:
        curr = queue.popleft()

        for neighbor in curr.neighbors:
            if neighbor not in cloned:
                cloned[neighbor] = Node(neighbor.val)
                queue.append(neighbor)

            cloned[curr].neighbors.append(cloned[neighbor])

    return cloned[node]
```

---

### 2. LC 138: Copy List with Random Pointer
**Difficulty:** Medium

**Problem:** Deep copy linked list where each node has next and random pointer.

**Approach:**
- Two-pass algorithm
- First pass: clone all nodes
- Second pass: link next and random pointers

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
class Node:
    def __init__(self, x, next=None, random=None):
        self.val = x
        self.next = next
        self.random = random

def copyRandomList(head):
    if not head:
        return None

    # Map original to clone
    cloned = {}

    # First pass: create all nodes
    curr = head
    while curr:
        cloned[curr] = Node(curr.val)
        curr = curr.next

    # Second pass: link nodes
    curr = head
    while curr:
        if curr.next:
            cloned[curr].next = cloned[curr.next]
        if curr.random:
            cloned[curr].random = cloned[curr.random]
        curr = curr.next

    return cloned[head]
```

**O(1) Space Solution:**
```python
def copyRandomList(head):
    if not head:
        return None

    # Step 1: Interweave original and clone
    curr = head
    while curr:
        clone = Node(curr.val)
        clone.next = curr.next
        curr.next = clone
        curr = clone.next

    # Step 2: Set random pointers
    curr = head
    while curr:
        if curr.random:
            curr.next.random = curr.random.next
        curr = curr.next.next

    # Step 3: Separate lists
    curr = head
    clone_head = head.next
    while curr:
        clone = curr.next
        curr.next = clone.next
        if clone.next:
            clone.next = clone.next.next
        curr = curr.next

    return clone_head
```

---

### 3. LC 1334: Find City with Smallest Number of Neighbors
**Difficulty:** Medium

**Problem:** Find the city with smallest number of reachable cities within distance threshold.

**Approach:**
- Run Floyd-Warshall or Dijkstra from each city
- Count reachable cities for each
- Return city with minimum count (largest index if tie)

**Time Complexity:** O(V^3) or O(V * E log V)
**Space Complexity:** O(V^2)

**Code:**
```python
def findTheCity(n, edges, distanceThreshold):
    # Initialize distance matrix
    dist = [[float('inf')] * n for _ in range(n)]

    for i in range(n):
        dist[i][i] = 0

    for u, v, w in edges:
        dist[u][v] = w
        dist[v][u] = w

    # Floyd-Warshall
    for k in range(n):
        for i in range(n):
            for j in range(n):
                dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])

    # Count reachable cities
    min_count = n
    result = 0

    for i in range(n):
        count = sum(1 for j in range(n) if i != j and dist[i][j] <= distanceThreshold)

        if count <= min_count:
            min_count = count
            result = i

    return result
```

---

### 4. LC 1490: Clone N-ary Tree
**Difficulty:** Medium

**Problem:** Clone an N-ary tree.

**Approach:**
- Recursive DFS to clone each node
- Clone all children recursively
- HashMap to track cloned nodes (if cycles possible)

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
class Node:
    def __init__(self, val=None, children=None):
        self.val = val
        self.children = children if children is not None else []

def cloneTree(root):
    if not root:
        return None

    # Create clone of root
    clone = Node(root.val)

    # Clone all children
    for child in root.children:
        clone.children.append(cloneTree(child))

    return clone
```

**With HashMap (handles cycles):**
```python
def cloneTree(root):
    if not root:
        return None

    cloned = {}

    def dfs(node):
        if not node:
            return None

        if node in cloned:
            return cloned[node]

        clone = Node(node.val)
        cloned[node] = clone

        for child in node.children:
            clone.children.append(dfs(child))

        return clone

    return dfs(root)
```

---

## Additional Practice Problems

### 1. LC 1485: Clone Binary Tree with Random Pointer
**Difficulty:** Medium

**Why It's Good Practice:**
- Combines tree structure with random pointers
- Similar to linked list with random pointer
- Good for understanding node mapping

**Code:**
```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None, random=None):
        self.val = val
        self.left = left
        self.right = right
        self.random = random

def copyRandomBinaryTree(root):
    if not root:
        return None

    cloned = {}

    def dfs(node):
        if not node:
            return None

        if node in cloned:
            return cloned[node]

        clone = TreeNode(node.val)
        cloned[node] = clone

        clone.left = dfs(node.left)
        clone.right = dfs(node.right)
        clone.random = dfs(node.random)

        return clone

    return dfs(root)
```

---

### 2. LC 428: Serialize and Deserialize N-ary Tree
**Difficulty:** Hard

**Why It's Good Practice:**
- Related to deep copying
- Understanding tree structure preservation
- Serialization as a form of cloning

---

### 3. Deep Copy Doubly Linked List
**Difficulty:** Medium

**Why It's Good Practice:**
- Multiple pointer management
- Similar to random pointer list
- Good for understanding bidirectional references

**Code:**
```python
class DoublyNode:
    def __init__(self, val, prev=None, next=None):
        self.val = val
        self.prev = prev
        self.next = next

def cloneDoublyList(head):
    if not head:
        return None

    cloned = {}

    # First pass: create nodes
    curr = head
    while curr:
        cloned[curr] = DoublyNode(curr.val)
        curr = curr.next

    # Second pass: link nodes
    curr = head
    while curr:
        if curr.next:
            cloned[curr].next = cloned[curr.next]
        if curr.prev:
            cloned[curr].prev = cloned[curr.prev]
        curr = curr.next

    return cloned[head]
```

---

## Common Pitfalls

1. **Infinite loops with cycles** - Must track visited/cloned nodes
2. **Shallow copy instead of deep** - Ensure all nodes are new objects
3. **Forgetting to map nodes** - HashMap is essential for reference preservation
4. **Wrong pointer assignments** - Clone all pointers, not just next
5. **Not handling null pointers** - Check before cloning
6. **Memory leaks in iterative solutions** - Properly clean up references

## Tips and Tricks

1. **Clone Mapping Pattern:**
   ```python
   cloned = {}  # original → clone

   if node in cloned:
       return cloned[node]

   clone = Node(node.val)
   cloned[node] = clone
   ```

2. **Two-Pass for Complex Pointers:**
   ```python
   # Pass 1: Create all nodes
   for node in all_nodes:
       cloned[node] = Node(node.val)

   # Pass 2: Link all pointers
   for node in all_nodes:
       cloned[node].next = cloned.get(node.next)
       cloned[node].random = cloned.get(node.random)
   ```

3. **In-place Interweaving (O(1) space):**
   ```python
   # Insert clones after originals
   # original: 1 → 2 → 3
   # result:   1 → 1' → 2 → 2' → 3 → 3'
   ```

4. **DFS Template:**
   ```python
   def clone(node):
       if not node or node in cloned:
           return cloned.get(node)

       clone = Node(node.val)
       cloned[node] = clone

       # Clone all references
       clone.left = clone(node.left)
       clone.right = clone(node.right)

       return clone
   ```

5. **BFS Template:**
   ```python
   queue = deque([root])
   cloned[root] = Node(root.val)

   while queue:
       node = queue.popleft()

       for neighbor in node.neighbors:
           if neighbor not in cloned:
               cloned[neighbor] = Node(neighbor.val)
               queue.append(neighbor)

           cloned[node].neighbors.append(cloned[neighbor])
   ```

## Pattern Variations

### Clone with Modification
```python
def cloneAndModify(node, transform):
    """Clone graph while applying transformation"""
    cloned = {}

    def dfs(node):
        if node in cloned:
            return cloned[node]

        clone = Node(transform(node.val))  # Apply transformation
        cloned[node] = clone

        for neighbor in node.neighbors:
            clone.neighbors.append(dfs(neighbor))

        return clone

    return dfs(node)
```

### Clone Subgraph
```python
def cloneSubgraph(root, condition):
    """Clone only nodes satisfying condition"""
    cloned = {}

    def dfs(node):
        if not node or not condition(node):
            return None

        if node in cloned:
            return cloned[node]

        clone = Node(node.val)
        cloned[node] = clone

        for neighbor in node.neighbors:
            cloned_neighbor = dfs(neighbor)
            if cloned_neighbor:
                clone.neighbors.append(cloned_neighbor)

        return clone

    return dfs(root)
```

### Clone with Parent Pointers
```python
class NodeWithParent:
    def __init__(self, val, left=None, right=None, parent=None):
        self.val = val
        self.left = left
        self.right = right
        self.parent = parent

def cloneWithParent(root):
    if not root:
        return None

    cloned = {}

    def dfs(node):
        if not node:
            return None

        if node in cloned:
            return cloned[node]

        clone = NodeWithParent(node.val)
        cloned[node] = clone

        clone.left = dfs(node.left)
        clone.right = dfs(node.right)

        # Set parent pointers
        if clone.left:
            clone.left.parent = clone
        if clone.right:
            clone.right.parent = clone

        return clone

    return dfs(root)
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Clone Graph (DFS) | O(V + E) | O(V) |
| Clone Graph (BFS) | O(V + E) | O(V) |
| Clone List with Random | O(n) | O(n) |
| Clone List (in-place) | O(n) | O(1) |
| Clone N-ary Tree | O(n) | O(n) |
| Clone Binary Tree | O(n) | O(h) |

## Optimization Techniques

### 1. In-place Cloning
```python
# For linked lists, interweave nodes to avoid HashMap
# Space: O(1) instead of O(n)
```

### 2. Iterative vs Recursive
```python
# Use iterative for very deep graphs to avoid stack overflow
def clone_iterative(root):
    if not root:
        return None

    cloned = {root: Node(root.val)}
    stack = [root]

    while stack:
        node = stack.pop()

        for neighbor in node.neighbors:
            if neighbor not in cloned:
                cloned[neighbor] = Node(neighbor.val)
                stack.append(neighbor)

            cloned[node].neighbors.append(cloned[neighbor])

    return cloned[root]
```

### 3. Lazy Cloning
```python
# Clone nodes only when accessed
class LazyClone:
    def __init__(self, original):
        self.original = original
        self.cloned = {}

    def get_clone(self, node):
        if node not in self.cloned:
            self.cloned[node] = Node(node.val)
        return self.cloned[node]
```

## Common Extensions

### Serialize and Deserialize
```python
def serialize(root):
    """Serialize graph for deep copy"""
    if not root:
        return ""

    from collections import deque
    import json

    visited = set()
    adjacency = {}
    queue = deque([root])
    visited.add(root)

    while queue:
        node = queue.popleft()
        adjacency[node.val] = [n.val for n in node.neighbors]

        for neighbor in node.neighbors:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return json.dumps(adjacency)

def deserialize(data):
    """Deserialize to create clone"""
    if not data:
        return None

    import json
    adjacency = json.loads(data)

    nodes = {val: Node(val) for val in adjacency}

    for val, neighbors in adjacency.items():
        nodes[val].neighbors = [nodes[n] for n in neighbors]

    return nodes[list(adjacency.keys())[0]]
```

### Clone with Statistics
```python
def cloneWithStats(root):
    """Clone while collecting statistics"""
    cloned = {}
    stats = {'nodes': 0, 'edges': 0}

    def dfs(node):
        if node in cloned:
            return cloned[node]

        clone = Node(node.val)
        cloned[node] = clone
        stats['nodes'] += 1

        for neighbor in node.neighbors:
            clone.neighbors.append(dfs(neighbor))
            stats['edges'] += 1

        return clone

    root_clone = dfs(root)
    return root_clone, stats
```

## Related Patterns
- Pattern 18: DFS Connected Components (traversal foundation)
- Pattern 19: BFS Connected Components (alternative traversal)
- Pattern 23: Dijkstra's Algorithm (graph algorithms on clones)
- Serialization/Deserialization (related to cloning)

---

**Next Pattern:** [Pattern 23: Dijkstra's Algorithm](../Pattern-23-Dijkstras-Algorithm/README.md)
