# Pattern 59: Binary Search on Sorted Array

## Overview
Binary Search on Sorted Array is the fundamental pattern for efficiently searching in sorted data. It repeatedly divides the search space in half by comparing the middle element with the target, achieving logarithmic time complexity. This pattern forms the foundation for all other binary search variations.

## Key Characteristics
- Array or search space must be sorted (or logically ordered)
- Divides search space in half each iteration
- Uses two pointers: left and right boundaries
- Time Complexity: O(log n)
- Space Complexity: O(1) for iterative, O(log n) for recursive

## When to Use This Pattern
- Searching for a target value in a sorted array
- Finding insertion positions
- Checking if an element exists in sorted data
- Finding square root or similar mathematical operations
- Searching in 2D sorted matrices
- Any problem with "sorted" in description

## Template Code

```python
def binary_search(arr, target):
    """
    Template for basic binary search
    Returns index if found, -1 otherwise
    """
    left = 0
    right = len(arr) - 1  # BOUNDARY: inclusive right bound

    while left <= right:  # BOUNDARY: <= because we check all elements including when left==right
        # Avoid overflow: mid = left + (right - left) // 2
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid  # Found target
        elif arr[mid] < target:
            left = mid + 1  # BOUNDARY: target is in right half, exclude mid
        else:
            right = mid - 1  # BOUNDARY: target is in left half, exclude mid

    return -1  # Target not found

def binary_search_leftmost(arr, target):
    """
    Find leftmost position where we can insert target
    Returns insertion index (0 to len(arr))
    """
    left = 0
    right = len(arr)  # BOUNDARY: exclusive right bound

    while left < right:  # BOUNDARY: < because right is exclusive
        mid = left + (right - left) // 2

        if arr[mid] < target:
            left = mid + 1  # BOUNDARY: move left past mid
        else:
            right = mid  # BOUNDARY: don't exclude mid, might be answer

    return left  # left is the insertion point
```

```java
class Solution {
    public int binarySearch(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;  // BOUNDARY: inclusive right bound

        while (left <= right) {  // BOUNDARY: <= to check all elements
            int mid = left + (right - left) / 2;  // Avoid overflow

            if (arr[mid] == target) {
                return mid;
            } else if (arr[mid] < target) {
                left = mid + 1;  // BOUNDARY: exclude mid, search right
            } else {
                right = mid - 1;  // BOUNDARY: exclude mid, search left
            }
        }

        return -1;  // Not found
    }

    public int binarySearchLeftmost(int[] arr, int target) {
        int left = 0;
        int right = arr.length;  // BOUNDARY: exclusive right bound

        while (left < right) {  // BOUNDARY: < because right is exclusive
            int mid = left + (right - left) / 2;

            if (arr[mid] < target) {
                left = mid + 1;
            } else {
                right = mid;  // BOUNDARY: keep mid, might be answer
            }
        }

        return left;
    }
}
```

## Visual Representation

```
Array: [1, 3, 5, 7, 9, 11, 13], Target: 7

Step 1: left=0, right=6, mid=3
        [1, 3, 5, 7, 9, 11, 13]
         L        M           R
        arr[3] = 7 == target ✓

Array: [1, 3, 5, 7, 9, 11, 13], Target: 10

Step 1: left=0, right=6, mid=3
        [1, 3, 5, 7, 9, 11, 13]
         L        M           R
        arr[3] = 7 < 10, left = 4

Step 2: left=4, right=6, mid=5
        [1, 3, 5, 7, 9, 11, 13]
                     L   M   R
        arr[5] = 11 > 10, right = 4

Step 3: left=4, right=4, mid=4
        [1, 3, 5, 7, 9, 11, 13]
                     L/M/R
        arr[4] = 9 < 10, left = 5

Step 4: left=5, right=4 → left > right, exit
        Target not found
```

## Problems from Spreadsheet

### 1. LC 704: Binary Search
**Difficulty:** Easy

**Problem:** Given a sorted array and target, return index of target or -1.

**Approach:**
- Classic binary search implementation
- Use inclusive boundaries [left, right]
- Compare mid with target to decide direction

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
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

---

### 2. LC 35: Search Insert Position
**Difficulty:** Easy

**Problem:** Find the index where target would be inserted in sorted array.

**Approach:**
- Binary search to find insertion point
- If target found, return its index
- If not found, left pointer is the insertion position
- Use template for leftmost insertion

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def searchInsert(nums, target):
    left, right = 0, len(nums)

    while left < right:
        mid = left + (right - left) // 2

        if nums[mid] < target:
            left = mid + 1
        else:
            right = mid

    return left
```

---

### 3. LC 69: Sqrt(x)
**Difficulty:** Easy

**Problem:** Compute and return the square root of x (integer part).

**Approach:**
- Search space is [0, x]
- Find largest number whose square ≤ x
- Binary search with condition: mid * mid <= x
- Handle overflow: use mid <= x // mid instead

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def mySqrt(x):
    if x < 2:
        return x

    left, right = 1, x

    while left <= right:
        mid = left + (right - left) // 2

        # Avoid overflow: mid * mid vs x
        if mid <= x // mid:
            left = mid + 1
        else:
            right = mid - 1

    return right  # right is largest value where mid * mid <= x
```

---

### 4. LC 74: Search a 2D Matrix
**Difficulty:** Medium

**Problem:** Search for target in m×n matrix where each row is sorted and first element of each row > last element of previous row.

**Approach:**
- Treat 2D matrix as 1D sorted array
- Convert 1D index to 2D: row = mid // n, col = mid % n
- Standard binary search

**Time Complexity:** O(log(m*n))
**Space Complexity:** O(1)

**Code:**
```python
def searchMatrix(matrix, target):
    if not matrix or not matrix[0]:
        return False

    m, n = len(matrix), len(matrix[0])
    left, right = 0, m * n - 1

    while left <= right:
        mid = left + (right - left) // 2
        # Convert to 2D coordinates
        row, col = mid // n, mid % n
        mid_value = matrix[row][col]

        if mid_value == target:
            return True
        elif mid_value < target:
            left = mid + 1
        else:
            right = mid - 1

    return False
```

---

### 5. LC 278: First Bad Version
**Difficulty:** Easy

**Problem:** Find first bad version in sequence where all versions after bad version are also bad.

**Approach:**
- Binary search for leftmost bad version
- Use API isBadVersion(mid) to check
- If bad, search left half (including mid)
- If good, search right half (excluding mid)

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def firstBadVersion(n):
    left, right = 1, n

    while left < right:
        mid = left + (right - left) // 2

        if isBadVersion(mid):
            right = mid  # mid might be first bad, don't exclude
        else:
            left = mid + 1  # mid is good, first bad is after

    return left
```

---

### 6. LC 374: Guess Number Higher or Lower
**Difficulty:** Easy

**Problem:** Guess number using API that returns -1 (lower), 1 (higher), or 0 (correct).

**Approach:**
- Standard binary search with API
- guess(mid) tells direction
- Adjust boundaries based on feedback

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def guessNumber(n):
    left, right = 1, n

    while left <= right:
        mid = left + (right - left) // 2
        result = guess(mid)

        if result == 0:
            return mid
        elif result == -1:  # Target is lower
            right = mid - 1
        else:  # Target is higher
            left = mid + 1

    return left
```

---

### 7. LC 540: Single Element in a Sorted Array
**Difficulty:** Medium

**Problem:** Find the single element in a sorted array where every element appears twice except one.

**Approach:**
- Binary search on index
- In pairs: first occurrence at even index, second at odd
- If single element is on left, this pattern breaks
- Check mid and its neighbor to determine direction

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def singleNonDuplicate(nums):
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2

        # Ensure mid is at even index for easier comparison
        if mid % 2 == 1:
            mid -= 1

        # Check if pair is intact
        if nums[mid] == nums[mid + 1]:
            # Pair intact, single element is on right
            left = mid + 2
        else:
            # Pair broken, single element is on left or at mid
            right = mid

    return nums[left]
```

---

### 8. LC 1539: Kth Missing Positive Number
**Difficulty:** Easy

**Problem:** Find the kth missing positive number in sorted array.

**Approach:**
- Binary search on array
- At index i, missing count = arr[i] - (i + 1)
- Find position where missing count >= k
- Calculate kth missing number

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def findKthPositive(arr, k):
    left, right = 0, len(arr)

    while left < right:
        mid = left + (right - left) // 2
        # Numbers missing before arr[mid]
        missing = arr[mid] - (mid + 1)

        if missing < k:
            left = mid + 1
        else:
            right = mid

    # kth missing = left + k
    # Because: at position left, we have (left) numbers from array
    # and k missing numbers
    return left + k
```

---

## Additional Practice Problems

### 9. LC 367: Valid Perfect Square
**Difficulty:** Easy

**Why It's Good Practice:**
- Similar to sqrt problem
- Practice with overflow handling
- Reinforces exact match in binary search

**Code:**
```python
def isPerfectSquare(num):
    if num < 2:
        return True

    left, right = 2, num // 2

    while left <= right:
        mid = left + (right - left) // 2
        square = mid * mid

        if square == num:
            return True
        elif square < num:
            left = mid + 1
        else:
            right = mid - 1

    return False
```

---

### 10. LC 441: Arranging Coins
**Difficulty:** Easy

**Why It's Good Practice:**
- Binary search on answer space
- Practice with mathematical formulas
- Handle integer overflow scenarios

**Code:**
```python
def arrangeCoins(n):
    left, right = 0, n

    while left <= right:
        mid = left + (right - left) // 2
        # Total coins needed for mid rows: mid * (mid + 1) / 2
        curr = mid * (mid + 1) // 2

        if curr == n:
            return mid
        elif curr < n:
            left = mid + 1
        else:
            right = mid - 1

    return right
```

---

### 11. LC 852: Peak Index in a Mountain Array
**Difficulty:** Medium

**Why It's Good Practice:**
- Different comparison logic
- Practice with increasing/decreasing patterns
- Foundation for more complex peak problems

**Code:**
```python
def peakIndexInMountainArray(arr):
    left, right = 0, len(arr) - 1

    while left < right:
        mid = left + (right - left) // 2

        if arr[mid] < arr[mid + 1]:
            # Ascending, peak is on right
            left = mid + 1
        else:
            # Descending, peak is on left or at mid
            right = mid

    return left
```

---

## Common Pitfalls

### 1. Off-by-One Errors
**Problem:** Using wrong boundary conditions
```python
# WRONG: Infinite loop when target not found
while left < right:
    mid = left + (right - left) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        left = mid  # Should be mid + 1
    else:
        right = mid  # This is okay for exclusive right

# CORRECT: Choose boundaries consistently
while left <= right:  # Inclusive bounds
    mid = left + (right - left) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        left = mid + 1  # Exclude mid
    else:
        right = mid - 1  # Exclude mid
```

### 2. Integer Overflow
**Problem:** `mid = (left + right) // 2` can overflow
```python
# WRONG: May overflow in languages with fixed integer size
mid = (left + right) // 2

# CORRECT: Safe from overflow
mid = left + (right - left) // 2
```

### 3. Infinite Loops
**Problem:** Not reducing search space
```python
# WRONG: Can cause infinite loop
while left < right:
    mid = left + (right - left) // 2
    if condition:
        left = mid  # If mid == left, no progress!
    else:
        right = mid - 1

# CORRECT: Always make progress
while left < right:
    mid = left + (right - left) // 2
    if condition:
        left = mid + 1  # Always advance
    else:
        right = mid
```

### 4. Wrong Return Value
**Problem:** Returning wrong pointer after loop
```python
# For finding leftmost insertion point
while left < right:
    mid = left + (right - left) // 2
    if arr[mid] < target:
        left = mid + 1
    else:
        right = mid
# Return left (or right, they're equal)
return left  # CORRECT
# return mid  # WRONG: mid is not updated in last iteration
```

## Tips and Tricks

### 1. Choosing Boundary Types

**Inclusive Boundaries [left, right]:**
- Use `while left <= right`
- Update: `left = mid + 1`, `right = mid - 1`
- Both boundaries are valid indices
- Good for: exact match searches

```python
left, right = 0, len(arr) - 1
while left <= right:
    mid = left + (right - left) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        left = mid + 1
    else:
        right = mid - 1
```

**Exclusive Right Boundary [left, right):**
- Use `while left < right`
- Update: `left = mid + 1`, `right = mid`
- Right boundary is one past valid index
- Good for: finding insertion points, leftmost/rightmost positions

```python
left, right = 0, len(arr)
while left < right:
    mid = left + (right - left) // 2
    if arr[mid] < target:
        left = mid + 1
    else:
        right = mid
return left
```

### 2. Decision Tree for Boundaries

```
Question: Does arr[mid] satisfy condition?

If YES:
  - Want leftmost? → right = mid (keep searching left)
  - Want rightmost? → left = mid + 1 (keep searching right)
  - Want exact match? → return mid

If NO:
  - Condition would be true on right? → left = mid + 1
  - Condition would be true on left? → right = mid - 1 (or mid)
```

### 3. Loop Invariants

**Maintain these invariants:**
- `left - 1` always points to element less than target
- `right + 1` always points to element greater than target
- Answer is always in `[left, right]`

### 4. Template Selection Guide

| Goal | Template | Loop | Update |
|------|----------|------|--------|
| Find exact match | Inclusive | `while left <= right` | `left = mid + 1`, `right = mid - 1` |
| Find leftmost position | Exclusive right | `while left < right` | `left = mid + 1`, `right = mid` |
| Find rightmost position | Exclusive left | `while left < right` | `left = mid`, `right = mid - 1` |
| Find insertion point | Exclusive right | `while left < right` | `left = mid + 1`, `right = mid` |

### 5. Debugging Checklist

- [ ] Are boundaries initialized correctly?
- [ ] Is mid calculation safe from overflow?
- [ ] Does the loop always make progress (no infinite loops)?
- [ ] Are both branches of if-else covered?
- [ ] Is the correct pointer returned?
- [ ] Are edge cases handled (empty array, single element)?

### 6. Common Modifications

**Find first occurrence:**
```python
def find_first(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left if left < len(arr) and arr[left] == target else -1
```

**Find last occurrence:**
```python
def find_last(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = left + (right - left) // 2
        if arr[mid] <= target:
            left = mid + 1
        else:
            right = mid
    return left - 1 if left > 0 and arr[left - 1] == target else -1
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Binary Search | O(log n) | O(1) |
| Recursive Binary Search | O(log n) | O(log n) |
| 2D Matrix Search | O(log(m*n)) | O(1) |
| With Comparison Function | O(log n) | O(1) |

## Related Patterns
- Pattern 60: Binary Search on Rotated Sorted Array
- Pattern 61: Binary Search on Answer/Condition Space
- Pattern 62: Finding First/Last Occurrence
- Pattern 63: Binary Search for Median/Kth Element

---

**Next Pattern:** [Pattern 60: Rotated Sorted Array](../Pattern-60-Rotated-Sorted-Array/README.md)
