# Pattern 69: Largest Rectangle

## Overview
The Largest Rectangle pattern uses a monotonic stack to efficiently find the largest rectangular area in histograms or binary matrices. This pattern is one of the most elegant applications of monotonic stacks, solving seemingly complex geometric problems with linear time complexity. The key insight is that for each bar, we need to find how far left and right it can extend while maintaining its height.

## Key Characteristics
- Uses monotonic increasing stack to track potential rectangle boundaries
- Calculates area when a bar limits rectangle extension
- Each bar pushed and popped from stack exactly once
- Time Complexity: O(n) for histogram, O(n*m) for matrix
- Space Complexity: O(n) for stack
- Stack stores indices, not heights (for width calculation)

## When to Use This Pattern
- Finding largest rectangle in histogram
- Finding maximal rectangle in binary matrix
- Problems involving rectangular areas
- Optimization problems on bar charts/histograms
- When you need to find extent in both directions from each position
- Keywords: "largest rectangle", "histogram", "maximal rectangle"

## Template Code

```python
def largest_rectangle_histogram(heights):
    """
    Template for finding largest rectangle in histogram
    Uses monotonic increasing stack
    """
    stack = []
    max_area = 0
    heights = heights + [0]  # Sentinel to flush stack

    for i, h in enumerate(heights):
        # Pop bars taller than current height
        while stack and heights[stack[-1]] > h:
            height_idx = stack.pop()
            height = heights[height_idx]

            # Width calculation
            if stack:
                width = i - stack[-1] - 1
            else:
                width = i

            area = height * width
            max_area = max(max_area, area)

        stack.append(i)

    return max_area

def maximal_rectangle_matrix(matrix):
    """
    Template for finding maximal rectangle in binary matrix
    Converts to histogram problem for each row
    """
    if not matrix or not matrix[0]:
        return 0

    n = len(matrix[0])
    heights = [0] * n
    max_area = 0

    for row in matrix:
        # Update heights (histogram for current row)
        for i in range(n):
            if row[i] == '1':
                heights[i] += 1
            else:
                heights[i] = 0

        # Find largest rectangle in this histogram
        max_area = max(max_area, largest_rectangle_histogram(heights))

    return max_area
```

```java
class Solution {
    public int largestRectangleArea(int[] heights) {
        Stack<Integer> stack = new Stack<>();
        int maxArea = 0;
        int n = heights.length;

        for (int i = 0; i <= n; i++) {
            int h = (i == n) ? 0 : heights[i];

            while (!stack.isEmpty() && heights[stack.peek()] > h) {
                int height = heights[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxArea = Math.max(maxArea, height * width);
            }

            stack.push(i);
        }

        return maxArea;
    }
}
```

## Visual Representation

```
Histogram: heights = [2, 1, 5, 6, 2, 3]

Visual:
      6
    5 6
    5 6   3
2   5 6 2 3
2 1 5 6 2 3
-----------
0 1 2 3 4 5 (indices)

Finding largest rectangle:

For height=6 at index 3:
  - Left boundary: can't extend past 5 (at index 2)
  - Right boundary: can't extend past 2 (at index 4)
  - Width: 1, Area: 6 * 1 = 6

For height=5 at index 2:
  - Left boundary: can't extend past 1 (at index 1)
  - Right boundary: can't extend past 2 (at index 4)
  - Width: 2 (indices 2-3), Area: 5 * 2 = 10

For height=2:
  - Can extend across entire array (minimum height)
  - Width: 6, Area: 2 * 6 = 12 ← Maximum!

Stack simulation with [2, 1, 5, 6, 2, 3, 0]:

i=0, h=2: stack=[0]
i=1, h=1: pop 0 (h=2 > 1)
          area = 2 * 1 = 2
          stack=[1]
i=2, h=5: stack=[1, 2]
i=3, h=6: stack=[1, 2, 3]
i=4, h=2: pop 3 (h=6 > 2), area = 6 * 1 = 6
          pop 2 (h=5 > 2), area = 5 * 2 = 10
          stack=[1, 4]
i=5, h=3: stack=[1, 4, 5]
i=6, h=0: pop 5 (h=3), area = 3 * 1 = 3
          pop 4 (h=2), area = 2 * 4 = 8
          pop 1 (h=1), area = 1 * 6 = 6
          stack=[6]

Max area = 10
```

## Problems from Spreadsheet

### 1. LC 84: Largest Rectangle in Histogram
**Difficulty:** Hard

**Problem:** Given array of integers representing histogram bar heights, find area of largest rectangle.

**Approach:**
- Use monotonic increasing stack to track indices
- When we see a bar shorter than stack top, we found right boundary
- Pop bars and calculate their maximum rectangle area
- Width = current_index - previous_smaller_index - 1
- Append 0 at end to flush all remaining bars from stack

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def largestRectangleArea(heights):
    stack = []
    max_area = 0
    # Add sentinel 0 to flush stack at end
    heights = heights + [0]

    for i, h in enumerate(heights):
        # Pop all bars taller than current
        while stack and heights[stack[-1]] > h:
            # This bar's height
            height_idx = stack.pop()
            height = heights[height_idx]

            # Calculate width
            if stack:
                # Width between previous bar and current
                width = i - stack[-1] - 1
            else:
                # Can extend to beginning
                width = i

            area = height * width
            max_area = max(max_area, area)

        stack.append(i)

    return max_area
```

**Java Solution:**
```java
public int largestRectangleArea(int[] heights) {
    Stack<Integer> stack = new Stack<>();
    int maxArea = 0;
    int n = heights.length;

    for (int i = 0; i <= n; i++) {
        // Use 0 as sentinel for last iteration
        int h = (i == n) ? 0 : heights[i];

        while (!stack.isEmpty() && heights[stack.peek()] > h) {
            int height = heights[stack.pop()];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            maxArea = Math.max(maxArea, height * width);
        }

        stack.push(i);
    }

    return maxArea;
}
```

**Alternative: Without modifying input**
```python
def largestRectangleArea(heights):
    stack = []
    max_area = 0
    n = len(heights)

    for i in range(n + 1):
        h = 0 if i == n else heights[i]

        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)

        if i < n:
            stack.append(i)

    return max_area
```

**Detailed Example:**
```
heights = [2, 1, 5, 6, 2, 3]

Process with sentinel [2, 1, 5, 6, 2, 3, 0]:

i=0, h=2:
  stack=[], push 0
  stack=[0]

i=1, h=1:
  heights[0]=2 > 1, pop
  height=2, width=1-0=1, area=2*1=2
  stack=[], push 1
  stack=[1]

i=2, h=5:
  heights[1]=1 < 5, push 2
  stack=[1, 2]

i=3, h=6:
  heights[2]=5 < 6, push 3
  stack=[1, 2, 3]

i=4, h=2:
  heights[3]=6 > 2, pop 3
  height=6, width=4-2-1=1, area=6*1=6
  heights[2]=5 > 2, pop 2
  height=5, width=4-1-1=2, area=5*2=10 ✓
  heights[1]=1 < 2, push 4
  stack=[1, 4]

i=5, h=3:
  heights[4]=2 < 3, push 5
  stack=[1, 4, 5]

i=6, h=0:
  heights[5]=3 > 0, pop 5
  height=3, width=6-4-1=1, area=3*1=3
  heights[4]=2 > 0, pop 4
  height=2, width=6-1-1=4, area=2*4=8
  heights[1]=1 > 0, pop 1
  height=1, width=6-0=6, area=1*6=6
  stack=[]

Maximum area = 10
```

---

### 2. LC 85: Maximal Rectangle
**Difficulty:** Hard

**Problem:** Given binary matrix filled with 0's and 1's, find largest rectangle containing only 1's.

**Approach:**
- Convert to histogram problem for each row
- For each row, update heights array:
  - If matrix[i][j] == '1': heights[j]++
  - If matrix[i][j] == '0': heights[j] = 0
- Apply largest rectangle in histogram for each row
- Track maximum area across all rows

**Time Complexity:** O(n * m) where n=rows, m=cols
**Space Complexity:** O(m)

**Code:**
```python
def maximalRectangle(matrix):
    if not matrix or not matrix[0]:
        return 0

    def largest_rectangle(heights):
        stack = []
        max_area = 0
        heights = heights + [0]

        for i, h in enumerate(heights):
            while stack and heights[stack[-1]] > h:
                height = heights[stack.pop()]
                width = i if not stack else i - stack[-1] - 1
                max_area = max(max_area, height * width)
            stack.append(i)

        return max_area

    n = len(matrix[0])
    heights = [0] * n
    max_area = 0

    for row in matrix:
        # Update heights for current row
        for i in range(n):
            if row[i] == '1':
                heights[i] += 1
            else:
                heights[i] = 0

        # Find largest rectangle in this histogram
        max_area = max(max_area, largest_rectangle(heights))

    return max_area
```

**Java Solution:**
```java
public int maximalRectangle(char[][] matrix) {
    if (matrix.length == 0 || matrix[0].length == 0) {
        return 0;
    }

    int m = matrix.length;
    int n = matrix[0].length;
    int[] heights = new int[n];
    int maxArea = 0;

    for (int i = 0; i < m; i++) {
        // Update heights
        for (int j = 0; j < n; j++) {
            if (matrix[i][j] == '1') {
                heights[j]++;
            } else {
                heights[j] = 0;
            }
        }

        // Calculate max rectangle for this row
        maxArea = Math.max(maxArea, largestRectangleArea(heights));
    }

    return maxArea;
}

private int largestRectangleArea(int[] heights) {
    Stack<Integer> stack = new Stack<>();
    int maxArea = 0;
    int n = heights.length;

    for (int i = 0; i <= n; i++) {
        int h = (i == n) ? 0 : heights[i];

        while (!stack.isEmpty() && heights[stack.peek()] > h) {
            int height = heights[stack.pop()];
            int width = stack.isEmpty() ? i : i - stack.peek() - 1;
            maxArea = Math.max(maxArea, height * width);
        }

        stack.push(i);
    }

    return maxArea;
}
```

**Example:**
```
matrix = [
  ['1','0','1','0','0'],
  ['1','0','1','1','1'],
  ['1','1','1','1','1'],
  ['1','0','0','1','0']
]

Row 0: heights = [1, 0, 1, 0, 0]
       max_area = 1

Row 1: heights = [2, 0, 2, 1, 1]
       max_area = max(1, 3) = 3

Row 2: heights = [3, 1, 3, 2, 2]
       max_area = max(3, 6) = 6 ✓

Row 3: heights = [4, 0, 0, 3, 0]
       max_area = max(6, 4) = 6

Result: 6 (rectangle from row 0-2, col 2-4)
```

---

## Additional Practice Problems

### 3. LC 221: Maximal Square
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar to maximal rectangle but constrained to squares
- Can use DP or stack-based approach
- Good for understanding constraint variations
- Simpler than maximal rectangle - good warm-up

**Code (DP approach):**
```python
def maximalSquare(matrix):
    if not matrix or not matrix[0]:
        return 0

    m, n = len(matrix), len(matrix[0])
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    max_side = 0

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if matrix[i-1][j-1] == '1':
                dp[i][j] = min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1
                max_side = max(max_side, dp[i][j])

    return max_side * max_side
```

**Code (Stack-based - using histogram approach):**
```python
def maximalSquare(matrix):
    if not matrix or not matrix[0]:
        return 0

    def largest_square_histogram(heights):
        stack = []
        max_side = 0

        for i, h in enumerate(heights + [0]):
            while stack and heights[stack[-1]] > h:
                height = heights[stack.pop()]
                width = i if not stack else i - stack[-1] - 1
                # For square: min(height, width)
                side = min(height, width)
                max_side = max(max_side, side)
            stack.append(i)

        return max_side

    n = len(matrix[0])
    heights = [0] * n
    max_side = 0

    for row in matrix:
        for i in range(n):
            heights[i] = heights[i] + 1 if row[i] == '1' else 0

        max_side = max(max_side, largest_square_histogram(heights))

    return max_side * max_side
```

---

### 4. LC 1277: Count Square Submatrices with All Ones
**Difficulty:** Medium

**Why It's Good Practice:**
- Extension of maximal square
- Counts all squares instead of finding largest
- DP approach is simpler, but histogram approach possible
- Good for understanding counting vs optimization

**Code:**
```python
def countSquares(matrix):
    if not matrix or not matrix[0]:
        return 0

    m, n = len(matrix), len(matrix[0])
    dp = [[0] * n for _ in range(m)]
    total = 0

    for i in range(m):
        for j in range(n):
            if matrix[i][j] == 1:
                if i == 0 or j == 0:
                    dp[i][j] = 1
                else:
                    dp[i][j] = min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1
                total += dp[i][j]

    return total
```

---

### 5. LC 1504: Count Submatrices With All Ones
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar to maximal rectangle but counts all rectangles
- Uses histogram approach with additional counting
- More complex than counting squares
- Excellent for mastering the pattern

**Code:**
```python
def numSubmat(mat):
    m, n = len(mat), len(mat[0])
    heights = [0] * n
    total = 0

    for row in mat:
        for j in range(n):
            heights[j] = heights[j] + 1 if row[j] == 1 else 0

        # For each position, count rectangles ending here
        stack = []
        for i in range(n):
            count = 0
            while stack and heights[stack[-1]] >= heights[i]:
                j = stack.pop()
                count += counts[j]
                if heights[j] > heights[i]:
                    count -= (heights[j] - heights[i]) * (j - (stack[-1] if stack else -1))

            counts = [0] * n
            counts[i] = count + heights[i]
            total += counts[i]
            stack.append(i)

    return total
```

**Simpler approach:**
```python
def numSubmat(mat):
    m, n = len(mat), len(mat[0])
    result = 0

    for i in range(m):
        heights = [0] * n
        for j in range(i, m):
            for k in range(n):
                if mat[j][k] == 1:
                    heights[k] += 1
                else:
                    heights[k] = 0

            # Count rectangles in this histogram
            result += count_rectangles(heights)

    return result

def count_rectangles(heights):
    count = 0
    for i in range(len(heights)):
        min_height = float('inf')
        for j in range(i, len(heights)):
            min_height = min(min_height, heights[j])
            if min_height == 0:
                break
            count += min_height
    return count
```

---

## Common Pitfalls

1. **Not adding sentinel value:**
   ```python
   # Without sentinel, bars at end won't be processed
   heights = heights + [0]  # Add sentinel
   ```

2. **Wrong width calculation:**
   ```python
   # Correct width calculation
   width = i if not stack else i - stack[-1] - 1
   # Not: i - stack[-1] (wrong!)
   ```

3. **Storing heights instead of indices:**
   ```python
   stack.append(i)  # Store index, not heights[i]
   # Indices needed for width calculation
   ```

4. **Not resetting heights for matrix:**
   ```python
   if matrix[i][j] == '1':
       heights[j] += 1
   else:
       heights[j] = 0  # Must reset!
   ```

5. **Off-by-one in loop:**
   ```python
   for i in range(n + 1):  # Include sentinel iteration
       h = 0 if i == n else heights[i]
   ```

## Tips and Tricks

1. **Always use monotonic increasing stack:**
   ```python
   # Pop when current height < stack top
   while stack and heights[stack[-1]] > h:
       # Calculate area
   ```

2. **Add sentinel to flush stack:**
   ```python
   # Either modify input
   heights = heights + [0]
   # Or check in loop
   h = 0 if i == n else heights[i]
   ```

3. **Width calculation pattern:**
   ```python
   if stack:
       width = i - stack[-1] - 1  # Between bars
   else:
       width = i  # From beginning
   ```

4. **For matrix problems:**
   ```python
   # Update heights row by row
   # Reset to 0 when encountering 0
   # Apply histogram algorithm
   ```

5. **Understanding the intuition:**
   ```python
   # Each bar defines a potential rectangle
   # Stack maintains increasing heights
   # When we pop, we know:
   #   - Height: the popped bar
   #   - Left boundary: previous in stack
   #   - Right boundary: current index
   ```

## Pattern Variations

### 1. Basic Histogram
```python
def largest_rectangle(heights):
    stack = []
    max_area = 0

    for i in range(len(heights) + 1):
        h = 0 if i == len(heights) else heights[i]

        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)

        if i < len(heights):
            stack.append(i)

    return max_area
```

### 2. Matrix to Histogram
```python
def matrix_to_histograms(matrix):
    if not matrix:
        return []

    n = len(matrix[0])
    heights = [0] * n
    histograms = []

    for row in matrix:
        for i in range(n):
            heights[i] = heights[i] + 1 if row[i] == '1' else 0
        histograms.append(heights[:])

    return histograms
```

### 3. Square Constraint
```python
def largest_square_histogram(heights):
    stack = []
    max_side = 0

    for i, h in enumerate(heights + [0]):
        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            side = min(height, width)  # Square constraint
            max_side = max(max_side, side)
        stack.append(i)

    return max_side
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Largest Rectangle Histogram (LC 84) | O(n) | O(n) | Each element pushed/popped once |
| Maximal Rectangle (LC 85) | O(n*m) | O(m) | Histogram for each row |
| Maximal Square (LC 221) | O(n*m) | O(m) | DP or histogram approach |
| Count Submatrices (LC 1504) | O(n*m) | O(m) | Enhanced histogram counting |

## Related Patterns
- Pattern 65: Monotonic Stack (foundation for this pattern)
- Dynamic Programming (alternative for some problems)
- Pattern 42: 2D Matrix Traversal

---

**Previous Pattern:** [Pattern 68: Min Stack Design](../Pattern-68-Min-Stack-Design/README.md)

## Summary

The Largest Rectangle pattern is one of the most elegant uses of monotonic stacks. The key insights are:

1. **For each bar, find its maximum extent**: How far left and right can it extend at its height?
2. **Monotonic stack maintains potential left boundaries**: Only increasing heights remain in stack
3. **Popping calculates area**: When we pop, we know exact boundaries for that height
4. **Matrix problems reduce to histogram**: Convert 2D to multiple 1D histogram problems

Master this pattern by:
- Understanding the width calculation thoroughly
- Practicing the sentinel value technique
- Converting matrix problems to histograms
- Recognizing when area optimization needs this approach
