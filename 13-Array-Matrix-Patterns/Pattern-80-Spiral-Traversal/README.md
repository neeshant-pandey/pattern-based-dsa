# Pattern 80: Spiral Traversal

## Overview
The Spiral Traversal pattern visits matrix elements in a spiral order - starting from the outer boundary and moving inward layer by layer. This pattern requires careful boundary management and direction changes. It's commonly used for matrix traversal problems and can also work in reverse to generate spiral matrices.

## Key Characteristics
- Traverses in four directions: right, down, left, up
- Processes one layer (boundary) at a time
- Adjusts boundaries after each direction
- Handles rectangular matrices (m × n)
- Time Complexity: O(m × n) - visits each element once
- Space Complexity: O(1) for traversal, O(m×n) for result

## When to Use This Pattern
- Traversing matrix in spiral order
- Generating spiral matrices
- Layer-by-layer matrix processing
- Clockwise/counterclockwise traversal
- Matrix printing in specific patterns
- Simulating movement in 2D grid

## Template Code

```python
def spiral_order(matrix):
    """
    Traverse matrix in spiral order (clockwise)
    """
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])
    result = []

    top, bottom = 0, m - 1
    left, right = 0, n - 1

    while top <= bottom and left <= right:
        # Move right
        for col in range(left, right + 1):
            result.append(matrix[top][col])
        top += 1

        # Move down
        for row in range(top, bottom + 1):
            result.append(matrix[row][right])
        right -= 1

        # Move left (if still in bounds)
        if top <= bottom:
            for col in range(right, left - 1, -1):
                result.append(matrix[bottom][col])
            bottom -= 1

        # Move up (if still in bounds)
        if left <= right:
            for row in range(bottom, top - 1, -1):
                result.append(matrix[row][left])
            left += 1

    return result
```

```java
class Solution {
    public List<Integer> spiralOrder(int[][] matrix) {
        List<Integer> result = new ArrayList<>();
        if (matrix == null || matrix.length == 0) return result;

        int m = matrix.length, n = matrix[0].length;
        int top = 0, bottom = m - 1;
        int left = 0, right = n - 1;

        while (top <= bottom && left <= right) {
            // Move right
            for (int col = left; col <= right; col++) {
                result.add(matrix[top][col]);
            }
            top++;

            // Move down
            for (int row = top; row <= bottom; row++) {
                result.add(matrix[row][right]);
            }
            right--;

            // Move left
            if (top <= bottom) {
                for (int col = right; col >= left; col--) {
                    result.add(matrix[bottom][col]);
                }
                bottom--;
            }

            // Move up
            if (left <= right) {
                for (int row = bottom; row >= top; row--) {
                    result.add(matrix[row][left]);
                }
                left++;
            }
        }

        return result;
    }
}
```

## Visual Representation

```
Spiral Order Traversal (3×4):
 1  2  3  4
 5  6  7  8
 9 10 11 12

Direction sequence:
→ → → ↓ ↓ ← ← ← ↑ → → ↓

Result: [1,2,3,4,8,12,11,10,9,5,6,7]

Step by step:
Layer 1 (outer):
→: 1, 2, 3, 4 (top row)
↓: 8, 12 (right column)
←: 11, 10, 9 (bottom row)
↑: 5 (left column)

Layer 2 (inner):
→: 6, 7 (remaining)

Boundary tracking:
Initial:  top=0, bottom=2, left=0, right=3
After →:  top=1, bottom=2, left=0, right=3
After ↓:  top=1, bottom=2, left=0, right=2
After ←:  top=1, bottom=1, left=0, right=2
After ↑:  top=1, bottom=1, left=1, right=2
Continue...
```

## Problems from Spreadsheet

### 1. LC 54: Spiral Matrix
**Difficulty:** Medium

**Problem:** Return elements of matrix in spiral order.

**Approach:**
- Track four boundaries: top, bottom, left, right
- Move in four directions sequentially
- Update boundaries after each direction
- Check boundaries before moving left and up
- Continue until boundaries cross

**Time Complexity:** O(m × n)
**Space Complexity:** O(1) excluding output

**Code:**
```python
def spiralOrder(matrix):
    if not matrix or not matrix[0]:
        return []

    m, n = len(matrix), len(matrix[0])
    result = []

    top, bottom = 0, m - 1
    left, right = 0, n - 1

    while top <= bottom and left <= right:
        # Right
        for col in range(left, right + 1):
            result.append(matrix[top][col])
        top += 1

        # Down
        for row in range(top, bottom + 1):
            result.append(matrix[row][right])
        right -= 1

        # Left (check if row still exists)
        if top <= bottom:
            for col in range(right, left - 1, -1):
                result.append(matrix[bottom][col])
            bottom -= 1

        # Up (check if column still exists)
        if left <= right:
            for row in range(bottom, top - 1, -1):
                result.append(matrix[row][left])
            left += 1

    return result
```

---

### 2. LC 59: Spiral Matrix II
**Difficulty:** Medium

**Problem:** Generate n×n matrix filled with elements 1 to n² in spiral order.

**Approach:**
- Similar to traversal but fill values instead
- Start with num = 1, increment after each placement
- Use same boundary technique
- Simpler because it's always square

**Time Complexity:** O(n²)
**Space Complexity:** O(1) excluding output

**Code:**
```python
def generateMatrix(n):
    matrix = [[0] * n for _ in range(n)]

    top, bottom = 0, n - 1
    left, right = 0, n - 1
    num = 1

    while top <= bottom and left <= right:
        # Right
        for col in range(left, right + 1):
            matrix[top][col] = num
            num += 1
        top += 1

        # Down
        for row in range(top, bottom + 1):
            matrix[row][right] = num
            num += 1
        right -= 1

        # Left
        for col in range(right, left - 1, -1):
            matrix[bottom][col] = num
            num += 1
        bottom -= 1

        # Up
        for row in range(bottom, top - 1, -1):
            matrix[row][left] = num
            num += 1
        left += 1

    return matrix
```

---

### 3. LC 885: Spiral Matrix III
**Difficulty:** Medium

**Problem:** Start at (r0, c0) and walk in spiral, return coordinates in order visited.

**Approach:**
- Different from standard spiral - can go out of bounds
- Increase step size after every two directions
- Pattern: 1 right, 1 down, 2 left, 2 up, 3 right, 3 down...
- Only add coordinates if in bounds

**Time Complexity:** O(max(m, n)²)
**Space Complexity:** O(1) excluding output

**Code:**
```python
def spiralMatrixIII(rows, cols, r0, c0):
    result = [[r0, c0]]

    # Directions: right, down, left, up
    dr = [0, 1, 0, -1]
    dc = [1, 0, -1, 0]

    r, c = r0, c0
    direction = 0
    steps = 0

    while len(result) < rows * cols:
        # Increase steps after every two directions
        if direction == 0 or direction == 2:
            steps += 1

        # Walk 'steps' in current direction
        for _ in range(steps):
            r += dr[direction]
            c += dc[direction]

            # Add if in bounds
            if 0 <= r < rows and 0 <= c < cols:
                result.append([r, c])

        # Change direction (rotate clockwise)
        direction = (direction + 1) % 4

    return result
```

---

### 4. LC 2326: Spiral Matrix IV
**Difficulty:** Medium

**Problem:** Fill matrix in spiral order using values from linked list, use -1 for remaining.

**Approach:**
- Combine spiral generation with linked list traversal
- Fill from linked list while available
- Fill -1 when list exhausted
- Use standard spiral boundary technique

**Time Complexity:** O(m × n)
**Space Complexity:** O(1) excluding output

**Code:**
```python
def spiralMatrix(m, n, head):
    matrix = [[-1] * n for _ in range(m)]

    top, bottom = 0, m - 1
    left, right = 0, n - 1
    curr = head

    while top <= bottom and left <= right:
        # Right
        for col in range(left, right + 1):
            if curr:
                matrix[top][col] = curr.val
                curr = curr.next
        top += 1

        # Down
        for row in range(top, bottom + 1):
            if curr:
                matrix[row][right] = curr.val
                curr = curr.next
        right -= 1

        # Left
        if top <= bottom:
            for col in range(right, left - 1, -1):
                if curr:
                    matrix[bottom][col] = curr.val
                    curr = curr.next
            bottom -= 1

        # Up
        if left <= right:
            for row in range(bottom, top - 1, -1):
                if curr:
                    matrix[row][left] = curr.val
                    curr = curr.next
            left += 1

    return matrix
```

---

## Common Pitfalls

1. **Forgetting boundary checks:**
   ```python
   # Wrong: May process same row/col twice
   for col in range(right, left - 1, -1):
       result.append(matrix[bottom][col])

   # Correct: Check if row still exists
   if top <= bottom:
       for col in range(right, left - 1, -1):
           result.append(matrix[bottom][col])
   ```

2. **Off-by-one in ranges:**
   ```python
   # Include endpoint
   range(left, right + 1)  # ✓
   range(left, right)      # ✗
   ```

3. **Not updating boundaries:**
   ```python
   # Must update after each direction
   top += 1
   right -= 1
   bottom -= 1
   left += 1
   ```

4. **Wrong loop condition:**
   ```python
   # Must check both dimensions
   while top <= bottom and left <= right:  # ✓
   while top <= bottom or left <= right:   # ✗
   ```

## Tips and Tricks

1. **Direction vectors:**
   ```python
   # Can use direction arrays
   dr = [0, 1, 0, -1]  # row changes
   dc = [1, 0, -1, 0]  # col changes
   # right, down, left, up
   ```

2. **Check before left/up:**
   ```python
   # Always check if row/col still valid
   if top <= bottom:  # for left movement
   if left <= right:  # for up movement
   ```

3. **Boundary update order:**
   ```python
   # After right: top++
   # After down:  right--
   # After left:  bottom--
   # After up:    left++
   ```

4. **For generation, start num at 1:**
   ```python
   num = 1
   matrix[r][c] = num
   num += 1
   ```

## Pattern Variations

### Standard Spiral Traversal
```python
def spiral_order(matrix):
    result = []
    if not matrix:
        return result

    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1

    while top <= bottom and left <= right:
        for col in range(left, right + 1):
            result.append(matrix[top][col])
        top += 1

        for row in range(top, bottom + 1):
            result.append(matrix[row][right])
        right -= 1

        if top <= bottom:
            for col in range(right, left - 1, -1):
                result.append(matrix[bottom][col])
            bottom -= 1

        if left <= right:
            for row in range(bottom, top - 1, -1):
                result.append(matrix[row][left])
            left += 1

    return result
```

### Spiral Generation
```python
def generate_matrix(n):
    matrix = [[0] * n for _ in range(n)]
    top = left = 0
    bottom = right = n - 1
    num = 1

    while num <= n * n:
        for col in range(left, right + 1):
            matrix[top][col] = num
            num += 1
        top += 1

        for row in range(top, bottom + 1):
            matrix[row][right] = num
            num += 1
        right -= 1

        for col in range(right, left - 1, -1):
            matrix[bottom][col] = num
            num += 1
        bottom -= 1

        for row in range(bottom, top - 1, -1):
            matrix[row][left] = num
            num += 1
        left += 1

    return matrix
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Spiral Traversal | O(m×n) | O(1) | Each element once |
| Spiral Generation | O(n²) | O(1) | Excluding output |
| Spiral III | O(max(m,n)²) | O(1) | Can go out of bounds |
| With Linked List | O(m×n) | O(1) | Linear traversal |

## Related Patterns
- Pattern 79: In-place Rotation
- Pattern 81: Set Matrix Zeroes
- Direction-based traversal
- Layer-by-layer processing

---

**Previous Pattern:** [Pattern 79: In-place Rotation](../Pattern-79-In-Place-Rotation/README.md)
**Next Pattern:** [Pattern 81: Set Matrix Zeroes](../Pattern-81-Set-Matrix-Zeroes/README.md)
