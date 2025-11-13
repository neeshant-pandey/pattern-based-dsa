# Pattern 84: Merge Sorted Array

## Overview
The Merge Sorted Array pattern merges two sorted arrays into one sorted array, typically in-place when one array has sufficient capacity. The key insight is to fill from the end (largest elements first) to avoid overwriting unprocessed elements.

## Key Characteristics
- Merges sorted arrays
- Fill from end to avoid overwrites
- Compare largest unprocessed elements
- Time Complexity: O(m + n)
- Space Complexity: O(1) for in-place

## Template Code

```python
def merge(nums1, m, nums2, n):
    """
    Merge nums2 into nums1 in-place
    nums1 has size m+n
    """
    p1 = m - 1  # Pointer for nums1
    p2 = n - 1  # Pointer for nums2
    p = m + n - 1  # Pointer for result position

    while p2 >= 0:
        if p1 >= 0 and nums1[p1] > nums2[p2]:
            nums1[p] = nums1[p1]
            p1 -= 1
        else:
            nums1[p] = nums2[p2]
            p2 -= 1
        p -= 1
```

## Problems from Spreadsheet

### LC 88: Merge Sorted Array

**Problem:** Merge nums2 into nums1 in-place.

**Approach:**
- Start from end of both arrays
- Compare and place larger element at end
- Continue until nums2 exhausted

**Time:** O(m+n) **Space:** O(1)

```python
def merge(nums1, m, nums2, n):
    p1, p2 = m - 1, n - 1
    p = m + n - 1

    while p2 >= 0:
        if p1 >= 0 and nums1[p1] > nums2[p2]:
            nums1[p] = nums1[p1]
            p1 -= 1
        else:
            nums1[p] = nums2[p2]
            p2 -= 1
        p -= 1
```

### LC 977: Squares of a Sorted Array

**Problem:** Return squares of sorted array in sorted order.

**Approach:**
- Two pointers at both ends
- Compare absolute values
- Fill result from end

**Time:** O(n) **Space:** O(n)

```python
def sortedSquares(nums):
    n = len(nums)
    result = [0] * n
    left, right = 0, n - 1
    pos = n - 1

    while left <= right:
        left_sq = nums[left] * nums[left]
        right_sq = nums[right] * nums[right]

        if left_sq > right_sq:
            result[pos] = left_sq
            left += 1
        else:
            result[pos] = right_sq
            right -= 1
        pos -= 1

    return result
```

## Related Patterns
- Pattern 75: Merging Sorted Lists
- Pattern 1: Two Pointers

---

**Previous:** [Pattern 83: Plus One (Carry)](../Pattern-83-Plus-One-Carry/README.md)
**Next:** [Pattern 85: Cyclic Sort](../Pattern-85-Cyclic-Sort/README.md)
