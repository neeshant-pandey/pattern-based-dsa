# Pattern 33: 0/1 Knapsack / Subset Sum

## Overview
The 0/1 Knapsack pattern is a fundamental DP technique where each item can be used at most once. You must decide for each item: include it or exclude it. This pattern is essential for subset selection problems, partition problems, and resource allocation where items cannot be reused.

## Key Characteristics
- **Each item used at most once** (0 or 1 times)
- **State Definition:** `dp[i][w]` = optimal value using first i items with capacity/target w
- **Binary choice:** For each item, include it OR exclude it
- **Build 2D table:** Rows = items, Columns = capacity/target
- **Space Optimization:** Can reduce to 1D by iterating backwards
- **Time Complexity:** O(n × W) where n = items, W = capacity
- **Space Complexity:** O(n × W) or O(W) with optimization

## When to Use This Pattern
- Subset sum problems (can we make target sum?)
- Partition problems (split array into equal sum subsets)
- Target sum with +/- operations
- Selecting items with weight/value constraints
- Each item used maximum once

## DP State Definition and Transitions

### 2D DP State
```
State: dp[i][w] = optimal solution using first i items with capacity w

Transition:
For item i with weight/value v:
  - Don't take: dp[i][w] = dp[i-1][w]
  - Take (if possible): dp[i][w] = dp[i-1][w-v] + v (or some operation)
  - Final: dp[i][w] = max/min/OR of above choices

Base Case:
dp[0][0] = true/0 (no items, zero capacity)
dp[0][w] = false/inf (no items, positive capacity usually impossible)
```

### 1D Space-Optimized
```
State: dp[w] = optimal solution with capacity w

Key: Iterate BACKWARDS to avoid using same item twice
for item in items:
    for w in range(target, item-1, -1):  # Backwards!
        dp[w] = update based on dp[w-item]
```

## Template Code

### Top-Down (Memoization) - Subset Sum

```python
def subset_sum_top_down(nums, target):
    """
    Can we make target using subset of nums?
    """
    memo = {}

    def dp(index, remaining):
        # Base cases
        if remaining == 0:
            return True
        if remaining < 0 or index >= len(nums):
            return False

        # Check memo
        if (index, remaining) in memo:
            return memo[(index, remaining)]

        # Include current number or exclude it
        include = dp(index + 1, remaining - nums[index])
        exclude = dp(index + 1, remaining)

        memo[(index, remaining)] = include or exclude
        return memo[(index, remaining)]

    return dp(0, target)
```

```java
class Solution {
    private Map<String, Boolean> memo = new HashMap<>();
    private int[] nums;

    public boolean canPartition(int[] nums, int target) {
        this.nums = nums;
        return dp(0, target);
    }

    private boolean dp(int index, int remaining) {
        if (remaining == 0) return true;
        if (remaining < 0 || index >= nums.length) return false;

        String key = index + "," + remaining;
        if (memo.containsKey(key)) {
            return memo.get(key);
        }

        boolean include = dp(index + 1, remaining - nums[index]);
        boolean exclude = dp(index + 1, remaining);

        boolean result = include || exclude;
        memo.put(key, result);
        return result;
    }
}
```

### Bottom-Up (Tabulation) - 2D

```python
def subset_sum_2d(nums, target):
    """
    2D DP table approach
    """
    n = len(nums)
    # dp[i][s] = can we make sum s using first i items?
    dp = [[False] * (target + 1) for _ in range(n + 1)]

    # Base case: sum 0 is always possible (empty subset)
    for i in range(n + 1):
        dp[i][0] = True

    # Fill table
    for i in range(1, n + 1):
        for s in range(target + 1):
            # Don't take current item
            dp[i][s] = dp[i-1][s]

            # Take current item (if possible)
            if s >= nums[i-1]:
                dp[i][s] = dp[i][s] or dp[i-1][s - nums[i-1]]

    return dp[n][target]
```

```java
public boolean subsetSum(int[] nums, int target) {
    int n = nums.length;
    boolean[][] dp = new boolean[n + 1][target + 1];

    // Base case
    for (int i = 0; i <= n; i++) {
        dp[i][0] = true;
    }

    for (int i = 1; i <= n; i++) {
        for (int s = 0; s <= target; s++) {
            // Don't take
            dp[i][s] = dp[i-1][s];

            // Take if possible
            if (s >= nums[i-1]) {
                dp[i][s] = dp[i][s] || dp[i-1][s - nums[i-1]];
            }
        }
    }

    return dp[n][target];
}
```

### Bottom-Up (Tabulation) - 1D Space-Optimized

```python
def subset_sum_optimized(nums, target):
    """
    Space-optimized 1D DP
    CRITICAL: Iterate backwards to avoid using same item twice
    """
    dp = [False] * (target + 1)
    dp[0] = True  # Can always make 0

    for num in nums:
        # MUST iterate backwards!
        for s in range(target, num - 1, -1):
            dp[s] = dp[s] or dp[s - num]

    return dp[target]
```

```java
public boolean subsetSum(int[] nums, int target) {
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;

    for (int num : nums) {
        // Iterate backwards!
        for (int s = target; s >= num; s--) {
            dp[s] = dp[s] || dp[s - num];
        }
    }

    return dp[target];
}
```

## Problems from Spreadsheet

### 1. LC 416: Partition Equal Subset Sum
**Difficulty:** Medium

**Problem:** Can you partition array into two subsets with equal sum?

**DP State Definition:**
- `dp[i][s]` = can we make sum s using first i numbers?
- If total sum is odd, return false
- Target = total_sum / 2
- Answer = can we make target sum?

**Transition Equation:**
```
dp[i][s] = dp[i-1][s] OR dp[i-1][s - nums[i-1]]
           (exclude)    (include if s >= nums[i-1])
Base: dp[i][0] = true (can always make 0)
```

**DP Table Example (nums=[1,5,11,5]):**
```
Total sum = 22, target = 11

      Sum: 0  1  2  3  4  5  6  7  8  9  10  11
Use []:    T  F  F  F  F  F  F  F  F  F  F   F
Use [1]:   T  T  F  F  F  F  F  F  F  F  F   F
Use [1,5]: T  T  F  F  F  T  T  F  F  F  F   F
Use [1,5,11]: T T F F F T T F F F F  T
                                        ↑
Can make 11? YES → Return true
```

**Python Solution (Space-Optimized):**
```python
def canPartition(nums):
    total = sum(nums)

    # If odd sum, can't partition equally
    if total % 2 != 0:
        return False

    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True

    for num in nums:
        # Iterate backwards to avoid using same number twice
        for s in range(target, num - 1, -1):
            dp[s] = dp[s] or dp[s - num]

    return dp[target]
```

**Java Solution:**
```java
public boolean canPartition(int[] nums) {
    int total = 0;
    for (int num : nums) total += num;

    if (total % 2 != 0) return false;

    int target = total / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;

    for (int num : nums) {
        for (int s = target; s >= num; s--) {
            dp[s] = dp[s] || dp[s - num];
        }
    }

    return dp[target];
}
```

**Time Complexity:** O(n × sum)
**Space Complexity:** O(sum)

---

### 2. LC 494: Target Sum
**Difficulty:** Medium

**Problem:** Assign +/- to each number to make target sum. Count number of ways.

**DP State Definition:**
- Split into positive sum P and negative sum N
- P - N = target
- P + N = total
- Solving: P = (target + total) / 2
- Problem reduces to: count subsets with sum P

**Mathematical Transformation:**
```
Let P = sum of positive numbers, N = sum of negative numbers
P - N = target ... (1)
P + N = total  ... (2)

Adding (1) and (2):
2P = target + total
P = (target + total) / 2

Problem: Count subsets with sum P
```

**Transition Equation:**
```
dp[i][s] = number of ways to make sum s using first i numbers
dp[i][s] = dp[i-1][s] + dp[i-1][s - nums[i-1]]
           (exclude)    (include)
Base: dp[0][0] = 1 (one way to make 0: use nothing)
```

**DP Table Example (nums=[1,1,1,1,1], target=3):**
```
Total = 5, P = (3+5)/2 = 4
Count subsets with sum 4:

      Sum: 0  1  2  3  4
Use []:    1  0  0  0  0
Use [1]:   1  1  0  0  0
Use [1,1]: 1  2  1  0  0
Use [1,1,1]: 1 3  3  1  0
Use [1,1,1,1]: 1 4 6 4  1
Use [1,1,1,1,1]: 1 5 10 10 5
                           ↑
Answer: 5 ways

The 5 ways: [+1+1+1+1-1], [+1+1+1-1+1], [+1+1-1+1+1], [+1-1+1+1+1], [-1+1+1+1+1]
```

**Python Solution:**
```python
def findTargetSumWays(nums, target):
    total = sum(nums)

    # Check if possible
    if abs(target) > total or (target + total) % 2 != 0:
        return 0

    # Transform to subset sum problem
    subset_sum = (target + total) // 2

    # Count subsets with this sum
    dp = [0] * (subset_sum + 1)
    dp[0] = 1  # One way to make 0

    for num in nums:
        # Iterate backwards
        for s in range(subset_sum, num - 1, -1):
            dp[s] += dp[s - num]

    return dp[subset_sum]
```

**Java Solution:**
```java
public int findTargetSumWays(int[] nums, int target) {
    int total = 0;
    for (int num : nums) total += num;

    // Check if possible
    if (Math.abs(target) > total || (target + total) % 2 != 0) {
        return 0;
    }

    int subsetSum = (target + total) / 2;

    int[] dp = new int[subsetSum + 1];
    dp[0] = 1;

    for (int num : nums) {
        for (int s = subsetSum; s >= num; s--) {
            dp[s] += dp[s - num];
        }
    }

    return dp[subsetSum];
}
```

**Time Complexity:** O(n × sum)
**Space Complexity:** O(sum)

---

## Additional Practice Problems

### 3. LC 698: Partition to K Equal Sum Subsets
**Difficulty:** Medium

**Why It's Good Practice:**
- Extension of equal partition to K partitions
- Combines 0/1 knapsack with backtracking
- Practice with state space exploration
- More complex than binary partition

**Hint:** Check if sum divisible by k, then use backtracking with memoization

---

### 4. LC 1049: Last Stone Weight II
**Difficulty:** Medium

**Why It's Good Practice:**
- Disguised partition problem
- Minimize difference between two subsets
- Practice problem transformation
- Similar to equal partition but with optimization

**Hint:** Minimize |sum1 - sum2|, equivalent to finding subset closest to total/2

---

### 5. LC 474: Ones and Zeroes
**Difficulty:** Medium

**Why It's Good Practice:**
- 2D knapsack (two constraints: 0s and 1s)
- Extension to multiple resource constraints
- Practice with 3D DP → 2D optimization
- Good for mastering multi-dimensional knapsack

**Hint:** `dp[i][j]` = max strings with i zeros and j ones

---

## Common Pitfalls

1. **Forward iteration:** Using `for s in range(num, target+1)` turns into unbounded knapsack
2. **Odd sum partition:** Forgetting to check if total sum is odd (impossible to partition)
3. **Overflow in sum:** Large arrays might overflow, use long or check bounds
4. **Off-by-one:** Confusing dp[i][s] indexing with nums[i-1]
5. **Target sum transformation:** Forgetting to check if (target + total) is even
6. **Base case:** Not initializing dp[0] correctly
7. **Negative numbers:** Target sum can be negative, need offset or different approach

## Tips and Tricks

1. **Backward iteration:** Key to 1D optimization in 0/1 knapsack
2. **Why backward?** Prevents using same item multiple times in single iteration
3. **Forward = Unbounded:** Forward iteration allows reuse (unbounded knapsack)
4. **Problem transformation:**
   - Partition → subset sum (target = total/2)
   - Target sum → subset sum with formula P = (target + total) / 2
5. **Space optimization:** 2D → 1D by processing in reverse
6. **Boolean vs Count:**
   - Boolean: use OR (`dp[s] = dp[s] or dp[s-num]`)
   - Count: use ADD (`dp[s] += dp[s-num]`)
7. **Debugging:** Print DP table for small examples
8. **Early termination:** Check feasibility before DP (odd sum, target > total)

## Space Optimization Techniques

### From 2D to 1D

**Why backwards iteration works:**
```python
# 2D version:
for i in range(1, n+1):
    for s in range(target+1):
        dp[i][s] = dp[i-1][s] or dp[i-1][s-num]
        #          previous row    previous row

# 1D version (forward - WRONG):
for num in nums:
    for s in range(num, target+1):
        dp[s] = dp[s] or dp[s-num]
        #       old value  MIGHT BE NEW VALUE (wrong!)

# 1D version (backward - CORRECT):
for num in nums:
    for s in range(target, num-1, -1):
        dp[s] = dp[s] or dp[s-num]
        #       old value  guaranteed old value (correct!)
```

**Visual Example:**
```
nums = [1, 2], target = 3

FORWARD iteration (WRONG for 0/1):
Initial: [T, F, F, F]
After 1: [T, T, F, F]
Process 2:
  s=2: dp[2] = dp[2] or dp[0] = T
  s=3: dp[3] = dp[3] or dp[1] = T (uses newly updated dp[1]!)
Result: [T, T, T, T] - WRONG! Used 1 twice

BACKWARD iteration (CORRECT):
Initial: [T, F, F, F]
After 1: [T, T, F, F]
Process 2:
  s=3: dp[3] = dp[3] or dp[1] = T (uses old dp[1])
  s=2: dp[2] = dp[2] or dp[0] = T
Result: [T, T, T, T] - Same result but logic is correct
```

## Complexity Analysis Summary

| Problem | Time | Space (2D) | Space (1D) |
|---------|------|------------|------------|
| Subset Sum | O(n × target) | O(n × target) | O(target) |
| Equal Partition | O(n × sum) | O(n × sum) | O(sum) |
| Target Sum | O(n × sum) | O(n × sum) | O(sum) |
| 0/1 Knapsack | O(n × W) | O(n × W) | O(W) |
| K Partition | O(k × 2ⁿ) | O(2ⁿ) | - |

## DP Table Visualization Examples

### Example 1: Partition Equal Subset Sum
```
nums = [1, 5, 11, 5], target = 11

2D DP Table (rows=items, cols=sums):
        0   1   2   3   4   5   6   7   8   9  10  11
[]      T   F   F   F   F   F   F   F   F   F   F   F
[1]     T   T   F   F   F   F   F   F   F   F   F   F
[1,5]   T   T   F   F   F   T   T   F   F   F   F   F
[1,5,11] T  T   F   F   F   T   T   F   F   F   F   T
[1,5,11,5] T T  F   F   F   T   T   F   F   F   T   T
                                                 ↑   ↑

Can make 10 and 11, but we need 11 → TRUE

Path to make 11:
- Use 11: sum=11 ✓
- Use 1+5+5: sum=11 ✓
```

### Example 2: Target Sum
```
nums = [1, 1, 1, 1, 1], target = 3
Total = 5, P = (3+5)/2 = 4
Count subsets with sum 4:

        0   1   2   3   4
[]      1   0   0   0   0
[1]     1   1   0   0   0
[1,1]   1   2   1   0   0
[1,1,1] 1   3   3   1   0
[1,1,1,1] 1 4   6   4   1
[1,1,1,1,1] 1 5 10  10  5
                         ↑
Answer: 5 ways to make sum 4

Explanation of dp[2][4]:
From dp[1][4]=1 (don't take second 1): 1 way
From dp[1][3]=4 (take second 1): 4 ways
Total: 1 way
```

### Example 3: Why Backward Iteration Matters
```
nums = [2, 3], target = 5

FORWARD (Wrong for 0/1):
Initial:      [T, F, F, F, F, F]
After 2:      [T, F, T, F, F, F]
After 3:
  Process 3:  [T, F, T, T, F, F]
  Process 4:  [T, F, T, T, F, F] (3 not reachable)
  Process 5:  [T, F, T, T, F, T] ← Used newly updated dp[2]! (2+3, but 2 was from this iteration)

BACKWARD (Correct):
Initial:      [T, F, F, F, F, F]
After 2:      [T, F, T, F, F, F]
After 3:
  Process 5:  [T, F, T, F, F, T] (from dp[2])
  Process 4:  [T, F, T, F, F, T] (4-3=1 not reachable)
  Process 3:  [T, F, T, T, F, T] (from dp[0])
Result: Only uses each number once ✓
```

## 0/1 vs Unbounded Knapsack Comparison

```
PROBLEM: Make target=5 with items [2, 3]

0/1 KNAPSACK (Each item once):
Code:
  for num in nums:
      for s in range(target, num-1, -1):  # BACKWARD
          dp[s] = dp[s] or dp[s-num]

Result: [T, F, T, T, F, T]
        Can make: 0, 2, 3, 5
        (5 = 2+3 using each once)

UNBOUNDED KNAPSACK (Items reusable):
Code:
  for num in nums:
      for s in range(num, target+1):  # FORWARD
          dp[s] = dp[s] or dp[s-num]

Result: [T, F, T, T, T, T]
        Can make: 0, 2, 3, 4, 5
        (4 = 2+2, 5 = 2+3 or 2+2+2... etc)
```

## Related Patterns
- Pattern 32: Unbounded Knapsack (items reusable)
- Pattern 30: 1D Array DP (simpler state)
- Pattern 34: Word Break (string variant)
- Two Pointers: Two Sum (simpler target sum)

---

**Next Pattern:** [Pattern 34: Word Break](../Pattern-34-Word-Break/README.md)
