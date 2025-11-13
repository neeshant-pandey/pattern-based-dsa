# Pattern 20: DFS Cycle Detection

## Overview
DFS Cycle Detection pattern uses Depth-First Search to identify cycles in directed and undirected graphs. A cycle exists when you can start at a node and follow edges to return to that same node. This pattern is crucial for determining if a graph is acyclic (DAG - Directed Acyclic Graph), which is required for many graph algorithms like topological sorting.

## Key Characteristics
- Uses three states: unvisited, visiting (in current path), visited (processed)
- Detects back edges (edges to ancestors in DFS tree)
- Different logic for directed vs undirected graphs
- Can detect all cycles or just determine if any cycle exists
- Time Complexity: O(V + E)
- Space Complexity: O(V) for recursion stack and state tracking

## When to Use This Pattern
- Checking if graph is a DAG (Directed Acyclic Graph)
- Detecting circular dependencies
- Validating course prerequisites
- Finding if topological sort is possible
- Detecting deadlocks in resource allocation
- Validating compilation order

## Template Code

```python
def has_cycle_directed(graph):
    """
    Detect cycle in directed graph
    Uses 3-color marking: white (unvisited), gray (visiting), black (visited)
    """
    WHITE, GRAY, BLACK = 0, 1, 2
    color = {node: WHITE for node in graph}

    def dfs(node):
        """Returns True if cycle detected"""
        if color[node] == GRAY:  # Back edge found
            return True

        if color[node] == BLACK:  # Already processed
            return False

        color[node] = GRAY  # Mark as visiting

        for neighbor in graph.get(node, []):
            if dfs(neighbor):
                return True

        color[node] = BLACK  # Mark as visited
        return False

    # Check all components
    for node in graph:
        if color[node] == WHITE:
            if dfs(node):
                return True

    return False

def has_cycle_undirected(graph):
    """
    Detect cycle in undirected graph
    Track parent to avoid false positive from bidirectional edges
    """
    visited = set()

    def dfs(node, parent):
        """Returns True if cycle detected"""
        visited.add(node)

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:  # Visited but not parent = cycle
                return True

        return False

    # Check all components
    for node in graph:
        if node not in visited:
            if dfs(node, None):
                return True

    return False

# Find actual cycle path
def find_cycle_path(graph):
    """
    Find one cycle in directed graph
    Returns the cycle as a list of nodes
    """
    WHITE, GRAY, BLACK = 0, 1, 2
    color = {}
    parent = {}
    cycle = []

    def dfs(node):
        """Returns True if cycle detected"""
        color[node] = GRAY

        for neighbor in graph.get(node, []):
            parent[neighbor] = node

            if color.get(neighbor, WHITE) == GRAY:
                # Build cycle path
                cycle_node = node
                cycle.append(neighbor)
                while cycle_node != neighbor:
                    cycle.append(cycle_node)
                    cycle_node = parent[cycle_node]
                cycle.reverse()
                return True

            if color.get(neighbor, WHITE) == WHITE:
                if dfs(neighbor):
                    return True

        color[node] = BLACK
        return False

    for node in graph:
        if color.get(node, WHITE) == WHITE:
            if dfs(node):
                return cycle

    return []
```

```java
import java.util.*;

class Solution {
    private enum Color { WHITE, GRAY, BLACK }

    public boolean hasCycleDirected(Map<Integer, List<Integer>> graph) {
        Map<Integer, Color> color = new HashMap<>();

        for (int node : graph.keySet()) {
            color.put(node, Color.WHITE);
        }

        for (int node : graph.keySet()) {
            if (color.get(node) == Color.WHITE) {
                if (dfs(node, graph, color)) {
                    return true;
                }
            }
        }

        return false;
    }

    private boolean dfs(int node, Map<Integer, List<Integer>> graph,
                       Map<Integer, Color> color) {
        if (color.get(node) == Color.GRAY) {
            return true;  // Cycle detected
        }

        if (color.get(node) == Color.BLACK) {
            return false;  // Already processed
        }

        color.put(node, Color.GRAY);

        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (dfs(neighbor, graph, color)) {
                return true;
            }
        }

        color.put(node, Color.BLACK);
        return false;
    }
}

// Undirected graph cycle detection
class UndirectedCycleDetection {
    private Set<Integer> visited;
    private Map<Integer, List<Integer>> graph;

    public boolean hasCycle(Map<Integer, List<Integer>> graph) {
        this.graph = graph;
        this.visited = new HashSet<>();

        for (int node : graph.keySet()) {
            if (!visited.contains(node)) {
                if (dfs(node, -1)) {
                    return true;
                }
            }
        }

        return false;
    }

    private boolean dfs(int node, int parent) {
        visited.add(node);

        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                if (dfs(neighbor, node)) {
                    return true;
                }
            } else if (neighbor != parent) {
                return true;  // Cycle found
            }
        }

        return false;
    }
}
```

## Visual Representation

```
Directed Graph Cycle Detection:

Graph with cycle:          States during DFS:
    A → B → C              A: WHITE → GRAY → BLACK
    ↑       ↓              B: WHITE → GRAY → BLACK
    └───────┘              C: WHITE → GRAY (back edge to A!)

When visiting C's neighbor A:
- A is GRAY (in current path)
- This means cycle detected!

Undirected Graph:

Graph: A -- B -- C
       |         |
       └────D────┘

DFS from A:
A → B → C → D
When D checks A:
- A is visited
- But A is not D's parent
- D's parent is C
- So cycle detected!

Three-Color Method:
WHITE (0): Not yet visited
GRAY (1):  Currently visiting (in recursion stack)
BLACK (2): Completely processed

Cycle exists if we reach a GRAY node from current path
```

## Problems from Spreadsheet

### 1. LC 207: Course Schedule
**Difficulty:** Medium

**Problem:** Determine if you can finish all courses given prerequisites. Return true if no circular dependencies.

**Approach:**
- Build directed graph from prerequisites
- Detect cycle using DFS with 3 colors
- If cycle exists, cannot finish all courses

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def canFinish(numCourses, prerequisites):
    # Build adjacency list
    graph = [[] for _ in range(numCourses)]
    for course, prereq in prerequisites:
        graph[course].append(prereq)

    # 0: unvisited, 1: visiting, 2: visited
    state = [0] * numCourses

    def has_cycle(course):
        if state[course] == 1:  # Currently visiting
            return True
        if state[course] == 2:  # Already processed
            return False

        state[course] = 1  # Mark as visiting

        for prereq in graph[course]:
            if has_cycle(prereq):
                return True

        state[course] = 2  # Mark as visited
        return False

    # Check all courses
    for course in range(numCourses):
        if state[course] == 0:
            if has_cycle(course):
                return False

    return True
```

**Java Solution:**
```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<Integer>[] graph = new ArrayList[numCourses];
        for (int i = 0; i < numCourses; i++) {
            graph[i] = new ArrayList<>();
        }

        for (int[] prereq : prerequisites) {
            graph[prereq[0]].add(prereq[1]);
        }

        int[] state = new int[numCourses];  // 0: white, 1: gray, 2: black

        for (int course = 0; course < numCourses; course++) {
            if (state[course] == 0) {
                if (hasCycle(course, graph, state)) {
                    return false;
                }
            }
        }

        return true;
    }

    private boolean hasCycle(int course, List<Integer>[] graph, int[] state) {
        if (state[course] == 1) return true;
        if (state[course] == 2) return false;

        state[course] = 1;

        for (int prereq : graph[course]) {
            if (hasCycle(prereq, graph, state)) {
                return true;
            }
        }

        state[course] = 2;
        return false;
    }
}
```

---

### 2. LC 210: Course Schedule II
**Difficulty:** Medium

**Problem:** Return ordering of courses to finish all courses, or empty array if impossible.

**Approach:**
- Detect cycle first
- If no cycle, perform topological sort using DFS
- Return reverse of finish order

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def findOrder(numCourses, prerequisites):
    graph = [[] for _ in range(numCourses)]
    for course, prereq in prerequisites:
        graph[course].append(prereq)

    state = [0] * numCourses
    order = []

    def dfs(course):
        if state[course] == 1:  # Cycle detected
            return False
        if state[course] == 2:  # Already processed
            return True

        state[course] = 1

        for prereq in graph[course]:
            if not dfs(prereq):
                return False

        state[course] = 2
        order.append(course)  # Add to order when done
        return True

    for course in range(numCourses):
        if state[course] == 0:
            if not dfs(course):
                return []

    return order  # Already in correct order
```

---

### 3. LC 802: Find Eventual Safe States
**Difficulty:** Medium

**Problem:** A node is safe if all paths from it lead to a terminal node or another safe node. Return all safe nodes.

**Approach:**
- Node is unsafe if it's part of a cycle or leads to a cycle
- Use DFS to detect cycles
- Safe nodes are those that don't lead to cycles

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def eventualSafeNodes(graph):
    n = len(graph)
    # 0: unvisited, 1: visiting (unsafe), 2: safe
    state = [0] * n

    def dfs(node):
        """Returns True if node is safe"""
        if state[node] != 0:
            return state[node] == 2

        state[node] = 1  # Mark as visiting

        for neighbor in graph[node]:
            if not dfs(neighbor):
                return False

        state[node] = 2  # Mark as safe
        return True

    result = []
    for node in range(n):
        if dfs(node):
            result.append(node)

    return result
```

**Java Solution:**
```java
class Solution {
    public List<Integer> eventualSafeNodes(int[][] graph) {
        int n = graph.length;
        int[] state = new int[n];  // 0: white, 1: gray, 2: black (safe)
        List<Integer> result = new ArrayList<>();

        for (int node = 0; node < n; node++) {
            if (isSafe(node, graph, state)) {
                result.add(node);
            }
        }

        return result;
    }

    private boolean isSafe(int node, int[][] graph, int[] state) {
        if (state[node] != 0) {
            return state[node] == 2;
        }

        state[node] = 1;

        for (int neighbor : graph[node]) {
            if (!isSafe(neighbor, graph, state)) {
                return false;
            }
        }

        state[node] = 2;
        return true;
    }
}
```

---

### 4. LC 1059: All Paths from Source Lead to Destination
**Difficulty:** Medium

**Problem:** Check if all paths from source lead to destination without cycles.

**Approach:**
- DFS from source
- Ensure all paths end at destination
- Detect cycles during traversal

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def leadsToDestination(n, edges, source, destination):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)

    # Destination must have no outgoing edges
    if graph[destination]:
        return False

    # 0: unvisited, 1: visiting, 2: visited
    state = [0] * n

    def dfs(node):
        if state[node] == 1:  # Cycle detected
            return False

        if state[node] == 2:  # Already verified
            return True

        state[node] = 1

        # If leaf node, must be destination
        if not graph[node]:
            state[node] = 2
            return node == destination

        # Check all paths
        for neighbor in graph[node]:
            if not dfs(neighbor):
                return False

        state[node] = 2
        return True

    return dfs(source)
```

---

## Additional Practice Problems

### 1. LC 684: Redundant Connection
**Difficulty:** Medium

**Why It's Good Practice:**
- Cycle detection in undirected graph
- Finding specific edge that creates cycle
- Union-Find alternative approach available

**Code:**
```python
def findRedundantConnection(edges):
    graph = {}

    def has_cycle(u, v, visited, parent):
        """Check if adding edge u-v creates cycle"""
        visited.add(u)

        for neighbor in graph.get(u, []):
            if neighbor not in visited:
                if has_cycle(neighbor, v, visited, u):
                    return True
            elif neighbor != parent:
                return True

        return False

    for u, v in edges:
        # Check if adding this edge creates cycle
        if u in graph and v in graph:
            if has_cycle(u, v, set(), -1):
                return [u, v]

        # Add edge
        if u not in graph:
            graph[u] = []
        if v not in graph:
            graph[v] = []
        graph[u].append(v)
        graph[v].append(u)

    return []
```

---

### 2. LC 261: Graph Valid Tree
**Difficulty:** Medium

**Why It's Good Practice:**
- Tree validation (connected + no cycles)
- Combines connectivity check with cycle detection
- Good for understanding tree properties

**Code:**
```python
def validTree(n, edges):
    # Tree must have exactly n-1 edges
    if len(edges) != n - 1:
        return False

    # Build graph
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()

    def dfs(node, parent):
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor == parent:
                continue
            if neighbor in visited:  # Cycle
                return False
            if not dfs(neighbor, node):
                return False

        return True

    # Must be connected and acyclic
    return dfs(0, -1) and len(visited) == n
```

---

### 3. LC 1192: Critical Connections (Bridges)
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced cycle detection concept
- Finding bridges (edges whose removal disconnects graph)
- Uses Tarjan's algorithm with DFS

---

## Common Pitfalls

1. **Confusing directed and undirected cycle detection** - Different logic needed
2. **Not using three states for directed graphs** - Two states insufficient
3. **Forgetting parent check in undirected graphs** - Causes false positives
4. **Not resetting state between components** - Can miss cycles
5. **Stack overflow on large graphs** - Consider iterative approach
6. **Forgetting to check all nodes** - Graph might be disconnected

## Tips and Tricks

1. **Three-State Pattern (Directed):**
   ```python
   WHITE = 0  # Unvisited
   GRAY = 1   # Visiting (in current path)
   BLACK = 2  # Visited (processed)

   if state[node] == GRAY:
       return True  # Cycle!
   ```

2. **Parent Tracking (Undirected):**
   ```python
   def dfs(node, parent):
       for neighbor in graph[node]:
           if neighbor == parent:
               continue  # Skip parent edge
           if neighbor in visited:
               return True  # Cycle!
   ```

3. **Building Graph from Edge List:**
   ```python
   graph = [[] for _ in range(n)]
   for u, v in edges:
       graph[u].append(v)
       # For undirected: graph[v].append(u)
   ```

4. **Topological Sort Integration:**
   ```python
   # During DFS, after processing all neighbors
   state[node] = 2
   topo_order.append(node)  # Add to topological order
   ```

5. **Finding Actual Cycle:**
   ```python
   # Track path during DFS
   path = []

   def dfs(node):
       path.append(node)
       if state[node] == GRAY:
           # Extract cycle from path
           idx = path.index(node)
           return path[idx:]
   ```

## Pattern Variations

### Detect Any Cycle
```python
def has_any_cycle(graph):
    state = {}

    def dfs(node):
        state[node] = 1
        for neighbor in graph.get(node, []):
            if state.get(neighbor, 0) == 1:
                return True
            if state.get(neighbor, 0) == 0 and dfs(neighbor):
                return True
        state[node] = 2
        return False

    return any(dfs(node) for node in graph if state.get(node, 0) == 0)
```

### Find All Cycles
```python
def find_all_cycles(graph):
    cycles = []
    state = {}
    path = []

    def dfs(node):
        state[node] = 1
        path.append(node)

        for neighbor in graph.get(node, []):
            if state.get(neighbor, 0) == 1:
                # Found cycle
                idx = path.index(neighbor)
                cycles.append(path[idx:].copy())
            elif state.get(neighbor, 0) == 0:
                dfs(neighbor)

        path.pop()
        state[node] = 2

    for node in graph:
        if state.get(node, 0) == 0:
            dfs(node)

    return cycles
```

### Iterative DFS Cycle Detection
```python
def has_cycle_iterative(graph):
    state = {node: 0 for node in graph}

    for start in graph:
        if state[start] != 0:
            continue

        stack = [(start, 0)]  # (node, phase)
        # phase 0: first visit, phase 1: backtrack

        while stack:
            node, phase = stack.pop()

            if phase == 0:
                if state[node] == 1:
                    return True  # Cycle!
                if state[node] == 2:
                    continue

                state[node] = 1
                stack.append((node, 1))  # Backtrack phase

                for neighbor in graph.get(node, []):
                    stack.append((neighbor, 0))
            else:
                state[node] = 2

    return False
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Cycle Detection (DFS) | O(V + E) | O(V) |
| Find One Cycle | O(V + E) | O(V) |
| Find All Cycles | O(V * E) | O(V) |
| Topological Sort Check | O(V + E) | O(V) |
| Safe Nodes | O(V + E) | O(V) |

## Optimization Techniques

### 1. Early Termination
```python
# Stop as soon as any cycle found
for node in graph:
    if has_cycle(node):
        return True  # Don't check remaining nodes
```

### 2. Memoization
```python
# Cache results for nodes
memo = {}

def is_safe(node):
    if node in memo:
        return memo[node]

    # Process...
    memo[node] = result
    return result
```

### 3. Pruning
```python
# Skip already processed nodes
if state[node] == BLACK:
    return False  # No need to reprocess
```

### 4. Union-Find Alternative
```python
# For undirected graphs, Union-Find can be faster
class UnionFind:
    def union(self, x, y):
        if self.find(x) == self.find(y):
            return False  # Cycle!
        # Union operation
        return True
```

## Common Extensions

### Cycle Detection with Path Reconstruction
```python
def find_cycle_with_path(graph):
    state = {}
    parent = {}
    cycle = None

    def dfs(node):
        nonlocal cycle
        state[node] = 1

        for neighbor in graph.get(node, []):
            parent[neighbor] = node

            if state.get(neighbor, 0) == 1:
                # Reconstruct cycle
                cycle = [neighbor]
                curr = node
                while curr != neighbor:
                    cycle.append(curr)
                    curr = parent[curr]
                return True

            if state.get(neighbor, 0) == 0:
                if dfs(neighbor):
                    return True

        state[node] = 2
        return False

    for node in graph:
        if state.get(node, 0) == 0:
            if dfs(node):
                return cycle

    return None
```

### Cycle Length Detection
```python
def shortest_cycle(graph):
    """Find length of shortest cycle"""
    min_cycle = float('inf')

    for start in graph:
        # BFS from each node
        queue = deque([(start, 0)])
        visited = {start: 0}

        while queue:
            node, dist = queue.popleft()

            for neighbor in graph[node]:
                if neighbor == start and dist > 0:
                    min_cycle = min(min_cycle, dist + 1)
                elif neighbor not in visited:
                    visited[neighbor] = dist + 1
                    queue.append((neighbor, dist + 1))

    return min_cycle if min_cycle != float('inf') else -1
```

## Related Patterns
- Pattern 21: BFS Topological Sort (alternative for DAG verification)
- Pattern 18: DFS Connected Components (foundation for cycle detection)
- Pattern 25: Union-Find DSU (alternative for undirected graphs)
- Pattern 26: Strongly Connected Components (related to cycles in directed graphs)

---

**Next Pattern:** [Pattern 21: BFS Topological Sort](../Pattern-21-BFS-Topological-Sort/README.md)
