# Pattern 37: Unique Paths on Grid

## Overview
The Unique Paths on Grid pattern uses 2D dynamic programming to solve problems involving movement through a grid. The classic problem counts paths from top-left to bottom-right with constraints. This pattern extends to obstacle avoidance, minimum path sum, maximum squares, and other grid optimization problems.

## Key Characteristics
- **State Definition:** `dp[i][j]` = solution at cell (i,j)
- **Movement constraints:** Usually only right and down (or 4/8 directions)
- **Build from previous cells:** Current cell depends on neighbors
- **Grid initialization:** First row and first column often need special handling
- **Time Complexity:** O(m × n) for m×n grid
- **Space Complexity:** O(m × n) or O(n) with optimization

## When to Use This Pattern
- Counting unique paths in a grid
- Finding minimum/maximum path sum
- Grid traversal with obstacles
- Matrix optimization problems (largest square, etc.)
- Robot movement problems
- Minimum falling path problems

## DP State Definition and Transitions

### Unique Paths (Count)
```
State: dp[i][j] = number of paths to reach (i,j) from (0,0)
Transition: dp[i][j] = dp[i-1][j] + dp[i][j-1]
           (come from top or left)
Base Case: dp[0][j] = 1, dp[i][0] = 1 (one way along edges)
Result: dp[m-1][n-1]
```

### Minimum Path Sum
```
State: dp[i][j] = minimum sum to reach (i,j)
Transition: dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])
Base Case: dp[0][0] = grid[0][0]
Result: dp[m-1][n-1]
```

### With Obstacles
```
State: dp[i][j] = number of paths (0 if obstacle)
Transition: if obstacle: dp[i][j] = 0
           else: dp[i][j] = dp[i-1][j] + dp[i][j-1]
```

## Template Code

### Bottom-Up (Tabulation) - Unique Paths

```python
def unique_paths(m, n):
    """
    Count unique paths in m×n grid
    """
    dp = [[0] * n for _ in range(m)]

    # Initialize first row and column
    for i in range(m):
        dp[i][0] = 1
    for j in range(n):
        dp[0][j] = 1

    # Fill table
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]

    return dp[m-1][n-1]
```

```java
public int uniquePaths(int m, int n) {
    int[][] dp = new int[m][n];

    // Initialize edges
    for (int i = 0; i < m; i++) {
        dp[i][0] = 1;
    }
    for (int j = 0; j < n; j++) {
        dp[0][j] = 1;
    }

    // Fill table
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
        }
    }

    return dp[m-1][n-1];
}
```

### Space-Optimized (1D)

```python
def unique_paths_optimized(m, n):
    """
    Space-optimized to O(n)
    """
    dp = [1] * n  # First row all 1s

    for i in range(1, m):
        for j in range(1, n):
            dp[j] += dp[j-1]

    return dp[n-1]
```

```java
public int uniquePaths(int m, int n) {
    int[] dp = new int[n];
    Arrays.fill(dp, 1);

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[j] += dp[j-1];
        }
    }

    return dp[n-1];
}
```

## Problems from Spreadsheet

### 1. LC 62: Unique Paths
**Difficulty:** Medium

**Problem:** Count unique paths from top-left to bottom-right in m×n grid (can only move right or down).

**DP State Definition:**
- `dp[i][j]` = number of unique paths to reach (i,j)

**Transition Equation:**
```
dp[i][j] = dp[i-1][j] + dp[i][j-1]
Base: dp[0][j] = 1, dp[i][0] = 1
```

**DP Table Example (3×3):**
```
Grid:
[S, ., .]
[., ., .]
[., ., E]

DP Table:
[1, 1, 1]
[1, 2, 3]
[1, 3, 6]

Each cell = paths from top + paths from left
dp[2][2] = 6 unique paths
```

**Python Solution:**
```python
def uniquePaths(m, n):
    dp = [[1] * n for _ in range(m)]

    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]

    return dp[m-1][n-1]
```

**Java Solution:**
```java
public int uniquePaths(int m, int n) {
    int[][] dp = new int[m][n];

    for (int i = 0; i < m; i++) {
        dp[i][0] = 1;
    }
    for (int j = 0; j < n; j++) {
        dp[0][j] = 1;
    }

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
        }
    }

    return dp[m-1][n-1];
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n) or O(n) optimized

---

### 2. LC 63: Unique Paths II
**Difficulty:** Medium

**Problem:** Same as Unique Paths but with obstacles (marked as 1).

**DP State Definition:**
- `dp[i][j]` = 0 if obstacle, else paths to reach (i,j)

**Transition Equation:**
```
if obstacleGrid[i][j] == 1:
  dp[i][j] = 0
else:
  dp[i][j] = dp[i-1][j] + dp[i][j-1]
```

**DP Table Example:**
```
Grid (0=free, 1=obstacle):
[0, 0, 0]
[0, 1, 0]
[0, 0, 0]

DP Table:
[1, 1, 1]
[1, 0, 1]
[1, 1, 2]

Can't pass through [1][1], so only 2 paths total
```

**Python Solution:**
```python
def uniquePathsWithObstacles(obstacleGrid):
    if not obstacleGrid or obstacleGrid[0][0] == 1:
        return 0

    m, n = len(obstacleGrid), len(obstacleGrid[0])
    dp = [[0] * n for _ in range(m)]

    # Initialize start
    dp[0][0] = 1

    # Initialize first column
    for i in range(1, m):
        dp[i][0] = dp[i-1][0] if obstacleGrid[i][0] == 0 else 0

    # Initialize first row
    for j in range(1, n):
        dp[0][j] = dp[0][j-1] if obstacleGrid[0][j] == 0 else 0

    # Fill table
    for i in range(1, m):
        for j in range(1, n):
            if obstacleGrid[i][j] == 1:
                dp[i][j] = 0
            else:
                dp[i][j] = dp[i-1][j] + dp[i][j-1]

    return dp[m-1][n-1]
```

**Java Solution:**
```java
public int uniquePathsWithObstacles(int[][] obstacleGrid) {
    if (obstacleGrid[0][0] == 1) return 0;

    int m = obstacleGrid.length, n = obstacleGrid[0].length;
    int[][] dp = new int[m][n];

    dp[0][0] = 1;

    for (int i = 1; i < m; i++) {
        dp[i][0] = (obstacleGrid[i][0] == 0) ? dp[i-1][0] : 0;
    }
    for (int j = 1; j < n; j++) {
        dp[0][j] = (obstacleGrid[0][j] == 0) ? dp[0][j-1] : 0;
    }

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            if (obstacleGrid[i][j] == 1) {
                dp[i][j] = 0;
            } else {
                dp[i][j] = dp[i-1][j] + dp[i][j-1];
            }
        }
    }

    return dp[m-1][n-1];
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

### 3. LC 64: Minimum Path Sum
**Difficulty:** Medium

**Problem:** Find minimum sum path from top-left to bottom-right.

**DP State Definition:**
- `dp[i][j]` = minimum path sum to reach (i,j)

**Transition Equation:**
```
dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])
Base: dp[0][0] = grid[0][0]
```

**DP Table Example:**
```
Grid:
[1, 3, 1]
[1, 5, 1]
[4, 2, 1]

DP Table:
[1, 4, 5]
[2, 7, 6]
[6, 8, 7]

Path: 1→3→1→1→1 = 7
```

**Python Solution:**
```python
def minPathSum(grid):
    if not grid:
        return 0

    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]

    dp[0][0] = grid[0][0]

    # Initialize first row
    for j in range(1, n):
        dp[0][j] = dp[0][j-1] + grid[0][j]

    # Initialize first column
    for i in range(1, m):
        dp[i][0] = dp[i-1][0] + grid[i][0]

    # Fill table
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])

    return dp[m-1][n-1]
```

**Java Solution:**
```java
public int minPathSum(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] dp = new int[m][n];

    dp[0][0] = grid[0][0];

    for (int j = 1; j < n; j++) {
        dp[0][j] = dp[0][j-1] + grid[0][j];
    }
    for (int i = 1; i < m; i++) {
        dp[i][0] = dp[i-1][0] + grid[i][0];
    }

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = grid[i][j] + Math.min(dp[i-1][j], dp[i][j-1]);
        }
    }

    return dp[m-1][n-1];
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

### 4. LC 120: Triangle
**Difficulty:** Medium

**Problem:** Find minimum path sum from top to bottom in triangle.

**DP State Definition:**
- `dp[i][j]` = minimum path sum to reach position (i,j)
- From (i,j), can move to (i+1,j) or (i+1,j+1)

**Approach:**
```
Bottom-up approach works well
Start from second-last row, build up to top
Each cell: min of two cells below + current value
```

**Python Solution:**
```python
def minimumTotal(triangle):
    if not triangle:
        return 0

    # Start from bottom row
    dp = triangle[-1][:]

    # Move upward
    for i in range(len(triangle) - 2, -1, -1):
        for j in range(len(triangle[i])):
            dp[j] = triangle[i][j] + min(dp[j], dp[j + 1])

    return dp[0]
```

**Java Solution:**
```java
public int minimumTotal(List<List<Integer>> triangle) {
    int n = triangle.size();
    int[] dp = new int[n + 1];

    for (int i = n - 1; i >= 0; i--) {
        for (int j = 0; j < triangle.get(i).size(); j++) {
            dp[j] = triangle.get(i).get(j) + Math.min(dp[j], dp[j + 1]);
        }
    }

    return dp[0];
}
```

**Time Complexity:** O(n²)
**Space Complexity:** O(n)

---

### 5. LC 221: Maximal Square
**Difficulty:** Medium

**Problem:** Find largest square containing only 1s in binary matrix.

**DP State Definition:**
- `dp[i][j]` = side length of largest square with bottom-right at (i,j)

**Transition Equation:**
```
if matrix[i][j] == '1':
  dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
else:
  dp[i][j] = 0
```

**Intuition:**
```
For a square ending at (i,j):
- Need square at (i-1,j) (top)
- Need square at (i][j-1) (left)
- Need square at (i-1,j-1) (diagonal)
Take minimum and extend by 1
```

**Python Solution:**
```python
def maximalSquare(matrix):
    if not matrix:
        return 0

    m, n = len(matrix), len(matrix[0])
    dp = [[0] * n for _ in range(m)]
    max_side = 0

    for i in range(m):
        for j in range(n):
            if matrix[i][j] == '1':
                if i == 0 or j == 0:
                    dp[i][j] = 1
                else:
                    dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
                max_side = max(max_side, dp[i][j])

    return max_side * max_side
```

**Java Solution:**
```java
public int maximalSquare(char[][] matrix) {
    if (matrix.length == 0) return 0;

    int m = matrix.length, n = matrix[0].length;
    int[][] dp = new int[m][n];
    int maxSide = 0;

    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (matrix[i][j] == '1') {
                if (i == 0 || j == 0) {
                    dp[i][j] = 1;
                } else {
                    dp[i][j] = 1 + Math.min(dp[i-1][j],
                                   Math.min(dp[i][j-1], dp[i-1][j-1]));
                }
                maxSide = Math.max(maxSide, dp[i][j]);
            }
        }
    }

    return maxSide * maxSide;
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

### 6. LC 931: Minimum Falling Path Sum
**Difficulty:** Medium

**Problem:** Find minimum sum of falling path (can move down-left, down, down-right).

**DP State Definition:**
- `dp[i][j]` = minimum falling path sum ending at (i,j)

**Transition Equation:**
```
dp[i][j] = matrix[i][j] + min(
  dp[i-1][j-1],  # down-left
  dp[i-1][j],    # down
  dp[i-1][j+1]   # down-right
)
```

**Python Solution:**
```python
def minFallingPathSum(matrix):
    n = len(matrix)
    dp = matrix[0][:]

    for i in range(1, n):
        new_dp = [0] * n
        for j in range(n):
            # Can come from j-1, j, or j+1 in previous row
            left = dp[j-1] if j > 0 else float('inf')
            mid = dp[j]
            right = dp[j+1] if j < n-1 else float('inf')

            new_dp[j] = matrix[i][j] + min(left, mid, right)

        dp = new_dp

    return min(dp)
```

**Java Solution:**
```java
public int minFallingPathSum(int[][] matrix) {
    int n = matrix.length;
    int[] dp = matrix[0].clone();

    for (int i = 1; i < n; i++) {
        int[] newDp = new int[n];
        for (int j = 0; j < n; j++) {
            int left = (j > 0) ? dp[j-1] : Integer.MAX_VALUE;
            int mid = dp[j];
            int right = (j < n-1) ? dp[j+1] : Integer.MAX_VALUE;

            newDp[j] = matrix[i][j] + Math.min(left, Math.min(mid, right));
        }
        dp = newDp;
    }

    return Arrays.stream(dp).min().getAsInt();
}
```

**Time Complexity:** O(n²)
**Space Complexity:** O(n)

---

### 7. LC 1277: Count Square Submatrices with All Ones
**Difficulty:** Medium

**Problem:** Count all square submatrices with all 1s.

**DP State Definition:**
- `dp[i][j]` = number of squares with bottom-right at (i,j)
- Same as maximal square DP!

**Key Insight:**
```
If dp[i][j] = 3, it means:
- One 1×1 square
- One 2×2 square
- One 3×3 square
Total = 3 squares ending at (i,j)
```

**Python Solution:**
```python
def countSquares(matrix):
    m, n = len(matrix), len(matrix[0])
    dp = [[0] * n for _ in range(m)]
    total = 0

    for i in range(m):
        for j in range(n):
            if matrix[i][j] == 1:
                if i == 0 or j == 0:
                    dp[i][j] = 1
                else:
                    dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
                total += dp[i][j]

    return total
```

**Java Solution:**
```java
public int countSquares(int[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    int[][] dp = new int[m][n];
    int total = 0;

    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (matrix[i][j] == 1) {
                if (i == 0 || j == 0) {
                    dp[i][j] = 1;
                } else {
                    dp[i][j] = 1 + Math.min(dp[i-1][j],
                                   Math.min(dp[i][j-1], dp[i-1][j-1]));
                }
                total += dp[i][j];
            }
        }
    }

    return total;
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

## Additional Practice Problems

### 8. LC 174: Dungeon Game
**Difficulty:** Hard

**Why It's Good Practice:**
- Reverse DP (start from bottom-right)
- Need to maintain minimum health throughout
- More complex state transitions
- Great for mastering grid DP

**Hint:** Work backwards ensuring health never drops below 1

---

### 9. LC 85: Maximal Rectangle
**Difficulty:** Hard

**Why It's Good Practice:**
- Extension of maximal square
- Combines histogram problem with grid DP
- Advanced application of grid pattern
- Good for interview preparation

**Hint:** Treat each row as base of histogram, use maximal rectangle in histogram

---

### 10. LC 1301: Number of Paths with Max Score
**Difficulty:** Hard

**Why It's Good Practice:**
- Track both max score and count
- Need two DP tables or tuple states
- Combines counting and optimization
- Practice with modular arithmetic

**Hint:** `dp[i][j]` = (max_score, count_of_paths_with_max_score)

---

## Common Pitfalls

1. **Edge initialization:** First row/column need special handling
2. **Obstacle handling:** Must check obstacles before accessing neighbors
3. **Integer overflow:** In counting problems, use modulo or long
4. **Index bounds:** Check i>0 and j>0 before accessing dp[i-1][j]
5. **Space optimization:** Need to handle first row/column carefully
6. **Direction constraints:** Remember which directions are allowed

## Tips and Tricks

1. **Draw small grid:** Visualize 3×3 or 4×4 example to understand pattern
2. **Edge handling:** First row can only come from left, first column from top
3. **Space optimization:** Can reduce 2D to 1D by processing row by row
4. **In-place modification:** Sometimes can modify input grid to save space
5. **Bottom-up vs top-down:** Bottom-up often more intuitive for grids
6. **Diagonal dependencies:** Some problems need value from (i-1,j-1)
7. **Multiple directions:** Minimum falling path allows 3 directions
8. **Counting vs optimization:** Same structure, different update logic

## Space Optimization Techniques

### From 2D to 1D

```python
# 2D version - O(m×n) space
dp = [[0] * n for _ in range(m)]
for i in range(m):
    for j in range(n):
        dp[i][j] = compute(dp[i-1][j], dp[i][j-1])

# 1D version - O(n) space
dp = [0] * n
for i in range(m):
    for j in range(n):
        if j > 0:
            dp[j] = compute(dp[j], dp[j-1])
```

### In-place Modification
```python
# Can modify input grid directly if allowed
for i in range(1, m):
    for j in range(1, n):
        grid[i][j] += min(grid[i-1][j], grid[i][j-1])
return grid[m-1][n-1]
```

## Complexity Analysis Summary

| Problem | Time | Space (2D) | Space (Optimized) |
|---------|------|------------|-------------------|
| Unique Paths | O(m × n) | O(m × n) | O(n) |
| Unique Paths II | O(m × n) | O(m × n) | O(n) |
| Minimum Path Sum | O(m × n) | O(m × n) | O(n) or O(1) |
| Triangle | O(n²) | O(n²) | O(n) |
| Maximal Square | O(m × n) | O(m × n) | O(n) |
| Falling Path Sum | O(n²) | O(n²) | O(n) |
| Count Squares | O(m × n) | O(m × n) | O(n) |

## Related Patterns
- Pattern 30: 1D Array DP (simpler state)
- Pattern 35: Longest Common Subsequence (2D DP)
- Pattern 36: Edit Distance (2D string DP)
- BFS/DFS: For finding actual paths

---

**Next Pattern:** [Pattern 38: Interval DP](../Pattern-38-Interval-DP/README.md)
