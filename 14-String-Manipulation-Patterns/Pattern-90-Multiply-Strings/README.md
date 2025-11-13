# Pattern 90: Multiply Strings

## Overview
The Multiply Strings pattern performs multiplication on numbers represented as strings, simulating manual multiplication with carry propagation.

## Problems from Spreadsheet

### LC 43: Multiply Strings

```python
def multiply(num1, num2):
    if num1 == "0" or num2 == "0":
        return "0"

    m, n = len(num1), len(num2)
    result = [0] * (m + n)

    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            mul = int(num1[i]) * int(num2[j])
            p1, p2 = i + j, i + j + 1
            total = mul + result[p2]

            result[p2] = total % 10
            result[p1] += total // 10

    i = 0
    while i < len(result) and result[i] == 0:
        i += 1

    return ''.join(map(str, result[i:]))
```

### LC 415: Add Strings

```python
def addStrings(num1, num2):
    result = []
    carry = 0
    i, j = len(num1) - 1, len(num2) - 1

    while i >= 0 or j >= 0 or carry:
        total = carry
        if i >= 0:
            total += int(num1[i])
            i -= 1
        if j >= 0:
            total += int(num2[j])
            j -= 1

        result.append(str(total % 10))
        carry = total // 10

    return ''.join(reversed(result))
```

### LC 67: Add Binary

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

---

**Previous:** [Pattern 89: String to Integer](../Pattern-89-String-To-Integer/README.md)
**Next:** [Pattern 91: String Matching (KMP)](../Pattern-91-String-Matching-KMP/README.md)
