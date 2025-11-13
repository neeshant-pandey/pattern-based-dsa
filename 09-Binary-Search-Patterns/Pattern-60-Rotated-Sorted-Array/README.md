# Pattern 60: Binary Search on Rotated Sorted Array

## Overview
This pattern handles arrays that were originally sorted but have been rotated at some pivot point. Despite the rotation, we can still use binary search by identifying which half of the array is properly sorted and making decisions based on that. This pattern is crucial for handling disrupted sorted sequences.

## Key Characteristics
- Array is sorted then rotated at unknown pivot
- At least one half of the array (left or right of mid) is always sorted
- Can determine which half is sorted by comparing boundaries
- Modified binary search maintains O(log n) complexity
- May have duplicates (affects worst case)

## When to Use This Pattern
- Array explicitly described as "rotated sorted array"
- Finding elements in rotated arrays
- Finding minimum/maximum in rotated arrays
- Finding rotation pivot point
- Mountain arrays (increase then decrease)
- Any problem with partial sorting

## Template Code

```python
def search_rotated(arr, target):
    """
    Template for searching in rotated sorted array (no duplicates)
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid

        # BOUNDARY: Determine which half is sorted
        if arr[left] <= arr[mid]:  # Left half is sorted
            # Check if target is in sorted left half
            if arr[left] <= target < arr[mid]:
                right = mid - 1  # Target in left half
            else:
                left = mid + 1   # Target in right half
        else:  # Right half is sorted
            # Check if target is in sorted right half
            if arr[mid] < target <= arr[right]:
                left = mid + 1   # Target in right half
            else:
                right = mid - 1  # Target in left half

    return -1

def find_minimum_rotated(arr):
    """
    Find minimum element in rotated sorted array
    """
    left, right = 0, len(arr) - 1

    while left < right:
        mid = left + (right - left) // 2

        # BOUNDARY: If mid > right, minimum is in right half
        if arr[mid] > arr[right]:
            left = mid + 1  # Minimum is on right
        else:
            right = mid     # Minimum is on left or at mid

    return arr[left]

def search_rotated_with_duplicates(arr, target):
    """
    Search in rotated sorted array with duplicates
    Worst case: O(n) when all elements are same
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return True

        # BOUNDARY: Handle duplicates
        if arr[left] == arr[mid] == arr[right]:
            # Can't determine which side is sorted, reduce search space
            left += 1
            right -= 1
        elif arr[left] <= arr[mid]:  # Left half sorted
            if arr[left] <= target < arr[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:  # Right half sorted
            if arr[mid] < target <= arr[right]:
                left = mid + 1
            else:
                right = mid - 1

    return False
```

```java
class Solution {
    public int searchRotated(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (arr[mid] == target) {
                return mid;
            }

            // Determine which half is sorted
            if (arr[left] <= arr[mid]) {  // Left half sorted
                if (arr[left] <= target && target < arr[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else {  // Right half sorted
                if (arr[mid] < target && target <= arr[right]) {
                    left = mid + 1;
                } else {
                    right = mid - 1;
                }
            }
        }

        return -1;
    }

    public int findMin(int[] arr) {
        int left = 0;
        int right = arr.length - 1;

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (arr[mid] > arr[right]) {
                left = mid + 1;  // Min is on right
            } else {
                right = mid;     // Min is on left or at mid
            }
        }

        return arr[left];
    }
}
```

## Visual Representation

```
Original: [1, 2, 3, 4, 5, 6, 7]
Rotated:  [4, 5, 6, 7, 1, 2, 3]  (rotated at index 4)

Searching for target = 2:

Step 1: left=0, right=6, mid=3
        [4, 5, 6, 7, 1, 2, 3]
         L        M        R
        arr[mid] = 7, arr[left] = 4 <= arr[mid]
        Left half [4,5,6,7] is sorted
        Target 2 not in [4,7], search right half
        left = 4

Step 2: left=4, right=6, mid=5
        [4, 5, 6, 7, 1, 2, 3]
                     L  M  R
        arr[mid] = 2 == target ✓

Finding Minimum:

        [4, 5, 6, 7, 1, 2, 3]
         L        M        R
        arr[mid]=7 > arr[right]=3
        Min is in right half, left = mid + 1

        [4, 5, 6, 7, 1, 2, 3]
                     L  M  R
        arr[mid]=2 < arr[right]=3
        Min is in left or at mid, right = mid

        [4, 5, 6, 7, 1, 2, 3]
                     L/M
                       R
        left == right, return arr[1] = 1
```

## Problems from Spreadsheet

### 1. LC 33: Search in Rotated Sorted Array
**Difficulty:** Medium

**Problem:** Search for target in rotated sorted array (no duplicates).

**Approach:**
- Identify which half is properly sorted
- Check if target is in sorted half using range comparison
- Adjust boundaries accordingly
- One half is always properly sorted

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def search(nums, target):
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        # Determine which half is sorted
        if nums[left] <= nums[mid]:  # Left half sorted
            if nums[left] <= target < nums[mid]:
                right = mid - 1  # Target in sorted left half
            else:
                left = mid + 1   # Target in right half
        else:  # Right half sorted
            if nums[mid] < target <= nums[right]:
                left = mid + 1   # Target in sorted right half
            else:
                right = mid - 1  # Target in left half

    return -1
```

---

### 2. LC 81: Search in Rotated Sorted Array II
**Difficulty:** Medium

**Problem:** Search in rotated sorted array with duplicates.

**Approach:**
- Similar to LC 33 but handle duplicates
- When arr[left] == arr[mid] == arr[right], can't determine which half is sorted
- Shrink search space by incrementing left and decrementing right
- Worst case becomes O(n) when many duplicates

**Time Complexity:** O(log n) average, O(n) worst case
**Space Complexity:** O(1)

**Code:**
```python
def search(nums, target):
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return True

        # Handle duplicates at boundaries
        if nums[left] == nums[mid] == nums[right]:
            left += 1
            right -= 1
        elif nums[left] <= nums[mid]:  # Left half sorted
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:  # Right half sorted
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1

    return False
```

---

### 3. LC 153: Find Minimum in Rotated Sorted Array
**Difficulty:** Medium

**Problem:** Find minimum element in rotated sorted array (no duplicates).

**Approach:**
- Minimum is at rotation point
- Compare mid with right boundary
- If arr[mid] > arr[right], min is on right side
- If arr[mid] < arr[right], min is on left side or at mid
- Converge to minimum

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def findMin(nums):
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            # Minimum is in right half
            left = mid + 1
        else:
            # Minimum is in left half or at mid
            right = mid

    return nums[left]
```

---

### 4. LC 162: Find Peak Element
**Difficulty:** Medium

**Problem:** Find a peak element where nums[i] > nums[i-1] and nums[i] > nums[i+1].

**Approach:**
- Binary search toward increasing slope
- If arr[mid] < arr[mid+1], peak is on right
- Otherwise, peak is on left or at mid
- Always converges to a peak

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def findPeakElement(nums):
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] < nums[mid + 1]:
            # Ascending, peak is on right
            left = mid + 1
        else:
            # Descending, peak is on left or at mid
            right = mid

    return left
```

---

### 5. LC 852: Peak Index in a Mountain Array
**Difficulty:** Medium

**Problem:** Find peak index in mountain array (increases then decreases).

**Approach:**
- Similar to finding peak element
- Array is guaranteed to be mountain (single peak)
- Compare mid with mid+1 to determine direction
- Move toward increasing side

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def peakIndexInMountainArray(arr):
    left, right = 0, len(arr) - 1

    while left < right:
        mid = left + (right - left) // 2

        if arr[mid] < arr[mid + 1]:
            # Still ascending, peak is on right
            left = mid + 1
        else:
            # Descending, peak is on left or at mid
            right = mid

    return left
```

---

### 6. LC 1095: Find in Mountain Array
**Difficulty:** Hard

**Problem:** Find target in mountain array using limited API calls.

**Approach:**
- First, find peak using binary search
- Then search in ascending part (left of peak)
- If not found, search in descending part (right of peak)
- Modify binary search for descending array

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def findInMountainArray(target, mountain_arr):
    n = mountain_arr.length()

    # Find peak
    left, right = 0, n - 1
    while left < right:
        mid = left + (right - left) // 2
        if mountain_arr.get(mid) < mountain_arr.get(mid + 1):
            left = mid + 1
        else:
            right = mid
    peak = left

    # Search in ascending part
    left, right = 0, peak
    while left <= right:
        mid = left + (right - left) // 2
        val = mountain_arr.get(mid)
        if val == target:
            return mid
        elif val < target:
            left = mid + 1
        else:
            right = mid - 1

    # Search in descending part
    left, right = peak + 1, n - 1
    while left <= right:
        mid = left + (right - left) // 2
        val = mountain_arr.get(mid)
        if val == target:
            return mid
        elif val < target:
            right = mid - 1  # Reversed because descending
        else:
            left = mid + 1

    return -1
```

---

## Additional Practice Problems

### 7. LC 154: Find Minimum in Rotated Sorted Array II
**Difficulty:** Hard

**Why It's Good Practice:**
- Handles duplicates in minimum finding
- Combines rotation detection with duplicate handling
- Worst case analysis practice

**Code:**
```python
def findMin(nums):
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] > nums[right]:
            # Min is on right
            left = mid + 1
        elif nums[mid] < nums[right]:
            # Min is on left or at mid
            right = mid
        else:
            # nums[mid] == nums[right], can't determine
            # Safely reduce right since we have duplicate at mid
            right -= 1

    return nums[left]
```

---

### 8. LC 1901: Find a Peak Element II
**Difficulty:** Medium

**Why It's Good Practice:**
- Extends peak finding to 2D
- Combines multiple binary search concepts
- Good for understanding dimension reduction

**Code:**
```python
def findPeakGrid(mat):
    m, n = len(mat), len(mat[0])
    left, right = 0, n - 1

    while left <= right:
        mid_col = left + (right - left) // 2

        # Find max element in this column
        max_row = 0
        for row in range(m):
            if mat[row][mid_col] > mat[max_row][mid_col]:
                max_row = row

        # Check neighbors
        left_val = mat[max_row][mid_col - 1] if mid_col > 0 else -1
        right_val = mat[max_row][mid_col + 1] if mid_col < n - 1 else -1

        if mat[max_row][mid_col] > left_val and mat[max_row][mid_col] > right_val:
            return [max_row, mid_col]
        elif left_val > mat[max_row][mid_col]:
            right = mid_col - 1
        else:
            left = mid_col + 1

    return [-1, -1]
```

---

### 9. LC 1064: Fixed Point
**Difficulty:** Easy

**Why It's Good Practice:**
- Simple binary search on sorted array with twist
- Find index i where arr[i] == i
- Good warm-up for rotation patterns

**Code:**
```python
def fixedPoint(arr):
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == mid:
            result = mid  # Found one, look for smaller index
            right = mid - 1
        elif arr[mid] < mid:
            left = mid + 1
        else:
            right = mid - 1

    return result
```

---

## Common Pitfalls

### 1. Wrong Sorted Half Detection
**Problem:** Incorrectly identifying which half is sorted
```python
# WRONG: Using < instead of <=
if arr[left] < arr[mid]:  # Fails when left == mid
    # Left half sorted

# CORRECT: Use <=
if arr[left] <= arr[mid]:  # Works when left == mid
    # Left half sorted
```

### 2. Incorrect Range Comparison
**Problem:** Wrong boundary inclusion in range checks
```python
# WRONG: Excludes boundary values
if arr[left] < target < arr[mid]:  # Misses target at boundaries

# CORRECT: Include boundaries
if arr[left] <= target < arr[mid]:  # Checks full range
```

### 3. Not Handling Duplicates
**Problem:** Infinite loop with duplicates
```python
# WRONG: Doesn't handle arr[left] == arr[mid] == arr[right]
if arr[left] <= arr[mid]:  # Can't determine with duplicates
    # ...

# CORRECT: Handle duplicate case first
if arr[left] == arr[mid] == arr[right]:
    left += 1
    right -= 1
elif arr[left] <= arr[mid]:
    # ...
```

### 4. Wrong Comparison for Finding Minimum
**Problem:** Comparing with wrong boundary
```python
# WRONG: Comparing mid with left
if arr[mid] > arr[left]:  # Doesn't help find minimum

# CORRECT: Compare mid with right
if arr[mid] > arr[right]:  # Indicates rotation and minimum position
```

### 5. Peak Finding Edge Cases
**Problem:** Array bounds in peak detection
```python
# WRONG: May access out of bounds
if arr[mid] < arr[mid + 1]:  # What if mid == len(arr) - 1?

# CORRECT: Ensure mid + 1 is valid
while left < right:  # Loop guarantees mid + 1 exists
    mid = left + (right - left) // 2
    if arr[mid] < arr[mid + 1]:
```

## Tips and Tricks

### 1. Identifying Sorted Half

**Key Insight:** After rotation, one half is always sorted
```python
# Check if left half is sorted
if arr[left] <= arr[mid]:
    # Left half: [left...mid] is sorted
    # Right half: [mid+1...right] might be rotated

# Otherwise, right half is sorted
else:
    # Left half: [left...mid] is rotated
    # Right half: [mid+1...right] is sorted
```

### 2. Target in Sorted Half Check

```python
# Template for range checking
if sorted_half_start <= target <= sorted_half_end:
    # Target might be in sorted half
    search_sorted_half()
else:
    # Target must be in other half
    search_other_half()
```

### 3. Finding Minimum Pattern

```python
# Compare mid with right boundary
if arr[mid] > arr[right]:
    # Array is rotated, min is on right
    left = mid + 1
else:
    # Array is not rotated from mid, min is on left or at mid
    right = mid
```

### 4. Finding Peak Pattern

```python
# Follow the ascending slope
if arr[mid] < arr[mid + 1]:
    # Still ascending, peak is ahead
    left = mid + 1
else:
    # Started descending, peak is behind or at mid
    right = mid
```

### 5. Dealing with Duplicates

**Strategy:**
1. Check if boundaries and mid are all equal
2. If yes, shrink search space linearly
3. Otherwise, proceed with normal logic

```python
if arr[left] == arr[mid] == arr[right]:
    # Can't determine which half is sorted
    left += 1  # or right -= 1, or both
    right -= 1
else:
    # Normal rotation logic
```

### 6. Decision Tree for Rotated Array Search

```
1. Check which half is sorted:
   - Compare arr[left] with arr[mid]

2. If left half is sorted [arr[left] <= arr[mid]]:
   - Is target in [arr[left], arr[mid])? → Search left
   - Otherwise → Search right

3. If right half is sorted [arr[mid] < arr[left]]:
   - Is target in (arr[mid], arr[right]]? → Search right
   - Otherwise → Search left
```

### 7. Debugging Checklist

- [ ] Is array actually rotated? (Handle non-rotated case)
- [ ] Are there duplicates? (Adjust algorithm)
- [ ] Are boundary comparisons inclusive/exclusive correctly?
- [ ] Is mid + 1 access safe? (Check loop condition)
- [ ] Does algorithm handle single-element array?
- [ ] What if array is not rotated at all?

## Complexity Analysis Summary

| Problem Type | Time | Space | Notes |
|-------------|------|-------|-------|
| Search (no duplicates) | O(log n) | O(1) | Standard |
| Search (with duplicates) | O(log n) avg, O(n) worst | O(1) | All same elements |
| Find Minimum (no duplicates) | O(log n) | O(1) | Standard |
| Find Minimum (with duplicates) | O(log n) avg, O(n) worst | O(1) | All same elements |
| Find Peak | O(log n) | O(1) | Always logarithmic |
| Mountain Array | O(log n) | O(1) | Multiple binary searches |

## Pattern Recognition Guide

**Use Rotated Array Pattern when:**
- Problem mentions "rotated sorted array"
- Array has partial sorting
- Need to find minimum/maximum in rotated array
- Mountain array problems (increase then decrease)
- Peak finding problems

**Key Characteristics:**
- One half is always sorted
- Can determine sorted half with single comparison
- Modified binary search logic
- Still maintains O(log n) complexity

## Related Patterns
- Pattern 59: Binary Search on Sorted Array (foundation)
- Pattern 61: Binary Search on Answer/Condition Space
- Pattern 62: Finding First/Last Occurrence

---

**Next Pattern:** [Pattern 61: Binary Search on Answer/Condition](../Pattern-61-On-Answer-Condition/README.md)
