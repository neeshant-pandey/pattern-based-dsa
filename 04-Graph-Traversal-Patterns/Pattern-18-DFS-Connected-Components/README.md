# Pattern 18: DFS Connected Components

## Overview
DFS Connected Components pattern uses Depth-First Search to identify and process connected components in a graph. A connected component is a maximal set of vertices where every pair is connected through some path. This pattern is fundamental for understanding graph structure and solving partition-based graph problems.

## Key Characteristics
- Uses DFS to explore all reachable nodes from a starting point
- Marks visited nodes to avoid revisiting
- Counts or processes separate components
- Works on both directed and undirected graphs
- Time Complexity: O(V + E) where V = vertices, E = edges
- Space Complexity: O(V) for visited set and recursion stack

## When to Use This Pattern
- Finding number of connected regions/islands
- Identifying isolated groups in a network
- Graph coloring problems
- Flood fill algorithms
- Determining if nodes belong to same component
- Partitioning graphs into disconnected pieces

## Template Code

```python
def dfs_connected_components(graph):
    """
    Template for finding connected components using DFS
    graph: adjacency list representation
    """
    visited = set()
    components = []

    def dfs(node, component):
        """DFS to explore one component"""
        if node in visited:
            return

        visited.add(node)
        component.append(node)

        # Visit all neighbors
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                dfs(neighbor, component)

    # Process all nodes
    for node in graph:
        if node not in visited:
            component = []
            dfs(node, component)
            components.append(component)

    return components

# Grid-based DFS (common variant)
def dfs_grid(grid):
    """DFS on 2D grid"""
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    visited = set()
    count = 0

    def dfs(r, c):
        """DFS from cell (r, c)"""
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            (r, c) in visited or grid[r][c] == 0):
            return

        visited.add((r, c))

        # Visit 4 neighbors
        directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
        for dr, dc in directions:
            dfs(r + dr, c + dc)

    # Count components
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1 and (r, c) not in visited:
                dfs(r, c)
                count += 1

    return count
```

```java
class Solution {
    private Set<Integer> visited;
    private Map<Integer, List<Integer>> graph;

    public int countComponents(Map<Integer, List<Integer>> graph) {
        this.graph = graph;
        this.visited = new HashSet<>();
        int count = 0;

        for (int node : graph.keySet()) {
            if (!visited.contains(node)) {
                dfs(node);
                count++;
            }
        }

        return count;
    }

    private void dfs(int node) {
        if (visited.contains(node)) {
            return;
        }

        visited.add(node);

        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                dfs(neighbor);
            }
        }
    }
}

// Grid-based DFS
class GridSolution {
    private int rows, cols;
    private boolean[][] visited;

    public int numIslands(int[][] grid) {
        if (grid == null || grid.length == 0) {
            return 0;
        }

        rows = grid.length;
        cols = grid[0].length;
        visited = new boolean[rows][cols];
        int count = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1 && !visited[r][c]) {
                    dfs(grid, r, c);
                    count++;
                }
            }
        }

        return count;
    }

    private void dfs(int[][] grid, int r, int c) {
        if (r < 0 || r >= rows || c < 0 || c >= cols ||
            visited[r][c] || grid[r][c] == 0) {
            return;
        }

        visited[r][c] = true;

        // Visit 4 neighbors
        dfs(grid, r + 1, c);
        dfs(grid, r - 1, c);
        dfs(grid, r, c + 1);
        dfs(grid, r, c - 1);
    }
}
```

## Visual Representation

```
Graph Example:
    1 --- 2
    |     |
    3     4

    5 --- 6

    7

Components found by DFS:
Component 1: [1, 2, 3, 4]
Component 2: [5, 6]
Component 3: [7]

DFS Traversal from node 1:
1 → visit neighbors [2, 3]
  2 → visit neighbors [1, 4]
    4 → visit neighbors [2]
      (4's neighbors already visited)
  3 → visit neighbors [1]
    (3's neighbors already visited)

Grid Example (Islands):
1 1 0 0 0
1 1 0 0 1
0 0 0 1 1
0 0 0 0 0

DFS finds 2 islands:
Island 1: cells (0,0), (0,1), (1,0), (1,1)
Island 2: cells (1,4), (2,3), (2,4)
```

## Problems from Spreadsheet

### 1. LC 130: Surrounded Regions
**Difficulty:** Medium

**Problem:** Flip all 'O's surrounded by 'X's to 'X's. 'O's on border and connected to border are not surrounded.

**Approach:**
- DFS from all border 'O's to mark safe regions
- Any 'O' not marked as safe is surrounded
- Flip all surrounded 'O's to 'X'

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
def solve(board):
    if not board or not board[0]:
        return

    rows, cols = len(board), len(board[0])

    def dfs(r, c):
        """Mark border-connected O's as safe"""
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            board[r][c] != 'O'):
            return

        board[r][c] = 'S'  # Mark as safe

        # Visit 4 neighbors
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    # DFS from all border O's
    for r in range(rows):
        dfs(r, 0)
        dfs(r, cols - 1)

    for c in range(cols):
        dfs(0, c)
        dfs(rows - 1, c)

    # Flip surrounded O's to X, restore safe O's
    for r in range(rows):
        for c in range(cols):
            if board[r][c] == 'O':
                board[r][c] = 'X'
            elif board[r][c] == 'S':
                board[r][c] = 'O'
```

---

### 2. LC 200: Number of Islands
**Difficulty:** Medium

**Problem:** Count number of islands in a 2D grid. Island is surrounded by water and formed by connecting adjacent lands.

**Approach:**
- Iterate through grid
- When land cell found, DFS to mark entire island
- Increment island count
- Continue until all cells processed

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n) for recursion stack

**Code:**
```python
def numIslands(grid):
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    count = 0

    def dfs(r, c):
        """Mark entire island as visited"""
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            grid[r][c] != '1'):
            return

        grid[r][c] = '0'  # Mark as visited

        # Visit 4 neighbors
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                dfs(r, c)
                count += 1

    return count
```

---

### 3. LC 417: Pacific Atlantic Water Flow
**Difficulty:** Medium

**Problem:** Find cells where water can flow to both Pacific and Atlantic oceans. Water flows to adjacent cells with equal or lower height.

**Approach:**
- DFS from Pacific border (top, left) to find Pacific-reachable cells
- DFS from Atlantic border (bottom, right) to find Atlantic-reachable cells
- Return intersection of both sets

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
def pacificAtlantic(heights):
    if not heights or not heights[0]:
        return []

    rows, cols = len(heights), len(heights[0])
    pacific = set()
    atlantic = set()

    def dfs(r, c, visited):
        """DFS to mark reachable cells"""
        if (r, c) in visited:
            return

        visited.add((r, c))

        directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if (0 <= nr < rows and 0 <= nc < cols and
                heights[nr][nc] >= heights[r][c]):
                dfs(nr, nc, visited)

    # DFS from Pacific borders
    for r in range(rows):
        dfs(r, 0, pacific)
    for c in range(cols):
        dfs(0, c, pacific)

    # DFS from Atlantic borders
    for r in range(rows):
        dfs(r, cols - 1, atlantic)
    for c in range(cols):
        dfs(rows - 1, c, atlantic)

    # Return intersection
    return list(pacific & atlantic)
```

---

### 4. LC 547: Number of Provinces
**Difficulty:** Medium

**Problem:** Find number of provinces. Province is group of directly or indirectly connected cities.

**Approach:**
- Build adjacency list from connection matrix
- DFS to mark all cities in each province
- Count number of DFS calls needed

**Time Complexity:** O(n^2)
**Space Complexity:** O(n)

**Code:**
```python
def findCircleNum(isConnected):
    n = len(isConnected)
    visited = set()
    count = 0

    def dfs(city):
        """Visit all cities in this province"""
        if city in visited:
            return

        visited.add(city)

        for neighbor in range(n):
            if isConnected[city][neighbor] == 1 and neighbor not in visited:
                dfs(neighbor)

    for city in range(n):
        if city not in visited:
            dfs(city)
            count += 1

    return count
```

---

### 5. LC 695: Max Area of Island
**Difficulty:** Medium

**Problem:** Find maximum area of an island in the grid.

**Approach:**
- DFS to explore each island
- Count cells in current island
- Track maximum area seen

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
def maxAreaOfIsland(grid):
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    visited = set()
    max_area = 0

    def dfs(r, c):
        """Return area of island starting from (r, c)"""
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            (r, c) in visited or grid[r][c] == 0):
            return 0

        visited.add((r, c))
        area = 1

        # Add area from all 4 neighbors
        directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
        for dr, dc in directions:
            area += dfs(r + dr, c + dc)

        return area

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1 and (r, c) not in visited:
                max_area = max(max_area, dfs(r, c))

    return max_area
```

---

### 6. LC 733: Flood Fill
**Difficulty:** Easy

**Problem:** Perform flood fill starting from given pixel, changing connected pixels of same color to new color.

**Approach:**
- DFS from starting pixel
- Change color of current pixel
- Recursively fill neighbors with same original color

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
def floodFill(image, sr, sc, color):
    if image[sr][sc] == color:
        return image

    original_color = image[sr][sc]
    rows, cols = len(image), len(image[0])

    def dfs(r, c):
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            image[r][c] != original_color):
            return

        image[r][c] = color

        # Fill 4 neighbors
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    dfs(sr, sc)
    return image
```

---

### 7. LC 841: Keys and Rooms
**Difficulty:** Medium

**Problem:** Can visit all rooms? Start in room 0, each room contains keys to other rooms.

**Approach:**
- DFS from room 0
- Mark visited rooms
- Check if all rooms visited

**Time Complexity:** O(n + e) where e = total keys
**Space Complexity:** O(n)

**Code:**
```python
def canVisitAllRooms(rooms):
    visited = set()

    def dfs(room):
        if room in visited:
            return

        visited.add(room)

        for key in rooms[room]:
            dfs(key)

    dfs(0)
    return len(visited) == len(rooms)
```

---

### 8. LC 1020: Number of Enclaves
**Difficulty:** Medium

**Problem:** Count land cells that cannot walk off boundary.

**Approach:**
- DFS from all boundary land cells to mark reachable cells
- Count remaining land cells

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
def numEnclaves(grid):
    rows, cols = len(grid), len(grid[0])

    def dfs(r, c):
        """Mark boundary-connected land"""
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            grid[r][c] != 1):
            return

        grid[r][c] = 0

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    # Remove boundary-connected land
    for r in range(rows):
        dfs(r, 0)
        dfs(r, cols - 1)

    for c in range(cols):
        dfs(0, c)
        dfs(rows - 1, c)

    # Count remaining land
    return sum(sum(row) for row in grid)
```

---

### 9. LC 1254: Number of Closed Islands
**Difficulty:** Medium

**Problem:** Count closed islands (islands not touching boundary).

**Approach:**
- DFS from boundary to mark open islands
- Count remaining islands

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
def closedIsland(grid):
    rows, cols = len(grid), len(grid[0])

    def dfs(r, c):
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            grid[r][c] != 0):
            return

        grid[r][c] = 1  # Mark as visited

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    # Remove boundary-connected islands
    for r in range(rows):
        dfs(r, 0)
        dfs(r, cols - 1)

    for c in range(cols):
        dfs(0, c)
        dfs(rows - 1, c)

    # Count closed islands
    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 0:
                dfs(r, c)
                count += 1

    return count
```

---

### 10. LC 1905: Count Sub Islands
**Difficulty:** Medium

**Problem:** Island in grid2 is sub-island if all its cells are also in grid1.

**Approach:**
- DFS each island in grid2
- Check if all cells exist in grid1
- Count valid sub-islands

**Time Complexity:** O(m * n)
**Space Complexity:** O(m * n)

**Code:**
```python
def countSubIslands(grid1, grid2):
    rows, cols = len(grid1), len(grid1[0])
    count = 0

    def dfs(r, c):
        """Returns True if island is sub-island"""
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            grid2[r][c] != 1):
            return True

        grid2[r][c] = 0  # Mark visited

        is_sub = grid1[r][c] == 1  # Check if valid

        # Check all 4 neighbors
        is_sub &= dfs(r + 1, c)
        is_sub &= dfs(r - 1, c)
        is_sub &= dfs(r, c + 1)
        is_sub &= dfs(r, c - 1)

        return is_sub

    for r in range(rows):
        for c in range(cols):
            if grid2[r][c] == 1:
                if dfs(r, c):
                    count += 1

    return count
```

---

### 11. LC 2101: Detonate Maximum Bombs
**Difficulty:** Medium

**Problem:** Find maximum bombs that can be detonated by triggering one bomb. Bomb detonates all bombs in its range, causing chain reaction.

**Approach:**
- Build graph where edge exists if bomb i can detonate bomb j
- Try detonating each bomb, DFS to count chain reaction
- Return maximum

**Time Complexity:** O(n^3)
**Space Complexity:** O(n^2)

**Code:**
```python
def maximumDetonation(bombs):
    n = len(bombs)

    # Build graph
    graph = [[] for _ in range(n)]
    for i in range(n):
        x1, y1, r1 = bombs[i]
        for j in range(n):
            if i != j:
                x2, y2, r2 = bombs[j]
                # Check if bomb i can detonate bomb j
                dist_sq = (x1 - x2) ** 2 + (y1 - y2) ** 2
                if dist_sq <= r1 ** 2:
                    graph[i].append(j)

    def dfs(bomb, visited):
        """Count bombs detonated from this bomb"""
        if bomb in visited:
            return 0

        visited.add(bomb)
        count = 1

        for neighbor in graph[bomb]:
            count += dfs(neighbor, visited)

        return count

    max_bombs = 0
    for i in range(n):
        max_bombs = max(max_bombs, dfs(i, set()))

    return max_bombs
```

---

## Additional Practice Problems

### 1. LC 323: Number of Connected Components in Undirected Graph
**Difficulty:** Medium

**Why It's Good Practice:**
- Classic connected components problem
- Works with edge list representation
- Good for understanding graph construction

**Code:**
```python
def countComponents(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    count = 0

    def dfs(node):
        if node in visited:
            return
        visited.add(node)
        for neighbor in graph[node]:
            dfs(neighbor)

    for i in range(n):
        if i not in visited:
            dfs(i)
            count += 1

    return count
```

---

### 2. LC 1905: Count Sub Islands (Advanced)
**Difficulty:** Medium

**Why It's Good Practice:**
- Multi-grid comparison
- Complex condition checking during DFS
- Good for handling multiple constraints

---

### 3. LC 827: Making A Large Island
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced connected components
- Requires tracking component sizes
- Good optimization practice

**Code:**
```python
def largestIsland(grid):
    n = len(grid)
    island_id = 2  # Start from 2 (0 is water, 1 is unprocessed land)
    island_sizes = {}

    def dfs(r, c, island_id):
        """Mark island and return size"""
        if (r < 0 or r >= n or c < 0 or c >= n or
            grid[r][c] != 1):
            return 0

        grid[r][c] = island_id
        size = 1

        for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
            size += dfs(r + dr, c + dc, island_id)

        return size

    # Mark all islands with unique IDs and record sizes
    for r in range(n):
        for c in range(n):
            if grid[r][c] == 1:
                size = dfs(r, c, island_id)
                island_sizes[island_id] = size
                island_id += 1

    max_size = max(island_sizes.values()) if island_sizes else 0

    # Try changing each water to land
    for r in range(n):
        for c in range(n):
            if grid[r][c] == 0:
                # Find unique neighboring islands
                neighbors = set()
                for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < n and 0 <= nc < n and grid[nr][nc] > 1:
                        neighbors.add(grid[nr][nc])

                # Calculate new island size
                new_size = 1 + sum(island_sizes[iid] for iid in neighbors)
                max_size = max(max_size, new_size)

    return max_size
```

---

## Common Pitfalls

1. **Not marking nodes as visited** - Leads to infinite recursion
2. **Wrong boundary conditions** - Off-by-one errors in grid bounds
3. **Modifying original grid carelessly** - May need to preserve original
4. **Stack overflow** - For very large grids, use iterative DFS
5. **4-directional vs 8-directional** - Check problem requirements
6. **Forgetting to check all starting points** - Must try all unvisited nodes

## Tips and Tricks

1. **Visited tracking options:**
   ```python
   # Option 1: Separate set
   visited = set()

   # Option 2: Modify grid in-place
   grid[r][c] = 0  # or different marker

   # Option 3: Visited matrix
   visited = [[False] * cols for _ in range(rows)]
   ```

2. **Direction arrays:**
   ```python
   # 4 directions
   directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

   # 8 directions
   directions = [(0,1), (1,0), (0,-1), (-1,0),
                 (1,1), (1,-1), (-1,1), (-1,-1)]
   ```

3. **Boundary DFS pattern:**
   ```python
   # Process all borders
   for r in range(rows):
       dfs(r, 0)  # left
       dfs(r, cols - 1)  # right

   for c in range(cols):
       dfs(0, c)  # top
       dfs(rows - 1, c)  # bottom
   ```

4. **Component size tracking:**
   ```python
   def dfs(node):
       visited.add(node)
       size = 1
       for neighbor in graph[node]:
           if neighbor not in visited:
               size += dfs(neighbor)
       return size
   ```

5. **Iterative DFS (avoid stack overflow):**
   ```python
   def dfs_iterative(start):
       stack = [start]
       visited = set([start])

       while stack:
           node = stack.pop()
           for neighbor in graph[node]:
               if neighbor not in visited:
                   visited.add(neighbor)
                   stack.append(neighbor)
   ```

## Pattern Variations

### Count Components
```python
def count_components(graph):
    visited = set()
    count = 0

    def dfs(node):
        if node in visited:
            return
        visited.add(node)
        for neighbor in graph[node]:
            dfs(neighbor)

    for node in graph:
        if node not in visited:
            dfs(node)
            count += 1

    return count
```

### Find Largest Component
```python
def largest_component(graph):
    visited = set()
    max_size = 0

    def dfs(node):
        if node in visited:
            return 0
        visited.add(node)
        size = 1
        for neighbor in graph[node]:
            size += dfs(neighbor)
        return size

    for node in graph:
        if node not in visited:
            max_size = max(max_size, dfs(node))

    return max_size
```

### Color Components
```python
def color_components(graph):
    colors = {}
    color_id = 0

    def dfs(node, color):
        if node in colors:
            return
        colors[node] = color
        for neighbor in graph[node]:
            dfs(neighbor, color)

    for node in graph:
        if node not in colors:
            dfs(node, color_id)
            color_id += 1

    return colors
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| DFS on Graph | O(V + E) | O(V) |
| DFS on Grid | O(m * n) | O(m * n) |
| Count Components | O(V + E) | O(V) |
| Find All Components | O(V + E) | O(V) |
| Component Sizes | O(V + E) | O(V) |

## Optimization Techniques

### 1. In-place Modification
```python
# Instead of visited set, modify grid
def dfs(r, c):
    if grid[r][c] != '1':
        return
    grid[r][c] = '0'  # Mark as visited
    # Continue DFS
```

### 2. Early Termination
```python
# If looking for any component of size k
if current_size >= k:
    return True
```

### 3. Iterative DFS
```python
# Use explicit stack to avoid recursion limit
stack = [start]
while stack:
    node = stack.pop()
    # Process node
    stack.extend(unvisited_neighbors)
```

### 4. Multi-source DFS
```python
# Start DFS from multiple sources simultaneously
for source in sources:
    if source not in visited:
        dfs(source)
```

## Common Extensions

### Multi-colored Components
```python
def multi_color_components(grid):
    """Find components for each color"""
    color_components = {}
    visited = set()

    def dfs(r, c, color):
        if (r, c) in visited or grid[r][c] != color:
            return 0
        visited.add((r, c))
        count = 1
        for dr, dc in [(0,1), (1,0), (0,-1), (-1,0)]:
            count += dfs(r + dr, c + dc, color)
        return count

    # Implementation continues...
```

### Component Metadata
```python
def analyze_components(graph):
    """Collect detailed component information"""
    components = []
    visited = set()

    def dfs(node, component_info):
        if node in visited:
            return
        visited.add(node)
        component_info['nodes'].append(node)
        component_info['size'] += 1
        component_info['edges'] += len(graph[node])

        for neighbor in graph[node]:
            dfs(neighbor, component_info)

    for node in graph:
        if node not in visited:
            info = {'nodes': [], 'size': 0, 'edges': 0}
            dfs(node, info)
            components.append(info)

    return components
```

## Related Patterns
- Pattern 19: BFS Connected Components (alternative approach)
- Pattern 25: Union-Find DSU (more efficient for some component problems)
- Pattern 20: DFS Cycle Detection (extends connected components)
- Pattern 26: Strongly Connected Components (directed graph variant)

---

**Next Pattern:** [Pattern 19: BFS Connected Components](../Pattern-19-BFS-Connected-Components/README.md)
