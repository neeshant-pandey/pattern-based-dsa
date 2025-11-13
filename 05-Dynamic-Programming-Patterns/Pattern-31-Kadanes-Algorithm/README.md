# Pattern 31: Kadane's Algorithm

## Overview
Kadane's Algorithm is a dynamic programming technique for finding the maximum/minimum subarray sum in O(n) time. This elegant algorithm maintains a running sum and makes a greedy choice at each position: either extend the current subarray or start a new one. It's fundamental for solving many array optimization problems.

## Key Characteristics
- **State Definition:** `dp[i]` = maximum sum of subarray ending at index i
- **Recurrence:** `dp[i] = max(nums[i], dp[i-1] + nums[i])`
- **Greedy Choice:** At each position, decide to extend current subarray or start fresh
- **Running Maximum:** Track global maximum as we iterate
- **Time Complexity:** O(n) single pass through array
- **Space Complexity:** O(1) with optimization (only need previous state)

## When to Use This Pattern
- Finding maximum/minimum sum of contiguous subarray
- Finding maximum/minimum product of subarray
- Circular array variations (wrap-around)
- Finding maximum absolute sum
- Problems involving contiguous sequences with optimization

## DP State Definition and Transitions

### Standard Maximum Subarray
```
State: dp[i] = maximum sum of subarray ending at index i
Transition: dp[i] = max(nums[i], dp[i-1] + nums[i])
Base Case: dp[0] = nums[0]
Result: max(dp[0], dp[1], ..., dp[n-1])
```

### Key Insight
```
At each position i:
- Option 1: Start new subarray from i -> nums[i]
- Option 2: Extend previous subarray -> dp[i-1] + nums[i]
Choose the maximum of these two options
```

## Template Code

### Top-Down (Memoization)

```python
def max_subarray_top_down(nums):
    """
    Template for Kadane's with memoization
    (Note: Usually bottom-up is more natural for this pattern)
    """
    n = len(nums)
    memo = {}

    def dp(i):
        if i == 0:
            return nums[0]

        if i in memo:
            return memo[i]

        # Max subarray ending at i
        memo[i] = max(nums[i], dp(i - 1) + nums[i])
        return memo[i]

    # Compute all states and return maximum
    return max(dp(i) for i in range(n))
```

```java
class Solution {
    private Map<Integer, Integer> memo = new HashMap<>();
    private int[] nums;

    public int maxSubarrayTopDown(int[] nums) {
        this.nums = nums;
        int maxSum = Integer.MIN_VALUE;

        for (int i = 0; i < nums.length; i++) {
            maxSum = Math.max(maxSum, dp(i));
        }

        return maxSum;
    }

    private int dp(int i) {
        if (i == 0) return nums[0];

        if (memo.containsKey(i)) {
            return memo.get(i);
        }

        int result = Math.max(nums[i], dp(i - 1) + nums[i]);
        memo.put(i, result);
        return result;
    }
}
```

### Bottom-Up (Tabulation) - Classic Kadane's

```python
def max_subarray_bottom_up(nums):
    """
    Classic Kadane's Algorithm - Bottom-Up
    """
    if not nums:
        return 0

    max_ending_here = nums[0]
    max_so_far = nums[0]

    for i in range(1, len(nums)):
        # Extend current subarray or start new one
        max_ending_here = max(nums[i], max_ending_here + nums[i])
        # Update global maximum
        max_so_far = max(max_so_far, max_ending_here)

    return max_so_far
```

```java
class Solution {
    public int maxSubarray(int[] nums) {
        if (nums.length == 0) return 0;

        int maxEndingHere = nums[0];
        int maxSoFar = nums[0];

        for (int i = 1; i < nums.length; i++) {
            // Extend current subarray or start new one
            maxEndingHere = Math.max(nums[i], maxEndingHere + nums[i]);
            // Update global maximum
            maxSoFar = Math.max(maxSoFar, maxEndingHere);
        }

        return maxSoFar;
    }
}
```

### Space-Optimized (O(1) space)

```python
def max_subarray_optimized(nums):
    """
    Space-optimized Kadane's - only tracks current sum
    """
    current_sum = 0
    max_sum = float('-inf')

    for num in nums:
        current_sum = max(num, current_sum + num)
        max_sum = max(max_sum, current_sum)

    return max_sum
```

## Problems from Spreadsheet

### 1. LC 53: Maximum Subarray
**Difficulty:** Medium

**Problem:** Find the contiguous subarray with the largest sum.

**DP State Definition:**
- `dp[i]` = maximum sum of subarray ending at index i

**Transition Equation:**
```
dp[i] = max(nums[i], dp[i-1] + nums[i])
Base: dp[0] = nums[0]
Result: max(dp)
```

**DP Table Example:**
```
nums:     [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Index:      0  1   2  3   4  5  6   7  8
dp:        -2  1  -2  4   3  5  6   1  5
max_so_far: -2  1   1  4   4  5  6   6  6

Explanation at index 3:
- Start new: 4
- Extend: -3 + 4 = 1
- Choose 4 (start new)
```

**Python Solution:**
```python
def maxSubArray(nums):
    current_sum = 0
    max_sum = float('-inf')

    for num in nums:
        current_sum = max(num, current_sum + num)
        max_sum = max(max_sum, current_sum)

    return max_sum
```

**Java Solution:**
```java
public int maxSubArray(int[] nums) {
    int currentSum = 0;
    int maxSum = Integer.MIN_VALUE;

    for (int num : nums) {
        currentSum = Math.max(num, currentSum + num);
        maxSum = Math.max(maxSum, currentSum);
    }

    return maxSum;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 2. LC 918: Maximum Sum Circular Subarray
**Difficulty:** Medium

**Problem:** Find maximum sum of a non-empty subarray in a circular array.

**DP State Definition:**
- Need to consider two cases:
  1. Maximum subarray doesn't wrap (standard Kadane's)
  2. Maximum subarray wraps around (total - minimum subarray)

**Approach:**
```
Case 1: Max subarray in middle (no wrap)
        => Standard Kadane's

Case 2: Max subarray wraps around
        => Total sum - (minimum subarray in middle)
        => max_circular = total - min_subarray

Result: max(max_normal, max_circular)

Edge case: If all numbers are negative, max_circular would be total - total = 0
          In this case, return max_normal
```

**Visualization:**
```
Array: [5, -3, 5]
Normal max: [5, -3, 5] = 7 (no wrap)
Circular max: [5] + [5] = 10 (wrap around, skip -3)

Calculation:
Total = 7
Min subarray = -3
Max circular = 7 - (-3) = 10
Result = max(7, 10) = 10
```

**Python Solution:**
```python
def maxSubarraySumCircular(nums):
    def kadane(arr):
        current_sum = 0
        max_sum = float('-inf')
        for num in arr:
            current_sum = max(num, current_sum + num)
            max_sum = max(max_sum, current_sum)
        return max_sum

    def kadane_min(arr):
        current_sum = 0
        min_sum = float('inf')
        for num in arr:
            current_sum = min(num, current_sum + num)
            min_sum = min(min_sum, current_sum)
        return min_sum

    max_normal = kadane(nums)
    total = sum(nums)
    min_subarray = kadane_min(nums)

    # If all numbers are negative, max_circular would be 0
    if max_normal < 0:
        return max_normal

    max_circular = total - min_subarray
    return max(max_normal, max_circular)
```

**Java Solution:**
```java
public int maxSubarraySumCircular(int[] nums) {
    int maxNormal = kadaneMax(nums);
    int total = 0;

    for (int num : nums) total += num;

    int minSubarray = kadaneMin(nums);

    // If all numbers are negative
    if (maxNormal < 0) return maxNormal;

    int maxCircular = total - minSubarray;
    return Math.max(maxNormal, maxCircular);
}

private int kadaneMax(int[] nums) {
    int currentSum = 0, maxSum = Integer.MIN_VALUE;
    for (int num : nums) {
        currentSum = Math.max(num, currentSum + num);
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}

private int kadaneMin(int[] nums) {
    int currentSum = 0, minSum = Integer.MAX_VALUE;
    for (int num : nums) {
        currentSum = Math.min(num, currentSum + num);
        minSum = Math.min(minSum, currentSum);
    }
    return minSum;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 3. LC 152: Maximum Product Subarray
**Difficulty:** Medium

**Problem:** Find contiguous subarray with the largest product.

**DP State Definition:**
- `max_product[i]` = maximum product of subarray ending at index i
- `min_product[i]` = minimum product of subarray ending at index i
  (Need to track minimum because negative × negative = positive)

**Transition Equation:**
```
max_product[i] = max(nums[i], max_product[i-1] * nums[i], min_product[i-1] * nums[i])
min_product[i] = min(nums[i], max_product[i-1] * nums[i], min_product[i-1] * nums[i])

Key insight: A negative number can turn min into max and vice versa
```

**DP Table Example:**
```
nums:      [2,  3, -2,  4]
Index:      0   1   2   3
max_prod:   2   6  -2   4
min_prod:   2   6 -12 -48
result:     2   6   6   6

At index 2 (-2):
- Start new: -2
- Extend max: 6 × -2 = -12
- Extend min: 6 × -2 = -12
- max_prod = -2, min_prod = -12
```

**Python Solution:**
```python
def maxProduct(nums):
    if not nums:
        return 0

    max_prod = min_prod = result = nums[0]

    for i in range(1, len(nums)):
        num = nums[i]

        # Store max_prod before updating (needed for min_prod calculation)
        temp = max_prod

        # Update max_prod considering all three options
        max_prod = max(num, max_prod * num, min_prod * num)

        # Update min_prod
        min_prod = min(num, temp * num, min_prod * num)

        # Update result
        result = max(result, max_prod)

    return result
```

**Java Solution:**
```java
public int maxProduct(int[] nums) {
    if (nums.length == 0) return 0;

    int maxProd = nums[0];
    int minProd = nums[0];
    int result = nums[0];

    for (int i = 1; i < nums.length; i++) {
        int num = nums[i];

        // Store maxProd before updating
        int temp = maxProd;

        // Update maxProd
        maxProd = Math.max(num, Math.max(maxProd * num, minProd * num));

        // Update minProd
        minProd = Math.min(num, Math.min(temp * num, minProd * num));

        // Update result
        result = Math.max(result, maxProd);
    }

    return result;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 4. LC 1749: Maximum Absolute Sum of Any Subarray
**Difficulty:** Medium

**Problem:** Find the maximum absolute value of the sum of any subarray.

**DP State Definition:**
- Apply Kadane's twice: once for max sum, once for min sum
- Result = max(|max_sum|, |min_sum|)

**Approach:**
```
Max absolute sum = max(max_subarray_sum, |min_subarray_sum|)

Need to find:
1. Maximum subarray sum (standard Kadane's)
2. Minimum subarray sum (inverted Kadane's)
Return max of their absolute values
```

**Python Solution:**
```python
def maxAbsoluteSum(nums):
    # Find max subarray sum
    max_sum = max_ending = 0
    for num in nums:
        max_ending = max(0, max_ending + num)
        max_sum = max(max_sum, max_ending)

    # Find min subarray sum (most negative)
    min_sum = min_ending = 0
    for num in nums:
        min_ending = min(0, min_ending + num)
        min_sum = min(min_sum, min_ending)

    return max(max_sum, abs(min_sum))
```

**Java Solution:**
```java
public int maxAbsoluteSum(int[] nums) {
    // Find max subarray sum
    int maxSum = 0, maxEnding = 0;
    for (int num : nums) {
        maxEnding = Math.max(0, maxEnding + num);
        maxSum = Math.max(maxSum, maxEnding);
    }

    // Find min subarray sum
    int minSum = 0, minEnding = 0;
    for (int num : nums) {
        minEnding = Math.min(0, minEnding + num);
        minSum = Math.min(minSum, minEnding);
    }

    return Math.max(maxSum, Math.abs(minSum));
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 5. LC 2321: Maximum Score Of Spliced Array
**Difficulty:** Hard

**Problem:** You can splice a subarray from nums2 into nums1 (or vice versa). Find maximum sum after one such operation.

**DP State Definition:**
- Calculate difference array: `diff[i] = nums2[i] - nums1[i]`
- Find maximum subarray sum of diff (max gain from swapping)
- Result = sum(nums1) + max_gain OR sum(nums2) + max_gain_reverse

**Approach:**
```
Splicing nums2[i:j] into nums1:
- Remove nums1[i:j], add nums2[i:j]
- Net gain = sum(nums2[i:j]) - sum(nums1[i:j])
            = sum(diff[i:j])

Use Kadane's to find max gain from both directions
```

**Python Solution:**
```python
def maximumsSplicedArray(nums1, nums2):
    def kadane(arr):
        max_sum = max_ending = 0
        for num in arr:
            max_ending = max(0, max_ending + num)
            max_sum = max(max_sum, max_ending)
        return max_sum

    # Calculate difference arrays
    diff1 = [nums2[i] - nums1[i] for i in range(len(nums1))]
    diff2 = [nums1[i] - nums2[i] for i in range(len(nums1))]

    # Max gain from swapping into nums1 and nums2
    gain1 = kadane(diff1)
    gain2 = kadane(diff2)

    # Original sums
    sum1 = sum(nums1)
    sum2 = sum(nums2)

    return max(sum1 + gain1, sum2 + gain2)
```

**Java Solution:**
```java
public int maximumsSplicedArray(int[] nums1, int[] nums2) {
    int n = nums1.length;

    // Calculate gains using Kadane's
    int gain1 = kadaneGain(nums2, nums1);  // Swap from nums2 to nums1
    int gain2 = kadaneGain(nums1, nums2);  // Swap from nums1 to nums2

    // Calculate original sums
    int sum1 = 0, sum2 = 0;
    for (int i = 0; i < n; i++) {
        sum1 += nums1[i];
        sum2 += nums2[i];
    }

    return Math.max(sum1 + gain1, sum2 + gain2);
}

private int kadaneGain(int[] from, int[] to) {
    int maxGain = 0, currentGain = 0;
    for (int i = 0; i < from.length; i++) {
        currentGain = Math.max(0, currentGain + from[i] - to[i]);
        maxGain = Math.max(maxGain, currentGain);
    }
    return maxGain;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1) with optimized implementation

---

## Additional Practice Problems

### 6. LC 1191: K-Concatenation Maximum Sum
**Difficulty:** Medium

**Why It's Good Practice:**
- Extends Kadane's to repeated arrays
- Combines Kadane's with prefix/suffix sums
- Practice with modular arithmetic
- Handles edge cases with pattern repetition

**Hint:** Consider three cases: max in single array, max spanning two arrays, max in middle copies

---

### 7. LC 1186: Maximum Subarray Sum with One Deletion
**Difficulty:** Medium

**Why It's Good Practice:**
- Kadane's variant with one removal allowed
- Track two states: with deletion and without deletion
- Practice state transitions with choices
- Good for understanding Kadane's flexibility

**Hint:** `dp[i][0]` = max without deletion, `dp[i][1]` = max with one deletion

---

### 8. LC 363: Max Sum of Rectangle No Larger Than K
**Difficulty:** Hard

**Why It's Good Practice:**
- Extends Kadane's to 2D (matrix)
- Combines with binary search/treeset
- Advanced application of subarray sum
- Great for mastering the pattern

**Hint:** Fix columns, apply Kadane's on row sums, use TreeSet for constraint

---

## Common Pitfalls

1. **Forgetting to initialize:** `max_sum` should be first element or `-infinity`, not 0
2. **Empty array handling:** Need to check for empty input
3. **All negative numbers:** Standard Kadane's handles this correctly by taking max(num, prev + num)
4. **Product overflow:** In maximum product subarray, use long or handle overflow
5. **Circular array edge case:** If all negative, don't return 0 (empty subarray not allowed)
6. **Min/Max tracking:** In product subarray, forgetting to track both min and max

## Tips and Tricks

1. **Intuition:** At each position, ask "Should I extend or start fresh?"
2. **State meaning:** `dp[i]` is "max sum ending here", not "max sum up to here"
3. **Space optimization:** Don't need full DP array, just previous state
4. **Variations:** Same pattern works for min sum, max product, etc.
5. **Circular arrays:** Use min subarray trick: `max_circular = total - min_subarray`
6. **Multiple arrays:** Create difference array and apply Kadane's
7. **With constraints:** Combine with sliding window or binary search
8. **2D extension:** Fix one dimension, apply Kadane's on the other

## Space Optimization Techniques

### Standard to Optimized
```python
# O(n) space - storing all dp values
dp = [0] * n
dp[0] = nums[0]
for i in range(1, n):
    dp[i] = max(nums[i], dp[i-1] + nums[i])
return max(dp)

# O(1) space - only track current
current_sum = 0
max_sum = float('-inf')
for num in nums:
    current_sum = max(num, current_sum + num)
    max_sum = max(max_sum, current_sum)
return max_sum
```

### Tracking Indices
```python
# If you need to track subarray indices
current_sum = 0
max_sum = float('-inf')
start = max_start = max_end = 0
temp_start = 0

for i, num in enumerate(nums):
    if current_sum < 0:
        current_sum = 0
        temp_start = i

    current_sum += num

    if current_sum > max_sum:
        max_sum = current_sum
        max_start = temp_start
        max_end = i

return nums[max_start:max_end+1]
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Maximum Subarray | O(n) | O(1) | Classic Kadane's |
| Circular Subarray | O(n) | O(1) | Two passes (max and min) |
| Maximum Product | O(n) | O(1) | Track both max and min |
| Maximum Absolute Sum | O(n) | O(1) | Two Kadane's passes |
| Spliced Array | O(n) | O(1) | Difference array + Kadane's |
| With K deletions | O(n×k) | O(n×k) or O(n) | DP with states |
| 2D Extension | O(n²×m) | O(m) | Fix columns, Kadane on rows |

## DP Table Visualization Examples

### Example 1: Maximum Subarray [-2,1,-3,4,-1,2,1,-5,4]
```
Index:       0   1   2  3   4  5  6   7  8
nums:       -2   1  -3  4  -1  2  1  -5  4
dp[i]:      -2   1  -2  4   3  5  6   1  5
max_so_far: -2   1   1  4   4  5  6   6  6
decision:    N   N   N  N   E  E  E   E  E

N = Start New subarray
E = Extend current subarray
```

### Example 2: Maximum Product [2,3,-2,4]
```
Index:     0   1    2   3
nums:      2   3   -2   4
max_prod:  2   6   -2   4
min_prod:  2   6  -12 -48
result:    2   6    6   6

At index 2: max = max(-2, 6×(-2), 6×(-2)) = -2
           min = min(-2, 6×(-2), 6×(-2)) = -12
```

### Example 3: Circular Array [5,-3,5]
```
Standard Kadane's:
Index:  0   1   2
nums:   5  -3   5
dp:     5   2   7
max = 7 (take all)

Circular (skip minimum):
Total = 7
Min subarray = -3
Max circular = 7 - (-3) = 10
Result = max(7, 10) = 10
```

## Related Patterns
- Pattern 9: Variable Size Sliding Window
- Pattern 30: 1D Array DP
- Pattern 32: Unbounded Knapsack (for variations with choices)
- Pattern 37: Grid DP (2D extension)

---

**Next Pattern:** [Pattern 32: Coin Change/Unbounded Knapsack](../Pattern-32-Coin-Change-Unbounded-Knapsack/README.md)
