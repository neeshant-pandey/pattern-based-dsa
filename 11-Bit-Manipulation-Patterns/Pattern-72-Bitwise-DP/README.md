# Pattern 72: Bitwise DP

## Overview
The Bitwise DP pattern combines bit manipulation with dynamic programming to solve problems involving counting bits, subsets, or state compression. It leverages the relationship between consecutive numbers' binary representations to build solutions efficiently, often using previously computed results.

## Key Characteristics
- Combines bit manipulation with dynamic programming
- Often builds on previous results: `dp[i]` uses `dp[i >> 1]` or `dp[i & (i-1)]`
- Useful for counting bits in ranges
- State compression using bitmasks
- Time Complexity: O(n) for counting problems, O(2^n × n) for subset problems
- Space Complexity: O(n) for memoization array

## When to Use This Pattern
- Counting set bits for multiple numbers efficiently
- Problems involving binary representation analysis
- Subset enumeration with constraints
- State-based dynamic programming with bitmasks
- When you need to count bits in range [0, n]
- Problems asking for "number of 1s" across multiple values

## Template Code

```python
def count_bits_dp(n):
    """
    Count bits for all numbers from 0 to n using DP
    """
    dp = [0] * (n + 1)

    for i in range(1, n + 1):
        # Method 1: dp[i] = dp[i >> 1] + (i & 1)
        # Shift right and add the last bit

        # Method 2: dp[i] = dp[i & (i-1)] + 1
        # Remove last bit and add 1

        dp[i] = dp[i >> 1] + (i & 1)

    return dp
```

```java
class Solution {
    public int[] countBits(int n) {
        int[] dp = new int[n + 1];

        for (int i = 1; i <= n; i++) {
            dp[i] = dp[i >> 1] + (i & 1);
        }

        return dp;
    }
}
```

## Visual Representation

```
Counting bits from 0 to 7 using DP:

Number | Binary | Bits | DP Calculation
-------|--------|------|----------------
   0   |  000   |  0   | Base case
   1   |  001   |  1   | dp[1] = dp[0] + 1 = 1
   2   |  010   |  1   | dp[2] = dp[1] + 0 = 1
   3   |  011   |  2   | dp[3] = dp[1] + 1 = 2
   4   |  100   |  1   | dp[4] = dp[2] + 0 = 1
   5   |  101   |  2   | dp[5] = dp[2] + 1 = 2
   6   |  110   |  2   | dp[6] = dp[3] + 0 = 2
   7   |  111   |  3   | dp[7] = dp[3] + 1 = 3

Pattern: dp[i] = dp[i >> 1] + (i & 1)
         (shift right)  (last bit)
```

## Problems from Spreadsheet

### 1. LC 338: Counting Bits
**Difficulty:** Easy

**Problem:** Return an array where arr[i] is the number of 1s in binary representation of i.

**Approach:**
- Use DP to build on previous results
- Method 1: `dp[i] = dp[i >> 1] + (i & 1)` - shift right and add last bit
- Method 2: `dp[i] = dp[i & (i-1)] + 1` - remove last bit and add 1
- Both methods reuse previously computed values

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def countBits(n):
    # Method 1: Using right shift
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i >> 1] + (i & 1)
    return dp

# Method 2: Using Brian Kernighan pattern
def countBits(n):
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i & (i - 1)] + 1
    return dp

# Method 3: Using last set bit pattern
def countBits(n):
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i // 2] + (i % 2)
    return dp

# Explanation of Method 1:
# i = 6 (110)
# i >> 1 = 3 (11)
# dp[6] = dp[3] + (6 & 1) = 2 + 0 = 2
```

```java
public int[] countBits(int n) {
    int[] dp = new int[n + 1];

    for (int i = 1; i <= n; i++) {
        // Method 1: Right shift
        dp[i] = dp[i >> 1] + (i & 1);

        // Method 2: Brian Kernighan
        // dp[i] = dp[i & (i - 1)] + 1;
    }

    return dp;
}
```

---

### 2. LC 1494: Parallel Courses II
**Difficulty:** Hard

**Problem:** Find minimum semesters needed to complete courses with prerequisites (bitmask DP).

**Approach:**
- Use bitmask to represent which courses are completed
- Each state is a subset of courses
- DP[mask] = minimum semesters to complete courses in mask
- Try all valid subsets of remaining courses
- Transition: choose courses with no pending prerequisites

**Time Complexity:** O(2^n × n)
**Space Complexity:** O(2^n)

**Code:**
```python
def minNumberOfSemesters(n, relations, k):
    # Precompute prerequisites for each course (as bitmask)
    prereq = [0] * n
    for prev, curr in relations:
        prereq[curr - 1] |= (1 << (prev - 1))

    # dp[mask] = min semesters to complete courses in mask
    dp = [float('inf')] * (1 << n)
    dp[0] = 0

    for mask in range(1 << n):
        if dp[mask] == float('inf'):
            continue

        # Find courses that can be taken (prerequisites met)
        can_take = 0
        for i in range(n):
            # Course i not taken yet and prerequisites satisfied
            if not (mask & (1 << i)) and (prereq[i] & mask) == prereq[i]:
                can_take |= (1 << i)

        # Try all subsets of can_take with at most k courses
        subset = can_take
        while subset:
            if bin(subset).count('1') <= k:
                dp[mask | subset] = min(dp[mask | subset], dp[mask] + 1)
            subset = (subset - 1) & can_take

    return dp[(1 << n) - 1]
```

---

### 3. LC 1442: Count Triplets That Can Form Two Arrays of Equal XOR
**Difficulty:** Medium

**Problem:** Count triplets (i, j, k) where XOR of arr[i..j-1] equals XOR of arr[j..k].

**Approach:**
- If XOR of arr[i..j-1] == XOR of arr[j..k], then XOR of arr[i..k] == 0
- Use prefix XOR to compute XOR of any subarray
- For each pair (i, k), if prefix[i] == prefix[k+1], count valid j values
- Number of valid j values = k - i

**Time Complexity:** O(n²)
**Space Complexity:** O(n)

**Code:**
```python
def countTriplets(arr):
    # Method 1: Prefix XOR with O(n²)
    n = len(arr)
    prefix = [0]
    for num in arr:
        prefix.append(prefix[-1] ^ num)

    count = 0
    for i in range(n):
        for k in range(i + 1, n):
            # If prefix[i] == prefix[k+1], XOR from i to k is 0
            if prefix[i] == prefix[k + 1]:
                # Any j in (i, k] works
                count += k - i

    return count

# Method 2: Optimized with HashMap
def countTriplets(arr):
    from collections import defaultdict

    # prefix_xor -> (count, sum of indices)
    count_map = defaultdict(int)
    sum_map = defaultdict(int)

    count_map[0] = 1
    sum_map[0] = 0

    result = 0
    prefix = 0

    for k, num in enumerate(arr):
        prefix ^= num

        # If we've seen this prefix before
        if prefix in count_map:
            # Each previous occurrence contributes (k - previous_index)
            result += count_map[prefix] * k - sum_map[prefix]

        count_map[prefix] += 1
        sum_map[prefix] += k + 1

    return result
```

---

## Additional Practice Problems

### 4. LC 1349: Maximum Students Taking Exam
**Difficulty:** Hard

**Why It's Good Practice:**
- Bitmask DP with constraints
- State compression for 2D grid
- Validity checking using bit operations

**Code:**
```python
def maxStudents(seats):
    m, n = len(seats), len(seats[0])

    # Convert seats to bitmask
    seat_mask = []
    for row in seats:
        mask = 0
        for j, seat in enumerate(row):
            if seat == '.':
                mask |= (1 << j)
        seat_mask.append(mask)

    def is_valid(mask, row):
        # No adjacent students in same row
        if mask & (mask >> 1):
            return False
        # All students sitting on valid seats
        if mask & ~seat_mask[row]:
            return False
        return True

    def count_students(prev_mask, curr_mask):
        # Check diagonal adjacency
        if curr_mask & (prev_mask >> 1):
            return -1
        if curr_mask & (prev_mask << 1):
            return -1
        return bin(curr_mask).count('1')

    # dp[i][mask] = max students in first i rows with row i having mask
    dp = {}

    for mask in range(1 << n):
        if is_valid(mask, 0):
            dp[(0, mask)] = bin(mask).count('1')

    for i in range(1, m):
        for curr_mask in range(1 << n):
            if not is_valid(curr_mask, i):
                continue

            for prev_mask in range(1 << n):
                if (i - 1, prev_mask) not in dp:
                    continue

                students = count_students(prev_mask, curr_mask)
                if students >= 0:
                    key = (i, curr_mask)
                    dp[key] = max(dp.get(key, 0),
                                 dp[(i - 1, prev_mask)] + students)

    return max((dp.get((m - 1, mask), 0) for mask in range(1 << n)), default=0)
```

---

### 5. LC 1611: Minimum One Bit Operations to Make Integers Zero
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced bit manipulation with DP
- Gray code pattern recognition
- Understanding bit operation sequences

**Code:**
```python
def minimumOneBitOperations(n):
    # Pattern follows Gray code inverse
    result = 0
    while n:
        result ^= n
        n >>= 1
    return result

# Alternative recursive approach
def minimumOneBitOperations(n):
    if n == 0:
        return 0

    # Find highest set bit
    k = 0
    while (1 << (k + 1)) <= n:
        k += 1

    # f(2^k) = 2^(k+1) - 1
    # f(n) = f(2^k) - f(n - 2^k)
    return (1 << (k + 1)) - 1 - minimumOneBitOperations(n - (1 << k))
```

---

## Common Pitfalls

1. **Not initializing base case:**
   ```python
   # Wrong
   dp = [0] * (n + 1)
   for i in range(n + 1):  # Includes 0
       dp[i] = dp[i >> 1] + (i & 1)  # Undefined when i=0

   # Correct
   dp = [0] * (n + 1)
   for i in range(1, n + 1):  # Start from 1
       dp[i] = dp[i >> 1] + (i & 1)
   ```

2. **Array index out of bounds:**
   - Ensure array is sized correctly for all accessed indices
   - When using `i >> 1`, make sure array can accommodate

3. **Bit overflow:**
   - For large n, ensure bitmask fits in integer type
   - In Python, this is automatic; in Java/C++, use long if needed

4. **Incorrect subset enumeration:**
   ```python
   # Wrong: Infinite loop
   subset = mask
   while subset > 0:
       subset = (subset - 1) & mask  # Will skip 0

   # Correct: Include 0
   subset = mask
   while subset:
       # Process subset
       subset = (subset - 1) & mask
   # Process subset = 0 separately if needed
   ```

## Tips and Tricks

1. **Relationship between consecutive numbers:**
   ```python
   # i and i>>1 differ by at most the last bit
   dp[i] = dp[i >> 1] + (i & 1)
   ```

2. **Subset enumeration:**
   ```python
   # Enumerate all subsets of mask
   subset = mask
   while subset:
       # Process subset
       subset = (subset - 1) & mask
   ```

3. **Check if bit i is set in mask:**
   ```python
   if mask & (1 << i):
       # Bit i is set
   ```

4. **Count bits in mask:**
   ```python
   # Python
   count = bin(mask).count('1')

   # Manual
   count = 0
   temp = mask
   while temp:
       temp &= (temp - 1)
       count += 1
   ```

5. **Iterate through set bits:**
   ```python
   mask_copy = mask
   while mask_copy:
       bit_pos = (mask_copy & -mask_copy).bit_length() - 1
       # Process bit_pos
       mask_copy &= (mask_copy - 1)
   ```

## Pattern Variations

### Basic Bit Counting DP
```python
def count_bits(n):
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i >> 1] + (i & 1)
    return dp
```

### Bitmask Subset DP
```python
def subset_dp(n, constraints):
    dp = [float('inf')] * (1 << n)
    dp[0] = 0

    for mask in range(1 << n):
        # Try adding each element
        for i in range(n):
            if not (mask & (1 << i)):  # i not in mask
                new_mask = mask | (1 << i)
                dp[new_mask] = min(dp[new_mask], dp[mask] + cost(i))

    return dp[(1 << n) - 1]
```

### State Compression DP
```python
def state_compression(grid):
    m, n = len(grid), len(grid[0])
    dp = {}

    for mask in range(1 << n):
        if valid(mask, grid[0]):
            dp[(0, mask)] = calculate(mask)

    for i in range(1, m):
        for curr_mask in range(1 << n):
            for prev_mask in dp:
                if compatible(prev_mask[1], curr_mask):
                    key = (i, curr_mask)
                    dp[key] = max(dp.get(key, 0), dp[prev_mask] + calculate(curr_mask))

    return max(dp.values())
```

## Complexity Analysis Summary

| Problem Type | Time | Space | Notes |
|--------------|------|-------|-------|
| Counting Bits | O(n) | O(n) | Each number computed once |
| Subset DP | O(2^n × n) | O(2^n) | All subsets, try each element |
| State Compression | O(m × 2^n × 2^n) | O(2^n) | Grid with n columns |
| Subset Enumeration | O(3^n) | O(2^n) | All subsets of all subsets |

## Understanding DP Transitions

### Method 1: Right Shift
```
dp[i] = dp[i >> 1] + (i & 1)

Example: i = 6 (110)
i >> 1 = 3 (11)
i & 1 = 0
dp[6] = dp[3] + 0 = 2
```

### Method 2: Remove Last Bit
```
dp[i] = dp[i & (i-1)] + 1

Example: i = 6 (110)
i - 1 = 5 (101)
i & (i-1) = 4 (100)
dp[6] = dp[4] + 1 = 1 + 1 = 2
```

## Related Patterns
- Pattern 70: Bitwise XOR
- Pattern 71: Bitwise AND
- Pattern 73: Power of Two/Four Check
- DP Patterns: State Compression, Subset DP

---

**Previous Pattern:** [Pattern 71: Bitwise AND](../Pattern-71-Bitwise-AND/README.md)
**Next Pattern:** [Pattern 73: Power of Two/Four Check](../Pattern-73-Power-Of-Two-Four/README.md)
