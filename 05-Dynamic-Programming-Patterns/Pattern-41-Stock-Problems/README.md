# Pattern 41: Stock Problems (State Machine DP)

## Overview
Stock trading problems use state machine dynamic programming where states represent holding or not holding stock. These problems involve buying and selling stocks with various constraints (transaction limits, cooldown periods, fees). The pattern uses DP to track maximum profit in different states at each day.

## Key Characteristics
- **State Machine:** States = {holding stock, not holding stock, cooldown}
- **State Definition:** `dp[i][k][s]` = max profit on day i, with k transactions, in state s
- **State transitions:** Buy, sell, hold, or rest
- **Constraints:** Transaction limits, cooldown, fees
- **Time Complexity:** O(n × k) where k = max transactions
- **Space Complexity:** O(n × k) or O(k) with optimization

## When to Use This Pattern
- Stock buy/sell with transaction limits
- Cooldown periods after selling
- Transaction fees
- Any state-based sequential decision problem
- Profit optimization with state constraints

## DP State Definition and Transitions

### Basic State Machine
```
States:
- hold: currently holding stock
- sold: just sold stock (if cooldown exists)
- rest: not holding stock, can buy

Transitions:
- Buy: rest → hold (spend money)
- Sell: hold → sold/rest (gain money)
- Hold: hold → hold (do nothing)
- Rest: rest → rest or sold → rest (do nothing)
```

### General Formula
```
State: dp[i][k][0/1]
  i = day
  k = transactions remaining
  0 = not holding stock
  1 = holding stock

Transitions:
dp[i][k][0] = max(dp[i-1][k][0], dp[i-1][k][1] + price[i])
              (rest,              sell)

dp[i][k][1] = max(dp[i-1][k][1], dp[i-1][k-1][0] - price[i])
              (hold,              buy)
```

## Template Code

### State Machine Template

```python
def max_profit_template(prices):
    """
    Template for stock problems
    """
    if not prices:
        return 0

    n = len(prices)

    # States: hold (1) and not_hold (0)
    hold = float('-inf')  # Max profit when holding stock
    not_hold = 0          # Max profit when not holding

    for price in prices:
        # New states based on transitions
        new_hold = max(hold, not_hold - price)     # Hold or buy
        new_not_hold = max(not_hold, hold + price) # Rest or sell

        hold = new_hold
        not_hold = new_not_hold

    return not_hold  # Best profit is when not holding at end
```

```java
public int maxProfit(int[] prices) {
    if (prices.length == 0) return 0;

    int hold = Integer.MIN_VALUE;
    int notHold = 0;

    for (int price : prices) {
        int newHold = Math.max(hold, notHold - price);
        int newNotHold = Math.max(notHold, hold + price);

        hold = newHold;
        notHold = newNotHold;
    }

    return notHold;
}
```

## Problems from Spreadsheet

### 1. LC 121: Best Time to Buy and Sell Stock
**Difficulty:** Easy

**Problem:** At most one transaction. Find maximum profit.

**State Definition:**
- Track minimum price seen so far
- Track maximum profit

**Simplified Approach:**
```
For each price:
  Update min_price
  Update max_profit = max(max_profit, price - min_price)
```

**Python Solution:**
```python
def maxProfit(prices):
    if not prices:
        return 0

    min_price = float('inf')
    max_profit = 0

    for price in prices:
        min_price = min(min_price, price)
        max_profit = max(max_profit, price - min_price)

    return max_profit
```

**State Machine Solution:**
```python
def maxProfit(prices):
    hold = float('-inf')  # Max profit when holding
    sold = 0              # Max profit when sold

    for price in prices:
        hold = max(hold, -price)  # Buy (can only buy once)
        sold = max(sold, hold + price)

    return sold
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    if (prices.length == 0) return 0;

    int minPrice = Integer.MAX_VALUE;
    int maxProfit = 0;

    for (int price : prices) {
        minPrice = Math.min(minPrice, price);
        maxProfit = Math.max(maxProfit, price - minPrice);
    }

    return maxProfit;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 2. LC 122: Best Time to Buy and Sell Stock II
**Difficulty:** Medium

**Problem:** Unlimited transactions. Find maximum profit.

**Key Insight:**
```
Can buy and sell multiple times
Profit = sum of all positive differences
Equivalent to: buy before every increase, sell before every decrease
```

**Greedy Approach:**
```python
def maxProfit(prices):
    profit = 0
    for i in range(1, len(prices)):
        if prices[i] > prices[i-1]:
            profit += prices[i] - prices[i-1]
    return profit
```

**State Machine Approach:**
```python
def maxProfit(prices):
    hold = float('-inf')
    sold = 0

    for price in prices:
        hold = max(hold, sold - price)  # Can buy after selling
        sold = max(sold, hold + price)

    return sold
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    int profit = 0;

    for (int i = 1; i < prices.length; i++) {
        if (prices[i] > prices[i-1]) {
            profit += prices[i] - prices[i-1];
        }
    }

    return profit;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 3. LC 123: Best Time to Buy and Sell Stock III
**Difficulty:** Hard

**Problem:** At most 2 transactions. Find maximum profit.

**State Definition:**
- Track states after each transaction
- `buy1`, `sell1`, `buy2`, `sell2`

**States:**
```
buy1: max profit after first buy
sell1: max profit after first sell
buy2: max profit after second buy
sell2: max profit after second sell
```

**Python Solution:**
```python
def maxProfit(prices):
    buy1 = buy2 = float('-inf')
    sell1 = sell2 = 0

    for price in prices:
        buy1 = max(buy1, -price)
        sell1 = max(sell1, buy1 + price)
        buy2 = max(buy2, sell1 - price)
        sell2 = max(sell2, buy2 + price)

    return sell2
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    int buy1 = Integer.MIN_VALUE, sell1 = 0;
    int buy2 = Integer.MIN_VALUE, sell2 = 0;

    for (int price : prices) {
        buy1 = Math.max(buy1, -price);
        sell1 = Math.max(sell1, buy1 + price);
        buy2 = Math.max(buy2, sell1 - price);
        sell2 = Math.max(sell2, buy2 + price);
    }

    return sell2;
}
```

**Visualization:**
```
prices = [3, 3, 5, 0, 0, 3, 1, 4]

Day 0 (price=3):
  buy1=-3, sell1=0, buy2=-3, sell2=0

Day 1 (price=3):
  buy1=-3, sell1=0, buy2=-3, sell2=0

Day 2 (price=5):
  buy1=-3, sell1=2, buy2=-1, sell2=2

Day 3 (price=0):
  buy1=-0, sell1=2, buy2=2, sell2=2

Day 4 (price=0):
  buy1=0, sell1=2, buy2=2, sell2=2

Day 5 (price=3):
  buy1=0, sell1=3, buy2=2, sell2=5

Day 6 (price=1):
  buy1=0, sell1=3, buy2=2, sell2=5

Day 7 (price=4):
  buy1=0, sell1=4, buy2=2, sell2=6

Result: 6 (buy at 0, sell at 3, buy at 1, sell at 4)
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 4. LC 188: Best Time to Buy and Sell Stock IV
**Difficulty:** Hard

**Problem:** At most k transactions. Find maximum profit.

**State Definition:**
- `dp[i][j][0/1]` = max profit on day i with j transactions, holding (1) or not (0)
- Space optimize to O(k)

**Key Optimization:**
```
If k >= n/2, equivalent to unlimited transactions (LC 122)
Otherwise, use DP with k states
```

**Python Solution:**
```python
def maxProfit(k, prices):
    if not prices or k == 0:
        return 0

    n = len(prices)

    # If k >= n/2, unlimited transactions
    if k >= n // 2:
        profit = 0
        for i in range(1, n):
            profit += max(0, prices[i] - prices[i-1])
        return profit

    # DP with k transactions
    buy = [float('-inf')] * (k + 1)
    sell = [0] * (k + 1)

    for price in prices:
        for j in range(k, 0, -1):
            sell[j] = max(sell[j], buy[j] + price)
            buy[j] = max(buy[j], sell[j-1] - price)

    return sell[k]
```

**Java Solution:**
```java
public int maxProfit(int k, int[] prices) {
    if (prices.length == 0 || k == 0) return 0;

    int n = prices.length;

    // Unlimited transactions case
    if (k >= n / 2) {
        int profit = 0;
        for (int i = 1; i < n; i++) {
            profit += Math.max(0, prices[i] - prices[i-1]);
        }
        return profit;
    }

    // DP with k transactions
    int[] buy = new int[k + 1];
    int[] sell = new int[k + 1];
    Arrays.fill(buy, Integer.MIN_VALUE);

    for (int price : prices) {
        for (int j = k; j > 0; j--) {
            sell[j] = Math.max(sell[j], buy[j] + price);
            buy[j] = Math.max(buy[j], sell[j-1] - price);
        }
    }

    return sell[k];
}
```

**Time Complexity:** O(n × k) or O(n) if k >= n/2
**Space Complexity:** O(k)

---

### 5. LC 309: Best Time to Buy and Sell Stock with Cooldown
**Difficulty:** Medium

**Problem:** Unlimited transactions but must wait 1 day after selling (cooldown).

**State Definition:**
- `hold`: holding stock
- `sold`: just sold (in cooldown)
- `rest`: not holding, can buy

**State Transitions:**
```
hold → hold (hold stock)
hold → sold (sell stock)
sold → rest (cooldown)
rest → rest (do nothing)
rest → hold (buy stock)
```

**Python Solution:**
```python
def maxProfit(prices):
    if not prices:
        return 0

    hold = float('-inf')
    sold = 0
    rest = 0

    for price in prices:
        prev_sold = sold

        sold = hold + price            # Sell stock
        hold = max(hold, rest - price) # Buy or hold
        rest = max(rest, prev_sold)    # Cooldown or rest

    return max(sold, rest)
```

**Java Solution:**
```java
public int maxProfit(int[] prices) {
    if (prices.length == 0) return 0;

    int hold = Integer.MIN_VALUE;
    int sold = 0;
    int rest = 0;

    for (int price : prices) {
        int prevSold = sold;

        sold = hold + price;
        hold = Math.max(hold, rest - price);
        rest = Math.max(rest, prevSold);
    }

    return Math.max(sold, rest);
}
```

**State Diagram:**
```
     buy         sell
rest ---→ hold ------→ sold
 ↑         |            |
 |         | hold       | cooldown
 |         ↓            |
 └---------rest ←-------┘
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

## Additional Practice Problems

### 6. LC 714: Best Time to Buy and Sell Stock with Transaction Fee
**Difficulty:** Medium

**Why It's Good Practice:**
- Unlimited transactions with fee
- State machine with cost modification
- Similar to LC 122 but with fees
- Good for understanding state machine variants

**Hint:** Subtract fee when buying or selling

---

### 7. LC 2008: Maximum Earnings From Taxi
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar state machine concept
- Choose jobs to maximize earnings
- Good application of DP states
- Practice with intervals

**Hint:** Similar to stock problems with intervals

---

### 8. LC 1911: Maximum Alternating Subsequence Sum
**Difficulty:** Medium

**Why It's Good Practice:**
- Alternating buy/sell pattern
- Good for understanding state alternation
- Practice with subsequence and states
- Related to stock state machines

**Hint:** Track even and odd position sums

---

## Common Pitfalls

1. **State initialization:** Hold state usually starts at -inf or -price[0]
2. **State order:** Update states carefully to avoid using updated values
3. **Transaction counting:** Buy or sell counts as transaction (not both)
4. **Cooldown handling:** Need extra state for cooldown period
5. **K large:** When k >= n/2, equivalent to unlimited transactions
6. **Backward iteration:** In k transactions, iterate k backward to avoid conflicts

## Tips and Tricks

1. **State machine diagram:** Draw states and transitions first
2. **Three states pattern:** hold, not_hold, cooldown
3. **Transaction limit:** Track remaining transactions
4. **Space optimization:** Can reduce to O(k) or O(1)
5. **Greedy when unlimited:** Sum all positive differences
6. **Buy counts transaction:** Usually buying decrements transaction count
7. **End state:** Always end in non-holding state for max profit
8. **Order matters:** Update states in correct order or use temp variables

## State Machine Visualization

### Example: Stock with Cooldown
```
States and Transitions:

rest (can buy)
  |
  | buy (-price)
  ↓
hold (holding stock)
  |
  | sell (+price)
  ↓
sold (cooldown)
  |
  | cooldown (no action)
  ↓
rest (can buy again)

Each state tracks maximum profit achievable
```

### Example: K Transactions
```
For k=2:

Transaction 0 (initial):
  buy[0] = 0, sell[0] = 0

Transaction 1:
  buy[1] = max(buy[1], sell[0] - price)
  sell[1] = max(sell[1], buy[1] + price)

Transaction 2:
  buy[2] = max(buy[2], sell[1] - price)
  sell[2] = max(sell[2], buy[2] + price)
```

## Complexity Analysis Summary

| Problem | Time | Space | Transactions | Notes |
|---------|------|-------|--------------|-------|
| LC 121 | O(n) | O(1) | 1 | Track min price |
| LC 122 | O(n) | O(1) | Unlimited | Greedy |
| LC 123 | O(n) | O(1) | 2 | 4 states |
| LC 188 | O(n×k) | O(k) | k | General case |
| LC 309 | O(n) | O(1) | Unlimited | With cooldown |
| LC 714 | O(n) | O(1) | Unlimited | With fee |

## State Transition Equations

### General Framework
```
For any stock problem, identify states and transitions:

1. Define states (hold, not_hold, cooldown, etc.)
2. Define transitions between states
3. Write recurrence relations
4. Initialize base cases
5. Iterate through prices
6. Return final answer (usually not_hold state)

Template:
for each price:
  new_state1 = max over all transitions to state1
  new_state2 = max over all transitions to state2
  ...
  update all states
```

## Related Patterns
- Pattern 30: 1D Array DP (sequential decisions)
- Pattern 33: 0/1 Knapsack (decision at each step)
- Greedy: When unlimited transactions
- State Machine: General pattern applicable beyond stocks

---

**End of Dynamic Programming Patterns**

Return to [Main README](../../README.md)
