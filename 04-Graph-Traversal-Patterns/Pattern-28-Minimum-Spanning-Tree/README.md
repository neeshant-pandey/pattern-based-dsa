# Pattern 28: Minimum Spanning Tree (MST)

## Overview
A Minimum Spanning Tree is a subset of edges in a weighted undirected graph that connects all vertices with minimum total edge weight, containing no cycles. The two primary algorithms are Kruskal's (using Union-Find, sorting edges) and Prim's (using priority queue, growing tree). MST is fundamental for network design, clustering, and approximation algorithms.

## Key Characteristics
- Connects all vertices with minimum total weight
- Contains exactly V-1 edges (for V vertices)
- No cycles (it's a tree)
- Kruskal's: sort edges, use Union-Find
- Prim's: greedy selection with priority queue
- Time Complexity: O(E log E) for Kruskal, O(E log V) for Prim
- Space Complexity: O(V + E)

## When to Use This Pattern
- Network design (minimum cost connections)
- Clustering algorithms
- Image segmentation
- Circuit design
- Approximating TSP
- Network reliability
- Resource distribution optimization

## Template Code

```python
import heapq
from collections import defaultdict

# Kruskal's Algorithm
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        if self.rank[px] < self.rank[py]:
            self.parent[px] = py
        elif self.rank[px] > self.rank[py]:
            self.parent[py] = px
        else:
            self.parent[py] = px
            self.rank[px] += 1
        return True

def kruskal_mst(n, edges):
    """
    Kruskal's algorithm for MST
    n: number of vertices
    edges: list of (u, v, weight)
    Returns: list of MST edges and total weight
    """
    # Sort edges by weight
    edges.sort(key=lambda x: x[2])

    uf = UnionFind(n)
    mst = []
    total_weight = 0

    for u, v, weight in edges:
        if uf.union(u, v):
            mst.append([u, v, weight])
            total_weight += weight

            if len(mst) == n - 1:
                break  # MST complete

    return mst, total_weight


# Prim's Algorithm
def prim_mst(n, edges):
    """
    Prim's algorithm for MST
    n: number of vertices
    edges: list of (u, v, weight)
    Returns: list of MST edges and total weight
    """
    # Build adjacency list
    graph = defaultdict(list)
    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))

    visited = set()
    mst = []
    total_weight = 0

    # Start from vertex 0
    heap = [(0, 0, -1)]  # (weight, vertex, parent)

    while heap and len(visited) < n:
        weight, u, parent = heapq.heappop(heap)

        if u in visited:
            continue

        visited.add(u)

        if parent != -1:
            mst.append([parent, u, weight])
            total_weight += weight

        # Add edges to unvisited neighbors
        for v, w in graph[u]:
            if v not in visited:
                heapq.heappush(heap, (w, v, u))

    return mst, total_weight


# Prim's with specific start vertex
def prim_mst_from(n, edges, start=0):
    """
    Prim's algorithm starting from specific vertex
    """
    graph = defaultdict(list)
    for u, v, weight in edges:
        graph[u].append((v, weight))
        graph[v].append((u, weight))

    visited = [False] * n
    min_heap = [(0, start, -1)]
    mst = []
    total_weight = 0

    while min_heap:
        weight, u, parent = heapq.heappop(min_heap)

        if visited[u]:
            continue

        visited[u] = True

        if parent != -1:
            mst.append((parent, u, weight))
            total_weight += weight

        for v, w in graph[u]:
            if not visited[v]:
                heapq.heappush(min_heap, (w, v, u))

    # Check if all vertices visited
    if len(mst) == n - 1:
        return mst, total_weight
    else:
        return [], -1  # Graph not connected


# MST for disconnected graph
def mst_forest(n, edges):
    """
    Find MST for each connected component (MST forest)
    """
    edges.sort(key=lambda x: x[2])
    uf = UnionFind(n)

    forests = []
    total_weight = 0

    for u, v, weight in edges:
        if uf.union(u, v):
            forests.append([u, v, weight])
            total_weight += weight

    return forests, total_weight
```

```java
import java.util.*;

class Solution {
    // Kruskal's Algorithm
    public int kruskalMST(int n, int[][] edges) {
        // Sort edges by weight
        Arrays.sort(edges, (a, b) -> a[2] - b[2]);

        UnionFind uf = new UnionFind(n);
        int totalWeight = 0;
        int edgesUsed = 0;

        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int weight = edge[2];

            if (uf.union(u, v)) {
                totalWeight += weight;
                edgesUsed++;

                if (edgesUsed == n - 1) {
                    break;
                }
            }
        }

        return totalWeight;
    }

    // Prim's Algorithm
    public int primMST(int n, int[][] edges) {
        // Build adjacency list
        List<int[]>[] graph = new ArrayList[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }

        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int weight = edge[2];
            graph[u].add(new int[]{v, weight});
            graph[v].add(new int[]{u, weight});
        }

        boolean[] visited = new boolean[n];
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{0, 0});  // {weight, vertex}

        int totalWeight = 0;

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int weight = curr[0];
            int u = curr[1];

            if (visited[u]) {
                continue;
            }

            visited[u] = true;
            totalWeight += weight;

            for (int[] edge : graph[u]) {
                int v = edge[0];
                int w = edge[1];

                if (!visited[v]) {
                    pq.offer(new int[]{w, v});
                }
            }
        }

        return totalWeight;
    }
}

class UnionFind {
    private int[] parent;
    private int[] rank;

    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    public boolean union(int x, int y) {
        int px = find(x);
        int py = find(y);

        if (px == py) {
            return false;
        }

        if (rank[px] < rank[py]) {
            parent[px] = py;
        } else if (rank[px] > rank[py]) {
            parent[py] = px;
        } else {
            parent[py] = px;
            rank[px]++;
        }

        return true;
    }
}
```

## Visual Representation

```
Example Graph:
    A ---1--- B
    |         |
    4         3
    |         |
    C ---2--- D

All possible spanning trees:
Tree 1: A-B(1), B-D(3), C-D(2) = 6
Tree 2: A-B(1), A-C(4), C-D(2) = 7
Tree 3: A-B(1), B-D(3), A-C(4) = 8
...

Minimum Spanning Tree: {A-B, C-D, B-D} = 6

Kruskal's Process:
1. Sort edges: (A-B,1), (C-D,2), (B-D,3), (A-C,4)
2. Add A-B (1): Components: {AB}, {C}, {D}
3. Add C-D (2): Components: {AB}, {CD}
4. Add B-D (3): Components: {ABCD}
5. Stop (3 edges = n-1)

Prim's Process (starting from A):
1. Start: A, heap: [(1,B), (4,C)]
2. Add B (1): MST={(A,B)}, heap: [(3,D), (4,C)]
3. Add D (3): MST={(A,B), (B,D)}, heap: [(2,C), (4,C)]
4. Add C (2): MST={(A,B), (B,D), (D,C)}
5. Done!

Result MST:
    A ---1--- B
              |
              3
              |
    C ---2--- D
Total weight: 6
```

## Problems from Spreadsheet

### 1. LC 1135: Connecting Cities With Minimum Cost
**Difficulty:** Medium

**Problem:** Find minimum cost to connect all cities. Return -1 if impossible.

**Approach:**
- Classic MST problem
- Use Kruskal's or Prim's
- Check if all cities connected

**Time Complexity:** O(E log E)
**Space Complexity:** O(V)

**Code:**
```python
def minimumCost(n, connections):
    # Kruskal's approach
    connections.sort(key=lambda x: x[2])

    uf = UnionFind(n + 1)  # Cities 1 to n
    total_cost = 0
    edges_used = 0

    for u, v, cost in connections:
        if uf.union(u, v):
            total_cost += cost
            edges_used += 1

            if edges_used == n - 1:
                return total_cost

    return -1  # Not all cities connected
```

---

### 2. LC 1584: Min Cost to Connect All Points
**Difficulty:** Medium

**Problem:** Connect all points with minimum Manhattan distance total.

**Approach:**
- Build complete graph with Manhattan distances
- Apply MST algorithm
- All points must be connected

**Time Complexity:** O(n^2 log n)
**Space Complexity:** O(n^2)

**Code:**
```python
def minCostConnectPoints(points):
    n = len(points)

    def manhattan(p1, p2):
        return abs(p1[0] - p2[0]) + abs(p1[1] - p2[1])

    # Build all edges
    edges = []
    for i in range(n):
        for j in range(i + 1, n):
            dist = manhattan(points[i], points[j])
            edges.append([i, j, dist])

    # Kruskal's MST
    edges.sort(key=lambda x: x[2])
    uf = UnionFind(n)
    total_cost = 0

    for u, v, cost in edges:
        if uf.union(u, v):
            total_cost += cost

    return total_cost
```

**Prim's Solution (More Efficient):**
```python
import heapq

def minCostConnectPoints(points):
    n = len(points)

    def manhattan(i, j):
        return abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1])

    visited = set()
    heap = [(0, 0)]  # (cost, point_index)
    total_cost = 0

    while len(visited) < n:
        cost, i = heapq.heappop(heap)

        if i in visited:
            continue

        visited.add(i)
        total_cost += cost

        for j in range(n):
            if j not in visited:
                heapq.heappush(heap, (manhattan(i, j), j))

    return total_cost
```

---

### 3. LC 1168: Optimize Water Distribution
**Difficulty:** Hard

**Problem:** Connect houses to water with wells or pipes. Minimize cost.

**Approach:**
- Create virtual node 0 (water source)
- Connect wells as edges from node 0
- Connect pipes as regular edges
- Find MST

**Time Complexity:** O(E log E)
**Space Complexity:** O(V + E)

**Code:**
```python
def minCostToSupplyWater(n, wells, pipes):
    # Create edges
    edges = []

    # Add wells as edges from virtual node 0
    for i in range(n):
        edges.append([0, i + 1, wells[i]])

    # Add pipe edges
    for u, v, cost in pipes:
        edges.append([u, v, cost])

    # Kruskal's MST
    edges.sort(key=lambda x: x[2])
    uf = UnionFind(n + 1)  # 0 to n
    total_cost = 0

    for u, v, cost in edges:
        if uf.union(u, v):
            total_cost += cost

    return total_cost
```

---

### 4. LC 1489: Find Critical and Pseudo-Critical Edges in MST
**Difficulty:** Hard

**Problem:** Find critical edges (must be in MST) and pseudo-critical edges (may be in MST).

**Approach:**
- Find MST weight
- For each edge:
  - Critical: MST without it has higher weight or disconnected
  - Pseudo-critical: MST starting with it has same weight
- Try all edges

**Time Complexity:** O(E^2 log E)
**Space Complexity:** O(V)

**Code:**
```python
def findCriticalAndPseudoCriticalEdges(n, edges):
    # Add index to each edge
    for i, edge in enumerate(edges):
        edge.append(i)

    edges.sort(key=lambda x: x[2])

    def find_mst(exclude=-1, include=-1):
        uf = UnionFind(n)
        weight = 0

        # Include edge if specified
        if include != -1:
            u, v, w, _ = edges[include]
            uf.union(u, v)
            weight += w

        # Build MST
        for i, (u, v, w, _) in enumerate(edges):
            if i == exclude:
                continue

            if uf.union(u, v):
                weight += w

        # Check if all connected
        root = uf.find(0)
        if all(uf.find(i) == root for i in range(n)):
            return weight
        return float('inf')

    mst_weight = find_mst()
    critical = []
    pseudo_critical = []

    for i in range(len(edges)):
        # Check critical: MST without edge
        if find_mst(exclude=i) > mst_weight:
            critical.append(edges[i][3])
        # Check pseudo-critical: MST with edge
        elif find_mst(include=i) == mst_weight:
            pseudo_critical.append(edges[i][3])

    return [critical, pseudo_critical]
```

---

## Additional Practice Problems

### 1. LC 1168: Optimize Water Distribution in a Village
**Difficulty:** Hard

**Why It's Good Practice:**
- Virtual node technique
- Combining different edge types
- Real-world application

---

### 2. LC 1202: Smallest String With Swaps
**Difficulty:** Medium

**Why It's Good Practice:**
- MST-like grouping
- Union-Find application
- String manipulation with MST

---

### 3. Second Minimum Spanning Tree
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced MST concept
- Finding alternative solutions
- Understanding MST properties

**Code:**
```python
def secondMST(n, edges):
    """Find second minimum spanning tree"""
    # First, find MST
    edges_with_idx = [[u, v, w, i] for i, (u, v, w) in enumerate(edges)]
    edges_with_idx.sort(key=lambda x: x[2])

    mst_edges = set()
    uf = UnionFind(n)
    mst_weight = 0

    for u, v, w, idx in edges_with_idx:
        if uf.union(u, v):
            mst_edges.add(idx)
            mst_weight += w

    # Try replacing each MST edge
    second_mst = float('inf')

    for excluded_idx in mst_edges:
        uf = UnionFind(n)
        weight = 0
        edges_used = 0

        for u, v, w, idx in edges_with_idx:
            if idx == excluded_idx:
                continue

            if uf.union(u, v):
                weight += w
                edges_used += 1

        if edges_used == n - 1:  # Valid spanning tree
            second_mst = min(second_mst, weight)

    return second_mst if second_mst != float('inf') else -1
```

---

## Common Pitfalls

1. **Forgetting to sort edges** - Kruskal requires sorted edges
2. **Not checking connectivity** - Graph might be disconnected
3. **Wrong edge count** - MST has exactly n-1 edges
4. **Using visited set in Prim incorrectly** - Check before adding to heap
5. **Not handling parallel edges** - Multiple edges between same vertices
6. **Integer overflow** - Use appropriate data types for weights

## Tips and Tricks

1. **Kruskal Template:**
   ```python
   edges.sort(key=lambda x: x[2])
   uf = UnionFind(n)
   mst, cost = [], 0

   for u, v, w in edges:
       if uf.union(u, v):
           mst.append([u, v, w])
           cost += w
           if len(mst) == n - 1:
               break
   ```

2. **Prim Template:**
   ```python
   heap = [(0, start)]
   visited = set()
   cost = 0

   while heap:
       w, u = heapq.heappop(heap)
       if u in visited:
           continue

       visited.add(u)
       cost += w

       for v, weight in graph[u]:
           if v not in visited:
               heapq.heappush(heap, (weight, v))
   ```

3. **Virtual Node Trick:**
   ```python
   # Add virtual node 0 for special edges
   for i, cost in enumerate(special_costs):
       edges.append([0, i + 1, cost])
   ```

4. **Early Termination:**
   ```python
   if len(mst) == n - 1:
       return cost  # MST complete
   ```

5. **Checking Connectivity:**
   ```python
   if len(mst) != n - 1:
       return -1  # Graph not connected
   ```

## Pattern Variations

### Maximum Spanning Tree
```python
def maximum_spanning_tree(n, edges):
    """Find MST with maximum total weight"""
    # Negate weights or reverse sort
    edges.sort(key=lambda x: -x[2])  # Sort descending

    uf = UnionFind(n)
    mst, max_weight = [], 0

    for u, v, w in edges:
        if uf.union(u, v):
            mst.append([u, v, w])
            max_weight += w

    return mst, max_weight
```

### MST with Degree Constraint
```python
def mst_degree_constraint(n, edges, max_degree):
    """MST where no node has degree > max_degree"""
    edges.sort(key=lambda x: x[2])
    uf = UnionFind(n)
    degree = [0] * n
    mst, cost = [], 0

    for u, v, w in edges:
        if (uf.find(u) != uf.find(v) and
            degree[u] < max_degree and
            degree[v] < max_degree):
            if uf.union(u, v):
                mst.append([u, v, w])
                cost += w
                degree[u] += 1
                degree[v] += 1

    return mst, cost
```

### Minimum Bottleneck Spanning Tree
```python
def minimum_bottleneck_st(n, edges):
    """Spanning tree minimizing maximum edge weight"""
    # MST is always minimum bottleneck spanning tree
    return kruskal_mst(n, edges)
```

## Complexity Analysis Summary

| Algorithm | Time | Space | Use Case |
|-----------|------|-------|----------|
| Kruskal | O(E log E) | O(V) | Sparse graphs |
| Prim (Binary Heap) | O(E log V) | O(V + E) | Dense graphs |
| Prim (Fibonacci Heap) | O(E + V log V) | O(V + E) | Theoretical |
| Borůvka | O(E log V) | O(V + E) | Parallel |

## Optimization Techniques

### 1. Prim with Adjacency Matrix (Dense Graphs)
```python
def prim_dense(n, matrix):
    """Prim for dense graphs - O(V^2)"""
    selected = [False] * n
    min_edge = [float('inf')] * n
    min_edge[0] = 0
    total_cost = 0

    for _ in range(n):
        u = -1
        for v in range(n):
            if not selected[v] and (u == -1 or min_edge[v] < min_edge[u]):
                u = v

        selected[u] = True
        total_cost += min_edge[u]

        for v in range(n):
            if not selected[v] and matrix[u][v] < min_edge[v]:
                min_edge[v] = matrix[u][v]

    return total_cost
```

### 2. Early Termination in Kruskal
```python
if len(mst) == n - 1:
    break  # MST complete
```

### 3. Parallel Kruskal (Borůvka's Algorithm)
```python
# Can process multiple edges simultaneously
# Good for parallel/distributed systems
```

## Common Extensions

### MST with Must-Include Edges
```python
def mst_with_required(n, edges, required):
    """MST that must include certain edges"""
    uf = UnionFind(n)
    cost = 0
    mst = []

    # First, add all required edges
    for u, v, w in required:
        if uf.union(u, v):
            mst.append([u, v, w])
            cost += w

    # Then add remaining edges
    edges.sort(key=lambda x: x[2])
    for u, v, w in edges:
        if [u, v, w] in required:
            continue
        if uf.union(u, v):
            mst.append([u, v, w])
            cost += w

    return mst, cost
```

### Dynamic MST
```python
class DynamicMST:
    """MST that supports edge additions"""
    def __init__(self, n):
        self.n = n
        self.uf = UnionFind(n)
        self.mst_weight = 0
        self.mst_edges = []

    def add_edge(self, u, v, w):
        """Add edge and update MST if needed"""
        if self.uf.find(u) != self.uf.find(v):
            self.uf.union(u, v)
            self.mst_edges.append([u, v, w])
            self.mst_weight += w
            return True
        return False
```

## Related Patterns
- Pattern 25: Union-Find DSU (used in Kruskal's)
- Pattern 23: Dijkstra's Algorithm (similar priority queue usage)
- Pattern 18: DFS Connected Components (tree structure)
- Steiner Tree (generalization of MST)

---

**Next Pattern:** [Pattern 29: Bidirectional BFS](../Pattern-29-Bidirectional-BFS/README.md)
