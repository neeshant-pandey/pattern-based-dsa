# Pattern 7: String Reversal with Two Pointers

## Overview
The String Reversal pattern uses two pointers starting at opposite ends to reverse or rearrange string elements. This pattern extends beyond simple reversal to include word-level manipulation, selective reversals, and rotation operations.

## Key Characteristics
- Two pointers at opposite ends moving toward center
- Swap elements as pointers converge
- Can be applied to entire string, words, or segments
- Time Complexity: O(n)
- Space Complexity: O(1) for in-place, O(n) for immutable strings

## When to Use This Pattern
- Reversing entire strings or arrays
- Reversing words in a sentence
- Rotating strings or arrays
- Reversing specific segments
- Palindrome construction

## Template Code

```python
def reverse_string(s):
    """
    Template for in-place string/array reversal
    s: list (Python strings are immutable)
    """
    left, right = 0, len(s) - 1

    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right -= 1


def reverse_range(s, left, right):
    """
    Reverse specific range in string/array
    """
    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right -= 1


def reverse_words(s):
    """
    Reverse word order in a sentence
    Three-step process:
    1. Reverse entire string
    2. Reverse each word individually
    """
    # Convert to list (for in-place modification)
    chars = list(s.strip())

    # Step 1: Reverse entire string
    reverse_range(chars, 0, len(chars) - 1)

    # Step 2: Reverse each word
    start = 0
    for i in range(len(chars) + 1):
        if i == len(chars) or chars[i] == ' ':
            reverse_range(chars, start, i - 1)
            start = i + 1

    return ''.join(chars)
```

```java
class Solution {
    public void reverseString(char[] s) {
        int left = 0, right = s.length - 1;

        while (left < right) {
            char temp = s[left];
            s[left] = s[right];
            s[right] = temp;
            left++;
            right--;
        }
    }

    private void reverse(char[] s, int left, int right) {
        while (left < right) {
            char temp = s[left];
            s[left] = s[right];
            s[right] = temp;
            left++;
            right--;
        }
    }

    public String reverseWords(String s) {
        char[] chars = s.trim().toCharArray();

        // Reverse entire string
        reverse(chars, 0, chars.length - 1);

        // Reverse each word
        int start = 0;
        for (int i = 0; i <= chars.length; i++) {
            if (i == chars.length || chars[i] == ' ') {
                reverse(chars, start, i - 1);
                start = i + 1;
            }
        }

        return new String(chars);
    }
}
```

## Classic Algorithms Using Reversal

### Array Rotation
```python
def rotate_array(arr, k):
    """
    Rotate array right by k positions
    [1,2,3,4,5,6,7], k=3 → [5,6,7,1,2,3,4]
    """
    n = len(arr)
    k %= n

    # Three reversals
    reverse_range(arr, 0, n - 1)      # Reverse all
    reverse_range(arr, 0, k - 1)      # Reverse first k
    reverse_range(arr, k, n - 1)      # Reverse rest

    return arr
```

### String Rotation Check
```python
def is_rotation(s1, s2):
    """
    Check if s2 is rotation of s1
    """
    return len(s1) == len(s2) and s2 in s1 + s1
```

## Problems from Spreadsheet

### 1. LC 151: Reverse Words in a String
**Difficulty:** Medium

**Problem:** Reverse order of words in a string, handle multiple spaces.

**Approach:**
- Three-step algorithm:
  1. Clean up extra spaces
  2. Reverse entire string
  3. Reverse each individual word
- Or use built-in split/reverse/join (simpler but less interview-worthy)

**Time Complexity:** O(n)
**Space Complexity:** O(n) for Python strings (immutable), O(1) if in-place

**Code (Optimal approach):**
```python
def reverseWords(s):
    # Clean and split approach (simpler)
    return ' '.join(reversed(s.split()))


# In-place approach (more interview-relevant)
def reverseWords(s):
    # Remove leading/trailing/multiple spaces
    words = s.split()

    # Reverse word order
    words.reverse()

    return ' '.join(words)


# Character array approach (true in-place for languages like C)
def reverseWords(s):
    # Convert to list, clean spaces
    chars = []
    for word in s.split():
        chars.extend(list(word))
        chars.append(' ')
    chars.pop()  # Remove trailing space

    # Reverse entire string
    reverse_range(chars, 0, len(chars) - 1)

    # Reverse each word
    start = 0
    for i in range(len(chars) + 1):
        if i == len(chars) or chars[i] == ' ':
            reverse_range(chars, start, i - 1)
            start = i + 1

    return ''.join(chars)
```

---

### 2. LC 344: Reverse String
**Difficulty:** Easy

**Problem:** Reverse a string in-place.

**Approach:**
- Classic two-pointer swap
- Start from both ends, swap and move inward
- Most fundamental reversal problem

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def reverseString(s):
    left, right = 0, len(s) - 1

    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right -= 1
```

---

### 3. LC 345: Reverse Vowels of a String
**Difficulty:** Easy

**Problem:** Reverse only vowels in a string.

**Approach:**
- Two pointers from both ends
- Move pointers to find vowels
- Swap vowels when both found
- Leave consonants unchanged

**Time Complexity:** O(n)
**Space Complexity:** O(1) for C/C++, O(n) for Python

**Code:**
```python
def reverseVowels(s):
    vowels = set('aeiouAEIOU')
    s = list(s)
    left, right = 0, len(s) - 1

    while left < right:
        # Move left pointer to vowel
        while left < right and s[left] not in vowels:
            left += 1

        # Move right pointer to vowel
        while left < right and s[right] not in vowels:
            right -= 1

        # Swap vowels
        if left < right:
            s[left], s[right] = s[right], s[left]
            left += 1
            right -= 1

    return ''.join(s)
```

---

### 4. LC 541: Reverse String II
**Difficulty:** Easy

**Problem:** Reverse first k characters for every 2k characters.

**Approach:**
- Process string in chunks of 2k
- Reverse first k characters of each chunk
- Leave rest unchanged if less than k remain

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def reverseStr(s, k):
    s = list(s)

    for i in range(0, len(s), 2 * k):
        # Reverse first k characters (or all remaining if less than k)
        left = i
        right = min(i + k - 1, len(s) - 1)

        while left < right:
            s[left], s[right] = s[right], s[left]
            left += 1
            right -= 1

    return ''.join(s)
```

**Key Insight:** Step by 2k, reverse k characters starting from each step.

---

## Additional Practice Problems

### 5. LC 189: Rotate Array
**Difficulty:** Medium

**Why It's Good Practice:**
- Classic use of multiple reversals
- Shows power of reversal technique
- Foundation for many rotation problems

**Code:**
```python
def rotate(nums, k):
    n = len(nums)
    k %= n

    def reverse(left, right):
        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1

    # Three reversals
    reverse(0, n - 1)      # [7,6,5,4,3,2,1]
    reverse(0, k - 1)      # [5,6,7,4,3,2,1]
    reverse(k, n - 1)      # [5,6,7,1,2,3,4]
```

---

### 6. LC 186: Reverse Words in a String II
**Difficulty:** Medium

**Why It's Good Practice:**
- Same as 151 but with char array (true in-place)
- No extra spaces to handle
- Clean implementation of the algorithm

---

### 7. LC 557: Reverse Words in a String III
**Difficulty:** Easy

**Why It's Good Practice:**
- Reverse each word individually (not word order)
- Good practice for word-level processing
- Combines reversal with iteration

**Code:**
```python
def reverseWords(s):
    words = s.split()
    return ' '.join(word[::-1] for word in words)

# Two-pointer approach
def reverseWords(s):
    s = list(s)
    start = 0

    for i in range(len(s) + 1):
        if i == len(s) or s[i] == ' ':
            # Reverse word from start to i-1
            left, right = start, i - 1
            while left < right:
                s[left], s[right] = s[right], s[left]
                left += 1
                right -= 1
            start = i + 1

    return ''.join(s)
```

---

## Common Pitfalls

1. **String immutability** - In Python/Java, strings are immutable; convert to list/char array
2. **Off-by-one errors** - Be careful with range boundaries
3. **Multiple spaces** - Handle extra spaces in word reversal problems
4. **Empty strings** - Always check for empty input
5. **Rotation value** - Remember to do `k %= n` to handle k > n

## Tips and Tricks

1. **Three reversals for rotation:**
   ```
   Original: [1,2,3,4,5], k=2
   Step 1: Reverse all → [5,4,3,2,1]
   Step 2: Reverse first k → [4,5,3,2,1]
   Step 3: Reverse rest → [4,5,1,2,3]
   ```

2. **Word reversal algorithm:**
   - Reverse entire string
   - Reverse each word
   - Result: words in reverse order

3. **Selective reversal:**
   - Move both pointers to find target elements
   - Only swap when both are targets

4. **In-place requirement:**
   - Convert immutable strings to mutable structures
   - Use same swap pattern

5. **Test cases:**
   - Empty string
   - Single character
   - All vowels / no vowels
   - Multiple spaces

## Common Reversal Patterns

### Full Reversal
```python
def full_reverse(arr):
    left, right = 0, len(arr) - 1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1
```

### Conditional Reversal
```python
def conditional_reverse(arr, condition):
    left, right = 0, len(arr) - 1
    while left < right:
        while left < right and not condition(arr[left]):
            left += 1
        while left < right and not condition(arr[right]):
            right -= 1
        if left < right:
            arr[left], arr[right] = arr[right], arr[left]
            left += 1
            right -= 1
```

### Segment Reversal
```python
def reverse_segments(arr, segment_size):
    for i in range(0, len(arr), segment_size):
        left = i
        right = min(i + segment_size - 1, len(arr) - 1)
        while left < right:
            arr[left], arr[right] = arr[right], arr[left]
            left += 1
            right -= 1
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Reversal | O(n) | O(1) |
| Word Reversal | O(n) | O(n)* |
| Rotation | O(n) | O(1) |
| Conditional Reversal | O(n) | O(1) |

*O(n) in Python due to string immutability, O(1) in languages with mutable strings

## Advanced Applications

### Palindrome Creation
```python
def make_palindrome(s):
    # Find minimum characters to add to make palindrome
    for i in range(len(s)):
        if is_palindrome(s[i:]):
            return s + s[:i][::-1]
```

### String Compression with Reversal
```python
def compress_reverse(s):
    # Compress then reverse, or vice versa
    compressed = compress(s)
    return compressed[::-1]
```

## Related Patterns
- Pattern 1: Converging Two Pointers
- Pattern 6: Expanding From Center (for palindromes)
- Pattern 79: In-place Rotation (for arrays)

---

**Previous Pattern:** [Pattern 6: Expanding From Center](../Pattern-06-Expanding-From-Center/README.md)

**Section Complete!** Continue to [Section 2: Sliding Window Patterns](../../02-Sliding-Window-Patterns/README.md)
