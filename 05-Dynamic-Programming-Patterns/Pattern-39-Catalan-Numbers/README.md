# Pattern 39: Catalan Numbers

## Overview
Catalan Numbers are a sequence of natural numbers that appear in many counting and combinatorial problems. The nth Catalan number counts specific structures with n elements, such as valid parentheses, binary search trees, and triangulations. This pattern combines recursion with memoization or DP to compute these numbers efficiently.

## Key Characteristics
- **Catalan Formula:** C(n) = C(0)×C(n-1) + C(1)×C(n-2) + ... + C(n-1)×C(0)
- **Closed form:** C(n) = (2n)! / ((n+1)! × n!)
- **Recursive structure:** Build from smaller Catalan numbers
- **Applications:** Binary trees, parentheses, paths, triangulations
- **Time Complexity:** O(n²) with DP
- **Space Complexity:** O(n) for 1D array

## When to Use This Pattern
- Counting valid parentheses sequences
- Counting unique binary search trees
- Counting ways to triangulate polygons
- Counting ways to evaluate expressions
- Any problem with recursive division structure

## Catalan Numbers Sequence
```
n:     0  1  2   3   4    5     6      7       8
C(n):  1  1  2   5  14   42   132    429    1430

Applications:
- C(3) = 5 different BSTs with 3 nodes
- C(3) = 5 valid parentheses with 3 pairs
- C(3) = 5 ways to triangulate a pentagon
```

## DP State Definition and Transitions

### Standard Catalan
```
State: C(n) = nth Catalan number

Transition: C(n) = Σ C(i) × C(n-1-i) for i = 0 to n-1

Intuition: Split into left subtree of size i, right subtree of size n-1-i

Base Case: C(0) = 1
```

### For BST Problems
```
State: dp[i][j] = number of unique BSTs using keys from i to j

Transition: For each k as root in [i,j]:
  dp[i][j] += dp[i][k-1] × dp[k+1][j]

This is Catalan when keys are 1 to n
```

### For Expression Problems
```
State: For each operator position, split expression
Left part × right part combinations
Similar to interval DP with Catalan structure
```

## Template Code

### Computing Catalan Numbers

```python
def catalan_dp(n):
    """
    Compute nth Catalan number using DP
    """
    if n <= 1:
        return 1

    dp = [0] * (n + 1)
    dp[0] = dp[1] = 1

    for i in range(2, n + 1):
        for j in range(i):
            dp[i] += dp[j] * dp[i - 1 - j]

    return dp[n]
```

```java
public int catalan(int n) {
    if (n <= 1) return 1;

    int[] dp = new int[n + 1];
    dp[0] = 1;
    dp[1] = 1;

    for (int i = 2; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            dp[i] += dp[j] * dp[i - 1 - j];
        }
    }

    return dp[n];
}
```

### Using Closed Formula

```python
def catalan_formula(n):
    """
    Compute using closed form formula
    C(n) = (2n)! / ((n+1)! * n!)
    """
    if n <= 1:
        return 1

    result = 1
    for i in range(2, n + 1):
        result = result * (n + i) // i

    return result // (n + 1)
```

## Problems from Spreadsheet

### 1. LC 96: Unique Binary Search Trees
**Difficulty:** Medium

**Problem:** How many structurally unique BSTs can be formed with n nodes (values 1 to n)?

**DP State Definition:**
- `dp[i]` = number of unique BSTs with i nodes
- This is exactly the Catalan number C(i)

**Transition Equation:**
```
dp[n] = Σ dp[i-1] × dp[n-i] for i = 1 to n

For each root i:
- Left subtree has i-1 nodes
- Right subtree has n-i nodes
- Total = combinations of left × combinations of right
```

**Intuition:**
```
For n=3 with values [1,2,3]:
Root 1: left=0 nodes, right=2 nodes → dp[0] × dp[2] = 1 × 2 = 2
Root 2: left=1 node,  right=1 node  → dp[1] × dp[1] = 1 × 1 = 1
Root 3: left=2 nodes, right=0 nodes → dp[2] × dp[0] = 2 × 1 = 2
Total: 2 + 1 + 2 = 5 (Catalan number C(3))
```

**Python Solution:**
```python
def numTrees(n):
    dp = [0] * (n + 1)
    dp[0] = dp[1] = 1

    for nodes in range(2, n + 1):
        for root in range(1, nodes + 1):
            left = root - 1
            right = nodes - root
            dp[nodes] += dp[left] * dp[right]

    return dp[n]
```

**Java Solution:**
```java
public int numTrees(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 1;
    dp[1] = 1;

    for (int nodes = 2; nodes <= n; nodes++) {
        for (int root = 1; root <= nodes; root++) {
            int left = root - 1;
            int right = nodes - root;
            dp[nodes] += dp[left] * dp[right];
        }
    }

    return dp[n];
}
```

**Time Complexity:** O(n²)
**Space Complexity:** O(n)

---

### 2. LC 95: Unique Binary Search Trees II
**Difficulty:** Medium

**Problem:** Generate all structurally unique BSTs with n nodes (values 1 to n).

**Approach:**
- Instead of counting, generate actual trees
- For each possible root, recursively generate left and right subtrees
- Combine all possibilities

**Recursion with Memoization:**
```
For range [start, end]:
  For each root in range:
    Generate all left subtrees [start, root-1]
    Generate all right subtrees [root+1, end]
    Combine root with each (left, right) pair
```

**Python Solution:**
```python
def generateTrees(n):
    if n == 0:
        return []

    def generate(start, end):
        if start > end:
            return [None]

        all_trees = []

        for root_val in range(start, end + 1):
            # Generate all possible left and right subtrees
            left_trees = generate(start, root_val - 1)
            right_trees = generate(root_val + 1, end)

            # Combine each left with each right
            for left in left_trees:
                for right in right_trees:
                    root = TreeNode(root_val)
                    root.left = left
                    root.right = right
                    all_trees.append(root)

        return all_trees

    return generate(1, n)
```

**Java Solution:**
```java
public List<TreeNode> generateTrees(int n) {
    if (n == 0) return new ArrayList<>();
    return generate(1, n);
}

private List<TreeNode> generate(int start, int end) {
    List<TreeNode> allTrees = new ArrayList<>();

    if (start > end) {
        allTrees.add(null);
        return allTrees;
    }

    for (int rootVal = start; rootVal <= end; rootVal++) {
        List<TreeNode> leftTrees = generate(start, rootVal - 1);
        List<TreeNode> rightTrees = generate(rootVal + 1, end);

        for (TreeNode left : leftTrees) {
            for (TreeNode right : rightTrees) {
                TreeNode root = new TreeNode(rootVal);
                root.left = left;
                root.right = right;
                allTrees.add(root);
            }
        }
    }

    return allTrees;
}
```

**Time Complexity:** O(n × C(n)) where C(n) is Catalan number
**Space Complexity:** O(n × C(n))

---

### 3. LC 241: Different Ways to Add Parentheses
**Difficulty:** Medium

**Problem:** Given expression with numbers and operators, return all possible results from different groupings (parentheses).

**Approach:**
- Split expression at each operator
- Recursively solve left and right parts
- Combine results using the operator
- This follows Catalan structure

**Visualization:**
```
Expression: "2-1-1"

Split at first '-': (2) - (1-1)
  Left: [2], Right: [0]
  Result: 2 - 0 = 2

Split at second '-': (2-1) - (1)
  Left: [1], Right: [1]
  Result: 1 - 1 = 0

All results: [0, 2]
```

**Python Solution:**
```python
def diffWaysToCompute(expression):
    memo = {}

    def compute(expr):
        if expr in memo:
            return memo[expr]

        # Base case: pure number
        if expr.isdigit() or (expr[0] == '-' and expr[1:].isdigit()):
            return [int(expr)]

        results = []

        # Try splitting at each operator
        for i, char in enumerate(expr):
            if char in ['+', '-', '*']:
                # Recursively solve left and right parts
                left_results = compute(expr[:i])
                right_results = compute(expr[i+1:])

                # Combine all possibilities
                for left in left_results:
                    for right in right_results:
                        if char == '+':
                            results.append(left + right)
                        elif char == '-':
                            results.append(left - right)
                        else:  # '*'
                            results.append(left * right)

        memo[expr] = results
        return results

    return compute(expression)
```

**Java Solution:**
```java
public List<Integer> diffWaysToCompute(String expression) {
    Map<String, List<Integer>> memo = new HashMap<>();
    return compute(expression, memo);
}

private List<Integer> compute(String expr, Map<String, List<Integer>> memo) {
    if (memo.containsKey(expr)) {
        return memo.get(expr);
    }

    List<Integer> results = new ArrayList<>();

    // Try splitting at each operator
    for (int i = 0; i < expr.length(); i++) {
        char c = expr.charAt(i);

        if (c == '+' || c == '-' || c == '*') {
            List<Integer> left = compute(expr.substring(0, i), memo);
            List<Integer> right = compute(expr.substring(i + 1), memo);

            for (int l : left) {
                for (int r : right) {
                    if (c == '+') {
                        results.add(l + r);
                    } else if (c == '-') {
                        results.add(l - r);
                    } else {
                        results.add(l * r);
                    }
                }
            }
        }
    }

    // Base case: pure number
    if (results.isEmpty()) {
        results.add(Integer.parseInt(expr));
    }

    memo.put(expr, results);
    return results;
}
```

**Time Complexity:** O(n × C(n))
**Space Complexity:** O(n × C(n))

---

## Additional Practice Problems

### 4. LC 22: Generate Parentheses
**Difficulty:** Medium

**Why It's Good Practice:**
- Classic Catalan number application
- Generate all valid n-pair parentheses
- Backtracking with Catalan structure
- Good introduction to the pattern

**Hint:** Use backtracking, track open and close counts

---

### 5. LC 894: All Possible Full Binary Trees
**Difficulty:** Medium

**Why It's Good Practice:**
- Generate all full binary trees with n nodes
- Related to Catalan numbers
- Tree generation problem
- Practice with tree structures

**Hint:** n must be odd for full binary tree

---

### 6. LC 1569: Number of Ways to Reorder Array
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced Catalan application
- Combine with combinatorics
- Challenging counting problem
- Great for mastering pattern

**Hint:** Use BST properties and Catalan structure

---

## Common Pitfalls

1. **Base case:** C(0) = 1 (not 0) - empty tree/sequence is valid
2. **Integer overflow:** Catalan numbers grow exponentially
3. **Range confusion:** Left and right subtree sizes must sum to n-1
4. **Tree generation:** Need to create new TreeNode for each combination
5. **Memoization:** Expression problems benefit greatly from memoization
6. **Operator precedence:** In expression problems, try all split points

## Tips and Tricks

1. **Recognize pattern:** Look for recursive splitting structure
2. **Catalan sequence:** Memorize first few: 1, 1, 2, 5, 14, 42...
3. **BST intuition:** Each root value splits into left and right subtrees
4. **Parentheses:** Number of valid sequences is Catalan
5. **Formula vs DP:** Use formula for single value, DP for multiple
6. **Memoization:** Essential for expression evaluation problems
7. **Tree problems:** Often involve generating all structures
8. **Interval DP relation:** Similar to interval DP with specific structure

## Catalan Number Applications

### Common Problems
```
1. Valid Parentheses: C(n) ways to arrange n pairs
   Example: n=3 → ()()(), ()(()), (())(), (()()), ((()))

2. Binary Search Trees: C(n) unique BSTs with n nodes

3. Triangulation: C(n) ways to triangulate (n+2)-gon

4. Path Counting: C(n) paths in grid staying below diagonal

5. Multiplication Order: C(n) ways to parenthesize n+1 factors

6. Binary Trees: C(n) full binary trees with n+1 leaves
```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Compute Catalan | O(n²) | O(n) | Using DP |
| Using Formula | O(n) | O(1) | Closed form |
| Count BSTs | O(n²) | O(n) | Standard Catalan |
| Generate BSTs | O(n × C(n)) | O(n × C(n)) | Exponential results |
| Add Parentheses | O(n × C(n)) | O(n × C(n)) | With memoization |
| Generate Parentheses | O(4ⁿ/√n) | O(4ⁿ/√n) | Backtracking |

## Catalan Number Visualization

### Computing C(3) = 5
```
C(3) = C(0)×C(2) + C(1)×C(1) + C(2)×C(0)
     = 1×2 + 1×1 + 2×1
     = 2 + 1 + 2
     = 5

BST Structures with 3 nodes:
  1        1          2        3      3
   \        \        / \      /      /
    2        3      1   3    1      2
     \      /                 \    /
      3    2                   2  1

Valid Parentheses with 3 pairs:
()()()  (())()  ()(())  (()())  ((()))
```

### DP Table for Catalan Numbers
```
n:     0  1  2   3   4    5
C(n):  1  1  2   5  14   42

Building C(4):
C(4) = C(0)×C(3) + C(1)×C(2) + C(2)×C(1) + C(3)×C(0)
     = 1×5 + 1×2 + 2×1 + 5×1
     = 5 + 2 + 2 + 5
     = 14
```

### Expression Evaluation Example
```
Expression: "2*3-4*5"

Split at '-':
  Left: "2*3" → [6]
  Right: "4*5" → [20]
  Results: 6-20 = -14

Split at first '*':
  Left: "2" → [2]
  Right: "3-4*5" → ...
    Split at '-': ...
    Split at '*': ...

All possible results from different parenthesizations
```

## Related Patterns
- Pattern 38: Interval DP (similar splitting structure)
- Pattern 30: 1D Array DP (computing sequence)
- Backtracking: For generating all structures
- Tree Recursion: BST generation

---

**Next Pattern:** [Pattern 40: Longest Increasing Subsequence](../Pattern-40-Longest-Increasing-Subsequence/README.md)
