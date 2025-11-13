# Pattern 48: Combination Sum

## Overview
The Combination Sum pattern uses backtracking to find all combinations of candidates that sum to a target value. Unlike traditional subsets or combinations, elements can typically be reused unlimited times (or have specific reuse rules). This pattern is crucial for problems involving target sums, optimal selection, and resource allocation where the order of selection doesn't matter but the sum does.

## Key Characteristics
- Find combinations that sum to a specific target
- Elements can be reused (depends on problem variant)
- Order doesn't matter ([1,2] and [2,1] are the same)
- Pruning based on current sum vs target
- Time Complexity: O(2^t) where t is target value
- Space Complexity: O(t/min) for recursion depth

## When to Use This Pattern
- Finding combinations with specific sum
- Coin change combinations
- Target sum problems with reusable elements
- Partition problems with target
- Knapsack-style selection problems
- Resource allocation with constraints

## Backtracking Template

```python
def combination_sum(candidates, target):
    """
    Template for combination sum with unlimited reuse
    """
    result = []
    candidates.sort()  # Sort for pruning

    def backtrack(start, target, current):
        # Base case: found valid combination
        if target == 0:
            result.append(current[:])
            return

        # Base case: exceeded target (pruning)
        if target < 0:
            return

        # Try each candidate from start index
        for i in range(start, len(candidates)):
            # Pruning: if current candidate > target, all following will too
            if candidates[i] > target:
                break

            # Choose
            current.append(candidates[i])

            # Explore: can reuse same element (pass i, not i+1)
            backtrack(i, target - candidates[i], current)

            # Unchoose (backtrack)
            current.pop()

    backtrack(0, target, [])
    return result
```

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(candidates);
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] candidates, int target, int start,
                          List<Integer> current,
                          List<List<Integer>> result) {
        if (target == 0) {
            result.add(new ArrayList<>(current));
            return;
        }

        if (target < 0) {
            return;
        }

        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > target) break;

            current.add(candidates[i]);
            // Pass i to allow reuse
            backtrack(candidates, target - candidates[i], i, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

## Decision Tree Visualization

```
Input: candidates = [2, 3, 6, 7], target = 7

Decision Tree:
                        target=7
                    /    |    |    \
                 +2    +3    +6    +7
               t=5    t=4   t=1   t=0 ✓ [7]
              / | \   / | \   |
            +2 +3 +6 +2 +3 +6 +6
           t=3 t=2 -  t=2 t=1 -  -
           /|\  |     |   |
         +2+3+6 +2   +2  +3
         t=1 - - t=0 ✓  -
          |      [2,2,3]
         +2
         -

Pruning examples:
- When current sum > target: stop branch
- When sorted and candidate > remaining: stop loop

Solutions found: [7], [2,2,3]

Key observations:
1. Can reuse same element multiple times
2. To avoid duplicates: start from current index, not 0
3. Sort array for early termination pruning
```

## Template Variations

### 1. With Element Reuse (LC 39)
```python
def backtrack(start, target, current):
    if target == 0:
        result.append(current[:])
        return

    for i in range(start, len(candidates)):
        if candidates[i] > target:
            break
        current.append(candidates[i])
        backtrack(i, target - candidates[i], current)  # i, not i+1
        current.pop()
```

### 2. Without Element Reuse (LC 40)
```python
def backtrack(start, target, current):
    if target == 0:
        result.append(current[:])
        return

    for i in range(start, len(candidates)):
        if i > start and candidates[i] == candidates[i-1]:
            continue  # Skip duplicates
        if candidates[i] > target:
            break
        current.append(candidates[i])
        backtrack(i + 1, target - candidates[i], current)  # i+1
        current.pop()
```

## Problems from Spreadsheet

### 1. LC 39: Combination Sum
**Difficulty:** Medium

**Problem:** Find all unique combinations in candidates where the candidate numbers sum to target. Same number can be used unlimited times.

**Approach:**
- Sort candidates for pruning
- Use backtracking with current sum tracking
- Allow reuse by passing same index
- Prune when candidate exceeds remaining target

**Time Complexity:** O(2^target) in worst case
**Space Complexity:** O(target/min_candidate) for recursion depth

**Code:**
```python
def combinationSum(candidates, target):
    result = []
    candidates.sort()

    def backtrack(start, target, current):
        if target == 0:
            result.append(current[:])
            return

        for i in range(start, len(candidates)):
            # Pruning: no point trying larger numbers
            if candidates[i] > target:
                break

            current.append(candidates[i])
            # Can reuse same element: pass i
            backtrack(i, target - candidates[i], current)
            current.pop()

    backtrack(0, target, [])
    return result
```

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(candidates);
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] candidates, int target, int start,
                          List<Integer> current,
                          List<List<Integer>> result) {
        if (target == 0) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > target) break;

            current.add(candidates[i]);
            backtrack(candidates, target - candidates[i], i, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

---

### 2. LC 40: Combination Sum II
**Difficulty:** Medium

**Problem:** Find all unique combinations where each number in candidates may only be used once in the combination. The candidates may contain duplicates.

**Approach:**
- Sort to group duplicates
- Skip duplicates at same recursion level
- Each element used at most once: pass i+1
- Check `i > start and candidates[i] == candidates[i-1]`

**Time Complexity:** O(2^n)
**Space Complexity:** O(n) for recursion depth

**Code:**
```python
def combinationSum2(candidates, target):
    result = []
    candidates.sort()

    def backtrack(start, target, current):
        if target == 0:
            result.append(current[:])
            return

        for i in range(start, len(candidates)):
            # Skip duplicates at same level
            if i > start and candidates[i] == candidates[i - 1]:
                continue

            # Pruning
            if candidates[i] > target:
                break

            current.append(candidates[i])
            # Each element used once: pass i+1
            backtrack(i + 1, target - candidates[i], current)
            current.pop()

    backtrack(0, target, [])
    return result
```

```java
class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(candidates);
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] candidates, int target, int start,
                          List<Integer> current,
                          List<List<Integer>> result) {
        if (target == 0) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int i = start; i < candidates.length; i++) {
            if (i > start && candidates[i] == candidates[i - 1]) {
                continue;
            }

            if (candidates[i] > target) break;

            current.add(candidates[i]);
            backtrack(candidates, target - candidates[i], i + 1,
                     current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

---

## Additional Practice Problems

### 3. LC 216: Combination Sum III
**Difficulty:** Medium

**Why It's Good Practice:**
- Combination sum with size constraint
- Use digits 1-9, each at most once
- Find all k-number combinations that sum to n
- Adds complexity with multiple constraints

**Approach:**
- Similar to Combination Sum II
- Additional constraint: exactly k numbers
- Numbers from 1-9, no reuse

**Code:**
```python
def combinationSum3(k, n):
    result = []

    def backtrack(start, target, current):
        # Found valid combination
        if len(current) == k and target == 0:
            result.append(current[:])
            return

        # Pruning: too many numbers or target exceeded
        if len(current) >= k or target <= 0:
            return

        # Try digits from start to 9
        for i in range(start, 10):
            if i > target:
                break

            current.append(i)
            backtrack(i + 1, target - i, current)
            current.pop()

    backtrack(1, n, [])
    return result
```

---

### 4. LC 377: Combination Sum IV
**Difficulty:** Medium

**Why It's Good Practice:**
- Count combinations, not generate them
- Order matters: [1,2] and [2,1] are different
- Better solved with DP, but understand backtracking approach
- Shows when to switch from backtracking to DP

**Approach (DP):**
- This is actually a permutation problem (order matters)
- Use DP: dp[i] = ways to form sum i
- For each sum i, try each candidate
- `dp[i] += dp[i - candidate]`

**Code:**
```python
def combinationSum4(nums, target):
    # DP approach (backtracking too slow)
    dp = [0] * (target + 1)
    dp[0] = 1  # One way to make 0: use nothing

    for i in range(1, target + 1):
        for num in nums:
            if i >= num:
                dp[i] += dp[i - num]

    return dp[target]

# Backtracking (with memoization) - for understanding
def combinationSum4_backtrack(nums, target):
    memo = {}

    def backtrack(remain):
        if remain == 0:
            return 1
        if remain < 0:
            return 0
        if remain in memo:
            return memo[remain]

        count = 0
        for num in nums:
            count += backtrack(remain - num)

        memo[remain] = count
        return count

    return backtrack(target)
```

---

### 5. LC 518: Coin Change 2
**Difficulty:** Medium

**Why It's Good Practice:**
- Count number of combinations (not generate)
- Classic DP problem related to combination sum
- Understand difference between combinations and permutations
- Order doesn't matter: [1,2] and [2,1] are same

**Approach:**
- Use 2D DP or 1D DP
- dp[i] = ways to make amount i
- For each coin, update all amounts

**Code:**
```python
def change(amount, coins):
    dp = [0] * (amount + 1)
    dp[0] = 1  # One way to make 0

    # For each coin
    for coin in coins:
        # Update all amounts >= coin
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]

    return dp[amount]

# Backtracking approach (understanding)
def change_backtrack(amount, coins):
    count = [0]

    def backtrack(start, remain):
        if remain == 0:
            count[0] += 1
            return

        for i in range(start, len(coins)):
            if coins[i] <= remain:
                backtrack(i, remain - coins[i])

    backtrack(0, amount)
    return count[0]
```

---

## Pruning Techniques

### 1. Target-Based Pruning
```python
def backtrack(start, target, current):
    # Stop when target reached
    if target == 0:
        result.append(current[:])
        return

    # Stop when exceeded target
    if target < 0:
        return

    # Or combine both
    if target <= 0:
        if target == 0:
            result.append(current[:])
        return
```

### 2. Sorted Array Pruning
```python
# If array is sorted
candidates.sort()

def backtrack(start, target, current):
    for i in range(start, len(candidates)):
        # If current too large, all following are too
        if candidates[i] > target:
            break  # Stop loop entirely

        # Continue backtracking...
```

### 3. Duplicate Skipping
```python
def backtrack(start, target, current):
    for i in range(start, len(candidates)):
        # Skip duplicates at same recursion level
        if i > start and candidates[i] == candidates[i - 1]:
            continue

        # Continue backtracking...
```

### 4. Count/Size Constraint Pruning
```python
def backtrack(start, target, current, k):
    # Stop if too many elements
    if len(current) > k:
        return

    # Or check remaining capacity
    remaining_slots = k - len(current)
    if remaining_slots <= 0 and target != 0:
        return
```

### 5. Remaining Elements Pruning
```python
def backtrack(start, target, current, k):
    # Not enough elements remaining
    need = k - len(current)
    available = len(candidates) - start
    if available < need:
        return
```

## Common Pitfalls

1. **Reuse vs No Reuse Confusion:**
   ```python
   # With reuse (LC 39)
   backtrack(i, target - candidates[i], current)  # Pass i

   # Without reuse (LC 40)
   backtrack(i + 1, target - candidates[i], current)  # Pass i+1
   ```

2. **Duplicate Handling:**
   ```python
   # WRONG: Skip all duplicates
   if candidates[i] == candidates[i - 1]:
       continue

   # CORRECT: Skip duplicates at same level only
   if i > start and candidates[i] == candidates[i - 1]:
       continue
   ```

3. **Forgetting to Sort:**
   - Must sort for duplicate detection
   - Enables early termination pruning
   - Always sort before backtracking

4. **Target Tracking:**
   ```python
   # WRONG: Modifying target variable
   target -= candidates[i]
   backtrack(i, target, current)

   # CORRECT: Pass new target value
   backtrack(i, target - candidates[i], current)
   ```

5. **Result Collection Timing:**
   ```python
   # WRONG: Collect after loop
   if target == 0:
       result.append(current[:])
   # ... continue recursing

   # CORRECT: Collect and return
   if target == 0:
       result.append(current[:])
       return
   ```

## Tips and Tricks

1. **Standard Template:**
   ```python
   def backtrack(start, target, current):
       # Base case: found solution
       if target == 0:
           result.append(current[:])
           return

       # Iterate from start index
       for i in range(start, len(candidates)):
           # Pruning conditions
           if candidates[i] > target:
               break

           # Skip duplicates
           if i > start and candidates[i] == candidates[i-1]:
               continue

           # Choose
           current.append(candidates[i])
           # Explore (i or i+1 depending on reuse)
           backtrack(i, target - candidates[i], current)
           # Unchoose
           current.pop()
   ```

2. **When to Use DP Instead:**
   - Counting solutions (not generating them)
   - Order matters (permutations, not combinations)
   - Very large target values
   - Overlapping subproblems

3. **Optimization Tips:**
   - Sort array first
   - Use early termination
   - Skip duplicates properly
   - Track remaining target, not current sum

4. **Debugging Strategy:**
   - Print current state and target
   - Visualize as tree
   - Check base cases
   - Verify pruning conditions

5. **Problem Variants:**
   - **Unlimited reuse:** Pass same index
   - **Use once:** Pass next index
   - **Fixed count:** Add length constraint
   - **Order matters:** It's permutations, use DP

## Complexity Analysis Summary

| Problem Variant | Time Complexity | Space Complexity | Key Factor |
|-----------------|----------------|------------------|------------|
| With Reuse | O(2^(T/M)) | O(T/M) | T=target, M=min |
| Without Reuse | O(2^n) | O(n) | n=array length |
| Fixed Count k | O(C(n,k)) | O(k) | Combinations |
| Count Only (DP) | O(n × T) | O(T) | DP approach |

**Key Insights:**
- **With reuse:** Depth determined by target/min_element
- **Without reuse:** Depth determined by array length
- **Generating vs Counting:** Backtracking generates, DP counts
- **Space:** Recursion depth, not output size

## Combination Sum vs Related Patterns

```
Pattern Comparison:

Combination Sum:
- Target sum constraint
- Can reuse elements (or not, depending on variant)
- Find all valid combinations
- Example: [2,2,3] sums to 7

Subsets:
- No target constraint
- Each element used at most once
- All possible subsets
- Example: [], [2], [3], [2,3]

Permutations:
- Order matters
- All elements used
- Different arrangements
- Example: [2,3] vs [3,2] are different

Combinations:
- Fixed size k
- Order doesn't matter
- Choose k from n
- Example: Choose 2 from [1,2,3]
```

## Advanced Techniques

### 1. Memoization for Count Problems
```python
def combination_sum_count(candidates, target):
    memo = {}

    def backtrack(start, remain):
        if remain == 0:
            return 1
        if remain < 0:
            return 0
        if (start, remain) in memo:
            return memo[(start, remain)]

        count = 0
        for i in range(start, len(candidates)):
            count += backtrack(i, remain - candidates[i])

        memo[(start, remain)] = count
        return count

    return backtrack(0, target)
```

### 2. Tracking Minimum Combinations
```python
def min_combination_sum(candidates, target):
    min_count = [float('inf')]

    def backtrack(start, remain, count):
        if remain == 0:
            min_count[0] = min(min_count[0], count)
            return

        if count >= min_count[0]:  # Pruning
            return

        for i in range(start, len(candidates)):
            if candidates[i] > remain:
                break
            backtrack(i, remain - candidates[i], count + 1)

    backtrack(0, target, 0)
    return min_count[0] if min_count[0] != float('inf') else -1
```

## Related Patterns
- Pattern 46: Subsets (similar structure, different goal)
- Pattern 47: Permutations (order matters version)
- Pattern 77: Combinations (fixed size, no sum constraint)
- DP Pattern: Coin Change (counting versions)

---

**Next Pattern:** [Pattern 49: Parentheses Generation](../Pattern-49-Parentheses-Generation/README.md)
