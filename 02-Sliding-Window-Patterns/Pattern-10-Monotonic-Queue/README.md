# Pattern 10: Monotonic Queue (Deque for Sliding Window)

## Overview
The Monotonic Queue pattern uses a deque (double-ended queue) to efficiently track the maximum or minimum element in a sliding window. By maintaining elements in monotonic order (either increasing or decreasing), we can answer "what's the max/min in the current window?" in O(1) time while the window slides through an array.

## Key Characteristics
- Uses deque to store indices (not values) in monotonic order
- For maximum: maintain decreasing order (largest at front)
- For minimum: maintain increasing order (smallest at front)
- Each element is added and removed from deque at most once
- Time Complexity: O(n) for entire traversal
- Space Complexity: O(k) where k is window size

## When to Use This Pattern
- Finding max/min in every sliding window
- Sliding window maximum/minimum problems
- When you need efficient range queries on sliding windows
- Problems asking for "maximum in each window of size k"
- When naive O(n×k) solution times out and you need O(n)

## Template Code

```python
from collections import deque

def sliding_window_maximum(arr, k):
    """
    Template for monotonic queue (maximum in each window)
    """
    if not arr or k == 0:
        return []

    dq = deque()  # Stores indices
    result = []

    for i in range(len(arr)):
        # Remove indices that are out of current window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Remove indices whose values are smaller than current
        # (they can never be maximum)
        while dq and arr[dq[-1]] < arr[i]:
            dq.pop()

        # Add current index
        dq.append(i)

        # Add to result once we have a complete window
        if i >= k - 1:
            result.append(arr[dq[0]])

    return result
```

```java
import java.util.Deque;
import java.util.LinkedList;

class Solution {
    public int[] slidingWindowMaximum(int[] arr, int k) {
        if (arr == null || arr.length == 0 || k == 0) {
            return new int[0];
        }

        Deque<Integer> dq = new LinkedList<>();
        int[] result = new int[arr.length - k + 1];
        int idx = 0;

        for (int i = 0; i < arr.length; i++) {
            // Remove out of window indices
            while (!dq.isEmpty() && dq.peekFirst() < i - k + 1) {
                dq.pollFirst();
            }

            // Remove smaller elements
            while (!dq.isEmpty() && arr[dq.peekLast()] < arr[i]) {
                dq.pollLast();
            }

            dq.offerLast(i);

            // Add to result
            if (i >= k - 1) {
                result[idx++] = arr[dq.peekFirst()];
            }
        }

        return result;
    }
}
```

## Visual Representation

```
Array: [1, 3, -1, -3, 5, 3, 6, 7], k=3

Initial window [1, 3, -1]:
Step 1: Add index 0 (1)      → dq = [0]
Step 2: Add index 1 (3)      → dq = [1]        (remove 0, since 1 < 3)
Step 3: Add index 2 (-1)     → dq = [1, 2]     (keep 1, add 2)
Result: max = arr[1] = 3

Window [3, -1, -3]:
Step 4: Add index 3 (-3)     → dq = [1, 2, 3]
        Remove index 0       → out of window
Result: max = arr[1] = 3

Window [-1, -3, 5]:
Step 5: Add index 4 (5)      → dq = [4]        (remove all, 5 is largest)
        Remove index 1       → out of window
Result: max = arr[4] = 5

Window [-3, 5, 3]:
Step 6: Add index 5 (3)      → dq = [4, 5]     (5 > 3, keep both)
Result: max = arr[4] = 5

Window [5, 3, 6]:
Step 7: Add index 6 (6)      → dq = [6]        (remove all, 6 is largest)
Result: max = arr[6] = 6

Window [3, 6, 7]:
Step 8: Add index 7 (7)      → dq = [7]        (remove all, 7 is largest)
Result: max = arr[7] = 7

Final result: [3, 3, 5, 5, 6, 7]
```

## Monotonic Deque Principles

### For Maximum (Decreasing Deque):
```
Deque maintains: arr[dq[0]] >= arr[dq[1]] >= arr[dq[2]] >= ...

Why? Because if arr[i] >= arr[j] and i > j (i is more recent),
then arr[j] can never be the maximum in any future window.
```

### For Minimum (Increasing Deque):
```
Deque maintains: arr[dq[0]] <= arr[dq[1]] <= arr[dq[2]] <= ...

Why? Because if arr[i] <= arr[j] and i > j (i is more recent),
then arr[j] can never be the minimum in any future window.
```

## Problems from Spreadsheet

### 1. LC 239: Sliding Window Maximum
**Difficulty:** Hard

**Problem:** Find the maximum value in each sliding window of size k.

**Approach:**
- Use monotonic decreasing deque (stores indices)
- Front of deque always contains index of maximum element
- Remove indices outside window from front
- Remove smaller elements from back before adding new element

**Time Complexity:** O(n) - each element added/removed once
**Space Complexity:** O(k)

**Code:**
```python
from collections import deque

def maxSlidingWindow(nums, k):
    if not nums or k == 0:
        return []
    if k == 1:
        return nums

    dq = deque()
    result = []

    for i in range(len(nums)):
        # Remove indices outside current window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Remove indices of smaller elements
        # They can't be maximum
        while dq and nums[dq[-1]] < nums[i]:
            dq.pop()

        dq.append(i)

        # Start adding to result after first window
        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

**Alternative - Cleaner Implementation:**
```python
from collections import deque

def maxSlidingWindow(nums, k):
    dq = deque()
    result = []

    for i, num in enumerate(nums):
        # Remove elements outside window
        if dq and dq[0] == i - k:
            dq.popleft()

        # Maintain decreasing order
        while dq and nums[dq[-1]] < num:
            dq.pop()

        dq.append(i)

        # Append result
        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

---

### 2. LC 862: Shortest Subarray with Sum at Least K
**Difficulty:** Hard

**Problem:** Find the shortest contiguous subarray with sum >= k. Array can have negative numbers.

**Approach:**
- Use prefix sums
- Use monotonic increasing deque on prefix sums
- For each prefix sum, find the leftmost prefix sum where difference >= k
- Maintain increasing deque to find minimum length

**Key Insight:** With negative numbers, we can't use simple two-pointer. Monotonic deque helps find the optimal left boundary.

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
from collections import deque

def shortestSubarray(nums, k):
    n = len(nums)
    prefix = [0]

    # Build prefix sum
    for num in nums:
        prefix.append(prefix[-1] + num)

    dq = deque()
    min_length = float('inf')

    for i in range(n + 1):
        # Check if we can form a subarray ending at i-1
        while dq and prefix[i] - prefix[dq[0]] >= k:
            min_length = min(min_length, i - dq.popleft())

        # Maintain increasing deque on prefix sums
        # Remove larger prefix sums (they won't give shorter subarrays)
        while dq and prefix[i] <= prefix[dq[-1]]:
            dq.pop()

        dq.append(i)

    return min_length if min_length != float('inf') else -1
```

**Detailed Explanation:**
```python
"""
Why monotonic increasing deque on prefix sums?

If prefix[j] > prefix[i] and j < i:
- For any future position p, if prefix[p] - prefix[j] >= k,
  then prefix[p] - prefix[i] >= k (larger difference)
- And p - i > p - j (longer length)
- So prefix[j] is strictly worse than prefix[i]

Example: nums = [2, -1, 2], k = 3
prefix = [0, 2, 1, 3]
         indices: 0  1  2  3

At i=2: prefix[2]=1 < prefix[1]=2
Remove prefix[1], keep prefix[2]
Because prefix[2] gives potentially shorter subarrays

At i=3: prefix[3]=3
- prefix[3] - prefix[0] = 3 >= 3 ✓ → length = 3
- prefix[3] - prefix[2] = 2 < 3 ✗
"""
```

---

### 3. LC 1696: Jump Game VI
**Difficulty:** Medium

**Problem:** Max score path where you can jump at most k positions forward.

**Approach:**
- Use dynamic programming with monotonic deque optimization
- dp[i] = maximum score to reach index i
- dp[i] = nums[i] + max(dp[i-k], ..., dp[i-1])
- Use decreasing deque to find max in last k dp values

**Time Complexity:** O(n) instead of O(n×k)
**Space Complexity:** O(n)

**Code:**
```python
from collections import deque

def maxResult(nums, k):
    n = len(nums)
    dp = [0] * n
    dp[0] = nums[0]

    # Monotonic decreasing deque storing indices
    dq = deque([0])

    for i in range(1, n):
        # Remove indices outside window [i-k, i-1]
        while dq and dq[0] < i - k:
            dq.popleft()

        # Current max is dp[dq[0]]
        dp[i] = nums[i] + dp[dq[0]]

        # Maintain decreasing order
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()

        dq.append(i)

    return dp[n - 1]
```

**Why This Works:**
```python
"""
Without deque (naive): O(n×k)
for i in range(1, n):
    dp[i] = nums[i] + max(dp[max(0, i-k):i])

With monotonic deque: O(n)
- Deque maintains indices of potential maximum values
- Front of deque always has index of actual maximum
- We remove smaller values that can't be maximum
"""
```

---

## Additional Practice Problems

### 4. LC 1425: Constrained Subsequence Sum
**Difficulty:** Hard

**Why It's Good Practice:**
- Similar to Jump Game VI but with subsequence instead of path
- Same monotonic deque optimization technique
- Great for understanding DP + deque optimization

**Code:**
```python
from collections import deque

def constrainedSubsetSum(nums, k):
    n = len(nums)
    dp = [0] * n
    dp[0] = nums[0]
    dq = deque([0])

    for i in range(1, n):
        # Remove out of range
        while dq and dq[0] < i - k:
            dq.popleft()

        # Take current element with or without previous
        dp[i] = max(nums[i], nums[i] + dp[dq[0]])

        # Maintain decreasing deque
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()

        dq.append(i)

    return max(dp)
```

---

### 5. LC 1438: Longest Continuous Subarray With Absolute Diff <= Limit
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses TWO monotonic deques (one for max, one for min)
- Excellent for understanding dual deque technique
- Combines with variable-size sliding window

**Code:**
```python
from collections import deque

def longestSubarray(nums, limit):
    max_dq = deque()  # Decreasing (max at front)
    min_dq = deque()  # Increasing (min at front)
    left = 0
    max_length = 0

    for right in range(len(nums)):
        # Update max deque
        while max_dq and nums[max_dq[-1]] < nums[right]:
            max_dq.pop()
        max_dq.append(right)

        # Update min deque
        while min_dq and nums[min_dq[-1]] > nums[right]:
            min_dq.pop()
        min_dq.append(right)

        # Contract window if difference > limit
        while nums[max_dq[0]] - nums[min_dq[0]] > limit:
            left += 1
            # Remove indices that are now outside window
            if max_dq[0] < left:
                max_dq.popleft()
            if min_dq[0] < left:
                min_dq.popleft()

        max_length = max(max_length, right - left + 1)

    return max_length
```

---

### 6. LC 1499: Max Value of Equation
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced monotonic deque application
- Combines with math transformation
- Excellent interview-level problem

**Problem:** Given points where points[i] = [xi, yi], find max value of equation:
yi + yj + |xi - xj| where |xi - xj| <= k

**Approach:**
- Since points sorted by x: |xi - xj| = xj - xi (for i < j)
- Equation becomes: (yi - xi) + (yj + xj)
- Use deque to maintain maximum (yi - xi) in valid range

**Code:**
```python
from collections import deque

def findMaxValueOfEquation(points, k):
    # Deque stores (y - x, x)
    dq = deque()
    max_value = float('-inf')

    for x, y in points:
        # Remove points where distance > k
        while dq and x - dq[0][1] > k:
            dq.popleft()

        # Calculate max value if deque not empty
        if dq:
            max_value = max(max_value, dq[0][0] + y + x)

        # Maintain decreasing order on (y - x)
        while dq and dq[-1][0] <= y - x:
            dq.pop()

        dq.append((y - x, x))

    return max_value
```

---

## Common Pitfalls

1. **Storing values instead of indices:**
   ```python
   # WRONG: Can't remove out-of-window elements
   dq.append(nums[i])

   # CORRECT: Store indices
   dq.append(i)
   ```

2. **Wrong comparison for removal:**
   ```python
   # For maximum (decreasing deque)
   while dq and arr[dq[-1]] < arr[i]:  # Correct
   while dq and arr[dq[-1]] <= arr[i]:  # Also works, removes equal

   # For minimum (increasing deque)
   while dq and arr[dq[-1]] > arr[i]:  # Correct
   ```

3. **Not removing out-of-window indices:**
   ```python
   # Must check and remove at each step
   while dq and dq[0] < i - k + 1:
       dq.popleft()
   ```

4. **Starting result too early:**
   ```python
   # Only start recording after first complete window
   if i >= k - 1:
       result.append(arr[dq[0]])
   ```

5. **Confusing increasing vs decreasing:**
   - Maximum → Decreasing deque (largest at front)
   - Minimum → Increasing deque (smallest at front)

## Tips and Tricks

1. **Always store indices, not values:**
   - Indices allow you to remove out-of-window elements
   - Values don't tell you position

2. **Deque invariant:**
   ```python
   # For maximum (decreasing):
   # arr[dq[0]] >= arr[dq[1]] >= arr[dq[2]] >= ...

   # For minimum (increasing):
   # arr[dq[0]] <= arr[dq[1]] <= arr[dq[2]] <= ...
   ```

3. **Two-step removal:**
   ```python
   # Step 1: Remove out-of-window (from front)
   while dq and dq[0] < i - k + 1:
       dq.popleft()

   # Step 2: Maintain monotonic property (from back)
   while dq and arr[dq[-1]] < arr[i]:
       dq.pop()
   ```

4. **Window calculation:**
   ```python
   # Fixed window of size k
   window_start = i - k + 1

   # Variable window
   window_size = right - left + 1
   ```

5. **When to add to result:**
   ```python
   # After first complete window is formed
   if i >= k - 1:  # or if i + 1 >= k
       result.append(arr[dq[0]])
   ```

## Pattern Variations

### 1. Sliding Window Minimum
```python
from collections import deque

def sliding_window_minimum(arr, k):
    """Monotonic increasing deque"""
    dq = deque()
    result = []

    for i in range(len(arr)):
        # Remove out of window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Maintain increasing order (remove larger elements)
        while dq and arr[dq[-1]] > arr[i]:
            dq.pop()

        dq.append(i)

        if i >= k - 1:
            result.append(arr[dq[0]])

    return result
```

### 2. Both Min and Max
```python
from collections import deque

def sliding_window_min_max(arr, k):
    """Track both min and max"""
    max_dq = deque()  # Decreasing
    min_dq = deque()  # Increasing
    result = []

    for i in range(len(arr)):
        # Update max deque
        while max_dq and max_dq[0] < i - k + 1:
            max_dq.popleft()
        while max_dq and arr[max_dq[-1]] < arr[i]:
            max_dq.pop()
        max_dq.append(i)

        # Update min deque
        while min_dq and min_dq[0] < i - k + 1:
            min_dq.popleft()
        while min_dq and arr[min_dq[-1]] > arr[i]:
            min_dq.pop()
        min_dq.append(i)

        if i >= k - 1:
            result.append((arr[min_dq[0]], arr[max_dq[0]]))

    return result
```

### 3. Maximum with Value Check
```python
from collections import deque

def max_with_condition(arr, k, condition):
    """Only consider elements meeting condition"""
    dq = deque()
    result = []

    for i in range(len(arr)):
        # Remove out of window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Only add if meets condition
        if condition(arr[i]):
            while dq and arr[dq[-1]] < arr[i]:
                dq.pop()
            dq.append(i)

        if i >= k - 1:
            result.append(arr[dq[0]] if dq else None)

    return result
```

### 4. DP Optimization with Deque
```python
from collections import deque

def dp_with_deque(arr, k):
    """Optimize DP where dp[i] depends on max/min of last k dp values"""
    n = len(arr)
    dp = [0] * n
    dp[0] = arr[0]
    dq = deque([0])

    for i in range(1, n):
        # Remove out of range
        while dq and dq[0] < i - k:
            dq.popleft()

        # Update DP
        dp[i] = arr[i] + (dp[dq[0]] if dq else 0)

        # Maintain monotonic deque
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()
        dq.append(i)

    return dp[-1]
```

## Complexity Analysis Summary

| Operation | Without Deque | With Monotonic Deque |
|-----------|---------------|----------------------|
| Find max in window | O(k) | O(1) amortized |
| Process all windows | O(n×k) | O(n) |
| Space | O(1) | O(k) |
| Each element added | Once | Once |
| Each element removed | Once | Once |

**Why O(n) total?**
- Each element is added to deque exactly once
- Each element is removed from deque at most once
- Total operations = 2n = O(n)

## Comparison: Naive vs Monotonic Deque

### Naive Approach:
```python
def max_sliding_window_naive(arr, k):
    result = []
    for i in range(len(arr) - k + 1):
        window_max = max(arr[i:i+k])  # O(k) for each window
        result.append(window_max)
    return result
# Time: O(n×k)
```

### Monotonic Deque:
```python
def max_sliding_window_optimized(arr, k):
    # ... (as shown above)
    return result
# Time: O(n)
```

**Speedup:** From O(n×k) to O(n) - significant for large k!

## When to Choose This Pattern

✅ **Use Monotonic Deque When:**
- You need max/min in sliding windows
- Window size is large (k > 10)
- You're doing this operation repeatedly
- You need O(n) instead of O(n×k)

❌ **Don't Use When:**
- Window size is very small (k ≤ 3)
- Single query (not sliding)
- Need median or other statistics (use heap/balanced tree)

## Common Interview Questions

1. **"Why not use a heap?"**
   - Heap: O(n log k) - slower
   - Deque: O(n) - faster
   - Heap can't efficiently remove arbitrary elements

2. **"Why store indices not values?"**
   - Need to know position to remove out-of-window elements
   - Need to track which element is which

3. **"What's the space complexity?"**
   - O(k) in worst case
   - Often much less in practice
   - Deque size ≤ k

4. **"Can this work with negative numbers?"**
   - Yes! Comparison works with any comparable type
   - Just use proper comparison operators

## Related Patterns
- Pattern 8: Fixed Size Sliding Window (basic sliding window)
- Pattern 9: Variable Size Sliding Window (dynamic windows)
- Pattern 11: Character Frequency Matching (specific string problems)
- Stack Patterns: Monotonic Stack (similar concept, different structure)

---

**Previous Pattern:** [Pattern 9: Variable Size](../Pattern-09-Variable-Size/README.md)
**Next Pattern:** [Pattern 11: Character Frequency Matching](../Pattern-11-Character-Frequency-Matching/README.md)
