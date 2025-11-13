# Pattern 11: Character Frequency Matching

## Overview
The Character Frequency Matching pattern is a specialized sliding window technique used for string matching problems where you need to find substrings that match a specific character frequency pattern. This pattern typically involves maintaining character frequency maps for both the target pattern and the current window, and checking if they match.

## Key Characteristics
- Uses hashmaps/arrays to track character frequencies
- Sliding window over strings
- Compares frequency patterns rather than exact substrings
- Efficient O(1) frequency updates
- Time Complexity: O(n) where n is string length
- Space Complexity: O(1) for fixed character set (26 letters)

## When to Use This Pattern
- Finding anagrams of a pattern in a string
- Permutation matching in strings
- Substring problems with character count constraints
- Problems involving "all permutations" or "any order"
- When you see keywords: "anagram", "permutation", "character frequency", "contains all characters"

## Template Code

```python
from collections import Counter

def find_frequency_matches(s, pattern):
    """
    Template for character frequency matching
    """
    if not s or not pattern or len(pattern) > len(s):
        return []

    # Count characters in pattern
    pattern_count = Counter(pattern)
    window_count = Counter()

    # Track how many unique characters have matching frequency
    required = len(pattern_count)
    formed = 0

    left = 0
    result = []
    pattern_len = len(pattern)

    for right in range(len(s)):
        # Add character from right
        char = s[right]
        window_count[char] += 1

        # Check if frequency matches for this character
        if char in pattern_count and window_count[char] == pattern_count[char]:
            formed += 1

        # Contract window to maintain size
        while right - left + 1 > pattern_len:
            char = s[left]
            if char in pattern_count and window_count[char] == pattern_count[char]:
                formed -= 1
            window_count[char] -= 1
            if window_count[char] == 0:
                del window_count[char]
            left += 1

        # Check if current window is a match
        if formed == required and right - left + 1 == pattern_len:
            result.append(left)

    return result
```

```java
import java.util.*;

class Solution {
    public List<Integer> findFrequencyMatches(String s, String pattern) {
        List<Integer> result = new ArrayList<>();
        if (s == null || pattern == null || pattern.length() > s.length()) {
            return result;
        }

        Map<Character, Integer> patternCount = new HashMap<>();
        Map<Character, Integer> windowCount = new HashMap<>();

        // Count pattern characters
        for (char c : pattern.toCharArray()) {
            patternCount.put(c, patternCount.getOrDefault(c, 0) + 1);
        }

        int required = patternCount.size();
        int formed = 0;
        int left = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            windowCount.put(c, windowCount.getOrDefault(c, 0) + 1);

            if (patternCount.containsKey(c) &&
                windowCount.get(c).equals(patternCount.get(c))) {
                formed++;
            }

            // Maintain window size
            while (right - left + 1 > pattern.length()) {
                char leftChar = s.charAt(left);
                if (patternCount.containsKey(leftChar) &&
                    windowCount.get(leftChar).equals(patternCount.get(leftChar))) {
                    formed--;
                }
                windowCount.put(leftChar, windowCount.get(leftChar) - 1);
                left++;
            }

            // Check match
            if (formed == required && right - left + 1 == pattern.length()) {
                result.add(left);
            }
        }

        return result;
    }
}
```

## Visual Representation

```
Find all anagrams of "abc" in "cbaebabacd"

Pattern: "abc" → count = {a:1, b:1, c:1}

Window at position 0-2: "cba"
count = {c:1, b:1, a:1} ✓ MATCH! → add index 0

Window at position 1-3: "bae"
count = {b:1, a:1, e:1} ✗ (has 'e', missing 'c')

Window at position 2-4: "aeb"
count = {a:1, e:1, b:1} ✗

Window at position 3-5: "eba"
count = {e:1, b:1, a:1} ✗

Window at position 4-6: "bab"
count = {b:2, a:1} ✗ (wrong count)

Window at position 5-7: "aba"
count = {a:2, b:1} ✗

Window at position 6-8: "bac"
count = {b:1, a:1, c:1} ✓ MATCH! → add index 6

Result: [0, 6]
```

## Problems from Spreadsheet

### 1. LC 1: Two Sum
**Difficulty:** Easy

**Note:** This problem is actually not a sliding window pattern - it's typically solved with a hashmap. It may have been miscategorized in the spreadsheet.

**Standard Two Sum Approach:**
```python
def twoSum(nums, target):
    """Using hashmap - O(n) time, O(n) space"""
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

**If forcing a window approach (not recommended):**
- Would only work for sorted arrays with two pointers
- Not applicable to standard Two Sum problem

---

### 2. LC 438: Find All Anagrams in a String
**Difficulty:** Medium

**Problem:** Find all start indices of p's anagrams in s.

**Approach:**
- Use fixed-size sliding window of length len(p)
- Maintain frequency map for window
- Compare with pattern frequency
- Record indices where frequencies match

**Time Complexity:** O(n) where n = len(s)
**Space Complexity:** O(1) - at most 26 letters

**Code - Method 1 (Counter Comparison):**
```python
from collections import Counter

def findAnagrams(s, p):
    if len(p) > len(s):
        return []

    result = []
    p_count = Counter(p)
    window_count = Counter()

    # Initialize first window
    for i in range(len(p)):
        window_count[s[i]] += 1

    # Check first window
    if window_count == p_count:
        result.append(0)

    # Slide window
    for i in range(len(p), len(s)):
        # Add new character
        window_count[s[i]] += 1

        # Remove old character
        left_char = s[i - len(p)]
        window_count[left_char] -= 1
        if window_count[left_char] == 0:
            del window_count[left_char]

        # Check if anagram
        if window_count == p_count:
            result.append(i - len(p) + 1)

    return result
```

**Code - Method 2 (Array for lowercase letters):**
```python
def findAnagrams(s, p):
    if len(p) > len(s):
        return []

    result = []
    p_count = [0] * 26
    window_count = [0] * 26

    # Count pattern
    for char in p:
        p_count[ord(char) - ord('a')] += 1

    # Initialize first window
    for i in range(len(p)):
        window_count[ord(s[i]) - ord('a')] += 1

    # Check first window
    if window_count == p_count:
        result.append(0)

    # Slide window
    for i in range(len(p), len(s)):
        # Add new character
        window_count[ord(s[i]) - ord('a')] += 1

        # Remove old character
        window_count[ord(s[i - len(p)]) - ord('a')] -= 1

        # Check match
        if window_count == p_count:
            result.append(i - len(p) + 1)

    return result
```

**Code - Method 3 (Optimized with match count):**
```python
from collections import Counter

def findAnagrams(s, p):
    if len(p) > len(s):
        return []

    result = []
    p_count = Counter(p)
    window_count = Counter()

    # Track matching character frequencies
    required = len(p_count)
    formed = 0

    for i in range(len(s)):
        # Add right character
        char = s[i]
        window_count[char] += 1

        if char in p_count and window_count[char] == p_count[char]:
            formed += 1

        # Remove left character if window too large
        if i >= len(p):
            left_char = s[i - len(p)]
            if left_char in p_count and window_count[left_char] == p_count[left_char]:
                formed -= 1
            window_count[left_char] -= 1

        # Check if anagram found
        if formed == required:
            result.append(i - len(p) + 1)

    return result
```

---

### 3. LC 567: Permutation in String
**Difficulty:** Medium

**Problem:** Check if s2 contains any permutation of s1.

**Approach:**
- Same as finding anagrams, but return True on first match
- Fixed window size = len(s1)
- Compare frequency maps

**Time Complexity:** O(n) where n = len(s2)
**Space Complexity:** O(1) - at most 26 letters

**Code - Method 1 (Array comparison):**
```python
def checkInclusion(s1, s2):
    if len(s1) > len(s2):
        return False

    s1_count = [0] * 26
    s2_count = [0] * 26

    # Count s1 and first window of s2
    for i in range(len(s1)):
        s1_count[ord(s1[i]) - ord('a')] += 1
        s2_count[ord(s2[i]) - ord('a')] += 1

    # Check first window
    if s1_count == s2_count:
        return True

    # Slide window
    for i in range(len(s1), len(s2)):
        # Add new character
        s2_count[ord(s2[i]) - ord('a')] += 1
        # Remove old character
        s2_count[ord(s2[i - len(s1)]) - ord('a')] -= 1

        if s1_count == s2_count:
            return True

    return False
```

**Code - Method 2 (Optimized with match tracking):**
```python
def checkInclusion(s1, s2):
    if len(s1) > len(s2):
        return False

    s1_count = [0] * 26
    s2_count = [0] * 26

    # Initialize counts
    for i in range(len(s1)):
        s1_count[ord(s1[i]) - ord('a')] += 1
        s2_count[ord(s2[i]) - ord('a')] += 1

    # Count matches
    matches = 0
    for i in range(26):
        if s1_count[i] == s2_count[i]:
            matches += 1

    # Check first window
    if matches == 26:
        return True

    # Slide window
    for i in range(len(s1), len(s2)):
        # Add new character
        index = ord(s2[i]) - ord('a')
        s2_count[index] += 1
        if s2_count[index] == s1_count[index]:
            matches += 1
        elif s2_count[index] == s1_count[index] + 1:
            matches -= 1

        # Remove old character
        index = ord(s2[i - len(s1)]) - ord('a')
        s2_count[index] -= 1
        if s2_count[index] == s1_count[index]:
            matches += 1
        elif s2_count[index] == s1_count[index] - 1:
            matches -= 1

        if matches == 26:
            return True

    return False
```

**Code - Method 3 (Using Counter):**
```python
from collections import Counter

def checkInclusion(s1, s2):
    if len(s1) > len(s2):
        return False

    s1_count = Counter(s1)
    window_count = Counter(s2[:len(s1)])

    if window_count == s1_count:
        return True

    for i in range(len(s1), len(s2)):
        # Add new character
        window_count[s2[i]] += 1

        # Remove old character
        left_char = s2[i - len(s1)]
        window_count[left_char] -= 1
        if window_count[left_char] == 0:
            del window_count[left_char]

        if window_count == s1_count:
            return True

    return False
```

---

## Additional Practice Problems

### 4. LC 242: Valid Anagram
**Difficulty:** Easy

**Why It's Good Practice:**
- Foundation for understanding frequency matching
- Simple comparison without sliding window
- Good warm-up problem

**Code:**
```python
from collections import Counter

def isAnagram(s, t):
    """Method 1: Using Counter"""
    return Counter(s) == Counter(t)

def isAnagram(s, t):
    """Method 2: Using array"""
    if len(s) != len(t):
        return False

    count = [0] * 26
    for i in range(len(s)):
        count[ord(s[i]) - ord('a')] += 1
        count[ord(t[i]) - ord('a')] -= 1

    return all(c == 0 for c in count)

def isAnagram(s, t):
    """Method 3: Using sorting"""
    return sorted(s) == sorted(t)
```

---

### 5. LC 49: Group Anagrams
**Difficulty:** Medium

**Why It's Good Practice:**
- Extends frequency matching to grouping
- Good for understanding frequency as key
- Common interview problem

**Code:**
```python
from collections import defaultdict

def groupAnagrams(strs):
    """Method 1: Using sorted string as key"""
    groups = defaultdict(list)

    for s in strs:
        key = ''.join(sorted(s))
        groups[key].append(s)

    return list(groups.values())

def groupAnagrams(strs):
    """Method 2: Using frequency tuple as key"""
    groups = defaultdict(list)

    for s in strs:
        count = [0] * 26
        for char in s:
            count[ord(char) - ord('a')] += 1
        groups[tuple(count)].append(s)

    return list(groups.values())
```

---

### 6. LC 30: Substring with Concatenation of All Words
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced frequency matching with word-level granularity
- Combines multiple windows
- Excellent for mastering the pattern

**Problem:** Find all starting indices of substring(s) in s that is concatenation of each word in words exactly once and without any intervening characters.

**Code:**
```python
from collections import Counter

def findSubstring(s, words):
    if not s or not words:
        return []

    word_len = len(words[0])
    word_count = len(words)
    total_len = word_len * word_count

    if len(s) < total_len:
        return []

    result = []
    words_freq = Counter(words)

    # Try each possible starting position (0 to word_len-1)
    for i in range(word_len):
        left = i
        window_freq = Counter()
        count = 0

        for right in range(i, len(s) - word_len + 1, word_len):
            # Extract word
            word = s[right:right + word_len]

            if word in words_freq:
                window_freq[word] += 1
                count += 1

                # If word count exceeds, contract window
                while window_freq[word] > words_freq[word]:
                    left_word = s[left:left + word_len]
                    window_freq[left_word] -= 1
                    count -= 1
                    left += word_len

                # Check if we have a valid window
                if count == word_count:
                    result.append(left)
                    # Contract to continue searching
                    left_word = s[left:left + word_len]
                    window_freq[left_word] -= 1
                    count -= 1
                    left += word_len
            else:
                # Reset window
                window_freq.clear()
                count = 0
                left = right + word_len

    return result
```

---

## Common Pitfalls

1. **Not handling character removal properly:**
   ```python
   # WRONG: Leaving zero counts
   window_count[char] -= 1

   # CORRECT: Remove zero counts for proper comparison
   window_count[char] -= 1
   if window_count[char] == 0:
       del window_count[char]
   ```

2. **Comparing entire maps inefficiently:**
   ```python
   # SLOW: O(26) comparison each time
   if window_count == pattern_count:

   # FASTER: Track number of matching frequencies
   # (shown in optimized solutions above)
   ```

3. **Wrong window size:**
   ```python
   # WRONG: Window too large/small
   while len(window) >= len(pattern):

   # CORRECT: Maintain exact size
   while right - left + 1 > len(pattern):
   ```

4. **Forgetting to check window size:**
   ```python
   # Must check: formed == required AND size == pattern_len
   if formed == required and right - left + 1 == len(pattern):
       result.append(left)
   ```

5. **Using string slicing in loop:**
   ```python
   # SLOW: O(k) for each window
   if Counter(s[i:i+k]) == pattern_count:

   # FAST: O(1) updates
   # Update counts incrementally
   ```

## Tips and Tricks

1. **Array vs HashMap:**
   ```python
   # For lowercase letters only: Use array (faster)
   count = [0] * 26
   count[ord(char) - ord('a')] += 1

   # For all characters: Use HashMap
   count = Counter()
   count[char] += 1
   ```

2. **Optimization with match tracking:**
   ```python
   # Instead of comparing entire maps each time
   # Track number of characters with matching frequencies
   formed = 0  # Number of unique chars with correct frequency
   required = len(pattern_count)  # Total unique chars needed

   # Update formed when frequency becomes equal or not equal
   ```

3. **Fixed vs variable window:**
   ```python
   # Fixed window (anagrams, permutations)
   if right - left + 1 > pattern_len:
       # Remove from left

   # Variable window (minimum window substring)
   while formed == required:
       # Try to minimize, remove from left
   ```

4. **Early termination:**
   ```python
   # For "check existence" problems
   if match_found:
       return True  # Don't need to continue
   ```

5. **Frequency as key:**
   ```python
   # Can use frequency tuple as dictionary key
   key = tuple(sorted(Counter(word).items()))
   ```

## Pattern Variations

### 1. Fixed Window Anagram Finding
```python
from collections import Counter

def find_anagrams_fixed(s, pattern):
    """Standard anagram finding"""
    result = []
    pattern_count = Counter(pattern)
    window_count = Counter(s[:len(pattern)])

    if window_count == pattern_count:
        result.append(0)

    for i in range(len(pattern), len(s)):
        window_count[s[i]] += 1
        window_count[s[i - len(pattern)]] -= 1
        if window_count[s[i - len(pattern)]] == 0:
            del window_count[s[i - len(pattern)]]

        if window_count == pattern_count:
            result.append(i - len(pattern) + 1)

    return result
```

### 2. Variable Window with Min/Max
```python
from collections import Counter

def min_window_with_all_chars(s, t):
    """Minimum window containing all characters of t"""
    if not s or not t:
        return ""

    target_count = Counter(t)
    window_count = Counter()
    required = len(target_count)
    formed = 0

    left = 0
    min_len = float('inf')
    min_left = 0

    for right in range(len(s)):
        char = s[right]
        window_count[char] += 1

        if char in target_count and window_count[char] == target_count[char]:
            formed += 1

        # Contract window
        while formed == required:
            if right - left + 1 < min_len:
                min_len = right - left + 1
                min_left = left

            char = s[left]
            window_count[char] -= 1
            if char in target_count and window_count[char] < target_count[char]:
                formed -= 1
            left += 1

    return "" if min_len == float('inf') else s[min_left:min_left + min_len]
```

### 3. Multiple Patterns
```python
from collections import Counter

def find_multiple_patterns(s, patterns):
    """Find any match for multiple patterns"""
    result = []

    for pattern in patterns:
        pattern_count = Counter(pattern)
        window_count = Counter()

        for i in range(len(s)):
            window_count[s[i]] += 1

            if i >= len(pattern):
                left_char = s[i - len(pattern)]
                window_count[left_char] -= 1
                if window_count[left_char] == 0:
                    del window_count[left_char]

            if window_count == pattern_count:
                result.append((i - len(pattern) + 1, pattern))

    return result
```

### 4. Character Frequency Within Range
```python
def find_frequency_in_range(s, char_freq_range):
    """
    Find windows where character frequencies are within specified ranges
    char_freq_range: {char: (min, max)}
    """
    result = []
    # Implementation similar to above patterns
    # Check if all characters in window meet frequency requirements
    pass
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Fixed Window Anagram | O(n) | O(1) | n = length of string |
| Variable Window Min/Max | O(n + m) | O(m) | m = pattern size |
| Array (26 letters) | O(n) | O(1) | Constant space |
| HashMap (all chars) | O(n) | O(min(n,m)) | m = charset size |
| Comparison (naive) | O(n × 26) | O(1) | Compare arrays each step |
| Comparison (optimized) | O(n) | O(1) | Track match count |

**Key Insight:** Array comparison is O(26) = O(1) for lowercase letters, but tracking match count is more efficient in practice.

## Optimization Techniques

### 1. Use Array for Limited Character Set
```python
# For lowercase letters a-z
count = [0] * 26
# Access: count[ord(char) - ord('a')]

# For all ASCII
count = [0] * 128
# Access: count[ord(char)]
```

### 2. Track Match Count Instead of Full Comparison
```python
# Instead of: if window_count == pattern_count (O(26))
# Use: if matches == 26 (O(1))

matches = sum(window_count[i] == pattern_count[i] for i in range(26))
```

### 3. Early Exit
```python
# For existence checking
if match_found:
    return True

# For impossible cases
if len(s) < len(pattern):
    return []
```

### 4. Precompute Pattern Frequency
```python
# Don't count pattern in every function call
pattern_count = Counter(pattern)  # Do once
# Then use pattern_count multiple times
```

## When to Use Each Approach

| Scenario | Best Approach |
|----------|---------------|
| Only lowercase letters | Array [26] |
| All ASCII characters | Array [128] or HashMap |
| Unicode characters | HashMap |
| Single match check | Early exit on first match |
| Find all matches | Store all indices |
| Large pattern | Optimized match tracking |
| Small pattern | Direct comparison okay |

## Common Interview Follow-ups

1. **"What if characters can repeat in pattern?"**
   - Already handled by frequency counting

2. **"What if we want longest/shortest match?"**
   - Track min/max length during iteration

3. **"What about case sensitivity?"**
   - Convert to lowercase or use case-sensitive comparison

4. **"Can we optimize space?"**
   - Use array instead of HashMap for fixed character set

5. **"What if pattern is longer than string?"**
   - Check length first, return empty result

## Related Patterns
- Pattern 8: Fixed Size Sliding Window (basic sliding technique)
- Pattern 9: Variable Size Sliding Window (for min/max window problems)
- Pattern 76: Minimum Window Substring (advanced frequency matching)
- Hash Table patterns (for frequency counting)

---

**Previous Pattern:** [Pattern 10: Monotonic Queue](../Pattern-10-Monotonic-Queue/README.md)
**Next Category:** [Tree Traversal Patterns](../../03-Tree-Traversal-Patterns/README.md)
