# Pattern 19: BFS Connected Components

## Overview
BFS Connected Components pattern uses Breadth-First Search to identify and process connected components in a graph. Unlike DFS which goes deep, BFS explores level by level, making it ideal for finding shortest paths within components and processing nodes by distance from source. This pattern is particularly useful when you need to track distances or process nodes in layers.

## Key Characteristics
- Uses queue for level-order traversal
- Explores all neighbors at current distance before moving deeper
- Natural for shortest path problems within components
- Iterative approach (no recursion stack needed)
- Time Complexity: O(V + E) where V = vertices, E = edges
- Space Complexity: O(V) for queue and visited set

## When to Use This Pattern
- Finding shortest distance in unweighted graphs
- Level-order processing of connected regions
- Multi-source BFS (simultaneous spread from multiple points)
- Finding minimum steps/time to reach all nodes
- Problems requiring distance tracking
- When you need to avoid recursion (very large graphs)

## Template Code

```python
from collections import deque

def bfs_connected_components(graph):
    """
    Template for finding connected components using BFS
    graph: adjacency list representation
    """
    visited = set()
    components = []

    def bfs(start):
        """BFS to explore one component"""
        queue = deque([start])
        visited.add(start)
        component = [start]

        while queue:
            node = queue.popleft()

            for neighbor in graph.get(node, []):
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
                    component.append(neighbor)

        return component

    # Process all nodes
    for node in graph:
        if node not in visited:
            component = bfs(node)
            components.append(component)

    return components

# Grid-based BFS (common variant)
def bfs_grid(grid):
    """BFS on 2D grid"""
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    visited = set()
    count = 0

    def bfs(start_r, start_c):
        """BFS from cell (start_r, start_c)"""
        queue = deque([(start_r, start_c)])
        visited.add((start_r, start_c))

        while queue:
            r, c = queue.popleft()

            # Visit 4 neighbors
            directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if (0 <= nr < rows and 0 <= nc < cols and
                    (nr, nc) not in visited and grid[nr][nc] == 1):
                    visited.add((nr, nc))
                    queue.append((nr, nc))

    # Count components
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1 and (r, c) not in visited:
                bfs(r, c)
                count += 1

    return count

# Multi-source BFS template
def multi_source_bfs(grid, sources):
    """BFS from multiple sources simultaneously"""
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    visited = set()

    # Initialize with all sources
    for r, c in sources:
        queue.append((r, c, 0))  # (row, col, distance)
        visited.add((r, c))

    while queue:
        r, c, dist = queue.popleft()

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols and
                (nr, nc) not in visited):
                visited.add((nr, nc))
                queue.append((nr, nc, dist + 1))
                grid[nr][nc] = dist + 1
```

```java
import java.util.*;

class Solution {
    public int countComponents(Map<Integer, List<Integer>> graph) {
        Set<Integer> visited = new HashSet<>();
        int count = 0;

        for (int node : graph.keySet()) {
            if (!visited.contains(node)) {
                bfs(node, graph, visited);
                count++;
            }
        }

        return count;
    }

    private void bfs(int start, Map<Integer, List<Integer>> graph,
                     Set<Integer> visited) {
        Queue<Integer> queue = new LinkedList<>();
        queue.offer(start);
        visited.add(start);

        while (!queue.isEmpty()) {
            int node = queue.poll();

            for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
                if (!visited.contains(neighbor)) {
                    visited.add(neighbor);
                    queue.offer(neighbor);
                }
            }
        }
    }
}

// Grid-based BFS
class GridSolution {
    private static final int[][] DIRECTIONS = {{0,1}, {1,0}, {0,-1}, {-1,0}};

    public int numIslands(int[][] grid) {
        if (grid == null || grid.length == 0) {
            return 0;
        }

        int rows = grid.length;
        int cols = grid[0].length;
        boolean[][] visited = new boolean[rows][cols];
        int count = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1 && !visited[r][c]) {
                    bfs(grid, r, c, visited);
                    count++;
                }
            }
        }

        return count;
    }

    private void bfs(int[][] grid, int startR, int startC,
                     boolean[][] visited) {
        Queue<int[]> queue = new LinkedList<>();
        queue.offer(new int[]{startR, startC});
        visited[startR][startC] = true;

        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            int r = cell[0], c = cell[1];

            for (int[] dir : DIRECTIONS) {
                int nr = r + dir[0];
                int nc = c + dir[1];

                if (nr >= 0 && nr < grid.length &&
                    nc >= 0 && nc < grid[0].length &&
                    !visited[nr][nc] && grid[nr][nc] == 1) {
                    visited[nr][nc] = true;
                    queue.offer(new int[]{nr, nc});
                }
            }
        }
    }
}
```

## Visual Representation

```
BFS Level-by-level Exploration:

Graph:     1 --- 2
           |     |
           3 --- 4

BFS from node 1:
Level 0: [1]
Level 1: [2, 3] (neighbors of 1)
Level 2: [4] (neighbor of 2, 3 already visited)

Queue evolution:
Start: [1]
After 1: [2, 3]
After 2: [3, 4]
After 3: [4]
After 4: []

Grid Example (Distance from source):
Initial:           After BFS from (0,0):
1 1 0 0            0 1 X X
1 1 0 1     →      1 2 X 4
0 0 1 1            X X 3 4

Multi-source BFS (Rotting Oranges):
Minute 0:  R F F    Minute 1:  R R R    Minute 2:  R R R
           F F F               R R F               R R R
           F F F               F F F               R R R

(R = rotten, F = fresh, spread simultaneously)
```

## Problems from Spreadsheet

### 1. LC 542: 01 Matrix
**Difficulty:** Medium

**Problem:** Find distance of nearest 0 for each cell in binary matrix.

**Approach:**
- Multi-source BFS from all 0 cells simultaneously
- Spread outward level by level
- Each level increases distance by 1

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
from collections import deque

def updateMatrix(mat):
    rows, cols = len(mat), len(mat[0])
    queue = deque()
    visited = set()

    # Add all 0 cells as sources
    for r in range(rows):
        for c in range(cols):
            if mat[r][c] == 0:
                queue.append((r, c, 0))
                visited.add((r, c))

    # BFS to update distances
    while queue:
        r, c, dist = queue.popleft()

        for dr, dc in [(0, 1), (1, 0), (0, -1), (-1, 0)]:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols and
                (nr, nc) not in visited):
                visited.add((nr, nc))
                mat[nr][nc] = dist + 1
                queue.append((nr, nc, dist + 1))

    return mat
```

**Java Solution:**
```java
class Solution {
    public int[][] updateMatrix(int[][] mat) {
        int rows = mat.length, cols = mat[0].length;
        Queue<int[]> queue = new LinkedList<>();
        boolean[][] visited = new boolean[rows][cols];

        // Add all 0 cells
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (mat[r][c] == 0) {
                    queue.offer(new int[]{r, c, 0});
                    visited[r][c] = true;
                }
            }
        }

        int[][] dirs = {{0,1}, {1,0}, {0,-1}, {-1,0}};

        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            int r = cell[0], c = cell[1], dist = cell[2];

            for (int[] dir : dirs) {
                int nr = r + dir[0], nc = c + dir[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                    !visited[nr][nc]) {
                    visited[nr][nc] = true;
                    mat[nr][nc] = dist + 1;
                    queue.offer(new int[]{nr, nc, dist + 1});
                }
            }
        }

        return mat;
    }
}
```

---

### 2. LC 994: Rotting Oranges
**Difficulty:** Medium

**Problem:** Every minute, fresh oranges adjacent to rotten orange become rotten. Return minimum minutes until no fresh oranges remain, or -1 if impossible.

**Approach:**
- Multi-source BFS from all initially rotten oranges
- Track time for each level of BFS
- Count remaining fresh oranges

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
from collections import deque

def orangesRotting(grid):
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh_count = 0

    # Find all rotten oranges and count fresh
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c, 0))  # (row, col, time)
            elif grid[r][c] == 1:
                fresh_count += 1

    if fresh_count == 0:
        return 0

    max_time = 0
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    while queue:
        r, c, time = queue.popleft()
        max_time = max(max_time, time)

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols and
                grid[nr][nc] == 1):
                grid[nr][nc] = 2  # Make rotten
                fresh_count -= 1
                queue.append((nr, nc, time + 1))

    return max_time if fresh_count == 0 else -1
```

**Java Solution:**
```java
class Solution {
    public int orangesRotting(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        Queue<int[]> queue = new LinkedList<>();
        int freshCount = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 2) {
                    queue.offer(new int[]{r, c, 0});
                } else if (grid[r][c] == 1) {
                    freshCount++;
                }
            }
        }

        if (freshCount == 0) return 0;

        int maxTime = 0;
        int[][] dirs = {{0,1}, {1,0}, {0,-1}, {-1,0}};

        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            int r = cell[0], c = cell[1], time = cell[2];
            maxTime = Math.max(maxTime, time);

            for (int[] dir : dirs) {
                int nr = r + dir[0], nc = c + dir[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
                    grid[nr][nc] == 1) {
                    grid[nr][nc] = 2;
                    freshCount--;
                    queue.offer(new int[]{nr, nc, time + 1});
                }
            }
        }

        return freshCount == 0 ? maxTime : -1;
    }
}
```

---

### 3. LC 1091: Shortest Path in Binary Matrix
**Difficulty:** Medium

**Problem:** Find shortest clear path from top-left to bottom-right in binary matrix. Can move in 8 directions.

**Approach:**
- BFS from (0, 0)
- Track path length at each cell
- Return length when reaching (n-1, n-1)

**Time Complexity:** O(n^2)
**Space Complexity:** O(n^2)

**Code:**
```python
from collections import deque

def shortestPathBinaryMatrix(grid):
    n = len(grid)

    if grid[0][0] == 1 or grid[n-1][n-1] == 1:
        return -1

    if n == 1:
        return 1

    queue = deque([(0, 0, 1)])  # (row, col, path_length)
    visited = {(0, 0)}

    # 8 directions
    directions = [(0,1), (1,0), (0,-1), (-1,0),
                  (1,1), (1,-1), (-1,1), (-1,-1)]

    while queue:
        r, c, length = queue.popleft()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if nr == n - 1 and nc == n - 1:
                return length + 1

            if (0 <= nr < n and 0 <= nc < n and
                (nr, nc) not in visited and grid[nr][nc] == 0):
                visited.add((nr, nc))
                queue.append((nr, nc, length + 1))

    return -1
```

**Java Solution:**
```java
class Solution {
    public int shortestPathBinaryMatrix(int[][] grid) {
        int n = grid.length;

        if (grid[0][0] == 1 || grid[n-1][n-1] == 1) {
            return -1;
        }

        if (n == 1) return 1;

        Queue<int[]> queue = new LinkedList<>();
        queue.offer(new int[]{0, 0, 1});
        grid[0][0] = 1;  // Mark as visited

        int[][] dirs = {{0,1}, {1,0}, {0,-1}, {-1,0},
                       {1,1}, {1,-1}, {-1,1}, {-1,-1}};

        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            int r = cell[0], c = cell[1], len = cell[2];

            for (int[] dir : dirs) {
                int nr = r + dir[0], nc = c + dir[1];

                if (nr == n - 1 && nc == n - 1) {
                    return len + 1;
                }

                if (nr >= 0 && nr < n && nc >= 0 && nc < n &&
                    grid[nr][nc] == 0) {
                    grid[nr][nc] = 1;  // Mark visited
                    queue.offer(new int[]{nr, nc, len + 1});
                }
            }
        }

        return -1;
    }
}
```

---

## Additional Practice Problems

### 1. LC 1162: As Far from Land as Possible
**Difficulty:** Medium

**Why It's Good Practice:**
- Multi-source BFS from all land cells
- Finding maximum distance
- Good practice with distance tracking

**Code:**
```python
def maxDistance(grid):
    n = len(grid)
    queue = deque()

    # Add all land cells
    for r in range(n):
        for c in range(n):
            if grid[r][c] == 1:
                queue.append((r, c, 0))

    if not queue or len(queue) == n * n:
        return -1

    max_dist = 0
    visited = set((r, c) for r, c, _ in queue)

    while queue:
        r, c, dist = queue.popleft()
        max_dist = max(max_dist, dist)

        for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
            nr, nc = r + dr, c + dc
            if (0 <= nr < n and 0 <= nc < n and
                (nr, nc) not in visited):
                visited.add((nr, nc))
                queue.append((nr, nc, dist + 1))

    return max_dist if max_dist > 0 else -1
```

---

### 2. LC 286: Walls and Gates
**Difficulty:** Medium

**Why It's Good Practice:**
- Multi-source BFS from gates
- Distance calculation in grid
- Similar to 542 but different constraints

**Code:**
```python
def wallsAndGates(rooms):
    if not rooms or not rooms[0]:
        return

    rows, cols = len(rooms), len(rooms[0])
    queue = deque()
    INF = 2147483647

    # Add all gates
    for r in range(rows):
        for c in range(cols):
            if rooms[r][c] == 0:
                queue.append((r, c, 0))

    while queue:
        r, c, dist = queue.popleft()

        for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols and
                rooms[nr][nc] == INF):
                rooms[nr][nc] = dist + 1
                queue.append((nr, nc, dist + 1))
```

---

### 3. LC 1091: Shortest Path in Binary Matrix (Advanced)
**Difficulty:** Medium

**Why It's Good Practice:**
- 8-directional movement
- Path length tracking
- Early termination optimization

---

## Common Pitfalls

1. **Forgetting to mark as visited when adding to queue** - Leads to duplicates
2. **Wrong distance/level tracking** - Track distance with each cell
3. **Not handling multi-source correctly** - All sources should start at same level
4. **Using DFS for shortest path** - BFS is required for shortest path
5. **Modifying grid before checking conditions** - Check before marking visited
6. **Queue vs Deque** - Use deque for O(1) operations on both ends

## Tips and Tricks

1. **BFS Template Structure:**
   ```python
   queue = deque([start])
   visited = {start}

   while queue:
       node = queue.popleft()

       for neighbor in get_neighbors(node):
           if neighbor not in visited:
               visited.add(neighbor)
               queue.append(neighbor)
   ```

2. **Distance Tracking:**
   ```python
   # Method 1: Include distance in queue
   queue.append((node, distance))

   # Method 2: Level-by-level processing
   level = 0
   while queue:
       for _ in range(len(queue)):
           node = queue.popleft()
           # Process node at this level
       level += 1
   ```

3. **Multi-source BFS:**
   ```python
   # Add all sources to queue at once
   queue = deque()
   for source in sources:
       queue.append((source, 0))
       visited.add(source)
   ```

4. **Early Termination:**
   ```python
   if current_node == target:
       return distance
   ```

5. **Level-by-level Processing:**
   ```python
   while queue:
       level_size = len(queue)
       for _ in range(level_size):
           node = queue.popleft()
           # Process all nodes at current level
       level += 1
   ```

## Pattern Variations

### Shortest Distance BFS
```python
def shortest_distance(grid, start, end):
    queue = deque([(start[0], start[1], 0)])
    visited = {start}

    while queue:
        r, c, dist = queue.popleft()

        if (r, c) == end:
            return dist

        for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
            nr, nc = r + dr, c + dc
            if is_valid(nr, nc) and (nr, nc) not in visited:
                visited.add((nr, nc))
                queue.append((nr, nc, dist + 1))

    return -1
```

### Level-by-Level BFS
```python
def level_order_bfs(graph, start):
    queue = deque([start])
    visited = {start}
    levels = []

    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node)

            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

        levels.append(level)

    return levels
```

### Multi-source with Different Starting Times
```python
def multi_source_delayed(grid, sources_with_time):
    """Sources start at different times"""
    import heapq

    pq = []
    for r, c, start_time in sources_with_time:
        heapq.heappush(pq, (start_time, r, c))

    visited = set()

    while pq:
        time, r, c = heapq.heappop(pq)

        if (r, c) in visited:
            continue

        visited.add((r, c))
        grid[r][c] = time

        for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
            nr, nc = r + dr, c + dc
            if is_valid(nr, nc) and (nr, nc) not in visited:
                heapq.heappush(pq, (time + 1, nr, nc))
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic BFS | O(V + E) | O(V) |
| Grid BFS | O(m * n) | O(m * n) |
| Multi-source BFS | O(V + E) | O(V) |
| Shortest Path (unweighted) | O(V + E) | O(V) |
| Level Order Traversal | O(V + E) | O(V) |

## Optimization Techniques

### 1. Bidirectional BFS
```python
# Search from both start and end
def bidirectional_bfs(start, end):
    if start == end:
        return 0

    front = {start}
    back = {end}
    visited_front = {start}
    visited_back = {end}
    distance = 1

    while front and back:
        # Always expand smaller frontier
        if len(front) > len(back):
            front, back = back, front
            visited_front, visited_back = visited_back, visited_front

        next_front = set()
        for node in front:
            for neighbor in get_neighbors(node):
                if neighbor in back:
                    return distance
                if neighbor not in visited_front:
                    visited_front.add(neighbor)
                    next_front.add(neighbor)

        front = next_front
        distance += 1

    return -1
```

### 2. Early Termination
```python
# Stop as soon as target found
if current == target:
    return distance
```

### 3. In-place Visited Marking
```python
# Use grid itself to mark visited
grid[r][c] = -1  # Mark as visited
```

### 4. Pruning
```python
# Skip cells that can't lead to better solution
if current_dist >= best_dist:
    continue
```

## Common Extensions

### BFS with Obstacles
```python
def bfs_with_obstacles(grid, max_obstacles):
    """BFS where you can eliminate up to k obstacles"""
    queue = deque([(0, 0, 0, 0)])  # r, c, dist, obstacles_used
    visited = {(0, 0, 0)}

    while queue:
        r, c, dist, obs = queue.popleft()

        if r == rows - 1 and c == cols - 1:
            return dist

        for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                new_obs = obs + (1 if grid[nr][nc] == 1 else 0)
                if new_obs <= max_obstacles and (nr, nc, new_obs) not in visited:
                    visited.add((nr, nc, new_obs))
                    queue.append((nr, nc, dist + 1, new_obs))

    return -1
```

### Counting Paths
```python
def count_paths_bfs(grid, start, end):
    """Count number of shortest paths"""
    queue = deque([(start, 0)])
    distances = {start: 0}
    counts = {start: 1}

    while queue:
        node, dist = queue.popleft()

        for neighbor in get_neighbors(node):
            if neighbor not in distances:
                distances[neighbor] = dist + 1
                counts[neighbor] = counts[node]
                queue.append((neighbor, dist + 1))
            elif distances[neighbor] == dist + 1:
                counts[neighbor] += counts[node]

    return counts.get(end, 0)
```

## Related Patterns
- Pattern 18: DFS Connected Components (recursive alternative)
- Pattern 29: Bidirectional BFS (optimization for shortest path)
- Pattern 23: Dijkstra's Algorithm (weighted graph shortest path)
- Pattern 21: BFS Topological Sort (directed acyclic graphs)

---

**Next Pattern:** [Pattern 20: DFS Cycle Detection](../Pattern-20-DFS-Cycle-Detection/README.md)
