# Pattern 25: Union-Find (Disjoint Set Union - DSU)

## Overview
Union-Find (also called Disjoint Set Union or DSU) is a data structure that efficiently tracks and merges disjoint sets. It provides near-constant time operations for union (merging sets) and find (determining which set an element belongs to). This pattern is essential for dynamic connectivity problems, cycle detection in undirected graphs, and Kruskal's MST algorithm.

## Key Characteristics
- Efficiently manages disjoint sets
- Two main operations: Find and Union
- Uses path compression for optimization
- Union by rank/size for balanced trees
- Near constant time: O(α(n)) where α is inverse Ackermann
- Time Complexity: O(α(n)) ≈ O(1) per operation
- Space Complexity: O(n)

## When to Use This Pattern
- Connected components in undirected graphs
- Cycle detection in undirected graphs
- Dynamic connectivity queries
- Kruskal's Minimum Spanning Tree
- Finding redundant connections
- Network connectivity problems
- Social network friend groups
- Accounts merge problems

## Template Code

```python
class UnionFind:
    """
    Union-Find with path compression and union by rank
    """
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.count = n  # Number of components

    def find(self, x):
        """Find with path compression"""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x, y):
        """Union by rank"""
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False  # Already in same set

        # Union by rank
        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        self.count -= 1
        return True

    def connected(self, x, y):
        """Check if x and y are in same set"""
        return self.find(x) == self.find(y)

    def get_count(self):
        """Get number of disjoint sets"""
        return self.count


# Alternative: Union by size
class UnionFindSize:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.count = n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        # Union by size
        if self.size[root_x] < self.size[root_y]:
            self.parent[root_x] = root_y
            self.size[root_y] += self.size[root_x]
        else:
            self.parent[root_y] = root_x
            self.size[root_x] += self.size[root_y]

        self.count -= 1
        return True

    def get_size(self, x):
        """Get size of set containing x"""
        return self.size[self.find(x)]


# HashMap-based Union-Find (for non-integer elements)
class UnionFindMap:
    def __init__(self):
        self.parent = {}
        self.rank = {}

    def find(self, x):
        if x not in self.parent:
            self.parent[x] = x
            self.rank[x] = 0
            return x

        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return False

        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        return True
```

```java
class UnionFind {
    private int[] parent;
    private int[] rank;
    private int count;

    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        count = n;

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);  // Path compression
        }
        return parent[x];
    }

    public boolean union(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);

        if (rootX == rootY) {
            return false;
        }

        // Union by rank
        if (rank[rootX] < rank[rootY]) {
            parent[rootX] = rootY;
        } else if (rank[rootX] > rank[rootY]) {
            parent[rootY] = rootX;
        } else {
            parent[rootY] = rootX;
            rank[rootX]++;
        }

        count--;
        return true;
    }

    public boolean connected(int x, int y) {
        return find(x) == find(y);
    }

    public int getCount() {
        return count;
    }
}

// Union by size
class UnionFindSize {
    private int[] parent;
    private int[] size;
    private int count;

    public UnionFindSize(int n) {
        parent = new int[n];
        size = new int[n];
        count = n;

        for (int i = 0; i < n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }

    public boolean union(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);

        if (rootX == rootY) {
            return false;
        }

        if (size[rootX] < size[rootY]) {
            parent[rootX] = rootY;
            size[rootY] += size[rootX];
        } else {
            parent[rootY] = rootX;
            size[rootX] += size[rootY];
        }

        count--;
        return true;
    }

    public int getSize(int x) {
        return size[find(x)];
    }

    public int getCount() {
        return count;
    }
}
```

## Visual Representation

```
Union-Find Operations:

Initial state (n=5):
0  1  2  3  4
↓  ↓  ↓  ↓  ↓
0  1  2  3  4
(Each element is its own parent)

After union(0, 1):
  0
 /
1  2  3  4
(0 and 1 are connected)

After union(2, 3):
  0     2
 /     /
1     3   4

After union(0, 2):
    0
   /|\
  1 2
    |
    3   4

After find(1) with path compression:
  0
 /|\
1 2 3   4
(1 directly points to root)

Path Compression Example:
Before:           After find(4):
  0                  0
  |                 /|\
  1                1 2 3
  |                    |
  2                    4
  |
  3
  |
  4
```

## Problems from Spreadsheet

### 1. LC 200: Number of Islands (Union-Find Solution)
**Difficulty:** Medium

**Problem:** Count number of islands (DFS/BFS alternative).

**Approach:**
- Create Union-Find for all cells
- Union adjacent land cells
- Count unique components

**Time Complexity:** O(m * n * α(m*n))
**Space Complexity:** O(m * n)

**Code:**
```python
class UnionFind:
    def __init__(self, grid):
        m, n = len(grid), len(grid[0])
        self.parent = {}
        self.rank = {}
        self.count = 0

        for i in range(m):
            for j in range(n):
                if grid[i][j] == '1':
                    self.parent[(i, j)] = (i, j)
                    self.rank[(i, j)] = 0
                    self.count += 1

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return

        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        self.count -= 1

def numIslands(grid):
    if not grid or not grid[0]:
        return 0

    m, n = len(grid), len(grid[0])
    uf = UnionFind(grid)

    for i in range(m):
        for j in range(n):
            if grid[i][j] == '1':
                # Union with right and down neighbors
                if j + 1 < n and grid[i][j + 1] == '1':
                    uf.union((i, j), (i, j + 1))
                if i + 1 < m and grid[i + 1][j] == '1':
                    uf.union((i, j), (i + 1, j))

    return uf.count
```

---

### 2. LC 261: Graph Valid Tree
**Difficulty:** Medium

**Problem:** Check if edges form a valid tree (connected + no cycles).

**Approach:**
- Tree has n-1 edges and is connected
- Use Union-Find to detect cycles
- Check if all nodes connected at end

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def validTree(n, edges):
    if len(edges) != n - 1:
        return False

    uf = UnionFind(n)

    for u, v in edges:
        if not uf.union(u, v):
            return False  # Cycle detected

    return uf.get_count() == 1
```

---

### 3. LC 305: Number of Islands II
**Difficulty:** Hard

**Problem:** Add lands one by one, count islands after each addition.

**Approach:**
- Dynamic Union-Find
- After adding land, union with adjacent lands
- Track count after each operation

**Time Complexity:** O(k * α(mn)) where k = operations
**Space Complexity:** O(mn)

**Code:**
```python
def numIslands2(m, n, positions):
    uf = UnionFind(m * n)
    grid = [[0] * n for _ in range(m)]
    result = []

    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    for r, c in positions:
        if grid[r][c] == 1:
            result.append(uf.count)
            continue

        grid[r][c] = 1
        idx = r * n + c
        uf.add(idx)  # Add to Union-Find

        # Union with adjacent lands
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < m and 0 <= nc < n and grid[nr][nc] == 1:
                neighbor_idx = nr * n + nc
                uf.union(idx, neighbor_idx)

        result.append(uf.count)

    return result

class UnionFind:
    def __init__(self, n):
        self.parent = {}
        self.rank = {}
        self.count = 0

    def add(self, x):
        if x not in self.parent:
            self.parent[x] = x
            self.rank[x] = 0
            self.count += 1

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        root_x = self.find(x)
        root_y = self.find(y)

        if root_x == root_y:
            return

        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        self.count -= 1
```

---

### 4. LC 323: Number of Connected Components
**Difficulty:** Medium

**Problem:** Find number of connected components in undirected graph.

**Approach:**
- Initialize Union-Find with n nodes
- Union each edge
- Return component count

**Time Complexity:** O(E * α(V))
**Space Complexity:** O(V)

**Code:**
```python
def countComponents(n, edges):
    uf = UnionFind(n)

    for u, v in edges:
        uf.union(u, v)

    return uf.get_count()
```

---

### 5. LC 547: Number of Provinces (Union-Find)
**Difficulty:** Medium

**Problem:** Find number of provinces from connection matrix.

**Approach:**
- Union all connected cities
- Count unique components

**Time Complexity:** O(n^2)
**Space Complexity:** O(n)

**Code:**
```python
def findCircleNum(isConnected):
    n = len(isConnected)
    uf = UnionFind(n)

    for i in range(n):
        for j in range(i + 1, n):
            if isConnected[i][j] == 1:
                uf.union(i, j)

    return uf.get_count()
```

---

### 6. LC 684: Redundant Connection
**Difficulty:** Medium

**Problem:** Find edge that creates cycle in undirected graph.

**Approach:**
- Process edges in order
- First edge that connects already-connected nodes is redundant
- Union-Find detects this efficiently

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def findRedundantConnection(edges):
    uf = UnionFind(len(edges) + 1)

    for u, v in edges:
        if not uf.union(u, v):
            return [u, v]  # Cycle detected

    return []
```

---

### 7. LC 721: Accounts Merge
**Difficulty:** Medium

**Problem:** Merge accounts belonging to same person based on email overlap.

**Approach:**
- Union emails that belong to same account
- Group emails by component
- Return merged accounts

**Time Complexity:** O(n * k * α(n)) where k = emails per account
**Space Complexity:** O(n * k)

**Code:**
```python
def accountsMerge(accounts):
    uf = UnionFindMap()
    email_to_name = {}

    # Union all emails in same account
    for account in accounts:
        name = account[0]
        first_email = account[1]

        for email in account[1:]:
            email_to_name[email] = name
            uf.union(first_email, email)

    # Group emails by component
    components = {}
    for email in email_to_name:
        root = uf.find(email)
        if root not in components:
            components[root] = []
        components[root].append(email)

    # Build result
    result = []
    for emails in components.values():
        name = email_to_name[emails[0]]
        result.append([name] + sorted(emails))

    return result
```

---

### 8. LC 737: Sentence Similarity II
**Difficulty:** Medium

**Problem:** Check if words are similar through transitive similar pairs.

**Approach:**
- Union all similar word pairs
- Check if words in same component

**Time Complexity:** O(n + p) where p = pairs
**Space Complexity:** O(p)

**Code:**
```python
def areSentencesSimilarTwo(words1, words2, pairs):
    if len(words1) != len(words2):
        return False

    uf = UnionFindMap()

    for w1, w2 in pairs:
        uf.union(w1, w2)

    for w1, w2 in zip(words1, words2):
        if w1 != w2 and uf.find(w1) != uf.find(w2):
            return False

    return True
```

---

### 9. LC 947: Most Stones Removed
**Difficulty:** Medium

**Problem:** Remove stones where stone shares row or column with another stone.

**Approach:**
- Union stones in same row/column
- Stones removed = total - number of components

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def removeStones(stones):
    uf = UnionFindMap()

    for x, y in stones:
        # Union row and column (use different keys)
        uf.union(('r', x), ('c', y))

    # Count unique components
    components = len(set(uf.find(('r', x)) for x, y in stones))

    return len(stones) - components
```

---

### 10. LC 952: Largest Component Size by Common Factor
**Difficulty:** Hard

**Problem:** Find size of largest component where nodes connected if they share common factor > 1.

**Approach:**
- Union numbers sharing prime factors
- Track component sizes
- Return maximum

**Time Complexity:** O(n * √m) where m = max number
**Space Complexity:** O(n + √m)

**Code:**
```python
def largestComponentSize(nums):
    uf = UnionFind(max(nums) + 1)

    def get_primes(n):
        """Get all prime factors of n"""
        factors = []
        d = 2
        while d * d <= n:
            if n % d == 0:
                factors.append(d)
                while n % d == 0:
                    n //= d
            d += 1
        if n > 1:
            factors.append(n)
        return factors

    # Union numbers with their prime factors
    for num in nums:
        primes = get_primes(num)
        for prime in primes:
            uf.union(num, prime)

    # Count component sizes
    from collections import Counter
    count = Counter(uf.find(num) for num in nums)

    return max(count.values())
```

---

### 11. LC 959: Regions Cut By Slashes
**Difficulty:** Medium

**Problem:** Count regions in grid divided by slashes.

**Approach:**
- Divide each cell into 4 triangles
- Union triangles based on slashes
- Count components

**Time Complexity:** O(n^2)
**Space Complexity:** O(n^2)

**Code:**
```python
def regionsBySlashes(grid):
    n = len(grid)
    uf = UnionFind(4 * n * n)

    for r in range(n):
        for c in range(n):
            base = 4 * (r * n + c)

            # Union triangles within cell
            if grid[r][c] == '/':
                uf.union(base + 0, base + 3)
                uf.union(base + 1, base + 2)
            elif grid[r][c] == '\\':
                uf.union(base + 0, base + 1)
                uf.union(base + 2, base + 3)
            else:  # ' '
                uf.union(base + 0, base + 1)
                uf.union(base + 1, base + 2)
                uf.union(base + 2, base + 3)

            # Union with neighbors
            if r > 0:  # Top
                uf.union(base + 0, 4 * ((r-1) * n + c) + 2)
            if c > 0:  # Left
                uf.union(base + 3, 4 * (r * n + (c-1)) + 1)

    return uf.get_count()
```

---

### 12. LC 1101: Earliest Moment When Everyone Becomes Friends
**Difficulty:** Medium

**Problem:** Find first time when all people are connected.

**Approach:**
- Sort logs by timestamp
- Union friendships in order
- Return timestamp when count becomes 1

**Time Complexity:** O(n log n + e)
**Space Complexity:** O(n)

**Code:**
```python
def earliestAcq(logs, n):
    logs.sort()  # Sort by timestamp
    uf = UnionFind(n)

    for timestamp, x, y in logs:
        uf.union(x, y)

        if uf.get_count() == 1:
            return timestamp

    return -1  # Not all connected
```

---

## Additional Practice Problems

### 1. LC 685: Redundant Connection II
**Difficulty:** Hard

**Why It's Good Practice:**
- Directed graph variant
- More complex cycle detection
- Multiple edge cases

---

### 2. LC 990: Satisfiability of Equality Equations
**Difficulty:** Medium

**Why It's Good Practice:**
- Union for equalities
- Check inequalities against components
- Good logical problem

**Code:**
```python
def equationsPossible(equations):
    uf = UnionFind(26)

    # Union all equalities
    for eq in equations:
        if eq[1] == '=':
            x = ord(eq[0]) - ord('a')
            y = ord(eq[3]) - ord('a')
            uf.union(x, y)

    # Check inequalities
    for eq in equations:
        if eq[1] == '!':
            x = ord(eq[0]) - ord('a')
            y = ord(eq[3]) - ord('a')
            if uf.connected(x, y):
                return False

    return True
```

---

### 3. LC 1202: Smallest String With Swaps
**Difficulty:** Medium

**Why It's Good Practice:**
- Grouping by components
- Sorting within components
- Good application of Union-Find

---

## Common Pitfalls

1. **Not using path compression** - Leads to O(n) find operations
2. **Not using union by rank/size** - Creates unbalanced trees
3. **Forgetting to initialize parent** - Must set parent[i] = i
4. **Mixing up find and union** - Find first, then union roots
5. **Not checking if already connected** - Wastes operations
6. **Integer keys only** - Use HashMap for non-integer elements

## Tips and Tricks

1. **Basic Template:**
   ```python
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
   ```

2. **Component Counting:**
   ```python
   # Initialize count = n
   # Decrease on successful union
   if union(x, y):
       count -= 1
   ```

3. **Cycle Detection:**
   ```python
   for u, v in edges:
       if not uf.union(u, v):
           return [u, v]  # Cycle edge
   ```

4. **Grid to 1D:**
   ```python
   # Convert (r, c) to single index
   idx = r * cols + c
   ```

5. **Component Sizes:**
   ```python
   sizes = {}
   for i in range(n):
       root = uf.find(i)
       sizes[root] = sizes.get(root, 0) + 1
   ```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Find (with path compression) | O(α(n)) | O(1) |
| Union (with rank/size) | O(α(n)) | O(1) |
| Connected | O(α(n)) | O(1) |
| Initialization | O(n) | O(n) |

α(n) is inverse Ackermann function, effectively constant for all practical purposes.

## Related Patterns
- Pattern 18: DFS Connected Components (alternative approach)
- Pattern 20: DFS Cycle Detection (alternative for cycle detection)
- Pattern 28: Minimum Spanning Tree (Kruskal's uses Union-Find)
- Pattern 19: BFS Connected Components (alternative approach)

---

**Next Pattern:** [Pattern 26: Strongly Connected Components](../Pattern-26-Strongly-Connected-Components/README.md)
