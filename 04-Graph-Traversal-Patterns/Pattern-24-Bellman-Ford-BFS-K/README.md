# Pattern 24: Bellman-Ford / BFS with K Stops

## Overview
Bellman-Ford algorithm finds shortest paths from a source vertex to all other vertices in a weighted graph, and unlike Dijkstra's, it can handle negative edge weights. The BFS with K stops variant finds shortest paths with a constraint on the number of edges (hops) allowed. This pattern is essential for problems involving negative weights, arbitrage detection, or constrained shortest paths.

## Key Characteristics
- Handles negative edge weights (unlike Dijkstra)
- Detects negative cycles
- Relaxes all edges V-1 times
- Can find shortest paths with hop constraints
- Time Complexity: O(V * E)
- Space Complexity: O(V)

## When to Use This Pattern
- Graphs with negative edge weights
- Detecting negative cycles (arbitrage, currency exchange)
- Finding shortest paths with limited number of stops/hops
- Network routing with constraints
- Flight booking with maximum K layovers
- Any problem with edge count constraints

## Template Code

```python
def bellman_ford(n, edges, start):
    """
    Bellman-Ford algorithm for shortest paths
    n: number of vertices
    edges: list of (u, v, weight)
    start: source vertex
    Returns: distances array or None if negative cycle exists
    """
    dist = [float('inf')] * n
    dist[start] = 0

    # Relax all edges n-1 times
    for _ in range(n - 1):
        for u, v, weight in edges:
            if dist[u] != float('inf') and dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight

    # Check for negative cycles
    for u, v, weight in edges:
        if dist[u] != float('inf') and dist[u] + weight < dist[v]:
            return None  # Negative cycle detected

    return dist

# BFS with K stops
def bfs_k_stops(n, flights, src, dst, k):
    """
    Find shortest path with at most K stops
    Similar to Bellman-Ford but limited iterations
    """
    dist = [float('inf')] * n
    dist[src] = 0

    # Relax edges k+1 times (k stops = k+1 edges)
    for _ in range(k + 1):
        temp_dist = dist[:]  # Use temporary array

        for u, v, price in flights:
            if dist[u] != float('inf'):
                temp_dist[v] = min(temp_dist[v], dist[u] + price)

        dist = temp_dist

    return dist[dst] if dist[dst] != float('inf') else -1

# SPFA (Shortest Path Faster Algorithm)
def spfa(n, edges, start):
    """
    Optimized Bellman-Ford using queue
    Faster in practice but worst case still O(V*E)
    """
    from collections import deque

    # Build adjacency list
    graph = [[] for _ in range(n)]
    for u, v, weight in edges:
        graph[u].append((v, weight))

    dist = [float('inf')] * n
    dist[start] = 0
    in_queue = [False] * n
    count = [0] * n  # Track number of times node added

    queue = deque([start])
    in_queue[start] = True

    while queue:
        u = queue.popleft()
        in_queue[u] = False

        for v, weight in graph[u]:
            if dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight

                if not in_queue[v]:
                    queue.append(v)
                    in_queue[v] = True
                    count[v] += 1

                    # Negative cycle detection
                    if count[v] >= n:
                        return None  # Negative cycle

    return dist

# Find negative cycle
def find_negative_cycle(n, edges):
    """
    Detect and return nodes in negative cycle
    """
    dist = [0] * n  # Start with 0 instead of inf
    parent = [-1] * n

    # Relax edges n times
    last_updated = -1
    for i in range(n):
        last_updated = -1
        for u, v, weight in edges:
            if dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight
                parent[v] = u
                last_updated = v

    if last_updated == -1:
        return []  # No negative cycle

    # Trace back to find cycle
    visited = set()
    node = last_updated

    # Go back n steps to ensure we're in the cycle
    for _ in range(n):
        node = parent[node]

    # Extract cycle
    cycle = []
    start = node
    while True:
        cycle.append(node)
        node = parent[node]
        if node == start:
            break

    cycle.reverse()
    return cycle
```

```java
import java.util.*;

class Solution {
    public int[] bellmanFord(int n, int[][] edges, int start) {
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[start] = 0;

        // Relax edges n-1 times
        for (int i = 0; i < n - 1; i++) {
            for (int[] edge : edges) {
                int u = edge[0];
                int v = edge[1];
                int weight = edge[2];

                if (dist[u] != Integer.MAX_VALUE &&
                    dist[u] + weight < dist[v]) {
                    dist[v] = dist[u] + weight;
                }
            }
        }

        // Check for negative cycle
        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int weight = edge[2];

            if (dist[u] != Integer.MAX_VALUE &&
                dist[u] + weight < dist[v]) {
                return null;  // Negative cycle
            }
        }

        return dist;
    }

    // BFS with K stops
    public int findCheapestPrice(int n, int[][] flights,
                                 int src, int dst, int k) {
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[src] = 0;

        // Relax k+1 times
        for (int i = 0; i <= k; i++) {
            int[] temp = dist.clone();

            for (int[] flight : flights) {
                int u = flight[0];
                int v = flight[1];
                int price = flight[2];

                if (dist[u] != Integer.MAX_VALUE) {
                    temp[v] = Math.min(temp[v], dist[u] + price);
                }
            }

            dist = temp;
        }

        return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
    }
}

// SPFA implementation
class SPFA {
    public int[] spfa(int n, List<int[]> edges, int start) {
        List<List<int[]>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            graph.add(new ArrayList<>());
        }

        for (int[] edge : edges) {
            graph.get(edge[0]).add(new int[]{edge[1], edge[2]});
        }

        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[start] = 0;

        boolean[] inQueue = new boolean[n];
        int[] count = new int[n];

        Queue<Integer> queue = new LinkedList<>();
        queue.offer(start);
        inQueue[start] = true;

        while (!queue.isEmpty()) {
            int u = queue.poll();
            inQueue[u] = false;

            for (int[] edge : graph.get(u)) {
                int v = edge[0];
                int weight = edge[1];

                if (dist[u] + weight < dist[v]) {
                    dist[v] = dist[u] + weight;

                    if (!inQueue[v]) {
                        queue.offer(v);
                        inQueue[v] = true;
                        count[v]++;

                        if (count[v] >= n) {
                            return null;  // Negative cycle
                        }
                    }
                }
            }
        }

        return dist;
    }
}
```

## Visual Representation

```
Bellman-Ford Iteration:

Graph:
A --1--> B
|        |
2      -3
|        ↓
v        C
D <--2---┘

Iteration 0: dist = [0, ∞, ∞, ∞] (A is source)

Iteration 1:
Edge A→B: dist[B] = 0 + 1 = 1
Edge A→D: dist[D] = 0 + 2 = 2
Edge B→C: dist[C] = 1 + (-3) = -2
Edge C→D: dist[D] = min(2, -2 + 2) = 0
Result: [0, 1, -2, 0]

Iteration 2:
All edges relaxed again, no changes
Result: [0, 1, -2, 0]

BFS with K Stops:

Flight network: A → B → C → D
                (10)  (20)  (30)

K=0 (direct only):
A: 0, B: 10, C: ∞, D: ∞

K=1 (1 stop):
A: 0, B: 10, C: 30, D: ∞

K=2 (2 stops):
A: 0, B: 10, C: 30, D: 60
```

## Problems from Spreadsheet

### 1. LC 787: Cheapest Flights Within K Stops
**Difficulty:** Medium

**Problem:** Find cheapest price from src to dst with at most K stops.

**Approach:**
- Modified Bellman-Ford with K+1 iterations
- Use temporary distance array to avoid using updated values
- Return distance to destination

**Time Complexity:** O(K * E)
**Space Complexity:** O(V)

**Code:**
```python
def findCheapestPrice(n, flights, src, dst, k):
    dist = [float('inf')] * n
    dist[src] = 0

    # Relax edges k+1 times (k stops = k+1 flights)
    for _ in range(k + 1):
        temp = dist[:]

        for u, v, price in flights:
            if dist[u] != float('inf'):
                temp[v] = min(temp[v], dist[u] + price)

        dist = temp

    return dist[dst] if dist[dst] != float('inf') else -1
```

**Alternative: BFS Approach**
```python
from collections import deque

def findCheapestPrice(n, flights, src, dst, k):
    from collections import defaultdict

    graph = defaultdict(list)
    for u, v, price in flights:
        graph[u].append((v, price))

    # (cost, node, stops_used)
    queue = deque([(0, src, 0)])
    min_cost = {src: 0}

    while queue:
        cost, node, stops = queue.popleft()

        if node == dst:
            continue

        if stops > k:
            continue

        for neighbor, price in graph[node]:
            new_cost = cost + price

            # Only add if better or haven't reached with this many stops
            if neighbor not in min_cost or new_cost < min_cost[neighbor]:
                min_cost[neighbor] = new_cost
                queue.append((new_cost, neighbor, stops + 1))

    return min_cost.get(dst, -1)
```

---

### 2. LC 1129: Shortest Path with Alternating Colors
**Difficulty:** Medium

**Problem:** Find shortest path where edges must alternate between red and blue.

**Approach:**
- Modified BFS with state (node, last_color)
- Track distances for each (node, color) state
- Relaxation considers color constraints

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
from collections import deque, defaultdict

def shortestAlternatingPaths(n, redEdges, blueEdges):
    # Build graphs
    red_graph = defaultdict(list)
    blue_graph = defaultdict(list)

    for u, v in redEdges:
        red_graph[u].append(v)

    for u, v in blueEdges:
        blue_graph[u].append(v)

    # BFS with state (node, last_color)
    # 0 = red, 1 = blue
    queue = deque([(0, 0, 0), (0, 1, 0)])  # (node, color, dist)
    visited = {(0, 0), (0, 1)}
    answer = [float('inf')] * n
    answer[0] = 0

    while queue:
        node, color, dist = queue.popleft()

        # Try opposite color edges
        if color == 0:  # Last was red, use blue
            for neighbor in blue_graph[node]:
                if (neighbor, 1) not in visited:
                    visited.add((neighbor, 1))
                    answer[neighbor] = min(answer[neighbor], dist + 1)
                    queue.append((neighbor, 1, dist + 1))
        else:  # Last was blue, use red
            for neighbor in red_graph[node]:
                if (neighbor, 0) not in visited:
                    visited.add((neighbor, 0))
                    answer[neighbor] = min(answer[neighbor], dist + 1)
                    queue.append((neighbor, 0, dist + 1))

    return [x if x != float('inf') else -1 for x in answer]
```

---

## Additional Practice Problems

### 1. LC 743: Network Delay Time (Bellman-Ford Version)
**Difficulty:** Medium

**Why It's Good Practice:**
- Can solve with Bellman-Ford instead of Dijkstra
- Good for comparing algorithms
- Understanding trade-offs

**Code:**
```python
def networkDelayTime(times, n, k):
    dist = [float('inf')] * (n + 1)
    dist[k] = 0

    for _ in range(n - 1):
        for u, v, w in times:
            if dist[u] != float('inf'):
                dist[v] = min(dist[v], dist[u] + w)

    max_dist = max(dist[1:])
    return max_dist if max_dist != float('inf') else -1
```

---

### 2. LC 1334: City with Smallest Number of Neighbors (Bellman-Ford)
**Difficulty:** Medium

**Why It's Good Practice:**
- Multiple source Bellman-Ford
- Comparing results from different sources
- Alternative to Floyd-Warshall

---

### 3. Currency Arbitrage Detection
**Difficulty:** Hard

**Why It's Good Practice:**
- Negative cycle detection in practice
- Real-world application
- Using logarithms for multiplication

**Code:**
```python
import math

def detectArbitrage(rates):
    """
    Detect arbitrage opportunity in currency exchange
    rates[i][j] = exchange rate from currency i to j
    """
    n = len(rates)

    # Convert to log for addition instead of multiplication
    # Negative logs to detect "positive" cycles in original
    dist = [[float('inf')] * n for _ in range(n)]

    for i in range(n):
        dist[i][i] = 0
        for j in range(n):
            if i != j and rates[i][j] > 0:
                dist[i][j] = -math.log(rates[i][j])

    # Bellman-Ford
    for _ in range(n - 1):
        for i in range(n):
            for j in range(n):
                for k in range(n):
                    if dist[i][k] + dist[k][j] < dist[i][j]:
                        dist[i][j] = dist[i][k] + dist[k][j]

    # Check for negative cycle
    for i in range(n):
        for j in range(n):
            for k in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    return True  # Arbitrage exists

    return False
```

---

## Common Pitfalls

1. **Using updated values in same iteration** - Must use temporary array
2. **Wrong number of iterations** - Need exactly V-1 for all pairs, K+1 for K stops
3. **Not checking for infinity** - Check if source is reachable
4. **Forgetting negative cycle detection** - Important for correctness
5. **Integer overflow** - Use appropriate bounds
6. **Wrong initialization** - Source should be 0, others infinity

## Tips and Tricks

1. **Basic Bellman-Ford Template:**
   ```python
   dist = [float('inf')] * n
   dist[start] = 0

   for _ in range(n - 1):
       for u, v, w in edges:
           if dist[u] != float('inf'):
               dist[v] = min(dist[v], dist[u] + w)
   ```

2. **K Stops Template:**
   ```python
   dist = [float('inf')] * n
   dist[src] = 0

   for _ in range(k + 1):  # k+1 iterations
       temp = dist[:]      # Use temporary
       for u, v, w in edges:
           if dist[u] != float('inf'):
               temp[v] = min(temp[v], dist[u] + w)
       dist = temp
   ```

3. **Negative Cycle Detection:**
   ```python
   # After n-1 iterations
   for u, v, w in edges:
       if dist[u] + w < dist[v]:
           return "Negative cycle exists"
   ```

4. **SPFA Optimization:**
   ```python
   # Only process nodes whose distance changed
   queue = deque([start])
   in_queue = {start}

   while queue:
       u = queue.popleft()
       in_queue.remove(u)

       for v, w in graph[u]:
           if dist[u] + w < dist[v]:
               dist[v] = dist[u] + w
               if v not in in_queue:
                   queue.append(v)
                   in_queue.add(v)
   ```

5. **Path Reconstruction:**
   ```python
   parent = [-1] * n

   for u, v, w in edges:
       if dist[u] + w < dist[v]:
           dist[v] = dist[u] + w
           parent[v] = u
   ```

## Pattern Variations

### Bellman-Ford with Path
```python
def bellman_ford_path(n, edges, start, end):
    dist = [float('inf')] * n
    dist[start] = 0
    parent = [-1] * n

    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] != float('inf') and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u

    # Reconstruct path
    if dist[end] == float('inf'):
        return None

    path = []
    curr = end
    while curr != -1:
        path.append(curr)
        curr = parent[curr]

    return path[::-1], dist[end]
```

### Count Shortest Paths
```python
def count_shortest_paths(n, edges, start, end):
    dist = [float('inf')] * n
    dist[start] = 0
    count = [0] * n
    count[start] = 1

    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] != float('inf'):
                if dist[u] + w < dist[v]:
                    dist[v] = dist[u] + w
                    count[v] = count[u]
                elif dist[u] + w == dist[v]:
                    count[v] += count[u]

    return count[end], dist[end]
```

### Limited Budget Path
```python
def shortest_path_budget(n, edges, start, end, budget):
    """Find shortest path with total cost <= budget"""
    # State: (node, cost_used)
    dist = {}
    dist[(start, 0)] = 0

    for _ in range(n - 1):
        new_dist = dist.copy()

        for (u, cost_u), d in dist.items():
            for v, w, edge_cost in edges:
                if u == edge_start:
                    new_cost = cost_u + edge_cost
                    if new_cost <= budget:
                        state = (v, new_cost)
                        if state not in new_dist or d + w < new_dist[state]:
                            new_dist[state] = d + w

        dist = new_dist

    result = float('inf')
    for (node, cost), d in dist.items():
        if node == end:
            result = min(result, d)

    return result if result != float('inf') else -1
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Bellman-Ford | O(V * E) | O(V) |
| K-Stops BFS | O(K * E) | O(V) |
| SPFA (average) | O(E) | O(V) |
| SPFA (worst) | O(V * E) | O(V) |
| Negative Cycle Detection | O(V * E) | O(V) |

## Related Patterns
- Pattern 23: Dijkstra's Algorithm (for non-negative weights)
- Pattern 19: BFS Connected Components (unweighted graphs)
- Pattern 21: Topological Sort (DAG shortest paths)
- Floyd-Warshall (all-pairs shortest paths)

---

**Next Pattern:** [Pattern 25: Union-Find (DSU)](../Pattern-25-Union-Find-DSU/README.md)
