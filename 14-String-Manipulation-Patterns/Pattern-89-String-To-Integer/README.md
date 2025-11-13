# Pattern 89: String to Integer

## Overview
The String to Integer (atoi) pattern converts strings to integers, handling whitespace, signs, overflow, and invalid characters according to specific rules.

## Problems from Spreadsheet

### LC 8: String to Integer (atoi)

```python
def myAtoi(s):
    i, n = 0, len(s)
    INT_MAX, INT_MIN = 2**31 - 1, -2**31

    # Skip whitespace
    while i < n and s[i] == ' ':
        i += 1

    if i == n:
        return 0

    # Check sign
    sign = 1
    if s[i] in ['+', '-']:
        if s[i] == '-':
            sign = -1
        i += 1

    # Convert digits
    result = 0
    while i < n and s[i].isdigit():
        digit = int(s[i])

        # Check overflow
        if result > (INT_MAX - digit) // 10:
            return INT_MAX if sign == 1 else INT_MIN

        result = result * 10 + digit
        i += 1

    return sign * result
```

### LC 65: Valid Number

```python
def isNumber(s):
    seen_digit = seen_exponent = seen_dot = False

    for i, c in enumerate(s):
        if c.isdigit():
            seen_digit = True
        elif c in ['+', '-']:
            if i > 0 and s[i - 1] not in ['e', 'E']:
                return False
        elif c in ['e', 'E']:
            if seen_exponent or not seen_digit:
                return False
            seen_exponent = True
            seen_digit = False
        elif c == '.':
            if seen_dot or seen_exponent:
                return False
            seen_dot = True
        else:
            return False

    return seen_digit
```

---

**Previous:** [Pattern 88: Roman Conversion](../Pattern-88-Roman-Conversion/README.md)
**Next:** [Pattern 90: Multiply Strings](../Pattern-90-Multiply-Strings/README.md)
