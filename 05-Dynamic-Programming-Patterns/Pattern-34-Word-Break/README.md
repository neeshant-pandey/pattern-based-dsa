# Pattern 34: Word Break

## Overview
The Word Break pattern uses dynamic programming to determine if a string can be segmented into valid dictionary words. This pattern combines string processing with DP, where we build solutions by checking if substrings exist in a dictionary. It's essential for text parsing, sentence segmentation, and natural language processing problems.

## Key Characteristics
- **State Definition:** `dp[i]` = can we segment string[0:i] using dictionary words?
- **String segmentation:** Break string into valid words from dictionary
- **Substring checking:** For each position, check all possible word endings
- **Dictionary lookup:** Use Set for O(1) word lookup
- **Build from smaller:** dp[i] depends on dp[j] where j < i
- **Time Complexity:** O(n² × m) where n = string length, m = max word length
- **Space Complexity:** O(n) for DP array

## When to Use This Pattern
- Segmenting strings into dictionary words
- Checking if text can be formed by valid words
- Finding all possible sentence formations
- Text parsing and tokenization
- String decomposition problems

## DP State Definition and Transitions

### Word Break I (Boolean)
```
State: dp[i] = true if s[0:i] can be segmented using dict words
Transition: dp[i] = true if any dp[j] && s[j:i] in dict (for j < i)
Base Case: dp[0] = true (empty string)
Result: dp[n]
```

### Word Break II (All Sentences)
```
State: dp[i] = list of all valid sentences for s[0:i]
Transition: dp[i] = concat all dp[j] + s[j:i] where s[j:i] in dict
Base Case: dp[0] = [""] (empty sentence)
Result: dp[n]
```

## Template Code

### Top-Down (Memoization) - Word Break I

```python
def word_break_top_down(s, wordDict):
    """
    Can s be segmented using words from wordDict?
    """
    word_set = set(wordDict)
    memo = {}

    def dp(start):
        # Base case: reached end of string
        if start == len(s):
            return True

        # Check memo
        if start in memo:
            return memo[start]

        # Try all possible words starting at 'start'
        for end in range(start + 1, len(s) + 1):
            word = s[start:end]
            if word in word_set and dp(end):
                memo[start] = True
                return True

        memo[start] = False
        return False

    return dp(0)
```

```java
class Solution {
    private Set<String> wordSet;
    private Map<Integer, Boolean> memo = new HashMap<>();
    private String s;

    public boolean wordBreak(String s, List<String> wordDict) {
        this.s = s;
        this.wordSet = new HashSet<>(wordDict);
        return dp(0);
    }

    private boolean dp(int start) {
        if (start == s.length()) return true;

        if (memo.containsKey(start)) {
            return memo.get(start);
        }

        for (int end = start + 1; end <= s.length(); end++) {
            String word = s.substring(start, end);
            if (wordSet.contains(word) && dp(end)) {
                memo.put(start, true);
                return true;
            }
        }

        memo.put(start, false);
        return false;
    }
}
```

### Bottom-Up (Tabulation) - Word Break I

```python
def word_break_bottom_up(s, wordDict):
    """
    Bottom-up DP for word break
    """
    word_set = set(wordDict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True  # Empty string

    # For each ending position
    for i in range(1, n + 1):
        # Check all possible starting positions
        for j in range(i):
            # If prefix is valid and current word exists
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break  # Found one valid segmentation

    return dp[n]
```

```java
public boolean wordBreak(String s, List<String> wordDict) {
    Set<String> wordSet = new HashSet<>(wordDict);
    int n = s.length();
    boolean[] dp = new boolean[n + 1];
    dp[0] = true;

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && wordSet.contains(s.substring(j, i))) {
                dp[i] = true;
                break;
            }
        }
    }

    return dp[n];
}
```

### Optimized with Max Word Length

```python
def word_break_optimized(s, wordDict):
    """
    Optimize by only checking j positions within max word length
    """
    word_set = set(wordDict)
    max_len = max(len(word) for word in wordDict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True

    for i in range(1, n + 1):
        # Only check last max_len positions
        for j in range(max(0, i - max_len), i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break

    return dp[n]
```

### Top-Down - Word Break II (All Sentences)

```python
def word_break_2_top_down(s, wordDict):
    """
    Find all possible sentences
    """
    word_set = set(wordDict)
    memo = {}

    def dp(start):
        # Base case
        if start == len(s):
            return [""]

        # Check memo
        if start in memo:
            return memo[start]

        sentences = []

        # Try all possible words
        for end in range(start + 1, len(s) + 1):
            word = s[start:end]
            if word in word_set:
                # Get all sentences for rest of string
                rest_sentences = dp(end)
                for rest in rest_sentences:
                    if rest:
                        sentences.append(word + " " + rest)
                    else:
                        sentences.append(word)

        memo[start] = sentences
        return sentences

    return dp(0)
```

## Problems from Spreadsheet

### 1. LC 139: Word Break
**Difficulty:** Medium

**Problem:** Given a string s and dictionary, return true if s can be segmented into dictionary words.

**DP State Definition:**
- `dp[i]` = true if s[0:i] can be segmented

**Transition Equation:**
```
dp[i] = true if exists j where:
  - dp[j] = true (prefix is valid)
  - s[j:i] in wordDict (current word exists)

Base: dp[0] = true
```

**DP Table Example:**
```
s = "leetcode", wordDict = ["leet", "code"]

Index:  0  1  2  3  4  5  6  7  8
Char:      l  e  e  t  c  o  d  e
dp:     T  F  F  F  T  F  F  F  T
              ↑     ↑           ↑
              |     |           |
           trying  "leet"    "code"
                   found      found

Explanation:
- dp[0] = true (base case)
- dp[4] = true (s[0:4]="leet" in dict)
- dp[8] = true (dp[4]=true and s[4:8]="code" in dict)
```

**Step-by-step for dp[8]:**
```
Check all j from 0 to 7:
- j=0: dp[0]=T, s[0:8]="leetcode" not in dict → No
- j=1: dp[1]=F → Skip
- j=2: dp[2]=F → Skip
- j=3: dp[3]=F → Skip
- j=4: dp[4]=T, s[4:8]="code" in dict → Yes! dp[8] = true
```

**Python Solution:**
```python
def wordBreak(s, wordDict):
    word_set = set(wordDict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True

    for i in range(1, n + 1):
        for j in range(i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break

    return dp[n]
```

**Java Solution:**
```java
public boolean wordBreak(String s, List<String> wordDict) {
    Set<String> wordSet = new HashSet<>(wordDict);
    int n = s.length();
    boolean[] dp = new boolean[n + 1];
    dp[0] = true;

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && wordSet.contains(s.substring(j, i))) {
                dp[i] = true;
                break;
            }
        }
    }

    return dp[n];
}
```

**Time Complexity:** O(n² × m) where m is average word length
**Space Complexity:** O(n)

---

### 2. LC 140: Word Break II
**Difficulty:** Hard

**Problem:** Return all possible sentences by segmenting s using dictionary words.

**DP State Definition:**
- `dp[i]` = list of all valid sentences for s[0:i]

**Approach:**
- Use memoization to store all valid sentences from each position
- For each position, try all possible words
- Recursively get sentences for remaining string
- Combine current word with rest

**Visualization:**
```
s = "catsanddog"
wordDict = ["cat", "cats", "and", "sand", "dog"]

              "catsanddog"
             /            \
        "cat"              "cats"
          |                  |
    "sanddog"             "anddog"
       /    \                |
   "sand"  (fail)          "and"
      |                      |
    "dog"                  "dog"
      |                      |
     ""                     ""

Results:
1. "cat" + "sand" + "dog" = "cat sand dog"
2. "cats" + "and" + "dog" = "cats and dog"
```

**Python Solution:**
```python
def wordBreak(s, wordDict):
    word_set = set(wordDict)
    memo = {}

    def dp(start):
        if start == len(s):
            return [""]

        if start in memo:
            return memo[start]

        sentences = []

        for end in range(start + 1, len(s) + 1):
            word = s[start:end]
            if word in word_set:
                rest_sentences = dp(end)
                for rest in rest_sentences:
                    if rest:
                        sentences.append(word + " " + rest)
                    else:
                        sentences.append(word)

        memo[start] = sentences
        return sentences

    return dp(0)
```

**Java Solution:**
```java
public List<String> wordBreak(String s, List<String> wordDict) {
    Set<String> wordSet = new HashSet<>(wordDict);
    Map<Integer, List<String>> memo = new HashMap<>();
    return dp(s, wordSet, 0, memo);
}

private List<String> dp(String s, Set<String> wordSet, int start,
                        Map<Integer, List<String>> memo) {
    if (start == s.length()) {
        return Arrays.asList("");
    }

    if (memo.containsKey(start)) {
        return memo.get(start);
    }

    List<String> sentences = new ArrayList<>();

    for (int end = start + 1; end <= s.length(); end++) {
        String word = s.substring(start, end);
        if (wordSet.contains(word)) {
            List<String> restSentences = dp(s, wordSet, end, memo);
            for (String rest : restSentences) {
                if (rest.isEmpty()) {
                    sentences.add(word);
                } else {
                    sentences.add(word + " " + rest);
                }
            }
        }
    }

    memo.put(start, sentences);
    return sentences;
}
```

**Time Complexity:** O(n² × 2ⁿ) worst case (exponential due to all combinations)
**Space Complexity:** O(n × 2ⁿ) for storing all sentences

---

## Additional Practice Problems

### 3. LC 472: Concatenated Words
**Difficulty:** Hard

**Why It's Good Practice:**
- Multiple word break problems combined
- Each word must be breakable using other words
- Practice with word break on array of strings
- Good for mastering the pattern

**Hint:** For each word, check if it can be formed by other words using word break

---

### 4. LC 1392: Longest Happy Prefix
**Difficulty:** Hard

**Why It's Good Practice:**
- String matching with DP
- Find longest prefix that is also suffix
- Related to KMP algorithm
- Good for pattern matching understanding

**Hint:** Use rolling hash or KMP-style DP

---

### 5. LC 44: Wildcard Matching
**Difficulty:** Hard

**Why It's Good Practice:**
- 2D DP for pattern matching
- Similar state transitions to word break
- Practice with character-level matching
- Good bridge to other string DP problems

**Hint:** `dp[i][j]` = does s[0:i] match pattern[0:j]?

---

## Common Pitfalls

1. **Using List instead of Set:** O(n) lookup vs O(1) - use Set for dictionary
2. **Not handling empty string:** dp[0] = true is crucial base case
3. **String slicing cost:** In Python, s[j:i] creates new string (O(m) where m = substring length)
4. **Infinite recursion:** Not memoizing in top-down approach
5. **Word Break II memory:** Can generate exponential number of results
6. **Index confusion:** dp[i] represents s[0:i], not s[0:i-1]
7. **Not breaking early:** In Word Break I, can break inner loop once found

## Tips and Tricks

1. **Use Set for dictionary:** O(1) lookup instead of O(n)
2. **Max length optimization:** Only check positions within max word length
3. **Break early:** In boolean version, break once found valid segmentation
4. **Memoization essential:** Especially for Word Break II to avoid recalculation
5. **Pre-check:** In Word Break II, first check if segmentation possible
6. **Trie optimization:** Use Trie for dictionary for better prefix checking
7. **DP direction:** Build from start to end (left to right)
8. **Space optimization:** Can't easily optimize below O(n) for 1D array

## Space Optimization Techniques

### Cannot Optimize Below O(n)
Unlike some DP problems, Word Break requires maintaining the entire dp array:

```python
# Need full array - each dp[i] might be needed by any future position
dp = [False] * (n + 1)

# Cannot do this (won't work):
# prev = False  # Not enough information
```

### But Can Optimize Dictionary Operations
```python
# Bad - O(n) lookup per check
wordDict = ["word1", "word2", ...]
if word in wordDict:  # O(n)

# Good - O(1) lookup
word_set = set(wordDict)
if word in word_set:  # O(1)
```

### Optimize with Max Word Length
```python
# Instead of checking all j < i
for j in range(i):  # O(n) checks
    if dp[j] and s[j:i] in word_set:

# Only check relevant j within max word length
max_len = max(len(w) for w in wordDict)
for j in range(max(0, i - max_len), i):  # O(max_len) checks
    if dp[j] and s[j:i] in word_set:
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Word Break I (bottom-up) | O(n² × m) | O(n) | m = avg word length |
| Word Break I (optimized) | O(n × L × m) | O(n) | L = max word length |
| Word Break II | O(n² × 2ⁿ) | O(n × 2ⁿ) | Exponential results |
| With Trie | O(n² × L) | O(T + n) | T = Trie size |

## DP Table Visualization Examples

### Example 1: Word Break I - "leetcode"
```
s = "leetcode"
wordDict = ["leet", "code"]

Position:  0   1   2   3   4   5   6   7   8
Substring: ""  l   le  lee leet leetc leetco leetcod leetcode
dp:        T   F   F   F   T    F     F      F       T
           ↑               ↑                          ↑
         base          "leet"                    "leet"+"code"
                      in dict                      both valid

Detailed calculation for each position:
dp[0] = True (base case)

dp[1]: Check j=0: s[0:1]="l" not in dict → False

dp[2]: Check j=0: s[0:2]="le" not in dict
       Check j=1: dp[1]=False, skip → False

dp[3]: Check j=0,1,2: none work → False

dp[4]: Check j=0: dp[0]=True, s[0:4]="leet" in dict → True!

dp[5]: Check j=0,1,2,3,4: none satisfy both conditions → False

...

dp[8]: Check j=4: dp[4]=True, s[4:8]="code" in dict → True!
```

### Example 2: Word Break I - "applepenapple"
```
s = "applepenapple"
wordDict = ["apple", "pen"]

Position:  0  1  2  3  4  5  6  7  8  9  10 11 12 13
Char:         a  p  p  l  e  p  e  n  a  p  p  l  e
dp:        T  F  F  F  F  T  F  F  T  F  F  F  F  T
           ↑           ↑        ↑                 ↑
         base      "apple"   "pen"           "apple"

Valid segmentation: "apple" + "pen" + "apple"
```

### Example 3: Word Break II - "catsanddog"
```
s = "catsanddog"
wordDict = ["cat", "cats", "and", "sand", "dog"]

Recursion Tree:
                    start=0 "catsanddog"
                   /                    \
            word="cat"              word="cats"
            start=3                 start=4
        "sanddog"                   "anddog"
         /      \                      |
   word="sand"  (no match)       word="and"
   start=7                        start=7
    "dog"                          "dog"
      |                             |
  word="dog"                    word="dog"
  start=10                      start=10
     ""                            ""
   (base)                        (base)

Results:
Path 1: ["cat", "sand", "dog"] → "cat sand dog"
Path 2: ["cats", "and", "dog"] → "cats and dog"
```

### Example 4: Building dp Table Step by Step
```
s = "cars", wordDict = ["car", "ca", "rs"]

i=1: s[0:1]="c"
  j=0: dp[0]=T, "c" not in dict → dp[1]=F

i=2: s[0:2]="ca"
  j=0: dp[0]=T, "ca" in dict → dp[2]=T ✓

i=3: s[0:3]="car"
  j=0: dp[0]=T, "car" in dict → dp[3]=T ✓
  (or j=2: dp[2]=T, "r" not in dict)

i=4: s[0:4]="cars"
  j=0: dp[0]=T, "cars" not in dict → No
  j=1: dp[1]=F → Skip
  j=2: dp[2]=T, s[2:4]="rs" in dict → dp[4]=T ✓
  (or j=3: dp[3]=T, "s" not in dict)

Final: dp = [T, F, T, T, T]
Can segment: "ca" + "rs" OR "car" + "s" (but "s" not in dict, so only first way)
```

## Related Patterns
- Pattern 32: Unbounded Knapsack (dictionary words can be reused)
- Pattern 35: Longest Common Subsequence (string DP)
- Pattern 36: Edit Distance (string transformation)
- Backtracking: Word Search (grid-based word finding)

---

**Next Pattern:** [Pattern 35: Longest Common Subsequence](../Pattern-35-Longest-Common-Subsequence/README.md)
