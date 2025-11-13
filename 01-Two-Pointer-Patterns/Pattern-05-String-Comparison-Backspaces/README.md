# Pattern 5: String Comparison with Backspaces

## Overview
This specialized two-pointer pattern handles string or sequence comparisons where backspace characters (or similar operations) can modify the final result. The key insight is processing strings from right to left to handle deletions efficiently without actually building the final strings.

## Key Characteristics
- Process strings from right to left (reverse traversal)
- Track skip/backspace counts
- Compare characters that aren't deleted
- Time Complexity: O(n + m)
- Space Complexity: O(1)

## When to Use This Pattern
- Comparing strings with backspace characters
- Undo/redo operations on sequences
- Stack-like operations represented as strings
- Any problem with deletion operations affecting comparison

## Template Code

```python
def next_valid_char(s, index):
    """
    Helper function to find next valid character
    Returns index of next valid char or -1
    """
    skip = 0

    while index >= 0:
        if s[index] == '#':  # Backspace character
            skip += 1
            index -= 1
        elif skip > 0:
            skip -= 1
            index -= 1
        else:
            break

    return index


def compare_with_backspaces(s, t):
    """
    Template for comparing strings with backspaces
    """
    i, j = len(s) - 1, len(t) - 1

    while i >= 0 or j >= 0:
        # Find next valid character in s
        i = next_valid_char(s, i)

        # Find next valid character in t
        j = next_valid_char(t, j)

        # Compare characters
        if i >= 0 and j >= 0:
            if s[i] != t[j]:
                return False
        elif i >= 0 or j >= 0:
            # One string has more characters
            return False

        i -= 1
        j -= 1

    return True
```

```java
class Solution {
    public boolean compareWithBackspaces(String s, String t) {
        int i = s.length() - 1;
        int j = t.length() - 1;

        while (i >= 0 || j >= 0) {
            i = nextValidChar(s, i);
            j = nextValidChar(t, j);

            if (i >= 0 && j >= 0) {
                if (s.charAt(i) != t.charAt(j)) {
                    return false;
                }
            } else if (i >= 0 || j >= 0) {
                return false;
            }

            i--;
            j--;
        }

        return true;
    }

    private int nextValidChar(String s, int index) {
        int skip = 0;

        while (index >= 0) {
            if (s.charAt(index) == '#') {
                skip++;
                index--;
            } else if (skip > 0) {
                skip--;
                index--;
            } else {
                break;
            }
        }

        return index;
    }
}
```

## Why Process Right to Left?

Processing right to left is crucial because:
1. Backspaces affect characters to the LEFT
2. We can't know final state of left characters until we process backspaces on the right
3. From right to left, we know immediately if a character survives

Example: "ab#c" → Process right to left:
- 'c' survives
- '#' marks skip
- 'b' is skipped
- 'a' survives
- Final: "ac"

## Problems from Spreadsheet

### 1. LC 844: Backspace String Compare
**Difficulty:** Easy

**Problem:** Compare two strings with '#' representing backspace.

**Approach:**
- Process both strings from right to left
- Track skip count for each string
- Compare valid characters
- Return false if mismatch, true if all match

**Time Complexity:** O(n + m)
**Space Complexity:** O(1)

**Code:**
```python
def backspaceCompare(s, t):
    def next_valid(string, index):
        skip = 0
        while index >= 0:
            if string[index] == '#':
                skip += 1
                index -= 1
            elif skip > 0:
                skip -= 1
                index -= 1
            else:
                break
        return index

    i, j = len(s) - 1, len(t) - 1

    while i >= 0 or j >= 0:
        i = next_valid(s, i)
        j = next_valid(t, j)

        # Compare characters
        if i >= 0 and j >= 0:
            if s[i] != t[j]:
                return False
        elif i >= 0 or j >= 0:
            return False

        i -= 1
        j -= 1

    return True
```

**Alternative O(n) space solution:**
```python
def backspaceCompare(s, t):
    def build(string):
        stack = []
        for char in string:
            if char != '#':
                stack.append(char)
            elif stack:
                stack.pop()
        return ''.join(stack)

    return build(s) == build(t)
```

---

### 2. LC 1598: Crawler Log Folder
**Difficulty:** Easy

**Problem:** Find folder depth after operations: "../" (go up), "./" (stay), "folder/" (go down).

**Approach:**
- Similar to backspace concept
- Track depth counter
- "../" is like backspace (decrease depth)
- Regular folders increase depth
- Can't go above root level

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def minOperations(logs):
    depth = 0

    for operation in logs:
        if operation == "../":
            depth = max(0, depth - 1)  # Can't go above root
        elif operation != "./":
            depth += 1

    return depth
```

**Key Insight:** This is a simplified version where "undo" operations are explicit and ordered.

---

### 3. LC 2390: Removing Stars From a String
**Difficulty:** Medium

**Problem:** Remove stars and their closest non-star character to the left.

**Approach:**
- Use stack for O(n) space solution
- Or process with two pointers for in-place modification
- Each star "deletes" previous character

**Time Complexity:** O(n)
**Space Complexity:** O(n) for stack, O(1) if in-place

**Code (Stack approach):**
```python
def removeStars(s):
    stack = []

    for char in s:
        if char == '*':
            if stack:
                stack.pop()
        else:
            stack.append(char)

    return ''.join(stack)
```

**Code (Two pointer approach):**
```python
def removeStars(s):
    s = list(s)
    write = 0

    for read in range(len(s)):
        if s[read] == '*':
            write = max(0, write - 1)
        else:
            s[write] = s[read]
            write += 1

    return ''.join(s[:write])
```

---

## Additional Practice Problems

### 4. LC 20: Valid Parentheses
**Difficulty:** Easy

**Why It's Good Practice:**
- Related concept: matching/canceling pairs
- Uses stack but similar cancellation logic
- Foundation for understanding backspace pattern

**Code:**
```python
def isValid(s):
    stack = []
    pairs = {'(': ')', '[': ']', '{': '}'}

    for char in s:
        if char in pairs:
            stack.append(char)
        elif not stack or pairs[stack.pop()] != char:
            return False

    return not stack
```

---

### 5. LC 1047: Remove All Adjacent Duplicates In String
**Difficulty:** Easy

**Why It's Good Practice:**
- Characters cancel each other like backspaces
- Can be solved with stack or two pointers
- Similar cancellation logic

**Code:**
```python
def removeDuplicates(s):
    stack = []

    for char in s:
        if stack and stack[-1] == char:
            stack.pop()
        else:
            stack.append(char)

    return ''.join(stack)
```

**Two pointer version:**
```python
def removeDuplicates(s):
    s = list(s)
    write = 0

    for read in range(len(s)):
        if write > 0 and s[write - 1] == s[read]:
            write -= 1
        else:
            s[write] = s[read]
            write += 1

    return ''.join(s[:write])
```

---

### 6. LC 946: Validate Stack Sequences
**Difficulty:** Medium

**Why It's Good Practice:**
- Simulating push/pop operations
- Related to backspace concept (pop is like delete)
- Good for understanding operation sequencing

---

## Common Pitfalls

1. **Processing left to right** - Doesn't work for backspaces; must go right to left
2. **Not handling boundary cases** - What if skip count exceeds available characters?
3. **Forgetting to check both strings empty** - One string might have more valid characters
4. **Off-by-one with skip counter** - Ensure skip decrements correctly
5. **Not handling edge cases** - Empty strings, all backspaces, no backspaces

## Tips and Tricks

1. **Think in reverse** - Backspace affects what's before, so process backwards
2. **Skip counter is key** - Track how many characters to skip
3. **Stack alternative** - For O(n) space, stack is often simpler to implement
4. **Test edge cases:**
   - "ab#c" vs "ad#c" → true ("ac" == "ac")
   - "ab##" vs "c#d#" → true ("" == "")
   - "a#c" vs "b" → false ("c" != "b")
5. **Two-pointer in-place** - Useful when modifying single string

## Space Complexity Trade-offs

### O(1) Space (Two Pointers)
- Pros: Constant space, efficient
- Cons: More complex logic, harder to debug
- Best for: Comparison problems, interviews

### O(n) Space (Stack)
- Pros: Simpler logic, easier to understand
- Cons: Extra space required
- Best for: Building final string, easier debugging

## Pattern Variations

### Building Final String
```python
def buildFinalString(s):
    stack = []
    for char in s:
        if char == '#':
            if stack:
                stack.pop()
        else:
            stack.append(char)
    return ''.join(stack)
```

### Counting Valid Characters
```python
def countValidChars(s):
    skip = 0
    count = 0

    for i in range(len(s) - 1, -1, -1):
        if s[i] == '#':
            skip += 1
        elif skip > 0:
            skip -= 1
        else:
            count += 1

    return count
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Compare (Two Pointers) | O(n + m) | O(1) |
| Compare (Stack) | O(n + m) | O(n + m) |
| Build Final String | O(n) | O(n) |
| Count Valid Chars | O(n) | O(1) |

## Related Patterns
- Pattern 64: Parentheses Matching (Stack)
- Pattern 67: Simulation/Backtracking (Stack)
- Pattern 4: In-place Array Modification

---

**Previous Pattern:** [Pattern 4: In-place Array Modification](../Pattern-04-In-Place-Array-Modification/README.md)
**Next Pattern:** [Pattern 6: Expanding From Center](../Pattern-06-Expanding-From-Center/README.md)
