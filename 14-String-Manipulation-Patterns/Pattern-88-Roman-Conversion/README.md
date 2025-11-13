# Pattern 88: Roman Conversion

## Overview
The Roman Conversion pattern converts between Roman numerals and integers using symbol-to-value mappings. Key insight: if smaller value appears before larger, subtract it (IV=4); otherwise add (VI=6).

## Problems from Spreadsheet

### LC 13: Roman to Integer

```python
def romanToInt(s):
    values = {'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000}
    result = 0

    for i in range(len(s)):
        if i + 1 < len(s) and values[s[i]] < values[s[i + 1]]:
            result -= values[s[i]]
        else:
            result += values[s[i]]

    return result
```

### LC 12: Integer to Roman

```python
def intToRoman(num):
    values = [1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1]
    symbols = ["M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"]

    result = []
    for i in range(len(values)):
        count = num // values[i]
        if count:
            result.append(symbols[i] * count)
            num -= values[i] * count

    return ''.join(result)
```

---

**Previous:** [Pattern 87: Anagram Check](../Pattern-87-Anagram-Check/README.md)
**Next:** [Pattern 89: String to Integer](../Pattern-89-String-To-Integer/README.md)
