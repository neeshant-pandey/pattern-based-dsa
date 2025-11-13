# Pattern 51: N-Queens / Constraint Satisfaction

## Overview
The N-Queens/Constraint Satisfaction pattern uses backtracking to solve problems where we need to place items on a board while satisfying multiple constraints simultaneously. For N-Queens, we place N queens on an N×N chessboard such that no two queens attack each other (same row, column, or diagonal). This pattern is the foundation for solving constraint satisfaction problems (CSP) like Sudoku, graph coloring, and scheduling with conflicts.

## Key Characteristics
- Place items while satisfying multiple constraints
- Check validity before and during placement
- Systematic exploration of valid configurations
- Early pruning when constraints violated
- Time Complexity: O(N!) for N-Queens
- Space Complexity: O(N) for recursion and tracking

## When to Use This Pattern
- N-Queens problem and variants
- Sudoku solver
- Graph coloring problems
- Scheduling with conflicts
- Latin squares and magic squares
- Constraint satisfaction problems
- Board configuration problems

## Backtracking Template

```python
def solve_n_queens(n):
    """
    Template for N-Queens constraint satisfaction
    """
    result = []
    board = [['.'] * n for _ in range(n)]

    # Track attacked positions
    cols = set()
    diag1 = set()  # row - col
    diag2 = set()  # row + col

    def backtrack(row):
        # Base case: placed all queens
        if row == n:
            result.append([''.join(row) for row in board])
            return

        # Try placing queen in each column of current row
        for col in range(n):
            # Check constraints
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue

            # Place queen
            board[row][col] = 'Q'
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            # Recurse to next row
            backtrack(row + 1)

            # Remove queen (backtrack)
            board[row][col] = '.'
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)

    backtrack(0)
    return result
```

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        char[][] board = new char[n][n];

        // Initialize board
        for (int i = 0; i < n; i++) {
            Arrays.fill(board[i], '.');
        }

        Set<Integer> cols = new HashSet<>();
        Set<Integer> diag1 = new HashSet<>();
        Set<Integer> diag2 = new HashSet<>();

        backtrack(0, n, board, cols, diag1, diag2, result);
        return result;
    }

    private void backtrack(int row, int n, char[][] board,
                          Set<Integer> cols, Set<Integer> diag1,
                          Set<Integer> diag2,
                          List<List<String>> result) {
        if (row == n) {
            result.add(constructBoard(board));
            return;
        }

        for (int col = 0; col < n; col++) {
            if (cols.contains(col) ||
                diag1.contains(row - col) ||
                diag2.contains(row + col)) {
                continue;
            }

            board[row][col] = 'Q';
            cols.add(col);
            diag1.add(row - col);
            diag2.add(row + col);

            backtrack(row + 1, n, board, cols, diag1, diag2, result);

            board[row][col] = '.';
            cols.remove(col);
            diag1.remove(row - col);
            diag2.remove(row + col);
        }
    }

    private List<String> constructBoard(char[][] board) {
        List<String> result = new ArrayList<>();
        for (char[] row : board) {
            result.add(new String(row));
        }
        return result;
    }
}
```

## Decision Tree Visualization

```
N-Queens for n=4:

Level 0 (Row 0): Try each column
    0    1    2    3
    Q    .    .    .
   / \  |  \  |  \  |
  ...  ... ... ...

Level 1 (Row 1): Try valid columns (not under attack)
After placing Q at (0,1):
    .    Q    .    .
    ?    X    ?    X  (X = attacked positions)

Try col 0: Invalid (diagonal from (0,1))
Try col 1: Invalid (same column)
Try col 2: Invalid (diagonal from (0,1))
Try col 3: Valid! Place Q at (1,3)

Continue this pattern...

Valid Solution for n=4:
. Q . .     (Q at row 0, col 1)
. . . Q     (Q at row 1, col 3)
Q . . .     (Q at row 2, col 0)
. . Q .     (Q at row 3, col 2)

Attack Pattern Visualization:
Row 0: . Q . .
       ╱│╲
Diagonal, Column, Diagonal attacks

Constraint Tracking:
- cols = {1, 3, 0, 2}
- diag1 (row-col) = {-1, -2, 2, 1}
- diag2 (row+col) = {1, 4, 2, 5}
```

## Constraint Visualization

```
N-Queens Constraints (3 types):

1. Column Constraint:
   . Q .
   . X .  ← Can't place here
   . X .

2. Diagonal Constraint (↘):
   . Q .
   . . X  ← Can't place here
   . . .

   Formula: row - col is constant
   Example: (0,1) has row-col = -1
            (1,2) has row-col = -1 (same diagonal)

3. Diagonal Constraint (↙):
   . Q .
   X . .  ← Can't place here
   . . .

   Formula: row + col is constant
   Example: (0,1) has row+col = 1
            (1,0) has row+col = 1 (same diagonal)

Tracking with Sets:
cols = {occupied columns}
diag1 = {row - col values}
diag2 = {row + col values}

O(1) constraint checking with sets!
```

## Problems from Spreadsheet

### 1. LC 37: Sudoku Solver
**Difficulty:** Hard

**Problem:** Write a program to solve a Sudoku puzzle by filling the empty cells. A sudoku solution must satisfy all of the following rules:
- Each of the digits 1-9 must occur exactly once in each row
- Each of the digits 1-9 must occur exactly once in each column
- Each of the digits 1-9 must occur exactly once in each 3×3 sub-box

**Approach:**
- Find empty cell (marked with '.')
- Try placing digits 1-9
- Check if placement is valid (row, column, box)
- Recurse to fill remaining cells
- Backtrack if no valid digit works

**Time Complexity:** O(9^(n×n)) worst case, but heavy pruning makes it practical
**Space Complexity:** O(n×n) for recursion depth

**Code:**
```python
def solveSudoku(board):
    """
    Solve Sudoku using backtracking with constraint checking
    Modifies board in-place
    """
    def is_valid(row, col, num):
        # Check row
        if num in board[row]:
            return False

        # Check column
        for r in range(9):
            if board[r][col] == num:
                return False

        # Check 3x3 box
        box_row, box_col = 3 * (row // 3), 3 * (col // 3)
        for r in range(box_row, box_row + 3):
            for c in range(box_col, box_col + 3):
                if board[r][c] == num:
                    return False

        return True

    def backtrack():
        # Find next empty cell
        for row in range(9):
            for col in range(9):
                if board[row][col] == '.':
                    # Try each digit 1-9
                    for num in '123456789':
                        if is_valid(row, col, num):
                            # Place digit
                            board[row][col] = num

                            # Recurse
                            if backtrack():
                                return True

                            # Backtrack
                            board[row][col] = '.'

                    # No valid digit found
                    return False

        # All cells filled
        return True

    backtrack()


# Optimized version with constraint tracking
def solveSudoku_optimized(board):
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]
    empty = []

    # Initialize constraints
    for r in range(9):
        for c in range(9):
            if board[r][c] == '.':
                empty.append((r, c))
            else:
                num = board[r][c]
                rows[r].add(num)
                cols[c].add(num)
                boxes[(r // 3) * 3 + c // 3].add(num)

    def backtrack(idx):
        if idx == len(empty):
            return True

        row, col = empty[idx]
        box_idx = (row // 3) * 3 + col // 3

        for num in '123456789':
            if (num not in rows[row] and
                num not in cols[col] and
                num not in boxes[box_idx]):

                # Place digit
                board[row][col] = num
                rows[row].add(num)
                cols[col].add(num)
                boxes[box_idx].add(num)

                if backtrack(idx + 1):
                    return True

                # Backtrack
                board[row][col] = '.'
                rows[row].remove(num)
                cols[col].remove(num)
                boxes[box_idx].remove(num)

        return False

    backtrack(0)
```

```java
class Solution {
    public void solveSudoku(char[][] board) {
        backtrack(board);
    }

    private boolean backtrack(char[][] board) {
        for (int row = 0; row < 9; row++) {
            for (int col = 0; col < 9; col++) {
                if (board[row][col] == '.') {
                    for (char num = '1'; num <= '9'; num++) {
                        if (isValid(board, row, col, num)) {
                            board[row][col] = num;

                            if (backtrack(board)) {
                                return true;
                            }

                            board[row][col] = '.';
                        }
                    }
                    return false;
                }
            }
        }
        return true;
    }

    private boolean isValid(char[][] board, int row, int col, char num) {
        // Check row and column
        for (int i = 0; i < 9; i++) {
            if (board[row][i] == num || board[i][col] == num) {
                return false;
            }
        }

        // Check 3x3 box
        int boxRow = 3 * (row / 3);
        int boxCol = 3 * (col / 3);
        for (int r = boxRow; r < boxRow + 3; r++) {
            for (int c = boxCol; c < boxCol + 3; c++) {
                if (board[r][c] == num) {
                    return false;
                }
            }
        }

        return true;
    }
}
```

---

### 2. LC 51: N-Queens
**Difficulty:** Hard

**Problem:** The N-Queens puzzle is to place n queens on an n×n chessboard such that no two queens attack each other. Return all distinct solutions.

**Approach:**
- Place one queen per row (from top to bottom)
- For each row, try each column
- Check if placement violates constraints
- Track occupied columns and diagonals
- Backtrack when no valid placement

**Time Complexity:** O(N!)
**Space Complexity:** O(N) for recursion and sets

**Code:**
```python
def solveNQueens(n):
    result = []
    board = [['.'] * n for _ in range(n)]

    cols = set()
    diag1 = set()  # row - col
    diag2 = set()  # row + col

    def backtrack(row):
        if row == n:
            result.append([''.join(row) for row in board])
            return

        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue

            # Place queen
            board[row][col] = 'Q'
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            backtrack(row + 1)

            # Remove queen
            board[row][col] = '.'
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)

    backtrack(0)
    return result
```

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        char[][] board = new char[n][n];

        for (int i = 0; i < n; i++) {
            Arrays.fill(board[i], '.');
        }

        Set<Integer> cols = new HashSet<>();
        Set<Integer> diag1 = new HashSet<>();
        Set<Integer> diag2 = new HashSet<>();

        backtrack(0, n, board, cols, diag1, diag2, result);
        return result;
    }

    private void backtrack(int row, int n, char[][] board,
                          Set<Integer> cols, Set<Integer> diag1,
                          Set<Integer> diag2,
                          List<List<String>> result) {
        if (row == n) {
            result.add(constructBoard(board));
            return;
        }

        for (int col = 0; col < n; col++) {
            if (cols.contains(col) ||
                diag1.contains(row - col) ||
                diag2.contains(row + col)) {
                continue;
            }

            board[row][col] = 'Q';
            cols.add(col);
            diag1.add(row - col);
            diag2.add(row + col);

            backtrack(row + 1, n, board, cols, diag1, diag2, result);

            board[row][col] = '.';
            cols.remove(col);
            diag1.remove(row - col);
            diag2.remove(row + col);
        }
    }

    private List<String> constructBoard(char[][] board) {
        List<String> result = new ArrayList<>();
        for (char[] row : board) {
            result.add(new String(row));
        }
        return result;
    }
}
```

---

## Additional Practice Problems

### 3. LC 52: N-Queens II
**Difficulty:** Hard

**Why It's Good Practice:**
- Count solutions instead of generating them
- Same algorithm but simpler (no board construction)
- Good for understanding optimization
- Practice with counter vs list collection

**Approach:**
- Same as N-Queens but increment counter instead of building board
- Slightly more efficient (no string construction)

**Code:**
```python
def totalNQueens(n):
    count = [0]

    cols = set()
    diag1 = set()
    diag2 = set()

    def backtrack(row):
        if row == n:
            count[0] += 1
            return

        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue

            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)

            backtrack(row + 1)

            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)

    backtrack(0)
    return count[0]
```

---

### 4. LC 36: Valid Sudoku
**Difficulty:** Medium

**Why It's Good Practice:**
- Validation without solving
- Understanding Sudoku constraints
- Foundation for Sudoku Solver
- Practice with multiple constraint checking

**Approach:**
- Check each row, column, and 3×3 box
- Use sets to detect duplicates
- Don't need backtracking, just validation

**Code:**
```python
def isValidSudoku(board):
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]

    for r in range(9):
        for c in range(9):
            if board[r][c] == '.':
                continue

            num = board[r][c]
            box_idx = (r // 3) * 3 + c // 3

            if (num in rows[r] or
                num in cols[c] or
                num in boxes[box_idx]):
                return False

            rows[r].add(num)
            cols[c].add(num)
            boxes[box_idx].add(num)

    return True
```

---

### 5. LC 1601: Maximum Number of Achievable Transfer Requests
**Difficulty:** Hard

**Why It's Good Practice:**
- Constraint satisfaction with balance requirements
- Enumerate all possibilities with backtracking
- Check constraints after exploring
- Real-world application (employee transfers)

**Approach:**
- Try including or excluding each request
- Check if all buildings have balanced transfers
- Track maximum valid configuration

**Code:**
```python
def maximumRequests(n, requests):
    max_requests = [0]

    def is_valid(balance):
        return all(b == 0 for b in balance)

    def backtrack(idx, balance, count):
        if idx == len(requests):
            if is_valid(balance):
                max_requests[0] = max(max_requests[0], count)
            return

        # Option 1: Skip current request
        backtrack(idx + 1, balance, count)

        # Option 2: Include current request
        from_building, to_building = requests[idx]
        balance[from_building] -= 1
        balance[to_building] += 1

        backtrack(idx + 1, balance, count + 1)

        # Backtrack
        balance[from_building] += 1
        balance[to_building] -= 1

    backtrack(0, [0] * n, 0)
    return max_requests[0]
```

---

## Pruning Techniques

### 1. Constraint Checking Before Recursion
```python
def backtrack(row):
    for col in range(n):
        # Check all constraints before placing
        if is_valid(row, col):
            place_queen(row, col)
            backtrack(row + 1)
            remove_queen(row, col)
```

### 2. Early Termination
```python
def backtrack(row):
    # Found solution, can stop (if only one needed)
    if row == n:
        return True  # Stop searching

    for col in range(n):
        if try_placement(row, col):
            if backtrack(row + 1):
                return True  # Propagate stop signal
```

### 3. Constraint Propagation
```python
# Track what's still possible after each placement
def backtrack(row, available):
    if row == n:
        count_solution()
        return

    for col in available[row]:
        # Only try columns that aren't eliminated
        place(row, col)
        backtrack(row + 1, update_available(available, row, col))
        unplace(row, col)
```

### 4. Heuristic Ordering (Most Constrained First)
```python
def backtrack():
    # Find cell with fewest possibilities
    cell = find_most_constrained_cell()
    if not cell:
        return True  # All cells filled

    row, col = cell
    for value in get_possible_values(row, col):
        if try_value(row, col, value):
            if backtrack():
                return True
```

## Common Pitfalls

1. **Forgetting to Restore State:**
   ```python
   # WRONG: Don't restore constraints
   cols.add(col)
   backtrack(row + 1)
   # Missing: cols.remove(col)

   # CORRECT: Always restore
   cols.add(col)
   backtrack(row + 1)
   cols.remove(col)
   ```

2. **Wrong Diagonal Formula:**
   ```python
   # WRONG: Using just row or col
   diag1.add(row)

   # CORRECT: row - col for one diagonal
   diag1.add(row - col)
   # CORRECT: row + col for other diagonal
   diag2.add(row + col)
   ```

3. **Not Checking All Constraints:**
   ```python
   # WRONG: Check only one constraint
   if col not in cols:
       place_queen()

   # CORRECT: Check all three
   if (col not in cols and
       row - col not in diag1 and
       row + col not in diag2):
       place_queen()
   ```

4. **Inefficient Constraint Checking:**
   ```python
   # WRONG: O(n) check for each placement
   for prev_col in previous_cols:
       if conflicts(col, prev_col):
           return False

   # CORRECT: O(1) check with sets
   if col in cols:
       return False
   ```

5. **Sudoku Box Index Calculation:**
   ```python
   # WRONG: Incorrect box index
   box_idx = row * 3 + col

   # CORRECT: Box index for 3×3 in 9×9
   box_idx = (row // 3) * 3 + (col // 3)
   ```

## Tips and Tricks

1. **N-Queens Constraint Template:**
   ```python
   cols = set()       # Occupied columns
   diag1 = set()      # Diagonals: row - col
   diag2 = set()      # Diagonals: row + col

   def is_safe(row, col):
       return (col not in cols and
               row - col not in diag1 and
               row + col not in diag2)
   ```

2. **Sudoku Box Index:**
   ```python
   # For 9×9 Sudoku with 3×3 boxes
   box_row = (row // 3) * 3
   box_col = (col // 3) * 3
   box_idx = (row // 3) * 3 + (col // 3)

   # General formula for size s with b×b boxes
   box_idx = (row // b) * (s // b) + (col // b)
   ```

3. **Optimization Techniques:**
   - Use sets for O(1) constraint checking
   - Process rows sequentially (one queen per row)
   - Pre-compute available positions
   - Try most constrained cells first

4. **Solution Counting vs Generation:**
   ```python
   # Count only
   def backtrack():
       if solved:
           count[0] += 1
           return

   # Generate solutions
   def backtrack():
       if solved:
           result.append(copy_board())
           return
   ```

5. **Early Stopping for Single Solution:**
   ```python
   def backtrack():
       if solved:
           return True  # Stop after first

       for choice in choices:
           if try_choice(choice):
               if backtrack():
                   return True  # Propagate stop
       return False
   ```

## Complexity Analysis Summary

| Problem | Time Complexity | Space Complexity | Key Factor |
|---------|----------------|------------------|------------|
| N-Queens | O(N!) | O(N) | N queens placement |
| N-Queens II (count) | O(N!) | O(N) | Same but no board |
| Sudoku Solver | O(9^K) | O(K) | K = empty cells |
| Graph Coloring | O(K^N) | O(N) | N vertices, K colors |

**Key Insights:**
- **N! for N-Queens:** Try N positions for first queen, N-1 for second, etc.
- **Heavy pruning:** Actual runtime much better than worst case
- **Constraint checking:** O(1) with sets vs O(N) with arrays
- **Early termination:** Stops after finding solution

## N-Queens Solution Count

```
Number of distinct solutions for n×n board:
n=1: 1 solution
n=2: 0 solutions (impossible)
n=3: 0 solutions (impossible)
n=4: 2 solutions
n=5: 10 solutions
n=6: 4 solutions
n=7: 40 solutions
n=8: 92 solutions (classic 8-queens)
n=9: 352 solutions
n=10: 724 solutions

Pattern: No formula known for arbitrary n
OEIS sequence: A000170
```

## Related Patterns
- Pattern 50: Word Search/Path Finding (grid exploration)
- Pattern 46: Subsets (include/exclude decisions)
- Graph Coloring (constraint satisfaction)
- CSP (Constraint Satisfaction Problems)

---

**Next Pattern:** [Pattern 52: Palindrome Partitioning](../Pattern-52-Palindrome-Partitioning/README.md)
