# Pattern 67: Simulation/Backtracking

## Overview
The Simulation/Backtracking pattern uses a stack to simulate processes, decode strings, or track state for problems that require unwinding or reversing operations. This pattern is particularly useful for problems involving nested structures, string decoding, and collision simulation where you need to maintain and potentially reverse state.

## Key Characteristics
- Stack maintains state that can be reversed or unwound
- Often involves processing characters sequentially
- May require rebuilding or reconstructing strings
- Collision/cancellation problems use stack for elimination
- Time Complexity: O(n) - single or multiple passes
- Space Complexity: O(n) - stack storage

## When to Use This Pattern
- String decoding with nested brackets
- Collision or cancellation problems
- Simulation of processes with state changes
- Problems requiring backtracking through states
- Nested structure processing
- When you see keywords: "decode", "simplify", "collide", "cancel"

## Template Code

```python
def decode_string(s):
    """
    Template for decoding nested strings
    Stack stores (previous_string, repeat_count)
    """
    stack = []
    current_string = ""
    current_num = 0

    for char in s:
        if char.isdigit():
            current_num = current_num * 10 + int(char)
        elif char == '[':
            # Save current state
            stack.append((current_string, current_num))
            current_string = ""
            current_num = 0
        elif char == ']':
            # Restore and repeat
            prev_string, num = stack.pop()
            current_string = prev_string + current_string * num
        else:
            current_string += char

    return current_string

def collision_simulation(items):
    """
    Template for collision/cancellation problems
    """
    stack = []

    for item in items:
        if should_cancel(stack, item):
            stack.pop()
        else:
            stack.append(item)

    return stack
```

```java
class Solution {
    public String decodeString(String s) {
        Stack<String> stringStack = new Stack<>();
        Stack<Integer> countStack = new Stack<>();
        String currentString = "";
        int num = 0;

        for (char c : s.toCharArray()) {
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            } else if (c == '[') {
                stringStack.push(currentString);
                countStack.push(num);
                currentString = "";
                num = 0;
            } else if (c == ']') {
                StringBuilder temp = new StringBuilder(stringStack.pop());
                int repeatTimes = countStack.pop();
                for (int i = 0; i < repeatTimes; i++) {
                    temp.append(currentString);
                }
                currentString = temp.toString();
            } else {
                currentString += c;
            }
        }

        return currentString;
    }
}
```

## Visual Representation

```
Decode String Example: "3[a2[c]]"

Step-by-step:
char='3': num=3
char='[': stack=[("", 3)], current="", num=0
char='a': current="a"
char='2': num=2
char='[': stack=[("", 3), ("a", 2)], current="", num=0
char='c': current="c"
char=']': pop ("a", 2) → current = "a" + "c"*2 = "acc"
char=']': pop ("", 3) → current = "" + "acc"*3 = "accaccacc"

Result: "accaccacc"

Asteroid Collision Example: [5, 10, -5]

i=0: stack=[5]
i=1: stack=[5, 10]
i=2: -5 moving left, 10 moving right
     10 > 5, so -5 destroyed
     stack=[5, 10]

Result: [5, 10]
```

## Problems from Spreadsheet

### 1. LC 71: Simplify Path
**Difficulty:** Medium

**Problem:** Given an absolute Unix-style file path, simplify it to canonical form.

**Approach:**
- Split path by '/'
- Use stack to track directory levels
- '..' means go up one level (pop from stack)
- '.' means current directory (do nothing)
- Empty strings (from //) are ignored
- Regular directory names are pushed

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def simplifyPath(path):
    stack = []
    parts = path.split('/')

    for part in parts:
        if part == '..' and stack:
            stack.pop()
        elif part and part != '.' and part != '..':
            stack.append(part)

    return '/' + '/'.join(stack)
```

**Java Solution:**
```java
public String simplifyPath(String path) {
    Stack<String> stack = new Stack<>();
    String[] parts = path.split("/");

    for (String part : parts) {
        if (part.equals("..")) {
            if (!stack.isEmpty()) {
                stack.pop();
            }
        } else if (!part.isEmpty() && !part.equals(".")) {
            stack.push(part);
        }
    }

    return "/" + String.join("/", stack);
}
```

**Example Walkthrough:**
```
path = "/a/./b/../../c/"

Split by '/': ["", "a", ".", "b", "..", "..", "c", ""]

Process:
  "" → skip
  "a" → stack=["a"]
  "." → skip (current dir)
  "b" → stack=["a", "b"]
  ".." → pop, stack=["a"]
  ".." → pop, stack=[]
  "c" → stack=["c"]
  "" → skip

Result: "/c"
```

---

### 2. LC 394: Decode String
**Difficulty:** Medium

**Problem:** Given encoded string like "3[a]2[bc]", return decoded string "aaabcbc".

**Approach:**
- Use stack to handle nested brackets
- Track current string being built and current number
- When '[': push current string and number to stack
- When ']': pop from stack, repeat current string and append
- Build string incrementally

**Time Complexity:** O(n * k) where k is max repeat count
**Space Complexity:** O(n)

**Code:**
```python
def decodeString(s):
    stack = []
    current_string = ""
    current_num = 0

    for char in s:
        if char.isdigit():
            current_num = current_num * 10 + int(char)
        elif char == '[':
            # Save current state
            stack.append((current_string, current_num))
            current_string = ""
            current_num = 0
        elif char == ']':
            # Pop and decode
            prev_string, num = stack.pop()
            current_string = prev_string + current_string * num
        else:
            current_string += char

    return current_string
```

**Java Solution:**
```java
public String decodeString(String s) {
    Stack<String> stringStack = new Stack<>();
    Stack<Integer> countStack = new Stack<>();
    String current = "";
    int num = 0;

    for (char c : s.toCharArray()) {
        if (Character.isDigit(c)) {
            num = num * 10 + (c - '0');
        } else if (c == '[') {
            stringStack.push(current);
            countStack.push(num);
            current = "";
            num = 0;
        } else if (c == ']') {
            StringBuilder temp = new StringBuilder(stringStack.pop());
            int count = countStack.pop();
            for (int i = 0; i < count; i++) {
                temp.append(current);
            }
            current = temp.toString();
        } else {
            current += c;
        }
    }

    return current;
}
```

**Detailed Example:**
```
s = "3[a2[c]]"

char='3': num=3
char='[': push ("", 3)
          stack=[(str="", num=3)]
          current="", num=0

char='a': current="a"

char='2': num=2

char='[': push ("a", 2)
          stack=[(str="", num=3), (str="a", num=2)]
          current="", num=0

char='c': current="c"

char=']': pop (str="a", num=2)
          current = "a" + "c"*2 = "acc"
          stack=[(str="", num=3)]

char=']': pop (str="", num=3)
          current = "" + "acc"*3 = "accaccacc"
          stack=[]

Result: "accaccacc"
```

---

### 3. LC 735: Asteroid Collision
**Difficulty:** Medium

**Problem:** Given array of asteroids (positive = right, negative = left), determine final state after all collisions.

**Approach:**
- Use stack to track asteroids moving right
- For asteroid moving left:
  - While there are right-moving asteroids, handle collision
  - Larger one survives, equal masses both destroyed
  - If left-moving survives all collisions, it continues
- Right-moving asteroids are always pushed

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def asteroidCollision(asteroids):
    stack = []

    for asteroid in asteroids:
        # Process left-moving asteroid
        while stack and asteroid < 0 < stack[-1]:
            if stack[-1] < -asteroid:
                # Right-moving asteroid destroyed
                stack.pop()
                continue
            elif stack[-1] == -asteroid:
                # Both destroyed
                stack.pop()
            # Left-moving destroyed (stop processing)
            break
        else:
            # No collision or survived all collisions
            stack.append(asteroid)

    return stack
```

**Java Solution:**
```java
public int[] asteroidCollision(int[] asteroids) {
    Stack<Integer> stack = new Stack<>();

    for (int asteroid : asteroids) {
        boolean alive = true;

        while (alive && !stack.isEmpty() &&
               stack.peek() > 0 && asteroid < 0) {
            if (stack.peek() < -asteroid) {
                stack.pop();
                continue;
            } else if (stack.peek() == -asteroid) {
                stack.pop();
            }
            alive = false;
        }

        if (alive) {
            stack.push(asteroid);
        }
    }

    int[] result = new int[stack.size()];
    for (int i = stack.size() - 1; i >= 0; i--) {
        result[i] = stack.pop();
    }

    return result;
}
```

**Example Walkthrough:**
```
asteroids = [5, 10, -5]

Process 5:
  stack = [5]

Process 10:
  stack = [5, 10]

Process -5:
  -5 < 0 and 10 > 0 → collision!
  10 > |-5| → -5 destroyed
  stack = [5, 10]

Result: [5, 10]

---

asteroids = [8, -8]

Process 8:
  stack = [8]

Process -8:
  -8 < 0 and 8 > 0 → collision!
  8 == |-8| → both destroyed
  stack = []

Result: []

---

asteroids = [10, 2, -5]

Process 10:
  stack = [10]

Process 2:
  stack = [10, 2]

Process -5:
  -5 < 0 and 2 > 0 → collision!
  2 < |-5| → 2 destroyed, continue
  -5 < 0 and 10 > 0 → collision!
  10 > |-5| → -5 destroyed
  stack = [10]

Result: [10]
```

---

## Additional Practice Problems

### 4. LC 636: Exclusive Time of Functions
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses stack to track function call stack
- Simulates program execution with nested function calls
- Tracks exclusive time (excluding time of nested calls)
- Good for understanding call stack simulation

**Code:**
```python
def exclusiveTime(n, logs):
    stack = []
    result = [0] * n
    prev_time = 0

    for log in logs:
        func_id, event_type, timestamp = log.split(':')
        func_id = int(func_id)
        timestamp = int(timestamp)

        if event_type == 'start':
            if stack:
                # Add time to current running function
                result[stack[-1]] += timestamp - prev_time
            stack.append(func_id)
            prev_time = timestamp
        else:  # end
            result[stack.pop()] += timestamp - prev_time + 1
            prev_time = timestamp + 1

    return result
```

---

### 5. LC 880: Decoded String at Index
**Difficulty:** Medium

**Why It's Good Practice:**
- Efficiently finds character at index in decoded string without full decoding
- Uses stack-like logic to track string lengths
- Good for understanding space optimization
- Works backwards to avoid generating huge strings

**Code:**
```python
def decodeAtIndex(s, k):
    size = 0

    # Calculate total decoded length
    for char in s:
        if char.isdigit():
            size *= int(char)
        else:
            size += 1

    # Work backwards to find character
    for char in reversed(s):
        k %= size

        if k == 0 and char.isalpha():
            return char

        if char.isdigit():
            size //= int(char)
        else:
            size -= 1

    return ""
```

---

### 6. LC 1047: Remove All Adjacent Duplicates In String
**Difficulty:** Easy

**Why It's Good Practice:**
- Simple stack-based cancellation problem
- Good warm-up for asteroid collision
- Demonstrates basic stack pattern for elimination
- Can be extended to k consecutive duplicates (LC 1209)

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

**Extended version (LC 1209: Remove k consecutive):**
```python
def removeDuplicates(s, k):
    stack = []  # (char, count)

    for char in s:
        if stack and stack[-1][0] == char:
            stack[-1][1] += 1
            if stack[-1][1] == k:
                stack.pop()
        else:
            stack.append([char, 1])

    return ''.join(char * count for char, count in stack)
```

---

## Common Pitfalls

1. **Not handling nested structures correctly:**
   ```python
   # Must save both string and count
   stack.append((current_string, current_num))
   # Not just one of them
   ```

2. **Wrong collision logic:**
   ```python
   # Must check: left-moving AND stack has right-moving
   while stack and asteroid < 0 < stack[-1]:
       # Handle collision
   ```

3. **Forgetting to continue after partial collision:**
   ```python
   if stack[-1] < -asteroid:
       stack.pop()
       continue  # Important! Keep checking
   ```

4. **Building multi-digit numbers incorrectly:**
   ```python
   num = num * 10 + int(char)  # Correct
   num = int(char)  # Wrong - loses previous digits
   ```

5. **Not using for-else for collision logic:**
   ```python
   while stack and collision_possible:
       # Handle collisions
   else:
       # Survived - add to stack
       stack.append(asteroid)
   ```

## Tips and Tricks

1. **Save state before nested structure:**
   ```python
   if char == '[':
       stack.append((current_string, current_num))
       # Reset for new level
   ```

2. **Python for-else for collision:**
   ```python
   for asteroid in asteroids:
       while collision:
           if destroyed:
               break
       else:
           stack.append(asteroid)
   ```

3. **Path simplification pattern:**
   ```python
   if part == '..':
       stack.pop() if stack else None
   elif part and part != '.':
       stack.append(part)
   ```

4. **Collision template:**
   ```python
   while stack and should_collide(stack[-1], item):
       if item_wins:
           stack.pop()
           continue
       else:
           break  # item destroyed
   else:
       stack.append(item)
   ```

5. **String multiplication in Python:**
   ```python
   "abc" * 3  # "abcabcabc"
   # Efficient for repeating strings
   ```

## Pattern Variations

### 1. Decode String Pattern
```python
def decode(s):
    stack = []
    current_str = ""
    current_num = 0

    for char in s:
        if char.isdigit():
            current_num = current_num * 10 + int(char)
        elif char == '[':
            stack.append((current_str, current_num))
            current_str = ""
            current_num = 0
        elif char == ']':
            prev_str, num = stack.pop()
            current_str = prev_str + current_str * num
        else:
            current_str += char

    return current_str
```

### 2. Collision Pattern
```python
def handle_collisions(items):
    stack = []

    for item in items:
        alive = True
        while stack and collides(stack[-1], item):
            if item_wins(stack[-1], item):
                stack.pop()
            elif both_destroyed(stack[-1], item):
                stack.pop()
                alive = False
                break
            else:
                alive = False
                break

        if alive:
            stack.append(item)

    return stack
```

### 3. Path Simplification Pattern
```python
def simplify_path(path):
    stack = []
    for part in path.split('/'):
        if part == '..' and stack:
            stack.pop()
        elif part and part != '.':
            stack.append(part)
    return '/' + '/'.join(stack)
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Simplify Path (LC 71) | O(n) | O(n) | Split and process |
| Decode String (LC 394) | O(n*k) | O(n) | k = max repeat |
| Asteroid Collision (LC 735) | O(n) | O(n) | Each asteroid processed once |
| Remove Duplicates (LC 1047) | O(n) | O(n) | Single pass |

## Related Patterns
- Pattern 64: Parentheses Matching (nested structures)
- Pattern 66: Expression Evaluation (state tracking)
- DFS/Backtracking patterns

---

**Previous Pattern:** [Pattern 66: Expression Evaluation](../Pattern-66-Expression-Evaluation/README.md)
**Next Pattern:** [Pattern 68: Min Stack Design](../Pattern-68-Min-Stack-Design/README.md)
