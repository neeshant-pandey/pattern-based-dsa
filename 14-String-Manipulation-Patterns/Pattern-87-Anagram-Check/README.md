# Pattern 87: Anagram Check

## Overview
The Anagram Check pattern determines if two strings are anagrams (contain same characters with same frequencies) using character counting via hash maps or arrays. This pattern extends to grouping anagrams and finding anagram mappings.

## Key Characteristics
- Count character frequencies
- Compare frequency maps
- Or use sorted strings as keys
- Time Complexity: O(n) for counting, O(n log n) for sorting
- Space Complexity: O(1) for fixed alphabet, O(n) otherwise

## Template Code

```python
def isAnagram(s, t):
    """
    Check if two strings are anagrams
    """
    if len(s) != len(t):
        return False

    # Method 1: Count characters
    from collections import Counter
    return Counter(s) == Counter(t)

    # Method 2: Sort
    return sorted(s) == sorted(t)
```

## Problems from Spreadsheet

### LC 49: Group Anagrams

**Problem:** Group strings that are anagrams.

**Approach:**
- Use sorted string as key
- Or use character count as key

**Time:** O(n × k log k) **Space:** O(n × k)

```python
def groupAnagrams(strs):
    from collections import defaultdict
    groups = defaultdict(list)

    for s in strs:
        key = ''.join(sorted(s))
        groups[key].append(s)

    return list(groups.values())

# Using count
def groupAnagrams(strs):
    from collections import defaultdict
    groups = defaultdict(list)

    for s in strs:
        count = [0] * 26
        for c in s:
            count[ord(c) - ord('a')] += 1
        groups[tuple(count)].append(s)

    return list(groups.values())
```

### LC 242: Valid Anagram

**Problem:** Check if two strings are anagrams.

**Approach:**
- Count characters and compare
- Or sort and compare

**Time:** O(n) **Space:** O(1)

```python
def isAnagram(s, t):
    if len(s) != len(t):
        return False

    count = {}
    for c in s:
        count[c] = count.get(c, 0) + 1

    for c in t:
        if c not in count:
            return False
        count[c] -= 1
        if count[c] < 0:
            return False

    return True
```

## Related Patterns
- Hash map patterns
- Character counting

---

**Previous:** [Pattern 86: Palindrome Check](../Pattern-86-Palindrome-Check/README.md)
**Next:** [Pattern 88: Roman Conversion](../Pattern-88-Roman-Conversion/README.md)
