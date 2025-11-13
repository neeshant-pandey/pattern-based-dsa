# Pattern 82: Product Except Self

## Overview
The Product Except Self pattern calculates the product of all array elements except the current one, without using division and in O(n) time. This pattern uses left and right product arrays (or optimizes to single array) to build the result efficiently.

## Key Characteristics
- Cannot use division operator
- Must run in O(n) time
- Can optimize to O(1) extra space
- Uses prefix and suffix products
- Time Complexity: O(n)
- Space Complexity: O(1) excluding output

## Template Code

```python
def productExceptSelf(nums):
    """
    Calculate product except self without division
    """
    n = len(nums)
    result = [1] * n

    # Left products
    left = 1
    for i in range(n):
        result[i] = left
        left *= nums[i]

    # Right products
    right = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right
        right *= nums[i]

    return result
```

## Problems from Spreadsheet

### LC 238: Product of Array Except Self

**Problem:** Return array where output[i] equals product of all elements except nums[i].

**Approach:**
- Left pass: product of all elements to the left
- Right pass: product of all elements to the right
- Combine both

**Time:** O(n) **Space:** O(1)

```python
def productExceptSelf(nums):
    n = len(nums)
    result = [1] * n

    # Left products
    for i in range(1, n):
        result[i] = result[i - 1] * nums[i - 1]

    # Right products (combined with result)
    right = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right
        right *= nums[i]

    return result
```

### LC 845: Longest Mountain in Array

**Problem:** Find longest mountain subarray (strictly increasing then strictly decreasing).

**Approach:**
- For each peak, expand left and right
- Or use two passes: count increases and decreases

**Time:** O(n) **Space:** O(1)

```python
def longestMountain(arr):
    n = len(arr)
    if n < 3:
        return 0

    max_length = 0

    for i in range(1, n - 1):
        if arr[i] > arr[i - 1] and arr[i] > arr[i + 1]:
            # Found peak
            left = right = i

            while left > 0 and arr[left - 1] < arr[left]:
                left -= 1

            while right < n - 1 and arr[right] > arr[right + 1]:
                right += 1

            max_length = max(max_length, right - left + 1)

    return max_length
```

### LC 2483: Minimum Penalty for a Shop

**Problem:** Find minimum penalty hour to close shop.

**Approach:**
- Track prefix sums of customers (Y) and non-customers (N)
- Calculate penalty for each hour

**Time:** O(n) **Space:** O(1)

```python
def bestClosingTime(customers):
    penalty = customers.count('Y')  # Close at 0
    min_penalty = penalty
    best_hour = 0

    for i in range(len(customers)):
        if customers[i] == 'Y':
            penalty -= 1
        else:
            penalty += 1

        if penalty < min_penalty:
            min_penalty = penalty
            best_hour = i + 1

    return best_hour
```

## Related Patterns
- Prefix sum patterns
- Pattern 83: Plus One (Carry)

---

**Previous:** [Pattern 81: Set Matrix Zeroes](../Pattern-81-Set-Matrix-Zeroes/README.md)
**Next:** [Pattern 83: Plus One (Carry)](../Pattern-83-Plus-One-Carry/README.md)
