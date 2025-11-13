# Pattern 47: Permutations

## Overview
The Permutations pattern generates all possible orderings of a collection of elements. Unlike subsets which focus on which elements to include, permutations focus on the order in which elements appear. Each permutation contains all elements but in different arrangements. This pattern is essential for problems involving ordering, scheduling, and exploring all possible sequences.

## Key Characteristics
- All elements must be used exactly once (unless stated otherwise)
- Order matters (unlike combinations)
- Generates n! permutations for n unique elements
- Uses visited array or swap-based approach
- Time Complexity: O(n × n!) - generating and copying each permutation
- Space Complexity: O(n) for recursion stack and visited array

## When to Use This Pattern
- Finding all possible orderings/arrangements
- Scheduling problems with all items
- Next permutation calculations
- String permutations
- Problems requiring exhaustive ordering exploration
- When order matters and all elements must be used

## Backtracking Template

```python
def permute(nums):
    """
    Template for permutations using visited array
    """
    result = []
    visited = [False] * len(nums)

    def backtrack(current):
        # Base case: used all elements
        if len(current) == len(nums):
            result.append(current[:])
            return

        # Try each unused element
        for i in range(len(nums)):
            if visited[i]:
                continue

            # Choose
            visited[i] = True
            current.append(nums[i])

            # Explore
            backtrack(current)

            # Unchoose (backtrack)
            current.pop()
            visited[i] = False

    backtrack([])
    return result
```

```python
def permute_swap(nums):
    """
    Template for permutations using swap approach
    """
    result = []

    def backtrack(index):
        # Base case: reached end
        if index == len(nums):
            result.append(nums[:])
            return

        # Try each element from index to end
        for i in range(index, len(nums)):
            # Swap current with index
            nums[index], nums[i] = nums[i], nums[index]

            # Recurse with next index
            backtrack(index + 1)

            # Swap back (backtrack)
            nums[index], nums[i] = nums[i], nums[index]

    backtrack(0)
    return result
```

```java
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        boolean[] visited = new boolean[nums.length];
        backtrack(nums, new ArrayList<>(), visited, result);
        return result;
    }

    private void backtrack(int[] nums, List<Integer> current,
                          boolean[] visited,
                          List<List<Integer>> result) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (visited[i]) continue;

            visited[i] = true;
            current.add(nums[i]);

            backtrack(nums, current, visited, result);

            current.remove(current.size() - 1);
            visited[i] = false;
        }
    }
}
```

## Decision Tree Visualization

```
Input: [1, 2, 3]

Decision Tree (3 choices at each level):
                         []
         /               |               \
       [1]              [2]              [3]
      /   \            /   \            /   \
   [1,2] [1,3]      [2,1] [2,3]      [3,1] [3,2]
     |     |          |     |          |     |
  [1,2,3][1,3,2]  [2,1,3][2,3,1]  [3,1,2][3,2,1]

Level 0: Choose 1st element (3 choices)
Level 1: Choose 2nd element (2 choices)
Level 2: Choose 3rd element (1 choice)
Level 3: Base case (collect permutation)

All Permutations Generated (6 = 3!):
[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]

Branching factor at each level:
Level 0: n choices
Level 1: n-1 choices
Level 2: n-2 choices
...
Level n-1: 1 choice

Total permutations: n × (n-1) × ... × 1 = n!
```

## Swap-Based Visualization

```
Input: [1, 2, 3]

Swap approach keeps elements in array and swaps positions:

backtrack(0):
  i=0: swap(0,0) → [1,2,3] → backtrack(1)
       ├─ i=1: swap(1,1) → [1,2,3] → backtrack(2)
       │       └─ i=2: swap(2,2) → [1,2,3] ✓ collect
       └─ i=2: swap(1,2) → [1,3,2] → backtrack(2)
               └─ i=2: swap(2,2) → [1,3,2] ✓ collect

  i=1: swap(0,1) → [2,1,3] → backtrack(1)
       └─ ... similar pattern

  i=2: swap(0,2) → [3,2,1] → backtrack(1)
       └─ ... similar pattern
```

## Problems from Spreadsheet

### 1. LC 31: Next Permutation
**Difficulty:** Medium

**Problem:** Rearrange numbers into the lexicographically next greater permutation. If not possible, rearrange to lowest possible order (ascending).

**Approach:**
- Find longest non-increasing suffix from right
- Element before suffix is pivot
- Find smallest element in suffix larger than pivot
- Swap them, then reverse suffix
- Not classic backtracking but uses permutation concepts

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def nextPermutation(nums):
    """
    Find next lexicographically greater permutation
    """
    n = len(nums)

    # Step 1: Find pivot (first decreasing element from right)
    pivot = n - 2
    while pivot >= 0 and nums[pivot] >= nums[pivot + 1]:
        pivot -= 1

    if pivot >= 0:
        # Step 2: Find smallest element larger than pivot in suffix
        successor = n - 1
        while nums[successor] <= nums[pivot]:
            successor -= 1

        # Step 3: Swap pivot and successor
        nums[pivot], nums[successor] = nums[successor], nums[pivot]

    # Step 4: Reverse suffix (makes it ascending)
    left, right = pivot + 1, n - 1
    while left < right:
        nums[left], nums[right] = nums[right], nums[left]
        left += 1
        right -= 1
```

```java
class Solution {
    public void nextPermutation(int[] nums) {
        int n = nums.length;

        // Find pivot
        int pivot = n - 2;
        while (pivot >= 0 && nums[pivot] >= nums[pivot + 1]) {
            pivot--;
        }

        if (pivot >= 0) {
            // Find successor
            int successor = n - 1;
            while (nums[successor] <= nums[pivot]) {
                successor--;
            }
            // Swap
            swap(nums, pivot, successor);
        }

        // Reverse suffix
        reverse(nums, pivot + 1, n - 1);
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }

    private void reverse(int[] nums, int start, int end) {
        while (start < end) {
            swap(nums, start++, end--);
        }
    }
}
```

---

### 2. LC 46: Permutations
**Difficulty:** Medium

**Problem:** Given an array of distinct integers, return all possible permutations.

**Approach:**
- Classic permutation backtracking
- Use visited array to track used elements
- Or use swap-based approach
- Each complete path is a valid permutation

**Time Complexity:** O(n × n!)
**Space Complexity:** O(n)

**Code:**
```python
def permute(nums):
    result = []
    visited = [False] * len(nums)

    def backtrack(current):
        if len(current) == len(nums):
            result.append(current[:])
            return

        for i in range(len(nums)):
            if visited[i]:
                continue

            visited[i] = True
            current.append(nums[i])
            backtrack(current)
            current.pop()
            visited[i] = False

    backtrack([])
    return result

# Alternative: Swap-based approach
def permute_swap(nums):
    result = []

    def backtrack(index):
        if index == len(nums):
            result.append(nums[:])
            return

        for i in range(index, len(nums)):
            nums[index], nums[i] = nums[i], nums[index]
            backtrack(index + 1)
            nums[index], nums[i] = nums[i], nums[index]

    backtrack(0)
    return result
```

```java
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        boolean[] visited = new boolean[nums.length];
        backtrack(nums, new ArrayList<>(), visited, result);
        return result;
    }

    private void backtrack(int[] nums, List<Integer> current,
                          boolean[] visited,
                          List<List<Integer>> result) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (visited[i]) continue;

            visited[i] = true;
            current.add(nums[i]);
            backtrack(nums, current, visited, result);
            current.remove(current.size() - 1);
            visited[i] = false;
        }
    }
}
```

---

### 3. LC 60: Permutation Sequence
**Difficulty:** Hard

**Problem:** Given n and k, return the kth permutation sequence of numbers [1, 2, ..., n].

**Approach:**
- Mathematical approach: use factorial number system
- At each position, determine which digit based on k
- Remaining positions have (n-1)! permutations each
- Calculate digit index: k // (n-1)!
- More efficient than generating all permutations

**Time Complexity:** O(n²)
**Space Complexity:** O(n)

**Code:**
```python
def getPermutation(n, k):
    """
    Get kth permutation using factorial number system
    """
    import math

    # Build list of available numbers
    numbers = list(range(1, n + 1))
    result = []

    # Convert to 0-indexed
    k -= 1

    # Build permutation digit by digit
    for i in range(n):
        # Factorial of remaining positions
        factorial = math.factorial(n - 1 - i)

        # Index of digit to use
        index = k // factorial
        result.append(str(numbers[index]))

        # Remove used digit
        numbers.pop(index)

        # Update k for next iteration
        k %= factorial

    return ''.join(result)
```

```java
class Solution {
    public String getPermutation(int n, int k) {
        List<Integer> numbers = new ArrayList<>();
        int factorial = 1;

        // Build numbers list and calculate factorial
        for (int i = 1; i <= n; i++) {
            numbers.add(i);
            if (i < n) factorial *= i;
        }

        StringBuilder result = new StringBuilder();
        k--; // Convert to 0-indexed

        for (int i = 0; i < n; i++) {
            int index = k / factorial;
            result.append(numbers.get(index));
            numbers.remove(index);

            if (i < n - 1) {
                k %= factorial;
                factorial /= (n - 1 - i);
            }
        }

        return result.toString();
    }
}
```

---

## Additional Practice Problems

### 4. LC 47: Permutations II
**Difficulty:** Medium

**Why It's Good Practice:**
- Permutations with duplicate elements
- Need to skip duplicate permutations
- Sort + skip duplicates at same level
- Important variation of basic permutation

**Approach:**
- Sort array to group duplicates
- Skip if current element equals previous AND previous not used
- Ensures duplicates used in order

**Code:**
```python
def permuteUnique(nums):
    result = []
    nums.sort()  # Sort to group duplicates
    visited = [False] * len(nums)

    def backtrack(current):
        if len(current) == len(nums):
            result.append(current[:])
            return

        for i in range(len(nums)):
            if visited[i]:
                continue

            # Skip duplicates: if current equals previous and previous not used
            if i > 0 and nums[i] == nums[i-1] and not visited[i-1]:
                continue

            visited[i] = True
            current.append(nums[i])
            backtrack(current)
            current.pop()
            visited[i] = False

    backtrack([])
    return result
```

---

### 5. LC 267: Palindrome Permutation II
**Difficulty:** Medium

**Why It's Good Practice:**
- Constraint-based permutations
- Check if string can form palindrome
- Generate only valid palindromic permutations
- Combines permutation with palindrome logic

**Approach:**
- Count character frequencies
- At most one odd frequency for palindrome
- Build half of palindrome, mirror it
- Handle middle character separately

**Code:**
```python
def generatePalindromes(s):
    from collections import Counter

    # Count frequencies
    counter = Counter(s)
    odd_chars = [ch for ch, count in counter.items() if count % 2 == 1]

    # Can't form palindrome if more than one odd count
    if len(odd_chars) > 1:
        return []

    # Build half of palindrome
    half = []
    middle = odd_chars[0] if odd_chars else ''

    for ch, count in counter.items():
        half.extend([ch] * (count // 2))

    # Generate permutations of half
    result = []
    visited = [False] * len(half)
    half.sort()

    def backtrack(current):
        if len(current) == len(half):
            # Build full palindrome
            palindrome = ''.join(current) + middle + ''.join(current[::-1])
            result.append(palindrome)
            return

        for i in range(len(half)):
            if visited[i]:
                continue
            if i > 0 and half[i] == half[i-1] and not visited[i-1]:
                continue

            visited[i] = True
            current.append(half[i])
            backtrack(current)
            current.pop()
            visited[i] = False

    backtrack([])
    return result
```

---

### 6. LC 996: Number of Squareful Arrays
**Difficulty:** Hard

**Why It's Good Practice:**
- Permutations with adjacent element constraints
- Need perfect square sum between adjacent elements
- Advanced pruning techniques
- Combines permutations with validation

**Approach:**
- Generate permutations with constraint checking
- Check if adjacent elements sum to perfect square
- Use backtracking with early pruning
- Handle duplicates like Permutations II

**Code:**
```python
def numSquarefulPerms(nums):
    import math

    def is_square(n):
        root = int(math.sqrt(n))
        return root * root == n

    nums.sort()
    visited = [False] * len(nums)
    count = [0]

    def backtrack(current):
        if len(current) == len(nums):
            count[0] += 1
            return

        for i in range(len(nums)):
            if visited[i]:
                continue

            # Skip duplicates
            if i > 0 and nums[i] == nums[i-1] and not visited[i-1]:
                continue

            # Check constraint with previous element
            if current and not is_square(current[-1] + nums[i]):
                continue

            visited[i] = True
            current.append(nums[i])
            backtrack(current)
            current.pop()
            visited[i] = False

    backtrack([])
    return count[0]
```

---

## Pruning Techniques

### 1. Duplicate Skipping
```python
# For permutations with duplicates
def backtrack(current):
    for i in range(len(nums)):
        if visited[i]:
            continue

        # Skip if duplicate and previous not used
        if i > 0 and nums[i] == nums[i-1] and not visited[i-1]:
            continue

        # Continue backtracking...
```

### 2. Constraint Pruning
```python
# Only explore valid next states
def backtrack(current):
    for i in range(len(nums)):
        if not satisfies_constraint(current, nums[i]):
            continue  # Skip invalid branches

        # Continue backtracking...
```

### 3. Early Result Collection
```python
# For finding first valid permutation
def backtrack(current):
    if len(current) == n:
        result.append(current[:])
        return True  # Stop after finding solution

    for i in range(len(nums)):
        # ...
        if backtrack(current):
            return True  # Propagate stop signal
```

### 4. Swap-Based Optimization
```python
# Avoids extra space for visited array
def backtrack(index):
    if index == len(nums):
        result.append(nums[:])
        return

    # Only swap with elements at or after index
    for i in range(index, len(nums)):
        nums[index], nums[i] = nums[i], nums[index]
        backtrack(index + 1)
        nums[index], nums[i] = nums[i], nums[index]
```

## Common Pitfalls

1. **Duplicate handling in Permutations II:**
   ```python
   # WRONG: Skip when current equals previous
   if i > 0 and nums[i] == nums[i-1]:
       continue

   # CORRECT: Skip when current equals previous AND previous not used
   if i > 0 and nums[i] == nums[i-1] and not visited[i-1]:
       continue
   ```

2. **Forgetting to sort for duplicates:**
   - Must sort array before backtracking
   - Sorting groups duplicates together

3. **Visited array confusion:**
   - Set to True before recursion
   - Set back to False after recursion (backtracking)

4. **Swap-based pitfalls:**
   - Must swap back after recursion
   - Can't detect duplicates easily with swap approach

5. **Base case timing:**
   - Collect result only when used all elements
   - Check `len(current) == len(nums)`

## Tips and Tricks

1. **Choose Between Approaches:**
   ```python
   # Visited Array: Better for duplicates
   visited = [False] * n
   # Try each element if not visited

   # Swap-Based: Space efficient, simpler code
   # But harder to handle duplicates
   ```

2. **Duplicate Detection:**
   ```python
   # Always sort first
   nums.sort()

   # Skip condition
   if i > 0 and nums[i] == nums[i-1] and not visited[i-1]:
       continue
   ```

3. **State Management:**
   ```python
   # Option 1: Append/pop
   current.append(x)
   backtrack(current)
   current.pop()

   # Option 2: Pass new list (less efficient)
   backtrack(current + [x])
   ```

4. **Optimization for Single Result:**
   ```python
   # Return boolean to stop early
   def backtrack():
       if found:
           return True
       # ... explore
       if backtrack():
           return True
   ```

5. **Pattern Recognition:**
   - **Permutations:** All elements used, different orders
   - **Combinations:** Subset of elements, order doesn't matter
   - **Subsets:** All possible subsets, order doesn't matter

## Complexity Analysis Summary

| Problem Type | Time Complexity | Space Complexity | Output Size |
|--------------|----------------|------------------|-------------|
| Permutations (n elements) | O(n × n!) | O(n) | n! |
| Permutations with duplicates | O(n × n!) | O(n) | ≤ n! |
| Next Permutation | O(n) | O(1) | 1 |
| Kth Permutation | O(n²) | O(n) | 1 |

**Key Insights:**
- **n! growth:** Extremely fast growth (10! = 3.6M, 11! = 40M)
- **Practical limit:** Usually n ≤ 10 for exhaustive generation
- **Space optimization:** Swap-based saves visited array space
- **Time per permutation:** O(n) to copy result

## Permutation Properties

```
Mathematical Properties:
1. Total permutations of n distinct elements: n!
2. Permutations with repetition: n! / (n₁! × n₂! × ... × nₖ!)
   where nᵢ is count of element i

3. Choosing k from n (ordered): P(n,k) = n! / (n-k)!

4. Lexicographic order: Alphabetical/numerical ordering
   Example: [1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]

5. Cycle detection: Applying permutation repeatedly
   returns to original after some cycles
```

## Comparison: Permutations vs Combinations vs Subsets

```
Given: [1, 2, 3]

Permutations (order matters, use all):
[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]
Count: 3! = 6

Combinations of size 2 (order doesn't matter):
[1,2], [1,3], [2,3]
Count: C(3,2) = 3

Subsets (all sizes, order doesn't matter):
[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]
Count: 2³ = 8
```

## Related Patterns
- Pattern 46: Subsets (different selection vs different ordering)
- Pattern 48: Combination Sum (combination with specific sum)
- Pattern 52: Palindrome Partitioning (constrained permutations)
- Pattern 77: Combinations (unordered selection)

---

**Next Pattern:** [Pattern 48: Combination Sum](../Pattern-48-Combination-Sum/README.md)
