# Pattern 35: Longest Common Subsequence (LCS)

## Overview
The Longest Common Subsequence (LCS) pattern is a classic 2D dynamic programming technique for finding the longest subsequence common to two sequences. A subsequence maintains relative order but doesn't need to be contiguous. This pattern is fundamental for string comparison, diff algorithms, DNA sequence alignment, and text similarity problems.

## Key Characteristics
- **State Definition:** `dp[i][j]` = LCS length of text1[0:i] and text2[0:j]
- **2D DP Table:** Rows and columns represent positions in both strings
- **Character matching:** If chars match, extend previous LCS; else take max of two options
- **Subsequence vs Substring:** Order matters, but elements can be non-contiguous
- **Time Complexity:** O(m × n) where m, n are string lengths
- **Space Complexity:** O(m × n) or O(min(m,n)) with optimization

## When to Use This Pattern
- Finding longest common subsequence between two strings
- String similarity and comparison
- Shortest common supersequence
- Minimum insertions/deletions to transform strings
- DNA sequence alignment
- Diff algorithms (like git diff)

## DP State Definition and Transitions

### Standard LCS
```
State: dp[i][j] = length of LCS of text1[0:i] and text2[0:j]

Transition:
  If text1[i-1] == text2[j-1]:
    dp[i][j] = dp[i-1][j-1] + 1  (match: extend diagonal)
  Else:
    dp[i][j] = max(dp[i-1][j], dp[i][j-1])  (no match: take best from top or left)

Base Case:
  dp[0][j] = 0 (empty text1)
  dp[i][0] = 0 (empty text2)

Result: dp[m][n]
```

### Key Intuition
```
When characters match: Extend the LCS from both strings without these characters
When they don't match: LCS is the better of:
  - LCS without last char of text1
  - LCS without last char of text2
```

## Template Code

### Top-Down (Memoization)

```python
def lcs_top_down(text1, text2):
    """
    Find length of longest common subsequence
    """
    m, n = len(text1), len(text2)
    memo = {}

    def dp(i, j):
        # Base cases: one string is empty
        if i == 0 or j == 0:
            return 0

        # Check memo
        if (i, j) in memo:
            return memo[(i, j)]

        # If characters match
        if text1[i-1] == text2[j-1]:
            result = dp(i-1, j-1) + 1
        else:
            # Take max of skipping one character from either string
            result = max(dp(i-1, j), dp(i, j-1))

        memo[(i, j)] = result
        return result

    return dp(m, n)
```

```java
class Solution {
    private int[][] memo;
    private String text1, text2;

    public int longestCommonSubsequence(String text1, String text2) {
        this.text1 = text1;
        this.text2 = text2;
        this.memo = new int[text1.length() + 1][text2.length() + 1];

        for (int[] row : memo) {
            Arrays.fill(row, -1);
        }

        return dp(text1.length(), text2.length());
    }

    private int dp(int i, int j) {
        if (i == 0 || j == 0) return 0;

        if (memo[i][j] != -1) {
            return memo[i][j];
        }

        if (text1.charAt(i-1) == text2.charAt(j-1)) {
            memo[i][j] = dp(i-1, j-1) + 1;
        } else {
            memo[i][j] = Math.max(dp(i-1, j), dp(i, j-1));
        }

        return memo[i][j];
    }
}
```

### Bottom-Up (Tabulation) - 2D

```python
def lcs_bottom_up(text1, text2):
    """
    Bottom-up 2D DP table
    """
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Fill table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    return dp[m][n]
```

```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i-1) == text2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }

    return dp[m][n];
}
```

### Space-Optimized (1D)

```python
def lcs_optimized(text1, text2):
    """
    Space-optimized to O(min(m,n))
    """
    # Make text2 the shorter one
    if len(text1) < len(text2):
        text1, text2 = text2, text1

    m, n = len(text1), len(text2)
    prev = [0] * (n + 1)
    curr = [0] * (n + 1)

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                curr[j] = prev[j-1] + 1
            else:
                curr[j] = max(prev[j], curr[j-1])

        prev, curr = curr, prev

    return prev[n]
```

```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[] prev = new int[n + 1];
    int[] curr = new int[n + 1];

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i-1) == text2.charAt(j-1)) {
                curr[j] = prev[j-1] + 1;
            } else {
                curr[j] = Math.max(prev[j], curr[j-1]);
            }
        }
        int[] temp = prev;
        prev = curr;
        curr = temp;
    }

    return prev[n];
}
```

## Problems from Spreadsheet

### 1. LC 1143: Longest Common Subsequence
**Difficulty:** Medium

**Problem:** Find the length of the longest common subsequence of two strings.

**DP State Definition:**
- `dp[i][j]` = LCS length of text1[0:i] and text2[0:j]

**Transition Equation:**
```
If text1[i-1] == text2[j-1]:
  dp[i][j] = dp[i-1][j-1] + 1
Else:
  dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

**DP Table Example:**
```
text1 = "abcde", text2 = "ace"

       ""  a  c  e
    "" 0   0  0  0
    a  0   1  1  1
    b  0   1  1  1
    c  0   1  2  2
    d  0   1  2  2
    e  0   1  2  3
              ↑  ↑
           match match

LCS = "ace", length = 3
```

**Step-by-step explanation:**
```
Position [3][2] (text1="abc", text2="ac"):
- text1[2]='c', text2[1]='c' → match!
- dp[3][2] = dp[2][1] + 1 = 1 + 1 = 2

Position [5][3] (text1="abcde", text2="ace"):
- text1[4]='e', text2[2]='e' → match!
- dp[5][3] = dp[4][2] + 1 = 2 + 1 = 3
```

**Python Solution:**
```python
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    return dp[m][n]
```

**Java Solution:**
```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length(), n = text2.length();
    int[][] dp = new int[m + 1][n + 1];

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i-1) == text2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }

    return dp[m][n];
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n) or O(n) with optimization

---

### 2. LC 1092: Shortest Common Supersequence
**Difficulty:** Hard

**Problem:** Find the shortest string that has both str1 and str2 as subsequences.

**DP State Definition:**
- First find LCS using standard approach
- Then reconstruct supersequence by merging both strings using LCS

**Approach:**
```
Shortest Common Supersequence (SCS) length:
  SCS = len(str1) + len(str2) - LCS

To reconstruct SCS:
1. Build LCS DP table
2. Backtrack from dp[m][n]:
   - If chars match: include once
   - Else: include char from string with larger dp value
```

**Visualization:**
```
str1 = "abac", str2 = "cab"
LCS = "ab", length = 2

SCS length = 4 + 3 - 2 = 5

Reconstruction:
Start at dp[4][3], backtrack:
- str1[3]='c', str2[2]='b': not match, dp[4][2] > dp[3][3], take str2[2]='b'
- str1[3]='c', str2[1]='a': not match, dp[3][2] > dp[4][1], take str1[3]='c'
- str1[2]='a', str2[1]='a': match, take 'a' once
- ... continue

Result: "cabac"
```

**Python Solution:**
```python
def shortestCommonSupersequence(str1, str2):
    m, n = len(str1), len(str2)

    # Build LCS table
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if str1[i-1] == str2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    # Reconstruct SCS
    result = []
    i, j = m, n

    while i > 0 and j > 0:
        if str1[i-1] == str2[j-1]:
            # Characters match - include once
            result.append(str1[i-1])
            i -= 1
            j -= 1
        elif dp[i-1][j] > dp[i][j-1]:
            # Move up (include str1[i-1])
            result.append(str1[i-1])
            i -= 1
        else:
            # Move left (include str2[j-1])
            result.append(str2[j-1])
            j -= 1

    # Add remaining characters
    while i > 0:
        result.append(str1[i-1])
        i -= 1
    while j > 0:
        result.append(str2[j-1])
        j -= 1

    return ''.join(reversed(result))
```

**Java Solution:**
```java
public String shortestCommonSupersequence(String str1, String str2) {
    int m = str1.length(), n = str2.length();

    // Build LCS table
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (str1.charAt(i-1) == str2.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }

    // Reconstruct SCS
    StringBuilder result = new StringBuilder();
    int i = m, j = n;

    while (i > 0 && j > 0) {
        if (str1.charAt(i-1) == str2.charAt(j-1)) {
            result.append(str1.charAt(i-1));
            i--;
            j--;
        } else if (dp[i-1][j] > dp[i][j-1]) {
            result.append(str1.charAt(i-1));
            i--;
        } else {
            result.append(str2.charAt(j-1));
            j--;
        }
    }

    while (i > 0) {
        result.append(str1.charAt(i-1));
        i--;
    }
    while (j > 0) {
        result.append(str2.charAt(j-1));
        j--;
    }

    return result.reverse().toString();
}
```

**Time Complexity:** O(m × n)
**Space Complexity:** O(m × n)

---

### 3. LC 1312: Minimum Insertion Steps to Make a String Palindrome
**Difficulty:** Hard

**Problem:** Find minimum insertions to make string a palindrome.

**DP State Definition:**
- Find LCS of string and its reverse
- Minimum insertions = n - LCS(s, reverse(s))

**Approach:**
```
To make palindrome:
- Characters in LCS are already in palindrome form
- Need to insert characters that are not in LCS

Example: s = "mbadm"
reverse = "mdabm"
LCS = "mam", length = 3
Insertions needed = 5 - 3 = 2

Result: "mbdadbm" (insert 'd' and 'b')
```

**Why this works:**
```
LCS gives us the longest palindromic subsequence
Characters not in LCS need matching characters on other side
Number of insertions = total characters - palindromic characters
```

**Python Solution:**
```python
def minInsertions(s):
    n = len(s)
    rev = s[::-1]

    # Find LCS of s and reverse(s)
    dp = [[0] * (n + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for j in range(1, n + 1):
            if s[i-1] == rev[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    lcs_length = dp[n][n]
    return n - lcs_length
```

**Java Solution:**
```java
public int minInsertions(String s) {
    int n = s.length();
    String rev = new StringBuilder(s).reverse().toString();

    // Find LCS
    int[][] dp = new int[n + 1][n + 1];

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            if (s.charAt(i-1) == rev.charAt(j-1)) {
                dp[i][j] = dp[i-1][j-1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }

    return n - dp[n][n];
}
```

**Time Complexity:** O(n²)
**Space Complexity:** O(n²)

---

## Additional Practice Problems

### 4. LC 583: Delete Operation for Two Strings
**Difficulty:** Medium

**Why It's Good Practice:**
- Direct application of LCS
- Find minimum deletions to make strings equal
- Formula: deletions = (m - LCS) + (n - LCS)
- Good for understanding LCS applications

**Hint:** Total deletions = len(word1) + len(word2) - 2 × LCS

---

### 5. LC 712: Minimum ASCII Delete Sum for Two Strings
**Difficulty:** Medium

**Why It's Good Practice:**
- Weighted version of LCS
- Instead of counting characters, sum ASCII values
- Good practice with modified DP transitions
- Similar structure but different optimization goal

**Hint:** Minimize sum of deleted characters' ASCII values

---

### 6. LC 115: Distinct Subsequences
**Difficulty:** Hard

**Why It's Good Practice:**
- Count number of distinct subsequences
- Similar 2D DP structure to LCS
- Different transition logic
- Good for mastering 2D string DP

**Hint:** `dp[i][j]` = count of t[0:j] in s[0:i]

---

## Common Pitfalls

1. **Index confusion:** dp[i][j] uses text[i-1] and text[j-1]
2. **Base case initialization:** dp[0][j] and dp[i][0] should be 0
3. **Subsequence vs Substring:** LCS doesn't require consecutive characters
4. **Space optimization:** Need prev[j-1] value, so need two rows or clever indexing
5. **Reconstruction:** Backtracking from dp[m][n] in correct direction
6. **Empty string handling:** Edge case when one or both strings empty

## Tips and Tricks

1. **Draw the table:** For small examples, draw DP table to understand transitions
2. **Diagonal vs sides:** Match → diagonal + 1, No match → max(top, left)
3. **Space optimization:** Can reduce to O(min(m,n)) using rolling arrays
4. **Reconstruction:** Backtrack from dp[m][n] following transition logic
5. **LCS applications:**
   - Edit distance: insertions + deletions
   - Shortest supersequence: m + n - LCS
   - Min deletions: m + n - 2×LCS
6. **Palindrome problems:** Often use LCS with reverse string
7. **Optimization:** Make shorter string the column dimension for better cache
8. **Early termination:** If one string is empty, LCS is 0

## Space Optimization Techniques

### From 2D to 1D

```python
# 2D version - O(m×n) space
dp = [[0] * (n + 1) for _ in range(m + 1)]
for i in range(1, m + 1):
    for j in range(1, n + 1):
        if text1[i-1] == text2[j-1]:
            dp[i][j] = dp[i-1][j-1] + 1
        else:
            dp[i][j] = max(dp[i-1][j], dp[i][j-1])

# 1D version - O(n) space
prev = [0] * (n + 1)
curr = [0] * (n + 1)
for i in range(1, m + 1):
    for j in range(1, n + 1):
        if text1[i-1] == text2[j-1]:
            curr[j] = prev[j-1] + 1  # diagonal
        else:
            curr[j] = max(prev[j], curr[j-1])  # top or left
    prev, curr = curr, prev
```

### Why We Need Two Rows
```
We need three values:
1. dp[i-1][j-1] (diagonal) - stored in prev[j-1]
2. dp[i-1][j] (top) - stored in prev[j]
3. dp[i][j-1] (left) - stored in curr[j-1]

Can't do with single array because we'd overwrite values needed later
```

## Complexity Analysis Summary

| Problem | Time | Space (2D) | Space (Optimized) |
|---------|------|------------|-------------------|
| LCS | O(m × n) | O(m × n) | O(min(m,n)) |
| Shortest Common Supersequence | O(m × n) | O(m × n) | O(min(m,n))* |
| Min Insertions for Palindrome | O(n²) | O(n²) | O(n) |
| Delete Operations | O(m × n) | O(m × n) | O(min(m,n)) |
| Distinct Subsequences | O(m × n) | O(m × n) | O(n) |

*Reconstruction requires backtracking, so usually keep 2D table

## DP Table Visualization Examples

### Example 1: Standard LCS - "abcde" vs "ace"
```
       ""  a  c  e
    "" 0   0  0  0
    a  0   1  1  1
    b  0   1  1  1
    c  0   1  2  2
    d  0   1  2  2
    e  0   1  2  3

Cell-by-cell explanation:
[1][1]: 'a'=='a' → dp[0][0]+1 = 1
[1][2]: 'a'!='c' → max(dp[0][2], dp[1][1]) = max(0,1) = 1
[3][2]: 'c'=='c' → dp[2][1]+1 = 1+1 = 2
[5][3]: 'e'=='e' → dp[4][2]+1 = 2+1 = 3

LCS = 3, actual sequence = "ace"
```

### Example 2: Shortest Common Supersequence - "abac" vs "cab"
```
       ""  c  a  b
    "" 0   0  0  0
    a  0   0  1  1
    b  0   0  1  2
    a  0   0  1  2
    c  0   1  1  2

LCS length = 2

Backtracking from [4][3] to reconstruct:
[4][3]: 'c'!='b', dp[4][2]>dp[3][3] → take 'b', go to [4][2]
[4][2]: 'c'!='a', dp[3][2]<dp[4][1] → take 'c', go to [3][2]
[3][2]: 'a'=='a' → take 'a' once, go to [2][1]
[2][1]: 'b'!='c', dp[1][1]<dp[2][0] → take 'b', go to [1][1]
[1][1]: 'a'!='c', dp[0][1]<dp[1][0] → take 'a', go to [0][1]
[0][1]: remaining 'c'

Reading backwards: c, a, b, a, c → "cabac"
```

### Example 3: Min Insertions for Palindrome - "mbadm"
```
s = "mbadm", rev = "mdabm"

       ""  m  d  a  b  m
    "" 0   0  0  0  0  0
    m  0   1  1  1  1  1
    b  0   1  1  1  2  2
    a  0   1  1  2  2  2
    d  0   1  2  2  2  2
    m  0   1  2  2  2  3

LCS("mbadm", "mdabm") = 3 (sequence "mdm" or "mam")
Insertions needed = 5 - 3 = 2

To make palindrome: "mbdadbm" or similar
```

### Example 4: Building LCS Table Step-by-Step
```
text1 = "abc", text2 = "ac"

Initial (all zeros):
     ""  a  c
  "" 0   0  0
  a  0   ?  ?
  b  0   ?  ?
  c  0   ?  ?

After row 1 (character 'a'):
     ""  a  c
  "" 0   0  0
  a  0   1  1  ← 'a'=='a': dp[0][0]+1=1; 'a'!='c': max(1,0)=1
  b  0   ?  ?
  c  0   ?  ?

After row 2 (character 'b'):
     ""  a  c
  "" 0   0  0
  a  0   1  1
  b  0   1  1  ← 'b'!='a': max(1,0)=1; 'b'!='c': max(1,1)=1
  c  0   ?  ?

After row 3 (character 'c'):
     ""  a  c
  "" 0   0  0
  a  0   1  1
  b  0   1  1
  c  0   1  2  ← 'c'!='a': max(1,0)=1; 'c'=='c': dp[2][1]+1=2

Final LCS length = 2 (sequence "ac")
```

## Related Patterns
- Pattern 36: Edit Distance (similar 2D string DP)
- Pattern 34: Word Break (1D string DP)
- Pattern 40: Longest Increasing Subsequence (1D subsequence)
- Two Pointers: For substring problems (contiguous)

---

**Next Pattern:** [Pattern 36: Edit Distance](../Pattern-36-Edit-Distance/README.md)
