# Pattern 68: Min Stack Design

## Overview
The Min Stack Design pattern involves creating specialized stack data structures that support standard operations (push, pop, top) plus additional constant-time operations like finding the minimum element or tracking frequencies. This pattern demonstrates how to maintain auxiliary information alongside the main stack to achieve O(1) query times.

## Key Characteristics
- Maintains auxiliary data structure alongside main stack
- All operations remain O(1) time complexity
- Common approaches: parallel stack, stack of (value, min) pairs
- Space-time tradeoff for constant-time queries
- Space Complexity: O(n) for auxiliary storage
- Often requires clever bookkeeping to maintain invariants

## When to Use This Pattern
- Implementing stack with getMin() in O(1)
- Tracking frequency of most frequent element
- Stack-based data structure design problems
- Need constant-time access to minimum/maximum
- Problems requiring stack with additional properties
- When you see keywords: "design", "stack", "minimum", "maximum", "O(1)"

## Template Code

```python
class MinStack:
    """
    Template for stack with O(1) getMin()
    Approach 1: Store (value, current_min) pairs
    """
    def __init__(self):
        self.stack = []

    def push(self, val):
        if not self.stack:
            self.stack.append((val, val))
        else:
            current_min = min(val, self.stack[-1][1])
            self.stack.append((val, current_min))

    def pop(self):
        self.stack.pop()

    def top(self):
        return self.stack[-1][0]

    def getMin(self):
        return self.stack[-1][1]

class MinStackTwoStacks:
    """
    Approach 2: Use two separate stacks
    """
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self):
        val = self.stack.pop()
        if val == self.min_stack[-1]:
            self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]
```

```java
class MinStack {
    private Stack<int[]> stack;  // [value, min]

    public MinStack() {
        stack = new Stack<>();
    }

    public void push(int val) {
        if (stack.isEmpty()) {
            stack.push(new int[]{val, val});
        } else {
            int currentMin = Math.min(val, stack.peek()[1]);
            stack.push(new int[]{val, currentMin});
        }
    }

    public void pop() {
        stack.pop();
    }

    public int top() {
        return stack.peek()[0];
    }

    public int getMin() {
        return stack.peek()[1];
    }
}
```

## Visual Representation

```
MinStack Operations:

push(5):
  stack = [(5, min=5)]

push(3):
  stack = [(5, min=5), (3, min=3)]

push(7):
  stack = [(5, min=5), (3, min=3), (7, min=3)]

getMin():
  return 3 (from top of stack)

pop():
  stack = [(5, min=5), (3, min=3)]

getMin():
  return 3

pop():
  stack = [(5, min=5)]

getMin():
  return 5

Two-Stack Approach:

main_stack = [5, 3, 7]
min_stack  = [5, 3]     (only store when new min or equal)

When pop(7): only pop from main_stack
When pop(3): pop from both stacks (3 == min_stack top)
```

## Problems from Spreadsheet

### 1. LC 155: Min Stack
**Difficulty:** Medium

**Problem:** Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

**Approach:**
- **Approach 1:** Store (value, current_min) pairs
  - Each element knows the minimum up to that point
  - Simple but uses more space
- **Approach 2:** Maintain separate min stack
  - Only push to min_stack when value <= current min
  - More space efficient when many non-minimum values

**Time Complexity:** O(1) for all operations
**Space Complexity:** O(n)

**Code (Approach 1 - Pairs):**
```python
class MinStack:
    def __init__(self):
        self.stack = []  # (value, min_so_far)

    def push(self, val):
        if not self.stack:
            self.stack.append((val, val))
        else:
            current_min = min(val, self.stack[-1][1])
            self.stack.append((val, current_min))

    def pop(self):
        self.stack.pop()

    def top(self):
        return self.stack[-1][0]

    def getMin(self):
        return self.stack[-1][1]
```

**Code (Approach 2 - Two Stacks):**
```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        # Push to min_stack if it's new minimum or equal
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self):
        val = self.stack.pop()
        # Only pop from min_stack if we're removing the minimum
        if val == self.min_stack[-1]:
            self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]
```

**Java Solution:**
```java
class MinStack {
    private Stack<Integer> stack;
    private Stack<Integer> minStack;

    public MinStack() {
        stack = new Stack<>();
        minStack = new Stack<>();
    }

    public void push(int val) {
        stack.push(val);
        if (minStack.isEmpty() || val <= minStack.peek()) {
            minStack.push(val);
        }
    }

    public void pop() {
        int val = stack.pop();
        if (val == minStack.peek()) {
            minStack.pop();
        }
    }

    public int top() {
        return stack.peek();
    }

    public int getMin() {
        return minStack.peek();
    }
}
```

**Space Optimization:**
```python
class MinStack:
    """
    Even more space-efficient: store differences from min
    """
    def __init__(self):
        self.stack = []
        self.min_val = None

    def push(self, val):
        if not self.stack:
            self.stack.append(0)
            self.min_val = val
        else:
            # Store difference from current min
            self.stack.append(val - self.min_val)
            if val < self.min_val:
                self.min_val = val

    def pop(self):
        diff = self.stack.pop()
        if diff < 0:
            # We're popping the minimum
            # Restore previous minimum
            self.min_val = self.min_val - diff

    def top(self):
        diff = self.stack[-1]
        if diff < 0:
            return self.min_val
        return self.min_val + diff

    def getMin(self):
        return self.min_val
```

---

### 2. LC 895: Maximum Frequency Stack
**Difficulty:** Hard

**Problem:** Design a stack-like data structure where pop() removes the most frequent element. If tie, remove the one closest to top.

**Approach:**
- Track frequency of each element
- Maintain stacks grouped by frequency
- Track maximum frequency seen
- When popping: take from highest frequency stack
- Update frequencies and max_freq accordingly

**Time Complexity:** O(1) for push and pop
**Space Complexity:** O(n)

**Code:**
```python
class FreqStack:
    def __init__(self):
        self.freq = {}  # element -> frequency
        self.freq_stacks = {}  # frequency -> stack of elements
        self.max_freq = 0

    def push(self, val):
        # Update frequency
        self.freq[val] = self.freq.get(val, 0) + 1
        f = self.freq[val]

        # Update max frequency
        self.max_freq = max(self.max_freq, f)

        # Add to appropriate frequency stack
        if f not in self.freq_stacks:
            self.freq_stacks[f] = []
        self.freq_stacks[f].append(val)

    def pop(self):
        # Get element from highest frequency stack
        val = self.freq_stacks[self.max_freq].pop()

        # Update frequency
        self.freq[val] -= 1

        # Update max_freq if needed
        if not self.freq_stacks[self.max_freq]:
            self.max_freq -= 1

        return val
```

**Java Solution:**
```java
class FreqStack {
    private Map<Integer, Integer> freq;
    private Map<Integer, Stack<Integer>> freqStacks;
    private int maxFreq;

    public FreqStack() {
        freq = new HashMap<>();
        freqStacks = new HashMap<>();
        maxFreq = 0;
    }

    public void push(int val) {
        int f = freq.getOrDefault(val, 0) + 1;
        freq.put(val, f);

        maxFreq = Math.max(maxFreq, f);

        freqStacks.computeIfAbsent(f, k -> new Stack<>()).push(val);
    }

    public int pop() {
        int val = freqStacks.get(maxFreq).pop();

        freq.put(val, freq.get(val) - 1);

        if (freqStacks.get(maxFreq).isEmpty()) {
            maxFreq--;
        }

        return val;
    }
}
```

**Example:**
```
Operations:
push(5): freq={5:1}, freq_stacks={1:[5]}, max_freq=1
push(7): freq={5:1,7:1}, freq_stacks={1:[5,7]}, max_freq=1
push(5): freq={5:2,7:1}, freq_stacks={1:[5,7],2:[5]}, max_freq=2
push(7): freq={5:2,7:2}, freq_stacks={1:[5,7],2:[5,7]}, max_freq=2
push(4): freq={5:2,7:2,4:1}, freq_stacks={1:[5,7,4],2:[5,7]}, max_freq=2
push(5): freq={5:3,7:2,4:1}, freq_stacks={1:[5,7,4],2:[5,7],3:[5]}, max_freq=3

pop(): return 5 (max_freq=3)
  freq={5:2,7:2,4:1}, max_freq=2

pop(): return 7 (max_freq=2, most recent at freq 2)
  freq={5:2,7:1,4:1}, max_freq=2

pop(): return 5 (max_freq=2, most recent at freq 2)
  freq={5:1,7:1,4:1}, max_freq=1
```

---

### 3. LC 901: Online Stock Span
**Difficulty:** Medium

**Problem:** Calculate stock price span - consecutive days with price <= today's price.

**Approach:**
- Use monotonic decreasing stack
- Store (price, span) pairs
- For new price: pop all smaller or equal prices
- Sum their spans to get total span
- This is also in Pattern 65, included here for design aspect

**Time Complexity:** O(1) amortized
**Space Complexity:** O(n)

**Code:**
```python
class StockSpanner:
    def __init__(self):
        self.stack = []  # (price, span)

    def next(self, price):
        span = 1

        # Pop prices <= current price
        while self.stack and self.stack[-1][0] <= price:
            prev_price, prev_span = self.stack.pop()
            span += prev_span

        self.stack.append((price, span))
        return span
```

**Java Solution:**
```java
class StockSpanner {
    private Stack<int[]> stack;

    public StockSpanner() {
        stack = new Stack<>();
    }

    public int next(int price) {
        int span = 1;

        while (!stack.isEmpty() && stack.peek()[0] <= price) {
            span += stack.pop()[1];
        }

        stack.push(new int[]{price, span});
        return span;
    }
}
```

---

## Additional Practice Problems

### 4. LC 716: Max Stack
**Difficulty:** Hard (Premium)

**Why It's Good Practice:**
- Extends MinStack concept to include popMax() operation
- Multiple approaches: double-linked list + TreeMap, or dual stacks
- Trade-offs between time complexity of different operations
- Good for understanding data structure design trade-offs

**Code:**
```python
class MaxStack:
    def __init__(self):
        self.stack = []
        self.max_stack = []

    def push(self, x):
        self.stack.append(x)
        if not self.max_stack or x >= self.max_stack[-1]:
            self.max_stack.append(x)
        else:
            self.max_stack.append(self.max_stack[-1])

    def pop(self):
        self.max_stack.pop()
        return self.stack.pop()

    def top(self):
        return self.stack[-1]

    def peekMax(self):
        return self.max_stack[-1]

    def popMax(self):
        max_val = self.max_stack[-1]
        temp = []

        # Pop until we find max
        while self.stack[-1] != max_val:
            temp.append(self.pop())

        # Pop the max
        self.pop()

        # Restore other elements
        while temp:
            self.push(temp.pop())

        return max_val
```

---

### 5. LC 1381: Design a Stack With Increment Operation
**Difficulty:** Medium

**Why It's Good Practice:**
- Stack with lazy increment operation
- Demonstrates lazy propagation technique
- O(1) increment by deferring work
- Good for understanding optimization techniques

**Code:**
```python
class CustomStack:
    def __init__(self, maxSize):
        self.stack = []
        self.increments = []  # Lazy increment values
        self.max_size = maxSize

    def push(self, x):
        if len(self.stack) < self.max_size:
            self.stack.append(x)
            self.increments.append(0)

    def pop(self):
        if not self.stack:
            return -1

        # Apply lazy increment
        if len(self.increments) > 1:
            self.increments[-2] += self.increments[-1]

        return self.stack.pop() + self.increments.pop()

    def increment(self, k, val):
        # Lazy increment: just mark it
        if self.increments:
            idx = min(k, len(self.increments)) - 1
            self.increments[idx] += val
```

---

### 6. LC 1472: Design Browser History
**Difficulty:** Medium

**Why It's Good Practice:**
- Two-stack approach for forward/backward navigation
- Alternative: array with pointer
- Good for understanding state management
- Real-world application of stack pattern

**Code:**
```python
class BrowserHistory:
    def __init__(self, homepage):
        self.back_stack = [homepage]
        self.forward_stack = []

    def visit(self, url):
        self.back_stack.append(url)
        self.forward_stack = []  # Clear forward history

    def back(self, steps):
        while steps > 0 and len(self.back_stack) > 1:
            self.forward_stack.append(self.back_stack.pop())
            steps -= 1
        return self.back_stack[-1]

    def forward(self, steps):
        while steps > 0 and self.forward_stack:
            self.back_stack.append(self.forward_stack.pop())
            steps -= 1
        return self.back_stack[-1]
```

---

## Common Pitfalls

1. **Not handling duplicates in MinStack:**
   ```python
   # Must use <= not just <
   if val <= self.min_stack[-1]:
       self.min_stack.append(val)
   ```

2. **Forgetting to update max_freq:**
   ```python
   # After popping from highest frequency
   if not self.freq_stacks[self.max_freq]:
       self.max_freq -= 1
   ```

3. **Not maintaining correct invariants:**
   ```python
   # MinStack: always keep min_stack in sync
   # FreqStack: must update both freq and freq_stacks
   ```

4. **Incorrect handling of edge cases:**
   ```python
   # Check if stack is empty before operations
   if not self.stack:
       return -1
   ```

5. **Memory leaks in frequency tracking:**
   ```python
   # Clean up empty frequency stacks
   if not self.freq_stacks[f]:
       del self.freq_stacks[f]
   ```

## Tips and Tricks

1. **Two common MinStack approaches:**
   ```python
   # 1. Store pairs: (value, min)
   # 2. Separate min_stack
   # Choose based on memory vs simplicity
   ```

2. **Use <= for min_stack, not <:**
   ```python
   # Handle duplicates correctly
   if val <= self.min_stack[-1]:
       self.min_stack.append(val)
   ```

3. **FreqStack key insight:**
   ```python
   # Group elements by frequency level
   # Each frequency level is a stack
   # Pop from highest frequency
   ```

4. **Lazy propagation for efficiency:**
   ```python
   # Defer work until actually needed
   # Store increments separately
   # Apply when popping
   ```

5. **Always maintain invariants:**
   ```python
   # After every operation, invariants should hold
   # min_stack.top == min of stack
   # max_freq == highest non-empty frequency
   ```

## Design Considerations

### Space-Time Tradeoffs
```python
# MinStack Approach 1: Store all mins
# - More space (2n)
# - Simpler code
# - No edge cases

# MinStack Approach 2: Store only new mins
# - Less space (variable)
# - More complex logic
# - Must handle duplicates carefully
```

### Choosing Data Structures
```python
# MinStack: Stack + auxiliary stack/values
# FreqStack: HashMap + multiple stacks
# MaxStack: Stack + TreeMap (for O(log n) popMax)
```

### API Design
```python
# All basic operations should be O(1)
# Acceptable for special operations (like popMax) to be slower
# Document time complexity clearly
```

## Complexity Analysis Summary

| Data Structure | Operation | Time | Space |
|----------------|-----------|------|-------|
| MinStack | push/pop/top/getMin | O(1) | O(n) |
| FreqStack | push/pop | O(1) | O(n) |
| StockSpanner | next | O(1) amortized | O(n) |
| MaxStack | push/pop/top/peekMax | O(1) | O(n) |
| MaxStack | popMax | O(n) | O(n) |
| CustomStack | push/pop/increment | O(1) | O(n) |

## Related Patterns
- Pattern 65: Monotonic Stack (StockSpanner uses this)
- Pattern 64: Basic Stack Operations
- Design patterns in general

---

**Previous Pattern:** [Pattern 67: Simulation/Backtracking](../Pattern-67-Simulation-Backtracking/README.md)
**Next Pattern:** [Pattern 69: Largest Rectangle](../Pattern-69-Largest-Rectangle/README.md)
