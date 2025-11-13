# Pattern 52: Palindrome Partitioning

## Overview
The Palindrome Partitioning pattern uses backtracking to partition a string into substrings where each substring satisfies a specific property (typically being a palindrome). We explore all possible ways to split the string by trying every position as a potential split point, validating each substring, and recursively partitioning the remainder. This pattern combines substring manipulation, validation, and backtracking to explore all valid partitions.

## Key Characteristics
- Partition string into valid substrings
- Each substring must satisfy a constraint (palindrome)
- Explore all possible partition points
- Validate substring before recursing
- Time Complexity: O(n × 2^n) for generating partitions
- Space Complexity: O(n) for recursion depth

## When to Use This Pattern
- Palindrome partitioning problems
- String splitting with constraints
- Optimal partitioning (minimum cuts)
- Substring validation problems
- Word break with specific patterns
- String decomposition problems

## Backtracking Template

```python
def partition_palindrome(s):
    """
    Template for palindrome partitioning
    """
    result = []

    def is_palindrome(substr):
        return substr == substr[::-1]

    def backtrack(start, current):
        # Base case: reached end of string
        if start == len(s):
            result.append(current[:])
            return

        # Try all possible end positions
        for end in range(start + 1, len(s) + 1):
            substr = s[start:end]

            # Only recurse if substring is valid (palindrome)
            if is_palindrome(substr):
                current.append(substr)
                backtrack(end, current)
                current.pop()

    backtrack(0, [])
    return result
```

```java
class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> result = new ArrayList<>();
        backtrack(s, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(String s, int start,
                          List<String> current,
                          List<List<String>> result) {
        if (start == s.length()) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int end = start + 1; end <= s.length(); end++) {
            String substr = s.substring(start, end);

            if (isPalindrome(substr)) {
                current.add(substr);
                backtrack(s, end, current, result);
                current.remove(current.size() - 1);
            }
        }
    }

    private boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;
        while (left < right) {
            if (s.charAt(left++) != s.charAt(right--)) {
                return False;
            }
        }
        return true;
    }
}
```

## Decision Tree Visualization

```
Input: s = "aab"

Decision Tree (exploring all partition points):
                       ""
                       |
                    "aab"
            /          |          \
         "a"          "aa"        "aab"
       (yes)         (yes)        (no - not palindrome)
         |             |
       "ab"           "b"
      /    \         (yes)
    "a"   "ab"        |
   (yes)  (no)        ✓
     |             ["aa", "b"]
    "b"
   (yes)
     |
     ✓
  ["a", "a", "b"]

All valid partitions:
1. ["a", "a", "b"]
2. ["aa", "b"]

Partition points explanation:
- Start=0: Try end=1,2,3
  - s[0:1]="a" (palindrome) → recurse from index 1
    - Start=1: Try end=2,3
      - s[1:2]="a" (palindrome) → recurse from index 2
        - Start=2: Try end=3
          - s[2:3]="b" (palindrome) → reached end ✓
      - s[1:3]="ab" (not palindrome) → skip
  - s[0:2]="aa" (palindrome) → recurse from index 2
    - Start=2: Try end=3
      - s[2:3]="b" (palindrome) → reached end ✓
  - s[0:3]="aab" (not palindrome) → skip
```

## Partition Visualization

```
String: "aabba"

All possible partitions (only palindromic ones shown):

Index:  0 1 2 3 4
String: a a b b a
        |─────────|  "aabba" (not palindrome)
        |───|       "aa" (palindrome)
        |   |───|   "bb" (palindrome)
            |   |─| "a" (palindrome)
        | |         "a" (palindrome)

Valid partitioning paths:
1. ["a", "a", "b", "b", "a"]
2. ["aa", "b", "b", "a"]
3. ["a", "a", "bb", "a"]
4. ["aa", "bb", "a"]
5. ["a", "abba"]  ("abba" is palindrome)
6. ["aabba"] - skip, not palindrome

Partition decision at each position:
Position 0: Try substrings "a", "aa", "aab", "aabb", "aabba"
Position 1: Try substrings "a", "ab", "abb", "abba"
Position 2: Try substrings "b", "bb", "bba"
...
```

## Problems from Spreadsheet

### 1. LC 131: Palindrome Partitioning
**Difficulty:** Medium

**Problem:** Given a string s, partition s such that every substring of the partition is a palindrome. Return all possible palindrome partitioning of s.

**Approach:**
- Use backtracking to explore all partitions
- For each starting position, try all possible end positions
- Check if substring is palindrome before recursing
- Collect complete partitions when reaching end

**Time Complexity:** O(n × 2^n) - 2^n partitions, n to copy each
**Space Complexity:** O(n) for recursion depth

**Code:**
```python
def partition(s):
    result = []

    def is_palindrome(substr):
        return substr == substr[::-1]

    def backtrack(start, current):
        if start == len(s):
            result.append(current[:])
            return

        for end in range(start + 1, len(s) + 1):
            substr = s[start:end]
            if is_palindrome(substr):
                current.append(substr)
                backtrack(end, current)
                current.pop()

    backtrack(0, [])
    return result


# Optimized with DP palindrome check
def partition_optimized(s):
    n = len(s)
    result = []

    # Precompute palindrome table
    is_palin = [[False] * n for _ in range(n)]

    for i in range(n):
        is_palin[i][i] = True

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j]:
                if length == 2:
                    is_palin[i][j] = True
                else:
                    is_palin[i][j] = is_palin[i + 1][j - 1]

    def backtrack(start, current):
        if start == n:
            result.append(current[:])
            return

        for end in range(start, n):
            if is_palin[start][end]:
                current.append(s[start:end + 1])
                backtrack(end + 1, current)
                current.pop()

    backtrack(0, [])
    return result
```

```java
class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> result = new ArrayList<>();
        backtrack(s, 0, new ArrayList<>(), result);
        return result;
    }

    private void backtrack(String s, int start,
                          List<String> current,
                          List<List<String>> result) {
        if (start == s.length()) {
            result.add(new ArrayList<>(current));
            return;
        }

        for (int end = start + 1; end <= s.length(); end++) {
            String substr = s.substring(start, end);
            if (isPalindrome(substr)) {
                current.add(substr);
                backtrack(s, end, current, result);
                current.remove(current.size() - 1);
            }
        }
    }

    private boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;
        while (left < right) {
            if (s.charAt(left++) != s.charAt(right--)) {
                return false;
            }
        }
        return true;
    }
}
```

---

### 2. LC 132: Palindrome Partitioning II
**Difficulty:** Hard

**Problem:** Given a string s, partition s such that every substring is a palindrome. Return the minimum cuts needed for a palindrome partitioning.

**Approach:**
- Dynamic programming approach (not backtracking)
- dp[i] = minimum cuts needed for s[0:i+1]
- Use palindrome check table
- For each position, try all possible last partitions

**Time Complexity:** O(n²)
**Space Complexity:** O(n²)

**Code:**
```python
def minCut(s):
    n = len(s)

    # Build palindrome check table
    is_palin = [[False] * n for _ in range(n)]

    for i in range(n):
        is_palin[i][i] = True

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j]:
                if length == 2:
                    is_palin[i][j] = True
                else:
                    is_palin[i][j] = is_palin[i + 1][j - 1]

    # DP for minimum cuts
    dp = [float('inf')] * n

    for i in range(n):
        if is_palin[0][i]:
            dp[i] = 0  # Entire substring is palindrome
        else:
            for j in range(i):
                if is_palin[j + 1][i]:
                    dp[i] = min(dp[i], dp[j] + 1)

    return dp[n - 1]


# Alternative: Expand around center approach
def minCut_optimized(s):
    n = len(s)
    cuts = [i for i in range(-1, n)]

    for i in range(n):
        # Odd length palindromes (center at i)
        j = 0
        while i - j >= 0 and i + j < n and s[i - j] == s[i + j]:
            cuts[i + j + 1] = min(cuts[i + j + 1], cuts[i - j] + 1)
            j += 1

        # Even length palindromes (center between i and i+1)
        j = 0
        while i - j >= 0 and i + j + 1 < n and s[i - j] == s[i + j + 1]:
            cuts[i + j + 2] = min(cuts[i + j + 2], cuts[i - j] + 1)
            j += 1

    return cuts[n]
```

```java
class Solution {
    public int minCut(String s) {
        int n = s.length();
        boolean[][] isPalin = new boolean[n][n];

        // Build palindrome table
        for (int i = 0; i < n; i++) {
            isPalin[i][i] = true;
        }

        for (int len = 2; len <= n; len++) {
            for (int i = 0; i <= n - len; i++) {
                int j = i + len - 1;
                if (s.charAt(i) == s.charAt(j)) {
                    if (len == 2) {
                        isPalin[i][j] = true;
                    } else {
                        isPalin[i][j] = isPalin[i + 1][j - 1];
                    }
                }
            }
        }

        // DP for minimum cuts
        int[] dp = new int[n];
        for (int i = 0; i < n; i++) {
            if (isPalin[0][i]) {
                dp[i] = 0;
            } else {
                dp[i] = Integer.MAX_VALUE;
                for (int j = 0; j < i; j++) {
                    if (isPalin[j + 1][i]) {
                        dp[i] = Math.min(dp[i], dp[j] + 1);
                    }
                }
            }
        }

        return dp[n - 1];
    }
}
```

---

### 3. LC 1457: Pseudo-Palindromic Paths in a Binary Tree
**Difficulty:** Medium

**Problem:** Given a binary tree where node values are digits 1-9, return the number of pseudo-palindromic paths from root to leaf. A path is pseudo-palindromic if at least one permutation of the node values forms a palindrome.

**Approach:**
- DFS traversal tracking digit frequencies
- At leaf, check if at most one digit has odd frequency
- Use bit manipulation for space efficiency
- XOR to track odd/even counts

**Time Complexity:** O(n) where n is number of nodes
**Space Complexity:** O(h) where h is height

**Code:**
```python
def pseudoPalindromicPaths(root):
    """
    For palindrome: at most one character can have odd frequency
    """
    def dfs(node, freq_mask):
        if not node:
            return 0

        # Toggle bit for current digit
        freq_mask ^= (1 << node.val)

        # Leaf node: check if palindrome possible
        if not node.left and not node.right:
            # At most one bit set means at most one odd frequency
            if freq_mask & (freq_mask - 1) == 0:
                return 1
            return 0

        # Recurse on children
        left_count = dfs(node.left, freq_mask)
        right_count = dfs(node.right, freq_mask)

        return left_count + right_count

    return dfs(root, 0)


# Alternative with Counter
def pseudoPalindromicPaths_v2(root):
    from collections import Counter

    def dfs(node, counter):
        if not node:
            return 0

        counter[node.val] += 1

        if not node.left and not node.right:
            # Count odd frequencies
            odd_count = sum(1 for count in counter.values() if count % 2 == 1)
            result = 1 if odd_count <= 1 else 0
            counter[node.val] -= 1
            return result

        left = dfs(node.left, counter)
        right = dfs(node.right, counter)

        counter[node.val] -= 1
        return left + right

    return dfs(root, Counter())
```

```java
class Solution {
    public int pseudoPalindromicPaths(TreeNode root) {
        return dfs(root, 0);
    }

    private int dfs(TreeNode node, int freqMask) {
        if (node == null) return 0;

        // Toggle bit for current digit
        freqMask ^= (1 << node.val);

        // Leaf node
        if (node.left == null && node.right == null) {
            // Check if at most one bit is set
            if ((freqMask & (freqMask - 1)) == 0) {
                return 1;
            }
            return 0;
        }

        // Recurse
        int left = dfs(node.left, freqMask);
        int right = dfs(node.right, freqMask);

        return left + right;
    }
}
```

---

## Additional Practice Problems

### 4. LC 1278: Palindrome Partitioning III
**Difficulty:** Hard

**Why It's Good Practice:**
- Partition into exactly k palindromic substrings
- Minimize changes needed to make each substring palindrome
- Combines DP with string manipulation
- Advanced variation of basic partitioning

**Approach:**
- Precompute cost to make any substring palindrome
- Use DP: dp[i][k] = min cost to partition s[0:i] into k palindromes
- Transition: try all possible last partitions

**Code:**
```python
def palindromePartition(s, k):
    n = len(s)

    # cost[i][j] = changes needed to make s[i:j+1] palindrome
    cost = [[0] * n for _ in range(n)]

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            cost[i][j] = cost[i + 1][j - 1]
            if s[i] != s[j]:
                cost[i][j] += 1

    # dp[i][j] = min cost to partition s[0:i+1] into j palindromes
    dp = [[float('inf')] * (k + 1) for _ in range(n)]

    for i in range(n):
        dp[i][1] = cost[0][i]

        for groups in range(2, min(i + 2, k + 1)):
            for j in range(groups - 2, i):
                dp[i][groups] = min(dp[i][groups],
                                   dp[j][groups - 1] + cost[j + 1][i])

    return dp[n - 1][k]
```

---

### 5. LC 267: Palindrome Permutation II
**Difficulty:** Medium

**Why It's Good Practice:**
- Generate all palindromic permutations
- Checks if palindrome permutation possible
- Combines permutation and palindrome concepts
- Good for understanding character frequency

**Approach:**
- Check if palindrome permutation possible (at most one odd frequency)
- Generate permutations of half the string
- Mirror to create full palindrome

**Code:**
```python
def generatePalindromes(s):
    from collections import Counter

    counter = Counter(s)
    odd_chars = [ch for ch, count in counter.items() if count % 2 == 1]

    # Can't form palindrome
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
            palindrome = ''.join(current) + middle + ''.join(current[::-1])
            result.append(palindrome)
            return

        for i in range(len(half)):
            if visited[i]:
                continue
            if i > 0 and half[i] == half[i - 1] and not visited[i - 1]:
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

### 6. LC 1745: Palindrome Partitioning IV
**Difficulty:** Hard

**Why It's Good Practice:**
- Check if string can be partitioned into exactly 3 palindromes
- Fixed number of partitions
- Efficient solution without generating all partitions
- Good for understanding optimization

**Approach:**
- Precompute palindrome check table
- Try all ways to split into 3 parts
- Check if each part is palindrome

**Code:**
```python
def checkPartitioning(s):
    n = len(s)

    # Build palindrome table
    is_palin = [[False] * n for _ in range(n)]

    for i in range(n):
        is_palin[i][i] = True

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j]:
                if length == 2:
                    is_palin[i][j] = True
                else:
                    is_palin[i][j] = is_palin[i + 1][j - 1]

    # Try all ways to split into 3 parts
    for i in range(n - 2):
        for j in range(i + 1, n - 1):
            if (is_palin[0][i] and
                is_palin[i + 1][j] and
                is_palin[j + 1][n - 1]):
                return True

    return False
```

---

## Pruning Techniques

### 1. Palindrome Check Pruning
```python
def backtrack(start, current):
    for end in range(start + 1, len(s) + 1):
        substr = s[start:end]

        # Prune: only recurse if palindrome
        if not is_palindrome(substr):
            continue

        current.append(substr)
        backtrack(end, current)
        current.pop()
```

### 2. Early Termination for Counting
```python
# For minimum cuts problem
def backtrack(start, cuts):
    # Prune: already found better solution
    if cuts >= min_cuts[0]:
        return

    # Found complete partition
    if start == len(s):
        min_cuts[0] = min(min_cuts[0], cuts)
```

### 3. Precomputed Palindrome Table
```python
# O(n²) preprocessing for O(1) palindrome checks
is_palin = [[False] * n for _ in range(n)]

# Build table once
for i in range(n):
    is_palin[i][i] = True

for length in range(2, n + 1):
    for i in range(n - length + 1):
        j = i + length - 1
        if s[i] == s[j]:
            is_palin[i][j] = (length == 2 or is_palin[i + 1][j - 1])
```

### 4. Frequency-Based Pruning
```python
def can_form_palindrome(counter):
    # At most one character can have odd frequency
    odd_count = sum(1 for count in counter.values() if count % 2 == 1)
    return odd_count <= 1
```

## Common Pitfalls

1. **Inefficient Palindrome Check:**
   ```python
   # WRONG: O(n) check repeated many times
   def backtrack(start):
       for end in range(start, len(s)):
           if s[start:end+1] == s[start:end+1][::-1]:
               # ...

   # CORRECT: Precompute palindrome table O(n²)
   is_palin = build_palindrome_table(s)
   def backtrack(start):
       for end in range(start, len(s)):
           if is_palin[start][end]:
               # ...
   ```

2. **String Slicing in Loop:**
   ```python
   # Less efficient: creates many string objects
   for end in range(start + 1, len(s) + 1):
       substr = s[start:end]

   # More efficient: use indices
   for end in range(start, len(s)):
       if is_palin[start][end]:
           # work with indices
   ```

3. **Not Handling Empty String:**
   ```python
   # WRONG: Doesn't handle edge case
   if start >= len(s):
       return

   # CORRECT: Check equality
   if start == len(s):
       result.append(current[:])
       return
   ```

4. **Forgetting to Copy List:**
   ```python
   # WRONG: Appends reference
   result.append(current)

   # CORRECT: Appends copy
   result.append(current[:])
   # or
   result.append(list(current))
   ```

5. **DP State Definition:**
   ```python
   # For minimum cuts, don't forget:
   # dp[i] represents min cuts for s[0:i+1]
   # Not min cuts for s[i:]
   ```

## Tips and Tricks

1. **Standard Partitioning Template:**
   ```python
   def backtrack(start, current):
       if start == len(s):
           result.append(current[:])
           return

       for end in range(start + 1, len(s) + 1):
           substr = s[start:end]
           if is_valid(substr):
               current.append(substr)
               backtrack(end, current)
               current.pop()
   ```

2. **Palindrome Check Optimization:**
   ```python
   # Method 1: Reverse comparison
   def is_palindrome(s):
       return s == s[::-1]

   # Method 2: Two pointers
   def is_palindrome(s):
       left, right = 0, len(s) - 1
       while left < right:
           if s[left] != s[right]:
               return False
           left += 1
           right -= 1
       return True

   # Method 3: Precomputed DP table (best for multiple checks)
   ```

3. **Bit Manipulation for Frequency:**
   ```python
   # Use XOR to track odd/even frequencies
   freq_mask = 0
   for char in s:
       freq_mask ^= (1 << ord(char))

   # Check if at most one bit set (at most one odd frequency)
   is_palindrome_possible = (freq_mask & (freq_mask - 1)) == 0
   ```

4. **DP for Optimization Problems:**
   ```python
   # For minimum cuts: use DP instead of backtracking
   # dp[i] = minimum cuts for s[0:i+1]
   for i in range(n):
       if is_palin[0][i]:
           dp[i] = 0
       else:
           for j in range(i):
               if is_palin[j + 1][i]:
                   dp[i] = min(dp[i], dp[j] + 1)
   ```

5. **When to Use Each Approach:**
   - **Backtracking:** Generate all partitions
   - **DP:** Find minimum/maximum (optimization)
   - **Greedy:** Not applicable (no greedy choice property)

## Complexity Analysis Summary

| Problem | Time Complexity | Space Complexity | Approach |
|---------|----------------|------------------|----------|
| Partition I (all) | O(n × 2^n) | O(n) | Backtracking |
| Partition II (min cuts) | O(n²) | O(n²) | DP |
| Partition III | O(n² × k) | O(n²) | DP |
| Partition IV (3 parts) | O(n²) | O(n²) | Precompute + iterate |
| Tree paths | O(n) | O(h) | DFS |

**Key Insights:**
- **2^n partitions:** Each position can be partition point or not
- **DP optimization:** For counting/minimizing, DP is better
- **Preprocessing:** O(n²) table makes checks O(1)
- **Space trade-off:** Table vs repeated computation

## Palindrome Properties

```
Palindrome checking optimizations:

1. String comparison: O(n)
   "abc" == "cba"

2. Two pointers: O(n)
   Compare first with last, second with second-last, etc.

3. Expand around center: O(n²) for all
   For each center, expand outward

4. DP table: O(n²) preprocessing, O(1) query
   is_palin[i][j] = true if s[i:j+1] is palindrome

Palindrome permutation check:
- At most one character can have odd frequency
- Can use bit mask for space efficiency

Related concepts:
- Longest Palindromic Substring (expand around center)
- Manacher's Algorithm (O(n) for longest)
- Palindrome product (multiple checks)
```

## Pattern Comparison

```
Partitioning Patterns:

Palindrome Partitioning:
- Constraint: each part must be palindrome
- Goal: find all valid partitions
- Method: backtracking with validation

Word Break:
- Constraint: each part must be in dictionary
- Goal: check if partition exists
- Method: DP or backtracking

Subset Partitioning:
- Constraint: subsets have specific property (sum, size)
- Goal: partition into k subsets
- Method: backtracking with state

Minimum Cuts:
- Constraint: same as above
- Goal: minimize number of partitions
- Method: DP optimization
```

## Related Patterns
- Pattern 46: Subsets (exploring all possibilities)
- Pattern 48: Combination Sum (partitioning with constraints)
- String Pattern: Longest Palindromic Substring
- DP Pattern: Optimal partitioning problems

---

**Previous Pattern:** [Pattern 51: N-Queens/Constraint Satisfaction](../Pattern-51-N-Queens-Constraint-Satisfaction/README.md)

---

## Summary of Backtracking Patterns

This completes the 7 Backtracking patterns:
- **Pattern 46:** Subsets (Include/Exclude)
- **Pattern 47:** Permutations
- **Pattern 48:** Combination Sum
- **Pattern 49:** Parentheses Generation
- **Pattern 50:** Word Search/Path Finding
- **Pattern 51:** N-Queens/Constraint Satisfaction
- **Pattern 52:** Palindrome Partitioning

All patterns share the common backtracking structure: **Choose → Explore → Unchoose**, but each applies it to different problem domains with specific constraints and goals.
