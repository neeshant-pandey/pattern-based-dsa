# Pattern 50: Word Search / Path Finding

## Overview
The Word Search/Path Finding pattern uses backtracking to explore paths in a 2D grid (matrix or board). Starting from potential starting positions, we recursively explore all four directions (up, down, left, right) while marking visited cells to avoid cycles. This pattern is essential for grid-based search problems, word games, and pathfinding challenges where we need to explore all possible paths with constraints.

## Key Characteristics
- Explore 2D grid in four directions
- Mark cells as visited during exploration
- Backtrack by unmarking cells after exploration
- DFS-based path exploration
- Time Complexity: O(m × n × 4^L) where L is path length
- Space Complexity: O(L) for recursion depth

## When to Use This Pattern
- Finding if word exists in grid
- Path finding in maze/grid
- Word search puzzles (Boggle-style)
- Robot movement problems
- Finding all paths from source to destination
- Grid exploration with obstacles

## Backtracking Template

```python
def word_search_template(board, word):
    """
    Template for word search / path finding in grid
    """
    if not board or not board[0]:
        return False

    m, n = len(board), len(board[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]  # right, down, left, up

    def backtrack(row, col, index):
        # Base case: found complete word
        if index == len(word):
            return True

        # Boundary checks
        if (row < 0 or row >= m or col < 0 or col >= n or
            board[row][col] != word[index] or
            board[row][col] == '#'):  # Already visited
            return False

        # Mark as visited
        temp = board[row][col]
        board[row][col] = '#'

        # Explore all four directions
        for dr, dc in directions:
            if backtrack(row + dr, col + dc, index + 1):
                return True

        # Backtrack: unmark
        board[row][col] = temp
        return False

    # Try starting from each cell
    for i in range(m):
        for j in range(n):
            if board[i][j] == word[0]:
                if backtrack(i, j, 0):
                    return True

    return False
```

```java
class Solution {
    private static final int[][] DIRECTIONS = {{0,1}, {1,0}, {0,-1}, {-1,0}};

    public boolean exist(char[][] board, String word) {
        if (board == null || board.length == 0) return false;

        int m = board.length;
        int n = board[0].length;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == word.charAt(0)) {
                    if (backtrack(board, word, i, j, 0)) {
                        return true;
                    }
                }
            }
        }

        return false;
    }

    private boolean backtrack(char[][] board, String word,
                             int row, int col, int index) {
        if (index == word.length()) {
            return true;
        }

        if (row < 0 || row >= board.length ||
            col < 0 || col >= board[0].length ||
            board[row][col] != word.charAt(index)) {
            return false;
        }

        char temp = board[row][col];
        board[row][col] = '#';

        for (int[] dir : DIRECTIONS) {
            if (backtrack(board, word, row + dir[0], col + dir[1], index + 1)) {
                board[row][col] = temp;
                return true;
            }
        }

        board[row][col] = temp;
        return false;
    }
}
```

## Decision Tree Visualization

```
Board:     Word: "SEE"
A B C E
S F C S
A D E E

Finding "SEE":

Start from S at (1,0):
                    S(1,0) index=0
                   / | | \
              (0,0)(2,0)(1,1)(1,-1)
               A    A    F    X
               X    X    X    X

Start from S at (1,3):
                    S(1,3) index=0
                   / | | \
              (0,3)(2,3)(1,2)(1,4)
               E    E    C    X
               ↓    ↓    X    X
          E(0,3)  E(2,3)
          idx=1   idx=1
            / \     / \
         ... ...  ... E(2,2) ✓
                      idx=2

Path: (1,3) → (2,3) → (2,2)
Grid positions: S → E → E

Visited marking during search:
Step 1: Mark S as visited (#)
Step 2: Mark E as visited (#)
Step 3: Mark E as visited (#)
Step 4: Found! Backtrack and unmark
```

## Path Visualization

```
Four Directions Exploration:

Current cell: (r, c)

         (r-1, c)      ↑ up
              |
(r, c-1) ← (r, c) → (r, c+1)
              |
         (r+1, c)      ↓ down

Direction array:
[(0, 1), (1, 0), (0, -1), (-1, 0)]
 right   down    left      up

Visited tracking:
Before: board[r][c] = 'A'
During: board[r][c] = '#'  (mark visited)
After:  board[r][c] = 'A'  (restore)
```

## Problems from Spreadsheet

### 1. LC 79: Word Search
**Difficulty:** Medium

**Problem:** Given a 2D board and a word, find if the word exists in the grid. The word can be constructed from letters of sequentially adjacent cells (horizontally or vertically). Same cell cannot be used more than once.

**Approach:**
- Try starting from each cell matching first letter
- Use DFS backtracking to explore paths
- Mark visited cells during exploration
- Restore cells after exploration (backtrack)

**Time Complexity:** O(m × n × 4^L) where L is word length
**Space Complexity:** O(L) for recursion depth

**Code:**
```python
def exist(board, word):
    if not board or not board[0]:
        return False

    m, n = len(board), len(board[0])
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    def backtrack(row, col, index):
        # Found complete word
        if index == len(word):
            return True

        # Boundary and validity checks
        if (row < 0 or row >= m or col < 0 or col >= n or
            board[row][col] != word[index]):
            return False

        # Mark as visited
        temp = board[row][col]
        board[row][col] = '#'

        # Explore all four directions
        found = False
        for dr, dc in directions:
            if backtrack(row + dr, col + dc, index + 1):
                found = True
                break

        # Restore cell (backtrack)
        board[row][col] = temp
        return found

    # Try starting from each cell
    for i in range(m):
        for j in range(n):
            if board[i][j] == word[0]:
                if backtrack(i, j, 0):
                    return True

    return False
```

```java
class Solution {
    private static final int[][] DIRECTIONS = {{0,1}, {1,0}, {0,-1}, {-1,0}};

    public boolean exist(char[][] board, String word) {
        int m = board.length;
        int n = board[0].length;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == word.charAt(0)) {
                    if (backtrack(board, word, i, j, 0)) {
                        return true;
                    }
                }
            }
        }

        return false;
    }

    private boolean backtrack(char[][] board, String word,
                             int row, int col, int index) {
        if (index == word.length()) return true;

        if (row < 0 || row >= board.length ||
            col < 0 || col >= board[0].length ||
            board[row][col] != word.charAt(index)) {
            return false;
        }

        char temp = board[row][col];
        board[row][col] = '#';

        for (int[] dir : DIRECTIONS) {
            if (backtrack(board, word, row + dir[0], col + dir[1], index + 1)) {
                board[row][col] = temp;
                return true;
            }
        }

        board[row][col] = temp;
        return false;
    }
}
```

---

### 2. LC 212: Word Search II
**Difficulty:** Hard

**Problem:** Given a 2D board and a list of words, find all words in the board. Each word must be constructed from letters of sequentially adjacent cells.

**Approach:**
- Use Trie for efficient word lookup
- Build Trie from word list
- DFS from each cell with Trie traversal
- Remove found words from Trie to avoid duplicates
- More efficient than calling Word Search I for each word

**Time Complexity:** O(m × n × 4^L) where L is max word length
**Space Complexity:** O(total characters in all words) for Trie

**Code:**
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.word = None

class Solution:
    def findWords(self, board, words):
        # Build Trie
        root = TrieNode()
        for word in words:
            node = root
            for char in word:
                if char not in node.children:
                    node.children[char] = TrieNode()
                node = node.children[char]
            node.word = word

        m, n = len(board), len(board[0])
        result = []
        directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

        def backtrack(row, col, node):
            # Check boundaries
            if row < 0 or row >= m or col < 0 or col >= n:
                return

            char = board[row][col]
            if char == '#' or char not in node.children:
                return

            # Move to child node
            node = node.children[char]

            # Found a word
            if node.word:
                result.append(node.word)
                node.word = None  # Avoid duplicates

            # Mark as visited
            board[row][col] = '#'

            # Explore all directions
            for dr, dc in directions:
                backtrack(row + dr, col + dc, node)

            # Restore cell
            board[row][col] = char

        # Start DFS from each cell
        for i in range(m):
            for j in range(n):
                backtrack(i, j, root)

        return result
```

```java
class Solution {
    class TrieNode {
        Map<Character, TrieNode> children = new HashMap<>();
        String word = null;
    }

    private static final int[][] DIRECTIONS = {{0,1}, {1,0}, {0,-1}, {-1,0}};

    public List<String> findWords(char[][] board, String[] words) {
        // Build Trie
        TrieNode root = new TrieNode();
        for (String word : words) {
            TrieNode node = root;
            for (char c : word.toCharArray()) {
                node.children.putIfAbsent(c, new TrieNode());
                node = node.children.get(c);
            }
            node.word = word;
        }

        List<String> result = new ArrayList<>();
        for (int i = 0; i < board.length; i++) {
            for (int j = 0; j < board[0].length; j++) {
                backtrack(board, i, j, root, result);
            }
        }

        return result;
    }

    private void backtrack(char[][] board, int row, int col,
                          TrieNode node, List<String> result) {
        if (row < 0 || row >= board.length ||
            col < 0 || col >= board[0].length) return;

        char c = board[row][col];
        if (c == '#' || !node.children.containsKey(c)) return;

        node = node.children.get(c);
        if (node.word != null) {
            result.add(node.word);
            node.word = null;
        }

        board[row][col] = '#';
        for (int[] dir : DIRECTIONS) {
            backtrack(board, row + dir[0], col + dir[1], node, result);
        }
        board[row][col] = c;
    }
}
```

---

### 3. LC 2018: Check if Word Can Be Placed In Crossword
**Difficulty:** Medium

**Problem:** Given an m × n matrix and a word, return true if the word can be placed horizontally or vertically in the matrix.

**Approach:**
- Check each row (left-to-right and right-to-left)
- Check each column (top-to-bottom and bottom-to-top)
- Word must fit exactly between boundaries or blocked cells
- Can place word if empty or matching character

**Time Complexity:** O(m × n × L) where L is word length
**Space Complexity:** O(1)

**Code:**
```python
def placeWordInCrossword(board, word):
    m, n = len(board), len(board[0])
    word_len = len(word)

    def can_place(cells, word):
        """Check if word can be placed in sequence of cells"""
        if len(cells) != len(word):
            return False

        # Check forward
        forward = all(cell == ' ' or cell == word[i]
                     for i, cell in enumerate(cells))

        # Check backward
        backward = all(cell == ' ' or cell == word[-(i+1)]
                      for i, cell in enumerate(cells))

        return forward or backward

    def get_sequences(cells):
        """Get all valid sequences from a row/column"""
        sequences = []
        current = []

        for cell in cells:
            if cell == '#':
                if current:
                    sequences.append(current)
                    current = []
            else:
                current.append(cell)

        if current:
            sequences.append(current)

        return sequences

    # Check all rows
    for row in board:
        for seq in get_sequences(row):
            if can_place(seq, word):
                return True

    # Check all columns
    for col in range(n):
        column = [board[row][col] for row in range(m)]
        for seq in get_sequences(column):
            if can_place(seq, word):
                return True

    return False
```

```java
class Solution {
    public boolean placeWordInCrossword(char[][] board, String word) {
        int m = board.length, n = board[0].length;

        // Check rows
        for (int i = 0; i < m; i++) {
            if (checkLine(board[i], word)) return true;
        }

        // Check columns
        for (int j = 0; j < n; j++) {
            char[] col = new char[m];
            for (int i = 0; i < m; i++) {
                col[i] = board[i][j];
            }
            if (checkLine(col, word)) return true;
        }

        return false;
    }

    private boolean checkLine(char[] line, String word) {
        List<List<Character>> sequences = getSequences(line);

        for (List<Character> seq : sequences) {
            if (canPlace(seq, word)) return true;
        }

        return false;
    }

    private List<List<Character>> getSequences(char[] line) {
        List<List<Character>> result = new ArrayList<>();
        List<Character> current = new ArrayList<>();

        for (char c : line) {
            if (c == '#') {
                if (!current.isEmpty()) {
                    result.add(new ArrayList<>(current));
                    current.clear();
                }
            } else {
                current.add(c);
            }
        }

        if (!current.isEmpty()) {
            result.add(current);
        }

        return result;
    }

    private boolean canPlace(List<Character> cells, String word) {
        if (cells.size() != word.length()) return false;

        boolean forward = true, backward = true;

        for (int i = 0; i < cells.size(); i++) {
            char cell = cells.get(i);
            if (cell != ' ' && cell != word.charAt(i)) {
                forward = false;
            }
            if (cell != ' ' && cell != word.charAt(word.length() - 1 - i)) {
                backward = false;
            }
        }

        return forward || backward;
    }
}
```

---

## Additional Practice Problems

### 4. LC 980: Unique Paths III
**Difficulty:** Hard

**Why It's Good Practice:**
- Path finding with constraint: visit all empty cells
- Must visit every non-obstacle cell exactly once
- Classic backtracking with state tracking
- Good for understanding path counting

**Approach:**
- Count total empty cells to visit
- DFS from start, track visited count
- When reached end with all cells visited, increment count
- Backtrack by unmarking cells

**Code:**
```python
def uniquePathsIII(grid):
    m, n = len(grid), len(grid[0])
    start_r, start_c = 0, 0
    empty_count = 0

    # Find start and count empty cells
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:
                start_r, start_c = i, j
            if grid[i][j] != -1:
                empty_count += 1

    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    def backtrack(row, col, remaining):
        # Out of bounds or obstacle or visited
        if (row < 0 or row >= m or col < 0 or col >= n or
            grid[row][col] == -1):
            return 0

        # Reached end
        if grid[row][col] == 2:
            # Check if visited all cells
            return 1 if remaining == 1 else 0

        # Mark as visited
        temp = grid[row][col]
        grid[row][col] = -1

        paths = 0
        for dr, dc in directions:
            paths += backtrack(row + dr, col + dc, remaining - 1)

        # Restore (backtrack)
        grid[row][col] = temp
        return paths

    return backtrack(start_r, start_c, empty_count)
```

---

### 5. LC 1219: Path with Maximum Gold
**Difficulty:** Medium

**Why It's Good Practice:**
- Finding maximum value path
- Can't revisit cells in current path
- Explores all possible paths and returns maximum
- Good for optimization with backtracking

**Approach:**
- Try starting from each non-zero cell
- DFS to explore all paths
- Track maximum gold collected
- Backtrack to try different paths

**Code:**
```python
def getMaximumGold(grid):
    m, n = len(grid), len(grid[0])
    max_gold = 0
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]

    def backtrack(row, col):
        # Out of bounds or no gold
        if (row < 0 or row >= m or col < 0 or col >= n or
            grid[row][col] == 0):
            return 0

        # Collect gold from current cell
        gold = grid[row][col]
        grid[row][col] = 0  # Mark visited

        # Explore all directions and find max
        max_path = 0
        for dr, dc in directions:
            max_path = max(max_path,
                          backtrack(row + dr, col + dc))

        # Restore cell (backtrack)
        grid[row][col] = gold

        return gold + max_path

    # Try starting from each cell with gold
    for i in range(m):
        for j in range(n):
            if grid[i][j] > 0:
                max_gold = max(max_gold, backtrack(i, j))

    return max_gold
```

---

### 6. LC 489: Robot Room Cleaner
**Difficulty:** Hard

**Why It's Good Practice:**
- Grid exploration without knowing full grid
- Must track visited cells with coordinates
- Robot API adds complexity
- Real-world application of backtracking

**Approach:**
- Use backtracking to explore all reachable cells
- Track visited cells with set
- After exploring direction, robot must return to original position
- Use relative coordinates

**Code:**
```python
def cleanRoom(robot):
    """
    Robot API:
    - robot.move() -> bool (true if moved, false if obstacle)
    - robot.turnLeft() (turns 90 degrees)
    - robot.turnRight()
    - robot.clean()
    """
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]  # up, right, down, left
    visited = set()

    def go_back():
        """Make robot return to previous cell facing original direction"""
        robot.turnLeft()
        robot.turnLeft()
        robot.move()
        robot.turnLeft()
        robot.turnLeft()

    def backtrack(row, col, direction):
        # Clean current cell
        robot.clean()
        visited.add((row, col))

        # Try all four directions
        for i in range(4):
            new_dir = (direction + i) % 4
            new_row = row + directions[new_dir][0]
            new_col = col + directions[new_dir][1]

            if (new_row, new_col) not in visited and robot.move():
                backtrack(new_row, new_col, new_dir)
                go_back()

            # Turn robot to next direction
            robot.turnRight()

    backtrack(0, 0, 0)
```

---

## Pruning Techniques

### 1. Boundary Pruning
```python
def backtrack(row, col, index):
    # Prune: out of bounds
    if row < 0 or row >= m or col < 0 or col >= n:
        return False

    # Continue exploration...
```

### 2. Visited Cell Pruning
```python
def backtrack(row, col, index):
    # Prune: already visited in current path
    if board[row][col] == '#':
        return False

    # Mark visited
    temp = board[row][col]
    board[row][col] = '#'
    # Explore...
    board[row][col] = temp
```

### 3. Character Mismatch Pruning
```python
def backtrack(row, col, index):
    # Prune: character doesn't match
    if board[row][col] != word[index]:
        return False

    # Continue exploration...
```

### 4. Early Success Return
```python
def backtrack(row, col, index):
    if index == len(word):
        return True  # Found word, stop searching

    for dr, dc in directions:
        if backtrack(row + dr, col + dc, index + 1):
            return True  # Early return on success
```

### 5. Trie-based Pruning (Word Search II)
```python
def backtrack(row, col, node):
    char = board[row][col]

    # Prune: no words with this prefix
    if char not in node.children:
        return

    # Continue with Trie traversal...
```

## Common Pitfalls

1. **Forgetting to Restore Cell:**
   ```python
   # WRONG: Don't restore
   board[row][col] = '#'
   backtrack(...)
   # Missing: board[row][col] = temp

   # CORRECT: Always restore
   temp = board[row][col]
   board[row][col] = '#'
   backtrack(...)
   board[row][col] = temp
   ```

2. **Using Separate Visited Array:**
   ```python
   # Less efficient: extra space
   visited = [[False] * n for _ in range(m)]

   # More efficient: mark in-place
   temp = board[row][col]
   board[row][col] = '#'  # Mark visited
   ```

3. **Wrong Direction Array:**
   ```python
   # WRONG: Diagonal movements
   directions = [(1,1), (1,-1), (-1,1), (-1,-1)]

   # CORRECT: Four cardinal directions
   directions = [(0,1), (1,0), (0,-1), (-1,0)]
   ```

4. **Not Checking Base Case First:**
   ```python
   # WRONG: Check after recursive calls
   backtrack(...)
   if index == len(word):
       return True

   # CORRECT: Check immediately
   if index == len(word):
       return True
   backtrack(...)
   ```

5. **Modifying Board in Place for Multiple Searches:**
   - Be careful when calling search multiple times
   - Ensure board is restored between searches

## Tips and Tricks

1. **Standard DFS Template:**
   ```python
   def backtrack(row, col, state):
       # Base case
       if goal_reached(state):
           return True

       # Boundary checks
       if out_of_bounds(row, col) or invalid(row, col):
           return False

       # Mark visited
       mark_visited(row, col)

       # Explore neighbors
       for dr, dc in directions:
           if backtrack(row + dr, col + dc, new_state):
               return True

       # Backtrack
       unmark_visited(row, col)
       return False
   ```

2. **Optimization with Trie (Multiple Words):**
   - Build Trie from all words
   - Single DFS traversal finds all words
   - Much faster than separate searches

3. **Direction Array Management:**
   ```python
   # Clockwise from right
   directions = [(0,1), (1,0), (0,-1), (-1,0)]

   # Or use names for clarity
   RIGHT, DOWN, LEFT, UP = (0,1), (1,0), (0,-1), (-1,0)
   ```

4. **Performance Optimization:**
   - Start search only from cells matching first character
   - Use Trie for multiple word searches
   - Prune branches early with Trie

5. **Debug Strategy:**
   - Print grid state at each step
   - Visualize visited cells
   - Check restoration happens correctly
   - Verify direction array

## Complexity Analysis Summary

| Problem | Time Complexity | Space Complexity | Key Factor |
|---------|----------------|------------------|------------|
| Word Search | O(m×n×4^L) | O(L) | L = word length |
| Word Search II (naive) | O(m×n×4^L×W) | O(L) | W = word count |
| Word Search II (Trie) | O(m×n×4^L) | O(Σw_i) | Trie space |
| Unique Paths III | O(2^(m×n)) | O(m×n) | Worst case |
| Max Gold | O(m×n×4^k) | O(k) | k = path length |

**Key Insights:**
- **4^L factor:** Each cell explores 4 directions
- **Trie optimization:** Reduces W factor in Word Search II
- **Grid size:** Larger grids = more starting points
- **Path length:** Longer paths = deeper recursion

## Pattern Extensions

```
Common Variations:
1. Diagonal movement: 8 directions instead of 4
2. Weighted paths: find minimum/maximum cost path
3. Multiple words: use Trie for efficiency
4. Obstacles: some cells can't be visited
5. Keys and doors: conditional path access
6. Time limits: must reach goal within moves
7. Teleportation: special cells jump to other locations
```

## Related Patterns
- Pattern 51: N-Queens (2D constraint satisfaction)
- Pattern 46: Subsets (include/exclude decisions)
- Graph Traversal: DFS in implicit graph
- Trie Pattern: Word Search II optimization

---

**Next Pattern:** [Pattern 51: N-Queens/Constraint Satisfaction](../Pattern-51-N-Queens-Constraint-Satisfaction/README.md)
