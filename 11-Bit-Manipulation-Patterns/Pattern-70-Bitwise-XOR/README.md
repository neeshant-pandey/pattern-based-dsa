# Pattern 70: Bitwise XOR

## Overview
The Bitwise XOR pattern leverages the unique properties of the XOR (exclusive OR) operation to solve problems involving finding unique elements, missing numbers, and pairs. XOR has powerful mathematical properties that make it ideal for cancellation-based algorithms where pairs of identical values can be eliminated.

## Key Characteristics
- XOR of two same numbers is 0: `a ^ a = 0`
- XOR of any number with 0 is the number itself: `a ^ 0 = a`
- XOR is commutative and associative: `a ^ b = b ^ a` and `(a ^ b) ^ c = a ^ (b ^ c)`
- XOR is self-inverse: `a ^ b ^ b = a`
- Time Complexity: O(n) for single pass operations
- Space Complexity: O(1) - constant space

## When to Use This Pattern
- Finding a single unique element when all others appear in pairs
- Finding missing or duplicate numbers in arrays
- Detecting differences between two objects
- Swapping values without extra space
- Problems involving "appearing once" or "appearing twice"
- When you need to cancel out paired values

## Template Code

```python
def xor_pattern(arr):
    """
    Template for XOR-based solutions
    """
    result = 0

    for num in arr:
        result ^= num

    return result

# Example: Find single number where others appear twice
# [4, 1, 2, 1, 2] -> 4 ^ 1 ^ 2 ^ 1 ^ 2 = 4
```

```java
class Solution {
    public int xorPattern(int[] arr) {
        int result = 0;

        for (int num : arr) {
            result ^= num;
        }

        return result;
    }
}
```

## Visual Representation

```
Finding single number in [4, 1, 2, 1, 2]:

XOR Properties:
- 1 ^ 1 = 0 (pairs cancel out)
- 2 ^ 2 = 0 (pairs cancel out)
- 4 ^ 0 = 4 (unique element remains)

Step by step:
  4 ^ 1 = 0100 ^ 0001 = 0101
  0101 ^ 2 = 0101 ^ 0010 = 0111
  0111 ^ 1 = 0111 ^ 0001 = 0110
  0110 ^ 2 = 0110 ^ 0010 = 0100 = 4

Result: 4
```

## Problems from Spreadsheet

### 1. LC 136: Single Number
**Difficulty:** Easy

**Problem:** Find the element that appears once when all others appear twice.

**Approach:**
- XOR all elements together
- Pairs cancel out to 0
- Only unique element remains
- Works because XOR is commutative and associative

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def singleNumber(nums):
    result = 0
    for num in nums:
        result ^= num
    return result

# Alternative one-liner
def singleNumber(nums):
    from functools import reduce
    import operator
    return reduce(operator.xor, nums, 0)
```

---

### 2. LC 137: Single Number II
**Difficulty:** Medium

**Problem:** Find the element that appears once when all others appear three times.

**Approach:**
- Can't use simple XOR since elements appear 3 times
- Count bits at each position
- If bit count % 3 != 0, that bit belongs to unique number
- Alternative: Use two variables to track bit states

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def singleNumber(nums):
    # Method 1: Bit counting
    result = 0
    for i in range(32):
        bit_sum = 0
        for num in nums:
            bit_sum += (num >> i) & 1

        # If bit appears in unique number
        if bit_sum % 3 != 0:
            if i == 31:  # Handle negative numbers
                result -= (1 << i)
            else:
                result |= (1 << i)

    return result

# Method 2: State machine (ones, twos)
def singleNumber(nums):
    ones, twos = 0, 0

    for num in nums:
        # Add to ones if not in twos
        ones = (ones ^ num) & ~twos
        # Add to twos if was in ones
        twos = (twos ^ num) & ~ones

    return ones
```

---

### 3. LC 268: Missing Number
**Difficulty:** Easy

**Problem:** Find the missing number in array containing n distinct numbers from 0 to n.

**Approach:**
- XOR all array elements with all numbers from 0 to n
- Pairs cancel out, missing number remains
- Alternative: Use sum formula or index XOR

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def missingNumber(nums):
    # Method 1: XOR with indices
    result = len(nums)  # Start with n
    for i, num in enumerate(nums):
        result ^= i ^ num
    return result

# Method 2: XOR all expected with all actual
def missingNumber(nums):
    xor = 0
    for i in range(len(nums) + 1):
        xor ^= i
    for num in nums:
        xor ^= num
    return xor

# Method 3: Using sum (simpler but may overflow)
def missingNumber(nums):
    n = len(nums)
    expected_sum = n * (n + 1) // 2
    actual_sum = sum(nums)
    return expected_sum - actual_sum
```

---

### 4. LC 389: Find the Difference
**Difficulty:** Easy

**Problem:** Find the extra character added to string t (t is s with one random character added).

**Approach:**
- XOR all characters from both strings
- Pairs cancel out, extra character remains
- Same concept as finding single number

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def findTheDifference(s, t):
    result = 0

    # XOR all characters in s
    for char in s:
        result ^= ord(char)

    # XOR all characters in t
    for char in t:
        result ^= ord(char)

    return chr(result)

# Alternative using Counter
def findTheDifference(s, t):
    from collections import Counter
    return list((Counter(t) - Counter(s)).keys())[0]

# One-liner with XOR
def findTheDifference(s, t):
    from functools import reduce
    import operator
    return chr(reduce(operator.xor, map(ord, s + t), 0))
```

---

## Additional Practice Problems

### 5. LC 260: Single Number III
**Difficulty:** Medium

**Why It's Good Practice:**
- Advanced XOR technique with bit manipulation
- Two unique numbers instead of one
- Requires understanding of rightmost set bit

**Code:**
```python
def singleNumber(nums):
    # XOR all numbers - result is XOR of two unique numbers
    xor = 0
    for num in nums:
        xor ^= num

    # Find rightmost set bit (where two numbers differ)
    rightmost_bit = xor & -xor

    # Partition numbers into two groups based on this bit
    num1, num2 = 0, 0
    for num in nums:
        if num & rightmost_bit:
            num1 ^= num
        else:
            num2 ^= num

    return [num1, num2]
```

---

### 6. LC 645: Set Mismatch
**Difficulty:** Easy

**Why It's Good Practice:**
- Combines XOR with other techniques
- Finding both duplicate and missing number
- Good for understanding XOR limitations

**Code:**
```python
def findErrorNums(nums):
    n = len(nums)

    # Method 1: Using set
    duplicate = sum(nums) - sum(set(nums))
    missing = n * (n + 1) // 2 - sum(set(nums))
    return [duplicate, missing]

# Method 2: XOR approach
def findErrorNums(nums):
    n = len(nums)
    xor = 0

    # XOR all numbers and indices
    for i in range(1, n + 1):
        xor ^= i
    for num in nums:
        xor ^= num

    # Find the duplicate
    duplicate = -1
    for num in nums:
        idx = abs(num) - 1
        if nums[idx] < 0:
            duplicate = abs(num)
        else:
            nums[idx] = -nums[idx]

    missing = xor ^ duplicate
    return [duplicate, missing]
```

---

### 7. LC 1720: Decode XORed Array
**Difficulty:** Easy

**Why It's Good Practice:**
- Understanding XOR encoding/decoding
- Demonstrates XOR inverse property
- Building arrays using XOR

**Code:**
```python
def decode(encoded, first):
    result = [first]

    for num in encoded:
        # encoded[i] = arr[i] ^ arr[i+1]
        # Therefore: arr[i+1] = encoded[i] ^ arr[i]
        result.append(result[-1] ^ num)

    return result
```

---

## Common Pitfalls

1. **Forgetting XOR properties:**
   - Not understanding that `a ^ a = 0` and `a ^ 0 = a`
   - Applying XOR to problems where elements appear 3+ times without modification

2. **Integer overflow concerns:**
   - XOR doesn't have overflow issues like addition
   - But be careful when converting between operations

3. **Signed integers:**
   - In languages with signed integers, be careful with negative numbers
   - Python handles this automatically, but Java/C++ need care

4. **Not considering edge cases:**
   - Empty arrays
   - Single element arrays
   - All same elements

## Tips and Tricks

1. **XOR swap without temp variable:**
   ```python
   a = a ^ b
   b = a ^ b  # Now b = original a
   a = a ^ b  # Now a = original b
   ```

2. **Finding rightmost set bit:**
   ```python
   rightmost_bit = num & -num
   # Works because -num is 2's complement
   ```

3. **Toggling specific bits:**
   ```python
   # Toggle i-th bit
   num ^= (1 << i)
   ```

4. **Checking if two numbers have opposite signs:**
   ```python
   if (a ^ b) < 0:  # Different signs
       # a and b have opposite signs
   ```

5. **Combining with other techniques:**
   - XOR + HashMap for tracking
   - XOR + Bit counting for multiple appearances
   - XOR + Partitioning for multiple unique elements

## Pattern Variations

### Basic XOR Pattern
```python
# Find unique element when others appear twice
def findUnique(arr):
    result = 0
    for num in arr:
        result ^= num
    return result
```

### XOR with Bit Counting
```python
# Handle elements appearing 3 times
def findUnique3Times(arr):
    result = 0
    for i in range(32):
        bit_sum = sum((num >> i) & 1 for num in arr)
        if bit_sum % 3:
            result |= (1 << i)
    return result
```

### XOR with Partitioning
```python
# Find two unique elements
def findTwoUnique(arr):
    xor = 0
    for num in arr:
        xor ^= num

    # Partition based on rightmost set bit
    diff_bit = xor & -xor
    num1 = num2 = 0

    for num in arr:
        if num & diff_bit:
            num1 ^= num
        else:
            num2 ^= num

    return [num1, num2]
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Basic XOR | O(n) | O(1) | Single pass |
| XOR with Bit Counting | O(32n) = O(n) | O(1) | 32 bits fixed |
| XOR with Partition | O(n) | O(1) | Two passes |
| XOR Encoding/Decoding | O(n) | O(n) | For result array |

## XOR Truth Table

```
A | B | A ^ B
--|---|------
0 | 0 |   0
0 | 1 |   1
1 | 0 |   1
1 | 1 |   0

Key insight: Output is 1 when inputs differ
```

## Related Patterns
- Pattern 71: Bitwise AND
- Pattern 72: Bitwise DP
- Pattern 85: Cyclic Sort (for finding missing/duplicate)
- Pattern 4: In-place Array Modification

---

**Next Pattern:** [Pattern 71: Bitwise AND](../Pattern-71-Bitwise-AND/README.md)
