# Pattern 38: Interval DP

## Overview
Interval DP is an advanced dynamic programming pattern where the state represents a range or interval [i, j]. Problems are solved by combining solutions of smaller subintervals. This pattern is essential for burst balloons, matrix chain multiplication, palindrome partitioning, and other problems involving optimal splitting or merging of ranges.

## Key Characteristics
- **State Definition:** `dp[i][j]` = optimal solution for interval [i, j]
- **Range/interval based:** State represents a contiguous subsequence
- **Build from smaller intervals:** Combine dp[i][k] and dp[k+1][j]
- **Iteration order:** Usually iterate by interval length (smaller to larger)
- **Time Complexity:** O(n³) typically (three nested loops)
- **Space Complexity:** O(n²) for 2D table

## When to Use This Pattern
- Burst balloons / optimal game strategy
- Matrix chain multiplication
- Palindrome partitioning
- Merging stones/piles optimally
- Removing boxes with scoring rules
- Optimal binary search tree
- Problems involving optimal splitting of ranges

## DP State Definition and Transitions

### Standard Interval DP
```
State: dp[i][j] = optimal solution for range [i, j]

Transition:
  for k in range(i, j):
    dp[i][j] = optimize(dp[i][j], combine(dp[i][k], dp[k+1][j], cost))

Base Case: dp[i][i] = base_value (single element)

Iteration: by increasing interval length
  for length in range(1, n+1):
    for i in range(n - length + 1):
      j = i + length - 1
      compute dp[i][j]
```

### Key Pattern
```
For each interval [i,j]:
  Try all split points k where i ≤ k < j
  Combine solutions of [i,k] and [k+1,j]
  Add cost of merging these two intervals
```

## Template Code

### Top-Down (Memoization)

```python
def interval_dp_top_down(arr):
    """
    Template for interval DP with memoization
    """
    n = len(arr)
    memo = {}

    def dp(i, j):
        # Base case: single element or invalid
        if i > j:
            return 0
        if i == j:
            return base_case(arr[i])

        # Check memo
        if (i, j) in memo:
            return memo[(i, j)]

        # Try all split points
        result = float('inf')  # or float('-inf') for maximum
        for k in range(i, j):
            left = dp(i, k)
            right = dp(k + 1, j)
            cost = compute_cost(i, k, j)
            result = optimize(result, left + right + cost)

        memo[(i, j)] = result
        return result

    return dp(0, n - 1)
```

```java
class Solution {
    private Map<String, Integer> memo = new HashMap<>();
    private int[] arr;

    public int solve(int[] arr) {
        this.arr = arr;
        return dp(0, arr.length - 1);
    }

    private int dp(int i, int j) {
        if (i > j) return 0;
        if (i == j) return baseCase(arr[i]);

        String key = i + "," + j;
        if (memo.containsKey(key)) {
            return memo.get(key);
        }

        int result = Integer.MAX_VALUE;  // or MIN_VALUE for maximum
        for (int k = i; k < j; k++) {
            int left = dp(i, k);
            int right = dp(k + 1, j);
            int cost = computeCost(i, k, j);
            result = Math.min(result, left + right + cost);
        }

        memo.put(key, result);
        return result;
    }
}
```

### Bottom-Up (Tabulation)

```python
def interval_dp_bottom_up(arr):
    """
    Bottom-up interval DP
    """
    n = len(arr)
    dp = [[0] * n for _ in range(n)]

    # Base case: single elements
    for i in range(n):
        dp[i][i] = base_case(arr[i])

    # Iterate by interval length
    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1

            dp[i][j] = float('inf')  # or float('-inf')

            # Try all split points
            for k in range(i, j):
                cost = dp[i][k] + dp[k + 1][j] + compute_cost(i, k, j)
                dp[i][j] = min(dp[i][j], cost)

    return dp[0][n - 1]
```

```java
public int solve(int[] arr) {
    int n = arr.length;
    int[][] dp = new int[n][n];

    // Base case
    for (int i = 0; i < n; i++) {
        dp[i][i] = baseCase(arr[i]);
    }

    // Iterate by length
    for (int length = 2; length <= n; length++) {
        for (int i = 0; i <= n - length; i++) {
            int j = i + length - 1;
            dp[i][j] = Integer.MAX_VALUE;

            for (int k = i; k < j; k++) {
                int cost = dp[i][k] + dp[k+1][j] + computeCost(i, k, j);
                dp[i][j] = Math.min(dp[i][j], cost);
            }
        }
    }

    return dp[0][n-1];
}
```

## Problems from Spreadsheet

### 1. LC 312: Burst Balloons
**Difficulty:** Hard

**Problem:** Burst balloons to maximize coins. When you burst balloon i, you get `nums[i-1] × nums[i] × nums[i+1]` coins.

**DP State Definition:**
- `dp[i][j]` = max coins from bursting balloons in range (i, j) exclusive
- Key insight: Think about which balloon to burst LAST, not first

**Why Burst Last?**
```
If we think "which to burst first", neighbors keep changing
If we think "which to burst last", its neighbors are known (boundaries i and j)
When balloon k is burst last in (i,j), we get: nums[i] × nums[k] × nums[j]
```

**Transition Equation:**
```
dp[i][j] = max over k in (i,j):
  dp[i][k] + dp[k][j] + nums[i] × nums[k] × nums[j]

Add padding: nums = [1] + nums + [1]
```

**Python Solution:**
```python
def maxCoins(nums):
    # Add padding
    nums = [1] + nums + [1]
    n = len(nums)
    dp = [[0] * n for _ in range(n)]

    # Iterate by interval length
    for length in range(2, n):
        for i in range(n - length):
            j = i + length

            # Try bursting each balloon k last in range (i, j)
            for k in range(i + 1, j):
                coins = nums[i] * nums[k] * nums[j]
                dp[i][j] = max(dp[i][j], dp[i][k] + dp[k][j] + coins)

    return dp[0][n - 1]
```

**Java Solution:**
```java
public int maxCoins(int[] nums) {
    int n = nums.length + 2;
    int[] arr = new int[n];
    arr[0] = arr[n-1] = 1;
    for (int i = 0; i < nums.length; i++) {
        arr[i+1] = nums[i];
    }

    int[][] dp = new int[n][n];

    for (int length = 2; length < n; length++) {
        for (int i = 0; i < n - length; i++) {
            int j = i + length;

            for (int k = i + 1; k < j; k++) {
                int coins = arr[i] * arr[k] * arr[j];
                dp[i][j] = Math.max(dp[i][j], dp[i][k] + dp[k][j] + coins);
            }
        }
    }

    return dp[0][n-1];
}
```

**DP Table Visualization (nums=[3,1,5,8]):**
```
After padding: [1, 3, 1, 5, 8, 1]
Indices:        0  1  2  3  4  5

Length 2 intervals:
dp[0][2]: burst 1, coins = 1×3×1 = 3
dp[1][3]: burst 2, coins = 3×1×5 = 15
dp[2][4]: burst 3, coins = 1×5×8 = 40
dp[3][5]: burst 4, coins = 5×8×1 = 40

Length 3 intervals:
dp[0][3]: try k=1: dp[0][1] + dp[1][3] + 1×3×5 = 0 + 15 + 15 = 30
         try k=2: dp[0][2] + dp[2][3] + 1×1×5 = 3 + 0 + 5 = 8
         max = 30

... continue building up

Result: dp[0][5] = 167
```

**Time Complexity:** O(n³)
**Space Complexity:** O(n²)

---

### 2. LC 546: Remove Boxes
**Difficulty:** Hard

**Problem:** Remove boxes to maximize points. Removing k consecutive boxes of same color gives k² points.

**DP State Definition:**
- `dp[i][j][k]` = max points for boxes[i:j+1] with k boxes of same color as boxes[i] attached to the left

**Key Insight:**
```
3D DP needed: dp[i][j][k]
k represents count of same-color boxes before index i

Two strategies:
1. Remove boxes[i] along with k same-color boxes: (k+1)² + dp[i+1][j][0]
2. Find boxes[m] where boxes[m] == boxes[i], remove middle part first
```

**Python Solution:**
```python
def removeBoxes(boxes):
    n = len(boxes)
    memo = {}

    def dp(i, j, k):
        if i > j:
            return 0

        if (i, j, k) in memo:
            return memo[(i, j, k)]

        # Optimize: merge consecutive same colors
        while i < j and boxes[i] == boxes[i + 1]:
            i += 1
            k += 1

        # Option 1: remove boxes[i] with k boxes before it
        result = (k + 1) ** 2 + dp(i + 1, j, 0)

        # Option 2: find same color box later and remove middle first
        for m in range(i + 1, j + 1):
            if boxes[m] == boxes[i]:
                result = max(result,
                    dp(i + 1, m - 1, 0) + dp(m, j, k + 1))

        memo[(i, j, k)] = result
        return result

    return dp(0, n - 1, 0)
```

**Java Solution:**
```java
public int removeBoxes(int[] boxes) {
    int n = boxes.length;
    int[][][] dp = new int[n][n][n];
    return helper(boxes, dp, 0, n - 1, 0);
}

private int helper(int[] boxes, int[][][] dp, int i, int j, int k) {
    if (i > j) return 0;

    if (dp[i][j][k] > 0) return dp[i][j][k];

    // Merge consecutive
    while (i < j && boxes[i] == boxes[i+1]) {
        i++;
        k++;
    }

    // Option 1: remove boxes[i]
    int result = (k + 1) * (k + 1) + helper(boxes, dp, i + 1, j, 0);

    // Option 2: find same color later
    for (int m = i + 1; m <= j; m++) {
        if (boxes[m] == boxes[i]) {
            result = Math.max(result,
                helper(boxes, dp, i + 1, m - 1, 0) +
                helper(boxes, dp, m, j, k + 1));
        }
    }

    dp[i][j][k] = result;
    return result;
}
```

**Time Complexity:** O(n⁴)
**Space Complexity:** O(n³)

---

## Additional Practice Problems

### 3. LC 1000: Minimum Cost to Merge Stones
**Difficulty:** Hard

**Why It's Good Practice:**
- Classic interval DP with constraint (merge K piles at a time)
- Need to check feasibility first
- Combines interval DP with modular arithmetic
- Great for mastering the pattern

**Hint:** `dp[i][j][p]` = min cost to merge [i,j] into p piles

---

### 4. LC 664: Strange Printer
**Difficulty:** Hard

**Why It's Good Practice:**
- Interval DP with optimization
- Minimize number of print operations
- Tricky state transitions
- Good for advanced interval DP practice

**Hint:** `dp[i][j]` = min turns to print s[i:j+1]

---

### 5. LC 375: Guess Number Higher or Lower II
**Difficulty:** Medium

**Why It's Good Practice:**
- Min-max game theory with interval DP
- Need to minimize maximum cost
- Good introduction to interval DP
- Simpler than burst balloons

**Hint:** `dp[i][j]` = min cost to guarantee win for range [i,j]

---

## Common Pitfalls

1. **Wrong iteration order:** Must process smaller intervals before larger ones
2. **Index confusion:** Careful with inclusive vs exclusive endpoints
3. **Split point range:** Usually k from i to j-1 (not j)
4. **Base case:** Single element intervals need initialization
5. **3D DP:** Some problems need extra dimension (like Remove Boxes)
6. **Burst last vs first:** In burst balloons, think about bursting last
7. **Padding:** Some problems need boundary elements added

## Tips and Tricks

1. **Iteration order matters:** Always process by increasing interval length
2. **Think about last operation:** Often easier than thinking about first
3. **Draw recursion tree:** Helps understand subproblem dependencies
4. **Start with small examples:** Test on arrays of length 3-4 first
5. **Memoization key:** For intervals, use (i,j) tuple or string as key
6. **Space optimization:** Usually can't optimize below O(n²) for intervals
7. **Boundary handling:** Consider adding padding elements if helpful
8. **3D extension:** Some problems need dp[i][j][k] for additional state

## Space Optimization Techniques

### Cannot Easily Optimize
Interval DP typically requires O(n²) space:

```python
# Need full 2D table - each dp[i][j] depends on many subintervals
dp = [[0] * n for _ in range(n)]

# Cannot reduce to 1D because:
# dp[i][j] depends on dp[i][k] and dp[k+1][j] for all k
# These are not in a sequential pattern
```

### When 3D is Needed
```python
# Some problems need extra dimension
dp = [[[0] * extra for _ in range(n)] for _ in range(n)]

# Example: Remove Boxes uses dp[i][j][k]
# where k = count of same-color boxes before i
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Burst Balloons | O(n³) | O(n²) | Try all split points |
| Remove Boxes | O(n⁴) | O(n³) | 3D DP needed |
| Matrix Chain Mult | O(n³) | O(n²) | Classic interval DP |
| Merge Stones | O(n³ × k) | O(n² × k) | Extra dimension for piles |
| Strange Printer | O(n³) | O(n²) | Optimize characters |
| Guess Number | O(n³) | O(n²) | Min-max game |

## DP Table Visualization Examples

### Example: Burst Balloons [3,1,5,8]
```
After padding: [1, 3, 1, 5, 8, 1]

Build by length:

Length 2 (adjacent pairs):
[0,2]: burst 1 → 1×3×1 = 3
[1,3]: burst 2 → 3×1×5 = 15
[2,4]: burst 3 → 1×5×8 = 40
[3,5]: burst 4 → 5×8×1 = 40

Length 3:
[0,3]: burst 1 last → dp[0][1] + dp[1][3] + 1×3×5 = 0 + 15 + 15 = 30
       burst 2 last → dp[0][2] + dp[2][3] + 1×1×5 = 3 + 0 + 5 = 8
       max = 30

Length 4:
[0,4]: burst 1 last → dp[0][1] + dp[1][4] + 1×3×8
       burst 2 last → dp[0][2] + dp[2][4] + 1×1×8
       burst 3 last → dp[0][3] + dp[3][4] + 1×5×8
       max among all

... continue to length 6

Final dp[0][5] = maximum coins
```

### Example: Interval DP Build Order
```
Array: [a, b, c, d]
Indices: 0  1  2  3

Build order (by length):

Length 1: [0,0], [1,1], [2,2], [3,3] (base cases)

Length 2: [0,1], [1,2], [2,3]
  Each depends on two length-1 intervals

Length 3: [0,2], [1,3]
  Each depends on pairs of smaller intervals

Length 4: [0,3]
  Depends on all previous intervals

General rule: dp[i][j] depends on dp[i][k] and dp[k+1][j]
              where i ≤ k < j
```

## Related Patterns
- Pattern 39: Catalan Numbers (related to some interval problems)
- Pattern 30: 1D Array DP (simpler state)
- Divide and Conquer: Similar problem decomposition
- Game Theory: Min-max problems

---

**Next Pattern:** [Pattern 39: Catalan Numbers](../Pattern-39-Catalan-Numbers/README.md)
