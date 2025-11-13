# Pattern 86: Palindrome Check

## Overview
The Palindrome Check pattern verifies if a string reads the same forwards and backwards, using two-pointer technique from both ends moving toward center. Variations include ignoring non-alphanumeric characters, case-insensitivity, and allowing single character removals.

## Key Characteristics
- Two pointers from both ends
- Compare characters while moving inward
- May need to skip non-alphanumeric
- Case-insensitive comparison often required
- Time Complexity: O(n)
- Space Complexity: O(1)

## Template Code

```python
def isPalindrome(s):
    """
    Check if string is palindrome (ignoring case and non-alphanumeric)
    """
    left, right = 0, len(s) - 1

    while left < right:
        # Skip non-alphanumeric
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1

        # Compare
        if s[left].lower() != s[right].lower():
            return False

        left += 1
        right -= 1

    return True
```

## Problems from Spreadsheet

### LC 9: Palindrome Number

**Problem:** Determine if integer is palindrome.

**Approach:**
- Reverse half and compare
- Or convert to string

**Time:** O(log n) **Space:** O(1)

```python
def isPalindrome(x):
    if x < 0 or (x % 10 == 0 and x != 0):
        return False

    reversed_half = 0
    while x > reversed_half:
        reversed_half = reversed_half * 10 + x % 10
        x //= 10

    return x == reversed_half or x == reversed_half // 10
```

### LC 125: Valid Palindrome

**Problem:** Check if string is palindrome (alphanumeric only, ignore case).

**Approach:**
- Two pointers
- Skip non-alphanumeric
- Compare lowercase

**Time:** O(n) **Space:** O(1)

```python
def isPalindrome(s):
    left, right = 0, len(s) - 1

    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1

        if s[left].lower() != s[right].lower():
            return False

        left += 1
        right -= 1

    return True
```

### LC 680: Valid Palindrome II

**Problem:** Check if string is palindrome after deleting at most one character.

**Approach:**
- When mismatch found, try removing either character
- Check if resulting string is palindrome

**Time:** O(n) **Space:** O(1)

```python
def validPalindrome(s):
    def is_palindrome(s, left, right):
        while left < right:
            if s[left] != s[right]:
                return False
            left += 1
            right -= 1
        return True

    left, right = 0, len(s) - 1

    while left < right:
        if s[left] != s[right]:
            # Try removing either left or right
            return is_palindrome(s, left + 1, right) or is_palindrome(s, left, right - 1)
        left += 1
        right -= 1

    return True
```

## Related Patterns
- Pattern 1: Converging Two Pointers
- Pattern 6: Expanding From Center

---

**Next:** [Pattern 87: Anagram Check](../Pattern-87-Anagram-Check/README.md)
