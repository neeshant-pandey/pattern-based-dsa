# Pattern 55: Buy/Sell Stock (Greedy)

## Overview
The Buy/Sell Stock pattern uses greedy strategies to maximize profit from stock trading with various constraints. The core insight is that we can make locally optimal decisions (buy at local minima, sell at local maxima) that lead to globally optimal profit. Different variants impose different constraints: single transaction, unlimited transactions, cooldown periods, or transaction fees.

## Key Characteristics
- Track minimum price seen so far (for single transaction)
- Accumulate all positive differences (for unlimited transactions)
- Make local optimal decisions that lead to global optimum
- Time Complexity: O(n) single pass through prices
- Space Complexity: O(1) for greedy, O(n) for DP variants

## The Greedy Choice

**Greedy Strategy (Single Transaction):** Buy at the minimum price seen so far, sell at current price if profit is maximum.

**Greedy Strategy (Unlimited Transactions):** Capture every upward price movement by buying before any increase and selling at the peak.

**Why It Works:**

**For Single Transaction (LC 121):**
1. If we sell on day i, we want to have bought on the cheapest day before i
2. We can track minimum price in one pass
3. Maximum profit at day i = prices[i] - min_price_before_i
4. Global maximum is the max of all such local maxima

**For Unlimited Transactions (LC 122):**
1. Profit = sum of all positive price differences
2. If prices[i+1] > prices[i], we should buy at i and sell at i+1
3. Multiple small profits = one large profit across the same range
4. Example: prices [1,3,5] → (3-1)+(5-3) = 4 = (5-1)

**Proof of Correctness:**

**Single Transaction:**
- Let optimal solution sell on day j after buying on day i (i < j)
- Our greedy approach tracks min_price = min(prices[0...j-1])
- On day j, we compute profit = prices[j] - min_price
- This gives us max profit possible with sale on day j
- Taking maximum over all j gives optimal solution

**Unlimited Transactions:**
- **Claim:** Sum of all positive differences = maximum achievable profit
- **Proof:** Any valid transaction buying at day i, selling at day j (i < j) with profit P can be decomposed:
  - P = prices[j] - prices[i] = Σ(prices[k+1] - prices[k]) for k = i to j-1
  - This sum includes both positive and negative differences
  - Negative differences reduce profit, so we exclude them
  - Only summing positive differences gives maximum profit

## When to Use This Pattern
- Stock trading problems with buy/sell decisions
- Maximizing profit from price fluctuations
- Single or multiple transaction constraints
- Problems involving cooldown, transaction fees
- Any problem where you can "buy low, sell high" repeatedly

## Template Code

```python
def max_profit_single_transaction(prices):
    """
    Template for single transaction (buy once, sell once)
    LC 121: Best Time to Buy and Sell Stock
    """
    if not prices:
        return 0

    min_price = float('inf')
    max_profit = 0

    for price in prices:
        # Update minimum price seen so far
        min_price = min(min_price, price)

        # Calculate profit if we sell today
        profit = price - min_price

        # Update maximum profit
        max_profit = max(max_profit, profit)

    return max_profit

def max_profit_unlimited_transactions(prices):
    """
    Template for unlimited transactions
    LC 122: Best Time to Buy and Sell Stock II
    """
    if not prices:
        return 0

    profit = 0

    # Capture every upward movement
    for i in range(1, len(prices)):
        if prices[i] > prices[i-1]:
            profit += prices[i] - prices[i-1]

    return profit

def max_profit_with_cooldown(prices):
    """
    Template for unlimited transactions with cooldown
    LC 309: Best Time to Buy and Sell Stock with Cooldown
    Requires DP, not pure greedy
    """
    if len(prices) <= 1:
        return 0

    # States: hold stock, sold (in cooldown), rest (can buy)
    hold = -prices[0]  # Max profit while holding stock
    sold = 0           # Max profit after selling (cooldown)
    rest = 0           # Max profit while resting (can buy)

    for price in prices[1:]:
        prev_hold = hold
        prev_sold = sold
        prev_rest = rest

        hold = max(prev_hold, prev_rest - price)  # Keep holding or buy
        sold = prev_hold + price                   # Sell stock
        rest = max(prev_rest, prev_sold)          # Rest or exit cooldown

    return max(sold, rest)
```

```java
class Solution {
    public int maxProfitSingleTransaction(int[] prices) {
        if (prices.length == 0) return 0;

        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;

        for (int price : prices) {
            minPrice = Math.min(minPrice, price);
            int profit = price - minPrice;
            maxProfit = Math.max(maxProfit, profit);
        }

        return maxProfit;
    }

    public int maxProfitUnlimited(int[] prices) {
        if (prices.length == 0) return 0;

        int profit = 0;

        for (int i = 1; i < prices.length; i++) {
            if (prices[i] > prices[i - 1]) {
                profit += prices[i] - prices[i - 1];
            }
        }

        return profit;
    }

    public int maxProfitWithCooldown(int[] prices) {
        if (prices.length <= 1) return 0;

        int hold = -prices[0];
        int sold = 0;
        int rest = 0;

        for (int i = 1; i < prices.length; i++) {
            int prevHold = hold;
            int prevSold = sold;
            int prevRest = rest;

            hold = Math.max(prevHold, prevRest - prices[i]);
            sold = prevHold + prices[i];
            rest = Math.max(prevRest, prevSold);
        }

        return Math.max(sold, rest);
    }
}
```

## Visual Representation

```
Example 1: Single Transaction
Prices: [7, 1, 5, 3, 6, 4]

Day:     0  1  2  3  4  5
Price:   7  1  5  3  6  4
         ↓  ↓     ↑
        min buy  sell

Min price track: 7→1→1→1→1→1
Profit at each:  0  0  4  2  5  3
Max profit: 5 (buy at 1, sell at 6)

Example 2: Unlimited Transactions
Prices: [7, 1, 5, 3, 6, 4]

Identify all increases:
1→5: +4
3→6: +3
Total: 7

Visualization:
7 ───┐
     │
     ↓  5 ──┐     6 ──┐
        │   │        │
     1 ─┘   │  3 ────┘  4
            │
            └────────────┘
  Skip    Buy-Sell   Buy-Sell

Example 3: With Cooldown
Prices: [1, 2, 3, 0, 2]

Day 0: buy at 1
  hold = -1, sold = 0, rest = 0

Day 1: sell at 2
  hold = -1, sold = 1, rest = 0

Day 2: cooldown (can't buy)
  hold = -1, sold = 2, rest = 1

Day 3: can buy at 0
  hold = 1, sold = 2, rest = 2

Day 4: sell at 2
  hold = 1, sold = 3, rest = 2

Max profit: 3
```

## Problems from Spreadsheet

### 1. LC 121: Best Time to Buy and Sell Stock
**Difficulty:** Easy

**Problem:** You can complete at most one transaction (buy once and sell once). Find maximum profit.

**Approach:**
- Track minimum price seen so far
- For each price, calculate profit if we sell today
- Update maximum profit
- Greedy: we always want to buy at lowest price before selling

**Python Solution:**
```python
def maxProfit(prices):
    if not prices:
        return 0

    min_price = float('inf')
    max_profit = 0

    for price in prices:
        # Update minimum price
        min_price = min(min_price, price)

        # Calculate profit if selling today
        profit = price - min_price

        # Update maximum profit
        max_profit = max(max_profit, profit)

    return max_profit
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    if (prices.length == 0) return 0;

    int minPrice = Integer.MAX_VALUE;
    int maxProfit = 0;

    for (int price : prices) {
        minPrice = Math.min(minPrice, price);
        int profit = price - minPrice;
        maxProfit = Math.max(maxProfit, profit);
    }

    return maxProfit;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Key Insight:** We track the minimum price and maximum profit simultaneously in a single pass. No need to find actual buy/sell days, just the profit.

---

### 2. LC 122: Best Time to Buy and Sell Stock II
**Difficulty:** Medium

**Problem:** You can complete as many transactions as you like. Find maximum profit.

**Approach:**
- Greedy: capture every price increase
- If prices[i+1] > prices[i], buy at i and sell at i+1
- Sum all positive differences
- Equivalent to buying at every valley, selling at every peak

**Python Solution:**
```python
def maxProfit(prices):
    if not prices:
        return 0

    profit = 0

    # Sum all positive price differences
    for i in range(1, len(prices)):
        if prices[i] > prices[i-1]:
            profit += prices[i] - prices[i-1]

    return profit
```

**Alternative (More Explicit):**
```python
def maxProfit(prices):
    profit = 0
    i = 0

    while i < len(prices) - 1:
        # Find valley (local minimum)
        while i < len(prices) - 1 and prices[i] >= prices[i+1]:
            i += 1
        valley = prices[i]

        # Find peak (local maximum)
        while i < len(prices) - 1 and prices[i] <= prices[i+1]:
            i += 1
        peak = prices[i]

        profit += peak - valley

    return profit
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    if (prices.length == 0) return 0;

    int profit = 0;

    for (int i = 1; i < prices.length; i++) {
        if (prices[i] > prices[i - 1]) {
            profit += prices[i] - prices[i - 1];
        }
    }

    return profit;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Key Insight:** Buying at every valley and selling at every peak gives the same result as capturing every upward movement. The greedy approach of summing positive differences is simpler and equivalent.

---

## Additional Practice Problems

### 3. LC 309: Best Time to Buy and Sell Stock with Cooldown
**Difficulty:** Medium

**Why It's Good Practice:**
- Adds cooldown constraint: after selling, must wait one day
- Requires state machine thinking
- Not pure greedy - needs DP with states
- Good transition from greedy to DP

**Problem:** You can complete as many transactions as you like, but after selling, you cannot buy the next day (cooldown).

**Approach:**
- Track three states: hold (have stock), sold (just sold, in cooldown), rest (can buy)
- Transitions:
  - hold → hold (keep) or rest → hold (buy)
  - hold → sold (sell)
  - sold → rest (exit cooldown)
  - rest → rest (stay resting)

**Python Solution:**
```python
def maxProfit(prices):
    if len(prices) <= 1:
        return 0

    # Initialize states
    hold = -prices[0]  # Bought first stock
    sold = 0           # Haven't sold yet
    rest = 0           # Not holding, can buy

    for price in prices[1:]:
        prev_hold = hold
        prev_sold = sold
        prev_rest = rest

        # Update states
        hold = max(prev_hold, prev_rest - price)  # Keep holding or buy
        sold = prev_hold + price                   # Sell today
        rest = max(prev_rest, prev_sold)          # Rest or cooldown ends

    # Maximum is either just sold or resting
    return max(sold, rest)
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    if (prices.length <= 1) return 0;

    int hold = -prices[0];
    int sold = 0;
    int rest = 0;

    for (int i = 1; i < prices.length; i++) {
        int prevHold = hold;
        int prevSold = sold;
        int prevRest = rest;

        hold = Math.max(prevHold, prevRest - prices[i]);
        sold = prevHold + prices[i];
        rest = Math.max(prevRest, prevSold);
    }

    return Math.max(sold, rest);
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 4. LC 714: Best Time to Buy and Sell Stock with Transaction Fee
**Difficulty:** Medium

**Why It's Good Practice:**
- Adds transaction fee to unlimited transactions
- Tests understanding of when to trade vs hold
- Modified greedy/DP approach
- Real-world scenario simulation

**Problem:** You can complete as many transactions as you like, but must pay a fee for each transaction.

**Approach:**
- Track two states: hold (have stock) and cash (no stock)
- When buying, pay the fee: cash - price - fee
- Or when selling: hold + price - fee (choose one approach)
- Greedy with DP states

**Python Solution:**
```python
def maxProfit(prices, fee):
    if not prices:
        return 0

    cash = 0              # Max profit without stock
    hold = -prices[0]     # Max profit with stock

    for price in prices[1:]:
        # Update states
        cash = max(cash, hold + price - fee)  # Sell today (pay fee)
        hold = max(hold, cash - price)        # Buy today

    return cash
```

**Java Solution:**
```java
public int maxProfit(int[] prices, int fee) {
    if (prices.length == 0) return 0;

    int cash = 0;
    int hold = -prices[0];

    for (int i = 1; i < prices.length; i++) {
        cash = Math.max(cash, hold + prices[i] - fee);
        hold = Math.max(hold, cash - prices[i]);
    }

    return cash;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 5. LC 123: Best Time to Buy and Sell Stock III
**Difficulty:** Hard

**Why It's Good Practice:**
- Limited to at most two transactions
- Requires tracking two separate buy-sell cycles
- More complex state management
- Bridge between greedy and DP

**Problem:** You can complete at most two transactions.

**Approach:**
- Track states for first and second transactions
- buy1, sell1: max profit after first buy/sell
- buy2, sell2: max profit after second buy/sell
- Process in order, updating all four states

**Python Solution:**
```python
def maxProfit(prices):
    if not prices:
        return 0

    # First transaction
    buy1 = -prices[0]
    sell1 = 0

    # Second transaction
    buy2 = -prices[0]
    sell2 = 0

    for price in prices[1:]:
        buy1 = max(buy1, -price)              # Buy first stock
        sell1 = max(sell1, buy1 + price)      # Sell first stock
        buy2 = max(buy2, sell1 - price)       # Buy second stock
        sell2 = max(sell2, buy2 + price)      # Sell second stock

    return sell2
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    if (prices.length == 0) return 0;

    int buy1 = -prices[0];
    int sell1 = 0;
    int buy2 = -prices[0];
    int sell2 = 0;

    for (int i = 1; i < prices.length; i++) {
        buy1 = Math.max(buy1, -prices[i]);
        sell1 = Math.max(sell1, buy1 + prices[i]);
        buy2 = Math.max(buy2, sell1 - prices[i]);
        sell2 = Math.max(sell2, buy2 + prices[i]);
    }

    return sell2;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

## When Greedy Fails

While buy/sell stock problems often use greedy thinking, here are scenarios where pure greedy fails:

### Counterexample 1: Limited Transactions with Complex Constraints
**Problem:** At most k transactions where k is small relative to n, with additional constraints.

**Why Greedy Fails:**
```
Prices: [3, 2, 6, 5, 0, 3]
k = 2 transactions

Greedy (capture all increases):
  2→6 (+4), 0→3 (+3) = 7

But we might need to choose which increases to capture
if there are more increases than k transactions.

When k < n/2, need DP to choose best k transactions.
```

**Correct Approach:** Dynamic programming with 2D array dp[i][j] = max profit with at most j transactions by day i.

---

### Counterexample 2: Transaction with Holding Period
**Problem:** Must hold stock for at least m days before selling.

**Why Greedy Fails:**
```
Prices: [1, 5, 2, 6]
Holding period: 2 days

Greedy: buy at 1, try to sell at 5 (only 1 day) → invalid
Must hold until day 2, sell at 2 → profit = 1
Or buy at 2, hold until day 3, sell at 6 → profit = 4

Simple greedy doesn't account for holding period constraint.
```

**Correct Approach:** DP tracking days held.

---

### Counterexample 3: Stock with Predictive Information
**Problem:** You know future prices exactly, want to maximize profit with bounded capital.

**Why Greedy Fails:**
```
Prices: [10, 20, 30]
Capital: $100

Greedy: buy at 10, sell at 20 (profit $10)
  Capital now $110
  Buy at 20, sell at 30 (profit $5)
  Total: $15

Better: buy 10 shares at 10 ($100), sell at 30 ($300)
  Profit: $200

Greedy doesn't maximize use of capital.
```

**Correct Approach:** Optimization with capital constraints.

---

## Common Pitfalls

1. **Initializing Min Price Incorrectly**
   ```python
   # WRONG: Might miss first price
   min_price = 0

   # CORRECT: Use infinity or first price
   min_price = float('inf')
   # or
   min_price = prices[0]
   ```

2. **Selling Before Buying**
   ```python
   # WRONG: Negative profit if we sell on day 0
   max_profit = prices[0]

   # CORRECT: Initialize to 0 (no transaction)
   max_profit = 0
   ```

3. **Not Handling Empty Array**
   ```python
   # WRONG: Crashes on empty input
   min_price = prices[0]

   # CORRECT: Check first
   if not prices:
       return 0
   ```

4. **Counting Profit Twice in Unlimited Transactions**
   ```python
   # WRONG: Adds entire range multiple times
   for i in range(len(prices)):
       for j in range(i+1, len(prices)):
           if prices[j] > prices[i]:
               profit += prices[j] - prices[i]

   # CORRECT: Sum only consecutive increases
   for i in range(1, len(prices)):
       if prices[i] > prices[i-1]:
           profit += prices[i] - prices[i-1]
   ```

5. **State Update Order in DP Variants**
   ```python
   # WRONG: Updates affect each other
   hold = max(hold, rest - price)
   rest = max(rest, sold)
   sold = hold + price  # Uses updated hold!

   # CORRECT: Save previous values
   prev_hold, prev_sold, prev_rest = hold, sold, rest
   hold = max(prev_hold, prev_rest - price)
   sold = prev_hold + price
   rest = max(prev_rest, prev_sold)
   ```

## Tips and Tricks

1. **Visualize Price Movement**
   - Draw the price chart
   - Identify valleys (buy points) and peaks (sell points)
   - See the pattern of upward movements

2. **Single Pass is Usually Sufficient**
   - Track necessary state while scanning once
   - Update states as you go
   - No need to pre-process or scan multiple times

3. **Understand State Transitions**
   - Draw state machine for complex variants
   - States: hold stock, sold, cooldown, rest, etc.
   - Transitions: buy, sell, wait, cooldown

4. **Greedy vs DP Decision**
   - Unlimited transactions with no constraints → Greedy
   - Single transaction → Greedy with min tracking
   - Cooldown/Fee/Limited transactions → DP with states
   - If in doubt, DP is safer but greedy is simpler when applicable

5. **Sum of Differences Equivalence**
   ```
   (peak1 - valley1) + (peak2 - valley2) + ...
   =
   sum of all (prices[i] - prices[i-1]) where prices[i] > prices[i-1]
   ```

6. **Initial State Values**
   - hold/buy state: -prices[0] (paid for stock)
   - cash/sell state: 0 (no transaction yet)
   - rest/cooldown: 0

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Single Transaction (LC 121) | O(n) | O(1) | Track min and max profit |
| Unlimited Transactions (LC 122) | O(n) | O(1) | Sum positive differences |
| At Most K Transactions | O(nk) | O(k) | DP with k transactions |
| With Cooldown (LC 309) | O(n) | O(1) | State machine DP |
| With Fee (LC 714) | O(n) | O(1) | Modified unlimited |
| Two Transactions (LC 123) | O(n) | O(1) | Track two cycles |
| General K Transactions (LC 188) | O(nk) | O(k) | Can optimize to O(n) if k ≥ n/2 |

## Related Patterns
- Pattern 9: Variable Size Sliding Window (tracking min/max in range)
- Pattern 54: Jump Game Reachability (scan with state tracking)
- Dynamic Programming (for variants with complex constraints)
- State Machine DP (for cooldown/fee variants)

---

**Next Pattern:** [Pattern 56: Gas Station Circuit](../Pattern-56-Gas-Station-Circuit/README.md)
