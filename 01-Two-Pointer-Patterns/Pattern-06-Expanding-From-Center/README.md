# Pattern 6: Expanding From Center (Palindromes)

## Overview
The Expanding From Center pattern uses two pointers that start at a central position and move outward in opposite directions. This pattern is particularly effective for palindrome-related problems, where we check symmetry by expanding from potential centers.

## Key Characteristics
- Two pointers start at center (or adjacent positions)
- Pointers move outward in opposite directions
- Commonly used for palindrome detection and expansion
- Each position can be a potential center
- Time Complexity: O(n²) for checking all centers
- Space Complexity: O(1)

## When to Use This Pattern
- Finding longest palindromic substring
- Counting palindromic substrings
- Palindrome verification with expansion
- Finding palindrome centers
- Any symmetric pattern detection

## Template Code

```python
def expand_from_center(s, left, right):
    """
    Expand outward from center while characters match
    Returns length of palindrome
    """
    while left >= 0 and right < len(s) and s[left] == s[right]:
        left -= 1
        right += 1

    # Return length: right - left - 1
    # (left and right are one step beyond the palindrome)
    return right - left - 1


def find_longest_palindrome(s):
    """
    Template for finding longest palindrome using expansion
    """
    if not s:
        return ""

    start, max_len = 0, 0

    for i in range(len(s)):
        # Check odd-length palindromes (single center)
        len1 = expand_from_center(s, i, i)

        # Check even-length palindromes (two centers)
        len2 = expand_from_center(s, i, i + 1)

        # Take the longer palindrome
        current_len = max(len1, len2)

        if current_len > max_len:
            max_len = current_len
            # Calculate start position
            start = i - (current_len - 1) // 2

    return s[start:start + max_len]
```

```java
class Solution {
    public String longestPalindrome(String s) {
        if (s == null || s.length() == 0) return "";

        int start = 0, maxLen = 0;

        for (int i = 0; i < s.length(); i++) {
            // Odd length palindromes
            int len1 = expandFromCenter(s, i, i);
            // Even length palindromes
            int len2 = expandFromCenter(s, i, i + 1);

            int currentLen = Math.max(len1, len2);

            if (currentLen > maxLen) {
                maxLen = currentLen;
                start = i - (currentLen - 1) / 2;
            }
        }

        return s.substring(start, start + maxLen);
    }

    private int expandFromCenter(String s, int left, int right) {
        while (left >= 0 && right < s.length() &&
               s.charAt(left) == s.charAt(right)) {
            left--;
            right++;
        }
        return right - left - 1;
    }
}
```

## Why Two Expansions per Position?

We need to check both odd and even length palindromes:

```
Odd length:  "racecar"
              ^center
             012345

Even length: "abba"
              ^^centers
             0123
```

## Visual Representation

```
Finding palindromes in "babad":

Index 0 (b):
  Odd:  "b" → length 1
  Even: no match

Index 1 (a):
  Odd:  "bab" → length 3 ✓
  Even: no match

Index 2 (b):
  Odd:  "aba" → length 3 ✓
  Even: no match

Longest: "bab" or "aba" (length 3)
```

## Problems from Spreadsheet

### 1. LC 5: Longest Palindromic Substring
**Difficulty:** Medium

**Problem:** Find the longest palindromic substring.

**Approach:**
- Check each position as potential center
- Expand from each center (both odd and even length)
- Track maximum palindrome found

**Time Complexity:** O(n²)
**Space Complexity:** O(1)

**Code:**
```python
def longestPalindrome(s):
    def expand(left, right):
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return right - left - 1

    if not s:
        return ""

    start, max_len = 0, 0

    for i in range(len(s)):
        # Odd length
        len1 = expand(i, i)
        # Even length
        len2 = expand(i, i + 1)

        current_len = max(len1, len2)

        if current_len > max_len:
            max_len = current_len
            start = i - (current_len - 1) // 2

    return s[start:start + max_len]
```

**Alternative: Dynamic Programming (O(n²) space)**
```python
def longestPalindrome(s):
    n = len(s)
    if n < 2:
        return s

    dp = [[False] * n for _ in range(n)]
    start, max_len = 0, 1

    # Single characters are palindromes
    for i in range(n):
        dp[i][i] = True

    # Check two-character palindromes
    for i in range(n - 1):
        if s[i] == s[i + 1]:
            dp[i][i + 1] = True
            start = i
            max_len = 2

    # Check longer palindromes
    for length in range(3, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j] and dp[i + 1][j - 1]:
                dp[i][j] = True
                start = i
                max_len = length

    return s[start:start + max_len]
```

---

### 2. LC 647: Palindromic Substrings
**Difficulty:** Medium

**Problem:** Count all palindromic substrings.

**Approach:**
- Similar to longest palindrome but count instead of tracking max
- Expand from each center and count all valid palindromes
- Each expansion step is a palindrome

**Time Complexity:** O(n²)
**Space Complexity:** O(1)

**Code:**
```python
def countSubstrings(s):
    def expand(left, right):
        count = 0
        while left >= 0 and right < len(s) and s[left] == s[right]:
            count += 1
            left -= 1
            right += 1
        return count

    total = 0

    for i in range(len(s)):
        # Odd length palindromes
        total += expand(i, i)
        # Even length palindromes
        total += expand(i, i + 1)

    return total
```

**Key Insight:** Each valid expansion represents a palindromic substring.

---

## Additional Practice Problems

### 3. LC 9: Palindrome Number
**Difficulty:** Easy

**Why It's Good Practice:**
- Simpler palindrome problem
- Can use expanding concept on string representation
- Or use two pointers from ends (converging pattern)

**Code:**
```python
def isPalindrome(x):
    if x < 0:
        return False

    s = str(x)
    left, right = 0, len(s) - 1

    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1

    return True
```

---

### 4. LC 131: Palindrome Partitioning
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses expand from center for palindrome checking
- Combined with backtracking
- Good for understanding palindrome properties

**Code:**
```python
def partition(s):
    def is_palindrome(left, right):
        while left < right:
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True

    def backtrack(start, path):
        if start == len(s):
            result.append(path[:])
            return

        for end in range(start, len(s)):
            if is_palindrome(start, end):
                path.append(s[start:end + 1])
                backtrack(end + 1, path)
                path.pop()

    result = []
    backtrack(0, [])
    return result
```

---

### 5. LC 680: Valid Palindrome II
**Difficulty:** Easy

**Why It's Good Practice:**
- Palindrome checking with one deletion allowed
- Combines expanding and converging patterns
- Good for understanding palindrome variations

**Code:**
```python
def validPalindrome(s):
    def is_palindrome(left, right):
        while left < right:
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True

    left, right = 0, len(s) - 1

    while left < right:
        if s[left] != s[right]:
            # Try deleting left or right character
            return (is_palindrome(left + 1, right) or
                    is_palindrome(left, right - 1))
        left += 1
        right -= 1

    return True
```

---

## Common Pitfalls

1. **Forgetting even-length palindromes** - Always check both (i, i) and (i, i+1)
2. **Wrong length calculation** - Should be `right - left - 1` after expansion
3. **Start position calculation** - For substring extraction: `i - (len - 1) // 2`
4. **Boundary checks** - Ensure left >= 0 and right < len(s)
5. **Not counting single characters** - Single chars are palindromes too

## Tips and Tricks

1. **Two types of centers:**
   - Single character: expand(i, i)
   - Between two characters: expand(i, i+1)

2. **Length calculation after expansion:**
   ```python
   # After expansion, left and right are one past the palindrome
   length = right - left - 1
   ```

3. **Start position from center:**
   ```python
   start = center - (length - 1) // 2
   ```

4. **Optimization:** Can stop early if remaining characters can't form longer palindrome:
   ```python
   if max_len >= 2 * (len(s) - i):
       break
   ```

5. **Testing palindromes:**
   - Single character: "a" → palindrome
   - Two same: "aa" → palindrome
   - Two different: "ab" → not palindrome
   - Empty string: "" → palindrome (edge case)

## Manacher's Algorithm (Advanced)

For O(n) palindrome finding, use Manacher's algorithm:

```python
def manacher(s):
    # Transform: "abc" → "^#a#b#c#$"
    t = '#'.join('^{}$'.format(s))
    n = len(t)
    p = [0] * n  # palindrome radius array
    center, right = 0, 0

    for i in range(1, n - 1):
        if i < right:
            mirror = 2 * center - i
            p[i] = min(right - i, p[mirror])

        # Expand around center i
        while t[i + p[i] + 1] == t[i - p[i] - 1]:
            p[i] += 1

        # Update center if we expanded past right
        if i + p[i] > right:
            center, right = i, i + p[i]

    # Find longest palindrome
    max_len, center_idx = max((l, i) for i, l in enumerate(p))
    start = (center_idx - max_len) // 2
    return s[start:start + max_len]
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Expand from Center | O(n) | O(1) |
| All Centers | O(n²) | O(1) |
| Count Palindromes | O(n²) | O(1) |
| DP Approach | O(n²) | O(n²) |
| Manacher's Algorithm | O(n) | O(n) |

## Comparison: Expand vs DP

| Aspect | Expand from Center | Dynamic Programming |
|--------|-------------------|---------------------|
| Time | O(n²) | O(n²) |
| Space | O(1) | O(n²) |
| Simplicity | More intuitive | More complex |
| Best for | Finding longest | Checking many pairs |

## Related Patterns
- Pattern 1: Converging Two Pointers (for verification)
- Pattern 86: Palindrome Check
- Pattern 52: Palindrome Partitioning (Backtracking)

---

**Previous Pattern:** [Pattern 5: String Comparison with Backspaces](../Pattern-05-String-Comparison-Backspaces/README.md)
**Next Pattern:** [Pattern 7: String Reversal](../Pattern-07-String-Reversal/README.md)
