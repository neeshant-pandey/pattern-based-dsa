# Pattern 85: Cyclic Sort

## Overview
The Cyclic Sort pattern sorts arrays containing numbers in a given range by placing each number at its correct index. This works when array contains n numbers from range [1, n] or [0, n-1]. It's particularly useful for finding missing, duplicate, or misplaced numbers.

## Key Characteristics
- Numbers in range [1, n] or [0, n-1]
- Each number placed at index (num - 1) or (num)
- In-place sorting
- Useful for finding missing/duplicate numbers
- Time Complexity: O(n)
- Space Complexity: O(1)

## Template Code

```python
def cyclic_sort(nums):
    """
    Sort array where nums[i] should be at index nums[i]-1
    """
    i = 0
    while i < len(nums):
        correct_idx = nums[i] - 1
        if nums[i] != nums[correct_idx]:
            nums[i], nums[correct_idx] = nums[correct_idx], nums[i]
        else:
            i += 1
    return nums
```

## Problems from Spreadsheet

### LC 41: First Missing Positive

**Problem:** Find smallest missing positive integer.

**Approach:**
- Place each number at index (num - 1)
- Find first index where nums[i] != i + 1

**Time:** O(n) **Space:** O(1)

```python
def firstMissingPositive(nums):
    n = len(nums)

    # Place numbers at correct positions
    i = 0
    while i < n:
        correct_idx = nums[i] - 1
        if 0 < nums[i] <= n and nums[i] != nums[correct_idx]:
            nums[i], nums[correct_idx] = nums[correct_idx], nums[i]
        else:
            i += 1

    # Find first missing
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1

    return n + 1
```

### LC 268: Missing Number

**Problem:** Find missing number in array [0, n].

**Approach:**
- Use cyclic sort or XOR
- Place at index equal to value

**Time:** O(n) **Space:** O(1)

```python
def missingNumber(nums):
    i = 0
    n = len(nums)

    while i < n:
        correct_idx = nums[i]
        if correct_idx < n and nums[i] != nums[correct_idx]:
            nums[i], nums[correct_idx] = nums[correct_idx], nums[i]
        else:
            i += 1

    for i in range(n):
        if nums[i] != i:
            return i

    return n
```

### LC 287: Find the Duplicate Number

**Problem:** Find duplicate in array of n+1 integers where each is in [1, n].

**Approach:**
- Treat as cycle detection (Floyd's algorithm)
- Or use cyclic sort concept

**Time:** O(n) **Space:** O(1)

```python
def findDuplicate(nums):
    # Floyd's cycle detection
    slow = fast = nums[0]

    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break

    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow
```

### LC 442: Find All Duplicates

**Problem:** Find all duplicates in array where values are in [1, n].

**Approach:**
- Use indices as hash
- Mark visited by negating

**Time:** O(n) **Space:** O(1)

```python
def findDuplicates(nums):
    result = []

    for num in nums:
        idx = abs(num) - 1
        if nums[idx] < 0:
            result.append(abs(num))
        else:
            nums[idx] = -nums[idx]

    return result
```

### LC 448: Find All Numbers Disappeared

**Problem:** Find all numbers in [1, n] that don't appear.

**Approach:**
- Mark present numbers by negating
- Collect positive indices

**Time:** O(n) **Space:** O(1)

```python
def findDisappearedNumbers(nums):
    # Mark present numbers
    for num in nums:
        idx = abs(num) - 1
        nums[idx] = -abs(nums[idx])

    # Find missing
    return [i + 1 for i in range(len(nums)) if nums[i] > 0]
```

## Related Patterns
- Pattern 70: Bitwise XOR (for finding missing)
- Pattern 2: Fast & Slow Pointers (for cycle detection)

---

**Previous:** [Pattern 84: Merge Sorted Array](../Pattern-84-Merge-Sorted-Array/README.md)
