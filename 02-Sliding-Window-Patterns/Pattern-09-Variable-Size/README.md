# Pattern 9: Variable Size Sliding Window

## Overview
The Variable Size Sliding Window pattern uses a dynamic window that expands and contracts based on specific conditions. Unlike fixed-size windows, the window size changes during traversal to satisfy certain constraints (like sum, product, or unique elements). This pattern is particularly powerful for optimization problems where you need to find the longest, shortest, or optimal subarray meeting certain criteria.

## Key Characteristics
- Window size changes dynamically based on conditions
- Typically uses two pointers (left/start and right/end)
- Expands window by moving right pointer
- Contracts window by moving left pointer when condition violated
- Time Complexity: O(n) - each element visited at most twice
- Space Complexity: O(1) to O(k) depending on tracking needs

## When to Use This Pattern
- Finding longest/shortest subarray with specific property
- Subarrays with sum/product meeting certain conditions
- "At most K" or "exactly K" distinct elements problems
- Maximum/minimum length subarrays satisfying constraints
- Problems asking for "continuous" or "contiguous" elements
- When you see keywords: "subarray", "substring", "at most", "longest", "shortest"

## Template Code

```python
def variable_window(arr, condition):
    """
    Template for variable-size sliding window
    """
    left = 0
    window_state = {}  # Could be sum, map, set, etc.
    result = 0  # Could be max_length, min_length, count, etc.

    for right in range(len(arr)):
        # Expand window: add arr[right]
        # Update window state

        # Contract window while condition is violated
        while left <= right and not condition_met(window_state):
            # Remove arr[left] from window
            # Update window state
            left += 1

        # Update result with current valid window
        result = max(result, right - left + 1)

    return result
```

```java
class Solution {
    public int variableWindow(int[] arr) {
        int left = 0;
        int result = 0;
        Map<Integer, Integer> windowState = new HashMap<>();

        for (int right = 0; right < arr.length; right++) {
            // Expand window: add arr[right]
            // Update window state

            // Contract window while condition is violated
            while (left <= right && !conditionMet(windowState)) {
                // Remove arr[left] from window
                // Update window state
                left++;
            }

            // Update result with current valid window
            result = Math.max(result, right - left + 1);
        }

        return result;
    }
}
```

## Visual Representation

```
Array: [1, 3, 2, 5, 1, 2], target_sum = 6

Step 1: [1], sum=1 < 6        → expand
Step 2: [1,3], sum=4 < 6      → expand
Step 3: [1,3,2], sum=6 = 6    → found! length=3
Step 4: [1,3,2,5], sum=11 > 6 → contract
Step 5:   [3,2,5], sum=10 > 6 → contract
Step 6:     [2,5], sum=7 > 6  → contract
Step 7:       [5], sum=5 < 6  → expand
Step 8:     [5,1], sum=6 = 6  → found! length=2
Step 9:   [5,1,2], sum=8 > 6  → contract
...

Finding subarray with sum exactly 6
```

## Problems from Spreadsheet

### 1. LC 3: Longest Substring Without Repeating Characters
**Difficulty:** Medium

**Problem:** Find the length of the longest substring without repeating characters.

**Approach:**
- Use a set or map to track characters in current window
- Expand window by adding characters from right
- When duplicate found, contract from left until no duplicates
- Track maximum window size

**Time Complexity:** O(n)
**Space Complexity:** O(min(n, m)) where m is character set size

**Code:**
```python
def lengthOfLongestSubstring(s):
    char_set = set()
    left = 0
    max_length = 0

    for right in range(len(s)):
        # Contract window while duplicate exists
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1

        # Add current character
        char_set.add(s[right])
        max_length = max(max_length, right - left + 1)

    return max_length
```

**Alternative with HashMap (to track indices):**
```python
def lengthOfLongestSubstring(s):
    char_index = {}
    left = 0
    max_length = 0

    for right in range(len(s)):
        if s[right] in char_index and char_index[s[right]] >= left:
            left = char_index[s[right]] + 1

        char_index[s[right]] = right
        max_length = max(max_length, right - left + 1)

    return max_length
```

---

### 2. LC 76: Minimum Window Substring
**Difficulty:** Hard

**Problem:** Find the minimum window in string s that contains all characters of string t.

**Approach:**
- Use two hashmaps: one for target counts, one for window counts
- Expand window until all characters matched
- Contract window while maintaining all characters
- Track minimum window

**Time Complexity:** O(n + m)
**Space Complexity:** O(m) where m is size of character set

**Code:**
```python
from collections import Counter, defaultdict

def minWindow(s, t):
    if not s or not t:
        return ""

    # Count characters in t
    target_count = Counter(t)
    required = len(target_count)

    # Window counts
    window_count = defaultdict(int)
    formed = 0  # Number of unique chars in window with desired frequency

    left = 0
    min_len = float('inf')
    min_left = 0

    for right in range(len(s)):
        # Add character from right
        char = s[right]
        window_count[char] += 1

        # Check if frequency matches
        if char in target_count and window_count[char] == target_count[char]:
            formed += 1

        # Contract window while valid
        while left <= right and formed == required:
            # Update result
            if right - left + 1 < min_len:
                min_len = right - left + 1
                min_left = left

            # Remove from left
            char = s[left]
            window_count[char] -= 1
            if char in target_count and window_count[char] < target_count[char]:
                formed -= 1
            left += 1

    return "" if min_len == float('inf') else s[min_left:min_left + min_len]
```

---

### 3. LC 209: Minimum Size Subarray Sum
**Difficulty:** Medium

**Problem:** Find the minimal length of a subarray whose sum is >= target.

**Approach:**
- Maintain window sum
- Expand window until sum >= target
- Contract window while sum >= target, track minimum length
- Continue until right pointer reaches end

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def minSubArrayLen(target, nums):
    left = 0
    window_sum = 0
    min_length = float('inf')

    for right in range(len(nums)):
        window_sum += nums[right]

        # Contract while sum >= target
        while window_sum >= target:
            min_length = min(min_length, right - left + 1)
            window_sum -= nums[left]
            left += 1

    return 0 if min_length == float('inf') else min_length
```

---

### 4. LC 219: Contains Duplicate II
**Difficulty:** Easy

**Problem:** Find if there are two duplicate values within distance k.

**Approach:**
- Use set to track elements in window of size k
- Slide window, maintaining at most k elements
- If duplicate found in window, return true

**Time Complexity:** O(n)
**Space Complexity:** O(k)

**Code:**
```python
def containsNearbyDuplicate(nums, k):
    window = set()

    for i in range(len(nums)):
        # Check if duplicate in current window
        if nums[i] in window:
            return True

        # Add to window
        window.add(nums[i])

        # Maintain window size <= k
        if len(window) > k:
            window.remove(nums[i - k])

    return False
```

---

### 5. LC 424: Longest Repeating Character Replacement
**Difficulty:** Medium

**Problem:** Find length of longest substring with same letter after replacing at most k characters.

**Approach:**
- Track frequency of each character in window
- Window is valid if: window_size - max_frequency <= k
- Expand and contract window accordingly

**Time Complexity:** O(n)
**Space Complexity:** O(26) = O(1) for English letters

**Code:**
```python
from collections import defaultdict

def characterReplacement(s, k):
    count = defaultdict(int)
    left = 0
    max_length = 0
    max_freq = 0

    for right in range(len(s)):
        count[s[right]] += 1
        max_freq = max(max_freq, count[s[right]])

        # Window is invalid if replacements needed > k
        window_size = right - left + 1
        if window_size - max_freq > k:
            count[s[left]] -= 1
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length
```

---

### 6. LC 713: Subarray Product Less Than K
**Difficulty:** Medium

**Problem:** Count number of contiguous subarrays where product < k.

**Approach:**
- Maintain product of current window
- When product >= k, contract window from left
- Each position contributes (right - left + 1) subarrays

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def numSubarrayProductLessThanK(nums, k):
    if k <= 1:
        return 0

    product = 1
    left = 0
    count = 0

    for right in range(len(nums)):
        product *= nums[right]

        # Contract while product >= k
        while product >= k:
            product //= nums[left]
            left += 1

        # Add all subarrays ending at right
        count += right - left + 1

    return count
```

---

### 7. LC 904: Fruit Into Baskets
**Difficulty:** Medium

**Problem:** Pick maximum fruits with at most 2 types (longest subarray with at most 2 distinct elements).

**Approach:**
- Track frequency of fruit types in window
- Expand window while <= 2 types
- Contract when > 2 types
- Track maximum window size

**Time Complexity:** O(n)
**Space Complexity:** O(1) - at most 3 types tracked

**Code:**
```python
from collections import defaultdict

def totalFruit(fruits):
    count = defaultdict(int)
    left = 0
    max_fruits = 0

    for right in range(len(fruits)):
        count[fruits[right]] += 1

        # Contract while more than 2 types
        while len(count) > 2:
            count[fruits[left]] -= 1
            if count[fruits[left]] == 0:
                del count[fruits[left]]
            left += 1

        max_fruits = max(max_fruits, right - left + 1)

    return max_fruits
```

---

### 8. LC 1004: Max Consecutive Ones III
**Difficulty:** Medium

**Problem:** Find longest subarray of 1s after flipping at most k zeros.

**Approach:**
- Track number of zeros in window
- Window valid if zeros <= k
- Contract window when zeros > k
- Track maximum window size

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def longestOnes(nums, k):
    left = 0
    zeros = 0
    max_length = 0

    for right in range(len(nums)):
        if nums[right] == 0:
            zeros += 1

        # Contract while too many zeros
        while zeros > k:
            if nums[left] == 0:
                zeros -= 1
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length
```

---

### 9. LC 1438: Longest Continuous Subarray With Absolute Diff <= Limit
**Difficulty:** Medium

**Problem:** Find longest subarray where absolute difference between any two elements <= limit.

**Approach:**
- Use two deques to track min and max in window
- Window valid if max - min <= limit
- Contract window when difference > limit

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
from collections import deque

def longestSubarray(nums, limit):
    max_deque = deque()  # Decreasing
    min_deque = deque()  # Increasing
    left = 0
    max_length = 0

    for right in range(len(nums)):
        # Maintain max deque (decreasing)
        while max_deque and nums[max_deque[-1]] < nums[right]:
            max_deque.pop()
        max_deque.append(right)

        # Maintain min deque (increasing)
        while min_deque and nums[min_deque[-1]] > nums[right]:
            min_deque.pop()
        min_deque.append(right)

        # Contract window if difference > limit
        while nums[max_deque[0]] - nums[min_deque[0]] > limit:
            left += 1
            if max_deque[0] < left:
                max_deque.popleft()
            if min_deque[0] < left:
                min_deque.popleft()

        max_length = max(max_length, right - left + 1)

    return max_length
```

---

### 10. LC 1493: Longest Subarray After Deleting One Element
**Difficulty:** Medium

**Problem:** Find longest subarray of 1s after deleting one element.

**Approach:**
- Similar to max consecutive ones
- Track zeros in window, allow at most 1 zero
- Must delete exactly one element (handle all 1s case)

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def longestSubarray(nums):
    left = 0
    zeros = 0
    max_length = 0

    for right in range(len(nums)):
        if nums[right] == 0:
            zeros += 1

        # Contract while more than 1 zero
        while zeros > 1:
            if nums[left] == 0:
                zeros -= 1
            left += 1

        # Subtract 1 because we must delete one element
        max_length = max(max_length, right - left)

    return max_length
```

---

### 11. LC 1658: Minimum Operations to Reduce X to Zero
**Difficulty:** Medium

**Problem:** Remove elements from either end to make sum equal to x in minimum operations.

**Approach:**
- Convert to: find longest subarray with sum = total_sum - x
- Use variable window to find longest such subarray
- Return n - max_length

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def minOperations(nums, x):
    target = sum(nums) - x

    # Edge case: need to remove all elements
    if target == 0:
        return len(nums)

    # Find longest subarray with sum = target
    left = 0
    window_sum = 0
    max_length = -1

    for right in range(len(nums)):
        window_sum += nums[right]

        while left <= right and window_sum > target:
            window_sum -= nums[left]
            left += 1

        if window_sum == target:
            max_length = max(max_length, right - left + 1)

    return -1 if max_length == -1 else len(nums) - max_length
```

---

### 12. LC 1838: Frequency of the Most Frequent Element
**Difficulty:** Medium

**Problem:** Find max frequency after incrementing at most k elements.

**Approach:**
- Sort array first
- Use window where all elements can be made equal to max element
- Cost = max_element × window_size - window_sum
- Contract when cost > k

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

**Code:**
```python
def maxFrequency(nums, k):
    nums.sort()
    left = 0
    window_sum = 0
    max_freq = 0

    for right in range(len(nums)):
        window_sum += nums[right]

        # Cost to make all elements equal to nums[right]
        # cost = nums[right] * window_size - window_sum
        while nums[right] * (right - left + 1) - window_sum > k:
            window_sum -= nums[left]
            left += 1

        max_freq = max(max_freq, right - left + 1)

    return max_freq
```

---

### 13. LC 2461: Maximum Sum of Distinct Subarrays With Length K
**Difficulty:** Medium

**Problem:** Find maximum sum of a subarray of length k with all distinct elements.

**Approach:**
- Hybrid: fixed size k + distinct elements constraint
- Use set to track distinct elements
- Use map to handle duplicates efficiently
- Track maximum sum when window has k distinct elements

**Time Complexity:** O(n)
**Space Complexity:** O(k)

**Code:**
```python
from collections import defaultdict

def maximumSubarraySum(nums, k):
    count = defaultdict(int)
    left = 0
    window_sum = 0
    max_sum = 0

    for right in range(len(nums)):
        window_sum += nums[right]
        count[nums[right]] += 1

        # Maintain window size = k
        if right - left + 1 > k:
            count[nums[left]] -= 1
            if count[nums[left]] == 0:
                del count[nums[left]]
            window_sum -= nums[left]
            left += 1

        # Check if all elements are distinct
        if right - left + 1 == k and len(count) == k:
            max_sum = max(max_sum, window_sum)

    return max_sum
```

---

### 14. LC 2516: Take K of Each Character From Left and Right
**Difficulty:** Medium

**Problem:** Find minimum minutes to take k of each character from either end.

**Approach:**
- Convert to: find longest middle subarray that leaves at least k of each char
- Count total of each character
- Use window to find longest valid middle section

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
from collections import Counter

def takeCharacters(s, k):
    total_count = Counter(s)

    # Check if possible
    if any(total_count[c] < k for c in 'abc'):
        return -1

    # Find longest window where remaining chars >= k
    left = 0
    window_count = Counter()
    max_window = 0

    for right in range(len(s)):
        window_count[s[right]] += 1

        # Contract if taking too much of any character
        while left <= right and any(
            total_count[c] - window_count[c] < k for c in 'abc'
        ):
            window_count[s[left]] -= 1
            left += 1

        max_window = max(max_window, right - left + 1)

    return len(s) - max_window
```

---

### 15. LC 2762: Continuous Subarrays
**Difficulty:** Medium

**Problem:** Count subarrays where difference between max and min <= 2.

**Approach:**
- Use deques to track min/max efficiently
- For each right position, find leftmost valid left
- Count all subarrays ending at right

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
from collections import deque

def continuousSubarrays(nums):
    max_deque = deque()
    min_deque = deque()
    left = 0
    count = 0

    for right in range(len(nums)):
        # Maintain max deque
        while max_deque and nums[max_deque[-1]] < nums[right]:
            max_deque.pop()
        max_deque.append(right)

        # Maintain min deque
        while min_deque and nums[min_deque[-1]] > nums[right]:
            min_deque.pop()
        min_deque.append(right)

        # Contract while difference > 2
        while nums[max_deque[0]] - nums[min_deque[0]] > 2:
            left += 1
            if max_deque[0] < left:
                max_deque.popleft()
            if min_deque[0] < left:
                min_deque.popleft()

        # All subarrays from left to right are valid
        count += right - left + 1

    return count
```

---

### 16. LC 2779: Maximum Beauty of an Array After Applying Operation
**Difficulty:** Medium

**Problem:** Find maximum frequency after operations.

**Approach:**
- Sort array
- Use sliding window where nums[right] - nums[left] <= 2*k
- All elements in such window can be made equal
- Track maximum window size

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

**Code:**
```python
def maximumBeauty(nums, k):
    nums.sort()
    left = 0
    max_beauty = 0

    for right in range(len(nums)):
        # Contract while difference > 2*k
        while nums[right] - nums[left] > 2 * k:
            left += 1

        max_beauty = max(max_beauty, right - left + 1)

    return max_beauty
```

---

### 17. LC 2981: Find Longest Special Substring That Occurs Thrice I
**Difficulty:** Medium

**Problem:** Find longest substring of same character that appears >= 3 times.

**Approach:**
- Track all special substrings (consecutive same chars)
- Use frequency map
- Find longest that appears at least 3 times

**Time Complexity:** O(n²)
**Space Complexity:** O(n²)

**Code:**
```python
from collections import defaultdict

def maximumLength(s):
    count = defaultdict(int)

    for i in range(len(s)):
        char = s[i]
        length = 0

        # Extend while same character
        for j in range(i, len(s)):
            if s[j] != char:
                break
            length += 1
            count[(char, length)] += 1

    max_len = -1
    for (char, length), freq in count.items():
        if freq >= 3:
            max_len = max(max_len, length)

    return max_len
```

---

### 18. LC 3026: Maximum Good Subarray Sum
**Difficulty:** Medium

**Problem:** Find maximum sum of subarray with specific properties.

**Approach:**
- Variable window with sum tracking
- Maintain window constraints
- Track maximum valid sum

**Time Complexity:** O(n)
**Space Complexity:** O(n)

---

### 19. LC 3346: Maximum Frequency of an Element After Performing Operations I
**Difficulty:** Medium

**Problem:** Similar to LC 1838 with modifications.

**Approach:**
- Sort array
- Use sliding window
- Calculate cost to make elements equal
- Contract when cost exceeds limit

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

### 20. LC 3347: Maximum Frequency of an Element After Performing Operations II
**Difficulty:** Medium

**Problem:** Extended version with more complex operations.

**Approach:**
- Similar approach to 3346
- Handle additional constraints
- Optimize window calculations

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

## Additional Practice Problems

### 21. LC 340: Longest Substring with At Most K Distinct Characters
**Difficulty:** Medium

**Why It's Good Practice:**
- Classic variable window with distinct elements
- Generalizes "at most 2 distinct" to "at most k distinct"
- Foundation for many similar problems

**Code:**
```python
from collections import defaultdict

def lengthOfLongestSubstringKDistinct(s, k):
    if k == 0:
        return 0

    count = defaultdict(int)
    left = 0
    max_length = 0

    for right in range(len(s)):
        count[s[right]] += 1

        # Contract while more than k distinct
        while len(count) > k:
            count[s[left]] -= 1
            if count[s[left]] == 0:
                del count[s[left]]
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length
```

---

### 22. LC 1695: Maximum Erasure Value
**Difficulty:** Medium

**Why It's Good Practice:**
- Combines sum calculation with distinct elements
- Good for understanding multiple constraints
- Practice with set-based tracking

**Code:**
```python
def maximumUniqueSubarray(nums):
    seen = set()
    left = 0
    current_sum = 0
    max_sum = 0

    for right in range(len(nums)):
        # Contract while duplicate exists
        while nums[right] in seen:
            seen.remove(nums[left])
            current_sum -= nums[left]
            left += 1

        # Add current element
        seen.add(nums[right])
        current_sum += nums[right]
        max_sum = max(max_sum, current_sum)

    return max_sum
```

---

### 23. LC 992: Subarrays with K Different Integers
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced variable window technique
- "Exactly K" = "At most K" - "At most K-1"
- Excellent for interview preparation

**Code:**
```python
def subarraysWithKDistinct(nums, k):
    def at_most_k(k):
        count = {}
        left = 0
        result = 0

        for right in range(len(nums)):
            count[nums[right]] = count.get(nums[right], 0) + 1

            while len(count) > k:
                count[nums[left]] -= 1
                if count[nums[left]] == 0:
                    del count[nums[left]]
                left += 1

            result += right - left + 1

        return result

    return at_most_k(k) - at_most_k(k - 1)
```

---

## Common Pitfalls

1. **Incorrect window contraction:**
   - Using `if` instead of `while` for contraction
   - Not properly updating state when removing elements

2. **Off-by-one in window size:**
   - Window size = `right - left + 1`, not `right - left`

3. **Not handling edge cases:**
   - Empty array, k=0, k > array length
   - All elements same, all elements distinct

4. **Inefficient state updates:**
   - Recalculating entire window instead of incremental updates

5. **Wrong initialization:**
   - Starting left at 1 instead of 0
   - Not initializing result properly (0 vs -1 vs infinity)

6. **Premature result update:**
   - Updating result before ensuring window is valid

## Tips and Tricks

1. **Window expansion and contraction:**
   ```python
   # Always expand first (in the for loop)
   for right in range(len(arr)):
       # Add arr[right] to window

       # Then contract if needed
       while condition_violated:
           # Remove arr[left] from window
           left += 1
   ```

2. **Counting subarrays:**
   - For each valid window ending at `right`, there are `right - left + 1` subarrays

3. **"At most K" pattern:**
   ```python
   while len(distinct) > k:  # More than k, contract
       # Remove from left
   ```

4. **"At least K" pattern:**
   ```python
   while condition_met and can_contract:  # Has k, try to minimize
       # Remove from left
   ```

5. **HashMap cleanup:**
   ```python
   count[element] -= 1
   if count[element] == 0:
       del count[element]  # Important for distinct counting
   ```

6. **Maximum vs Minimum:**
   - Maximum length: Update after ensuring window is valid
   - Minimum length: Update before contracting, during valid state

## Pattern Variations

### 1. At Most K Pattern
```python
def at_most_k_distinct(arr, k):
    count = {}
    left = 0
    max_length = 0

    for right in range(len(arr)):
        count[arr[right]] = count.get(arr[right], 0) + 1

        while len(count) > k:
            count[arr[left]] -= 1
            if count[arr[left]] == 0:
                del count[arr[left]]
            left += 1

        max_length = max(max_length, right - left + 1)

    return max_length
```

### 2. Exact Sum Pattern
```python
def subarray_sum_equals_k(arr, k):
    """Using prefix sum + hashmap (not pure sliding window)"""
    prefix_sum = {0: 1}
    current_sum = 0
    count = 0

    for num in arr:
        current_sum += num
        if current_sum - k in prefix_sum:
            count += prefix_sum[current_sum - k]
        prefix_sum[current_sum] = prefix_sum.get(current_sum, 0) + 1

    return count
```

### 3. Maximum Sum Pattern
```python
def max_sum_at_most_k_elements(arr, k):
    left = 0
    window_sum = 0
    max_sum = 0

    for right in range(len(arr)):
        window_sum += arr[right]

        # Maintain window size <= k
        while right - left + 1 > k:
            window_sum -= arr[left]
            left += 1

        max_sum = max(max_sum, window_sum)

    return max_sum
```

### 4. Minimum Length Pattern
```python
def min_window_with_sum(arr, target):
    left = 0
    window_sum = 0
    min_length = float('inf')

    for right in range(len(arr)):
        window_sum += arr[right]

        # Contract while condition met
        while window_sum >= target:
            min_length = min(min_length, right - left + 1)
            window_sum -= arr[left]
            left += 1

    return 0 if min_length == float('inf') else min_length
```

## Complexity Analysis Summary

| Problem Type | Time | Space | Notes |
|--------------|------|-------|-------|
| Basic Variable Window | O(n) | O(1) | Each element visited at most twice |
| With HashMap/Set | O(n) | O(k) | k = unique elements in window |
| With Sorting | O(n log n) | O(1) | Sorting dominates |
| With Deque (min/max) | O(n) | O(n) | Monotonic deque |
| Count Subarrays | O(n) | O(k) | Same as basic but counting |

## Optimization Techniques

### 1. HashMap vs Set
```python
# Use set when you only need to track presence
seen = set()

# Use map when you need frequencies
count = {}
```

### 2. Early Termination
```python
# If you've found the maximum possible
if current_length == len(arr):
    return current_length
```

### 3. Integer Optimization
```python
# For sum problems with positive integers
# If sum > target and all positive, no need to continue
if window_sum > target and all(x > 0 for x in arr):
    break
```

## Common Interview Variations

### Asked to return indices:
```python
# Track start index when updating result
if right - left + 1 > max_length:
    max_length = right - left + 1
    start_idx = left
```

### Asked to return the subarray itself:
```python
# Store indices and return slice
return arr[best_left:best_right + 1]
```

### Multiple constraints:
```python
# Combine conditions in while loop
while (condition1_violated or condition2_violated):
    # Contract
```

## Related Patterns
- Pattern 8: Fixed Size Sliding Window (when size is known)
- Pattern 10: Monotonic Queue (for efficient min/max in window)
- Pattern 11: Character Frequency Matching (specific string matching)
- Pattern 1: Two Pointers (similar pointer movement concept)

---

**Previous Pattern:** [Pattern 8: Fixed Size](../Pattern-08-Fixed-Size/README.md)
**Next Pattern:** [Pattern 10: Monotonic Queue](../Pattern-10-Monotonic-Queue/README.md)
