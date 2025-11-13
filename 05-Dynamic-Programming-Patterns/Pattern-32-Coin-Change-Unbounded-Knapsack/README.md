# Pattern 32: Coin Change / Unbounded Knapsack

## Overview
The Coin Change / Unbounded Knapsack pattern is used when you have unlimited quantities of items and need to find combinations, permutations, or optimal selections to achieve a target. Unlike 0/1 Knapsack where each item can be used once, here items can be reused infinitely. This pattern is fundamental for currency exchange, combination sum, and resource allocation problems.

## Key Characteristics
- **Items can be reused unlimited times**
- **State Definition:** `dp[i]` = optimal solution to achieve value/weight i
- **Build up from smaller subproblems:** Use previously computed states
- **Two approaches:** Combinations (order doesn't matter) vs Permutations (order matters)
- **Time Complexity:** O(n × target) where n is number of items
- **Space Complexity:** O(target) for 1D DP

## When to Use This Pattern
- Coin change problems (minimum coins, number of ways)
- Making target amount with unlimited items
- Finding combinations/permutations that sum to target
- Resource allocation with reusable resources
- Any "unbounded" knapsack variant

## DP State Definition and Transitions

### Minimum Coins/Items
```
State: dp[i] = minimum number of coins to make amount i
Transition: dp[i] = min(dp[i], dp[i - coin] + 1) for each coin
Base Case: dp[0] = 0 (0 coins needed for amount 0)
Result: dp[target]
```

### Number of Combinations (Order Doesn't Matter)
```
State: dp[i] = number of combinations to make amount i
Transition: dp[i] += dp[i - coin] for each coin
Base Case: dp[0] = 1 (one way to make 0: use nothing)
Loop: Iterate coins first, then amounts (for combinations)
```

### Number of Permutations (Order Matters)
```
State: dp[i] = number of permutations to make amount i
Transition: dp[i] += dp[i - coin] for each coin
Base Case: dp[0] = 1
Loop: Iterate amounts first, then coins (for permutations)
```

## Template Code

### Top-Down (Memoization) - Minimum Coins

```python
def coin_change_top_down(coins, amount):
    """
    Find minimum number of coins to make amount
    """
    memo = {}

    def dp(remaining):
        # Base cases
        if remaining == 0:
            return 0
        if remaining < 0:
            return float('inf')

        # Check memo
        if remaining in memo:
            return memo[remaining]

        # Try all coins
        min_coins = float('inf')
        for coin in coins:
            result = dp(remaining - coin)
            if result != float('inf'):
                min_coins = min(min_coins, result + 1)

        memo[remaining] = min_coins
        return min_coins

    result = dp(amount)
    return result if result != float('inf') else -1
```

```java
class Solution {
    private Map<Integer, Integer> memo = new HashMap<>();
    private int[] coins;

    public int coinChange(int[] coins, int amount) {
        this.coins = coins;
        int result = dp(amount);
        return result == Integer.MAX_VALUE ? -1 : result;
    }

    private int dp(int remaining) {
        if (remaining == 0) return 0;
        if (remaining < 0) return Integer.MAX_VALUE;

        if (memo.containsKey(remaining)) {
            return memo.get(remaining);
        }

        int minCoins = Integer.MAX_VALUE;
        for (int coin : coins) {
            int result = dp(remaining - coin);
            if (result != Integer.MAX_VALUE) {
                minCoins = Math.min(minCoins, result + 1);
            }
        }

        memo.put(remaining, minCoins);
        return minCoins;
    }
}
```

### Bottom-Up (Tabulation) - Minimum Coins

```python
def coin_change_bottom_up(coins, amount):
    """
    Bottom-up DP for minimum coins
    """
    # Initialize DP table
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    # For each amount from 1 to target
    for i in range(1, amount + 1):
        # Try each coin
        for coin in coins:
            if i >= coin:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);  // Use amount + 1 as "infinity"
    dp[0] = 0;

    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (i >= coin) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }
    }

    return dp[amount] > amount ? -1 : dp[amount];
}
```

### Bottom-Up - Number of Combinations

```python
def coin_change_combinations(coins, amount):
    """
    Count number of combinations to make amount
    Order doesn't matter: [1,2,2] same as [2,1,2]
    """
    dp = [0] * (amount + 1)
    dp[0] = 1  # One way to make 0

    # IMPORTANT: Iterate coins first for combinations
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]

    return dp[amount]
```

```java
public int change(int amount, int[] coins) {
    int[] dp = new int[amount + 1];
    dp[0] = 1;

    // Iterate coins first for combinations
    for (int coin : coins) {
        for (int i = coin; i <= amount; i++) {
            dp[i] += dp[i - coin];
        }
    }

    return dp[amount];
}
```

### Bottom-Up - Number of Permutations

```python
def coin_change_permutations(coins, amount):
    """
    Count number of permutations to make amount
    Order matters: [1,2,2] different from [2,1,2]
    """
    dp = [0] * (amount + 1)
    dp[0] = 1

    # IMPORTANT: Iterate amount first for permutations
    for i in range(1, amount + 1):
        for coin in coins:
            if i >= coin:
                dp[i] += dp[i - coin]

    return dp[amount]
```

## Problems from Spreadsheet

### 1. LC 322: Coin Change
**Difficulty:** Medium

**Problem:** Find the minimum number of coins needed to make a given amount. Return -1 if impossible.

**DP State Definition:**
- `dp[i]` = minimum number of coins to make amount i

**Transition Equation:**
```
dp[i] = min(dp[i], dp[i - coin] + 1) for each coin where coin <= i
Base: dp[0] = 0
```

**DP Table Example (coins=[1,2,5], amount=11):**
```
Amount:  0  1  2  3  4  5  6  7  8  9  10  11
dp:      0  1  1  2  2  1  2  2  3  3   2   3
Coins:   -  1  2  1+2 2+2 5 5+1 5+2 5+3 5+4 5+5 5+5+1

Explanation at amount 11:
- Use coin 1: dp[10] + 1 = 2 + 1 = 3
- Use coin 2: dp[9] + 1 = 3 + 1 = 4
- Use coin 5: dp[6] + 1 = 2 + 1 = 3
- Minimum = 3
```

**Python Solution:**
```python
def coinChange(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0

    for i in range(1, amount + 1):
        for coin in coins:
            if i >= coin:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] != float('inf') else -1
```

**Java Solution:**
```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);
    dp[0] = 0;

    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (i >= coin) {
                dp[i] = Math.min(dp[i], dp[i - coin] + 1);
            }
        }
    }

    return dp[amount] > amount ? -1 : dp[amount];
}
```

**Time Complexity:** O(amount × coins)
**Space Complexity:** O(amount)

---

### 2. LC 518: Coin Change II
**Difficulty:** Medium

**Problem:** Count the number of combinations that make up the amount. Order doesn't matter.

**DP State Definition:**
- `dp[i]` = number of combinations to make amount i

**Transition Equation:**
```
dp[i] += dp[i - coin] for each coin
Base: dp[0] = 1 (one way to make 0)

CRITICAL: Loop coins OUTER, amount INNER for combinations
```

**DP Table Example (coins=[1,2,5], amount=5):**
```
After processing coin 1:
Amount: 0  1  2  3  4  5
dp:     1  1  1  1  1  1
(Only using 1's: one way for each amount)

After processing coin 2:
Amount: 0  1  2  3  4  5
dp:     1  1  2  2  3  3
(Can now use 2's: [2], [1,1] for 2; [2,2], [1,1,1,1], [1,1,2] for 4)

After processing coin 5:
Amount: 0  1  2  3  4  5
dp:     1  1  2  2  3  4
(Added [5] as a way to make 5)
```

**Why order matters in loops:**
```
Coins outer → Combinations: [1,2] and [2,1] counted as same
Amount outer → Permutations: [1,2] and [2,1] counted as different
```

**Python Solution:**
```python
def change(amount, coins):
    dp = [0] * (amount + 1)
    dp[0] = 1

    # CRITICAL: coins first for combinations
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]

    return dp[amount]
```

**Java Solution:**
```java
public int change(int amount, int[] coins) {
    int[] dp = new int[amount + 1];
    dp[0] = 1;

    for (int coin : coins) {
        for (int i = coin; i <= amount; i++) {
            dp[i] += dp[i - coin];
        }
    }

    return dp[amount];
}
```

**Time Complexity:** O(amount × coins)
**Space Complexity:** O(amount)

---

### 3. LC 377: Combination Sum IV
**Difficulty:** Medium

**Problem:** Count the number of permutations that make up the target. Order matters.

**DP State Definition:**
- `dp[i]` = number of permutations to make amount i

**Transition Equation:**
```
dp[i] += dp[i - num] for each num
Base: dp[0] = 1

CRITICAL: Loop amount OUTER, nums INNER for permutations
```

**DP Table Example (nums=[1,2,3], target=4):**
```
Amount: 0  1  2  3  4
dp:     1  1  2  4  7

Explanation:
dp[0] = 1 (base case)
dp[1] = 1 ([1])
dp[2] = 2 ([1,1], [2])
dp[3] = 4 ([1,1,1], [1,2], [2,1], [3])
dp[4] = 7 ([1,1,1,1], [1,1,2], [1,2,1], [2,1,1], [1,3], [3,1], [2,2])

Notice: [1,3] and [3,1] are different (permutations)
```

**Combinations vs Permutations:**
```
Combinations (order doesn't matter):
coins=[1,2], amount=3
Results: [1,1,1], [1,2]
Count: 2

Permutations (order matters):
nums=[1,2], target=3
Results: [1,1,1], [1,2], [2,1]
Count: 3
```

**Python Solution:**
```python
def combinationSum4(nums, target):
    dp = [0] * (target + 1)
    dp[0] = 1

    # CRITICAL: target first for permutations
    for i in range(1, target + 1):
        for num in nums:
            if i >= num:
                dp[i] += dp[i - num]

    return dp[target]
```

**Java Solution:**
```java
public int combinationSum4(int[] nums, int target) {
    int[] dp = new int[target + 1];
    dp[0] = 1;

    for (int i = 1; i <= target; i++) {
        for (int num : nums) {
            if (i >= num) {
                dp[i] += dp[i - num];
            }
        }
    }

    return dp[target];
}
```

**Time Complexity:** O(target × nums)
**Space Complexity:** O(target)

---

## Additional Practice Problems

### 4. LC 279: Perfect Squares
**Difficulty:** Medium

**Why It's Good Practice:**
- Classic unbounded knapsack variant
- Coins are perfect squares [1, 4, 9, 16, ...]
- Find minimum count to sum to target
- Good for understanding the pattern transformation

**Hint:** `dp[i] = min(dp[i], dp[i - j*j] + 1)` for all j where j² ≤ i

---

### 5. LC 983: Minimum Cost For Tickets
**Difficulty:** Medium

**Why It's Good Practice:**
- Unbounded knapsack with non-uniform costs
- Three ticket types: 1-day, 7-day, 30-day
- Practice with variable "coin" sizes
- Real-world scheduling problem

**Hint:** `dp[i] = min(dp[i-1] + cost[0], dp[i-7] + cost[1], dp[i-30] + cost[2])`

---

### 6. LC 139: Word Break
**Difficulty:** Medium

**Why It's Good Practice:**
- String version of unbounded knapsack
- Break string into dictionary words
- Can reuse words unlimited times
- Good bridge to Pattern 34

**Hint:** `dp[i] = true if any dp[j] && s[j:i] in wordDict`

---

## Common Pitfalls

1. **Loop order confusion:** Coins outer (combinations) vs amount outer (permutations)
2. **Integer overflow:** Use long or check bounds when counting combinations
3. **Infinity representation:** Use `amount + 1` or `float('inf')` for impossible states
4. **Base case:** Forgetting `dp[0] = 0` (min) or `dp[0] = 1` (count)
5. **Index bounds:** Checking `i >= coin` before accessing `dp[i - coin]`
6. **0/1 vs Unbounded:** Using items multiple times vs once
7. **Return value:** Checking if result is still infinity (impossible case)

## Tips and Tricks

1. **Identify unlimited use:** Key indicator for unbounded knapsack
2. **Loop order matters:**
   - Combinations: `for coin: for amount:`
   - Permutations: `for amount: for coin:`
3. **Start from small:** Build up from smaller amounts to target
4. **Base case intuition:**
   - Minimum: 0 coins for amount 0
   - Count: 1 way to make 0 (do nothing)
5. **Space optimization:** Only need 1D array (current amounts)
6. **Debugging:** Print DP table for small examples to verify logic
7. **Variants:** Same pattern for squares, strings, combinations
8. **Overflow handling:** Use modulo for counting problems if specified

## Space Optimization Techniques

### Already Optimized (1D)
The bottom-up solutions shown are already space-optimized using 1D array:

```python
# This is O(amount) space - optimal
dp = [0] * (amount + 1)
for coin in coins:
    for i in range(coin, amount + 1):
        dp[i] += dp[i - coin]
```

### No Further Optimization Possible
Unlike some DP patterns, we need the entire `dp` array because:
- Each amount depends on multiple previous amounts
- We don't know which previous states we'll need
- Pattern requires random access to dp[i - coin] for any coin

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Coin Change (min) | O(amount × n) | O(amount) | n = number of coins |
| Coin Change II (combinations) | O(amount × n) | O(amount) | Loop order: coins first |
| Combination Sum IV (permutations) | O(target × n) | O(target) | Loop order: target first |
| Perfect Squares | O(n × √n) | O(n) | Coins = [1,4,9,...] |
| Unbounded Knapsack | O(W × n) | O(W) | W = weight capacity |

## DP Table Visualization Examples

### Example 1: Coin Change - Minimum Coins
```
coins = [1, 2, 5], amount = 11

Amount:     0   1   2   3   4   5   6   7   8   9   10  11
dp:         0   1   1   2   2   1   2   2   3   3   2   3
Use coin:   -   1   2  1+2 2×2  5  5+1 5+2 5+3 5+4 5×2 5×2+1

Step by step for amount 11:
- Try coin 1: dp[11-1] + 1 = dp[10] + 1 = 2 + 1 = 3 ✓
- Try coin 2: dp[11-2] + 1 = dp[9] + 1 = 3 + 1 = 4
- Try coin 5: dp[11-5] + 1 = dp[6] + 1 = 2 + 1 = 3 ✓
Result: min(3, 4, 3) = 3
```

### Example 2: Coin Change II - Combinations
```
coins = [1, 2, 5], amount = 5

After coin 1:
Amount: 0  1  2  3  4  5
dp:     1  1  1  1  1  1

After coin 2:
Amount: 0  1  2  3  4  5
dp:     1  1  2  2  3  3
        ↑  ↑  ↑  ↑  ↑  ↑
       [∅] [1] [2] [1,2] [2,2] [1,2,2]
                [1,1]  [1,1,2] [1,1,2,1]
                          [1,1,1,1]

After coin 5:
Amount: 0  1  2  3  4  5
dp:     1  1  2  2  3  4
                        ↑ added [5]

Result: 4 combinations = [5], [1,1,1,1,1], [1,1,1,2], [1,2,2]
```

### Example 3: Combination Sum IV - Permutations
```
nums = [1, 2, 3], target = 4

Amount: 0  1  2  3   4
dp:     1  1  2  4   7

Building dp[4]:
- Use 1: dp[4-1] = dp[3] = 4 ways (append 1 to each way for 3)
- Use 2: dp[4-2] = dp[2] = 2 ways (append 2 to each way for 2)
- Use 3: dp[4-3] = dp[1] = 1 way  (append 3 to way for 1)
Total: 4 + 2 + 1 = 7 ways

The 7 permutations:
[1,1,1,1], [1,1,2], [1,2,1], [2,1,1], [1,3], [3,1], [2,2]
```

## Combinations vs Permutations - Visual Comparison

```
Problem: Make amount 3 with coins [1, 2]

COMBINATIONS (order doesn't matter):
Loop: for coin in coins:
        for amount in range:

Result: [[1,1,1], [1,2]]
Count: 2

Code pattern:
for coin in coins:        # ← COIN FIRST
    for i in range(coin, amount+1):
        dp[i] += dp[i-coin]


PERMUTATIONS (order matters):
Loop: for amount in range:
        for coin in coins:

Result: [[1,1,1], [1,2], [2,1]]
Count: 3

Code pattern:
for i in range(1, target+1):    # ← AMOUNT FIRST
    for num in nums:
        if i >= num:
            dp[i] += dp[i-num]
```

## Related Patterns
- Pattern 33: 0/1 Knapsack (items used once)
- Pattern 30: 1D Array DP (foundation)
- Pattern 34: Word Break (string variant)
- Pattern 40: Longest Increasing Subsequence

---

**Next Pattern:** [Pattern 33: 0/1 Knapsack Subset Sum](../Pattern-33-01-Knapsack-Subset-Sum/README.md)
