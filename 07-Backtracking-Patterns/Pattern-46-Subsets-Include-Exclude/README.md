# Pattern 46: Subsets (Include/Exclude)

## Overview
The Subsets pattern uses backtracking with an include/exclude decision at each step to generate all possible subsets (power set) of a collection. At each element, we make a binary choice: include it in the current subset or exclude it. This creates a decision tree where each path from root to leaf represents a unique subset. This pattern is fundamental for understanding backtracking and forms the basis for more complex combinatorial problems.

## Key Characteristics
- Binary decision at each step (include or exclude)
- Generates 2^n subsets for n elements
- Decision tree has depth of n (one level per element)
- Each path from root to leaf is a valid subset
- Time Complexity: O(n × 2^n) - generating and copying each subset
- Space Complexity: O(n) for recursion stack (excluding output)

## When to Use This Pattern
- Finding all possible subsets/combinations
- Power set generation
- Subset sum problems
- Letter combinations on phone keypad
- Combination problems with unique elements
- Problems requiring exploration of all possibilities

## Backtracking Template

```python
def backtrack_subsets(nums):
    """
    Template for subsets backtracking (include/exclude pattern)
    """
    result = []

    def backtrack(index, current):
        # Base case: reached end of array
        if index == len(nums):
            result.append(current[:])  # Add copy of current subset
            return

        # Decision 1: Exclude current element
        backtrack(index + 1, current)

        # Decision 2: Include current element
        current.append(nums[index])
        backtrack(index + 1, current)
        current.pop()  # Backtrack

    backtrack(0, [])
    return result
```

```java
class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, int index,
                          List<Integer> current,
                          List<List<Integer>> result) {
        // Base case
        if (index == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }

        // Exclude current element
        backtrack(nums, index + 1, current, result);

        // Include current element
        current.add(nums[index]);
        backtrack(nums, index + 1, current, result);
        current.remove(current.size() - 1);
    }
}
```

## Decision Tree Visualization

```
Input: [1, 2, 3]

Decision Tree (Include/Exclude):
                          []
                         /  \
                    Exclude  Include 1
                       []      [1]
                      /  \    /   \
                   Ex   In  Ex   In 2
                   []   [2] [1]  [1,2]
                  / \   / \ / \   / \
                 E  I  E I E I  E  I 3
                [] [3][2][2,3][1][1,3][1,2][1,2,3]

Level 0: Consider element 1
Level 1: Consider element 2
Level 2: Consider element 3
Level 3: Base case (collect subset)

All Subsets Generated (8 = 2^3):
[], [3], [2], [2,3], [1], [1,3], [1,2], [1,2,3]
```

## Alternative Iterative Approach

```python
def subsets_iterative(nums):
    """
    Iterative approach: Start with empty set,
    for each number, add it to all existing subsets
    """
    result = [[]]

    for num in nums:
        # Add current number to all existing subsets
        result += [subset + [num] for subset in result]

    return result
```

## Problems from Spreadsheet

### 1. LC 17: Letter Combinations of a Phone Number
**Difficulty:** Medium

**Problem:** Given a string containing digits 2-9, return all possible letter combinations that the number could represent (like on a phone keypad).

**Approach:**
- Each digit maps to 3-4 letters
- At each digit, we choose one of its letters
- Use backtracking to explore all combinations
- Similar to subsets but choosing from multiple options per position

**Time Complexity:** O(4^n × n) where n is length of digits (worst case: 7 or 9 which have 4 letters)
**Space Complexity:** O(n) for recursion stack

**Code:**
```python
def letterCombinations(digits):
    if not digits:
        return []

    phone = {
        '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
        '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
    }

    result = []

    def backtrack(index, current):
        # Base case: built complete combination
        if index == len(digits):
            result.append(''.join(current))
            return

        # Try each letter for current digit
        for letter in phone[digits[index]]:
            current.append(letter)
            backtrack(index + 1, current)
            current.pop()

    backtrack(0, [])
    return result
```

```java
class Solution {
    private static final String[] PHONE = {
        "",     // 0
        "",     // 1
        "abc",  // 2
        "def",  // 3
        "ghi",  // 4
        "jkl",  // 5
        "mno",  // 6
        "pqrs", // 7
        "tuv",  // 8
        "wxyz"  // 9
    };

    public List<String> letterCombinations(String digits) {
        List<String> result = new ArrayList<>();
        if (digits == null || digits.length() == 0) {
            return result;
        }
        backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }

    private void backtrack(String digits, int index,
                          StringBuilder current, List<String> result) {
        if (index == digits.length()) {
            result.add(current.toString());
            return;
        }

        String letters = PHONE[digits.charAt(index) - '0'];
        for (char letter : letters.toCharArray()) {
            current.append(letter);
            backtrack(digits, index + 1, current, result);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

---

### 2. LC 77: Combinations
**Difficulty:** Medium

**Problem:** Given two integers n and k, return all possible combinations of k numbers chosen from range [1, n].

**Approach:**
- Choose k numbers from 1 to n
- Use backtracking with index to avoid duplicates
- Only explore choices >= current index
- Prune when remaining elements insufficient

**Time Complexity:** O(C(n,k) × k) where C(n,k) is binomial coefficient
**Space Complexity:** O(k) for recursion depth

**Code:**
```python
def combine(n, k):
    result = []

    def backtrack(start, current):
        # Base case: found k numbers
        if len(current) == k:
            result.append(current[:])
            return

        # Pruning: if not enough numbers left, stop
        need = k - len(current)
        remain = n - start + 1
        if remain < need:
            return

        # Try each number from start to n
        for i in range(start, n + 1):
            current.append(i)
            backtrack(i + 1, current)
            current.pop()

    backtrack(1, [])
    return result
```

```java
class Solution {
    public List<List<Integer>> combine(int n, int k) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(n, k, 1, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int n, int k, int start,
                          List<Integer> current,
                          List<List<Integer>> result) {
        if (current.size() == k) {
            result.add(new ArrayList<>(current));
            return;
        }

        // Pruning optimization
        int need = k - current.size();
        int remain = n - start + 1;
        if (remain < need) return;

        for (int i = start; i <= n; i++) {
            current.add(i);
            backtrack(n, k, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

---

### 3. LC 78: Subsets
**Difficulty:** Medium

**Problem:** Given an integer array nums of unique values, return all possible subsets (the power set).

**Approach:**
- Classic include/exclude backtracking
- At each element: choose to include or exclude
- All 2^n paths lead to valid subsets
- Can also use iterative approach

**Time Complexity:** O(n × 2^n)
**Space Complexity:** O(n) for recursion

**Code:**
```python
def subsets(nums):
    result = []

    def backtrack(index, current):
        # Every state is a valid subset - add immediately
        result.append(current[:])

        # Try adding each remaining element
        for i in range(index, len(nums)):
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()

    backtrack(0, [])
    return result

# Alternative: Include/Exclude approach
def subsets_v2(nums):
    result = []

    def backtrack(index, current):
        if index == len(nums):
            result.append(current[:])
            return

        # Exclude nums[index]
        backtrack(index + 1, current)

        # Include nums[index]
        current.append(nums[index])
        backtrack(index + 1, current)
        current.pop()

    backtrack(0, [])
    return result
```

```java
class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, int index,
                          List<Integer> current,
                          List<List<Integer>> result) {
        // Every state is valid
        result.add(new ArrayList<>(current));

        for (int i = index; i < nums.length; i++) {
            current.add(nums[i]);
            backtrack(nums, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

---

### 4. LC 90: Subsets II
**Difficulty:** Medium

**Problem:** Given an integer array nums that may contain duplicates, return all possible subsets without duplicate subsets.

**Approach:**
- Sort array to group duplicates
- Skip duplicate elements at same recursion level
- Use set or sorting + skipping to avoid duplicates
- Key: `if i > index and nums[i] == nums[i-1]: continue`

**Time Complexity:** O(n × 2^n)
**Space Complexity:** O(n) for recursion

**Code:**
```python
def subsetsWithDup(nums):
    result = []
    nums.sort()  # Sort to group duplicates

    def backtrack(index, current):
        result.append(current[:])

        for i in range(index, len(nums)):
            # Skip duplicates: only process first occurrence at this level
            if i > index and nums[i] == nums[i - 1]:
                continue

            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()

    backtrack(0, [])
    return result
```

```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(nums);
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(int[] nums, int index,
                          List<Integer> current,
                          List<List<Integer>> result) {
        result.add(new ArrayList<>(current));

        for (int i = index; i < nums.length; i++) {
            // Skip duplicates at same recursion level
            if (i > index && nums[i] == nums[i - 1]) {
                continue;
            }

            current.add(nums[i]);
            backtrack(nums, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

---

## Additional Practice Problems

### 5. LC 320: Generalized Abbreviation
**Difficulty:** Medium

**Why It's Good Practice:**
- Each character has binary choice: abbreviate or keep
- Classic include/exclude backtracking pattern
- Need to track consecutive abbreviated characters
- Good for understanding state management in backtracking

**Approach:**
- At each position: abbreviate (count++) or keep (add letter)
- When keeping letter, flush any pending abbreviation count
- Generate all 2^n possible abbreviations

**Code:**
```python
def generateAbbreviations(word):
    result = []

    def backtrack(index, current, count):
        if index == len(word):
            result.append(current + (str(count) if count > 0 else ''))
            return

        # Option 1: Abbreviate current character
        backtrack(index + 1, current, count + 1)

        # Option 2: Keep current character
        prefix = (str(count) if count > 0 else '')
        backtrack(index + 1, current + prefix + word[index], 0)

    backtrack(0, '', 0)
    return result
```

---

### 6. LC 784: Letter Case Permutation
**Difficulty:** Medium

**Why It's Good Practice:**
- Binary choice for each letter: uppercase or lowercase
- Digits remain unchanged
- Simple include/exclude variation
- Good for understanding selective branching

**Approach:**
- For digits: only one path (no change)
- For letters: two paths (upper and lower)
- Use backtracking to explore all paths

**Code:**
```python
def letterCasePermutation(s):
    result = []

    def backtrack(index, current):
        if index == len(s):
            result.append(''.join(current))
            return

        char = s[index]

        if char.isdigit():
            # Only one choice for digits
            current.append(char)
            backtrack(index + 1, current)
            current.pop()
        else:
            # Two choices for letters
            # Choice 1: lowercase
            current.append(char.lower())
            backtrack(index + 1, current)
            current.pop()

            # Choice 2: uppercase
            current.append(char.upper())
            backtrack(index + 1, current)
            current.pop()

    backtrack(0, [])
    return result
```

---

### 7. LC 491: Non-decreasing Subsequences
**Difficulty:** Medium

**Why It's Good Practice:**
- Subset generation with constraints
- Need to maintain order (non-decreasing)
- Handle duplicates without sorting
- Combines multiple backtracking concepts

**Approach:**
- Generate subsets but only keep non-decreasing ones
- Use set to track used values at each level
- Don't sort input (would lose original order)

**Code:**
```python
def findSubsequences(nums):
    result = []

    def backtrack(index, current):
        if len(current) >= 2:
            result.append(current[:])

        used = set()  # Track used values at this level
        for i in range(index, len(nums)):
            # Skip if would break non-decreasing order
            if current and nums[i] < current[-1]:
                continue

            # Skip duplicates at this level
            if nums[i] in used:
                continue

            used.add(nums[i])
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()

    backtrack(0, [])
    return result
```

---

## Pruning Techniques

### 1. Early Termination
```python
def backtrack_with_pruning(nums, target):
    # Stop when solution found (if only one solution needed)
    if found_solution:
        return

    # Stop when current path can't lead to solution
    if current_sum > target:
        return
```

### 2. Remaining Elements Check
```python
def combine_optimized(n, k):
    def backtrack(start, current):
        # Prune: not enough elements remaining
        need = k - len(current)
        remain = n - start + 1
        if remain < need:
            return
        # Continue backtracking...
```

### 3. Duplicate Skipping
```python
def backtrack_no_duplicates(nums, index, current):
    for i in range(index, len(nums)):
        # Skip duplicates at same level
        if i > index and nums[i] == nums[i - 1]:
            continue
        # Process nums[i]...
```

### 4. Constraint-based Pruning
```python
def backtrack_with_constraint(current):
    # Check constraint before recursing
    if not satisfies_constraint(current):
        return
    # Continue backtracking...
```

## Common Pitfalls

1. **Forgetting to copy list:** `result.append(current)` instead of `result.append(current[:])`
   - Lists are passed by reference in Python
   - Must create a copy when storing

2. **Not backtracking:** Forgetting to remove added element
   ```python
   current.append(num)
   backtrack(...)
   current.pop()  # Don't forget this!
   ```

3. **Duplicate handling:** Not sorting array or not skipping duplicates properly
   - Must sort for duplicate detection
   - Use `i > start` not `i > 0` to skip duplicates

4. **Index management:** Using wrong start index in loop
   - For subsets: `range(index, len(nums))`
   - For permutations: `range(0, len(nums))`

5. **Base case placement:** Collecting result at wrong time
   - Some problems: collect at base case
   - Others: collect at every step

## Tips and Tricks

1. **Two Common Approaches:**
   ```python
   # Approach 1: Collect all states
   def backtrack(index, current):
       result.append(current[:])  # Add every state
       for i in range(index, len(nums)):
           # explore...

   # Approach 2: Collect only complete states
   def backtrack(index, current):
       if index == len(nums):
           result.append(current[:])  # Add only at end
           return
       # explore...
   ```

2. **Include/Exclude vs Loop:**
   ```python
   # Include/Exclude (binary tree)
   def backtrack(index):
       if index == n:
           collect()
           return
       backtrack(index + 1)           # exclude
       current.append(nums[index])
       backtrack(index + 1)           # include
       current.pop()

   # Loop approach (n-ary tree)
   def backtrack(index):
       collect()  # can collect here
       for i in range(index, n):
           current.append(nums[i])
           backtrack(i + 1)
           current.pop()
   ```

3. **Handling Duplicates:**
   - Always sort first
   - Skip at same level: `if i > start and nums[i] == nums[i-1]`
   - Or use set at each level (for unsorted)

4. **Template Selection:**
   - **Subsets:** All paths are valid
   - **Combinations:** Fixed length k
   - **Permutations:** All elements used, different orders

5. **Debug Strategy:**
   - Print current state and index
   - Visualize as tree
   - Check base cases first
   - Verify backtracking happens

## Complexity Analysis Summary

| Problem Type | Time Complexity | Space Complexity | Output Size |
|--------------|----------------|------------------|-------------|
| Subsets (n elements) | O(n × 2^n) | O(n) | 2^n |
| Combinations C(n,k) | O(k × C(n,k)) | O(k) | C(n,k) |
| Letter Combinations | O(4^n × n) | O(n) | 3^n to 4^n |
| Subsets with Duplicates | O(n × 2^n) | O(n) | ≤ 2^n |

**Key Factors:**
- **Time:** Number of recursive calls × work per call
- **Space:** Maximum recursion depth (excluding output)
- **Output:** Number of valid solutions generated

## Decision Tree Properties

```
Properties of Include/Exclude Tree:
1. Binary tree (2 choices per node)
2. Depth = n (number of elements)
3. Total nodes = 2^(n+1) - 1
4. Leaf nodes = 2^n (each is a subset)
5. Internal nodes = 2^n - 1

Example: n=3
         Root
        /    \
       /      \
    Exclude  Include (2 choices)
       |        |
      ...      ...

Levels: 0 to n
Total paths: 2^n
```

## Related Patterns
- Pattern 47: Permutations (different ordering vs different selection)
- Pattern 48: Combination Sum (with repetition allowed)
- Pattern 52: Palindrome Partitioning (subsets with constraints)
- Pattern 77: Combinations (fixed-size subsets)

---

**Next Pattern:** [Pattern 47: Permutations](../Pattern-47-Permutations/README.md)
