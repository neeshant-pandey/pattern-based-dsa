# Pattern 83: Plus One (Carry)

## Overview
The Plus One (Carry) pattern handles addition with carry propagation for arrays representing large numbers. Each digit is stored in an array element, and addition starts from the least significant digit, propagating carries leftward.

## Key Characteristics
- Handles arbitrarily large numbers
- Processes from right to left (least to most significant)
- Carries propagate leftward
- May need to extend array for overflow
- Time Complexity: O(n)
- Space Complexity: O(1) or O(n) if new array needed

## Template Code

```python
def plusOne(digits):
    """
    Add 1 to number represented as array
    """
    n = len(digits)

    for i in range(n - 1, -1, -1):
        if digits[i] < 9:
            digits[i] += 1
            return digits
        digits[i] = 0

    # All 9s case: [9,9,9] -> [1,0,0,0]
    return [1] + digits
```

## Problems from Spreadsheet

### LC 66: Plus One

**Problem:** Add 1 to array representing non-negative integer.

**Approach:**
- Start from rightmost digit
- Add 1, handle carry
- If all 9s, prepend 1

**Time:** O(n) **Space:** O(1)

```python
def plusOne(digits):
    for i in range(len(digits) - 1, -1, -1):
        if digits[i] < 9:
            digits[i] += 1
            return digits
        digits[i] = 0
    return [1] + digits
```

### LC 43: Multiply Strings

**Problem:** Multiply two non-negative integers as strings.

**Approach:**
- Simulate manual multiplication
- Store products and sum with carry
- Handle leading zeros

**Time:** O(m×n) **Space:** O(m+n)

```python
def multiply(num1, num2):
    if num1 == "0" or num2 == "0":
        return "0"

    m, n = len(num1), len(num2)
    result = [0] * (m + n)

    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            mul = int(num1[i]) * int(num2[j])
            pos1, pos2 = i + j, i + j + 1
            total = mul + result[pos2]

            result[pos2] = total % 10
            result[pos1] += total // 10

    # Skip leading zeros
    i = 0
    while i < len(result) and result[i] == 0:
        i += 1

    return ''.join(map(str, result[i:]))
```

### LC 989: Add to Array-Form of Integer

**Problem:** Add integer k to array-form number.

**Approach:**
- Similar to plus one but add k
- Process carry propagation

**Time:** O(max(n, log k)) **Space:** O(1)

```python
def addToArrayForm(num, k):
    for i in range(len(num) - 1, -1, -1):
        k, num[i] = divmod(num[i] + k, 10)

    while k:
        num.insert(0, k % 10)
        k //= 10

    return num
```

### LC 67: Add Binary

**Problem:** Add two binary strings.

**Approach:**
- Process right to left
- Handle binary carry (0 or 1)

**Time:** O(max(m,n)) **Space:** O(max(m,n))

```python
def addBinary(a, b):
    result = []
    carry = 0
    i, j = len(a) - 1, len(b) - 1

    while i >= 0 or j >= 0 or carry:
        total = carry
        if i >= 0:
            total += int(a[i])
            i -= 1
        if j >= 0:
            total += int(b[j])
            j -= 1

        result.append(str(total % 2))
        carry = total // 2

    return ''.join(reversed(result))
```

## Related Patterns
- Pattern 76: Number Addition (Linked Lists)
- Pattern 90: Multiply Strings

---

**Previous:** [Pattern 82: Product Except Self](../Pattern-82-Product-Except-Self/README.md)
**Next:** [Pattern 84: Merge Sorted Array](../Pattern-84-Merge-Sorted-Array/README.md)
