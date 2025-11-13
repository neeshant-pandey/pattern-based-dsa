# Pattern 81: Set Matrix Zeroes

## Overview
The Set Matrix Zeroes pattern modifies a matrix such that if an element is 0, its entire row and column are set to 0. The challenge is doing this in-place with minimal extra space. This pattern demonstrates clever use of the matrix itself for tracking which rows and columns need to be zeroed.

## Key Characteristics
- Must set entire row and column to 0 if element is 0
- Can be done with O(m+n), O(n), or O(1) space
- Uses first row/column as markers for O(1) solution
- Requires careful ordering of operations
- Time Complexity: O(m × n)
- Space Complexity: O(1) optimal solution

## When to Use This Pattern
- Matrix modification based on element values
- In-place matrix operations with constraints
- Problems requiring row/column marking
- Game of Life type problems
- Diagonal matrix operations

## Template Code

```python
def setZeroes(matrix):
    """
    Set matrix zeroes using O(1) space
    Use first row and column as markers
    """
    if not matrix:
        return

    m, n = len(matrix), len(matrix[0])
    first_row_zero = False
    first_col_zero = False

    # Check if first row has zero
    for j in range(n):
        if matrix[0][j] == 0:
            first_row_zero = True
            break

    # Check if first column has zero
    for i in range(m):
        if matrix[i][0] == 0:
            first_col_zero = True
            break

    # Use first row and column as markers
    for i in range(1, m):
        for j in range(1, n):
            if matrix[i][j] == 0:
                matrix[i][0] = 0
                matrix[0][j] = 0

    # Set zeros based on markers
    for i in range(1, m):
        for j in range(1, n):
            if matrix[i][0] == 0 or matrix[0][j] == 0:
                matrix[i][j] = 0

    # Handle first row
    if first_row_zero:
        for j in range(n):
            matrix[0][j] = 0

    # Handle first column
    if first_col_zero:
        for i in range(m):
            matrix[i][0] = 0
```

## Problems from Spreadsheet

### LC 73: Set Matrix Zeroes

**Problem:** Set entire row and column to 0 if element is 0.

**Approach:**
- O(m+n) space: Use sets to track rows and columns
- O(1) space: Use first row/column as markers
- Need flags for first row/column themselves

**Time:** O(m×n) **Space:** O(1)

```python
def setZeroes(matrix):
    m, n = len(matrix), len(matrix[0])
    first_row_zero = any(matrix[0][j] == 0 for j in range(n))
    first_col_zero = any(matrix[i][0] == 0 for i in range(m))

    # Mark zeros on first row/col
    for i in range(1, m):
        for j in range(1, n):
            if matrix[i][j] == 0:
                matrix[0][j] = matrix[i][0] = 0

    # Set zeros
    for i in range(1, m):
        for j in range(1, n):
            if matrix[0][j] == 0 or matrix[i][0] == 0:
                matrix[i][j] = 0

    if first_row_zero:
        matrix[0] = [0] * n
    if first_col_zero:
        for i in range(m):
            matrix[i][0] = 0
```

### LC 289: Game of Life

**Problem:** Update board based on neighbor counts.

**Approach:**
- Use encoding to track current and next state
- 0->1: encode as 2
- 1->0: keep as 1, will be set to 0
- Decode in second pass

**Time:** O(m×n) **Space:** O(1)

```python
def gameOfLife(board):
    m, n = len(board), len(board[0])

    def count_live_neighbors(r, c):
        count = 0
        for dr in [-1, 0, 1]:
            for dc in [-1, 0, 1]:
                if dr == 0 and dc == 0:
                    continue
                nr, nc = r + dr, c + dc
                if 0 <= nr < m and 0 <= nc < n and abs(board[nr][nc]) == 1:
                    count += 1
        return count

    # Encode: -1 for 1->0, 2 for 0->1
    for i in range(m):
        for j in range(n):
            live = count_live_neighbors(i, j)
            if board[i][j] == 1 and (live < 2 or live > 3):
                board[i][j] = -1
            elif board[i][j] == 0 and live == 3:
                board[i][j] = 2

    # Decode
    for i in range(m):
        for j in range(n):
            if board[i][j] > 0:
                board[i][j] = 1
            else:
                board[i][j] = 0
```

### LC 498: Diagonal Traverse

**Problem:** Traverse matrix diagonally.

**Approach:**
- Diagonals alternate direction
- For diagonal d, elements where i+j=d
- Handle direction reversal

**Time:** O(m×n) **Space:** O(1)

```python
def findDiagonalOrder(mat):
    m, n = len(mat), len(mat[0])
    result = []

    for d in range(m + n - 1):
        temp = []
        # Find all elements in diagonal d
        r = 0 if d < n else d - n + 1
        c = d if d < n else n - 1

        while r < m and c >= 0:
            temp.append(mat[r][c])
            r += 1
            c -= 1

        # Reverse every other diagonal
        if d % 2 == 0:
            result.extend(temp[::-1])
        else:
            result.extend(temp)

    return result
```

## Related Patterns
- Pattern 79: In-place Rotation
- Pattern 80: Spiral Traversal

---

**Previous:** [Pattern 80: Spiral Traversal](../Pattern-80-Spiral-Traversal/README.md)
**Next:** [Pattern 82: Product Except Self](../Pattern-82-Product-Except-Self/README.md)
