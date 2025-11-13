# Pattern 92: Repeated Substring

## Overview
The Repeated Substring pattern detects if a string is composed of repeated substrings using techniques like string doubling, KMP, or divisor checking.

## Problems from Spreadsheet

### LC 459: Repeated Substring Pattern

```python
def repeatedSubstringPattern(s):
    # Method 1: String doubling
    return s in (s + s)[1:-1]

# Method 2: Check divisors
def repeatedSubstringPattern(s):
    n = len(s)

    for length in range(1, n // 2 + 1):
        if n % length == 0:
            pattern = s[:length]
            if pattern * (n // length) == s:
                return True

    return False
```

### LC 28: Find First Occurrence (see Pattern 91)

### LC 686: Repeated String Match (see Pattern 91)

---

**Previous:** [Pattern 91: String Matching (KMP)](../Pattern-91-String-Matching-KMP/README.md)
