# Pattern 36: Edit Distance

## Overview
Edit Distance (Levenshtein Distance) is a classic 2D DP pattern that measures the minimum number of operations needed to transform one string into another. The allowed operations are: insert, delete, and replace. This pattern is fundamental for spell checking, DNA sequence alignment, plagiarism detection, and diff algorithms.

## Key Characteristics
- **State Definition:** `dp[i][j]` = min operations to transform word1[0:i] to word2[0:j]
- **Three operations:** Insert, Delete, Replace
- **2D DP Table:** Rows = word1, Columns = word2
- **Character matching:** If chars match, no operation needed
- **Time Complexity:** O(m × n) where m, n are string lengths
- **Space Complexity:** O(m × n) or O(min(m,n)) with optimization

## When to Use This Pattern
- Finding minimum edit distance between strings
- String transformation with operations
- Spell checking and auto-correction
- DNA sequence alignment
- Computing string similarity
- Diff algorithms

## DP State Definition and Transitions

### Standard Edit Distance
```
State: dp[i][j] = min operations to transform word1[0:i] to word2[0:j]

Transition:
  If word1[i-1] == word2[j-1]:
    dp[i][j] = dp[i-1][j-1]  (no operation needed)
  Else:
    dp[i][j] = 1 + min(
      dp[i-1][j],      # Delete from word1
      dp[i][j-1],      # Insert into word1
      dp[i-1][j-1]     # Replace
    )

Base Case:
  dp[0][j] = j  (insert j characters)
  dp[i][0] = i  (delete i characters)

Result: dp[m][n]
```

### Operation Meanings
```
dp[i-1][j] + 1:   Delete word1[i-1]
dp[i][j-1] + 1:   Insert word2[j-1] into word1
dp[i-1][j-1] + 1: Replace word1[i-1] with word2[j-1]
```

## Template Code

### Top-Down (Memoization)

```python
def edit_distance_top_down(word1, word2):
    """
    Find minimum edit distance using memoization
    """
    m, n = len(word1), len(word2)
    memo = {}

    def dp(i, j):
        # Base cases
        if i == 0:
            return j  # Need j insertions
        if j == 0:
            return i  # Need i deletions

        # Check memo
        if (i, j) in memo:
            return memo[(i, j)]

        # If characters match, no operation needed
        if word1[i-1] == word2[j-1]:
            result = dp(i-1, j-1)
        else:
            # Try all three operations
            delete = dp(i-1, j) + 1
            insert = dp(i, j-1) + 1
            replace = dp(i-1, j-1) + 1
            result = min(delete, insert, replace)

        memo[(i, j)] = result
        return result

    return dp(m, n)
```

```java
class Solution {
    private int[][] memo;
    private String word1, word2;

    public int minDistance(String word1, String word2) {
        this.word1 = word1;
        this.word2 = word2;
        this.memo = new int[word1.length() + 1][word2.length() + 1];

        for (int[] row : memo) {
            Arrays.fill(row, -1);
        }

        return dp(word1.length(), word2.length());
    }

    private int dp(int i, int j) {
        if (i == 0) return j;
        if (j == 0) return i;

        if (memo[i][j] != -1) {
            return memo[i][j];
        }

        if (word1.charAt(i-1) == word2.charAt(j-1)) {
            memo[i][j] = dp(i-1, j-1);
        } else {
            int delete = dp(i-1, j) + 1;
            int insert = dp(i, j-1) + 1;
            int replace = dp(i-1, j-1) + 1;
            memo[i][j] = Math.min(delete, Math.min(insert, replace));
        }

        return memo[i][j];
    }
}
```

### Bottom-Up (Tabulation) - 2D

```python
def edit_distance_bottom_up(word1, word2):
    """
    Bottom-up DP for edit distance
    """
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases
    for i in range(m + 1):
        dp[i][0] = i  # Delete all characters
    for j in range(n + 1):
        dp[0][j] = j  # Insert all characters

    # Fill table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(
                    dp[i-1][j],      # Delete
                    dp[i][j-1],      # Insert
                    dp[i-1][j-1]     # Replace
                )

    return dp[m][n]
```

```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];

    // Base cases
    for (int i = 0; i <= m; i++) {
        dp[i][0] = i;
    }
    for (int j = 0; j <= n; j++) {
        dp[0][j] = j;
    }

    // Fill table
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i-1) == word2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = 1 + Math.min(
                    dp[i-1][j],
                    Math.min(dp[i][j-1], dp[i-1][j-1])
                );
            }
        }
    }

    return dp[m][n];
}
```

### Space-Optimized (1D)

```python
def edit_distance_optimized(word1, word2):
    """
    Space-optimized to O(min(m,n))
    """
    # Make word2 the shorter one
    if len(word1) < len(word2):
        word1, word2 = word2, word1

    m, n = len(word1), len(word2)
    prev = list(range(n + 1))
    curr = [0] * (n + 1)

    for i in range(1, m + 1):
        curr[0] = i

        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                curr[j] = prev[j-1]
            else:
                curr[j] = 1 + min(prev[j], curr[j-1], prev[j-1])

        prev, curr = curr, prev

    return prev[n]
```

## Problems from Spreadsheet

### 1. LC 72: Edit Distance
**Difficulty:** Medium

**Problem:** Find minimum number of operations (insert, delete, replace) to convert word1 to word2.

**DP State Definition:**
- `dp[i][j]` = min operations to transform word1[0:i] to word2[0:j]

**Transition Equation:**
```
If word1[i-1] == word2[j-1]:
  dp[i][j] = dp[i-1][j-1]
Else:
  dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
```

**DP Table Example:**
```
word1 = "horse", word2 = "ros"

       ""  r  o  s
    "" 0   1  2  3
    h  1   1  2  3
    o  2   2  1  2
    r  3   2  2  2
    s  4   3  3  2
    e  5   4  4  3

Steps to transform "horse" → "ros":
1. Replace 'h' with 'r': "rorse"
2. Delete 'r': "rose"
3. Delete 'e': "ros"
Total: 3 operations
```

**Step-by-step explanation:**
```
Position [2][2] (word1="ho", word2="ro"):
- 'o' == 'o' → dp[2][2] = dp[1][1] = 1

Position [3][1] (word1="hor", word2="r"):
- 'r' == 'r' → dp[3][1] = dp[2][0] = 2

Position [5][3] (word1="horse", word2="ros"):
- 'e' != 's'
- Delete: dp[4][3] + 1 = 2 + 1 = 3
- Insert: dp[5][2] + 1 = 4 + 1 = 5
- Replace: dp[4][2] + 1 = 3 + 1 = 4
- Minimum = 3
```

**Python Solution:**
```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    # Fill table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])

    return dp[m][n]
```

**Java Solution:**
```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];

    for (int i = 0; i <= m; i++) {
        dp[i][0] = i;
    }
    for (int j = 0; j <= n; j++) {
        dp[0][j] = j;
    }

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i-1) == word2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = 1 + Math.min(
                    dp[i-1][j],
                    Math.min(dp[i][j-1], dp[i-1][j-1])
                );
            }
        }
    }

    return dp[m][n];
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

### 2. LC 583: Delete Operation for Two Strings
**Difficulty:** Medium

**Problem:** Find minimum steps to make two strings equal using only delete operation.

**DP State Definition:**
- Can solve using LCS: deletions = m + n - 2 × LCS
- Or modify edit distance to only allow deletions

**Approach 1: Using LCS**
```
Find LCS length
Deletions needed = len(word1) + len(word2) - 2 × LCS
Characters in LCS are kept, rest are deleted
```

**Approach 2: Modified Edit Distance**
```
Only allow delete operations (no insert, no replace)
dp[i][j] = min steps to make word1[0:i] and word2[0:j] equal
```

**Python Solution (Using LCS):**
```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)

    # Find LCS
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    lcs_length = dp[m][n]
    return m + n - 2 * lcs_length
```

**Python Solution (Edit Distance variant):**
```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                # Only delete operations
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1])

    return dp[m][n]
```

**Java Solution:**
```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];

    for (int i = 0; i <= m; i++) {
        dp[i][0] = i;
    }
    for (int j = 0; j <= n; j++) {
        dp[0][j] = j;
    }

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i-1) == word2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = 1 + Math.min(dp[i-1][j], dp[i][j-1]);
            }
        }
    }

    return dp[m][n];
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

### 3. LC 712: Minimum ASCII Delete Sum for Two Strings
**Difficulty:** Medium

**Problem:** Find minimum ASCII sum of deleted characters to make two strings equal.

**DP State Definition:**
- `dp[i][j]` = min ASCII sum of deletions to make word1[0:i] and word2[0:j] equal

**Transition Equation:**
```
If word1[i-1] == word2[j-1]:
  dp[i][j] = dp[i-1][j-1]  (no deletion)
Else:
  dp[i][j] = min(
    dp[i-1][j] + ord(word1[i-1]),    # Delete from word1
    dp[i][j-1] + ord(word2[j-1])     # Delete from word2
  )
```

**DP Table Example:**
```
word1 = "sea", word2 = "eat"

ASCII values: s=115, e=101, a=97, t=116

       ""   e    a    t
    "" 0    101  198  314
    s  115  216  313  429
    e  216  115  212  328
    a  313  212  115  231

Result: 231 (delete 's' and 't')
```

**Python Solution:**
```python
def minimumDeleteSum(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases: delete all characters
    for i in range(1, m + 1):
        dp[i][0] = dp[i-1][0] + ord(s1[i-1])
    for j in range(1, n + 1):
        dp[0][j] = dp[0][j-1] + ord(s2[j-1])

    # Fill table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = min(
                    dp[i-1][j] + ord(s1[i-1]),  # Delete from s1
                    dp[i][j-1] + ord(s2[j-1])   # Delete from s2
                )

    return dp[m][n]
```

**Java Solution:**
```java
public int minimumDeleteSum(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1];

    // Base cases
    for (int i = 1; i <= m; i++) {
        dp[i][0] = dp[i-1][0] + s1.charAt(i-1);
    }
    for (int j = 1; j <= n; j++) {
        dp[0][j] = dp[0][j-1] + s2.charAt(j-1);
    }

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i-1) == s2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = Math.min(
                    dp[i-1][j] + (int)s1.charAt(i-1),
                    dp[i][j-1] + (int)s2.charAt(j-1)
                );
            }
        }
    }

    return dp[m][n];
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

## Additional Practice Problems

### 4. LC 44: Wildcard Matching
**Difficulty:** Hard

**Why It's Good Practice:**
- 2D DP with pattern matching
- Handles '*' (matches any sequence) and '?' (matches single char)
- Similar state transitions to edit distance
- Good for mastering complex 2D string DP

**Hint:** `dp[i][j]` = does s[0:i] match pattern[0:j]?

---

### 5. LC 10: Regular Expression Matching
**Difficulty:** Hard

**Why It's Good Practice:**
- More complex pattern matching with '.' and '*'
- Advanced 2D DP transitions
- Handles kleene star (zero or more)
- Great for mastering the pattern

**Hint:** Handle '*' by trying zero or more occurrences of previous character

---

### 6. LC 161: One Edit Distance
**Difficulty:** Medium

**Why It's Good Practice:**
- Optimize edit distance for specific case (exactly one edit)
- Can solve in O(n) time and O(1) space
- Good for understanding when DP can be optimized
- Practice with two-pointer approach

**Hint:** Check if strings differ by exactly one operation without full DP table

---

## Common Pitfalls

1. **Base case confusion:** dp[i][0] = i and dp[0][j] = j (not 0)
2. **Index mismatch:** dp[i][j] uses word1[i-1] and word2[j-1]
3. **Operation meanings:** Confusing which operation each transition represents
4. **Space optimization:** Need prev[j-1], so two arrays required
5. **Character matching:** Forgetting to check if characters match first
6. **Cost calculation:** In weighted versions, adding correct character costs

## Tips and Tricks

1. **Three directions:** No match → check three cells (top, left, diagonal)
2. **Match case:** Characters match → take diagonal without adding cost
3. **Base cases:** Empty string transformations cost the length
4. **Operation tracking:**
   - dp[i-1][j]: delete from word1
   - dp[i][j-1]: insert into word1
   - dp[i-1][j-1]: replace
5. **LCS relationship:** Delete-only edit distance = m + n - 2×LCS
6. **Space optimization:** Can reduce to O(n) with two arrays
7. **Reconstruction:** Backtrack from dp[m][n] to find actual operations
8. **Variants:** Same structure for weighted versions, just change costs

## Space Optimization Techniques

### From 2D to 1D

```python
# 2D version - O(m×n) space
dp = [[0] * (n + 1) for _ in range(m + 1)]
for i in range(1, m + 1):
    for j in range(1, n + 1):
        if word1[i-1] == word2[j-1]:
            dp[i][j] = dp[i-1][j-1]
        else:
            dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])

# 1D version - O(n) space
prev = list(range(n + 1))
curr = [0] * (n + 1)
for i in range(1, m + 1):
    curr[0] = i
    for j in range(1, n + 1):
        if word1[i-1] == word2[j-1]:
            curr[j] = prev[j-1]
        else:
            curr[j] = 1 + min(prev[j], curr[j-1], prev[j-1])
    prev, curr = curr, prev
```

## Complexity Analysis Summary

| Problem | Time | Space (2D) | Space (Optimized) |
|---------|------|------------|-------------------|
| Edit Distance | O(m × n) | O(m × n) | O(min(m,n)) |
| Delete Operation | O(m × n) | O(m × n) | O(min(m,n)) |
| Min ASCII Delete Sum | O(m × n) | O(m × n) | O(min(m,n)) |
| One Edit Distance | O(n) | O(1) | O(1) |
| Wildcard Matching | O(m × n) | O(m × n) | O(n) |

## DP Table Visualization Examples

### Example 1: Edit Distance - "horse" to "ros"
```
       ""  r  o  s
    "" 0   1  2  3
    h  1   1  2  3
    o  2   2  1  2
    r  3   2  2  2
    s  4   3  3  2
    e  5   4  4  3

Operations at key cells:
[1][1]: h≠r → min(0+1, 1+1, 0+1) = 1 (replace)
[2][2]: o=o → take diagonal = 1 (no op)
[3][1]: r=r → take diagonal = 2 (no op)
[5][3]: min(2+1, 4+1, 3+1) = 3 (delete)

Path: [0][0] → [1][1] (replace h→r) → [2][2] (match o) → [3][2] (delete r) → [4][3] (match s) → [5][3] (delete e)
Operations: Replace, Delete, Delete = 3
```

### Example 2: Delete Operations - "sea" to "eat"
```
       ""  e  a  t
    "" 0   1  2  3
    s  1   2  3  4
    e  2   1  2  3
    a  3   2  1  2

Only deletions allowed:
[1][0]: Delete 's' = 1
[0][1]: Delete 'e' = 1
[3][3]: Delete 's' from word1 and 't' from word2 = 2
```

### Example 3: Min ASCII Delete Sum - "sea" to "eat"
```
ASCII: s=115, e=101, a=97, t=116

       ""   e    a    t
    "" 0    101  198  314
    s  115  216  313  429
    e  216  115  212  328
    a  313  212  115  231

Base cases:
[1][0] = 115 (delete 's')
[0][1] = 101 (delete 'e')
[0][2] = 198 (delete 'e' and 'a')

Key calculations:
[2][1]: e=e → dp[1][0] = 115
[3][2]: a=a → dp[2][1] = 115
[3][3]: a≠t → min(dp[2][3]+97, dp[3][2]+116) = min(328+97, 115+116) = 231

Result: 231 (delete 's'=115 and 't'=116)
```

## Related Patterns
- Pattern 35: Longest Common Subsequence (similar 2D string DP)
- Pattern 34: Word Break (string DP with dictionary)
- Two Pointers: For one-edit-distance optimization
- Backtracking: For finding actual edit sequence

---

**Next Pattern:** [Pattern 37: Unique Paths on Grid](../Pattern-37-Unique-Paths-Grid/README.md)
