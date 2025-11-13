# Pattern 91: String Matching (KMP)

## Overview
The KMP (Knuth-Morris-Pratt) pattern finds occurrences of pattern in text efficiently by preprocessing pattern to avoid redundant comparisons. It builds LPS (Longest Proper Prefix Suffix) array for pattern.

## Problems from Spreadsheet

### LC 28: Find the Index of the First Occurrence

```python
def strStr(haystack, needle):
    if not needle:
        return 0

    # Build LPS array
    lps = [0] * len(needle)
    prevLPS, i = 0, 1

    while i < len(needle):
        if needle[i] == needle[prevLPS]:
            lps[i] = prevLPS + 1
            prevLPS += 1
            i += 1
        elif prevLPS == 0:
            lps[i] = 0
            i += 1
        else:
            prevLPS = lps[prevLPS - 1]

    # Search
    i = j = 0
    while i < len(haystack):
        if haystack[i] == needle[j]:
            i += 1
            j += 1
        else:
            if j == 0:
                i += 1
            else:
                j = lps[j - 1]

        if j == len(needle):
            return i - len(needle)

    return -1
```

### LC 214: Shortest Palindrome

```python
def shortestPalindrome(s):
    rev = s[::-1]
    new_s = s + "#" + rev

    # Build LPS
    lps = [0] * len(new_s)
    for i in range(1, len(new_s)):
        j = lps[i - 1]
        while j > 0 and new_s[i] != new_s[j]:
            j = lps[j - 1]
        if new_s[i] == new_s[j]:
            j += 1
        lps[i] = j

    return rev[:len(s) - lps[-1]] + s
```

### LC 686: Repeated String Match

```python
def repeatedStringMatch(a, b):
    times = -(-len(b) // len(a))  # Ceiling division

    for i in range(2):
        if b in a * (times + i):
            return times + i

    return -1
```

### LC 796: Rotate String

```python
def rotateString(s, goal):
    return len(s) == len(goal) and goal in s + s
```

### LC 3008: Find Beautiful Indices II

```python
def beautifulIndices(s, a, b, k):
    # Find all occurrences of a and b
    a_indices = [i for i in range(len(s) - len(a) + 1) if s[i:i+len(a)] == a]
    b_indices = [i for i in range(len(s) - len(b) + 1) if s[i:i+len(b)] == b]

    result = []
    j = 0

    for i in a_indices:
        while j < len(b_indices) and b_indices[j] < i - k:
            j += 1

        if j < len(b_indices) and abs(i - b_indices[j]) <= k:
            result.append(i)

    return result
```

---

**Previous:** [Pattern 90: Multiply Strings](../Pattern-90-Multiply-Strings/README.md)
**Next:** [Pattern 92: Repeated Substring](../Pattern-92-Repeated-Substring/README.md)
