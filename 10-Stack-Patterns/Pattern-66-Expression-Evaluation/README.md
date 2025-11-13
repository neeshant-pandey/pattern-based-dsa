# Pattern 66: Expression Evaluation

## Overview
The Expression Evaluation pattern uses stacks to evaluate mathematical expressions, handle operator precedence, and convert between different notations (infix, postfix, prefix). This pattern is essential for building calculators, compilers, and expression parsers. It elegantly handles operator precedence and parentheses through stack operations.

## Key Characteristics
- Uses stack(s) to track operands and/or operators
- Postfix (RPN) uses single operand stack
- Infix uses two stacks (operands and operators) or converts to postfix
- Handles operator precedence with stack-based decision making
- Time Complexity: O(n) - single pass through expression
- Space Complexity: O(n) - for stack(s)

## When to Use This Pattern
- Evaluating arithmetic expressions
- Reverse Polish Notation (RPN) evaluation
- Calculator implementations
- Expression parsing with parentheses
- Handling operator precedence
- Converting between infix/postfix/prefix notation

## Template Code

```python
def eval_rpn(tokens):
    """
    Template for Reverse Polish Notation evaluation
    Operands go on stack, operators pop two operands
    """
    stack = []

    for token in tokens:
        if token in ['+', '-', '*', '/']:
            # Pop two operands
            b = stack.pop()
            a = stack.pop()

            # Apply operator
            if token == '+':
                result = a + b
            elif token == '-':
                result = a - b
            elif token == '*':
                result = a * b
            else:  # division
                result = int(a / b)  # Truncate toward zero

            stack.append(result)
        else:
            # Operand - push to stack
            stack.append(int(token))

    return stack[0]

def calculate_infix(s):
    """
    Template for evaluating infix expression with +, -, (, )
    """
    stack = []
    num = 0
    sign = 1  # 1 for positive, -1 for negative
    result = 0

    for char in s:
        if char.isdigit():
            num = num * 10 + int(char)
        elif char in '+-':
            result += sign * num
            num = 0
            sign = 1 if char == '+' else -1
        elif char == '(':
            # Push current result and sign onto stack
            stack.append(result)
            stack.append(sign)
            result = 0
            sign = 1
        elif char == ')':
            result += sign * num
            num = 0
            # Pop sign and previous result
            result *= stack.pop()  # Sign before parenthesis
            result += stack.pop()  # Result before parenthesis

    result += sign * num
    return result
```

```java
class Solution {
    public int evalRPN(String[] tokens) {
        Stack<Integer> stack = new Stack<>();

        for (String token : tokens) {
            if (token.equals("+") || token.equals("-") ||
                token.equals("*") || token.equals("/")) {
                int b = stack.pop();
                int a = stack.pop();

                if (token.equals("+")) stack.push(a + b);
                else if (token.equals("-")) stack.push(a - b);
                else if (token.equals("*")) stack.push(a * b);
                else stack.push(a / b);
            } else {
                stack.push(Integer.parseInt(token));
            }
        }

        return stack.pop();
    }
}
```

## Visual Representation

```
Reverse Polish Notation Example: ["2", "1", "+", "3", "*"]

Step 1: token="2"
  Operand → push
  Stack: [2]

Step 2: token="1"
  Operand → push
  Stack: [2, 1]

Step 3: token="+"
  Operator → pop 1, pop 2, compute 2+1=3
  Stack: [3]

Step 4: token="3"
  Operand → push
  Stack: [3, 3]

Step 5: token="*"
  Operator → pop 3, pop 3, compute 3*3=9
  Stack: [9]

Result: 9

Infix Expression Example: "1 + (2 - 3) * 4"

Using operator precedence and parentheses:
1. Process: 1
2. Operator: +
3. Process: (
4. Process: 2 - 3 = -1
5. Process: )
6. Process: -1 * 4 = -4
7. Final: 1 + (-4) = -3
```

## Problems from Spreadsheet

### 1. LC 150: Evaluate Reverse Polish Notation
**Difficulty:** Medium

**Problem:** Evaluate the value of an arithmetic expression in Reverse Polish Notation.

**Approach:**
- Use stack to store operands
- For operators: pop two operands, compute, push result
- For operands: push to stack
- Final result is only element in stack

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def evalRPN(tokens):
    stack = []

    for token in tokens:
        if token in ['+', '-', '*', '/']:
            b = stack.pop()
            a = stack.pop()

            if token == '+':
                stack.append(a + b)
            elif token == '-':
                stack.append(a - b)
            elif token == '*':
                stack.append(a * b)
            else:  # Division
                # Truncate toward zero
                stack.append(int(a / b))
        else:
            stack.append(int(token))

    return stack[0]
```

**Java Solution:**
```java
public int evalRPN(String[] tokens) {
    Stack<Integer> stack = new Stack<>();

    for (String token : tokens) {
        switch (token) {
            case "+":
                stack.push(stack.pop() + stack.pop());
                break;
            case "-":
                int b = stack.pop();
                int a = stack.pop();
                stack.push(a - b);
                break;
            case "*":
                stack.push(stack.pop() * stack.pop());
                break;
            case "/":
                int divisor = stack.pop();
                int dividend = stack.pop();
                stack.push(dividend / divisor);
                break;
            default:
                stack.push(Integer.parseInt(token));
        }
    }

    return stack.pop();
}
```

**Note on Division:**
```python
# Python division toward negative infinity
# Need to truncate toward zero for this problem
int(6 / -132)  # 0 (correct for problem)
6 // -132      # -1 (wrong - floor division)
```

---

### 2. LC 224: Basic Calculator
**Difficulty:** Hard

**Problem:** Implement a basic calculator to evaluate expression string with +, -, (, ) and non-negative integers.

**Approach:**
- Use stack to save state when entering parentheses
- Track current result, current number, and current sign
- When seeing '(': push result and sign onto stack
- When seeing ')': pop and apply saved sign and result
- Process digits to form complete numbers

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def calculate(s):
    stack = []
    num = 0
    sign = 1  # 1 for +, -1 for -
    result = 0

    for char in s:
        if char.isdigit():
            num = num * 10 + int(char)
        elif char == '+':
            result += sign * num
            num = 0
            sign = 1
        elif char == '-':
            result += sign * num
            num = 0
            sign = -1
        elif char == '(':
            # Save current state
            stack.append(result)
            stack.append(sign)
            # Reset for subexpression
            result = 0
            sign = 1
        elif char == ')':
            result += sign * num
            num = 0
            # Apply sign before parenthesis
            result *= stack.pop()  # sign
            # Add result before parenthesis
            result += stack.pop()  # previous result

    result += sign * num
    return result
```

**Java Solution:**
```java
public int calculate(String s) {
    Stack<Integer> stack = new Stack<>();
    int num = 0;
    int sign = 1;
    int result = 0;

    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);

        if (Character.isDigit(c)) {
            num = num * 10 + (c - '0');
        } else if (c == '+') {
            result += sign * num;
            num = 0;
            sign = 1;
        } else if (c == '-') {
            result += sign * num;
            num = 0;
            sign = -1;
        } else if (c == '(') {
            stack.push(result);
            stack.push(sign);
            result = 0;
            sign = 1;
        } else if (c == ')') {
            result += sign * num;
            num = 0;
            result *= stack.pop();
            result += stack.pop();
        }
    }

    result += sign * num;
    return result;
}
```

**Example Walkthrough:**
```
s = "1 + (2 - 3)"

char='1': num=1
char='+': result=1, sign=1, num=0
char='(': stack=[1, 1], result=0, sign=1
char='2': num=2
char='-': result=2, sign=-1, num=0
char='3': num=3
char=')':
  result = 2 + (-1)*3 = -1
  result *= stack.pop() = -1 * 1 = -1
  result += stack.pop() = -1 + 1 = 0

Final: 0
```

---

### 3. LC 227: Basic Calculator II
**Difficulty:** Medium

**Problem:** Implement calculator to evaluate expression with +, -, *, / and non-negative integers.

**Approach:**
- Use stack to handle operator precedence
- For + and -: push number with sign to stack
- For * and /: immediately compute with top of stack
- Sum all numbers in stack at the end

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def calculate(s):
    stack = []
    num = 0
    operator = '+'  # Start with +

    for i, char in enumerate(s):
        if char.isdigit():
            num = num * 10 + int(char)

        # Process operator when we hit new operator or end
        if char in '+-*/' or i == len(s) - 1:
            if operator == '+':
                stack.append(num)
            elif operator == '-':
                stack.append(-num)
            elif operator == '*':
                stack.append(stack.pop() * num)
            elif operator == '/':
                # Truncate toward zero
                stack.append(int(stack.pop() / num))

            # Update operator for next iteration
            if char in '+-*/':
                operator = char
                num = 0

    return sum(stack)
```

**Java Solution:**
```java
public int calculate(String s) {
    Stack<Integer> stack = new Stack<>();
    int num = 0;
    char operator = '+';

    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);

        if (Character.isDigit(c)) {
            num = num * 10 + (c - '0');
        }

        if ((!Character.isDigit(c) && c != ' ') || i == s.length() - 1) {
            if (operator == '+') {
                stack.push(num);
            } else if (operator == '-') {
                stack.push(-num);
            } else if (operator == '*') {
                stack.push(stack.pop() * num);
            } else if (operator == '/') {
                stack.push(stack.pop() / num);
            }

            operator = c;
            num = 0;
        }
    }

    int result = 0;
    for (int n : stack) {
        result += n;
    }

    return result;
}
```

**Example Walkthrough:**
```
s = "3+2*2"

char='3': num=3
char='+': operator='+' → push 3, stack=[3], operator='+', num=0
char='2': num=2
char='*': operator='+' → push 2, stack=[3,2], operator='*', num=0
char='2': num=2
end: operator='*' → stack.pop()*2=4, stack=[3,4]

Result: sum([3,4]) = 7
```

---

### 4. LC 772: Basic Calculator III
**Difficulty:** Hard

**Problem:** Implement calculator with +, -, *, /, and parentheses.

**Approach:**
- Combine techniques from LC 224 and LC 227
- Use recursion or stack to handle parentheses
- Handle operator precedence within each parenthesis level
- Process operators based on precedence

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def calculate(s):
    def helper(s, index):
        stack = []
        num = 0
        operator = '+'

        while index < len(s):
            char = s[index]

            if char.isdigit():
                num = num * 10 + int(char)
            elif char == '(':
                # Recursively evaluate subexpression
                num, index = helper(s, index + 1)
            elif char == ')':
                break

            if char in '+-*/' or char == ')' or index == len(s) - 1:
                if operator == '+':
                    stack.append(num)
                elif operator == '-':
                    stack.append(-num)
                elif operator == '*':
                    stack.append(stack.pop() * num)
                elif operator == '/':
                    stack.append(int(stack.pop() / num))

                if char in '+-*/':
                    operator = char
                num = 0

            index += 1

        return sum(stack), index

    result, _ = helper(s, 0)
    return result
```

**Java Solution:**
```java
class Solution {
    private int index = 0;

    public int calculate(String s) {
        Stack<Integer> stack = new Stack<>();
        int num = 0;
        char operator = '+';

        while (index < s.length()) {
            char c = s.charAt(index++);

            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            } else if (c == '(') {
                num = calculate(s);
            } else if (c == ')') {
                break;
            }

            if ((!Character.isDigit(c) && c != ' ') || index == s.length()) {
                if (operator == '+') {
                    stack.push(num);
                } else if (operator == '-') {
                    stack.push(-num);
                } else if (operator == '*') {
                    stack.push(stack.pop() * num);
                } else if (operator == '/') {
                    stack.push(stack.pop() / num);
                }

                if (c == ')') break;

                operator = c;
                num = 0;
            }
        }

        int result = 0;
        for (int n : stack) {
            result += n;
        }

        return result;
    }
}
```

**Alternative Stack-Based Solution:**
```python
def calculate(s):
    def evaluate(start, end):
        stack = []
        num = 0
        operator = '+'
        i = start

        while i < end:
            char = s[i]

            if char.isdigit():
                num = num * 10 + int(char)
            elif char == '(':
                # Find matching closing parenthesis
                count = 1
                j = i + 1
                while count > 0:
                    if s[j] == '(':
                        count += 1
                    elif s[j] == ')':
                        count -= 1
                    j += 1
                # Recursively evaluate
                num = evaluate(i + 1, j - 1)
                i = j - 1

            if char in '+-*/' or i == end - 1:
                if operator == '+':
                    stack.append(num)
                elif operator == '-':
                    stack.append(-num)
                elif operator == '*':
                    stack.append(stack.pop() * num)
                elif operator == '/':
                    stack.append(int(stack.pop() / num))

                if char in '+-*/':
                    operator = char
                num = 0

            i += 1

        return sum(stack)

    return evaluate(0, len(s))
```

---

## Additional Practice Problems

### 5. LC 282: Expression Add Operators
**Difficulty:** Hard

**Why It's Good Practice:**
- Combines expression evaluation with backtracking
- Generate all possible expressions by inserting +, -, * between digits
- Must track previous operand for multiplication precedence
- Excellent for understanding operator precedence deeply

**Code:**
```python
def addOperators(num, target):
    def backtrack(index, path, value, prev):
        if index == len(num):
            if value == target:
                result.append(path)
            return

        for i in range(index, len(num)):
            # Skip leading zeros
            if i > index and num[index] == '0':
                break

            curr_str = num[index:i+1]
            curr_val = int(curr_str)

            if index == 0:
                backtrack(i + 1, curr_str, curr_val, curr_val)
            else:
                # Addition
                backtrack(i + 1, path + '+' + curr_str,
                         value + curr_val, curr_val)
                # Subtraction
                backtrack(i + 1, path + '-' + curr_str,
                         value - curr_val, -curr_val)
                # Multiplication
                backtrack(i + 1, path + '*' + curr_str,
                         value - prev + prev * curr_val,
                         prev * curr_val)

    result = []
    backtrack(0, "", 0, 0)
    return result
```

---

### 6. LC 726: Number of Atoms
**Difficulty:** Hard

**Why It's Good Practice:**
- Uses stack to parse nested chemical formulas
- Handles parentheses with multipliers
- Combines parsing with counting
- Good for understanding complex expression parsing

**Code:**
```python
def countOfAtoms(formula):
    stack = [{}]
    i = 0

    while i < len(formula):
        if formula[i] == '(':
            stack.append({})
            i += 1
        elif formula[i] == ')':
            top = stack.pop()
            i += 1
            # Get multiplier
            start = i
            while i < len(formula) and formula[i].isdigit():
                i += 1
            multiplier = int(formula[start:i] or 1)
            # Multiply and merge
            for atom, count in top.items():
                stack[-1][atom] = stack[-1].get(atom, 0) + count * multiplier
        else:
            # Parse atom
            start = i
            i += 1
            while i < len(formula) and formula[i].islower():
                i += 1
            atom = formula[start:i]
            # Parse count
            start = i
            while i < len(formula) and formula[i].isdigit():
                i += 1
            count = int(formula[start:i] or 1)
            stack[-1][atom] = stack[-1].get(atom, 0) + count

    # Build result
    result = stack[0]
    return ''.join(atom + (str(count) if count > 1 else '')
                   for atom, count in sorted(result.items()))
```

---

### 7. LC 591: Tag Validator
**Difficulty:** Hard

**Why It's Good Practice:**
- Stack-based validation of nested tags
- Handles multiple types of content (tags, CDATA, text)
- Good for understanding state machines with stacks
- Similar to HTML/XML parsing

---

## Common Pitfalls

1. **Integer division truncation:**
   ```python
   # Python: // truncates toward negative infinity
   # Need to truncate toward zero
   int(a / b)  # Correct
   a // b      # Wrong for negative results
   ```

2. **Processing operators at wrong time:**
   ```python
   # Process when seeing next operator OR at end
   if char in '+-*/' or i == len(s) - 1:
       # Process previous operator
   ```

3. **Not handling multi-digit numbers:**
   ```python
   if char.isdigit():
       num = num * 10 + int(char)  # Build number
   ```

4. **Forgetting to process last number:**
   ```python
   # After loop ends, may still have num to process
   result += sign * num
   ```

5. **Stack underflow in RPN:**
   ```python
   # Always check stack has enough operands
   if len(stack) < 2:
       return error
   ```

## Tips and Tricks

1. **RPN is easiest to evaluate:**
   ```python
   # No parentheses or precedence needed
   # Just push operands, pop and compute for operators
   ```

2. **Track last operator, not current:**
   ```python
   operator = '+'  # Initialize
   # Process operator when seeing next one
   ```

3. **Use stack for precedence:**
   ```python
   # Low precedence (+, -) → push to stack
   # High precedence (*, /) → immediate computation
   ```

4. **Parentheses = save state:**
   ```python
   if char == '(':
       stack.append(result)
       stack.append(sign)
       result = 0
   ```

5. **Build numbers incrementally:**
   ```python
   num = 0
   for char in s:
       if char.isdigit():
           num = num * 10 + int(char)
   ```

## Pattern Variations

### 1. RPN Evaluation
```python
def eval_rpn(tokens):
    stack = []
    for token in tokens:
        if token in '+-*/':
            b, a = stack.pop(), stack.pop()
            result = apply_op(a, b, token)
            stack.append(result)
        else:
            stack.append(int(token))
    return stack[0]
```

### 2. Infix with Parentheses Only
```python
def calculate_simple(s):
    stack = []
    result = num = sign = 0
    sign = 1

    for char in s:
        if char.isdigit():
            num = num * 10 + int(char)
        elif char in '+-':
            result += sign * num
            sign = 1 if char == '+' else -1
            num = 0
        elif char == '(':
            stack.append(result)
            stack.append(sign)
            result = sign = 0
            sign = 1
        elif char == ')':
            result += sign * num
            result *= stack.pop()
            result += stack.pop()
            num = 0

    return result + sign * num
```

### 3. Infix with All Operators
```python
def calculate_full(s):
    stack = []
    num = 0
    op = '+'

    for i, char in enumerate(s):
        if char.isdigit():
            num = num * 10 + int(char)

        if char in '+-*/' or i == len(s) - 1:
            if op == '+':
                stack.append(num)
            elif op == '-':
                stack.append(-num)
            elif op == '*':
                stack.append(stack.pop() * num)
            elif op == '/':
                stack.append(int(stack.pop() / num))

            if char in '+-*/':
                op = char
                num = 0

    return sum(stack)
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Evaluate RPN (LC 150) | O(n) | O(n) | Single pass, stack for operands |
| Calculator (LC 224) | O(n) | O(n) | Stack for parentheses state |
| Calculator II (LC 227) | O(n) | O(n) | Stack for operator precedence |
| Calculator III (LC 772) | O(n) | O(n) | Recursion or stack depth |

## Related Patterns
- Pattern 64: Parentheses Matching (validates structure)
- Pattern 67: Simulation/Backtracking (state tracking)
- String Processing Patterns

---

**Previous Pattern:** [Pattern 65: Monotonic Stack](../Pattern-65-Monotonic-Stack/README.md)
**Next Pattern:** [Pattern 67: Simulation/Backtracking](../Pattern-67-Simulation-Backtracking/README.md)
