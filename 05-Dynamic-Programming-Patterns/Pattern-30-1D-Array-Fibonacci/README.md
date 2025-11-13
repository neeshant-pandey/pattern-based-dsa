# Pattern 30: 1D Array (Fibonacci-like)

## Overview
The 1D Array Dynamic Programming pattern is one of the most fundamental DP patterns, where the state depends on a single variable (typically an index). This pattern is exemplified by the Fibonacci sequence and extends to many problems involving sequential decision-making, house robbing, climbing stairs, and digit decoding.

## Key Characteristics
- **State Definition:** `dp[i]` represents the optimal solution/count for position/index `i`
- **Recurrence:** Current state depends on one or more previous states: `dp[i] = f(dp[i-1], dp[i-2], ...)`
- **Base Cases:** Initialize `dp[0]`, `dp[1]`, etc., based on problem constraints
- **Direction:** Usually iterate from left to right (index 0 to n)
- **Space Optimization:** Can often reduce from O(n) to O(1) by keeping only last few values

## When to Use This Pattern
- Sequential decision-making (each step depends on previous steps)
- Counting ways to reach a position
- Maximizing/minimizing values with dependencies on previous positions
- Problems involving linear structures (arrays, strings)
- House robbing, climbing stairs, decoding strings

## DP State Definition and Transitions

### Generic Form
```
State: dp[i] = optimal solution for index i
Transition: dp[i] = function(dp[i-1], dp[i-2], ...)
Base Case: dp[0] = initial_value
Result: dp[n] or dp[n-1]
```

## Template Code

### Top-Down (Memoization)

```python
def solve_top_down(n):
    """
    Template for 1D DP with memoization (top-down)
    """
    memo = {}

    def dp(i):
        # Base cases
        if i <= 0:
            return base_case_value
        if i == 1:
            return base_case_value_1

        # Check memo
        if i in memo:
            return memo[i]

        # Recurrence relation
        memo[i] = dp(i - 1) + dp(i - 2)  # Adjust based on problem

        return memo[i]

    return dp(n)
```

```java
class Solution {
    private Map<Integer, Integer> memo = new HashMap<>();

    public int solveTopDown(int n) {
        return dp(n);
    }

    private int dp(int i) {
        // Base cases
        if (i <= 0) return baseCaseValue;
        if (i == 1) return baseCaseValue1;

        // Check memo
        if (memo.containsKey(i)) {
            return memo.get(i);
        }

        // Recurrence relation
        int result = dp(i - 1) + dp(i - 2);  // Adjust based on problem
        memo.put(i, result);

        return result;
    }
}
```

### Bottom-Up (Tabulation)

```python
def solve_bottom_up(n):
    """
    Template for 1D DP with tabulation (bottom-up)
    """
    if n <= 0:
        return base_case_value
    if n == 1:
        return base_case_value_1

    # Create DP table
    dp = [0] * (n + 1)

    # Initialize base cases
    dp[0] = base_case_value
    dp[1] = base_case_value_1

    # Fill table
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]  # Adjust based on problem

    return dp[n]
```

```java
class Solution {
    public int solveBottomUp(int n) {
        if (n <= 0) return baseCaseValue;
        if (n == 1) return baseCaseValue1;

        // Create DP table
        int[] dp = new int[n + 1];

        // Initialize base cases
        dp[0] = baseCaseValue;
        dp[1] = baseCaseValue1;

        // Fill table
        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];  // Adjust based on problem
        }

        return dp[n];
    }
}
```

### Space-Optimized (O(1) space)

```python
def solve_optimized(n):
    """
    Template for space-optimized 1D DP
    Only keep last few values instead of entire array
    """
    if n <= 0:
        return base_case_value
    if n == 1:
        return base_case_value_1

    # Only track last two values
    prev2 = base_case_value
    prev1 = base_case_value_1

    for i in range(2, n + 1):
        current = prev1 + prev2
        prev2 = prev1
        prev1 = current

    return prev1
```

```java
class Solution {
    public int solveOptimized(int n) {
        if (n <= 0) return baseCaseValue;
        if (n == 1) return baseCaseValue1;

        // Only track last two values
        int prev2 = baseCaseValue;
        int prev1 = baseCaseValue1;

        for (int i = 2; i <= n; i++) {
            int current = prev1 + prev2;
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```

## Problems from Spreadsheet

### 1. LC 509: Fibonacci Number
**Difficulty:** Easy

**Problem:** Calculate the nth Fibonacci number where F(0) = 0, F(1) = 1, F(n) = F(n-1) + F(n-2).

**DP State Definition:**
- `dp[i]` = ith Fibonacci number

**Transition Equation:**
```
dp[i] = dp[i-1] + dp[i-2]
Base: dp[0] = 0, dp[1] = 1
```

**DP Table Example (n=5):**
```
Index:  0  1  2  3  4  5
dp[i]:  0  1  1  2  3  5
```

**Python Solution (Space Optimized):**
```python
def fib(n):
    if n <= 1:
        return n

    prev2, prev1 = 0, 1

    for i in range(2, n + 1):
        current = prev1 + prev2
        prev2, prev1 = prev1, current

    return prev1
```

**Java Solution (Bottom-Up):**
```java
public int fib(int n) {
    if (n <= 1) return n;

    int prev2 = 0, prev1 = 1;

    for (int i = 2; i <= n; i++) {
        int current = prev1 + prev2;
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 2. LC 70: Climbing Stairs
**Difficulty:** Easy

**Problem:** You're climbing a staircase with n steps. You can climb 1 or 2 steps at a time. How many distinct ways can you reach the top?

**DP State Definition:**
- `dp[i]` = number of ways to reach step i

**Transition Equation:**
```
dp[i] = dp[i-1] + dp[i-2]
(You can reach step i from step i-1 or step i-2)
Base: dp[0] = 1, dp[1] = 1
```

**DP Table Example (n=5):**
```
Step:     0  1  2  3  4  5
Ways:     1  1  2  3  5  8
Reason:   *  *  1+1  1+2  2+3  3+5
```

**Python Solution:**
```python
def climbStairs(n):
    if n <= 2:
        return n

    prev2, prev1 = 1, 2

    for i in range(3, n + 1):
        current = prev1 + prev2
        prev2, prev1 = prev1, current

    return prev1
```

**Java Solution:**
```java
public int climbStairs(int n) {
    if (n <= 2) return n;

    int prev2 = 1, prev1 = 2;

    for (int i = 3; i <= n; i++) {
        int current = prev1 + prev2;
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 3. LC 746: Min Cost Climbing Stairs
**Difficulty:** Easy

**Problem:** Given cost array where cost[i] is the cost of ith step, find minimum cost to reach the top. You can start from index 0 or 1.

**DP State Definition:**
- `dp[i]` = minimum cost to reach step i

**Transition Equation:**
```
dp[i] = cost[i] + min(dp[i-1], dp[i-2])
Base: dp[0] = cost[0], dp[1] = cost[1]
Result: min(dp[n-1], dp[n-2]) (can reach top from either last or second-last)
```

**DP Table Example:**
```
cost:   [10, 15, 20]
Index:    0   1   2   top
dp:      10  15  30
Result: min(15, 30) = 15 (start at 1, pay 15, reach top)
```

**Python Solution:**
```python
def minCostClimbingStairs(cost):
    n = len(cost)
    if n <= 2:
        return min(cost)

    prev2, prev1 = cost[0], cost[1]

    for i in range(2, n):
        current = cost[i] + min(prev1, prev2)
        prev2, prev1 = prev1, current

    return min(prev1, prev2)
```

**Java Solution:**
```java
public int minCostClimbingStairs(int[] cost) {
    int n = cost.length;
    if (n <= 2) return Math.min(cost[0], cost[1]);

    int prev2 = cost[0], prev1 = cost[1];

    for (int i = 2; i < n; i++) {
        int current = cost[i] + Math.min(prev1, prev2);
        prev2 = prev1;
        prev1 = current;
    }

    return Math.min(prev1, prev2);
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 4. LC 198: House Robber
**Difficulty:** Medium

**Problem:** Rob houses along a street, but can't rob adjacent houses. Return maximum amount you can rob.

**DP State Definition:**
- `dp[i]` = maximum money that can be robbed from houses 0 to i

**Transition Equation:**
```
dp[i] = max(dp[i-1], nums[i] + dp[i-2])
(Either skip current house or rob it and skip previous)
Base: dp[0] = nums[0], dp[1] = max(nums[0], nums[1])
```

**DP Table Example:**
```
nums:   [2, 7, 9, 3, 1]
Index:   0  1  2   3   4
dp:      2  7  11  11  12
Choice:  R  R  R+2 11  R+11
(R = rob current house, number = previous dp value)
```

**Python Solution:**
```python
def rob(nums):
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]

    prev2, prev1 = nums[0], max(nums[0], nums[1])

    for i in range(2, len(nums)):
        current = max(prev1, nums[i] + prev2)
        prev2, prev1 = prev1, current

    return prev1
```

**Java Solution:**
```java
public int rob(int[] nums) {
    if (nums.length == 0) return 0;
    if (nums.length == 1) return nums[0];

    int prev2 = nums[0];
    int prev1 = Math.max(nums[0], nums[1]);

    for (int i = 2; i < nums.length; i++) {
        int current = Math.max(prev1, nums[i] + prev2);
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 5. LC 213: House Robber II
**Difficulty:** Medium

**Problem:** Same as House Robber, but houses are arranged in a circle (first and last are adjacent).

**DP State Definition:**
- Same as House Robber, but need to consider two scenarios

**Approach:**
```
Since first and last houses are adjacent, we can't rob both.
Two scenarios:
1. Rob houses from 0 to n-2 (exclude last)
2. Rob houses from 1 to n-1 (exclude first)
Return max of both scenarios
```

**Python Solution:**
```python
def rob(nums):
    if len(nums) == 1:
        return nums[0]

    def rob_linear(houses):
        if not houses:
            return 0
        if len(houses) == 1:
            return houses[0]

        prev2, prev1 = houses[0], max(houses[0], houses[1])

        for i in range(2, len(houses)):
            current = max(prev1, houses[i] + prev2)
            prev2, prev1 = prev1, current

        return prev1

    # Two scenarios: exclude last or exclude first
    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))
```

**Java Solution:**
```java
public int rob(int[] nums) {
    if (nums.length == 1) return nums[0];

    return Math.max(
        robLinear(nums, 0, nums.length - 2),
        robLinear(nums, 1, nums.length - 1)
    );
}

private int robLinear(int[] nums, int start, int end) {
    if (start == end) return nums[start];

    int prev2 = nums[start];
    int prev1 = Math.max(nums[start], nums[start + 1]);

    for (int i = start + 2; i <= end; i++) {
        int current = Math.max(prev1, nums[i] + prev2);
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 6. LC 740: Delete and Earn
**Difficulty:** Medium

**Problem:** Given array, you can delete nums[i] and earn nums[i] points, but all nums[i]-1 and nums[i]+1 are deleted. Find max points.

**DP State Definition:**
- `dp[i]` = maximum points we can earn considering numbers from 0 to i

**Approach:**
```
1. Count frequency of each number
2. Transform into house robber: points[i] = i * count[i]
3. Can't take adjacent values (i-1 and i+1)
4. Apply house robber logic
```

**Transition Equation:**
```
dp[i] = max(dp[i-1], points[i] + dp[i-2])
```

**Python Solution:**
```python
def deleteAndEarn(nums):
    if not nums:
        return 0

    # Count frequency and calculate points
    max_num = max(nums)
    points = [0] * (max_num + 1)

    for num in nums:
        points[num] += num

    # House robber on points array
    if len(points) == 1:
        return points[0]

    prev2, prev1 = points[0], max(points[0], points[1])

    for i in range(2, len(points)):
        current = max(prev1, points[i] + prev2)
        prev2, prev1 = prev1, current

    return prev1
```

**Java Solution:**
```java
public int deleteAndEarn(int[] nums) {
    if (nums.length == 0) return 0;

    // Find max and create points array
    int maxNum = 0;
    for (int num : nums) {
        maxNum = Math.max(maxNum, num);
    }

    int[] points = new int[maxNum + 1];
    for (int num : nums) {
        points[num] += num;
    }

    // House robber on points
    if (points.length == 1) return points[0];

    int prev2 = points[0];
    int prev1 = Math.max(points[0], points[1]);

    for (int i = 2; i < points.length; i++) {
        int current = Math.max(prev1, points[i] + prev2);
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

**Time Complexity:** O(n + m) where m is max(nums)
**Space Complexity:** O(m)

---

### 7. LC 91: Decode Ways
**Difficulty:** Medium

**Problem:** Given string of digits, count ways to decode it where 'A'=1, 'B'=2, ..., 'Z'=26.

**DP State Definition:**
- `dp[i]` = number of ways to decode string up to index i

**Transition Equation:**
```
dp[i] = (single digit decode ? dp[i-1] : 0) + (two digit decode ? dp[i-2] : 0)

Single digit: if s[i] is '1'-'9', add dp[i-1]
Two digits: if s[i-1:i+1] is '10'-'26', add dp[i-2]

Base: dp[0] = 1, dp[1] = 1 if s[0] != '0' else 0
```

**DP Table Example:**
```
s = "226"
Index:  0  1  2  3
Char:      2  2  6
dp:     1  1  2  3

Explanation:
- dp[1] = 1 ("2")
- dp[2] = 2 ("2,2" or "22")
- dp[3] = 3 ("2,2,6" or "22,6" or "2,26")
```

**Python Solution:**
```python
def numDecodings(s):
    if not s or s[0] == '0':
        return 0

    n = len(s)
    if n == 1:
        return 1

    prev2, prev1 = 1, 1

    for i in range(1, n):
        current = 0

        # Single digit decode
        if s[i] != '0':
            current += prev1

        # Two digit decode
        two_digit = int(s[i-1:i+1])
        if 10 <= two_digit <= 26:
            current += prev2

        prev2, prev1 = prev1, current

    return prev1
```

**Java Solution:**
```java
public int numDecodings(String s) {
    if (s.isEmpty() || s.charAt(0) == '0') return 0;

    int n = s.length();
    if (n == 1) return 1;

    int prev2 = 1, prev1 = 1;

    for (int i = 1; i < n; i++) {
        int current = 0;

        // Single digit decode
        if (s.charAt(i) != '0') {
            current += prev1;
        }

        // Two digit decode
        int twoDigit = Integer.parseInt(s.substring(i - 1, i + 1));
        if (twoDigit >= 10 && twoDigit <= 26) {
            current += prev2;
        }

        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 8. LC 337: House Robber III
**Difficulty:** Medium

**Problem:** Houses are arranged in a binary tree. Can't rob adjacent nodes (parent-child).

**DP State Definition:**
- For each node, track two states:
  - `rob_current` = max money if we rob current node
  - `not_rob_current` = max money if we don't rob current node

**Transition Equation:**
```
rob_current = node.val + not_rob_left + not_rob_right
not_rob_current = max(rob_left, not_rob_left) + max(rob_right, not_rob_right)
```

**Python Solution:**
```python
def rob(root):
    def dfs(node):
        if not node:
            return (0, 0)  # (rob, not_rob)

        left_rob, left_not_rob = dfs(node.left)
        right_rob, right_not_rob = dfs(node.right)

        # If we rob current, can't rob children
        rob_current = node.val + left_not_rob + right_not_rob

        # If we don't rob current, take max of children
        not_rob_current = max(left_rob, left_not_rob) + max(right_rob, right_not_rob)

        return (rob_current, not_rob_current)

    rob_root, not_rob_root = dfs(root)
    return max(rob_root, not_rob_root)
```

**Java Solution:**
```java
public int rob(TreeNode root) {
    int[] result = dfs(root);
    return Math.max(result[0], result[1]);
}

private int[] dfs(TreeNode node) {
    if (node == null) {
        return new int[]{0, 0};  // {rob, not_rob}
    }

    int[] left = dfs(node.left);
    int[] right = dfs(node.right);

    // If we rob current, can't rob children
    int robCurrent = node.val + left[1] + right[1];

    // If we don't rob current, take max of children
    int notRobCurrent = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);

    return new int[]{robCurrent, notRobCurrent};
}
```

**Time Complexity:** O(n) where n is number of nodes
**Space Complexity:** O(h) where h is height (recursion stack)

---

## Additional Practice Problems

### 9. LC 1137: N-th Tribonacci Number
**Difficulty:** Easy

**Why It's Good Practice:**
- Extension of Fibonacci with 3-way recurrence
- Practice with 3 previous states instead of 2
- Reinforces space optimization with multiple variables
- Good warm-up for more complex 1D DP

**Hint:** `T(n) = T(n-1) + T(n-2) + T(n-3)`

---

### 10. LC 256: Paint House
**Difficulty:** Medium

**Why It's Good Practice:**
- Multi-choice decision at each step (3 colors)
- State tracking with multiple options
- Practice with 2D state compressed into 1D
- Real-world optimization problem

**Hint:** `dp[i][color] = cost[i][color] + min(dp[i-1][other_colors])`

---

### 11. LC 983: Minimum Cost For Tickets
**Difficulty:** Medium

**Why It's Good Practice:**
- Variable step sizes (1, 7, 30 days)
- Complex recurrence with multiple lookback distances
- Combines array traversal with DP
- Practical scheduling problem

**Hint:** `dp[i] = min(dp[i-1] + cost[1day], dp[i-7] + cost[7day], dp[i-30] + cost[30day])`

---

## Common Pitfalls

1. **Off-by-one errors:** Confusing array indices vs. problem indices (especially in climbing stairs)
2. **Base case initialization:** Forgetting to handle n=0, n=1 cases separately
3. **Space optimization bugs:** Incorrect variable updates when using O(1) space
4. **Circular constraints:** Forgetting to handle first/last adjacency (House Robber II)
5. **String indexing:** Edge cases with empty strings or strings starting with '0' (Decode Ways)
6. **Integer overflow:** Not using appropriate data types for large Fibonacci numbers

## Tips and Tricks

1. **Identify the pattern:** If current state depends on previous states linearly, use 1D DP
2. **Space optimization:** If only last k states needed, use k variables instead of array
3. **Fibonacci variations:** Many problems are disguised Fibonacci (stairs, robbing, decoding)
4. **Start simple:** Write O(n) space solution first, then optimize to O(1)
5. **Draw the DP table:** Visualize first few values to verify recurrence relation
6. **Handle edge cases:** Empty input, single element, negative values
7. **Bottom-up preferred:** Usually more intuitive than top-down for 1D problems
8. **Variable naming:** Use `prev`, `curr`, `next` for clarity in space-optimized versions

## Space Optimization Techniques

### From O(n) to O(1)

**When you can optimize:**
- Recurrence only depends on constant number of previous states
- Examples: `dp[i]` depends only on `dp[i-1]` and `dp[i-2]`

**How to optimize:**
```python
# Original O(n) space
dp = [0] * n
for i in range(n):
    dp[i] = dp[i-1] + dp[i-2]

# Optimized O(1) space
prev2, prev1 = initial_values
for i in range(n):
    curr = prev1 + prev2
    prev2, prev1 = prev1, curr
```

### Sliding Window Technique
When recurrence depends on last k elements:
```python
from collections import deque

window = deque([initial_values], maxlen=k)
for i in range(k, n):
    curr = sum(window)  # or other operation
    window.append(curr)
```

## Complexity Analysis Summary

| Problem | Time | Space (Original) | Space (Optimized) |
|---------|------|------------------|-------------------|
| Fibonacci | O(n) | O(n) | O(1) |
| Climbing Stairs | O(n) | O(n) | O(1) |
| House Robber | O(n) | O(n) | O(1) |
| Decode Ways | O(n) | O(n) | O(1) |
| Delete and Earn | O(n + m) | O(m) | O(1)* |
| House Robber III | O(n) | O(h) | O(h) |

*where m = max(nums), h = height of tree

## DP Table Visualization Examples

### Example 1: Fibonacci (n=6)
```
i:     0  1  2  3  4  5  6
fib:   0  1  1  2  3  5  8
calc:  *  *  0+1 1+1 1+2 2+3 3+5
```

### Example 2: Climbing Stairs (n=4)
```
Step:    0  1  2  3  4
Ways:    1  1  2  3  5
From:    -  -  0,1 1,2 2,3
Meaning: Can reach step 4 from step 2 (2 ways) or step 3 (3 ways) = 5 ways
```

### Example 3: House Robber [1,2,3,1]
```
Index:   0  1  2  3
Value:   1  2  3  1
dp:      1  2  4  4
Choice:  R  R  R+1 4 vs 1+2
Max:     1  2  4  4
```

## Related Patterns
- Pattern 33: 0/1 Knapsack (2D DP extension)
- Pattern 35: Longest Common Subsequence (2D DP)
- Pattern 40: Longest Increasing Subsequence
- Pattern 41: Stock Problems (state machine DP)

---

**Next Pattern:** [Pattern 31: Kadane's Algorithm](../Pattern-31-Kadanes-Algorithm/README.md)
