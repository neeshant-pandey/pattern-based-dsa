# Pattern 62: Finding First and Last Occurrence

## Overview
This pattern focuses on finding the boundaries of a target value in a sorted array - specifically, finding the first (leftmost) and last (rightmost) occurrences. Unlike standard binary search that returns any occurrence, this pattern requires precise boundary detection using modified binary search logic. This is fundamental for range queries and counting occurrences in sorted data.

## Key Characteristics
- Array contains duplicates
- Need to find exact boundaries (first/last position)
- Use exclusive boundary technique for clarity
- Two separate binary searches (one for left, one for right)
- Time Complexity: O(log n) for each boundary
- Space Complexity: O(1)

## When to Use This Pattern
- Finding first and last position of element
- Counting occurrences in sorted array
- Finding range of elements
- Problems asking for "first occurrence" or "last occurrence"
- Range queries in sorted data
- Finding boundaries of a condition

## Template Code

```python
def find_first_occurrence(arr, target):
    """
    Find the leftmost (first) occurrence of target
    Returns index or -1 if not found
    """
    left, right = 0, len(arr)  # BOUNDARY: right is exclusive

    while left < right:  # BOUNDARY: < because right is exclusive
        mid = left + (right - left) // 2

        if arr[mid] < target:
            left = mid + 1  # BOUNDARY: target is on right, exclude mid
        else:
            # arr[mid] >= target
            # Even if arr[mid] == target, keep searching left for first occurrence
            right = mid  # BOUNDARY: don't exclude mid, might be first occurrence

    # After loop: left == right
    # Check if we found the target
    if left < len(arr) and arr[left] == target:
        return left
    return -1

def find_last_occurrence(arr, target):
    """
    Find the rightmost (last) occurrence of target
    Returns index or -1 if not found
    """
    left, right = 0, len(arr)  # BOUNDARY: right is exclusive

    while left < right:
        mid = left + (right - left) // 2

        if arr[mid] <= target:
            # Even if arr[mid] == target, keep searching right for last occurrence
            left = mid + 1  # BOUNDARY: last occurrence is at mid or after
        else:
            # arr[mid] > target
            right = mid  # BOUNDARY: target is on left

    # After loop: left == right
    # left points to one position after last occurrence
    if left > 0 and arr[left - 1] == target:
        return left - 1
    return -1

def find_first_and_last(arr, target):
    """
    Find both first and last occurrence
    Returns [first, last] or [-1, -1]
    """
    # Find first occurrence
    first = find_first_occurrence(arr, target)
    if first == -1:
        return [-1, -1]

    # Find last occurrence
    last = find_last_occurrence(arr, target)

    return [first, last]

def count_occurrences(arr, target):
    """
    Count occurrences of target in sorted array
    """
    first = find_first_occurrence(arr, target)
    if first == -1:
        return 0

    last = find_last_occurrence(arr, target)
    return last - first + 1
```

```java
class Solution {
    public int findFirstOccurrence(int[] arr, int target) {
        int left = 0;
        int right = arr.length;  // Exclusive

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (arr[mid] < target) {
                left = mid + 1;
            } else {
                right = mid;  // Keep searching left
            }
        }

        if (left < arr.length && arr[left] == target) {
            return left;
        }
        return -1;
    }

    public int findLastOccurrence(int[] arr, int target) {
        int left = 0;
        int right = arr.length;

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (arr[mid] <= target) {
                left = mid + 1;  // Keep searching right
            } else {
                right = mid;
            }
        }

        if (left > 0 && arr[left - 1] == target) {
            return left - 1;
        }
        return -1;
    }

    public int[] searchRange(int[] arr, int target) {
        int first = findFirstOccurrence(arr, target);
        if (first == -1) {
            return new int[]{-1, -1};
        }

        int last = findLastOccurrence(arr, target);
        return new int[]{first, last};
    }
}
```

## Visual Representation

```
Array: [5, 7, 7, 8, 8, 8, 8, 10], Target: 8

Finding First Occurrence:
Step 1: left=0, right=8, mid=4
        [5, 7, 7, 8, 8, 8, 8, 10]
         L           M           R
        arr[4]=8 >= target, right=4

Step 2: left=0, right=4, mid=2
        [5, 7, 7, 8, 8, 8, 8, 10]
         L     M     R
        arr[2]=7 < target, left=3

Step 3: left=3, right=4, mid=3
        [5, 7, 7, 8, 8, 8, 8, 10]
                  L/M R
        arr[3]=8 >= target, right=3

Step 4: left=3, right=3 → exit
        First occurrence at index 3

Finding Last Occurrence:
Step 1: left=0, right=8, mid=4
        [5, 7, 7, 8, 8, 8, 8, 10]
         L           M           R
        arr[4]=8 <= target, left=5

Step 2: left=5, right=8, mid=6
        [5, 7, 7, 8, 8, 8, 8, 10]
                        L  M     R
        arr[6]=8 <= target, left=7

Step 3: left=7, right=8, mid=7
        [5, 7, 7, 8, 8, 8, 8, 10]
                           L/M  R
        arr[7]=10 > target, right=7

Step 4: left=7, right=7 → exit
        Last occurrence at index 6 (left-1)

Result: [3, 6]
```

## Problems from Spreadsheet

### 1. LC 34: Find First and Last Position of Element in Sorted Array
**Difficulty:** Medium

**Problem:** Find starting and ending position of target value in sorted array.

**Approach:**
- Use two binary searches
- First search finds leftmost occurrence
- Second search finds rightmost occurrence
- Handle case when target doesn't exist

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def searchRange(nums, target):
    def find_first():
        left, right = 0, len(nums)
        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] < target:
                left = mid + 1
            else:
                right = mid
        return left

    def find_last():
        left, right = 0, len(nums)
        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] <= target:
                left = mid + 1
            else:
                right = mid
        return left - 1

    if not nums:
        return [-1, -1]

    first = find_first()
    if first >= len(nums) or nums[first] != target:
        return [-1, -1]

    last = find_last()
    return [first, last]
```

**Alternative Solution (Single Template):**
```python
def searchRange(nums, target):
    def binary_search(find_first):
        left, right = 0, len(nums)

        while left < right:
            mid = left + (right - left) // 2

            if nums[mid] > target or (find_first and nums[mid] == target):
                right = mid
            else:
                left = mid + 1

        return left

    if not nums:
        return [-1, -1]

    first = binary_search(True)
    if first >= len(nums) or nums[first] != target:
        return [-1, -1]

    last = binary_search(False) - 1
    return [first, last]
```

---

### 2. LC 658: Find K Closest Elements
**Difficulty:** Medium

**Problem:** Find k closest integers to x in sorted array.

**Approach:**
- Binary search to find the starting position of k-element window
- Window should contain k closest elements
- Compare distances: arr[mid] vs arr[mid+k]
- If arr[mid] is farther from x than arr[mid+k], move left pointer

**Time Complexity:** O(log(n-k) + k)
**Space Complexity:** O(1) excluding output

**Code:**
```python
def findClosestElements(arr, k, x):
    # Binary search for the start of k-element window
    left, right = 0, len(arr) - k

    while left < right:
        mid = left + (right - left) // 2

        # Compare distances from x
        # If arr[mid] is farther than arr[mid+k], move window right
        if x - arr[mid] > arr[mid + k] - x:
            left = mid + 1
        else:
            right = mid

    return arr[left:left + k]
```

**Alternative Approach (Two Pointers after Binary Search):**
```python
def findClosestElements(arr, k, x):
    # Binary search to find position closest to x
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] < x:
            left = mid + 1
        else:
            right = mid

    # Now expand window using two pointers
    # left points to first element >= x
    right = left
    left -= 1

    result = []
    while len(result) < k:
        if left < 0:
            result.append(arr[right])
            right += 1
        elif right >= len(arr):
            result.insert(0, arr[left])
            left -= 1
        elif x - arr[left] <= arr[right] - x:
            result.insert(0, arr[left])
            left -= 1
        else:
            result.append(arr[right])
            right += 1

    return result
```

---

## Additional Practice Problems

### 3. LC 278: First Bad Version (Finding First Occurrence)
**Difficulty:** Easy

**Why It's Good Practice:**
- Perfect example of finding first occurrence
- API-based problem
- Fundamental boundary finding

**Code:**
```python
def firstBadVersion(n):
    left, right = 1, n + 1  # Exclusive right

    while left < right:
        mid = left + (right - left) // 2

        if isBadVersion(mid):
            right = mid  # First bad is at or before mid
        else:
            left = mid + 1  # First bad is after mid

    return left
```

---

### 4. LC 744: Find Smallest Letter Greater Than Target
**Difficulty:** Easy

**Why It's Good Practice:**
- Finding first element satisfying condition
- Wrapping around array
- Good for understanding boundary logic

**Code:**
```python
def nextGreatestLetter(letters, target):
    left, right = 0, len(letters)

    while left < right:
        mid = left + (right - left) // 2

        if letters[mid] <= target:
            left = mid + 1
        else:
            right = mid

    # Wrap around if needed
    return letters[left % len(letters)]
```

---

### 5. LC 1283: Find First and Last Position (Count Occurrences)
**Difficulty:** Easy

**Why It's Good Practice:**
- Counting using first/last occurrence
- Practical application of pattern
- Interview favorite

**Code:**
```python
def count_elements(arr, target):
    def find_first():
        left, right = 0, len(arr)
        while left < right:
            mid = left + (right - left) // 2
            if arr[mid] < target:
                left = mid + 1
            else:
                right = mid
        return left

    def find_last():
        left, right = 0, len(arr)
        while left < right:
            mid = left + (right - left) // 2
            if arr[mid] <= target:
                left = mid + 1
            else:
                right = mid
        return left - 1

    first = find_first()
    if first >= len(arr) or arr[first] != target:
        return 0

    last = find_last()
    return last - first + 1
```

---

### 6. LC 1150: Check If a Number Is Majority Element
**Difficulty:** Easy

**Why It's Good Practice:**
- Uses first/last occurrence
- Combines boundary finding with validation
- Good for interviews

**Code:**
```python
def isMajorityElement(nums, target):
    def find_first():
        left, right = 0, len(nums)
        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] < target:
                left = mid + 1
            else:
                right = mid
        return left

    def find_last():
        left, right = 0, len(nums)
        while left < right:
            mid = left + (right - left) // 2
            if nums[mid] <= target:
                left = mid + 1
            else:
                right = mid
        return left - 1

    first = find_first()
    if first >= len(nums) or nums[first] != target:
        return False

    last = find_last()
    count = last - first + 1

    return count > len(nums) // 2
```

---

## Common Pitfalls

### 1. Confusing First and Last Logic
**Problem:** Using wrong comparison for finding last occurrence
```python
# WRONG: This finds first, not last
def find_last_wrong(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] < target:  # Should be <=
            left = mid + 1
        else:
            right = mid
    return left

# CORRECT: Use <= to keep searching right
def find_last_correct(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] <= target:  # Includes equal case
            left = mid + 1
        else:
            right = mid
    return left - 1  # Adjust for last occurrence
```

### 2. Off-by-One in Return Value
**Problem:** Returning wrong index for last occurrence
```python
# WRONG: Returns position after last occurrence
def find_last_wrong(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] <= target:
            left = mid + 1
        else:
            right = mid
    return left  # WRONG: Should be left - 1

# CORRECT:
def find_last_correct(arr, target):
    # ... same loop ...
    return left - 1  # Adjust back one position
```

### 3. Not Validating Result
**Problem:** Not checking if target actually exists
```python
# WRONG: Assumes target exists
def search_range_wrong(arr, target):
    first = find_first(arr, target)
    last = find_last(arr, target)
    return [first, last]  # Might return wrong indices

# CORRECT: Validate target exists
def search_range_correct(arr, target):
    first = find_first(arr, target)
    if first >= len(arr) or arr[first] != target:
        return [-1, -1]
    last = find_last(arr, target)
    return [first, last]
```

### 4. Inconsistent Boundary Types
**Problem:** Mixing inclusive/exclusive boundaries
```python
# WRONG: Inconsistent boundary handling
def find_first_wrong(arr, target):
    left, right = 0, len(arr) - 1  # Inclusive right
    while left < right:  # But treating as exclusive
        mid = left + (right - left) // 2
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left

# CORRECT: Consistent exclusive right boundary
def find_first_correct(arr, target):
    left, right = 0, len(arr)  # Exclusive right
    while left < right:  # Consistent
        mid = left + (right - left) // 2
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left
```

### 5. Wrong Condition in K Closest Elements
**Problem:** Incorrect distance comparison
```python
# WRONG: Wrong comparison or missing absolute value
if arr[mid] - x > arr[mid + k] - x:  # Wrong

# CORRECT: Compare absolute distances
if x - arr[mid] > arr[mid + k] - x:  # Assumes arr[mid] <= x <= arr[mid+k]
```

## Tips and Tricks

### 1. Remembering First vs Last Logic

**Mental Model for First Occurrence:**
```python
# When arr[mid] == target, we still search LEFT
# because there might be earlier occurrences
if arr[mid] < target:
    left = mid + 1
else:  # arr[mid] >= target (includes equal)
    right = mid  # Keep mid, might be first
```

**Mental Model for Last Occurrence:**
```python
# When arr[mid] == target, we still search RIGHT
# because there might be later occurrences
if arr[mid] <= target:  # Includes equal
    left = mid + 1  # Last is at mid or after
else:  # arr[mid] > target
    right = mid
return left - 1  # Adjust back
```

### 2. Boundary Choice Guide

**Use Exclusive Right Boundary [left, right):**
```python
left, right = 0, len(arr)  # right is exclusive
while left < right:  # < not <=
    # ...
    right = mid  # Can safely set right = mid
```

**Advantages:**
- No need for right = mid - 1
- Works naturally with Python's range conventions
- Easier to reason about for first/last occurrence

### 3. Validation Pattern

**Always validate after finding position:**
```python
pos = find_first(arr, target)

# Check bounds and value
if pos < len(arr) and arr[pos] == target:
    # Found
else:
    # Not found
```

### 4. Counting Occurrences Formula

```python
count = last_occurrence - first_occurrence + 1

# But check if target exists first!
if first == -1:
    count = 0
```

### 5. Quick Reference Table

| Goal | Comparison | Update | Return |
|------|-----------|--------|--------|
| First occurrence | `arr[mid] < target` | `left = mid + 1` else `right = mid` | `left` |
| Last occurrence | `arr[mid] <= target` | `left = mid + 1` else `right = mid` | `left - 1` |
| First >= target | `arr[mid] < target` | `left = mid + 1` else `right = mid` | `left` |
| Last <= target | `arr[mid] <= target` | `left = mid + 1` else `right = mid` | `left - 1` |

### 6. Common Variations

**Find First Element >= Target:**
```python
def lower_bound(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left
```

**Find First Element > Target:**
```python
def upper_bound(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] <= target:  # Only difference: <=
            left = mid + 1
        else:
            right = mid
    return left
```

### 7. Debugging Checklist

- [ ] Is right boundary exclusive (len(arr)) or inclusive (len(arr) - 1)?
- [ ] Does loop condition match boundary type (< or <=)?
- [ ] Are comparisons correct for first vs last?
- [ ] Is return value adjusted for last occurrence (left - 1)?
- [ ] Is result validated (bounds check and value check)?
- [ ] Are edge cases handled (empty array, target not present)?

## Problem Pattern Recognition

**First Occurrence Indicators:**
- "Find first position"
- "Find leftmost"
- "Find starting position"
- "First element that satisfies"
- "Lower bound"

**Last Occurrence Indicators:**
- "Find last position"
- "Find rightmost"
- "Find ending position"
- "Last element that satisfies"
- "Upper bound"

**Both Needed:**
- "Find range"
- "Count occurrences"
- "Find first and last"

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Find First Occurrence | O(log n) | O(1) |
| Find Last Occurrence | O(log n) | O(1) |
| Find Both (Range) | O(log n) | O(1) |
| Count Occurrences | O(log n) | O(1) |
| K Closest Elements | O(log n + k) | O(1) |

## Edge Cases to Test

```python
# Empty array
arr = []

# Single element - found
arr = [5], target = 5

# Single element - not found
arr = [5], target = 3

# All elements same
arr = [5, 5, 5, 5], target = 5

# Target at boundaries
arr = [1, 2, 3, 4], target = 1  # First
arr = [1, 2, 3, 4], target = 4  # Last

# Target not present
arr = [1, 2, 4, 5], target = 3  # Between
arr = [1, 2, 3, 4], target = 0  # Before
arr = [1, 2, 3, 4], target = 5  # After

# Multiple occurrences
arr = [1, 2, 2, 2, 3], target = 2
```

## Related Patterns
- Pattern 59: Binary Search on Sorted Array (foundation)
- Pattern 61: Binary Search on Answer/Condition Space
- Pattern 63: Median/Kth Element (uses similar boundaries)

## Standard Library Functions

**Python bisect module:**
```python
import bisect

# Lower bound (first >= target)
idx = bisect.bisect_left(arr, target)

# Upper bound (first > target)
idx = bisect.bisect_right(arr, target)

# Count occurrences
count = bisect.bisect_right(arr, target) - bisect.bisect_left(arr, target)
```

**C++ STL:**
```cpp
// Lower bound
auto it = std::lower_bound(arr.begin(), arr.end(), target);

// Upper bound
auto it = std::upper_bound(arr.begin(), arr.end(), target);
```

---

**Next Pattern:** [Pattern 63: Median/Kth Element Across Arrays](../Pattern-63-Median-Kth-Across-Arrays/README.md)
