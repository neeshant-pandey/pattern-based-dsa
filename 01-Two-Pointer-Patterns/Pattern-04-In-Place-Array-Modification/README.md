# Pattern 4: In-Place Array Modification

## Overview
The In-Place Array Modification pattern uses two pointers to modify an array without using extra space. One pointer typically iterates through the array while another marks the position for valid elements. This pattern is essential for array manipulation problems that require O(1) space complexity.

## Key Characteristics
- Two pointers: one for reading (fast), one for writing (slow)
- Modifies array in-place without extra space
- Read pointer scans all elements
- Write pointer only advances for valid elements
- Time Complexity: O(n)
- Space Complexity: O(1)

## When to Use This Pattern
- Removing duplicates from sorted arrays
- Removing specific elements
- Moving elements (like moving zeros to end)
- Partitioning arrays
- Sorting with constraints (like sorting colors)

## Template Code

```python
def in_place_modification(arr, condition):
    """
    Template for in-place array modification
    condition: function that determines if element should be kept
    """
    if not arr:
        return 0

    write_idx = 0  # Position for next valid element

    for read_idx in range(len(arr)):
        if condition(arr[read_idx]):
            arr[write_idx] = arr[read_idx]
            write_idx += 1

    return write_idx  # New length of valid elements
```

```java
class Solution {
    public int inPlaceModification(int[] arr) {
        if (arr == null || arr.length == 0) return 0;

        int writeIdx = 0;

        for (int readIdx = 0; readIdx < arr.length; readIdx++) {
            if (shouldKeep(arr[readIdx])) {
                arr[writeIdx] = arr[readIdx];
                writeIdx++;
            }
        }

        return writeIdx;
    }

    private boolean shouldKeep(int val) {
        // Define condition
        return true;
    }
}
```

## Visual Representation

```
Remove element 3 from [3, 2, 2, 3, 4, 5]

Initial:     [3, 2, 2, 3, 4, 5]
              ^
          read/write

Step 1:      [3, 2, 2, 3, 4, 5]  (3 == 3, skip, don't advance write)
                 ^
               read

Step 2:      [2, 2, 2, 3, 4, 5]  (2 != 3, write at write_idx=0)
                 ^
               read

Step 3:      [2, 2, 2, 3, 4, 5]  (2 != 3, write at write_idx=1)
                    ^
                  read

Result:      [2, 2, 4, 5, ?, ?]  (valid length = 4)
```

## Problems from Spreadsheet

### 1. LC 26: Remove Duplicates from Sorted Array
**Difficulty:** Easy

**Problem:** Remove duplicates in-place from a sorted array, return new length.

**Approach:**
- Write pointer tracks position for unique elements
- Read pointer scans array
- Only advance write when finding new unique element

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def removeDuplicates(nums):
    if not nums:
        return 0

    write = 1  # First element is always unique

    for read in range(1, len(nums)):
        if nums[read] != nums[read - 1]:
            nums[write] = nums[read]
            write += 1

    return write
```

---

### 2. LC 27: Remove Element
**Difficulty:** Easy

**Problem:** Remove all occurrences of a value in-place, return new length.

**Approach:**
- Classic application of read/write pointers
- Write pointer only advances for elements to keep
- Very clean example of the pattern

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def removeElement(nums, val):
    write = 0

    for read in range(len(nums)):
        if nums[read] != val:
            nums[write] = nums[read]
            write += 1

    return write
```

---

### 3. LC 75: Sort Colors
**Difficulty:** Medium

**Problem:** Sort array with values 0, 1, 2 (Dutch National Flag problem).

**Approach:**
- Three pointers: low (for 0s), mid (current), high (for 2s)
- Partition array into three sections
- Mid pointer scans and distributes elements

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def sortColors(nums):
    low, mid, high = 0, 0, len(nums) - 1

    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:  # nums[mid] == 2
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1

    return nums
```

---

### 4. LC 80: Remove Duplicates from Sorted Array II
**Difficulty:** Medium

**Problem:** Allow each element to appear at most twice.

**Approach:**
- Similar to LC 26 but with count tracking
- Compare with element two positions back
- If different, safe to add

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def removeDuplicates(nums):
    if len(nums) <= 2:
        return len(nums)

    write = 2

    for read in range(2, len(nums)):
        if nums[read] != nums[write - 2]:
            nums[write] = nums[read]
            write += 1

    return write
```

**Key Insight:** Comparing with `write - 2` ensures at most 2 duplicates.

---

### 5. LC 283: Move Zeroes
**Difficulty:** Easy

**Problem:** Move all zeros to the end while maintaining relative order of non-zeros.

**Approach:**
- Write pointer tracks position for non-zero elements
- After placing all non-zeros, fill rest with zeros
- Alternative: swap as you go

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def moveZeroes(nums):
    write = 0

    # Move all non-zeros to front
    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write] = nums[read]
            write += 1

    # Fill rest with zeros
    while write < len(nums):
        nums[write] = 0
        write += 1
```

**Optimized version (swap):**
```python
def moveZeroes(nums):
    write = 0

    for read in range(len(nums)):
        if nums[read] != 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1
```

---

### 6. LC 443: String Compression
**Difficulty:** Medium

**Problem:** Compress array of characters using counts.

**Approach:**
- Write pointer for compressed result
- Read pointer with grouping logic
- Count consecutive characters and write character + count

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def compress(chars):
    write = 0
    read = 0

    while read < len(chars):
        char = chars[read]
        count = 0

        # Count consecutive characters
        while read < len(chars) and chars[read] == char:
            read += 1
            count += 1

        # Write character
        chars[write] = char
        write += 1

        # Write count if > 1
        if count > 1:
            for digit in str(count):
                chars[write] = digit
                write += 1

    return write
```

---

### 7. LC 905: Sort Array By Parity
**Difficulty:** Easy

**Problem:** Move all even numbers before odd numbers.

**Approach:**
- Write pointer for even numbers
- Swap even numbers to front as found
- Simple partition logic

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def sortArrayByParity(nums):
    write = 0

    for read in range(len(nums)):
        if nums[read] % 2 == 0:
            nums[write], nums[read] = nums[read], nums[write]
            write += 1

    return nums
```

---

### 8. LC 2337: Move Pieces to Obtain a String
**Difficulty:** Medium

**Problem:** Check if you can transform start string to target with specific move rules.

**Approach:**
- Two pointers to skip underscores
- Validate L and R movement constraints
- Check if non-underscore characters match

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 9. LC 2938: Separate Black and White Balls
**Difficulty:** Medium

**Problem:** Minimum swaps to group all black balls together.

**Approach:**
- Count inversions or use partition logic
- Similar to sort by parity but with counting

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

## Additional Practice Problems

### 10. LC 88: Merge Sorted Array
**Difficulty:** Easy

**Why It's Good Practice:**
- In-place merging requires backward traversal
- Three pointers (two read, one write)
- Foundation for merge sort in-place

**Code:**
```python
def merge(nums1, m, nums2, n):
    p1, p2 = m - 1, n - 1
    write = m + n - 1

    while p2 >= 0:
        if p1 >= 0 and nums1[p1] > nums2[p2]:
            nums1[write] = nums1[p1]
            p1 -= 1
        else:
            nums1[write] = nums2[p2]
            p2 -= 1
        write -= 1
```

---

### 11. LC 189: Rotate Array
**Difficulty:** Medium

**Why It's Good Practice:**
- In-place rotation using reversals
- Combines multiple two-pointer operations
- Classic array manipulation

**Approach:**
```python
def rotate(nums, k):
    k %= len(nums)
    # Reverse entire array
    reverse(nums, 0, len(nums) - 1)
    # Reverse first k elements
    reverse(nums, 0, k - 1)
    # Reverse remaining elements
    reverse(nums, k, len(nums) - 1)

def reverse(nums, left, right):
    while left < right:
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
        right -= 1
```

---

### 12. LC 11: Container With Most Water
**Difficulty:** Medium

**Why It's Good Practice:**
- While primarily converging pointers, demonstrates decision making
- Greedy choice of which pointer to move
- Combines multiple concepts

---

## Common Pitfalls

1. **Not initializing write pointer correctly** - Should it start at 0 or 1? Depends on problem
2. **Modifying array while reading** - Be careful with indices after swaps
3. **Forgetting to fill remaining positions** - Like filling zeros after moving non-zeros
4. **Wrong condition for keeping elements** - Double-check the condition logic
5. **Off-by-one errors** - Especially when comparing with previous elements

## Tips and Tricks

1. **Visualize the process** - Draw array state at each step
2. **Write pointer meaning** - Always represents position for NEXT valid element
3. **Read all, write selectively** - Read pointer always advances, write is conditional
4. **Swap vs Copy** - Sometimes swapping is cleaner than copying
5. **Edge cases** - Empty array, single element, all same elements, all different

## Partitioning Strategies

### Two-way Partition (like Sort by Parity)
```python
def partition(arr, pivot):
    write = 0
    for read in range(len(arr)):
        if arr[read] < pivot:
            arr[write], arr[read] = arr[read], arr[write]
            write += 1
    return write
```

### Three-way Partition (like Dutch Flag)
```python
def three_way_partition(arr, pivot):
    low, mid, high = 0, 0, len(arr) - 1
    while mid <= high:
        if arr[mid] < pivot:
            arr[low], arr[mid] = arr[mid], arr[low]
            low += 1
            mid += 1
        elif arr[mid] == pivot:
            mid += 1
        else:
            arr[mid], arr[high] = arr[high], arr[mid]
            high -= 1
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Remove Duplicates | O(n) | O(1) |
| Remove Element | O(n) | O(1) |
| Move Elements | O(n) | O(1) |
| Two-way Partition | O(n) | O(1) |
| Three-way Partition | O(n) | O(1) |

## Related Patterns
- Pattern 1: Converging Two Pointers
- Pattern 85: Cyclic Sort
- Pattern 58: Sorting Based (Greedy)

---

**Previous Pattern:** [Pattern 3: Fixed Separation](../Pattern-03-Fixed-Separation/README.md)
**Next Pattern:** [Pattern 5: String Comparison with Backspaces](../Pattern-05-String-Comparison-Backspaces/README.md)
