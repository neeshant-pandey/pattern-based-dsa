# Pattern 63: Median and Kth Element Across Arrays

## Overview
This advanced pattern involves finding the kth smallest element or median across multiple sorted arrays using binary search. Instead of merging arrays (which would be O(n+m)), we use binary search on the smaller array and partition both arrays such that elements on the left are smaller than elements on the right. This pattern is considered one of the most challenging binary search applications.

## Key Characteristics
- Multiple sorted arrays (typically two)
- Find kth smallest or median without merging
- Binary search on partitioning position
- Maintain partition invariants across arrays
- Time Complexity: O(log(min(n, m))) for two arrays
- Space Complexity: O(1)

## When to Use This Pattern
- Finding median of two sorted arrays
- Finding kth smallest element across sorted arrays
- Problems involving multiple sorted sequences
- Optimization problems with sorted data
- When merging would be too expensive

## Core Concept

**Partitioning Insight:**
For median, we partition arrays such that:
- Left partition has (m + n + 1) / 2 elements total
- All elements in left partition ≤ all elements in right partition

```
Array1: [a1, a2, a3, | a4, a5]  (partition at i=3)
Array2: [b1, b2, | b3, b4, b5, b6]  (partition at j=2)

Left partition: {a1, a2, a3, b1, b2}
Right partition: {a4, a5, b3, b4, b5, b6}

Valid partition when:
- max(left) ≤ min(right)
- Specifically: a3 ≤ b3 AND b2 ≤ a4
```

## Template Code

```python
def find_median_sorted_arrays(nums1, nums2):
    """
    Find median of two sorted arrays
    Time: O(log(min(n,m))), Space: O(1)
    """
    # BOUNDARY: Always search on smaller array for efficiency
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1

    m, n = len(nums1), len(nums2)
    left, right = 0, m  # BOUNDARY: partition position in nums1

    while left <= right:
        # Partition positions
        partition1 = (left + right) // 2
        partition2 = (m + n + 1) // 2 - partition1

        # BOUNDARY: Handle edge cases with infinity
        max_left1 = float('-inf') if partition1 == 0 else nums1[partition1 - 1]
        min_right1 = float('inf') if partition1 == m else nums1[partition1]

        max_left2 = float('-inf') if partition2 == 0 else nums2[partition2 - 1]
        min_right2 = float('inf') if partition2 == n else nums2[partition2]

        # Check if partition is valid
        if max_left1 <= min_right2 and max_left2 <= min_right1:
            # Found correct partition
            if (m + n) % 2 == 0:
                # Even total length
                return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2
            else:
                # Odd total length
                return max(max_left1, max_left2)
        elif max_left1 > min_right2:
            # partition1 too far right, move left
            right = partition1 - 1  # BOUNDARY: search left half
        else:
            # partition1 too far left, move right
            left = partition1 + 1   # BOUNDARY: search right half

    raise ValueError("Input arrays are not sorted")

def find_kth_element(nums1, nums2, k):
    """
    Find kth smallest element across two sorted arrays (k is 1-indexed)
    """
    def find_kth_helper(arr1, arr2, k):
        # BOUNDARY: Base cases
        if not arr1:
            return arr2[k - 1]
        if not arr2:
            return arr1[k - 1]
        if k == 1:
            return min(arr1[0], arr2[0])

        # Get midpoints
        mid1 = len(arr1) // 2
        mid2 = len(arr2) // 2

        if mid1 + mid2 < k - 1:
            # kth element is in the larger half
            if arr1[mid1] > arr2[mid2]:
                # Eliminate left half of arr2
                return find_kth_helper(arr1, arr2[mid2 + 1:], k - mid2 - 1)
            else:
                # Eliminate left half of arr1
                return find_kth_helper(arr1[mid1 + 1:], arr2, k - mid1 - 1)
        else:
            # kth element is in the smaller half
            if arr1[mid1] > arr2[mid2]:
                # Eliminate right half of arr1
                return find_kth_helper(arr1[:mid1], arr2, k)
            else:
                # Eliminate right half of arr2
                return find_kth_helper(arr1, arr2[:mid2], k)

    return find_kth_helper(nums1, nums2, k)
```

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        // Ensure nums1 is smaller
        if (nums1.length > nums2.length) {
            int[] temp = nums1;
            nums1 = nums2;
            nums2 = temp;
        }

        int m = nums1.length;
        int n = nums2.length;
        int left = 0;
        int right = m;

        while (left <= right) {
            int partition1 = (left + right) / 2;
            int partition2 = (m + n + 1) / 2 - partition1;

            int maxLeft1 = (partition1 == 0) ? Integer.MIN_VALUE : nums1[partition1 - 1];
            int minRight1 = (partition1 == m) ? Integer.MAX_VALUE : nums1[partition1];

            int maxLeft2 = (partition2 == 0) ? Integer.MIN_VALUE : nums2[partition2 - 1];
            int minRight2 = (partition2 == n) ? Integer.MAX_VALUE : nums2[partition2];

            if (maxLeft1 <= minRight2 && maxLeft2 <= minRight1) {
                if ((m + n) % 2 == 0) {
                    return (Math.max(maxLeft1, maxLeft2) + Math.min(minRight1, minRight2)) / 2.0;
                } else {
                    return Math.max(maxLeft1, maxLeft2);
                }
            } else if (maxLeft1 > minRight2) {
                right = partition1 - 1;
            } else {
                left = partition1 + 1;
            }
        }

        throw new IllegalArgumentException("Input arrays are not sorted");
    }
}
```

## Visual Representation

```
Find median of [1, 3, 8, 9, 15] and [7, 11, 18, 19, 21, 25]

Step 1: Search on smaller array [1, 3, 8, 9, 15]
        Need left partition size = (5 + 6 + 1) / 2 = 6

Step 2: Try partition1 = 2 (middle of first array)
        [1, 3, | 8, 9, 15]
        partition2 = 6 - 2 = 4
        [7, 11, 18, 19, | 21, 25]

        max_left1 = 3, min_right1 = 8
        max_left2 = 19, min_right2 = 21

        Check: 3 ≤ 21 ✓ and 19 ≤ 8 ✗
        19 > 8, so partition1 too small

Step 3: Try partition1 = 4
        [1, 3, 8, 9, | 15]
        partition2 = 6 - 4 = 2
        [7, 11, | 18, 19, 21, 25]

        max_left1 = 9, min_right1 = 15
        max_left2 = 11, min_right2 = 18

        Check: 9 ≤ 18 ✓ and 11 ≤ 15 ✓
        Valid partition!

        Median = (max(9, 11) + min(15, 18)) / 2
               = (11 + 15) / 2
               = 13.0
```

## Problems from Spreadsheet

### 1. LC 4: Median of Two Sorted Arrays
**Difficulty:** Hard

**Problem:** Find median of two sorted arrays in O(log(m+n)) time.

**Approach:**
- Binary search on smaller array's partition position
- Maintain partition such that left half has (m+n+1)/2 elements
- Check partition validity: max_left ≤ min_right on both sides
- Handle even/odd total length cases

**Time Complexity:** O(log(min(m, n)))
**Space Complexity:** O(1)

**Code:**
```python
def findMedianSortedArrays(nums1, nums2):
    # Ensure nums1 is smaller
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1

    m, n = len(nums1), len(nums2)
    left, right = 0, m

    while left <= right:
        partition1 = (left + right) // 2
        partition2 = (m + n + 1) // 2 - partition1

        # Get boundary values
        max_left1 = float('-inf') if partition1 == 0 else nums1[partition1 - 1]
        min_right1 = float('inf') if partition1 == m else nums1[partition1]

        max_left2 = float('-inf') if partition2 == 0 else nums2[partition2 - 1]
        min_right2 = float('inf') if partition2 == n else nums2[partition2]

        # Check if valid partition
        if max_left1 <= min_right2 and max_left2 <= min_right1:
            # Found correct partition
            if (m + n) % 2 == 0:
                return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2.0
            else:
                return float(max(max_left1, max_left2))

        elif max_left1 > min_right2:
            # Too far right in nums1
            right = partition1 - 1
        else:
            # Too far left in nums1
            left = partition1 + 1

    return 0.0
```

---

### 2. LC 719: Find K-th Smallest Pair Distance
**Difficulty:** Hard

**Problem:** Find kth smallest distance among all pairs in array.

**Approach:**
- Binary search on distance value (not indices)
- Answer space: [0, max(nums) - min(nums)]
- Validation: Count pairs with distance ≤ mid using sliding window
- Find smallest distance with count ≥ k

**Time Complexity:** O(n log n + n log(max_dist))
**Space Complexity:** O(1)

**Code:**
```python
def smallestDistancePair(nums, k):
    nums.sort()

    def count_pairs_with_distance_le(mid):
        # Count pairs with distance <= mid using sliding window
        count = 0
        left = 0

        for right in range(len(nums)):
            while nums[right] - nums[left] > mid:
                left += 1
            count += right - left

        return count

    # Binary search on distance
    left = 0  # Minimum possible distance
    right = nums[-1] - nums[0]  # Maximum possible distance

    while left < right:
        mid = (left + right) // 2

        if count_pairs_with_distance_le(mid) >= k:
            # Found k or more pairs with distance <= mid
            right = mid  # Try smaller distance
        else:
            # Not enough pairs, need larger distance
            left = mid + 1

    return left
```

---

### 3. LC 378: Kth Smallest Element in a Sorted Matrix
**Difficulty:** Medium

**Problem:** Find kth smallest element in n×n matrix where each row and column is sorted.

**Approach:**
- Binary search on value (not position)
- Answer space: [matrix[0][0], matrix[n-1][n-1]]
- Validation: Count elements ≤ mid
- For each row, count from top-right or bottom-left

**Time Complexity:** O(n × log(max - min))
**Space Complexity:** O(1)

**Code:**
```python
def kthSmallest(matrix, k):
    n = len(matrix)

    def count_less_equal(target):
        # Count elements <= target
        # Start from bottom-left corner
        count = 0
        row, col = n - 1, 0

        while row >= 0 and col < n:
            if matrix[row][col] <= target:
                # All elements in this row up to col are <= target
                count += row + 1
                col += 1
            else:
                # Current element too large, move up
                row -= 1

        return count

    # Binary search on value
    left = matrix[0][0]
    right = matrix[n - 1][n - 1]

    while left < right:
        mid = (left + right) // 2

        if count_less_equal(mid) < k:
            # Not enough elements, need larger value
            left = mid + 1
        else:
            # At least k elements <= mid
            right = mid

    return left
```

**Alternative Approach (Min Heap):**
```python
import heapq

def kthSmallest(matrix, k):
    n = len(matrix)
    min_heap = []

    # Add first element of each row
    for row in range(min(n, k)):  # Only need first k rows
        heapq.heappush(min_heap, (matrix[row][0], row, 0))

    # Extract minimum k times
    result = 0
    for _ in range(k):
        result, row, col = heapq.heappop(min_heap)

        # Add next element in the same row
        if col + 1 < n:
            heapq.heappush(min_heap, (matrix[row][col + 1], row, col + 1))

    return result
```

---

## Additional Practice Problems

### 4. LC 668: Kth Smallest Number in Multiplication Table
**Difficulty:** Hard

**Why It's Good Practice:**
- Binary search on value in virtual matrix
- No explicit array to search
- Practice with counting elements

**Code:**
```python
def findKthNumber(m, n, k):
    def count_less_equal(x):
        # Count numbers <= x in m×n multiplication table
        count = 0
        for row in range(1, m + 1):
            count += min(x // row, n)
        return count

    left, right = 1, m * n

    while left < right:
        mid = (left + right) // 2

        if count_less_equal(mid) < k:
            left = mid + 1
        else:
            right = mid

    return left
```

---

### 5. LC 373: Find K Pairs with Smallest Sums
**Difficulty:** Medium

**Why It's Good Practice:**
- Multiple sorted arrays concept
- Can use heap or binary search
- Good for understanding trade-offs

**Code:**
```python
import heapq

def kSmallestPairs(nums1, nums2, k):
    if not nums1 or not nums2:
        return []

    min_heap = []
    result = []

    # Add first pair from each nums1 element
    for i in range(min(k, len(nums1))):
        heapq.heappush(min_heap, (nums1[i] + nums2[0], i, 0))

    # Extract k pairs
    while min_heap and len(result) < k:
        _, i, j = heapq.heappop(min_heap)
        result.append([nums1[i], nums2[j]])

        # Add next pair with same nums1[i]
        if j + 1 < len(nums2):
            heapq.heappush(min_heap, (nums1[i] + nums2[j + 1], i, j + 1))

    return result
```

---

### 6. LC 786: K-th Smallest Prime Fraction
**Difficulty:** Medium

**Why It's Good Practice:**
- Binary search on fraction value
- Counting pairs with condition
- Floating point binary search

**Code:**
```python
def kthSmallestPrimeFraction(arr, k):
    n = len(arr)

    def count_less_equal(target):
        # Count fractions <= target
        count = 0
        max_frac = 0
        p, q = 0, 1  # Best fraction found

        j = 1
        for i in range(n - 1):
            # Find largest j where arr[i]/arr[j] <= target
            while j < n and arr[i] > target * arr[j]:
                j += 1

            if j == n:
                break

            count += n - j

            # Track the largest fraction <= target
            frac = arr[i] / arr[j]
            if frac > max_frac:
                max_frac = frac
                p, q = arr[i], arr[j]

        return count, p, q

    left, right = 0.0, 1.0

    while right - left > 1e-9:
        mid = (left + right) / 2
        count, p, q = count_less_equal(mid)

        if count == k:
            return [p, q]
        elif count < k:
            left = mid
        else:
            right = mid

    return []
```

---

## Common Pitfalls

### 1. Not Searching on Smaller Array
**Problem:** Searching on larger array causes invalid partition2
```python
# WRONG: Search on larger array
def findMedian(nums1, nums2):
    m, n = len(nums1), len(nums2)
    left, right = 0, m  # Don't ensure nums1 is smaller

# CORRECT: Always search on smaller
def findMedian(nums1, nums2):
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1
    # Now guaranteed nums1 is smaller
```

### 2. Wrong Partition Size Calculation
**Problem:** Incorrect calculation of partition2
```python
# WRONG: Doesn't account for odd total length correctly
partition2 = (m + n) // 2 - partition1

# CORRECT: Use (m + n + 1) // 2 for consistency
partition2 = (m + n + 1) // 2 - partition1
```

### 3. Missing Edge Cases for Boundaries
**Problem:** Not handling empty partitions with infinity
```python
# WRONG: Index out of bounds
max_left1 = nums1[partition1 - 1]  # Error when partition1 == 0

# CORRECT: Use infinity for boundaries
max_left1 = float('-inf') if partition1 == 0 else nums1[partition1 - 1]
min_right1 = float('inf') if partition1 == m else nums1[partition1]
```

### 4. Incorrect Median Calculation
**Problem:** Wrong formula for even/odd length
```python
# WRONG: Always taking average
return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2

# CORRECT: Check if total length is even or odd
if (m + n) % 2 == 0:
    return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2
else:
    return max(max_left1, max_left2)
```

### 5. Wrong Direction in Binary Search
**Problem:** Moving pointers wrong way after validation
```python
# WRONG: Inverted logic
if max_left1 > min_right2:
    left = partition1 + 1  # Should decrease partition1

# CORRECT:
if max_left1 > min_right2:
    right = partition1 - 1  # Partition1 too large
```

## Tips and Tricks

### 1. Partition Invariant

**Remember:** For valid partition:
```
All elements in left partition ≤ All elements in right partition

Specifically check:
- max(left_partition1) ≤ min(right_partition2)
- max(left_partition2) ≤ min(right_partition1)
```

### 2. Median Formulas

**Even total length:**
```python
median = (max_of_left_partitions + min_of_right_partitions) / 2
```

**Odd total length:**
```python
median = max_of_left_partitions
# Left partition has one more element
```

### 3. Searching on Value vs Index

**Two approaches:**

| Approach | Search On | Application |
|----------|-----------|-------------|
| Partition | Index in array | Median of arrays |
| Value | Actual values | Kth in matrix, distances |

### 4. Counting Elements in Sorted Matrix

**Start from corner:**
```python
# Count elements <= target
# Start bottom-left or top-right
row, col = n - 1, 0
while row >= 0 and col < n:
    if matrix[row][col] <= target:
        count += row + 1  # All elements above in this column
        col += 1
    else:
        row -= 1
```

### 5. Edge Cases Checklist

- [ ] Empty arrays
- [ ] Arrays of different lengths
- [ ] Arrays with one element
- [ ] All elements in one array < all in other
- [ ] Duplicate elements
- [ ] k = 1 (smallest element)
- [ ] k = total (largest element)

### 6. Partition Debugging

```python
print(f"Partition1: {partition1}, Partition2: {partition2}")
print(f"Left1: {max_left1}, Right1: {min_right1}")
print(f"Left2: {max_left2}, Right2: {min_right2}")
print(f"Valid: {max_left1 <= min_right2 and max_left2 <= min_right1}")
```

### 7. Quick Reference

**For Median of Two Arrays:**
```python
# Setup
if len(nums1) > len(nums2):
    swap(nums1, nums2)

# Partition size
partition2 = (m + n + 1) // 2 - partition1

# Boundaries
max_left1 = -inf if partition1 == 0 else nums1[partition1 - 1]
min_right1 = inf if partition1 == m else nums1[partition1]

# Valid check
if max_left1 <= min_right2 and max_left2 <= min_right1:
    # Found

# Median
if (m + n) % 2 == 0:
    return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2
else:
    return max(max_left1, max_left2)
```

## Problem-Specific Strategies

### Median of Two Sorted Arrays
- **Key:** Partition both arrays
- **Search on:** Smaller array (ensures valid partition2)
- **Validate:** Cross-check max_left ≤ min_right

### Kth Smallest in Matrix
- **Key:** Binary search on value
- **Search on:** Value range [min, max]
- **Validate:** Count elements ≤ mid

### Kth Smallest Pair Distance
- **Key:** Binary search on distance
- **Search on:** Distance range [0, max_diff]
- **Validate:** Count pairs with distance ≤ mid

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Median of 2 arrays | O(log(min(m,n))) | O(1) | Binary search on smaller |
| Kth in matrix | O(n × log(max-min)) | O(1) | Binary search on value |
| Kth pair distance | O(n log n + n log D) | O(1) | D = max difference |
| Heap approach (matrix) | O(k log k) | O(k) | Alternative method |

## Alternative Approaches

### Merge and Find (Not Optimal)
```python
# O(m + n) time, O(m + n) space
def findMedian(nums1, nums2):
    merged = sorted(nums1 + nums2)
    n = len(merged)
    if n % 2 == 0:
        return (merged[n//2 - 1] + merged[n//2]) / 2
    return merged[n//2]
```

### Heap-Based (For Kth Element)
```python
# O(k log k) time, O(k) space
import heapq

def findKth(matrix, k):
    heap = [(matrix[0][0], 0, 0)]
    visited = {(0, 0)}

    for _ in range(k):
        val, r, c = heapq.heappop(heap)

        # Add neighbors
        for nr, nc in [(r+1, c), (r, c+1)]:
            if nr < len(matrix) and nc < len(matrix[0]) and (nr, nc) not in visited:
                heapq.heappush(heap, (matrix[nr][nc], nr, nc))
                visited.add((nr, nc))

    return val
```

## Related Patterns
- Pattern 59: Binary Search on Sorted Array (foundation)
- Pattern 61: Binary Search on Answer/Condition Space
- Pattern 62: Finding First/Last Occurrence
- Heap patterns (alternative solutions)
- Two pointers (for validation/counting)

## Interview Tips

1. **Start with clarification:**
   - Array sizes equal or different?
   - Can arrays be empty?
   - Integer or floating point result?

2. **Discuss approaches:**
   - Mention merge approach (O(m+n))
   - Explain binary search optimization (O(log(min(m,n))))
   - Discuss trade-offs

3. **Draw diagrams:**
   - Visualize partitioning
   - Show valid/invalid partition examples
   - Illustrate boundary cases

4. **Test edge cases:**
   - One empty array
   - Single element arrays
   - No overlap in values
   - All duplicates

## Summary

This pattern represents the apex of binary search techniques, combining:
- Partition-based thinking
- Multi-array coordination
- Value-based binary search
- Complex boundary handling

**Master this pattern to demonstrate:**
- Deep understanding of binary search
- Ability to handle complex constraints
- Optimization skills
- Interview readiness for hard problems

---

**Previous Pattern:** [Pattern 62: First/Last Occurrence](../Pattern-62-First-Last-Occurrence/README.md)
