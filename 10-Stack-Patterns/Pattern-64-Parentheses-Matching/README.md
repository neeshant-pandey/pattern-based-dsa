# Pattern 64: Parentheses Matching

## Overview
The Parentheses Matching pattern uses a stack to validate and manipulate bracket sequences. This pattern is fundamental for parsing expressions, validating syntax, and solving problems involving nested structures. The stack's LIFO (Last In, First Out) property perfectly matches the nested nature of parentheses.

## Key Characteristics
- Uses stack to track opening brackets
- Pop from stack when encountering matching closing bracket
- Stack should be empty at the end for valid sequences
- Can track indices for substring problems
- Time Complexity: O(n) - single pass through string
- Space Complexity: O(n) - worst case all opening brackets

## When to Use This Pattern
- Validating balanced parentheses/brackets
- Finding minimum additions/removals to make valid sequence
- Calculating longest valid parentheses substring
- Removing invalid parentheses
- Problems involving nested structures
- When you see keywords: "valid", "balanced", "parentheses", "brackets"

## Template Code

```python
def is_valid_parentheses(s):
    """
    Template for validating parentheses
    """
    stack = []
    pairs = {'(': ')', '[': ']', '{': '}'}

    for char in s:
        if char in pairs:  # Opening bracket
            stack.append(char)
        else:  # Closing bracket
            if not stack or pairs[stack[-1]] != char:
                return False
            stack.pop()

    return len(stack) == 0

def longest_valid_parentheses(s):
    """
    Template for finding longest valid substring
    """
    stack = [-1]  # Initialize with -1 as base
    max_length = 0

    for i, char in enumerate(s):
        if char == '(':
            stack.append(i)
        else:  # char == ')'
            stack.pop()
            if not stack:
                stack.append(i)  # New base
            else:
                max_length = max(max_length, i - stack[-1])

    return max_length
```

```java
class Solution {
    public boolean isValid(String s) {
        Stack<Character> stack = new Stack<>();
        Map<Character, Character> pairs = new HashMap<>();
        pairs.put('(', ')');
        pairs.put('[', ']');
        pairs.put('{', '}');

        for (char c : s.toCharArray()) {
            if (pairs.containsKey(c)) {
                stack.push(c);
            } else {
                if (stack.isEmpty() || pairs.get(stack.peek()) != c) {
                    return false;
                }
                stack.pop();
            }
        }

        return stack.isEmpty();
    }
}
```

## Visual Representation

```
Input: "({[]})"

Step-by-step:
i=0, char='(': stack = ['(']
i=1, char='{': stack = ['(', '{']
i=2, char='[': stack = ['(', '{', '[']
i=3, char=']': matches '[', pop → stack = ['(', '{']
i=4, char='}': matches '{', pop → stack = ['(']
i=5, char=')': matches '(', pop → stack = []

Result: Valid (stack is empty)

Invalid Example: "({[})"
i=0, char='(': stack = ['(']
i=1, char='{': stack = ['(', '{']
i=2, char='[': stack = ['(', '{', '[']
i=3, char='}': expecting ']' but got '}' → Invalid!
```

## Problems from Spreadsheet

### 1. LC 20: Valid Parentheses
**Difficulty:** Easy

**Problem:** Given a string containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

**Approach:**
- Use stack to track opening brackets
- When encountering opening bracket, push to stack
- When encountering closing bracket, check if it matches top of stack
- Valid if stack is empty at the end

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def isValid(s):
    stack = []
    pairs = {'(': ')', '[': ']', '{': '}'}

    for char in s:
        if char in pairs:
            stack.append(char)
        else:
            if not stack or pairs[stack[-1]] != char:
                return False
            stack.pop()

    return len(stack) == 0
```

**Java Solution:**
```java
public boolean isValid(String s) {
    Stack<Character> stack = new Stack<>();

    for (char c : s.toCharArray()) {
        if (c == '(') stack.push(')');
        else if (c == '[') stack.push(']');
        else if (c == '{') stack.push('}');
        else if (stack.isEmpty() || stack.pop() != c) {
            return false;
        }
    }

    return stack.isEmpty();
}
```

---

### 2. LC 32: Longest Valid Parentheses
**Difficulty:** Hard

**Problem:** Given a string containing just '(' and ')', find the length of the longest valid parentheses substring.

**Approach:**
- Use stack to store indices
- Initialize stack with -1 as base index
- For '(': push index
- For ')': pop, then calculate length using current index - stack top
- If stack becomes empty, push current index as new base

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def longestValidParentheses(s):
    stack = [-1]  # Base index
    max_length = 0

    for i, char in enumerate(s):
        if char == '(':
            stack.append(i)
        else:
            stack.pop()
            if not stack:
                # No matching '(', use as new base
                stack.append(i)
            else:
                # Calculate length from base
                max_length = max(max_length, i - stack[-1])

    return max_length
```

**Java Solution:**
```java
public int longestValidParentheses(String s) {
    Stack<Integer> stack = new Stack<>();
    stack.push(-1);
    int maxLen = 0;

    for (int i = 0; i < s.length(); i++) {
        if (s.charAt(i) == '(') {
            stack.push(i);
        } else {
            stack.pop();
            if (stack.isEmpty()) {
                stack.push(i);
            } else {
                maxLen = Math.max(maxLen, i - stack.peek());
            }
        }
    }

    return maxLen;
}
```

**Alternative DP Solution:**
```python
def longestValidParentheses(s):
    n = len(s)
    if n < 2:
        return 0

    dp = [0] * n
    max_length = 0

    for i in range(1, n):
        if s[i] == ')':
            if s[i-1] == '(':
                # Case: ...()
                dp[i] = (dp[i-2] if i >= 2 else 0) + 2
            elif i - dp[i-1] - 1 >= 0 and s[i - dp[i-1] - 1] == '(':
                # Case: ...))
                dp[i] = dp[i-1] + 2 + (dp[i - dp[i-1] - 2] if i - dp[i-1] - 2 >= 0 else 0)

            max_length = max(max_length, dp[i])

    return max_length
```

---

### 3. LC 921: Minimum Add to Make Parentheses Valid
**Difficulty:** Medium

**Problem:** Given a string of '(' and ')' parentheses, return the minimum number of parentheses to add to make the string valid.

**Approach:**
- Track unmatched opening and closing brackets
- Increment open counter for '('
- For ')': if we have unmatched '(', match it; otherwise increment close counter
- Return sum of unmatched opening and closing brackets

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def minAddToMakeValid(s):
    open_needed = 0   # Unmatched '('
    close_needed = 0  # Unmatched ')'

    for char in s:
        if char == '(':
            open_needed += 1
        else:  # char == ')'
            if open_needed > 0:
                open_needed -= 1  # Match with previous '('
            else:
                close_needed += 1  # No '(' to match

    return open_needed + close_needed
```

**Java Solution:**
```java
public int minAddToMakeValid(String s) {
    int openNeeded = 0;
    int closeNeeded = 0;

    for (char c : s.toCharArray()) {
        if (c == '(') {
            openNeeded++;
        } else {
            if (openNeeded > 0) {
                openNeeded--;
            } else {
                closeNeeded++;
            }
        }
    }

    return openNeeded + closeNeeded;
}
```

**Stack Solution:**
```python
def minAddToMakeValid(s):
    stack = []

    for char in s:
        if char == ')' and stack and stack[-1] == '(':
            stack.pop()
        else:
            stack.append(char)

    return len(stack)
```

---

### 4. LC 1249: Minimum Remove to Make Valid Parentheses
**Difficulty:** Medium

**Problem:** Given a string with '(', ')' and lowercase letters, remove minimum parentheses to make the result valid.

**Approach:**
- First pass: identify indices of invalid parentheses using stack
- Track indices of unmatched '(' in stack
- Track indices of unmatched ')' in set
- Second pass: build result excluding invalid indices

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def minRemoveToMakeValid(s):
    stack = []  # Indices of unmatched '('
    to_remove = set()

    # Find all invalid parentheses
    for i, char in enumerate(s):
        if char == '(':
            stack.append(i)
        elif char == ')':
            if stack:
                stack.pop()
            else:
                to_remove.add(i)  # Unmatched ')'

    # Remaining in stack are unmatched '('
    to_remove.update(stack)

    # Build result excluding invalid indices
    return ''.join(s[i] for i in range(len(s)) if i not in to_remove)
```

**Java Solution:**
```java
public String minRemoveToMakeValid(String s) {
    Stack<Integer> stack = new Stack<>();
    Set<Integer> toRemove = new HashSet<>();

    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c == '(') {
            stack.push(i);
        } else if (c == ')') {
            if (!stack.isEmpty()) {
                stack.pop();
            } else {
                toRemove.add(i);
            }
        }
    }

    while (!stack.isEmpty()) {
        toRemove.add(stack.pop());
    }

    StringBuilder result = new StringBuilder();
    for (int i = 0; i < s.length(); i++) {
        if (!toRemove.contains(i)) {
            result.append(s.charAt(i));
        }
    }

    return result.toString();
}
```

**Two-Pass Solution:**
```python
def minRemoveToMakeValid(s):
    # Convert to list for easier manipulation
    chars = list(s)
    stack = []

    # Mark invalid parentheses as empty string
    for i, char in enumerate(chars):
        if char == '(':
            stack.append(i)
        elif char == ')':
            if stack:
                stack.pop()
            else:
                chars[i] = ''

    # Remove remaining unmatched '('
    while stack:
        chars[stack.pop()] = ''

    return ''.join(chars)
```

---

### 5. LC 1963: Minimum Number of Swaps to Make String Balanced
**Difficulty:** Medium

**Problem:** Given a string of '[' and ']' brackets, you can swap any two characters. Return minimum swaps to make the string balanced.

**Approach:**
- Track unbalanced closing brackets
- When we see ']' without matching '[', it needs to be swapped
- Count maximum imbalance (max unmatched ']')
- Minimum swaps = (max_imbalance + 1) / 2

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def minSwaps(s):
    balance = 0
    max_imbalance = 0

    for char in s:
        if char == '[':
            balance += 1
        else:  # char == ']'
            balance -= 1

        # Track maximum negative balance (unmatched ']')
        max_imbalance = min(max_imbalance, balance)

    # Each swap fixes 2 brackets
    return (-max_imbalance + 1) // 2
```

**Java Solution:**
```java
public int minSwaps(String s) {
    int balance = 0;
    int maxImbalance = 0;

    for (char c : s.toCharArray()) {
        if (c == '[') {
            balance++;
        } else {
            balance--;
        }
        maxImbalance = Math.min(maxImbalance, balance);
    }

    return (-maxImbalance + 1) / 2;
}
```

**Detailed Explanation:**
```python
def minSwaps(s):
    """
    Example: "]]][[["
    - After optimal swaps: "[][]" or "[[][]]"

    We need to count how many unmatched ']' we have.
    Each swap can fix 2 unmatched brackets.

    "]]][[[":
    i=0: ']', balance=-1, max_imbalance=-1
    i=1: ']', balance=-2, max_imbalance=-2
    i=2: ']', balance=-3, max_imbalance=-3
    i=3: '[', balance=-2, max_imbalance=-3
    i=4: '[', balance=-1, max_imbalance=-3
    i=5: '[', balance=0,  max_imbalance=-3

    max_imbalance = -3 means 3 unmatched ']'
    swaps = (-(-3) + 1) // 2 = (3 + 1) // 2 = 2
    """
    balance = 0
    max_imbalance = 0

    for char in s:
        balance += 1 if char == '[' else -1
        max_imbalance = min(max_imbalance, balance)

    return (-max_imbalance + 1) // 2
```

---

## Additional Practice Problems

### 6. LC 301: Remove Invalid Parentheses
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced version of LC 1249
- Requires finding ALL valid strings (not just one)
- Combines BFS/DFS with parentheses validation
- Good for understanding backtracking with constraints

**Code:**
```python
def removeInvalidParentheses(s):
    def is_valid(s):
        count = 0
        for char in s:
            if char == '(':
                count += 1
            elif char == ')':
                count -= 1
                if count < 0:
                    return False
        return count == 0

    # BFS to find minimum removals
    level = {s}
    while level:
        valid = [s for s in level if is_valid(s)]
        if valid:
            return valid

        # Generate next level by removing one parenthesis
        next_level = set()
        for s in level:
            for i, char in enumerate(s):
                if char in '()':
                    next_level.add(s[:i] + s[i+1:])
        level = next_level

    return [""]
```

---

### 7. LC 856: Score of Parentheses
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses stack to calculate nested parentheses values
- Each () = 1, nesting doubles the value
- Good for understanding value computation with stack
- Combines matching with arithmetic operations

**Code:**
```python
def scoreOfParentheses(s):
    stack = [0]  # Initialize with 0 for current level

    for char in s:
        if char == '(':
            stack.append(0)  # New level
        else:
            val = stack.pop()
            # () gets 1, nested gets 2 * inner value
            stack[-1] += max(2 * val, 1)

    return stack[0]
```

---

### 8. LC 678: Valid Parenthesis String
**Difficulty:** Medium

**Why It's Good Practice:**
- Extends basic validation with wildcards ('*' can be '(', ')' or empty)
- Requires tracking range of possible valid states
- Good for understanding interval-based validation
- Alternative: can use greedy approach with min/max counters

**Code:**
```python
def checkValidString(s):
    # Track range of possible open parentheses count
    min_open = 0  # Minimum possible open '('
    max_open = 0  # Maximum possible open '('

    for char in s:
        if char == '(':
            min_open += 1
            max_open += 1
        elif char == ')':
            min_open -= 1
            max_open -= 1
        else:  # char == '*'
            min_open -= 1  # Treat as ')'
            max_open += 1  # Treat as '('

        if max_open < 0:
            return False
        min_open = max(0, min_open)

    return min_open == 0
```

---

## Common Pitfalls

1. **Forgetting to check empty stack:**
   - Always check if stack is empty before popping
   ```python
   if not stack:  # Check before pop!
       return False
   ```

2. **Not tracking indices:**
   - For substring problems, store indices not characters
   ```python
   stack.append(i)  # Store index, not char
   ```

3. **Wrong base initialization:**
   - For longest valid parentheses, initialize stack with -1
   ```python
   stack = [-1]  # Correct
   stack = []    # Wrong - will give incorrect lengths
   ```

4. **Incorrect swap calculation:**
   - Each swap fixes 2 positions, not 1
   ```python
   swaps = (unmatched + 1) // 2  # Correct
   swaps = unmatched  # Wrong
   ```

5. **Building result inefficiently:**
   - Use set for O(1) lookup of invalid indices
   ```python
   to_remove = set(stack)  # O(1) lookup
   # Better than checking if i in list
   ```

## Tips and Tricks

1. **Stack for matching:**
   ```python
   # Push opening, pop on matching closing
   if char in '([{':
       stack.append(char)
   elif stack and pairs[stack[-1]] == char:
       stack.pop()
   ```

2. **Index-based stack for substrings:**
   ```python
   stack = [-1]  # Base index
   # Length = current_index - stack[-1]
   ```

3. **Counter for simple validation:**
   ```python
   # For single bracket type, counter is enough
   count = 0
   for char in s:
       count += 1 if char == '(' else -1
       if count < 0: return False
   return count == 0
   ```

4. **Two-pass for removal:**
   ```python
   # Pass 1: Find invalid indices
   # Pass 2: Build result excluding them
   ```

5. **Greedy for wildcards:**
   ```python
   # Track min/max possible open brackets
   # Adjust range based on each character
   ```

## Pattern Variations

### 1. Basic Validation
```python
def is_valid(s):
    stack = []
    for char in s:
        if char == '(':
            stack.append(char)
        elif not stack:
            return False
        else:
            stack.pop()
    return len(stack) == 0
```

### 2. Count Additions
```python
def min_add(s):
    open_count = close_count = 0
    for char in s:
        if char == '(':
            open_count += 1
        elif open_count > 0:
            open_count -= 1
        else:
            close_count += 1
    return open_count + close_count
```

### 3. Index Tracking for Removal
```python
def remove_invalid(s):
    stack = []
    invalid = set()

    for i, char in enumerate(s):
        if char == '(':
            stack.append(i)
        elif char == ')':
            if stack:
                stack.pop()
            else:
                invalid.add(i)

    invalid.update(stack)
    return ''.join(c for i, c in enumerate(s) if i not in invalid)
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Valid Parentheses (LC 20) | O(n) | O(n) | Stack stores up to n/2 opening brackets |
| Longest Valid (LC 32) | O(n) | O(n) | Stack-based or DP solution |
| Min Add (LC 921) | O(n) | O(1) | Counter-based, no stack needed |
| Min Remove (LC 1249) | O(n) | O(n) | Set for invalid indices |
| Min Swaps (LC 1963) | O(n) | O(1) | Track max imbalance |

## Related Patterns
- Pattern 66: Expression Evaluation (uses stack with operators)
- Pattern 67: Simulation/Backtracking (stack for state)
- Pattern 10: Monotonic Queue (similar stack usage)

---

**Next Pattern:** [Pattern 65: Monotonic Stack](../Pattern-65-Monotonic-Stack/README.md)
