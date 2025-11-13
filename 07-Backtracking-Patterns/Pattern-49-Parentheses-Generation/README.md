# Pattern 49: Parentheses Generation

## Overview
The Parentheses Generation pattern uses backtracking to generate valid sequences where opening and closing elements must be properly balanced. The key insight is maintaining two counters: one for opening elements and one for closing elements, with the constraint that closing elements can only be added when they don't exceed opening elements. This pattern extends beyond parentheses to any problem requiring balanced pairs or valid sequencing.

## Key Characteristics
- Generate valid balanced sequences
- Two counters: open count and close count
- Constraint: close_count ≤ open_count at all times
- Build sequence incrementally with validity checks
- Time Complexity: O(4^n / √n) - Catalan number
- Space Complexity: O(n) for recursion depth

## When to Use This Pattern
- Generating valid parentheses combinations
- Balanced bracket sequences
- Valid expression generation
- Removing invalid parentheses
- Problems with opening/closing pairs
- Sequence validity with constraints

## Backtracking Template

```python
def generateParenthesis(n):
    """
    Template for generating valid parentheses
    """
    result = []

    def backtrack(current, open_count, close_count):
        # Base case: generated complete valid sequence
        if len(current) == 2 * n:
            result.append(''.join(current))
            return

        # Add opening parenthesis if we haven't used all
        if open_count < n:
            current.append('(')
            backtrack(current, open_count + 1, close_count)
            current.pop()

        # Add closing parenthesis if it won't exceed opening
        if close_count < open_count:
            current.append(')')
            backtrack(current, open_count, close_count + 1)
            current.pop()

    backtrack([], 0, 0)
    return result
```

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack(result, new StringBuilder(), 0, 0, n);
        return result;
    }

    private void backtrack(List<String> result, StringBuilder current,
                          int open, int close, int n) {
        if (current.length() == 2 * n) {
            result.add(current.toString());
            return;
        }

        if (open < n) {
            current.append('(');
            backtrack(result, current, open + 1, close, n);
            current.deleteCharAt(current.length() - 1);
        }

        if (close < open) {
            current.append(')');
            backtrack(result, current, open, close + 1, n);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

## Decision Tree Visualization

```
Input: n = 3 (need 3 pairs)

Decision Tree (showing valid paths only):
                           ""
                           |
                          "("
                    /            \
                 "("              "()"
              /     \          /      \
           "(()"   "((("    "()"      "(("
          /   \      |       |    /      \
      "(()"  "(((" ...     "()(" ...    ...
      ...     ...          ...

Complete visualization for n=2:
                    "" (open=0, close=0)
                    |
                   "(" (open=1, close=0)
              /            \
        "((" (1,0)        "()" (1,1)
         |                 |
      "(()" (2,1)        "()(" (2,1)
         |                 |
      "(())" ✓           "()()" ✓

All valid combinations for n=3:
1. ((()))
2. (()())
3. (())()
4. ()(())
5. ()()()

Total valid combinations: Catalan number C_n = (2n)! / ((n+1)! * n!)
For n=3: C_3 = 5
```

## Constraint Visualization

```
Valid vs Invalid States:

Rule 1: open_count ≤ n
Rule 2: close_count ≤ open_count

Valid:
"(()"  -> open=2, close=1 ✓ (1 < 2)
"(())" -> open=2, close=2 ✓ (2 = 2)

Invalid:
"())"  -> open=1, close=2 ✗ (2 > 1)
"((("  -> open=3, close=0 ✗ (3 > n=2)

State space:
- At each step: try adding '(' or ')'
- Only add '(' if open < n
- Only add ')' if close < open
- This pruning ensures only valid sequences generated
```

## Problems from Spreadsheet

### 1. LC 22: Generate Parentheses
**Difficulty:** Medium

**Problem:** Given n pairs of parentheses, generate all combinations of well-formed parentheses.

**Approach:**
- Use backtracking with open and close counters
- Add '(' when open_count < n
- Add ')' when close_count < open_count
- Collect when length reaches 2n

**Time Complexity:** O(4^n / √n) - nth Catalan number
**Space Complexity:** O(n) for recursion depth

**Code:**
```python
def generateParenthesis(n):
    result = []

    def backtrack(current, open_count, close_count):
        if len(current) == 2 * n:
            result.append(current)
            return

        if open_count < n:
            backtrack(current + '(', open_count + 1, close_count)

        if close_count < open_count:
            backtrack(current + ')', open_count, close_count + 1)

    backtrack('', 0, 0)
    return result

# Alternative with list (more efficient)
def generateParenthesis_v2(n):
    result = []

    def backtrack(current, open_count, close_count):
        if len(current) == 2 * n:
            result.append(''.join(current))
            return

        if open_count < n:
            current.append('(')
            backtrack(current, open_count + 1, close_count)
            current.pop()

        if close_count < open_count:
            current.append(')')
            backtrack(current, open_count, close_count + 1)
            current.pop()

    backtrack([], 0, 0)
    return result
```

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack(result, new StringBuilder(), 0, 0, n);
        return result;
    }

    private void backtrack(List<String> result, StringBuilder current,
                          int open, int close, int n) {
        if (current.length() == 2 * n) {
            result.add(current.toString());
            return;
        }

        if (open < n) {
            current.append('(');
            backtrack(result, current, open + 1, close, n);
            current.deleteCharAt(current.length() - 1);
        }

        if (close < open) {
            current.append(')');
            backtrack(result, current, open, close + 1, n);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

---

### 2. LC 301: Remove Invalid Parentheses
**Difficulty:** Hard

**Problem:** Remove the minimum number of invalid parentheses to make the input string valid. Return all possible results.

**Approach:**
- First, count minimum removals needed
- Use BFS or backtracking to generate all possibilities
- Track removed count for left and right parens
- Validate each generated string
- Use set to avoid duplicates

**Time Complexity:** O(2^n) in worst case
**Space Complexity:** O(n) for recursion

**Code:**
```python
def removeInvalidParentheses(s):
    """
    Remove minimum invalid parentheses using backtracking
    """
    # Step 1: Count minimum removals needed
    def count_removals(s):
        left_remove = right_remove = 0
        for char in s:
            if char == '(':
                left_remove += 1
            elif char == ')':
                if left_remove > 0:
                    left_remove -= 1
                else:
                    right_remove += 1
        return left_remove, right_remove

    # Step 2: Check if string is valid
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

    # Step 3: Backtracking
    result = []
    left_remove, right_remove = count_removals(s)

    def backtrack(index, left_rem, right_rem, left_count, current):
        # Base case: processed all characters
        if index == len(s):
            if left_rem == 0 and right_rem == 0 and left_count == 0:
                result.append(''.join(current))
            return

        char = s[index]

        # Option 1: Remove current character if it's a parenthesis
        if char == '(' and left_rem > 0:
            backtrack(index + 1, left_rem - 1, right_rem, left_count, current)
        if char == ')' and right_rem > 0:
            backtrack(index + 1, left_rem, right_rem - 1, left_count, current)

        # Option 2: Keep current character
        current.append(char)

        if char == '(':
            backtrack(index + 1, left_rem, right_rem, left_count + 1, current)
        elif char == ')':
            if left_count > 0:
                backtrack(index + 1, left_rem, right_rem, left_count - 1, current)
        else:
            backtrack(index + 1, left_rem, right_rem, left_count, current)

        current.pop()

    backtrack(0, left_remove, right_remove, 0, [])

    # Remove duplicates
    return list(set(result))


# Alternative BFS approach
def removeInvalidParentheses_bfs(s):
    from collections import deque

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

    visited = set([s])
    queue = deque([s])
    result = []
    found = False

    while queue:
        string = queue.popleft()

        if is_valid(string):
            result.append(string)
            found = True

        if found:
            continue

        # Try removing each parenthesis
        for i in range(len(string)):
            if string[i] not in '()':
                continue

            new_string = string[:i] + string[i+1:]
            if new_string not in visited:
                visited.add(new_string)
                queue.append(new_string)

    return result
```

```java
class Solution {
    public List<String> removeInvalidParentheses(String s) {
        List<String> result = new ArrayList<>();
        int[] removals = countRemovals(s);
        Set<String> visited = new HashSet<>();
        backtrack(s, 0, removals[0], removals[1], 0,
                 new StringBuilder(), visited, result);
        return result;
    }

    private int[] countRemovals(String s) {
        int left = 0, right = 0;
        for (char c : s.toCharArray()) {
            if (c == '(') {
                left++;
            } else if (c == ')') {
                if (left > 0) left--;
                else right++;
            }
        }
        return new int[]{left, right};
    }

    private void backtrack(String s, int index, int leftRem, int rightRem,
                          int leftCount, StringBuilder current,
                          Set<String> visited, List<String> result) {
        if (index == s.length()) {
            if (leftRem == 0 && rightRem == 0 && leftCount == 0) {
                String str = current.toString();
                if (!visited.contains(str)) {
                    visited.add(str);
                    result.add(str);
                }
            }
            return;
        }

        char c = s.charAt(index);

        // Try removing
        if (c == '(' && leftRem > 0) {
            backtrack(s, index + 1, leftRem - 1, rightRem,
                     leftCount, current, visited, result);
        }
        if (c == ')' && rightRem > 0) {
            backtrack(s, index + 1, leftRem, rightRem - 1,
                     leftCount, current, visited, result);
        }

        // Keep character
        current.append(c);
        if (c == '(') {
            backtrack(s, index + 1, leftRem, rightRem,
                     leftCount + 1, current, visited, result);
        } else if (c == ')' && leftCount > 0) {
            backtrack(s, index + 1, leftRem, rightRem,
                     leftCount - 1, current, visited, result);
        } else if (c != '(' && c != ')') {
            backtrack(s, index + 1, leftRem, rightRem,
                     leftCount, current, visited, result);
        }
        current.deleteCharAt(current.length() - 1);
    }
}
```

---

## Additional Practice Problems

### 3. LC 20: Valid Parentheses
**Difficulty:** Easy

**Why It's Good Practice:**
- Foundation for understanding balanced parentheses
- Uses stack to validate sequences
- Not backtracking but essential prerequisite
- Understanding what makes parentheses valid

**Approach:**
- Use stack to track opening brackets
- Push opening brackets onto stack
- For closing brackets, check if matching opening on top
- Valid if stack empty at end

**Code:**
```python
def isValid(s):
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}

    for char in s:
        if char in mapping:
            # Closing bracket
            top = stack.pop() if stack else '#'
            if mapping[char] != top:
                return False
        else:
            # Opening bracket
            stack.append(char)

    return len(stack) == 0
```

---

### 4. LC 32: Longest Valid Parentheses
**Difficulty:** Hard

**Why It's Good Practice:**
- Finding longest valid substring
- Dynamic programming or stack approach
- Understanding continuous validity
- Related to parentheses validation

**Approach:**
- Use DP or stack
- DP: dp[i] = length of longest valid ending at i
- Stack: track indices for calculating lengths

**Code:**
```python
def longestValidParentheses(s):
    # Stack approach
    stack = [-1]
    max_length = 0

    for i in range(len(s)):
        if s[i] == '(':
            stack.append(i)
        else:
            stack.pop()
            if not stack:
                stack.append(i)
            else:
                max_length = max(max_length, i - stack[-1])

    return max_length

# DP approach
def longestValidParentheses_dp(s):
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
            elif i - dp[i-1] > 0 and s[i - dp[i-1] - 1] == '(':
                # Case: ...))
                dp[i] = dp[i-1] + 2 + (dp[i - dp[i-1] - 2] if i - dp[i-1] >= 2 else 0)

            max_length = max(max_length, dp[i])

    return max_length
```

---

### 5. LC 241: Different Ways to Add Parentheses
**Difficulty:** Medium

**Why It's Good Practice:**
- Different application of parentheses concept
- Divide and conquer with memoization
- Generate all possible computation orders
- Understanding expression parsing

**Approach:**
- For each operator, split expression
- Recursively compute left and right parts
- Combine results with operator
- Use memoization to avoid recomputation

**Code:**
```python
def diffWaysToCompute(expression):
    memo = {}

    def compute(expr):
        if expr in memo:
            return memo[expr]

        result = []

        # Try splitting at each operator
        for i, char in enumerate(expr):
            if char in '+-*':
                # Divide: compute left and right parts
                left = compute(expr[:i])
                right = compute(expr[i+1:])

                # Conquer: combine results
                for l in left:
                    for r in right:
                        if char == '+':
                            result.append(l + r)
                        elif char == '-':
                            result.append(l - r)
                        else:  # '*'
                            result.append(l * r)

        # Base case: pure number
        if not result:
            result.append(int(expr))

        memo[expr] = result
        return result

    return compute(expression)
```

---

## Pruning Techniques

### 1. Count-Based Pruning
```python
def backtrack(current, open_count, close_count, n):
    # Prune: too many opening parentheses
    if open_count > n:
        return

    # Prune: too many closing parentheses
    if close_count > open_count:
        return

    # Continue backtracking...
```

### 2. Early Termination
```python
def backtrack(current, open_count, close_count, n):
    # Complete sequence found
    if len(current) == 2 * n:
        result.append(''.join(current))
        return  # Stop this branch

    # Try adding parentheses...
```

### 3. Balance Tracking
```python
def backtrack(index, balance, current):
    # Prune: negative balance (more closing than opening)
    if balance < 0:
        return

    # Prune: balance too high (can't close all)
    if balance > n - index:
        return
```

### 4. Validity Checking
```python
def backtrack(current):
    # Check validity before continuing
    if not is_potentially_valid(current):
        return

    # Continue exploration...
```

## Common Pitfalls

1. **Wrong Counter Comparison:**
   ```python
   # WRONG: Allow close when equal to n
   if close_count < n:
       current.append(')')

   # CORRECT: Close must be less than open
   if close_count < open_count:
       current.append(')')
   ```

2. **Forgetting Bounds Check:**
   ```python
   # WRONG: No upper bound on open
   if open_count >= 0:
       current.append('(')

   # CORRECT: Open must be less than n
   if open_count < n:
       current.append('(')
   ```

3. **String Concatenation Inefficiency:**
   ```python
   # Less efficient: creates new string each time
   backtrack(current + '(', ...)

   # More efficient: use list
   current.append('(')
   backtrack(current, ...)
   current.pop()
   ```

4. **Not Checking Base Case:**
   ```python
   # WRONG: Check only one condition
   if len(current) == 2 * n:
       result.append(current)

   # CORRECT: May need additional validation
   if len(current) == 2 * n and is_valid(current):
       result.append(current)
   ```

5. **Duplicate Results:**
   - In remove invalid parentheses problem
   - Use set to track visited states
   - Or check before adding to result

## Tips and Tricks

1. **Standard Template:**
   ```python
   def backtrack(current, open_count, close_count, n):
       # Base case
       if len(current) == 2 * n:
           result.append(''.join(current))
           return

       # Add '(' if possible
       if open_count < n:
           current.append('(')
           backtrack(current, open_count + 1, close_count, n)
           current.pop()

       # Add ')' if possible
       if close_count < open_count:
           current.append(')')
           backtrack(current, open_count, close_count + 1, n)
           current.pop()
   ```

2. **Validation Function:**
   ```python
   def is_valid(s):
       balance = 0
       for char in s:
           if char == '(':
               balance += 1
           elif char == ')':
               balance -= 1
               if balance < 0:
                   return False
       return balance == 0
   ```

3. **Count Minimum Removals:**
   ```python
   def count_removals(s):
       left_remove = right_remove = 0
       for char in s:
           if char == '(':
               left_remove += 1
           elif char == ')':
               if left_remove > 0:
                   left_remove -= 1
               else:
                   right_remove += 1
       return left_remove, right_remove
   ```

4. **Performance Optimization:**
   - Use StringBuilder in Java
   - Use list in Python, join at end
   - Memoize for repeated subproblems

5. **Understanding Catalan Numbers:**
   - Number of valid n-pair parentheses = C_n
   - C_n = (2n)! / ((n+1)! × n!)
   - C_0=1, C_1=1, C_2=2, C_3=5, C_4=14...

## Complexity Analysis Summary

| Problem | Time Complexity | Space Complexity | Output Size |
|---------|----------------|------------------|-------------|
| Generate n pairs | O(4^n / √n) | O(n) | C_n (Catalan) |
| Remove Invalid | O(2^n) | O(n) | Varies |
| Valid Check | O(n) | O(n) | 1 (boolean) |
| Longest Valid | O(n) | O(n) | 1 (length) |

**Key Insights:**
- **Catalan number:** Appears in many balanced structure problems
- **BFS vs DFS:** BFS finds minimum removal level-by-level
- **Memoization:** Critical for problems with overlapping subproblems
- **State space:** Massively reduced by validity constraints

## Mathematical Background

```
Catalan Numbers:
C_0 = 1
C_1 = 1
C_2 = 2: ()(), (())
C_3 = 5: ()()(), ()(()), (())(), (()()), ((()))
C_4 = 14
C_5 = 42

Formula: C_n = (2n choose n) / (n+1) = (2n)! / ((n+1)! * n!)

Recurrence: C_n = sum(C_i * C_(n-1-i)) for i from 0 to n-1

Applications:
- Valid parentheses sequences
- Binary trees with n nodes
- Ways to triangulate polygon
- Number of full binary trees
- Mountain ranges with n upstrokes
```

## Pattern Extensions

```
Beyond parentheses:
1. Multiple bracket types: (), [], {}
2. Nested structures: HTML tags, XML
3. Expression evaluation: add operators between numbers
4. Tree structures: represent as parentheses
5. Path finding: up/down movements that return to origin
```

## Related Patterns
- Pattern 46: Subsets (binary choices at each step)
- Pattern 47: Permutations (ordering with constraints)
- Stack Pattern: Validation of sequences
- DP Pattern: Longest valid subsequences

---

**Next Pattern:** [Pattern 50: Word Search/Path Finding](../Pattern-50-Word-Search-Path-Finding/README.md)
