# Pattern 8: Fixed Size Sliding Window

## Overview
The Fixed Size Sliding Window pattern maintains a window of constant size k that slides through an array or string. As the window moves, we add new elements from the right and remove elements from the left, efficiently computing results for each window position.

## Key Characteristics
- Window size k remains constant
- Add element from right, remove from left
- O(1) per window operation
- Time Complexity: O(n) for entire traversal
- Space Complexity: O(1) to O(k) depending on tracking needs

## When to Use This Pattern
- Finding max/min/average of k consecutive elements
- Subarray/substring problems with fixed length
- Computing rolling statistics
- Pattern matching with fixed-length patterns
- Any problem asking about "every k consecutive elements"

## Template Code

```python
def fixed_window(arr, k):
    """
    Template for fixed-size sliding window
    """
    if not arr or len(arr) < k:
        return []

    result = []
    window_sum = 0

    # Initialize first window
    for i in range(k):
        window_sum += arr[i]

    result.append(window_sum)

    # Slide the window
    for i in range(k, len(arr)):
        # Add new element (right side)
        window_sum += arr[i]
        # Remove old element (left side)
        window_sum -= arr[i - k]

        result.append(window_sum)

    return result
```

```java
class Solution {
    public int[] fixedWindow(int[] arr, int k) {
        if (arr == null || arr.length < k) {
            return new int[0];
        }

        int[] result = new int[arr.length - k + 1];
        int windowSum = 0;

        // Initialize first window
        for (int i = 0; i < k; i++) {
            windowSum += arr[i];
        }
        result[0] = windowSum;

        // Slide the window
        for (int i = k; i < arr.length; i++) {
            windowSum += arr[i];
            windowSum -= arr[i - k];
            result[i - k + 1] = windowSum;
        }

        return result;
    }
}
```

## Visual Representation

```
Array: [1, 3, 5, 2, 8, 1, 4], k=3

Window 1: [1, 3, 5], 2, 8, 1, 4  → sum = 9
Window 2:  1,[3, 5, 2], 8, 1, 4  → sum = 10 (add 2, remove 1)
Window 3:  1, 3,[5, 2, 8], 1, 4  → sum = 15 (add 8, remove 3)
Window 4:  1, 3, 5,[2, 8, 1], 4  → sum = 11 (add 1, remove 5)
Window 5:  1, 3, 5, 2,[8, 1, 4]  → sum = 13 (add 4, remove 2)

Result: [9, 10, 15, 11, 13]
```

## Problems from Spreadsheet

### 1. LC 346: Moving Average from Data Stream
**Difficulty:** Easy

**Problem:** Calculate moving average of last k values in a stream.

**Approach:**
- Maintain queue/deque of size k
- Add new value, remove oldest if size > k
- Calculate average from sum

**Time Complexity:** O(1) per operation
**Space Complexity:** O(k)

**Code:**
```python
from collections import deque

class MovingAverage:
    def __init__(self, size):
        self.size = size
        self.queue = deque()
        self.window_sum = 0

    def next(self, val):
        self.queue.append(val)
        self.window_sum += val

        # Remove oldest if exceeds size
        if len(self.queue) > self.size:
            removed = self.queue.popleft()
            self.window_sum -= removed

        return self.window_sum / len(self.queue)
```

---

### 2. LC 643: Maximum Average Subarray I
**Difficulty:** Easy

**Problem:** Find contiguous subarray of length k with maximum average.

**Approach:**
- Calculate sum of first k elements
- Slide window, update sum
- Track maximum sum
- Return max_sum / k

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def findMaxAverage(nums, k):
    # Calculate first window sum
    window_sum = sum(nums[:k])
    max_sum = window_sum

    # Slide window
    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i - k]
        max_sum = max(max_sum, window_sum)

    return max_sum / k
```

---

### 3. LC 2985: Calculate Compressed Mean
**Difficulty:** Easy

**Problem:** Calculate mean after window compression.

**Approach:**
- Apply fixed window operations
- Compress/aggregate data
- Compute statistics

**Time Complexity:** O(n)
**Space Complexity:** O(k)

---

### 4. LC 3254: Find the Power of K-Size Subarrays I
**Difficulty:** Medium

**Problem:** Determine power of each k-size subarray.

**Approach:**
- Fixed window of size k
- Check conditions for each window
- Track window properties efficiently

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 5. LC 3318: Find X-Sum of All K-Long Subarrays I
**Difficulty:** Medium

**Problem:** Compute special sum for each k-length subarray.

**Approach:**
- Maintain frequency map in window
- Update frequencies as window slides
- Calculate X-sum based on problem requirements

**Time Complexity:** O(n * k) worst case
**Space Complexity:** O(k)

---

## Additional Practice Problems

### 6. LC 1456: Maximum Number of Vowels
**Difficulty:** Medium

**Why It's Good Practice:**
- Fixed window with condition checking
- Practice with character sets
- Simple optimization problem

**Code:**
```python
def maxVowels(s, k):
    vowels = set('aeiou')

    # Count vowels in first window
    count = sum(1 for i in range(k) if s[i] in vowels)
    max_count = count

    # Slide window
    for i in range(k, len(s)):
        if s[i] in vowels:
            count += 1
        if s[i - k] in vowels:
            count -= 1
        max_count = max(max_count, count)

    return max_count
```

---

### 7. LC 1343: Number of Sub-arrays of Size K
**Difficulty:** Medium

**Why It's Good Practice:**
- Fixed window with threshold checking
- Practice with averages and conditions
- Good for interview preparation

**Code:**
```python
def numOfSubarrays(arr, k, threshold):
    target = k * threshold
    window_sum = sum(arr[:k])
    count = 1 if window_sum >= target else 0

    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        if window_sum >= target:
            count += 1

    return count
```

---

### 8. LC 1876: Substrings of Size Three
**Difficulty:** Easy

**Why It's Good Practice:**
- Small fixed window (k=3)
- Character uniqueness checking
- Simple but effective pattern application

**Code:**
```python
def countGoodSubstrings(s):
    if len(s) < 3:
        return 0

    count = 0

    for i in range(len(s) - 2):
        window = s[i:i+3]
        if len(set(window)) == 3:  # All unique
            count += 1

    return count
```

---

## Common Pitfalls

1. **Wrong window initialization** - Make sure first window is properly set up
2. **Off-by-one errors** - Loop should start at index k, not k-1
3. **Not removing old elements** - Must remove element at (i - k) when adding element at i
4. **Incorrect result array size** - Should be (n - k + 1)
5. **Edge cases** - Array smaller than k, k = 0, k = array length

## Tips and Tricks

1. **Window operations:**
   ```python
   # Adding to right: add arr[i]
   # Removing from left: remove arr[i - k]
   ```

2. **Result array size:**
   ```python
   # Number of windows = len(arr) - k + 1
   result = [0] * (len(arr) - k + 1)
   ```

3. **First window initialization:**
   ```python
   # Often faster to initialize separately
   window_sum = sum(arr[:k])
   ```

4. **Average vs Sum:**
   - Work with sums during iteration
   - Divide by k only when needed (often just once at end)

5. **Test cases:**
   - k = 1 (every element is a window)
   - k = len(arr) (entire array is one window)
   - All positive, all negative, mixed values

## Pattern Variations

### Maximum in Window
```python
def max_in_windows(arr, k):
    result = []
    for i in range(len(arr) - k + 1):
        result.append(max(arr[i:i+k]))
    return result

# Optimized with deque (Pattern 10: Monotonic Queue)
```

### Count Condition in Window
```python
def count_condition(arr, k, condition):
    count = sum(1 for i in range(k) if condition(arr[i]))
    result = [count]

    for i in range(k, len(arr)):
        if condition(arr[i]):
            count += 1
        if condition(arr[i - k]):
            count -= 1
        result.append(count)

    return result
```

### Product in Window
```python
def product_in_windows(arr, k):
    from functools import reduce
    import operator

    result = []
    window_product = reduce(operator.mul, arr[:k])
    result.append(window_product)

    for i in range(k, len(arr)):
        window_product = window_product * arr[i] // arr[i - k]
        result.append(window_product)

    return result
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Window Slide | O(n) | O(1) |
| With Sum/Average | O(n) | O(1) |
| With Frequency Map | O(n * k) | O(k) |
| With Max/Min (naive) | O(n * k) | O(1) |
| With Max/Min (deque) | O(n) | O(k) |

## Optimization Techniques

### 1. Precompute First Window
```python
# Instead of starting from scratch
window_sum = 0
for i in range(k):
    window_sum += arr[i]

# vs computing on each iteration
```

### 2. Early Termination
```python
if max_found == theoretical_max:
    return max_found  # Can't do better
```

### 3. Use Appropriate Data Structures
- Sum/Average: Simple variable
- Max/Min with updates: Deque (monotonic queue)
- Frequency: HashMap
- Unique elements: Set

## Common Extensions

### Comparing Adjacent Windows
```python
def compare_windows(arr, k):
    sum1 = sum(arr[:k])
    sum2 = sum(arr[k:2*k])

    for i in range(2*k, len(arr)):
        if sum1 > sum2:
            # Do something
            pass
        sum1 = sum1 - arr[i-2*k] + arr[i-k]
        sum2 = sum2 - arr[i-k] + arr[i]
```

### Multiple Window Sizes
```python
def multi_size_windows(arr):
    results = {}
    for k in [3, 5, 7]:
        results[k] = fixed_window(arr, k)
    return results
```

## Related Patterns
- Pattern 9: Variable Size Sliding Window (dynamic window size)
- Pattern 10: Monotonic Queue (for max/min in fixed window)
- Pattern 11: Character Frequency Matching (with fixed patterns)

---

**Next Pattern:** [Pattern 9: Variable Size](../Pattern-09-Variable-Size/README.md)
