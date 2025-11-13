# Pattern 65: Monotonic Stack

## Overview
The Monotonic Stack pattern maintains elements in either strictly increasing or decreasing order. This powerful technique efficiently solves problems involving finding next/previous greater/smaller elements, temperature spans, stock spans, and histogram-related problems. The key insight is maintaining the monotonic property by popping elements that violate it.

## Key Characteristics
- Stack maintains monotonic order (increasing or decreasing)
- Pop elements that violate monotonic property
- Each element pushed and popped at most once
- Time Complexity: O(n) - amortized constant per element
- Space Complexity: O(n) - worst case all elements in stack
- Typically stores indices rather than values for easier calculation

## When to Use This Pattern
- Finding next greater/smaller element
- Finding previous greater/smaller element
- Stock span problems
- Temperature problems
- Histogram and rectangle problems
- Problems asking for "nearest larger/smaller"
- When you need to track elements in sorted order while iterating

## Template Code

```python
def next_greater_element(nums):
    """
    Template for finding next greater element for each position
    Uses decreasing monotonic stack
    """
    n = len(nums)
    result = [-1] * n
    stack = []  # Store indices

    for i in range(n):
        # Pop elements smaller than current (maintain decreasing order)
        while stack and nums[stack[-1]] < nums[i]:
            idx = stack.pop()
            result[idx] = nums[i]  # Current element is next greater

        stack.append(i)

    return result

def next_smaller_element(nums):
    """
    Template for finding next smaller element
    Uses increasing monotonic stack
    """
    n = len(nums)
    result = [-1] * n
    stack = []

    for i in range(n):
        # Pop elements greater than current (maintain increasing order)
        while stack and nums[stack[-1]] > nums[i]:
            idx = stack.pop()
            result[idx] = nums[i]

        stack.append(i)

    return result

def previous_greater_element(nums):
    """
    Template for finding previous greater element
    Uses decreasing monotonic stack
    """
    n = len(nums)
    result = [-1] * n
    stack = []

    for i in range(n):
        # Pop elements smaller or equal to current
        while stack and nums[stack[-1]] <= nums[i]:
            stack.pop()

        # Top of stack is previous greater
        if stack:
            result[i] = nums[stack[-1]]

        stack.append(i)

    return result
```

```java
class Solution {
    public int[] nextGreaterElement(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        Arrays.fill(result, -1);
        Stack<Integer> stack = new Stack<>();

        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
                result[stack.pop()] = nums[i];
            }
            stack.push(i);
        }

        return result;
    }
}
```

## Visual Representation

```
Finding Next Greater Element for [2, 1, 2, 4, 3]

Stack maintains decreasing order (top to bottom)

i=0, num=2:
  Stack: [0] (values: [2])
  Result: [-1, -1, -1, -1, -1]

i=1, num=1:
  2 > 1, no pop needed
  Stack: [0, 1] (values: [2, 1])
  Result: [-1, -1, -1, -1, -1]

i=2, num=2:
  Pop 1 (nums[1]=1 < 2), result[1] = 2
  2 == 2, no more pops
  Stack: [0, 2] (values: [2, 2])
  Result: [-1, 2, -1, -1, -1]

i=3, num=4:
  Pop 2 (nums[2]=2 < 4), result[2] = 4
  Pop 2 (nums[0]=2 < 4), result[0] = 4
  Stack: [3] (values: [4])
  Result: [4, 2, 4, -1, -1]

i=4, num=3:
  4 > 3, no pop needed
  Stack: [3, 4] (values: [4, 3])
  Result: [4, 2, 4, -1, -1]

Final: [4, 2, 4, -1, -1]
```

## Problems from Spreadsheet

### 1. LC 402: Remove K Digits
**Difficulty:** Medium

**Problem:** Given string num representing non-negative integer and an integer k, remove k digits to make the number smallest possible.

**Approach:**
- Use monotonic increasing stack to keep smallest digits
- Pop digits greater than current digit (up to k pops)
- Build result from stack
- Handle edge cases: leading zeros, removing all digits

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def removeKdigits(num, k):
    stack = []

    for digit in num:
        # Remove larger digits to keep number small
        while stack and k > 0 and stack[-1] > digit:
            stack.pop()
            k -= 1

        stack.append(digit)

    # Remove remaining k digits from end
    if k > 0:
        stack = stack[:-k]

    # Build result and remove leading zeros
    result = ''.join(stack).lstrip('0')

    return result if result else '0'
```

**Java Solution:**
```java
public String removeKdigits(String num, int k) {
    Stack<Character> stack = new Stack<>();

    for (char digit : num.toCharArray()) {
        while (!stack.isEmpty() && k > 0 && stack.peek() > digit) {
            stack.pop();
            k--;
        }
        stack.push(digit);
    }

    // Remove remaining k digits
    while (k > 0) {
        stack.pop();
        k--;
    }

    // Build result
    StringBuilder result = new StringBuilder();
    while (!stack.isEmpty()) {
        result.append(stack.pop());
    }
    result.reverse();

    // Remove leading zeros
    while (result.length() > 1 && result.charAt(0) == '0') {
        result.deleteCharAt(0);
    }

    return result.length() == 0 ? "0" : result.toString();
}
```

---

### 2. LC 496: Next Greater Element I
**Difficulty:** Easy

**Problem:** Given two arrays nums1 and nums2 where nums1 is subset of nums2, find next greater element for each element in nums1.

**Approach:**
- Use monotonic stack to find next greater for all elements in nums2
- Store results in hashmap
- Look up results for nums1 elements

**Time Complexity:** O(n + m)
**Space Complexity:** O(n)

**Code:**
```python
def nextGreaterElement(nums1, nums2):
    # Build next greater map for nums2
    next_greater = {}
    stack = []

    for num in nums2:
        while stack and stack[-1] < num:
            next_greater[stack.pop()] = num
        stack.append(num)

    # Elements still in stack have no next greater
    while stack:
        next_greater[stack.pop()] = -1

    # Build result for nums1
    return [next_greater[num] for num in nums1]
```

**Java Solution:**
```java
public int[] nextGreaterElement(int[] nums1, int[] nums2) {
    Map<Integer, Integer> nextGreater = new HashMap<>();
    Stack<Integer> stack = new Stack<>();

    for (int num : nums2) {
        while (!stack.isEmpty() && stack.peek() < num) {
            nextGreater.put(stack.pop(), num);
        }
        stack.push(num);
    }

    int[] result = new int[nums1.length];
    for (int i = 0; i < nums1.length; i++) {
        result[i] = nextGreater.getOrDefault(nums1[i], -1);
    }

    return result;
}
```

---

### 3. LC 503: Next Greater Element II
**Difficulty:** Medium

**Problem:** Find next greater element for each element in circular array.

**Approach:**
- Circular array: iterate twice (or use modulo)
- Use monotonic decreasing stack
- First pass finds next greater in same direction
- Second pass handles wrap-around

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def nextGreaterElements(nums):
    n = len(nums)
    result = [-1] * n
    stack = []

    # Iterate twice for circular array
    for i in range(2 * n):
        idx = i % n

        while stack and nums[stack[-1]] < nums[idx]:
            result[stack.pop()] = nums[idx]

        # Only push indices in first iteration
        if i < n:
            stack.append(idx)

    return result
```

**Java Solution:**
```java
public int[] nextGreaterElements(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Stack<Integer> stack = new Stack<>();

    for (int i = 0; i < 2 * n; i++) {
        int idx = i % n;

        while (!stack.isEmpty() && nums[stack.peek()] < nums[idx]) {
            result[stack.pop()] = nums[idx];
        }

        if (i < n) {
            stack.push(idx);
        }
    }

    return result;
}
```

---

### 4. LC 739: Daily Temperatures
**Difficulty:** Medium

**Problem:** Given array of daily temperatures, return array answer where answer[i] is number of days until warmer temperature.

**Approach:**
- Classic next greater element problem
- Use monotonic decreasing stack
- Store indices and calculate day difference
- Stack maintains indices of temperatures waiting for warmer day

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def dailyTemperatures(temperatures):
    n = len(temperatures)
    result = [0] * n
    stack = []  # Store indices

    for i in range(n):
        # Find all days that have current temp as next warmer
        while stack and temperatures[stack[-1]] < temperatures[i]:
            prev_idx = stack.pop()
            result[prev_idx] = i - prev_idx

        stack.append(i)

    return result
```

**Java Solution:**
```java
public int[] dailyTemperatures(int[] temperatures) {
    int n = temperatures.length;
    int[] result = new int[n];
    Stack<Integer> stack = new Stack<>();

    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() &&
               temperatures[stack.peek()] < temperatures[i]) {
            int prevIdx = stack.pop();
            result[prevIdx] = i - prevIdx;
        }
        stack.push(i);
    }

    return result;
}
```

---

### 5. LC 901: Online Stock Span
**Difficulty:** Medium

**Problem:** Design algorithm to calculate stock price span - number of consecutive days with price less than or equal to today's price.

**Approach:**
- Use monotonic decreasing stack
- Store (price, span) pairs
- Pop prices less than or equal to current
- Sum spans of popped elements + 1

**Time Complexity:** O(1) amortized per next() call
**Space Complexity:** O(n)

**Code:**
```python
class StockSpanner:
    def __init__(self):
        self.stack = []  # (price, span)

    def next(self, price):
        span = 1

        # Pop prices less than or equal to current
        while self.stack and self.stack[-1][0] <= price:
            prev_price, prev_span = self.stack.pop()
            span += prev_span

        self.stack.append((price, span))
        return span
```

**Java Solution:**
```java
class StockSpanner {
    private Stack<int[]> stack;  // [price, span]

    public StockSpanner() {
        stack = new Stack<>();
    }

    public int next(int price) {
        int span = 1;

        while (!stack.isEmpty() && stack.peek()[0] <= price) {
            span += stack.pop()[1];
        }

        stack.push(new int[]{price, span});
        return span;
    }
}
```

---

### 6. LC 907: Sum of Subarray Minimums
**Difficulty:** Medium

**Problem:** Find sum of minimum element in every subarray.

**Approach:**
- For each element, find how many subarrays have it as minimum
- Use monotonic increasing stack to find previous and next smaller
- Count subarrays = (i - prev_smaller) * (next_smaller - i)
- Multiply by element value and sum

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def sumSubarrayMins(arr):
    MOD = 10**9 + 7
    n = len(arr)

    # Find previous smaller element index
    prev_smaller = [-1] * n
    stack = []
    for i in range(n):
        while stack and arr[stack[-1]] > arr[i]:
            stack.pop()
        prev_smaller[i] = stack[-1] if stack else -1
        stack.append(i)

    # Find next smaller element index
    next_smaller = [n] * n
    stack = []
    for i in range(n-1, -1, -1):
        while stack and arr[stack[-1]] >= arr[i]:
            stack.pop()
        next_smaller[i] = stack[-1] if stack else n
        stack.append(i)

    # Calculate sum
    result = 0
    for i in range(n):
        left_count = i - prev_smaller[i]
        right_count = next_smaller[i] - i
        result = (result + arr[i] * left_count * right_count) % MOD

    return result
```

**Java Solution:**
```java
public int sumSubarrayMins(int[] arr) {
    int MOD = 1_000_000_007;
    int n = arr.length;

    // Previous smaller
    int[] prevSmaller = new int[n];
    Stack<Integer> stack = new Stack<>();
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && arr[stack.peek()] > arr[i]) {
            stack.pop();
        }
        prevSmaller[i] = stack.isEmpty() ? -1 : stack.peek();
        stack.push(i);
    }

    // Next smaller
    int[] nextSmaller = new int[n];
    stack.clear();
    for (int i = n - 1; i >= 0; i--) {
        while (!stack.isEmpty() && arr[stack.peek()] >= arr[i]) {
            stack.pop();
        }
        nextSmaller[i] = stack.isEmpty() ? n : stack.peek();
        stack.push(i);
    }

    long result = 0;
    for (int i = 0; i < n; i++) {
        long leftCount = i - prevSmaller[i];
        long rightCount = nextSmaller[i] - i;
        result = (result + arr[i] * leftCount * rightCount) % MOD;
    }

    return (int) result;
}
```

---

### 7. LC 962: Maximum Width Ramp
**Difficulty:** Medium

**Problem:** Given array nums, a ramp is pair (i, j) where i < j and nums[i] <= nums[j]. Find maximum j - i.

**Approach:**
- Build monotonic decreasing stack of indices (potential left endpoints)
- Traverse from right to find maximum width for each potential ramp
- Stack contains decreasing values, so any j can match with leftmost valid i

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def maxWidthRamp(nums):
    n = len(nums)
    stack = []

    # Build decreasing stack (potential left endpoints)
    for i in range(n):
        if not stack or nums[stack[-1]] > nums[i]:
            stack.append(i)

    max_width = 0

    # Traverse from right to find maximum width
    for j in range(n - 1, -1, -1):
        while stack and nums[stack[-1]] <= nums[j]:
            i = stack.pop()
            max_width = max(max_width, j - i)

    return max_width
```

**Java Solution:**
```java
public int maxWidthRamp(int[] nums) {
    int n = nums.length;
    Stack<Integer> stack = new Stack<>();

    // Build decreasing stack
    for (int i = 0; i < n; i++) {
        if (stack.isEmpty() || nums[stack.peek()] > nums[i]) {
            stack.push(i);
        }
    }

    int maxWidth = 0;
    for (int j = n - 1; j >= 0; j--) {
        while (!stack.isEmpty() && nums[stack.peek()] <= nums[j]) {
            maxWidth = Math.max(maxWidth, j - stack.pop());
        }
    }

    return maxWidth;
}
```

---

### 8. LC 1475: Final Prices With a Special Discount in a Shop
**Difficulty:** Easy

**Problem:** Find final prices where discount is first price to the right that is less than or equal to current price.

**Approach:**
- Next smaller or equal element problem
- Use monotonic increasing stack
- Pop elements greater than current (they get discount from current)

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def finalPrices(prices):
    result = prices.copy()
    stack = []

    for i in range(len(prices)):
        # Pop prices that get discount from current price
        while stack and prices[stack[-1]] >= prices[i]:
            idx = stack.pop()
            result[idx] = prices[idx] - prices[i]

        stack.append(i)

    return result
```

**Java Solution:**
```java
public int[] finalPrices(int[] prices) {
    int n = prices.length;
    int[] result = prices.clone();
    Stack<Integer> stack = new Stack<>();

    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && prices[stack.peek()] >= prices[i]) {
            int idx = stack.pop();
            result[idx] = prices[idx] - prices[i];
        }
        stack.push(i);
    }

    return result;
}
```

---

### 9. LC 1673: Find the Most Competitive Subsequence
**Difficulty:** Medium

**Problem:** Given array nums and integer k, return most competitive subsequence of size k.

**Approach:**
- Use monotonic increasing stack
- Remove larger elements if we have budget (n - k removals)
- Similar to remove k digits but maintain k elements
- Ensure we keep enough elements for final size

**Time Complexity:** O(n)
**Space Complexity:** O(k)

**Code:**
```python
def mostCompetitive(nums, k):
    stack = []
    to_remove = len(nums) - k

    for i, num in enumerate(nums):
        # Remove larger elements to keep sequence small
        while stack and stack[-1] > num and to_remove > 0:
            stack.pop()
            to_remove -= 1

        stack.append(num)

    # Return first k elements
    return stack[:k]
```

**Java Solution:**
```java
public int[] mostCompetitive(int[] nums, int k) {
    Stack<Integer> stack = new Stack<>();
    int toRemove = nums.length - k;

    for (int num : nums) {
        while (!stack.isEmpty() && stack.peek() > num && toRemove > 0) {
            stack.pop();
            toRemove--;
        }
        stack.push(num);
    }

    int[] result = new int[k];
    for (int i = k - 1; i >= 0; i--) {
        result[i] = stack.pop();
    }

    return result;
}
```

---

## Additional Practice Problems

### 10. LC 1019: Next Greater Node In Linked List
**Difficulty:** Medium

**Why It's Good Practice:**
- Applies monotonic stack to linked list instead of array
- Good for understanding pattern in different data structure
- Requires converting linked list values to array or two-pass

**Code:**
```python
def nextLargerNodes(head):
    # Convert to array
    nums = []
    while head:
        nums.append(head.val)
        head = head.next

    # Apply monotonic stack
    n = len(nums)
    result = [0] * n
    stack = []

    for i in range(n):
        while stack and nums[stack[-1]] < nums[i]:
            result[stack.pop()] = nums[i]
        stack.append(i)

    return result
```

---

### 11. LC 581: Shortest Unsorted Continuous Subarray
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses monotonic stack to find boundaries
- Find leftmost position where monotonic increasing breaks
- Find rightmost position where monotonic decreasing breaks
- Alternative to sorting-based approach

**Code:**
```python
def findUnsortedSubarray(nums):
    n = len(nums)
    left, right = n, 0
    stack = []

    # Find left boundary (where increasing order breaks)
    for i in range(n):
        while stack and nums[stack[-1]] > nums[i]:
            left = min(left, stack.pop())
        stack.append(i)

    stack.clear()

    # Find right boundary (where decreasing order breaks)
    for i in range(n - 1, -1, -1):
        while stack and nums[stack[-1]] < nums[i]:
            right = max(right, stack.pop())
        stack.append(i)

    return max(0, right - left + 1)
```

---

### 12. LC 2104: Sum of Subarray Ranges
**Difficulty:** Medium

**Why It's Good Practice:**
- Extension of LC 907 (sum of minimums)
- Calculate sum of (max - min) for all subarrays
- Uses monotonic stack to find both min and max contributions
- Good for understanding dual monotonic stack approach

**Code:**
```python
def subArrayRanges(nums):
    def sum_with_mins():
        result = 0
        stack = []
        for i in range(len(nums) + 1):
            while stack and (i == len(nums) or nums[stack[-1]] > nums[i]):
                mid = stack.pop()
                left = stack[-1] if stack else -1
                right = i
                result += nums[mid] * (mid - left) * (right - mid)
            stack.append(i)
        return result

    def sum_with_maxs():
        result = 0
        stack = []
        for i in range(len(nums) + 1):
            while stack and (i == len(nums) or nums[stack[-1]] < nums[i]):
                mid = stack.pop()
                left = stack[-1] if stack else -1
                right = i
                result += nums[mid] * (mid - left) * (right - mid)
            stack.append(i)
        return result

    return sum_with_maxs() - sum_with_mins()
```

---

## Common Pitfalls

1. **Wrong monotonic order:**
   - For next greater: use decreasing stack
   - For next smaller: use increasing stack
   ```python
   # Next greater - pop smaller elements
   while stack and nums[stack[-1]] < nums[i]:
       stack.pop()
   ```

2. **Storing values instead of indices:**
   - Indices allow calculating distances and positions
   ```python
   stack.append(i)  # Store index, not nums[i]
   ```

3. **Forgetting circular array handling:**
   - Iterate twice for circular array
   ```python
   for i in range(2 * n):
       idx = i % n
   ```

4. **Not handling equal values correctly:**
   - Use `<=` or `>=` based on problem requirements
   ```python
   # Including equals vs excluding
   while stack and nums[stack[-1]] <= nums[i]:  # vs <
   ```

5. **Off-by-one in range calculations:**
   - Be careful with inclusive/exclusive boundaries
   ```python
   count = (i - prev_smaller[i]) * (next_smaller[i] - i)
   ```

## Tips and Tricks

1. **Choose correct monotonic order:**
   ```python
   # Next/Previous Greater → Decreasing stack
   # Next/Previous Smaller → Increasing stack
   ```

2. **Always store indices:**
   ```python
   stack.append(i)  # Not nums[i]
   # Allows: result[idx] = i - idx
   ```

3. **Template for contribution problems:**
   ```python
   # For each element as min/max:
   left_count = i - prev_bound[i]
   right_count = next_bound[i] - i
   contribution = nums[i] * left_count * right_count
   ```

4. **Circular array trick:**
   ```python
   for i in range(2 * n):
       idx = i % n
       if i < n:
           stack.append(idx)
   ```

5. **Building result during iteration:**
   ```python
   while stack and condition:
       idx = stack.pop()
       result[idx] = calculate_answer(i, idx)
   stack.append(i)
   ```

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Next Greater Element | O(n) | O(n) | Each element pushed/popped once |
| Daily Temperatures | O(n) | O(n) | Amortized O(1) per element |
| Stock Span | O(1) amortized | O(n) | Per next() call |
| Sum of Subarray Mins | O(n) | O(n) | Two passes with stacks |
| Maximum Width Ramp | O(n) | O(n) | Build stack + scan from right |
| Remove K Digits | O(n) | O(n) | At most k pops total |

## Related Patterns
- Pattern 64: Parentheses Matching (basic stack usage)
- Pattern 69: Largest Rectangle (uses monotonic stack)
- Pattern 10: Monotonic Queue (similar concept with deque)

---

**Previous Pattern:** [Pattern 64: Parentheses Matching](../Pattern-64-Parentheses-Matching/README.md)
**Next Pattern:** [Pattern 66: Expression Evaluation](../Pattern-66-Expression-Evaluation/README.md)
