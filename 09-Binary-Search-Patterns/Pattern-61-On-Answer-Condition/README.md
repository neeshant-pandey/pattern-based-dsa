# Pattern 61: Binary Search on Answer/Condition Space

## Overview
Binary Search on Answer Space (also called "Binary Search the Answer") is a powerful technique where we binary search on the potential answer values rather than on array indices. We define a search range [min_answer, max_answer] and check if each candidate answer satisfies the problem's conditions. This pattern is ideal for optimization problems with monotonic properties.

## Key Characteristics
- Search on answer range, not array indices
- Need to define minimum and maximum possible answers
- Requires a feasibility/validation function: "Can we achieve this answer?"
- Works when answer space has monotonic property (if X works, X+1 works OR if X works, X-1 works)
- Time Complexity: O(log(max-min) × validation_time)
- Space Complexity: Usually O(1) for validation

## When to Use This Pattern
- Problem asks for "minimum value such that condition is true"
- Problem asks for "maximum value such that condition is true"
- Keywords: "minimize the maximum", "maximize the minimum"
- Greedy validation function exists
- Answer has upper and lower bounds
- Checking if answer X is valid is easier than finding optimal X

## Template Code

```python
def binary_search_on_answer(arr, condition_param):
    """
    Template for binary search on answer space
    Finding MINIMUM value that satisfies condition
    """
    def is_valid(mid):
        """
        Validation function: Can we achieve answer = mid?
        This function must be implemented based on problem
        Returns True if mid is feasible, False otherwise
        """
        # Problem-specific logic here
        # Usually involves greedy approach or simulation
        pass

    # BOUNDARY: Define search range for answer
    left = 0  # Minimum possible answer
    right = float('inf')  # Maximum possible answer (or some large number)

    # For finding minimum answer that satisfies condition
    result = right
    while left <= right:
        mid = left + (right - left) // 2

        if is_valid(mid):
            # mid works, try to find smaller answer
            result = mid
            right = mid - 1  # BOUNDARY: search smaller values
        else:
            # mid doesn't work, need larger answer
            left = mid + 1   # BOUNDARY: search larger values

    return result

def binary_search_maximum_answer(arr, condition_param):
    """
    Template for finding MAXIMUM value that satisfies condition
    """
    def is_valid(mid):
        # Returns True if mid is feasible
        pass

    left = 0
    right = float('inf')

    result = left
    while left <= right:
        mid = left + (right - left) // 2

        if is_valid(mid):
            # mid works, try to find larger answer
            result = mid
            left = mid + 1   # BOUNDARY: search larger values
        else:
            # mid doesn't work, need smaller answer
            right = mid - 1  # BOUNDARY: search smaller values

    return result
```

```java
class Solution {
    public int binarySearchOnAnswer(int[] arr, int conditionParam) {
        int left = 0;  // Minimum possible answer
        int right = Integer.MAX_VALUE;  // Maximum possible answer
        int result = right;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (isValid(mid, arr, conditionParam)) {
                result = mid;
                right = mid - 1;  // Try smaller
            } else {
                left = mid + 1;   // Need larger
            }
        }

        return result;
    }

    private boolean isValid(int mid, int[] arr, int conditionParam) {
        // Validation logic here
        // Returns true if mid is feasible answer
        return false;
    }
}
```

## Visual Representation

```
Problem: Minimize maximum subarray sum when splitting into k subarrays

Array: [7,2,5,10,8], k=2
Answer space: [10, 32]  (min=max_element, max=total_sum)

Can we split into k=2 subarrays with max sum ≤ mid?

mid=10: [7,2] [5,10,8] → max=23 > 10 ✗
mid=18: [7,2,5] [10,8] → max=18 ≤ 18 ✓ (valid, try smaller)
mid=14: [7,2,5] [10,8] → max=18 > 14 ✗
mid=16: [7,2,5] [10,8] → max=18 > 16 ✗
mid=17: [7,2,5] [10,8] → max=18 > 17 ✗

Answer: 18

Binary Search Process:
[10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, ..., 32]
                                    ↑
                              First valid answer
```

## Problems from Spreadsheet

### 1. LC 875: Koko Eating Bananas
**Difficulty:** Medium

**Problem:** Find minimum eating speed k such that Koko can eat all bananas within h hours.

**Approach:**
- Answer space: [1, max(piles)]
- Validation: Can Koko finish with speed k in h hours?
- For each pile, time needed = ceil(pile / k)
- Binary search to find minimum valid k

**Time Complexity:** O(n × log(max_pile))
**Space Complexity:** O(1)

**Code:**
```python
def minEatingSpeed(piles, h):
    def can_finish(speed):
        hours = 0
        for pile in piles:
            hours += (pile + speed - 1) // speed  # Ceiling division
        return hours <= h

    left, right = 1, max(piles)

    while left < right:
        mid = left + (right - left) // 2
        if can_finish(mid):
            right = mid  # Try smaller speed
        else:
            left = mid + 1  # Need faster speed

    return left
```

---

### 2. LC 410: Split Array Largest Sum
**Difficulty:** Hard

**Problem:** Split array into k non-empty subarrays to minimize the largest sum among subarrays.

**Approach:**
- Answer space: [max(nums), sum(nums)]
- Validation: Can we split into ≤ k subarrays with each sum ≤ mid?
- Greedy: Add elements to current subarray while sum ≤ mid
- Count subarrays needed

**Time Complexity:** O(n × log(sum))
**Space Complexity:** O(1)

**Code:**
```python
def splitArray(nums, k):
    def can_split(max_sum):
        subarrays = 1
        current_sum = 0

        for num in nums:
            if current_sum + num > max_sum:
                subarrays += 1
                current_sum = num
                if subarrays > k:
                    return False
            else:
                current_sum += num

        return True

    left = max(nums)  # At least the largest element
    right = sum(nums)  # At most the entire sum

    while left < right:
        mid = left + (right - left) // 2
        if can_split(mid):
            right = mid  # Try smaller maximum
        else:
            left = mid + 1

    return left
```

---

### 3. LC 774: Minimize Max Distance to Gas Station
**Difficulty:** Hard

**Problem:** Add k gas stations to minimize maximum distance between adjacent stations.

**Approach:**
- Answer space: [0, max_distance]
- Validation: Can we achieve max distance ≤ mid with k stations?
- For each gap, calculate how many stations needed: floor(gap / mid)
- Binary search with floating point precision

**Time Complexity:** O(n × log(max_distance / precision))
**Space Complexity:** O(1)

**Code:**
```python
def minmaxGasDist(stations, k):
    def is_possible(max_dist):
        count = 0
        for i in range(len(stations) - 1):
            gap = stations[i + 1] - stations[i]
            count += int(gap / max_dist)
        return count <= k

    left = 0
    right = stations[-1] - stations[0]

    while right - left > 1e-6:  # Precision for floating point
        mid = (left + right) / 2
        if is_possible(mid):
            right = mid
        else:
            left = mid

    return left
```

---

### 4. LC 1011: Capacity To Ship Packages Within D Days
**Difficulty:** Medium

**Problem:** Find minimum ship capacity to ship all packages within d days.

**Approach:**
- Answer space: [max(weights), sum(weights)]
- Validation: Can ship all packages in d days with capacity mid?
- Greedy: Load packages until capacity reached, start new day
- Count days needed

**Time Complexity:** O(n × log(sum))
**Space Complexity:** O(1)

**Code:**
```python
def shipWithinDays(weights, days):
    def can_ship(capacity):
        day_count = 1
        current_weight = 0

        for weight in weights:
            if current_weight + weight > capacity:
                day_count += 1
                current_weight = weight
                if day_count > days:
                    return False
            else:
                current_weight += weight

        return True

    left = max(weights)  # At least largest package
    right = sum(weights)  # At most all packages

    while left < right:
        mid = left + (right - left) // 2
        if can_ship(mid):
            right = mid
        else:
            left = mid + 1

    return left
```

---

### 5. LC 1482: Minimum Number of Days to Make m Bouquets
**Difficulty:** Medium

**Problem:** Find minimum days to wait to make m bouquets, each needs k adjacent bloomed flowers.

**Approach:**
- Answer space: [min(bloomDay), max(bloomDay)]
- Validation: Can make m bouquets by day mid?
- Count consecutive bloomed flowers (bloomDay ≤ mid)
- Each group of k consecutive flowers makes one bouquet

**Time Complexity:** O(n × log(max_day))
**Space Complexity:** O(1)

**Code:**
```python
def minDays(bloomDay, m, k):
    if m * k > len(bloomDay):
        return -1  # Impossible

    def can_make_bouquets(day):
        bouquets = 0
        flowers = 0

        for bloom in bloomDay:
            if bloom <= day:
                flowers += 1
                if flowers == k:
                    bouquets += 1
                    flowers = 0
            else:
                flowers = 0

        return bouquets >= m

    left = min(bloomDay)
    right = max(bloomDay)

    while left < right:
        mid = left + (right - left) // 2
        if can_make_bouquets(mid):
            right = mid
        else:
            left = mid + 1

    return left
```

---

### 6. LC 1760: Minimum Limit of Balls in a Bag
**Difficulty:** Medium

**Problem:** Split bags to minimize maximum balls in any bag using at most maxOperations.

**Approach:**
- Answer space: [1, max(nums)]
- Validation: Can achieve max balls ≤ mid with maxOperations?
- For each bag with x balls, operations needed = (x - 1) / mid
- Sum all operations and check if ≤ maxOperations

**Time Complexity:** O(n × log(max_num))
**Space Complexity:** O(1)

**Code:**
```python
def minimumSize(nums, maxOperations):
    def can_achieve(penalty):
        operations = 0
        for num in nums:
            operations += (num - 1) // penalty
        return operations <= maxOperations

    left, right = 1, max(nums)

    while left < right:
        mid = left + (right - left) // 2
        if can_achieve(mid):
            right = mid
        else:
            left = mid + 1

    return left
```

---

### 7. LC 2064: Minimized Maximum of Products Distributed to Any Store
**Difficulty:** Medium

**Problem:** Distribute products to n stores minimizing maximum products in any store.

**Approach:**
- Answer space: [1, max(quantities)]
- Validation: Can distribute with max mid products per store?
- For each product type, stores needed = ceil(quantity / mid)
- Sum stores and check if ≤ n

**Time Complexity:** O(m × log(max_quantity))
**Space Complexity:** O(1)

**Code:**
```python
def minimizedMaximum(n, quantities):
    def can_distribute(max_per_store):
        stores_needed = 0
        for quantity in quantities:
            stores_needed += (quantity + max_per_store - 1) // max_per_store
        return stores_needed <= n

    left, right = 1, max(quantities)

    while left < right:
        mid = left + (right - left) // 2
        if can_distribute(mid):
            right = mid
        else:
            left = mid + 1

    return left
```

---

### 8. LC 2226: Maximum Candies Allocated to K Children
**Difficulty:** Medium

**Problem:** Distribute candies to k children maximizing minimum candies any child gets.

**Approach:**
- Answer space: [1, sum(candies) // k]
- Validation: Can give k children at least mid candies each?
- For each pile, children served = pile // mid
- Sum children and check if ≥ k

**Time Complexity:** O(n × log(sum/k))
**Space Complexity:** O(1)

**Code:**
```python
def maximumCandies(candies, k):
    def can_distribute(per_child):
        children = 0
        for candy in candies:
            children += candy // per_child
        return children >= k

    if sum(candies) < k:
        return 0

    left, right = 1, sum(candies) // k

    result = 0
    while left <= right:
        mid = left + (right - left) // 2
        if can_distribute(mid):
            result = mid
            left = mid + 1  # Try larger
        else:
            right = mid - 1

    return result
```

---

## Additional Practice Problems

### 9. LC 1283: Find the Smallest Divisor Given a Threshold
**Difficulty:** Medium

**Why It's Good Practice:**
- Classic binary search on answer pattern
- Practice with ceiling division
- Similar structure to many problems

**Code:**
```python
def smallestDivisor(nums, threshold):
    def is_valid(divisor):
        total = 0
        for num in nums:
            total += (num + divisor - 1) // divisor
        return total <= threshold

    left, right = 1, max(nums)

    while left < right:
        mid = left + (right - left) // 2
        if is_valid(mid):
            right = mid
        else:
            left = mid + 1

    return left
```

---

### 10. LC 1231: Divide Chocolate
**Difficulty:** Hard

**Why It's Good Practice:**
- Maximize minimum problem type
- Good for understanding direction of binary search
- Practice with subarray splitting

**Code:**
```python
def maximizeSweetness(sweetness, k):
    def can_split(min_sweetness):
        pieces = 0
        current = 0

        for sweet in sweetness:
            current += sweet
            if current >= min_sweetness:
                pieces += 1
                current = 0

        return pieces >= k + 1  # k cuts make k+1 pieces

    left = min(sweetness)
    right = sum(sweetness) // (k + 1)

    result = 0
    while left <= right:
        mid = left + (right - left) // 2
        if can_split(mid):
            result = mid
            left = mid + 1  # Try larger
        else:
            right = mid - 1

    return result
```

---

### 11. LC 1891: Cutting Ribbons
**Difficulty:** Medium

**Why It's Good Practice:**
- Different validation logic
- Maximize length problem
- Good for interview prep

**Code:**
```python
def maxLength(ribbons, k):
    def can_cut(length):
        if length == 0:
            return True
        count = 0
        for ribbon in ribbons:
            count += ribbon // length
        return count >= k

    left, right = 0, max(ribbons)

    result = 0
    while left <= right:
        mid = left + (right - left) // 2
        if can_cut(mid):
            result = mid
            left = mid + 1
        else:
            right = mid - 1

    return result
```

---

## Common Pitfalls

### 1. Wrong Search Space Boundaries
**Problem:** Incorrect min/max for answer range
```python
# WRONG: Starting from 0 when answer can't be 0
left = 0
right = max(nums)

# CORRECT: Start from valid minimum
left = 1  # or min(nums), or max(nums) depending on problem
right = sum(nums)
```

### 2. Incorrect Validation Function
**Problem:** Validation doesn't match problem requirement
```python
# WRONG: Checking if exactly k pieces
def is_valid(mid):
    return count_pieces(mid) == k

# CORRECT: Checking if at most k pieces (or at least, depending on problem)
def is_valid(mid):
    return count_pieces(mid) <= k
```

### 3. Off-by-One in Ceiling Division
**Problem:** Wrong ceiling calculation
```python
# WRONG: Integer division
operations = num / mid

# CORRECT: Ceiling division
operations = (num + mid - 1) // mid  # or math.ceil(num / mid)
```

### 4. Wrong Direction After Validation
**Problem:** Moving wrong pointer when condition is satisfied
```python
# For MINIMIZING maximum:
if is_valid(mid):
    right = mid - 1  # WRONG: Should keep mid as potential answer

# CORRECT:
if is_valid(mid):
    result = mid
    right = mid - 1  # Or use: right = mid with left < right loop
```

### 5. Integer Overflow or Precision Issues
**Problem:** Sum or multiplication overflows
```python
# WRONG: May overflow
right = max_value * max_value

# CORRECT: Use reasonable upper bound
right = min(max_value * max_value, 10**9)

# For floating point:
while right - left > 1e-6:  # Use appropriate precision
```

## Tips and Tricks

### 1. Identifying Search Space

**Ask these questions:**
- What is the minimum possible answer?
  - Often: 1, min(array), max(array), 0
- What is the maximum possible answer?
  - Often: max(array), sum(array), max*max, large constant

```python
# Common patterns:
left = max(nums)  # Can't be smaller than largest element
right = sum(nums)  # Can't be larger than total

left = 1  # Minimum positive value
right = max(nums)  # Maximum single element

left = 0
right = 10**9  # Some large constant
```

### 2. Designing Validation Function

**Template:**
```python
def is_valid(mid):
    # Simulate/calculate if answer=mid is achievable
    # Usually involves greedy approach or counting

    # Common patterns:
    # 1. Count operations/days/pieces needed with answer=mid
    # 2. Check if count satisfies constraint
    # 3. Return boolean

    count = calculate_requirement(mid)
    return count <= constraint  # or >= depending on problem
```

### 3. Determining Search Direction

**Minimize Maximum Problems:**
```python
if is_valid(mid):  # mid works
    result = mid
    right = mid - 1  # Try smaller (minimize)
else:
    left = mid + 1  # Need larger
```

**Maximize Minimum Problems:**
```python
if is_valid(mid):  # mid works
    result = mid
    left = mid + 1  # Try larger (maximize)
else:
    right = mid - 1  # Need smaller
```

### 4. Problem Type Recognition

| Problem Description | Type | Direction |
|---------------------|------|-----------|
| "Minimize the maximum X" | Min-Max | If valid, try smaller |
| "Maximize the minimum X" | Max-Min | If valid, try larger |
| "Minimum X such that..." | Minimum | If valid, try smaller |
| "Maximum X such that..." | Maximum | If valid, try larger |

### 5. Validation Function Patterns

**Splitting/Partitioning:**
```python
def can_split(max_sum):
    parts = 1
    current = 0
    for num in nums:
        if current + num > max_sum:
            parts += 1
            current = num
        else:
            current += num
    return parts <= k
```

**Counting Resources:**
```python
def can_achieve(answer):
    resources_used = 0
    for item in items:
        resources_used += calculate_needed(item, answer)
    return resources_used <= limit
```

**Ceiling Division Helper:**
```python
def ceil_div(a, b):
    return (a + b - 1) // b
```

### 6. Common Mistakes to Avoid

- [ ] Validation function has wrong inequality (<=  vs >=)
- [ ] Search space doesn't include optimal answer
- [ ] Moving pointers in wrong direction
- [ ] Not storing result before updating pointers
- [ ] Using floor when need ceiling division
- [ ] Not handling edge cases (k=1, k=n, impossible cases)

### 7. Debugging Template

```python
def binary_search_answer(nums, k):
    def is_valid(mid):
        # Add debug output
        result = validate(mid)
        print(f"Checking mid={mid}: {'valid' if result else 'invalid'}")
        return result

    left, right = get_bounds(nums, k)
    print(f"Search space: [{left}, {right}]")

    # ... rest of code
```

## Problem Patterns

### Pattern 1: Capacity/Speed Problems
- **Examples:** Koko eating bananas, Ship packages
- **Characteristic:** Find minimum capacity/speed to complete within time limit
- **Validation:** Simulate with given capacity, count time needed

### Pattern 2: Splitting Array Problems
- **Examples:** Split array largest sum, Divide chocolate
- **Characteristic:** Split into k parts optimizing max or min
- **Validation:** Greedily split, count parts needed

### Pattern 3: Distribution Problems
- **Examples:** Minimize balls in bag, Distribute candies
- **Characteristic:** Distribute items optimizing distribution
- **Validation:** Calculate how many operations/people possible

### Pattern 4: Allocation Problems
- **Examples:** Allocate pages, Aggressive cows
- **Characteristic:** Allocate resources maximizing minimum or minimizing maximum
- **Validation:** Greedily allocate, check feasibility

## Complexity Analysis Summary

| Component | Time | Space |
|-----------|------|-------|
| Binary Search | O(log(max - min)) | O(1) |
| Validation (linear scan) | O(n) | O(1) |
| Total | O(n × log(max - min)) | O(1) |
| With sorting | O(n log n + n × log(max - min)) | O(1) |

## Comparison with Other Patterns

| Pattern | Search Space | Target |
|---------|-------------|--------|
| Traditional BS | Array indices | Element value |
| BS on Answer | Answer range | Optimal value |
| BS First/Last | Array indices | First/last occurrence |

## Related Patterns
- Pattern 59: Binary Search on Sorted Array (foundation)
- Pattern 62: Finding First/Last Occurrence
- Greedy algorithms (often used in validation)

---

**Next Pattern:** [Pattern 62: First/Last Occurrence](../Pattern-62-First-Last-Occurrence/README.md)
