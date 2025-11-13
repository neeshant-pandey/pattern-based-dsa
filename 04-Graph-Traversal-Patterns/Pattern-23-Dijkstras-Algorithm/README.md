# Pattern 23: Dijkstra's Algorithm

## Overview
Dijkstra's Algorithm finds the shortest path from a source node to all other nodes in a weighted graph with non-negative edge weights. It uses a greedy approach with a priority queue, always exploring the nearest unvisited node. This algorithm is fundamental for navigation systems, network routing, and any problem involving finding optimal paths in weighted graphs.

## Key Characteristics
- Works only with non-negative edge weights
- Uses min-heap/priority queue for efficiency
- Greedy algorithm (always picks minimum distance node)
- Guarantees shortest path in weighted graphs
- Can be single-source or multi-source
- Time Complexity: O((V + E) log V) with binary heap
- Space Complexity: O(V)

## When to Use This Pattern
- Finding shortest path in weighted graphs
- Network routing protocols
- Navigation systems (GPS, maps)
- Game pathfinding
- Social network distance calculation
- Minimum time/cost path problems
- Any shortest path with non-negative weights

## Template Code

```python
import heapq
from collections import defaultdict

def dijkstra(graph, start, n):
    """
    Dijkstra's algorithm for shortest paths
    graph: adjacency list {node: [(neighbor, weight)]}
    start: source node
    n: number of nodes
    Returns: distances from start to all nodes
    """
    # Initialize distances
    dist = [float('inf')] * n
    dist[start] = 0

    # Min heap: (distance, node)
    heap = [(0, start)]
    visited = set()

    while heap:
        d, node = heapq.heappop(heap)

        if node in visited:
            continue

        visited.add(node)

        # Explore neighbors
        for neighbor, weight in graph.get(node, []):
            new_dist = d + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))

    return dist

# Dijkstra with path reconstruction
def dijkstra_with_path(graph, start, end, n):
    """
    Returns shortest distance and path
    """
    dist = [float('inf')] * n
    dist[start] = 0
    parent = [-1] * n

    heap = [(0, start)]
    visited = set()

    while heap:
        d, node = heapq.heappop(heap)

        if node in visited:
            continue

        visited.add(node)

        if node == end:
            # Reconstruct path
            path = []
            curr = end
            while curr != -1:
                path.append(curr)
                curr = parent[curr]
            return dist[end], path[::-1]

        for neighbor, weight in graph.get(node, []):
            new_dist = d + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                parent[neighbor] = node
                heapq.heappush(heap, (new_dist, neighbor))

    return float('inf'), []

# Grid-based Dijkstra
def dijkstra_grid(grid):
    """
    Dijkstra on 2D grid where cell values are weights
    """
    rows, cols = len(grid), len(grid[0])

    dist = [[float('inf')] * cols for _ in range(rows)]
    dist[0][0] = grid[0][0]

    heap = [(grid[0][0], 0, 0)]  # (distance, row, col)

    while heap:
        d, r, c = heapq.heappop(heap)

        if d > dist[r][c]:
            continue

        if r == rows - 1 and c == cols - 1:
            return d

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc

            if 0 <= nr < rows and 0 <= nc < cols:
                new_dist = d + grid[nr][nc]

                if new_dist < dist[nr][nc]:
                    dist[nr][nc] = new_dist
                    heapq.heappush(heap, (new_dist, nr, nc))

    return dist[rows - 1][cols - 1]

# Multi-source Dijkstra
def multi_source_dijkstra(graph, sources, n):
    """
    Dijkstra from multiple sources simultaneously
    """
    dist = [float('inf')] * n
    heap = []

    # Initialize all sources
    for source in sources:
        dist[source] = 0
        heapq.heappush(heap, (0, source))

    while heap:
        d, node = heapq.heappop(heap)

        if d > dist[node]:
            continue

        for neighbor, weight in graph.get(node, []):
            new_dist = d + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))

    return dist
```

```java
import java.util.*;

class Solution {
    public int[] dijkstra(Map<Integer, List<int[]>> graph, int start, int n) {
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[start] = 0;

        // Min heap: [distance, node]
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{0, start});

        Set<Integer> visited = new HashSet<>();

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int d = curr[0];
            int node = curr[1];

            if (visited.contains(node)) {
                continue;
            }

            visited.add(node);

            if (!graph.containsKey(node)) {
                continue;
            }

            for (int[] edge : graph.get(node)) {
                int neighbor = edge[0];
                int weight = edge[1];
                int newDist = d + weight;

                if (newDist < dist[neighbor]) {
                    dist[neighbor] = newDist;
                    pq.offer(new int[]{newDist, neighbor});
                }
            }
        }

        return dist;
    }
}

// Grid-based Dijkstra
class GridDijkstra {
    private static final int[][] DIRECTIONS = {{0,1}, {1,0}, {0,-1}, {-1,0}};

    public int minimumEffortPath(int[][] grid) {
        int rows = grid.length;
        int cols = grid[0].length;

        int[][] dist = new int[rows][cols];
        for (int[] row : dist) {
            Arrays.fill(row, Integer.MAX_VALUE);
        }
        dist[0][0] = grid[0][0];

        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[0] - b[0]);
        pq.offer(new int[]{grid[0][0], 0, 0});

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int d = curr[0];
            int r = curr[1];
            int c = curr[2];

            if (d > dist[r][c]) {
                continue;
            }

            if (r == rows - 1 && c == cols - 1) {
                return d;
            }

            for (int[] dir : DIRECTIONS) {
                int nr = r + dir[0];
                int nc = c + dir[1];

                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols) {
                    int newDist = d + grid[nr][nc];

                    if (newDist < dist[nr][nc]) {
                        dist[nr][nc] = newDist;
                        pq.offer(new int[]{newDist, nr, nc});
                    }
                }
            }
        }

        return dist[rows - 1][cols - 1];
    }
}
```

## Visual Representation

```
Graph Example:
      A --5-- B
      |       |
      1       2
      |       |
      C --3-- D

Starting from A:

Initial state:
A: 0, B: ∞, C: ∞, D: ∞
Heap: [(0, A)]

After visiting A:
A: 0, B: 5, C: 1, D: ∞
Heap: [(1, C), (5, B)]

After visiting C:
A: 0, B: 5, C: 1, D: 4
Heap: [(4, D), (5, B)]

After visiting D:
A: 0, B: 5, C: 1, D: 4
Heap: [(5, B), (6, B)]  # B via D costs 6

After visiting B:
A: 0, B: 5, C: 1, D: 4
Heap: [(6, B)]  # Skip, already visited

Final distances: A: 0, B: 5, C: 1, D: 4
```

## Problems from Spreadsheet

### 1. LC 743: Network Delay Time
**Difficulty:** Medium

**Problem:** Find minimum time for all nodes to receive signal sent from source k.

**Approach:**
- Standard Dijkstra from source k
- Return maximum distance (last node to receive signal)
- Return -1 if any node unreachable

**Time Complexity:** O(E log V)
**Space Complexity:** O(V + E)

**Code:**
```python
import heapq
from collections import defaultdict

def networkDelayTime(times, n, k):
    # Build graph
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))

    # Dijkstra
    dist = {i: float('inf') for i in range(1, n + 1)}
    dist[k] = 0

    heap = [(0, k)]

    while heap:
        d, node = heapq.heappop(heap)

        if d > dist[node]:
            continue

        for neighbor, weight in graph[node]:
            new_dist = d + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))

    max_dist = max(dist.values())
    return max_dist if max_dist != float('inf') else -1
```

---

### 2. LC 778: Swim in Rising Water
**Difficulty:** Hard

**Problem:** Find minimum time to swim from top-left to bottom-right when water rises.

**Approach:**
- Modified Dijkstra where cost is maximum elevation seen
- Use min-heap to always try path with minimum maximum elevation
- Track maximum elevation encountered on path

**Time Complexity:** O(n^2 log n)
**Space Complexity:** O(n^2)

**Code:**
```python
import heapq

def swimInWater(grid):
    n = len(grid)

    heap = [(grid[0][0], 0, 0)]  # (max_elevation, row, col)
    visited = {(0, 0)}

    while heap:
        elevation, r, c = heapq.heappop(heap)

        if r == n - 1 and c == n - 1:
            return elevation

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc

            if (0 <= nr < n and 0 <= nc < n and
                (nr, nc) not in visited):
                visited.add((nr, nc))
                new_elevation = max(elevation, grid[nr][nc])
                heapq.heappush(heap, (new_elevation, nr, nc))

    return -1
```

---

### 3. LC 1514: Path with Maximum Probability
**Difficulty:** Medium

**Problem:** Find path with maximum probability of success.

**Approach:**
- Modified Dijkstra maximizing probability instead of minimizing distance
- Use max-heap (negate values for min-heap)
- Multiply probabilities along path

**Time Complexity:** O(E log V)
**Space Complexity:** O(V + E)

**Code:**
```python
import heapq
from collections import defaultdict

def maxProbability(n, edges, succProb, start, end):
    # Build graph
    graph = defaultdict(list)
    for i, (u, v) in enumerate(edges):
        prob = succProb[i]
        graph[u].append((v, prob))
        graph[v].append((u, prob))

    # Max-heap using negative probabilities
    heap = [(-1.0, start)]  # (negative_prob, node)
    prob = [0.0] * n
    prob[start] = 1.0

    while heap:
        curr_prob, node = heapq.heappop(heap)
        curr_prob = -curr_prob

        if node == end:
            return curr_prob

        if curr_prob < prob[node]:
            continue

        for neighbor, edge_prob in graph[node]:
            new_prob = curr_prob * edge_prob

            if new_prob > prob[neighbor]:
                prob[neighbor] = new_prob
                heapq.heappush(heap, (-new_prob, neighbor))

    return 0.0
```

---

### 4. LC 1631: Path With Minimum Effort
**Difficulty:** Medium

**Problem:** Find path minimizing maximum absolute difference in heights.

**Approach:**
- Dijkstra tracking maximum difference seen on path
- Use min-heap to minimize the maximum difference
- Cost is max difference encountered so far

**Time Complexity:** O(mn log(mn))
**Space Complexity:** O(mn)

**Code:**
```python
import heapq

def minimumEffortPath(heights):
    rows, cols = len(heights), len(heights[0])

    effort = [[float('inf')] * cols for _ in range(rows)]
    effort[0][0] = 0

    heap = [(0, 0, 0)]  # (max_diff, row, col)

    while heap:
        max_diff, r, c = heapq.heappop(heap)

        if r == rows - 1 and c == cols - 1:
            return max_diff

        if max_diff > effort[r][c]:
            continue

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc

            if 0 <= nr < rows and 0 <= nc < cols:
                new_effort = max(max_diff, abs(heights[nr][nc] - heights[r][c]))

                if new_effort < effort[nr][nc]:
                    effort[nr][nc] = new_effort
                    heapq.heappush(heap, (new_effort, nr, nc))

    return 0
```

---

### 5. LC 1976: Number of Ways to Arrive at Destination
**Difficulty:** Medium

**Problem:** Count number of shortest paths from node 0 to node n-1.

**Approach:**
- Dijkstra with path counting
- Track number of ways to reach each node with shortest distance
- Add counts when finding equally short path

**Time Complexity:** O(E log V)
**Space Complexity:** O(V + E)

**Code:**
```python
import heapq
from collections import defaultdict

def countPaths(n, roads):
    MOD = 10**9 + 7

    graph = defaultdict(list)
    for u, v, time in roads:
        graph[u].append((v, time))
        graph[v].append((u, time))

    dist = [float('inf')] * n
    dist[0] = 0
    ways = [0] * n
    ways[0] = 1

    heap = [(0, 0)]  # (time, node)

    while heap:
        d, node = heapq.heappop(heap)

        if d > dist[node]:
            continue

        for neighbor, time in graph[node]:
            new_dist = d + time

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                ways[neighbor] = ways[node]
                heapq.heappush(heap, (new_dist, neighbor))
            elif new_dist == dist[neighbor]:
                ways[neighbor] = (ways[neighbor] + ways[node]) % MOD

    return ways[n - 1]
```

---

### 6. LC 2045: Second Minimum Time to Reach Destination
**Difficulty:** Hard

**Problem:** Find second minimum time to reach destination considering traffic lights.

**Approach:**
- Modified Dijkstra tracking two best times
- Handle traffic light timing
- Return second shortest time

**Time Complexity:** O(E log V)
**Space Complexity:** O(V)

**Code:**
```python
import heapq
from collections import defaultdict

def secondMinimum(n, edges, time, change):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    # Track first and second shortest times
    dist1 = [float('inf')] * (n + 1)
    dist2 = [float('inf')] * (n + 1)
    dist1[1] = 0

    heap = [(0, 1)]  # (time, node)

    while heap:
        t, node = heapq.heappop(heap)

        # Check if at red light
        if (t // change) % 2 == 1:  # Red light
            t = (t // change + 1) * change  # Wait for green

        new_time = t + time

        for neighbor in graph[node]:
            if new_time < dist1[neighbor]:
                dist2[neighbor] = dist1[neighbor]
                dist1[neighbor] = new_time
                heapq.heappush(heap, (new_time, neighbor))
            elif dist1[neighbor] < new_time < dist2[neighbor]:
                dist2[neighbor] = new_time
                heapq.heappush(heap, (new_time, neighbor))

    return dist2[n]
```

---

### 7. LC 2203: Minimum Weighted Subgraph
**Difficulty:** Hard

**Problem:** Find minimum weight to connect two nodes considering multiple sources.

**Approach:**
- Run Dijkstra from both source nodes
- Find minimum sum of distances meeting at intermediate node
- Handle bidirectional paths

**Time Complexity:** O(E log V)
**Space Complexity:** O(V + E)

**Code:**
```python
def minimumWeight(n, edges, src1, src2, dest):
    from collections import defaultdict
    import heapq

    def dijkstra(start, graph):
        dist = [float('inf')] * n
        dist[start] = 0
        heap = [(0, start)]

        while heap:
            d, node = heapq.heappop(heap)

            if d > dist[node]:
                continue

            for neighbor, weight in graph[node]:
                new_dist = d + weight
                if new_dist < dist[neighbor]:
                    dist[neighbor] = new_dist
                    heapq.heappush(heap, (new_dist, neighbor))

        return dist

    # Build graphs
    forward = defaultdict(list)
    backward = defaultdict(list)

    for u, v, w in edges:
        forward[u].append((v, w))
        backward[v].append((u, w))

    dist_src1 = dijkstra(src1, forward)
    dist_src2 = dijkstra(src2, forward)
    dist_dest = dijkstra(dest, backward)

    min_weight = float('inf')
    for i in range(n):
        total = dist_src1[i] + dist_src2[i] + dist_dest[i]
        min_weight = min(min_weight, total)

    return min_weight if min_weight != float('inf') else -1
```

---

### 8. LC 2290: Minimum Obstacle Removal
**Difficulty:** Hard

**Problem:** Find minimum obstacles to remove to reach destination.

**Approach:**
- 0-1 BFS or Dijkstra
- Cost 0 for empty cells, cost 1 for obstacles
- Use deque for 0-1 BFS optimization

**Time Complexity:** O(mn)
**Space Complexity:** O(mn)

**Code:**
```python
from collections import deque

def minimumObstacles(grid):
    rows, cols = len(grid), len(grid[0])

    dist = [[float('inf')] * cols for _ in range(rows)]
    dist[0][0] = grid[0][0]

    # 0-1 BFS
    dq = deque([(0, 0)])

    while dq:
        r, c = dq.popleft()

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc

            if 0 <= nr < rows and 0 <= nc < cols:
                new_dist = dist[r][c] + grid[nr][nc]

                if new_dist < dist[nr][nc]:
                    dist[nr][nc] = new_dist

                    if grid[nr][nc] == 0:
                        dq.appendleft((nr, nc))  # Priority
                    else:
                        dq.append((nr, nc))

    return dist[rows - 1][cols - 1]
```

---

### 9. LC 2577: Minimum Time to Visit Cell
**Difficulty:** Hard

**Problem:** Find minimum time to reach bottom-right with time constraints.

**Approach:**
- Dijkstra with time validation
- Can only enter cell when time >= cell value
- May need to wait or take detour

**Time Complexity:** O(mn log(mn))
**Space Complexity:** O(mn)

**Code:**
```python
import heapq

def minimumTime(grid):
    if grid[0][1] > 1 and grid[1][0] > 1:
        return -1  # Can't start

    rows, cols = len(grid), len(grid[0])
    dist = [[float('inf')] * cols for _ in range(rows)]
    dist[0][0] = 0

    heap = [(0, 0, 0)]  # (time, row, col)

    while heap:
        time, r, c = heapq.heappop(heap)

        if r == rows - 1 and c == cols - 1:
            return time

        if time > dist[r][c]:
            continue

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc

            if 0 <= nr < rows and 0 <= nc < cols:
                # Calculate time to enter next cell
                wait_time = 0
                if grid[nr][nc] > time + 1:
                    diff = grid[nr][nc] - time - 1
                    wait_time = diff if diff % 2 == 0 else diff + 1

                new_time = time + 1 + wait_time

                if new_time < dist[nr][nc]:
                    dist[nr][nc] = new_time
                    heapq.heappush(heap, (new_time, nr, nc))

    return -1
```

---

### 10. LC 2812: Find Safest Path
**Difficulty:** Medium

**Problem:** Find path maximizing minimum distance to thieves.

**Approach:**
- Multi-source BFS to find distance to nearest thief
- Dijkstra maximizing minimum safety distance
- Use max-heap for maximization

**Time Complexity:** O(n^2 log n)
**Space Complexity:** O(n^2)

**Code:**
```python
from collections import deque
import heapq

def maximumSafenessFactor(grid):
    n = len(grid)

    # Multi-source BFS for distances to thieves
    queue = deque()
    dist = [[float('inf')] * n for _ in range(n)]

    for r in range(n):
        for c in range(n):
            if grid[r][c] == 1:
                queue.append((r, c))
                dist[r][c] = 0

    while queue:
        r, c = queue.popleft()

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc

            if 0 <= nr < n and 0 <= nc < n and dist[nr][nc] == float('inf'):
                dist[nr][nc] = dist[r][c] + 1
                queue.append((nr, nc))

    # Dijkstra maximizing minimum distance
    max_heap = [(-dist[0][0], 0, 0)]  # Negative for max-heap
    safeness = [[0] * n for _ in range(n)]
    safeness[0][0] = dist[0][0]

    while max_heap:
        safe, r, c = heapq.heappop(max_heap)
        safe = -safe

        if r == n - 1 and c == n - 1:
            return safe

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc

            if 0 <= nr < n and 0 <= nc < n:
                new_safe = min(safe, dist[nr][nc])

                if new_safe > safeness[nr][nc]:
                    safeness[nr][nc] = new_safe
                    heapq.heappush(max_heap, (-new_safe, nr, nc))

    return 0
```

---

## Additional Practice Problems

### 1. LC 787: Cheapest Flights Within K Stops
**Difficulty:** Medium

**Why It's Good Practice:**
- Constrained Dijkstra (limited stops)
- State includes (cost, node, stops)
- Good for understanding state expansion

**Code:**
```python
import heapq

def findCheapestPrice(n, flights, src, dst, k):
    graph = defaultdict(list)
    for u, v, price in flights:
        graph[u].append((v, price))

    # (cost, node, stops_remaining)
    heap = [(0, src, k + 1)]
    visited = {}

    while heap:
        cost, node, stops = heapq.heappop(heap)

        if node == dst:
            return cost

        if stops > 0:
            for neighbor, price in graph[node]:
                new_cost = cost + price

                # Only add if better than previously visited
                if neighbor not in visited or visited[neighbor] > stops - 1:
                    visited[neighbor] = stops - 1
                    heapq.heappush(heap, (new_cost, neighbor, stops - 1))

    return -1
```

---

### 2. LC 1368: Minimum Cost to Make Valid Path
**Difficulty:** Hard

**Why It's Good Practice:**
- 0-1 BFS optimization
- Cost 0 for following arrow, cost 1 for changing
- Good for understanding weighted vs unweighted

---

### 3. LC 1766: Tree of Coprimes
**Difficulty:** Hard

**Why It's Good Practice:**
- Multiple Dijkstra-like traversals
- Complex state management
- Good for advanced applications

---

## Common Pitfalls

1. **Using with negative weights** - Use Bellman-Ford instead
2. **Not checking if distance improved** - Check `d > dist[node]` before processing
3. **Wrong priority queue comparison** - Use distance as primary sort key
4. **Forgetting to handle unreachable nodes** - Check for infinity values
5. **Not using visited set properly** - Can lead to redundant processing
6. **Integer overflow** - Use appropriate data types for large weights
7. **Wrong graph direction** - Ensure edges point in correct direction

## Tips and Tricks

1. **Basic Dijkstra Template:**
   ```python
   import heapq

   dist = [float('inf')] * n
   dist[start] = 0
   heap = [(0, start)]

   while heap:
       d, node = heapq.heappop(heap)

       if d > dist[node]:  # Already processed better path
           continue

       for neighbor, weight in graph[node]:
           new_dist = d + weight
           if new_dist < dist[neighbor]:
               dist[neighbor] = new_dist
               heapq.heappush(heap, (new_dist, neighbor))
   ```

2. **Maximize Instead of Minimize:**
   ```python
   # Use negative values for max-heap
   heap = [(-value, node)]
   # Or track maximum instead of minimum
   ```

3. **Path Reconstruction:**
   ```python
   parent = [-1] * n

   # During Dijkstra
   if new_dist < dist[neighbor]:
       parent[neighbor] = node

   # Reconstruct path
   path = []
   curr = end
   while curr != -1:
       path.append(curr)
       curr = parent[curr]
   path.reverse()
   ```

4. **Early Termination:**
   ```python
   if node == target:
       return dist[node]  # Stop early
   ```

5. **Multiple States:**
   ```python
   # State: (cost, node, extra_info)
   heap = [(0, start, initial_state)]
   visited = set()  # Use tuple (node, state) as key
   ```

## Pattern Variations

### 0-1 BFS (Binary Weights)
```python
from collections import deque

def bfs_01(graph, start, n):
    """Optimized for weights 0 and 1 only"""
    dist = [float('inf')] * n
    dist[start] = 0
    dq = deque([start])

    while dq:
        node = dq.popleft()

        for neighbor, weight in graph[node]:
            new_dist = dist[node] + weight

            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist

                if weight == 0:
                    dq.appendleft(neighbor)  # Priority
                else:
                    dq.append(neighbor)

    return dist
```

### Dial's Algorithm (Small Integer Weights)
```python
def dials_algorithm(graph, start, n, max_weight):
    """Optimized for small integer weights"""
    dist = [float('inf')] * n
    dist[start] = 0

    buckets = [[] for _ in range(n * max_weight + 1)]
    buckets[0].append(start)

    idx = 0

    while idx < len(buckets):
        while buckets[idx]:
            node = buckets[idx].pop()

            if dist[node] < idx:
                continue

            for neighbor, weight in graph[node]:
                new_dist = dist[node] + weight

                if new_dist < dist[neighbor]:
                    dist[neighbor] = new_dist
                    buckets[new_dist].append(neighbor)

        idx += 1

    return dist
```

### Multi-Source Dijkstra
```python
def multi_dijkstra(graph, sources, n):
    """Shortest distance from any source"""
    import heapq

    dist = [float('inf')] * n
    heap = []

    for src in sources:
        dist[src] = 0
        heapq.heappush(heap, (0, src))

    while heap:
        d, node = heapq.heappop(heap)

        if d > dist[node]:
            continue

        for neighbor, weight in graph[node]:
            new_dist = d + weight
            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))

    return dist
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Dijkstra (Binary Heap) | O((V+E) log V) | O(V) |
| Dijkstra (Fibonacci Heap) | O(E + V log V) | O(V) |
| 0-1 BFS | O(V + E) | O(V) |
| Dial's Algorithm | O(V + E) | O(V + W*V) |
| Grid Dijkstra | O(mn log(mn)) | O(mn) |

## Related Patterns
- Pattern 24: Bellman-Ford (handles negative weights)
- Pattern 19: BFS Connected Components (unweighted shortest path)
- Pattern 29: Bidirectional BFS (optimization)
- A* Algorithm (heuristic-guided Dijkstra)

---

**Next Pattern:** [Pattern 24: Bellman-Ford/BFS+K](../Pattern-24-Bellman-Ford-BFS-K/README.md)
