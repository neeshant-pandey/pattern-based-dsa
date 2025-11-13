# Pattern 40: Longest Increasing Subsequence (LIS)

## Overview
The Longest Increasing Subsequence (LIS) pattern finds the longest subsequence where elements are in strictly increasing order. This pattern has two main approaches: O(n²) dynamic programming and O(n log n) using binary search with patience sorting. LIS is fundamental for sequence analysis, scheduling problems, and optimization.

## Key Characteristics
- **State Definition:** `dp[i]` = length of LIS ending at index i
- **Subsequence:** Elements maintain relative order but needn't be contiguous
- **Two approaches:** O(n²) DP or O(n log n) Binary Search
- **Build from previous:** Each element extends previous smaller elements
- **Time Complexity:** O(n²) or O(n log n)
- **Space Complexity:** O(n)

## When to Use This Pattern
- Finding longest increasing/decreasing subsequence
- Russian doll envelopes problem
- Box stacking problems
- Scheduling and ordering problems
- Longest bitonic subsequence
- Number of LIS

## DP State Definition and Transitions

### O(n²) DP Approach
```
State: dp[i] = length of LIS ending at nums[i]

Transition:
  for i in range(n):
    dp[i] = 1  # Single element
    for j in range(i):
      if nums[j] < nums[i]:
        dp[i] = max(dp[i], dp[j] + 1)

Base Case: dp[i] = 1 (each element forms LIS of length 1)
Result: max(dp)
```

### O(n log n) Binary Search Approach
```
Maintain array tails where:
  tails[i] = smallest tail of all increasing subsequences of length i+1

For each number:
  Binary search position in tails
  Update or append to tails

Length of LIS = length of tails array
```

## Template Code

### O(n²) DP Solution

```python
def length_of_lis_dp(nums):
    """
    O(n²) DP approach
    """
    if not nums:
        return 0

    n = len(nums)
    dp = [1] * n

    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)

    return max(dp)
```

```java
public int lengthOfLIS(int[] nums) {
    if (nums.length == 0) return 0;

    int n = nums.length;
    int[] dp = new int[n];
    Arrays.fill(dp, 1);

    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
    }

    return Arrays.stream(dp).max().getAsInt();
}
```

### O(n log n) Binary Search Solution

```python
def length_of_lis_binary_search(nums):
    """
    O(n log n) using binary search
    """
    if not nums:
        return 0

    tails = []

    for num in nums:
        # Binary search for position
        left, right = 0, len(tails)

        while left < right:
            mid = (left + right) // 2
            if tails[mid] < num:
                left = mid + 1
            else:
                right = mid

        # If left == len(tails), append
        if left == len(tails):
            tails.append(num)
        else:
            tails[left] = num

    return len(tails)
```

```java
public int lengthOfLIS(int[] nums) {
    if (nums.length == 0) return 0;

    List<Integer> tails = new ArrayList<>();

    for (int num : nums) {
        int pos = binarySearch(tails, num);

        if (pos == tails.size()) {
            tails.add(num);
        } else {
            tails.set(pos, num);
        }
    }

    return tails.size();
}

private int binarySearch(List<Integer> tails, int target) {
    int left = 0, right = tails.size();

    while (left < right) {
        int mid = left + (right - left) / 2;
        if (tails.get(mid) < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return left;
}
```

## Problems from Spreadsheet

### 1. LC 300: Longest Increasing Subsequence
**Difficulty:** Medium

**Problem:** Find length of longest strictly increasing subsequence.

**DP State Definition:**
- `dp[i]` = LIS length ending at index i

**Transition Equation:**
```
dp[i] = max(dp[i], dp[j] + 1) for all j < i where nums[j] < nums[i]
Base: dp[i] = 1
Result: max(dp)
```

**Example:**
```
nums = [10, 9, 2, 5, 3, 7, 101, 18]

DP table:
Index:  0   1  2  3  4  5   6    7
nums:  10   9  2  5  3  7  101  18
dp:     1   1  1  2  2  3   4    4

LIS: [2, 3, 7, 18] or [2, 3, 7, 101], length = 4
```

**Python Solution (O(n log n)):**
```python
def lengthOfLIS(nums):
    tails = []

    for num in nums:
        left, right = 0, len(tails)

        while left < right:
            mid = (left + right) // 2
            if tails[mid] < num:
                left = mid + 1
            else:
                right = mid

        if left == len(tails):
            tails.append(num)
        else:
            tails[left] = num

    return len(tails)
```

**Java Solution:**
```java
public int lengthOfLIS(int[] nums) {
    List<Integer> tails = new ArrayList<>();

    for (int num : nums) {
        int pos = Collections.binarySearch(tails, num);

        if (pos < 0) {
            pos = -(pos + 1);
        }

        if (pos == tails.size()) {
            tails.add(num);
        } else {
            tails.set(pos, num);
        }
    }

    return tails.size();
}
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(n)

---

### 2. LC 354: Russian Doll Envelopes
**Difficulty:** Hard

**Problem:** Find maximum envelopes you can Russian doll (envelope (w,h) fits in (w',h') if w<w' and h<h').

**Approach:**
1. Sort envelopes by width ascending, height descending (same width)
2. Find LIS on heights
3. Height descending ensures same width doesn't nest

**Why sort height descending?**
```
If two envelopes have same width, can't nest
By sorting height descending, ensures they won't be in same LIS
```

**Python Solution:**
```python
def maxEnvelopes(envelopes):
    # Sort by width asc, height desc
    envelopes.sort(key=lambda x: (x[0], -x[1]))

    # LIS on heights
    heights = [h for w, h in envelopes]

    tails = []
    for h in heights:
        left, right = 0, len(tails)

        while left < right:
            mid = (left + right) // 2
            if tails[mid] < h:
                left = mid + 1
            else:
                right = mid

        if left == len(tails):
            tails.append(h)
        else:
            tails[left] = h

    return len(tails)
```

**Java Solution:**
```java
public int maxEnvelopes(int[][] envelopes) {
    Arrays.sort(envelopes, (a, b) ->
        a[0] == b[0] ? b[1] - a[1] : a[0] - b[0]
    );

    int[] heights = new int[envelopes.length];
    for (int i = 0; i < envelopes.length; i++) {
        heights[i] = envelopes[i][1];
    }

    return lengthOfLIS(heights);
}

private int lengthOfLIS(int[] nums) {
    List<Integer> tails = new ArrayList<>();

    for (int num : nums) {
        int pos = Collections.binarySearch(tails, num);
        if (pos < 0) pos = -(pos + 1);

        if (pos == tails.size()) {
            tails.add(num);
        } else {
            tails.set(pos, num);
        }
    }

    return tails.size();
}
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(n)

---

### 3. LC 1671: Minimum Number of Removals to Make Mountain Array
**Difficulty:** Hard

**Problem:** Find minimum removals to make mountain array (increasing then decreasing).

**Approach:**
1. Compute LIS from left for each position
2. Compute LIS from right (LDS) for each position
3. For each peak, mountain length = lis[i] + lds[i] - 1
4. Removals = n - max_mountain_length

**Mountain Array:**
```
Valid: [1, 3, 5, 4, 2] (peak at 5)
Invalid: [1, 2, 3] (only increasing)
Invalid: [3, 2, 1] (only decreasing)
```

**Python Solution:**
```python
def minimumMountainRemovals(nums):
    n = len(nums)

    # LIS from left
    lis = [1] * n
    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                lis[i] = max(lis[i], lis[j] + 1)

    # LDS from right (LIS in reverse)
    lds = [1] * n
    for i in range(n - 2, -1, -1):
        for j in range(i + 1, n):
            if nums[j] < nums[i]:
                lds[i] = max(lds[i], lds[j] + 1)

    # Find maximum mountain
    max_mountain = 0
    for i in range(1, n - 1):
        if lis[i] > 1 and lds[i] > 1:  # Valid peak
            max_mountain = max(max_mountain, lis[i] + lds[i] - 1)

    return n - max_mountain
```

**Java Solution:**
```java
public int minimumMountainRemovals(int[] nums) {
    int n = nums.length;

    int[] lis = new int[n];
    Arrays.fill(lis, 1);
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                lis[i] = Math.max(lis[i], lis[j] + 1);
            }
        }
    }

    int[] lds = new int[n];
    Arrays.fill(lds, 1);
    for (int i = n - 2; i >= 0; i--) {
        for (int j = i + 1; j < n; j++) {
            if (nums[j] < nums[i]) {
                lds[i] = Math.max(lds[i], lds[j] + 1);
            }
        }
    }

    int maxMountain = 0;
    for (int i = 1; i < n - 1; i++) {
        if (lis[i] > 1 && lds[i] > 1) {
            maxMountain = Math.max(maxMountain, lis[i] + lds[i] - 1);
        }
    }

    return n - maxMountain;
}
```

**Time Complexity:** O(n²)
**Space Complexity:** O(n)

---

### 4. LC 2407: Longest Increasing Subsequence II
**Difficulty:** Hard

**Problem:** Find LIS where difference between consecutive elements is at most k.

**Approach:**
- Can't use standard LIS
- Use segment tree or similar to query max in range [num-k, num-1]
- For each number, find max LIS ending in range, add 1

**Python Solution (Segment Tree):**
```python
def lengthOfLIS(nums, k):
    max_val = max(nums)

    class SegmentTree:
        def __init__(self, n):
            self.n = n
            self.tree = [0] * (4 * n)

        def update(self, v, tl, tr, pos, val):
            if tl == tr:
                self.tree[v] = val
            else:
                tm = (tl + tr) // 2
                if pos <= tm:
                    self.update(2*v, tl, tm, pos, val)
                else:
                    self.update(2*v+1, tm+1, tr, pos, val)
                self.tree[v] = max(self.tree[2*v], self.tree[2*v+1])

        def query(self, v, tl, tr, l, r):
            if l > r:
                return 0
            if l == tl and r == tr:
                return self.tree[v]
            tm = (tl + tr) // 2
            return max(
                self.query(2*v, tl, tm, l, min(r, tm)),
                self.query(2*v+1, tm+1, tr, max(l, tm+1), r)
            )

    seg = SegmentTree(max_val + 1)
    result = 0

    for num in nums:
        left = max(1, num - k)
        right = num - 1
        max_len = seg.query(1, 1, max_val, left, right)

        new_len = max_len + 1
        seg.update(1, 1, max_val, num, new_len)
        result = max(result, new_len)

    return result
```

**Time Complexity:** O(n log m) where m = max(nums)
**Space Complexity:** O(m)

---

## Additional Practice Problems

### 5. LC 673: Number of Longest Increasing Subsequence
**Difficulty:** Medium

**Why It's Good Practice:**
- Count number of LIS, not just length
- Track both length and count
- Good for understanding LIS variations
- Practice with DP state extensions

**Hint:** `dp[i]` = (length, count) of LIS ending at i

---

### 6. LC 646: Maximum Length of Pair Chain
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar to LIS but with intervals
- Can sort and use greedy or DP
- Good for comparing approaches
- Practice with interval problems

**Hint:** Sort by end time, use greedy or LIS

---

### 7. LC 334: Increasing Triplet Subsequence
**Difficulty:** Medium

**Why It's Good Practice:**
- Simplified LIS (only need length 3)
- Can optimize to O(n) time O(1) space
- Good for understanding LIS optimization
- Common interview question

**Hint:** Track two smallest values seen so far

---

## Common Pitfalls

1. **Strictly vs non-strictly:** Usually strictly increasing (nums[j] < nums[i])
2. **Initial dp values:** Each element forms LIS of length 1
3. **Result:** max(dp), not dp[n-1] (LIS might not end at last element)
4. **Binary search:** Finding position to insert/replace, not exact match
5. **Tails array:** Maintains potential tails, not actual LIS
6. **2D problems:** Sort first dimension, LIS on second

## Tips and Tricks

1. **Two approaches:** Know both O(n²) DP and O(n log n) binary search
2. **When to use which:**
   - Need actual LIS → O(n²) easier to reconstruct
   - Only need length → O(n log n) faster
3. **Binary search intuition:** Maintain smallest tail for each length
4. **2D extension:** Sort one dimension, LIS on other (Russian dolls)
5. **Longest decreasing:** Reverse array or change comparison
6. **Mountain array:** LIS from left + LDS from right
7. **With constraints:** May need segment tree or other structures
8. **Count LIS:** Track count alongside length

## Binary Search Approach Explained

### Why it works:
```
tails[i] = smallest tail of all increasing subsequences of length i+1

Example: [10, 9, 2, 5, 3, 7, 101, 18]

After 10: tails = [10]
After 9:  tails = [9]  (replace 10, same length but smaller tail)
After 2:  tails = [2]  (replace 9)
After 5:  tails = [2, 5]  (extend, now have length 2)
After 3:  tails = [2, 3]  (replace 5, same length but better tail)
After 7:  tails = [2, 3, 7]  (extend)
After 101: tails = [2, 3, 7, 101]  (extend)
After 18: tails = [2, 3, 7, 18]  (replace 101)

Result: len(tails) = 4
```

### Why smaller tail is better:
```
Having smaller tail allows more future numbers to extend the sequence
tails = [2, 3, 7] is better than [2, 5, 7]
More numbers can be > 3 and < next value
```

## Complexity Analysis Summary

| Problem | Time | Space | Approach |
|---------|------|-------|----------|
| LIS (DP) | O(n²) | O(n) | Standard DP |
| LIS (Binary Search) | O(n log n) | O(n) | Patience sorting |
| Russian Dolls | O(n log n) | O(n) | Sort + LIS |
| Mountain Array | O(n²) | O(n) | LIS + LDS |
| LIS with constraint k | O(n log m) | O(m) | Segment tree |
| Number of LIS | O(n²) | O(n) | DP with count |

## Related Patterns
- Pattern 35: Longest Common Subsequence (2D string DP)
- Pattern 32: Unbounded Knapsack (different subsequence)
- Binary Search: For O(n log n) optimization
- Greedy: Interval scheduling similar to pair chain

---

**Next Pattern:** [Pattern 41: Stock Problems](../Pattern-41-Stock-Problems/README.md)
