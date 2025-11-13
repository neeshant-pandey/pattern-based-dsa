# Pattern 56: Gas Station Circuit (Greedy)

## Overview
The Gas Station Circuit pattern solves problems involving circular traversal where you must maintain a positive balance (gas, resources, etc.) throughout the journey. The greedy insight is that if a solution exists, we can find the unique starting point by tracking cumulative balance and identifying where deficits begin. This pattern efficiently determines feasibility and optimal starting position in a single pass.

## Key Characteristics
- Circular array traversal with resource management
- Track cumulative balance (surplus/deficit)
- Find starting position that allows complete circuit
- Time Complexity: O(n) single pass
- Space Complexity: O(1) constant space

## The Greedy Choice

**Greedy Strategy:**
1. If total gas ≥ total cost, solution exists (we can complete circuit)
2. Start at position where we have enough cumulative surplus
3. If we run out of gas at position i when starting from j, no position between j and i can be the start

**Why It Works:**

**Feasibility:**
- Total gas ≥ total cost is necessary and sufficient for solution existence
- If total resources ≥ total cost, we can redistribute to complete circuit
- The circular nature means excess from later stations helps earlier deficits

**Starting Position:**
- If starting from station j, we run out at station i (j < i), then:
  - We had non-negative tank at all stations from j to i-1
  - We have negative tank at station i
  - No station k where j ≤ k < i can be valid start
  - Reason: Starting from k ≤ i means we have less or equal gas than starting from j
- So we can skip directly to i+1 as candidate

**Proof of Correctness:**

**Claim 1:** If total_gas ≥ total_cost, a solution exists.
- **Proof:** Consider the sum of (gas[i] - cost[i]) over all stations. If this sum ≥ 0, there must be some rotation where cumulative sum stays non-negative throughout, because negative regions can be offset by positive regions in circular array.

**Claim 2:** If starting from j fails at i (j < i), then starting from any k where j ≤ k < i also fails.
- **Proof by Contradiction:**
  - Starting from j, let tank[i] = cumulative gas at station i
  - We know tank[i] < 0 and tank[k] ≥ 0 for all j ≤ k < i
  - If starting from some k (j < k < i) succeeds, then tank_from_k[i] ≥ 0
  - But tank_from_k[i] = tank[i] - tank[k-1] < tank[i] < 0
  - Contradiction! So no k between j and i works.

**Claim 3:** The greedy algorithm finds the unique start if solution exists.
- **Proof:** We skip all impossible starts by Claim 2. The first unskipped station after all deficits must be the answer, because total_gas ≥ total_cost guarantees we can complete from somewhere.

## When to Use This Pattern
- Circular route/circuit problems with resource constraints
- Gas station problems with tank capacity
- Problems requiring complete traversal with running balance
- Finding starting position in circular array
- Feasibility + optimal starting point problems

## Template Code

```python
def gas_station_circuit(gas, cost):
    """
    Template for gas station circuit problem
    Returns starting station index, or -1 if impossible
    """
    n = len(gas)

    total_gas = 0
    total_cost = 0
    current_gas = 0
    start = 0

    for i in range(n):
        total_gas += gas[i]
        total_cost += cost[i]
        current_gas += gas[i] - cost[i]

        # If we can't reach next station from current start
        if current_gas < 0:
            # Try starting from next station
            start = i + 1
            current_gas = 0  # Reset current gas

    # Check if solution exists
    if total_gas < total_cost:
        return -1

    return start

def circular_array_sum(arr, target):
    """
    Template for circular array problems with target sum
    Find if any rotation can achieve target cumulative sum
    """
    n = len(arr)
    total = sum(arr)

    # If total is not achievable, no rotation works
    if total < target * n:
        return -1

    current_sum = 0
    start = 0

    for i in range(n):
        current_sum += arr[i]

        # If sum drops below threshold
        if current_sum < 0:
            start = i + 1
            current_sum = 0

    return start if total >= target * n else -1
```

```java
class Solution {
    public int gasStationCircuit(int[] gas, int[] cost) {
        int n = gas.length;
        int totalGas = 0;
        int totalCost = 0;
        int currentGas = 0;
        int start = 0;

        for (int i = 0; i < n; i++) {
            totalGas += gas[i];
            totalCost += cost[i];
            currentGas += gas[i] - cost[i];

            // Can't reach next station from current start
            if (currentGas < 0) {
                start = i + 1;
                currentGas = 0;
            }
        }

        // Check feasibility
        return totalGas >= totalCost ? start : -1;
    }

    public int circularArraySum(int[] arr, int target) {
        int n = arr.length;
        int total = 0;
        int currentSum = 0;
        int start = 0;

        for (int i = 0; i < n; i++) {
            total += arr[i];
            currentSum += arr[i];

            if (currentSum < 0) {
                start = i + 1;
                currentSum = 0;
            }
        }

        return total >= target * n ? start : -1;
    }
}
```

## Visual Representation

```
Example: Gas Station Circuit
Gas:  [1, 2, 3, 4, 5]
Cost: [3, 4, 5, 1, 2]

Net:  [-2, -2, -2, 3, 3]  (gas[i] - cost[i])

Cumulative from each start:
Start 0: -2, -4, -6, -3, 0  → fails at station 1
Start 1: -2, -4, -1, 2      → fails at station 2
Start 2: -2, 1, 4           → fails at station 3
Start 3: 3, 6, 4, 2, 0      → SUCCESS! ✓

Greedy Algorithm Trace:
i=0: current_gas = -2 < 0 → start = 1, reset
i=1: current_gas = -2 < 0 → start = 2, reset
i=2: current_gas = -2 < 0 → start = 3, reset
i=3: current_gas = 3 ≥ 0  → continue
i=4: current_gas = 6 ≥ 0  → continue

Total gas = 15, Total cost = 15 ✓
Answer: start = 3

Visualization:
Station:  0    1    2    3    4
Gas:      1    2    3    4    5
Cost:     3    4    5    1    2
Net:     -2   -2   -2   +3   +3
          ↓    ↓    ↓    ↑    ↑
       Deficit Area  |  Surplus Area
                     ↑
                   Start here
```

## Problems from Spreadsheet

### 1. LC 134: Gas Station
**Difficulty:** Medium

**Problem:** There are n gas stations along a circular route. Given arrays gas[i] (gas available at station i) and cost[i] (gas needed to travel from station i to i+1), find the starting station index if you can complete the circuit once, or -1 if impossible.

**Approach:**
- Calculate total gas and total cost to check feasibility
- Track cumulative gas from current starting position
- If current gas becomes negative, we can't start from any previous position
- Move start to next position and reset current gas
- The final start position is the answer if feasible

**Python Solution:**
```python
def canCompleteCircuit(gas, cost):
    n = len(gas)

    total_gas = 0
    total_cost = 0
    current_gas = 0
    start = 0

    for i in range(n):
        total_gas += gas[i]
        total_cost += cost[i]
        current_gas += gas[i] - cost[i]

        # Can't reach next station from current start
        if current_gas < 0:
            start = i + 1  # Try next station as start
            current_gas = 0

    # If total gas < total cost, impossible
    return start if total_gas >= total_cost else -1
```

**Java Solution:**
```java
public int canCompleteCircuit(int[] gas, int[] cost) {
    int n = gas.length;
    int totalGas = 0;
    int totalCost = 0;
    int currentGas = 0;
    int start = 0;

    for (int i = 0; i < n; i++) {
        totalGas += gas[i];
        totalCost += cost[i];
        currentGas += gas[i] - cost[i];

        if (currentGas < 0) {
            start = i + 1;
            currentGas = 0;
        }
    }

    return totalGas >= totalCost ? start : -1;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Key Insight:** If we fail starting from station j at station i, all stations between j and i cannot be valid starts. We can skip them all and try from i+1.

---

### 2. LC 2202: Maximize the Topmost Element After K Moves
**Difficulty:** Medium

**Problem:** Given array nums and integer k, in each move you can remove the topmost element. After k moves (or less), you can pick any removed element to place back on top. Maximize the topmost element.

**Approach:**
- If k == 0: return nums[0]
- If k == 1: return nums[1] if exists, else -1
- If k >= n: can access all elements, return max (unless k == n and n is odd)
- If k < n: can access nums[0..k-1] and nums[k] (leave it)
- Special case: if k == n and n is odd, can't leave nums[n-1] on top

**Python Solution:**
```python
def maximumTop(nums, k):
    n = len(nums)

    # Edge case: single element, odd moves
    if n == 1:
        if k % 2 == 1:
            return -1  # Remove and can't put back
        else:
            return nums[0]  # Remove and put back, or don't touch

    # No moves
    if k == 0:
        return nums[0]

    # One move: must remove top
    if k == 1:
        return nums[1] if n > 1 else -1

    # Can access first k-1 elements (removed) and element at k (left on stack)
    # If k >= n, can access all elements
    max_val = -1

    # Check removed elements (first k-1 elements)
    for i in range(min(k - 1, n)):
        max_val = max(max_val, nums[i])

    # Check element at position k (if we remove exactly k-1 elements)
    if k < n:
        max_val = max(max_val, nums[k])

    return max_val
```

**Java Solution:**
```java
public int maximumTop(int[] nums, int k) {
    int n = nums.length;

    // Edge case: single element, odd moves
    if (n == 1) {
        return k % 2 == 1 ? -1 : nums[0];
    }

    if (k == 0) return nums[0];
    if (k == 1) return n > 1 ? nums[1] : -1;

    int maxVal = -1;

    // Check first k-1 elements (can be removed and put back)
    for (int i = 0; i < Math.min(k - 1, n); i++) {
        maxVal = Math.max(maxVal, nums[i]);
    }

    // Check element at position k (left after removing k-1 elements)
    if (k < n) {
        maxVal = Math.max(maxVal, nums[k]);
    }

    return maxVal;
}
```

**Time Complexity:** O(min(k, n))
**Space Complexity:** O(1)

**Key Insight:** We can choose to remove k-1 elements and put back the maximum, or remove k-1 elements and leave the k-th element on top.

---

## Additional Practice Problems

### 3. LC 1798: Maximum Number of Consecutive Values You Can Make
**Difficulty:** Medium

**Why It's Good Practice:**
- Greedy with sorted array
- Track maximum consecutive sum achievable
- Similar reasoning to gas station (tracking what's reachable)
- Good for understanding greedy construction

**Problem:** Given array coins, return maximum number of consecutive integer values from 1 to x you can make with coins.

**Approach:**
- Sort coins
- Track maximum consecutive value we can make so far (max_reach)
- For each coin, if coin ≤ max_reach + 1, we can extend range
- Otherwise, we have a gap

**Python Solution:**
```python
def getMaximumConsecutive(coins):
    coins.sort()
    max_reach = 0  # Maximum consecutive value we can make

    for coin in coins:
        # If coin is too large, we have a gap
        if coin > max_reach + 1:
            break

        # Extend range: now we can make [1, max_reach + coin]
        max_reach += coin

    # We can make [1, max_reach], so answer is max_reach
    return max_reach + 1  # Number of values from 1 to max_reach
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

### 4. LC 1520: Maximum Number of Non-Overlapping Substrings
**Difficulty:** Hard

**Why It's Good Practice:**
- Greedy interval selection variant
- Track constraints for each character's range
- Tests understanding of greedy + validation
- Complex but uses similar single-pass logic

**Problem:** Find maximum number of non-overlapping substrings where each substring contains all occurrences of its characters.

**Approach:**
- For each character, find leftmost and rightmost occurrence
- Build minimal substring containing character and all its dependencies
- Greedily select non-overlapping substrings by earliest end time
- Similar to activity selection with dynamic intervals

**Python Solution:**
```python
def maxNumOfSubstrings(s):
    # Find first and last occurrence of each character
    first = {}
    last = {}
    for i, ch in enumerate(s):
        if ch not in first:
            first[ch] = i
        last[ch] = i

    def extend_interval(left, right):
        # Extend interval to include all occurrences of characters in range
        i = left
        while i <= right:
            ch = s[i]
            left = min(left, first[ch])
            right = max(right, last[ch])
            i += 1
        return left, right

    intervals = []
    for ch in first:
        left, right = extend_interval(first[ch], last[ch])
        if left == first[ch]:  # Valid starting point
            intervals.append((left, right, s[left:right+1]))

    # Sort by end time
    intervals.sort(key=lambda x: x[1])

    result = []
    prev_end = -1

    for left, right, substr in intervals:
        if left > prev_end:
            result.append(substr)
            prev_end = right

    return result
```

**Time Complexity:** O(n²) in worst case
**Space Complexity:** O(n)

---

### 5. LC 1561: Maximum Number of Coins You Can Get
**Difficulty:** Medium

**Why It's Good Practice:**
- Greedy selection with constraints
- Sorting + two pointers
- Clear greedy strategy (take second-largest in each triple)
- Good for understanding optimal pairing

**Problem:** Array of 3n coins. In each turn, pick 3 coins, Alice gets max, you get second max, Bob gets min. Maximize your total.

**Approach:**
- Sort coins
- Greedy: pair yourself with largest values, give Bob the smallest
- Take coins at positions n, n+2, n+4, ..., 3n-2 after sorting
- Bob gets positions 0 to n-1, Alice gets the rest

**Python Solution:**
```python
def maxCoins(piles):
    piles.sort()
    n = len(piles) // 3

    total = 0
    # Take second-largest from each triple
    # Start from (n-1)-th position from end, take every other
    for i in range(n):
        total += piles[len(piles) - 2 - 2*i]

    return total

    # Alternative: clearer indexing
    # Take positions n, n+2, n+4, ..., 3n-2
    # for i in range(n, 2*n):
    #     total += piles[2*i - n]
    # But simpler: just take every other from position n to 2n
    # return sum(piles[n::2])
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

## When Greedy Fails

While gas station circuit has a perfect greedy solution, here are related scenarios where greedy approaches fail:

### Counterexample 1: Weighted Circuit with Minimum Cost
**Problem:** Gas station circuit where each starting position has a different cost. Minimize cost while completing circuit.

**Why Greedy Fails:**
```
Gas:  [3, 3, 3]
Cost: [1, 1, 1]
Start costs: [100, 5, 10]

All positions can complete circuit.
Greedy (first valid start): position 0, cost = 100
Optimal: position 1, cost = 5

Feasibility is not enough - need to minimize cost.
```

**Correct Approach:** Check all valid starts, pick minimum cost one.

---

### Counterexample 2: Circuit with Capacity Constraints
**Problem:** Tank has maximum capacity. Can't hold more gas than capacity.

**Why Greedy Fails:**
```
Gas:      [10, 5, 5, 5]
Cost:     [5,  5, 5, 5]
Capacity: 8

Starting at 0:
  Station 0: tank = 10, exceeds capacity! Invalid.
  Must waste gas or can't start here.

Greedy doesn't track maximum tank value.
```

**Correct Approach:** Simulate full circuit tracking max tank value.

---

### Counterexample 3: Multi-Resource Circuit
**Problem:** Need both gas and oil. Must maintain positive balance of both.

**Why Greedy Fails:**
```
Station  Gas  Oil  Gas_Cost  Oil_Cost
   0      5    1      2         3
   1      2    5      3         2
   2      3    3      1         1

Greedy for gas alone: Start at 0
But at station 1: oil becomes negative!

Need to consider both resources simultaneously.
```

**Correct Approach:** Track both resources, feasibility requires both non-negative.

---

## Common Pitfalls

1. **Forgetting to Check Total Feasibility**
   ```python
   # WRONG: Just finding start without checking if possible
   return start

   # CORRECT: Verify total_gas >= total_cost
   return start if total_gas >= total_cost else -1
   ```

2. **Not Resetting Current Gas**
   ```python
   # WRONG: Accumulating gas across different starts
   if current_gas < 0:
       start = i + 1
       # Forgot to reset!

   # CORRECT: Reset when changing start
   if current_gas < 0:
       start = i + 1
       current_gas = 0
   ```

3. **Off-by-One in Start Position**
   ```python
   # WRONG: Setting start to current failing station
   if current_gas < 0:
       start = i

   # CORRECT: Start from next station
   if current_gas < 0:
       start = i + 1
   ```

4. **Simulating Entire Circuit Unnecessarily**
   ```python
   # WRONG: O(n²) simulation from each start
   for start in range(n):
       if can_complete_from(start):
           return start

   # CORRECT: O(n) greedy approach
   # Single pass with smart start selection
   ```

5. **Not Handling Edge Cases**
   ```python
   # WRONG: Assuming array has multiple elements
   if k == 1:
       return nums[1]  # Crashes if n == 1

   # CORRECT: Check bounds
   if k == 1:
       return nums[1] if n > 1 else -1
   ```

6. **Circular Array Index Mistakes**
   ```python
   # WRONG: Index out of bounds
   for i in range(n):
       next_station = i + 1  # Exceeds n-1

   # CORRECT: Use modulo
   for i in range(n):
       next_station = (i + 1) % n
   ```

## Tips and Tricks

1. **Total Balance Check**
   - Always check if total resources ≥ total cost first
   - If not feasible globally, no local strategy helps
   - Saves time by early termination

2. **Skip Impossible Starts in Batch**
   - If start j fails at station i, skip all j ≤ k < i
   - Move start directly to i + 1
   - This is the key insight for O(n) solution

3. **Single Pass is Sufficient**
   - Don't simulate from each position
   - Track cumulative balance and reset point
   - No need to actually traverse circuit twice

4. **Circular Array Handling**
   - Use modulo for wraparound: `(i + 1) % n`
   - Or track start position and don't wrap in main loop
   - Verify feasibility separately (total check)

5. **Proof by Contradiction**
   - Why can't stations between j and i work?
   - Starting from k (j < k < i) has less gas than starting from j
   - Use this reasoning to justify greedy skipping

6. **State Reset on Failure**
   - When changing start position, reset cumulative balance
   - Don't carry over negative balance to new start

7. **Visualize the Net Balance**
   ```python
   net = [gas[i] - cost[i] for i in range(n)]
   cumsum = list(accumulate(net))
   # Find rotation where all values non-negative
   ```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Gas Station (LC 134) | O(n) | O(1) | Single pass greedy |
| Maximum Topmost (LC 2202) | O(min(k,n)) | O(1) | Check k positions |
| Brute Force Gas Station | O(n²) | O(1) | Simulate from each start |
| With Max Capacity | O(n) | O(1) | Track max tank value |
| Multi-Resource Circuit | O(n) | O(1) | Track multiple balances |
| All Valid Starts | O(n²) | O(n) | Need to check each |

## Related Patterns
- Pattern 53: Interval Merging (processing in order, skipping invalid ranges)
- Pattern 54: Jump Game Reachability (tracking reachable range)
- Pattern 58: Sorting-Based Greedy (when sorting helps)
- Two Pointers (for some circular array variants)

---

**Next Pattern:** [Pattern 57: Task Scheduling](../Pattern-57-Task-Scheduling/README.md)
