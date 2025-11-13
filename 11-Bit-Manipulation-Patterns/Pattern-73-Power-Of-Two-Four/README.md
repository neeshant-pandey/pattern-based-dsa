# Pattern 73: Power of Two/Four Check

## Overview
The Power of Two/Four Check pattern uses bit manipulation properties to efficiently determine if a number is a power of 2 or 4. Powers of 2 have exactly one bit set in their binary representation, which allows for elegant O(1) checks using bitwise operations. This pattern extends to powers of 4, which have additional constraints on bit positions.

## Key Characteristics
- Power of 2: exactly one bit set (1, 2, 4, 8, 16, ...)
- Check using: `n > 0 && (n & (n-1)) == 0`
- Power of 4: power of 2 AND bit is at even position
- Can also check using modulo properties
- Time Complexity: O(1)
- Space Complexity: O(1)

## When to Use This Pattern
- Determining if a number is a power of 2 or 4
- Validating array sizes for certain algorithms (FFT, binary trees)
- Checking if a number can be represented as 2^k or 4^k
- Bit position validation
- Perfect binary tree checks
- Memory allocation size validation

## Template Code

```python
def is_power_of_two(n):
    """
    Check if n is a power of 2
    """
    return n > 0 and (n & (n - 1)) == 0

def is_power_of_four(n):
    """
    Check if n is a power of 4
    """
    # Method 1: Power of 2 + check bit position
    return n > 0 and (n & (n - 1)) == 0 and (n & 0x55555555) != 0

    # Method 2: Power of 2 + modulo 3
    # return n > 0 and (n & (n - 1)) == 0 and n % 3 == 1
```

```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }

    public boolean isPowerOfFour(int n) {
        // Method 1: Bit position check
        return n > 0 && (n & (n - 1)) == 0 && (n & 0x55555555) != 0;

        // Method 2: Modulo check
        // return n > 0 && (n & (n - 1)) == 0 && n % 3 == 1;
    }
}
```

## Visual Representation

```
Powers of 2 (binary):
  1: 0000 0001 (2^0)
  2: 0000 0010 (2^1)
  4: 0000 0100 (2^2)
  8: 0000 1000 (2^3)
 16: 0001 0000 (2^4)

Notice: Exactly ONE bit is set

Check using n & (n-1):
  8: 0000 1000
  7: 0000 0111
8&7: 0000 0000 = 0 ✓ (power of 2)

 6: 0000 0110
 5: 0000 0101
6&5: 0000 0100 ≠ 0 ✗ (not power of 2)

Powers of 4 (binary):
  1: 0000 0001 (4^0) - bit at position 0 (even)
  4: 0000 0100 (4^1) - bit at position 2 (even)
 16: 0001 0000 (4^2) - bit at position 4 (even)
 64: 0100 0000 (4^3) - bit at position 6 (even)

Pattern: Bit is always at EVEN position (0, 2, 4, 6, ...)

Mask for even positions: 0x55555555 = 0101 0101 ... 0101
Only powers of 4 have bit at even position
```

## Problems from Spreadsheet

### 1. LC 231: Power of Two
**Difficulty:** Easy

**Problem:** Determine if an integer n is a power of two.

**Approach:**
- Power of 2 has exactly one bit set
- Use `n & (n-1)` to remove the rightmost bit
- If result is 0 and n > 0, it's a power of 2
- Alternative: count bits and check if count == 1

**Time Complexity:** O(1)
**Space Complexity:** O(1)

**Code:**
```python
def isPowerOfTwo(n):
    # Method 1: Bit manipulation (fastest)
    return n > 0 and (n & (n - 1)) == 0

# Method 2: Bit count
def isPowerOfTwo(n):
    return n > 0 and bin(n).count('1') == 1

# Method 3: Using log (less reliable due to floating point)
def isPowerOfTwo(n):
    import math
    if n <= 0:
        return False
    log_val = math.log2(n)
    return log_val == int(log_val)

# Method 4: Iterative division
def isPowerOfTwo(n):
    if n <= 0:
        return False
    while n % 2 == 0:
        n //= 2
    return n == 1

# Why n & (n-1) works:
# Powers of 2: 1, 10, 100, 1000 in binary
# n-1:         0,  1,  11,  111 in binary
# n & (n-1):   0,  0,   0,    0 (always 0 for powers of 2)
```

```java
public boolean isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

---

### 2. LC 342: Power of Four
**Difficulty:** Easy

**Problem:** Determine if an integer n is a power of four.

**Approach:**
- Must be a power of 2 first
- Additional constraint: bit must be at even position (0, 2, 4, 6, ...)
- Method 1: Use mask 0x55555555 (bits at even positions)
- Method 2: Powers of 4 satisfy `n % 3 == 1`

**Time Complexity:** O(1)
**Space Complexity:** O(1)

**Code:**
```python
def isPowerOfFour(n):
    # Method 1: Bit position check
    # 0x55555555 in binary: 01010101010101010101010101010101
    # Has 1s only at even positions (0, 2, 4, 6, ...)
    return n > 0 and (n & (n - 1)) == 0 and (n & 0x55555555) != 0

# Method 2: Modulo property
# Powers of 4: 1, 4, 16, 64, 256...
# 1 % 3 = 1, 4 % 3 = 1, 16 % 3 = 1, 64 % 3 = 1
# This is because 4^k = (3+1)^k ≡ 1 (mod 3)
def isPowerOfFour(n):
    return n > 0 and (n & (n - 1)) == 0 and n % 3 == 1

# Method 3: Check bit position explicitly
def isPowerOfFour(n):
    if n <= 0 or (n & (n - 1)) != 0:
        return False

    # Count trailing zeros - should be even
    count = 0
    while n > 1:
        n >>= 1
        count += 1

    return count % 2 == 0

# Why powers of 4 are at even positions:
# 4^0 = 1   = 2^0  -> position 0
# 4^1 = 4   = 2^2  -> position 2
# 4^2 = 16  = 2^4  -> position 4
# 4^3 = 64  = 2^6  -> position 6
```

```java
public boolean isPowerOfFour(int n) {
    // Method 1: Bit mask
    return n > 0 && (n & (n - 1)) == 0 && (n & 0x55555555) != 0;

    // Method 2: Modulo
    // return n > 0 && (n & (n - 1)) == 0 && n % 3 == 1;
}
```

---

## Additional Practice Problems

### 3. LC 326: Power of Three
**Difficulty:** Easy

**Why It's Good Practice:**
- Similar concept but can't use bit manipulation directly
- Shows limitations of bit manipulation for non-power-of-2 bases
- Multiple solution approaches

**Code:**
```python
def isPowerOfThree(n):
    # Method 1: Iterative division
    if n <= 0:
        return False
    while n % 3 == 0:
        n //= 3
    return n == 1

# Method 2: Using maximum power of 3 in 32-bit integer
# 3^19 = 1162261467 is the largest power of 3 in 32-bit int
def isPowerOfThree(n):
    return n > 0 and 1162261467 % n == 0

# Method 3: Logarithm
def isPowerOfThree(n):
    import math
    if n <= 0:
        return False
    log_val = math.log(n, 3)
    return abs(log_val - round(log_val)) < 1e-10
```

---

### 4. LC 869: Reordered Power of 2
**Difficulty:** Medium

**Why It's Good Practice:**
- Combines power checking with permutation
- Creative use of digit counting
- Alternative to brute force

**Code:**
```python
def reorderedPowerOf2(n):
    from collections import Counter

    # Count digits in n
    count_n = Counter(str(n))

    # Check all powers of 2 up to 10^9
    for i in range(30):  # 2^29 < 10^9 < 2^30
        power_of_2 = 1 << i
        if Counter(str(power_of_2)) == count_n:
            return True

    return False

# Alternative: Generate permutations (less efficient)
def reorderedPowerOf2(n):
    from itertools import permutations

    def is_power_of_two(num):
        return num > 0 and (num & (num - 1)) == 0

    digits = str(n)
    for perm in set(permutations(digits)):
        # Skip leading zeros
        if perm[0] != '0':
            num = int(''.join(perm))
            if is_power_of_two(num):
                return True

    return False
```

---

## Common Pitfalls

1. **Forgetting to check n > 0:**
   ```python
   # Wrong: Negative numbers and 0
   return (n & (n - 1)) == 0  # -2147483648 passes this!

   # Correct
   return n > 0 and (n & (n - 1)) == 0
   ```

2. **Integer overflow in other languages:**
   - In Python, integers can be arbitrary size
   - In Java/C++, be careful with `1 << 31` (negative in signed int)

3. **Confusing power of 2 vs power of 4:**
   ```python
   # Power of 2: just check one bit set
   # Power of 4: one bit set AND at even position
   ```

4. **Using == instead of != for mask check:**
   ```python
   # Wrong
   (n & 0x55555555) == 0  # This checks if NOT at even position

   # Correct
   (n & 0x55555555) != 0  # This checks if at even position
   ```

## Tips and Tricks

1. **Quick power of 2 check:**
   ```python
   is_pow2 = lambda n: n > 0 and not (n & (n - 1))
   ```

2. **Find next power of 2:**
   ```python
   def next_power_of_2(n):
       if n <= 1:
           return 1
       n -= 1
       n |= n >> 1
       n |= n >> 2
       n |= n >> 4
       n |= n >> 8
       n |= n >> 16
       return n + 1
   ```

3. **Find previous power of 2:**
   ```python
   def prev_power_of_2(n):
       if n <= 0:
           return 0
       n |= n >> 1
       n |= n >> 2
       n |= n >> 4
       n |= n >> 8
       n |= n >> 16
       return n - (n >> 1)
   ```

4. **Check if power of 2^k:**
   ```python
   def is_power_of_2k(n, k):
       if n <= 0 or (n & (n - 1)) != 0:
           return False
       # Check if bit position is divisible by k
       pos = (n & -n).bit_length() - 1
       return pos % k == 0
   ```

5. **Understanding the mask 0x55555555:**
   ```
   0x55555555 = 0101 0101 0101 0101 0101 0101 0101 0101
   Even positions: 0, 2, 4, 6, 8, ... have 1s
   Odd positions: 1, 3, 5, 7, 9, ... have 0s
   ```

6. **Why powers of 4 satisfy n % 3 == 1:**
   ```
   4 = 3 + 1, so 4 ≡ 1 (mod 3)
   4^k ≡ 1^k ≡ 1 (mod 3)
   Therefore, any power of 4 has remainder 1 when divided by 3
   ```

## Pattern Variations

### Basic Power of 2 Check
```python
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0
```

### Power of 4 Check (Bit Position)
```python
def is_power_of_four(n):
    return n > 0 and (n & (n - 1)) == 0 and (n & 0x55555555) != 0
```

### Power of 4 Check (Modulo)
```python
def is_power_of_four(n):
    return n > 0 and (n & (n - 1)) == 0 and n % 3 == 1
```

### Power of Any Base (Non-bit manipulation)
```python
def is_power_of_k(n, k):
    if n <= 0:
        return False
    while n % k == 0:
        n //= k
    return n == 1
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Power of 2 Check | O(1) | O(1) | Single bit operation |
| Power of 4 Check | O(1) | O(1) | Two bit operations |
| Power of k Check | O(log n) | O(1) | Iterative division |
| Next Power of 2 | O(1) | O(1) | Fixed shifts |

## Binary Patterns

```
Powers of 2:
2^0  =    1 = 0000 0001
2^1  =    2 = 0000 0010
2^2  =    4 = 0000 0100
2^3  =    8 = 0000 1000
2^4  =   16 = 0001 0000

Powers of 4:
4^0  =    1 = 0000 0001 (bit 0)
4^1  =    4 = 0000 0100 (bit 2)
4^2  =   16 = 0001 0000 (bit 4)
4^3  =   64 = 0100 0000 (bit 6)

n & (n-1) for powers:
8 & 7   = 1000 & 0111 = 0000
16 & 15 = 10000 & 01111 = 00000
```

## Related Patterns
- Pattern 70: Bitwise XOR
- Pattern 71: Bitwise AND
- Pattern 72: Bitwise DP
- Mathematical patterns for exponentiation

---

**Previous Pattern:** [Pattern 72: Bitwise DP](../Pattern-72-Bitwise-DP/README.md)
