# Pattern 71: Bitwise AND

## Overview
The Bitwise AND pattern uses the AND operation to extract, check, or manipulate specific bits in numbers. It's particularly useful for counting set bits, checking bit patterns, and calculating ranges. The AND operation only produces 1 when both bits are 1, making it perfect for masking and bit testing operations.

## Key Characteristics
- AND produces 1 only when both bits are 1: `1 & 1 = 1`, otherwise `0`
- Useful for masking: `num & mask` extracts specific bits
- Clearing bits: `num & ~mask` clears bits set in mask
- Testing bits: `num & (1 << i)` checks if i-th bit is set
- Time Complexity: O(n) or O(log n) depending on operation
- Space Complexity: O(1) - constant space

## When to Use This Pattern
- Counting number of set bits (1s) in binary representation
- Checking if a number is a power of 2
- Finding common bits across a range
- Hamming distance calculations
- Bit masking and extraction
- Power of two/four checks

## Template Code

```python
def count_set_bits(n):
    """
    Count number of 1s in binary representation
    """
    count = 0
    while n:
        count += n & 1  # Check if last bit is 1
        n >>= 1         # Right shift to check next bit
    return count

# Brian Kernighan's Algorithm (more efficient)
def count_set_bits_optimized(n):
    count = 0
    while n:
        n &= (n - 1)  # Remove rightmost set bit
        count += 1
    return count
```

```java
class Solution {
    public int countSetBits(int n) {
        int count = 0;
        while (n != 0) {
            count += n & 1;
            n >>= 1;
        }
        return count;
    }

    // Brian Kernighan's Algorithm
    public int countSetBitsOptimized(int n) {
        int count = 0;
        while (n != 0) {
            n &= (n - 1);
            count++;
        }
        return count;
    }
}
```

## Visual Representation

```
Counting set bits in 13 (binary: 1101):

Method 1: Check each bit
1101 & 1 = 1 (count = 1)
 110 & 1 = 0 (count = 1)
  11 & 1 = 1 (count = 2)
   1 & 1 = 1 (count = 3)

Method 2: Brian Kernighan (n & (n-1))
1101 & 1100 = 1100 (removed rightmost 1, count = 1)
1100 & 1011 = 1000 (removed rightmost 1, count = 2)
1000 & 0111 = 0000 (removed rightmost 1, count = 3)

Power of 2 check: n & (n-1) == 0
16: 10000 & 01111 = 0 ✓ (power of 2)
12: 01100 & 01011 = 01000 ✗ (not power of 2)
```

## Problems from Spreadsheet

### 1. LC 191: Number of 1 Bits
**Difficulty:** Easy

**Problem:** Count the number of 1 bits (Hamming weight) in an unsigned integer.

**Approach:**
- Method 1: Check each bit using `n & 1` and right shift
- Method 2: Brian Kernighan's algorithm - `n & (n-1)` removes rightmost 1
- Method 3: Use built-in functions (for quick solution)

**Time Complexity:** O(log n) or O(k) where k is number of set bits
**Space Complexity:** O(1)

**Code:**
```python
def hammingWeight(n):
    # Method 1: Check each bit
    count = 0
    while n:
        count += n & 1
        n >>= 1
    return count

# Method 2: Brian Kernighan's Algorithm (faster)
def hammingWeight(n):
    count = 0
    while n:
        n &= (n - 1)  # Remove rightmost 1
        count += 1
    return count

# Method 3: Using bin() function
def hammingWeight(n):
    return bin(n).count('1')
```

```java
public class Solution {
    // Method 1: Check each bit
    public int hammingWeight(int n) {
        int count = 0;
        while (n != 0) {
            count += n & 1;
            n >>>= 1;  // Unsigned right shift
        }
        return count;
    }

    // Method 2: Brian Kernighan
    public int hammingWeight(int n) {
        int count = 0;
        while (n != 0) {
            n &= (n - 1);
            count++;
        }
        return count;
    }
}
```

---

### 2. LC 231: Power of Two
**Difficulty:** Easy

**Problem:** Determine if an integer is a power of two.

**Approach:**
- Power of 2 has exactly one bit set: 1, 2, 4, 8, 16...
- Use `n & (n-1)` to remove the rightmost bit
- If result is 0 and n > 0, it's a power of 2
- Alternative: Check if bit count == 1

**Time Complexity:** O(1)
**Space Complexity:** O(1)

**Code:**
```python
def isPowerOfTwo(n):
    # n must be positive and have exactly one bit set
    return n > 0 and (n & (n - 1)) == 0

# Alternative: Using bit count
def isPowerOfTwo(n):
    return n > 0 and bin(n).count('1') == 1

# Explanation:
# Power of 2: 8 = 1000, 8-1 = 0111, 1000 & 0111 = 0000 ✓
# Not power: 6 = 0110, 6-1 = 0101, 0110 & 0101 = 0100 ✗
```

```java
public boolean isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

---

### 3. LC 477: Total Hamming Distance
**Difficulty:** Medium

**Problem:** Find the total Hamming distance between all pairs of numbers in an array.

**Approach:**
- Hamming distance = number of positions where bits differ
- Instead of comparing all pairs O(n²), analyze bit by bit
- For each bit position, count how many 0s and 1s
- Contribution of that bit = count(0s) × count(1s)
- Sum contributions from all 32 bit positions

**Time Complexity:** O(32n) = O(n)
**Space Complexity:** O(1)

**Code:**
```python
def totalHammingDistance(nums):
    total = 0

    # Check each of 32 bit positions
    for i in range(32):
        ones = 0

        # Count numbers with i-th bit set
        for num in nums:
            ones += (num >> i) & 1

        # Numbers with 0 at position i
        zeros = len(nums) - ones

        # Each 0-1 pair contributes 1 to distance
        total += ones * zeros

    return total

# Example: [4, 14, 2]
# Binary: [0100, 1110, 0010]
#
# Bit 0: [0,0,0] -> 0*3 = 0
# Bit 1: [0,1,1] -> 1*2 = 2
# Bit 2: [1,1,0] -> 2*1 = 2
# Bit 3: [0,1,0] -> 1*2 = 2
# Total: 6
```

```java
public int totalHammingDistance(int[] nums) {
    int total = 0;
    int n = nums.length;

    for (int i = 0; i < 32; i++) {
        int ones = 0;
        for (int num : nums) {
            ones += (num >> i) & 1;
        }
        total += ones * (n - ones);
    }

    return total;
}
```

---

## Additional Practice Problems

### 4. LC 201: Bitwise AND of Numbers Range
**Difficulty:** Medium

**Why It's Good Practice:**
- Advanced AND operation application
- Finding common prefix of binary numbers
- Understanding bit manipulation in ranges

**Code:**
```python
def rangeBitwiseAnd(left, right):
    # Method 1: Find common prefix
    shift = 0
    while left != right:
        left >>= 1
        right >>= 1
        shift += 1

    return left << shift

# Method 2: Remove rightmost bit from right until <= left
def rangeBitwiseAnd(left, right):
    while right > left:
        right &= (right - 1)  # Remove rightmost 1
    return right

# Explanation:
# Range [5,7]: 101, 110, 111
# Only common prefix 1-- matters
# All bits after differ, so AND = 100 = 4
```

---

### 5. LC 461: Hamming Distance
**Difficulty:** Easy

**Why It's Good Practice:**
- Basic application of XOR and AND
- Counting differing bits between two numbers
- Foundation for LC 477

**Code:**
```python
def hammingDistance(x, y):
    # XOR gives 1 where bits differ
    xor = x ^ y

    # Count set bits in XOR result
    count = 0
    while xor:
        count += xor & 1
        xor >>= 1

    return count

# Using Brian Kernighan
def hammingDistance(x, y):
    xor = x ^ y
    count = 0
    while xor:
        xor &= (xor - 1)
        count += 1
    return count

# One-liner
def hammingDistance(x, y):
    return bin(x ^ y).count('1')
```

---

### 6. LC 762: Prime Number of Set Bits
**Difficulty:** Easy

**Why It's Good Practice:**
- Combines bit counting with prime checking
- Practice using AND for bit manipulation
- Range-based problems

**Code:**
```python
def countPrimeSetBits(left, right):
    # Primes up to 20 (max bits in 10^6)
    primes = {2, 3, 5, 7, 11, 13, 17, 19}

    def count_bits(n):
        count = 0
        while n:
            n &= (n - 1)
            count += 1
        return count

    result = 0
    for num in range(left, right + 1):
        if count_bits(num) in primes:
            result += 1

    return result
```

---

## Common Pitfalls

1. **Infinite loops with signed integers:**
   ```python
   # Wrong: Can cause infinite loop with negative numbers
   while n != 0:
       n >>= 1  # In some languages, sign extends

   # Better: Use logical right shift or check positive
   while n > 0:
       n >>= 1
   ```

2. **Not handling negative numbers:**
   - In Java/C++, right shift can be arithmetic (sign extending)
   - Use `>>>` (unsigned right shift) in Java
   - Python handles this automatically

3. **Confusing AND with OR:**
   ```python
   # AND: Both bits must be 1
   # OR: At least one bit must be 1
   ```

4. **Off-by-one in bit positions:**
   - Bits are indexed 0 to 31 (for 32-bit integers)
   - Leftmost is bit 31, rightmost is bit 0

## Tips and Tricks

1. **Check if i-th bit is set:**
   ```python
   if num & (1 << i):
       # i-th bit is set
   ```

2. **Set i-th bit:**
   ```python
   num |= (1 << i)
   ```

3. **Clear i-th bit:**
   ```python
   num &= ~(1 << i)
   ```

4. **Toggle i-th bit:**
   ```python
   num ^= (1 << i)
   ```

5. **Get rightmost set bit:**
   ```python
   rightmost = num & -num
   ```

6. **Remove rightmost set bit:**
   ```python
   num &= (num - 1)  # Brian Kernighan
   ```

7. **Check if power of 2:**
   ```python
   is_power_of_2 = (num > 0) and (num & (num - 1)) == 0
   ```

8. **Count trailing zeros:**
   ```python
   # Number of zeros from right until first 1
   def count_trailing_zeros(n):
       if n == 0:
           return 32
       count = 0
       while (n & 1) == 0:
           n >>= 1
           count += 1
       return count
   ```

## Pattern Variations

### Bit Counting Pattern
```python
def count_set_bits(n):
    count = 0
    while n:
        n &= (n - 1)  # Remove rightmost 1
        count += 1
    return count
```

### Power of Two Pattern
```python
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0
```

### Bit Position Analysis
```python
def analyze_bits(nums):
    result = 0
    for i in range(32):
        ones = sum((num >> i) & 1 for num in nums)
        zeros = len(nums) - ones
        # Process based on problem requirements
    return result
```

### Range AND Pattern
```python
def range_and(left, right):
    shift = 0
    while left != right:
        left >>= 1
        right >>= 1
        shift += 1
    return left << shift
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Count Set Bits | O(log n) | O(1) | Check each bit |
| Brian Kernighan | O(k) | O(1) | k = number of set bits |
| Power of Two Check | O(1) | O(1) | Single operation |
| Hamming Distance | O(32) = O(1) | O(1) | Fixed 32 bits |
| Total Hamming Distance | O(32n) = O(n) | O(1) | n numbers, 32 bits each |
| Range AND | O(log n) | O(1) | Until numbers match |

## AND Operation Truth Table

```
A | B | A & B
--|---|------
0 | 0 |   0
0 | 1 |   0
1 | 0 |   0
1 | 1 |   1

Key insight: Output is 1 only when both inputs are 1
```

## Related Patterns
- Pattern 70: Bitwise XOR
- Pattern 72: Bitwise DP
- Pattern 73: Power of Two/Four Check
- Pattern 4: In-place Array Modification

---

**Previous Pattern:** [Pattern 70: Bitwise XOR](../Pattern-70-Bitwise-XOR/README.md)
**Next Pattern:** [Pattern 72: Bitwise DP](../Pattern-72-Bitwise-DP/README.md)
