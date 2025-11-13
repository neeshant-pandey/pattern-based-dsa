# Pattern 79: In-place Rotation

## Overview
The In-place Rotation pattern rotates matrices or arrays by manipulating elements without using extra space for a complete copy. For matrices, this typically involves transpose and reflection operations. For arrays, it uses reversal-based techniques. This pattern is fundamental for image rotation and array manipulation problems.

## Key Characteristics
- Rotates 90°, 180°, or 270° for matrices
- Rotates k positions for arrays
- Uses mathematical transformations (transpose + reflect)
- Or uses reversal technique for arrays
- Time Complexity: O(n²) for n×n matrix, O(n) for arrays
- Space Complexity: O(1) - truly in-place

## When to Use This Pattern
- Rotating matrix/image by 90° clockwise/counterclockwise
- Rotating array elements by k positions
- Transposing matrices
- Image manipulation problems
- In-place array rearrangement
- When extra space is not allowed

## Template Code

```python
def rotate_matrix_90_clockwise(matrix):
    """
    Rotate n×n matrix 90° clockwise in-place
    Method: Transpose + Reverse each row
    """
    n = len(matrix)

    # Step 1: Transpose (swap matrix[i][j] with matrix[j][i])
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    # Step 2: Reverse each row
    for i in range(n):
        matrix[i].reverse()

def rotate_array(nums, k):
    """
    Rotate array to the right by k steps
    Method: Reverse entire, reverse first k, reverse rest
    """
    n = len(nums)
    k %= n  # Handle k > n

    # Reverse entire array
    nums.reverse()
    # Reverse first k elements
    nums[:k] = reversed(nums[:k])
    # Reverse remaining elements
    nums[k:] = reversed(nums[k:])
```

```java
class Solution {
    public void rotate(int[][] matrix) {
        int n = matrix.length;

        // Transpose
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }

        // Reverse each row
        for (int i = 0; i < n; i++) {
            reverse(matrix[i]);
        }
    }

    private void reverse(int[] row) {
        int left = 0, right = row.length - 1;
        while (left < right) {
            int temp = row[left];
            row[left] = row[right];
            row[right] = temp;
            left++;
            right--;
        }
    }
}
```

## Visual Representation

```
90° Clockwise Rotation:
Original:          Transpose:         Reverse rows:
1 2 3              1 4 7              7 4 1
4 5 6     →        2 5 8       →      8 5 2
7 8 9              3 6 9              9 6 3

Array Rotation by 3:
Original: [1,2,3,4,5,6,7]

Step 1 - Reverse all:     [7,6,5,4,3,2,1]
Step 2 - Reverse first 3: [5,6,7,4,3,2,1]
Step 3 - Reverse rest:    [5,6,7,1,2,3,4]

90° Counterclockwise = Transpose + Reverse columns
Original:          Transpose:         Reverse columns:
1 2 3              1 4 7              3 6 9
4 5 6     →        2 5 8       →      2 5 8
7 8 9              3 6 9              1 4 7
```

## Problems from Spreadsheet

### 1. LC 48: Rotate Image
**Difficulty:** Medium

**Problem:** Rotate n×n matrix 90° clockwise in-place.

**Approach:**
- Method 1: Transpose then reverse each row
- Method 2: Rotate in layers/rings
- Method 3: Four-way swap
- Transpose + reverse is most intuitive

**Time Complexity:** O(n²)
**Space Complexity:** O(1)

**Code:**
```python
# Method 1: Transpose + Reverse (most intuitive)
def rotate(matrix):
    n = len(matrix)

    # Transpose
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    # Reverse each row
    for i in range(n):
        matrix[i].reverse()

# Method 2: Layer by layer rotation
def rotate(matrix):
    n = len(matrix)

    for layer in range(n // 2):
        first = layer
        last = n - 1 - layer

        for i in range(first, last):
            offset = i - first

            # Save top
            top = matrix[first][i]

            # left -> top
            matrix[first][i] = matrix[last - offset][first]

            # bottom -> left
            matrix[last - offset][first] = matrix[last][last - offset]

            # right -> bottom
            matrix[last][last - offset] = matrix[i][last]

            # top -> right
            matrix[i][last] = top

# Method 3: One-liner using zip
def rotate(matrix):
    matrix[:] = [list(row) for row in zip(*matrix[::-1])]
```

---

### 2. LC 189: Rotate Array
**Difficulty:** Medium

**Problem:** Rotate array to the right by k steps.

**Approach:**
- Method 1: Reversal technique (optimal)
- Method 2: Cyclic replacements
- Method 3: Using extra array (not in-place)
- Reversal is most elegant

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
# Method 1: Triple reverse (optimal)
def rotate(nums, k):
    n = len(nums)
    k %= n

    # Reverse entire array
    reverse(nums, 0, n - 1)
    # Reverse first k elements
    reverse(nums, 0, k - 1)
    # Reverse remaining elements
    reverse(nums, k, n - 1)

def reverse(nums, start, end):
    while start < end:
        nums[start], nums[end] = nums[end], nums[start]
        start += 1
        end -= 1

# Alternative: Using Python slicing
def rotate(nums, k):
    n = len(nums)
    k %= n
    nums[:] = nums[n-k:] + nums[:n-k]

# Method 2: Cyclic replacements
def rotate(nums, k):
    n = len(nums)
    k %= n
    count = 0
    start = 0

    while count < n:
        current = start
        prev = nums[start]

        while True:
            next_idx = (current + k) % n
            nums[next_idx], prev = prev, nums[next_idx]
            current = next_idx
            count += 1

            if current == start:
                break

        start += 1
```

---

### 3. LC 867: Transpose Matrix
**Difficulty:** Easy

**Problem:** Return the transpose of a matrix.

**Approach:**
- Create new matrix with swapped dimensions
- Copy elements with swapped indices
- If square matrix, can do in-place

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n) for non-square

**Code:**
```python
def transpose(matrix):
    m, n = len(matrix), len(matrix[0])

    # Create transposed matrix
    result = [[0] * m for _ in range(n)]

    for i in range(m):
        for j in range(n):
            result[j][i] = matrix[i][j]

    return result

# For square matrix (in-place)
def transpose_square(matrix):
    n = len(matrix)

    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    return matrix

# One-liner using zip
def transpose(matrix):
    return list(zip(*matrix))
```

---

## Additional Practice Problems

### 4. Rotate Matrix 180°
**Difficulty:** Easy

**Why It's Good Practice:**
- Understanding rotation variations
- Can be done as 90° twice or reverse rows + reverse columns

**Code:**
```python
def rotate_180(matrix):
    # Method 1: Reverse rows then reverse each row
    matrix.reverse()
    for row in matrix:
        row.reverse()

# Or simply
def rotate_180(matrix):
    matrix[:] = matrix[::-1]
    for i in range(len(matrix)):
        matrix[i] = matrix[i][::-1]
```

---

### 5. Rotate Matrix 90° Counterclockwise
**Difficulty:** Medium

**Why It's Good Practice:**
- Opposite of clockwise rotation
- Transpose + reverse columns (or reverse rows + transpose)

**Code:**
```python
def rotate_counterclockwise(matrix):
    n = len(matrix)

    # Transpose
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

    # Reverse columns (or reverse each column)
    for j in range(n):
        for i in range(n // 2):
            matrix[i][j], matrix[n - 1 - i][j] = matrix[n - 1 - i][j], matrix[i][j]

# Alternative: Reverse rows first, then transpose
def rotate_counterclockwise(matrix):
    matrix.reverse()

    n = len(matrix)
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
```

---

## Common Pitfalls

1. **Wrong transpose loop range:**
   ```python
   # Wrong: Will swap back
   for i in range(n):
       for j in range(n):
           matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

   # Correct: Only upper triangle
   for i in range(n):
       for j in range(i + 1, n):
           matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
   ```

2. **Not handling k > n in array rotation:**
   ```python
   # Must normalize k
   k = k % len(nums)
   ```

3. **Modifying during iteration:**
   ```python
   # Be careful with in-place modifications
   # Use correct indices
   ```

4. **Confusing clockwise vs counterclockwise:**
   - Clockwise: Transpose + Reverse rows
   - Counterclockwise: Transpose + Reverse columns

## Tips and Tricks

1. **Rotation transformations:**
   ```python
   # 90° CW:  Transpose + Reverse rows
   # 90° CCW: Transpose + Reverse columns
   # 180°:    Reverse rows + Reverse columns
   # 270° CW: Same as 90° CCW
   ```

2. **Array rotation pattern:**
   ```python
   # Rotate right by k:
   # 1. Reverse all
   # 2. Reverse first k
   # 3. Reverse last n-k
   ```

3. **In-place transpose trick:**
   ```python
   # Only iterate upper triangle
   for i in range(n):
       for j in range(i + 1, n):
           # Swap
   ```

4. **Python zip for transpose:**
   ```python
   # Elegant but creates new matrix
   transposed = list(zip(*matrix))
   ```

## Pattern Variations

### Matrix 90° Clockwise
```python
def rotate_90_cw(matrix):
    n = len(matrix)
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    for row in matrix:
        row.reverse()
```

### Array Rotation Right
```python
def rotate_array_right(nums, k):
    k %= len(nums)
    reverse(nums, 0, len(nums) - 1)
    reverse(nums, 0, k - 1)
    reverse(nums, k, len(nums) - 1)

def reverse(nums, start, end):
    while start < end:
        nums[start], nums[end] = nums[end], nums[start]
        start += 1
        end -= 1
```

### Transpose
```python
def transpose(matrix):
    m, n = len(matrix), len(matrix[0])
    return [[matrix[i][j] for i in range(m)] for j in range(n)]
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Matrix Rotate 90° | O(n²) | O(1) | In-place |
| Matrix Transpose | O(m×n) | O(m×n) | New matrix for non-square |
| Array Rotate | O(n) | O(1) | Three reversals |
| Layer Rotation | O(n²) | O(1) | More complex |

## Related Patterns
- Pattern 80: Spiral Traversal
- Pattern 81: Set Matrix Zeroes
- Pattern 1: Two Pointers (for reversing)
- Matrix manipulation patterns

---

**Next Pattern:** [Pattern 80: Spiral Traversal](../Pattern-80-Spiral-Traversal/README.md)
