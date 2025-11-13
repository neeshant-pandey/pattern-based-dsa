# Pattern 27: Bridges & Articulation Points

## Overview
Bridges (critical connections) are edges whose removal disconnects the graph. Articulation Points (cut vertices) are vertices whose removal disconnects the graph. Tarjan's algorithm efficiently finds both using DFS with discovery time and low-link values. These concepts are crucial for network reliability, finding critical infrastructure, and understanding graph connectivity.

## Key Characteristics
- Bridges: critical edges (removal disconnects graph)
- Articulation Points: critical vertices (removal disconnects graph)
- Uses Tarjan's DFS algorithm
- Tracks discovery time and low-link values
- Single DFS pass for both
- Time Complexity: O(V + E)
- Space Complexity: O(V)

## When to Use This Pattern
- Network reliability analysis
- Finding single points of failure
- Critical infrastructure identification
- Network design optimization
- Social network key influencers
- Circuit design critical paths
- Communication network weak points

## Template Code

```python
from collections import defaultdict

def find_bridges(n, connections):
    """
    Find all bridges (critical connections) in undirected graph
    Returns: list of bridges [(u, v), ...]
    """
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n  # Discovery time
    low = [-1] * n   # Lowest reachable node
    time = [0]
    bridges = []

    def dfs(u, parent):
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v in graph[u]:
            if v == parent:
                continue  # Skip parent edge

            if disc[v] == -1:  # Not visited
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Check if bridge
                if low[v] > disc[u]:
                    bridges.append([u, v])
            else:  # Back edge
                low[u] = min(low[u], disc[v])

    # Process all components
    for i in range(n):
        if disc[i] == -1:
            dfs(i, -1)

    return bridges


def find_articulation_points(n, connections):
    """
    Find all articulation points (cut vertices)
    Returns: set of articulation points
    """
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = [0]
    articulation_points = set()

    def dfs(u, parent):
        children = 0
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v in graph[u]:
            if v == parent:
                continue

            if disc[v] == -1:
                children += 1
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Check if articulation point
                # Case 1: Root with 2+ children
                if parent == -1 and children > 1:
                    articulation_points.add(u)

                # Case 2: Non-root, if low[v] >= disc[u]
                if parent != -1 and low[v] >= disc[u]:
                    articulation_points.add(u)
            else:
                low[u] = min(low[u], disc[v])

    for i in range(n):
        if disc[i] == -1:
            dfs(i, -1)

    return articulation_points


def find_bridges_and_articulation_points(n, connections):
    """
    Find both bridges and articulation points in single pass
    """
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = [0]
    bridges = []
    articulation_points = set()

    def dfs(u, parent):
        children = 0
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v in graph[u]:
            if v == parent:
                continue

            if disc[v] == -1:
                children += 1
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Check for bridge
                if low[v] > disc[u]:
                    bridges.append([u, v])

                # Check for articulation point
                if parent == -1 and children > 1:
                    articulation_points.add(u)
                if parent != -1 and low[v] >= disc[u]:
                    articulation_points.add(u)
            else:
                low[u] = min(low[u], disc[v])

    for i in range(n):
        if disc[i] == -1:
            dfs(i, -1)

    return bridges, articulation_points
```

```java
import java.util.*;

class Solution {
    private int time;
    private List<List<Integer>> bridges;

    public List<List<Integer>> criticalConnections(int n, List<List<Integer>> connections) {
        // Build graph
        List<Integer>[] graph = new ArrayList[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }

        for (List<Integer> conn : connections) {
            int u = conn.get(0);
            int v = conn.get(1);
            graph[u].add(v);
            graph[v].add(u);
        }

        time = 0;
        bridges = new ArrayList<>();
        int[] disc = new int[n];
        int[] low = new int[n];
        Arrays.fill(disc, -1);

        dfs(0, -1, graph, disc, low);

        return bridges;
    }

    private void dfs(int u, int parent, List<Integer>[] graph,
                     int[] disc, int[] low) {
        disc[u] = low[u] = time++;

        for (int v : graph[u]) {
            if (v == parent) {
                continue;
            }

            if (disc[v] == -1) {
                dfs(v, u, graph, disc, low);
                low[u] = Math.min(low[u], low[v]);

                // Check if bridge
                if (low[v] > disc[u]) {
                    bridges.add(Arrays.asList(u, v));
                }
            } else {
                low[u] = Math.min(low[u], disc[v]);
            }
        }
    }
}

// Articulation Points
class ArticulationPoints {
    private int time;
    private Set<Integer> articulationPoints;

    public Set<Integer> findArticulationPoints(int n, int[][] edges) {
        List<Integer>[] graph = new ArrayList[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }

        for (int[] edge : edges) {
            graph[edge[0]].add(edge[1]);
            graph[edge[1]].add(edge[0]);
        }

        time = 0;
        articulationPoints = new HashSet<>();
        int[] disc = new int[n];
        int[] low = new int[n];
        Arrays.fill(disc, -1);

        for (int i = 0; i < n; i++) {
            if (disc[i] == -1) {
                dfs(i, -1, graph, disc, low);
            }
        }

        return articulationPoints;
    }

    private void dfs(int u, int parent, List<Integer>[] graph,
                     int[] disc, int[] low) {
        int children = 0;
        disc[u] = low[u] = time++;

        for (int v : graph[u]) {
            if (v == parent) {
                continue;
            }

            if (disc[v] == -1) {
                children++;
                dfs(v, u, graph, disc, low);
                low[u] = Math.min(low[u], low[v]);

                // Check articulation point
                if (parent == -1 && children > 1) {
                    articulationPoints.add(u);
                }
                if (parent != -1 && low[v] >= disc[u]) {
                    articulationPoints.add(u);
                }
            } else {
                low[u] = Math.min(low[u], disc[v]);
            }
        }
    }
}
```

## Visual Representation

```
Example Graph:
    0 --- 1 --- 2
    |           |
    3 --- 4 --- 5
          |
          6

Bridges: (1, 2) and (4, 6)
- Removing (1,2) disconnects 2 from rest
- Removing (4,6) disconnects 6 from rest

Articulation Points: {1, 4}
- Removing 1 disconnects 2
- Removing 4 disconnects 6

DFS Discovery and Low Values:

Node  disc  low   Explanation
0     0     0     Starting node
1     1     0     Can reach 0
2     2     2     Can only reach itself upward
3     3     0     Can reach 0 via backtrack
4     4     0     Can reach 0 via backtrack
5     5     2     Can reach 2
6     6     6     Can only reach itself upward

Bridge Detection:
Edge (1,2): low[2]=2 > disc[1]=1 → Bridge!
Edge (4,6): low[6]=6 > disc[4]=4 → Bridge!

Articulation Point Detection:
Node 1: low[2]=2 >= disc[1]=1 → AP!
Node 4: low[6]=6 >= disc[4]=4 → AP!
```

## Problems from Spreadsheet

### 1. LC 1192: Critical Connections in a Network
**Difficulty:** Hard

**Problem:** Find all critical connections (bridges) in network.

**Approach:**
- Use Tarjan's algorithm for bridges
- Edge (u,v) is bridge if low[v] > disc[u]
- Handle parent edge carefully (skip it)

**Time Complexity:** O(V + E)
**Space Complexity:** O(V + E)

**Code:**
```python
def criticalConnections(n, connections):
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = [0]
    bridges = []

    def dfs(u, parent):
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v in graph[u]:
            if v == parent:
                continue

            if disc[v] == -1:
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Bridge condition
                if low[v] > disc[u]:
                    bridges.append([u, v])
            else:
                low[u] = min(low[u], disc[v])

    dfs(0, -1)
    return bridges
```

---

### 2. LC 2360: Longest Cycle in a Graph
**Difficulty:** Hard

**Problem:** Find length of longest cycle in directed graph.

**Approach:**
- DFS with distance tracking
- Detect back edges for cycles
- Track maximum cycle length

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def longestCycle(edges):
    n = len(edges)
    visited = [False] * n
    in_stack = [False] * n
    dist = [-1] * n
    max_cycle = -1

    def dfs(node, d):
        nonlocal max_cycle

        if node == -1:
            return

        if in_stack[node]:
            # Cycle detected
            max_cycle = max(max_cycle, d - dist[node])
            return

        if visited[node]:
            return

        visited[node] = True
        in_stack[node] = True
        dist[node] = d

        dfs(edges[node], d + 1)

        in_stack[node] = False

    for i in range(n):
        if not visited[i]:
            dfs(i, 0)

    return max_cycle
```

---

## Additional Practice Problems

### 1. Network Reliability Score
**Difficulty:** Medium

**Why It's Good Practice:**
- Calculate network robustness
- Count critical components
- Real-world application

**Code:**
```python
def networkReliability(n, connections):
    """
    Calculate reliability: nodes that aren't articulation points
    """
    aps = find_articulation_points(n, connections)
    reliability = n - len(aps)

    bridges = find_bridges(n, connections)
    critical_edges = len(bridges)

    return {
        'reliable_nodes': reliability,
        'critical_edges': critical_edges,
        'reliability_score': reliability / n if n > 0 else 0
    }
```

---

### 2. Minimum Edges to Add
**Difficulty:** Hard

**Why It's Good Practice:**
- Make graph biconnected
- Add edges to eliminate bridges
- Graph augmentation

**Code:**
```python
def minEdgesToBiconnect(n, edges):
    """
    Minimum edges to add to make graph biconnected (no bridges)
    """
    bridges = find_bridges(n, edges)

    if not bridges:
        return 0

    # Build bridge tree
    # Each bridge connects two components
    # Need to connect leaf components

    # Count leaf nodes in bridge tree
    # Answer = (leaves + 1) // 2

    return (count_leaves(bridges) + 1) // 2
```

---

### 3. Find All Biconnected Components
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced graph decomposition
- Understanding graph structure
- Related to articulation points

---

## Common Pitfalls

1. **Not skipping parent edge** - Leads to false back edges
2. **Wrong bridge condition** - Should be > not >=
3. **Wrong AP condition for root** - Root is AP only if 2+ children
4. **Forgetting to handle multiple components** - Must try all nodes
5. **Updating low incorrectly** - Only update from visited (back edge) using disc
6. **Not handling parallel edges** - Multiple edges between same nodes

## Tips and Tricks

1. **Bridge Detection:**
   ```python
   # After DFS to child v
   low[u] = min(low[u], low[v])

   if low[v] > disc[u]:  # Strict >
       # (u, v) is a bridge
   ```

2. **Articulation Point Detection:**
   ```python
   # Case 1: Root with 2+ children
   if parent == -1 and children > 1:
       # u is articulation point

   # Case 2: Non-root
   if parent != -1 and low[v] >= disc[u]:  # >=
       # u is articulation point
   ```

3. **Back Edge vs Tree Edge:**
   ```python
   if disc[v] == -1:
       # Tree edge - recurse
   else:
       # Back edge - update low with disc[v]
       low[u] = min(low[u], disc[v])
   ```

4. **Handling Parent:**
   ```python
   for v in graph[u]:
       if v == parent:
           continue  # Skip parent edge
   ```

5. **Multiple Components:**
   ```python
   for i in range(n):
       if disc[i] == -1:
           dfs(i, -1)
   ```

## Pattern Variations

### Count Connected Components After Removal
```python
def count_components_after_removal(n, connections, node_to_remove):
    """Count components after removing a node"""
    # Build graph without the node
    graph = defaultdict(list)
    for u, v in connections:
        if u != node_to_remove and v != node_to_remove:
            if v != node_to_remove:
                graph[u].append(v)
            if u != node_to_remove:
                graph[v].append(u)

    # Count components using DFS
    visited = set()
    components = 0

    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

    for i in range(n):
        if i != node_to_remove and i not in visited:
            dfs(i)
            components += 1

    return components
```

### Find All Bridge Components
```python
def find_bridge_components(n, connections):
    """Find all components when bridges are removed"""
    bridges = find_bridges(n, connections)
    bridge_set = set()

    for u, v in bridges:
        bridge_set.add((min(u, v), max(u, v)))

    # Build graph without bridges
    graph = defaultdict(list)
    for u, v in connections:
        edge = (min(u, v), max(u, v))
        if edge not in bridge_set:
            graph[u].append(v)
            graph[v].append(u)

    # Find components
    visited = set()
    components = []

    def dfs(node, component):
        visited.add(node)
        component.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor, component)

    for i in range(n):
        if i not in visited:
            component = []
            dfs(i, component)
            components.append(component)

    return components
```

### Critical Paths in Network
```python
def find_critical_paths(n, connections, source, destination):
    """Find all paths that go through bridges between source and dest"""
    bridges = find_bridges(n, connections)

    # Find which bridges are on path from source to dest
    # Use BFS/DFS to check if bridge is on any path

    critical_paths = []
    # Implementation details omitted
    return critical_paths
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Find Bridges | O(V + E) | O(V) |
| Find Articulation Points | O(V + E) | O(V) |
| Find Both Together | O(V + E) | O(V) |
| Biconnected Components | O(V + E) | O(V) |

## Optimization Techniques

### 1. Iterative DFS
```python
def find_bridges_iterative(n, connections):
    """Iterative version to avoid stack overflow"""
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = [0]
    bridges = []

    # Use explicit stack for DFS
    # More complex but handles large graphs
    # Implementation omitted for brevity

    return bridges
```

### 2. Early Termination
```python
# If only checking if ANY bridge exists
if low[v] > disc[u]:
    return True  # Bridge found
```

### 3. Parallel Processing
```python
# For disconnected graphs, can process components in parallel
# Each component is independent
```

## Common Extensions

### Biconnected Components
```python
def find_biconnected_components(n, connections):
    """
    Find all biconnected components (maximal subgraphs with no cut vertices)
    """
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = [0]
    stack = []
    components = []

    def dfs(u, parent):
        disc[u] = low[u] = time[0]
        time[0] += 1
        children = 0

        for v in graph[u]:
            if v == parent:
                continue

            if disc[v] == -1:
                children += 1
                stack.append((u, v))
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Check if u is articulation point
                if (parent == -1 and children > 1) or \
                   (parent != -1 and low[v] >= disc[u]):
                    component = []
                    while stack and stack[-1] != (u, v):
                        component.append(stack.pop())
                    if stack:
                        component.append(stack.pop())
                    components.append(component)
            else:
                low[u] = min(low[u], disc[v])
                if disc[v] < disc[u]:
                    stack.append((u, v))

    for i in range(n):
        if disc[i] == -1:
            dfs(i, -1)
            # Pop remaining edges
            if stack:
                components.append(list(stack))
                stack.clear()

    return components
```

### Edge Connectivity
```python
def min_edge_connectivity(n, connections):
    """
    Minimum number of edges to remove to disconnect graph
    """
    bridges = find_bridges(n, connections)

    # If bridges exist, connectivity = 1
    if bridges:
        return 1

    # Otherwise need to check minimum degree or use other methods
    # Simplified: if no bridges, connectivity >= 2
    return 2
```

## Related Patterns
- Pattern 26: Strongly Connected Components (directed graph version)
- Pattern 18: DFS Connected Components (foundation)
- Pattern 28: Minimum Spanning Tree (uses similar concepts)
- Pattern 25: Union-Find (alternative for connectivity)

---

**Next Pattern:** [Pattern 28: Minimum Spanning Tree](../Pattern-28-Minimum-Spanning-Tree/README.md)
