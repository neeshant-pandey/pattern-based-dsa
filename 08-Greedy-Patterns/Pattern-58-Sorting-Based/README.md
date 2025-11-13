# Pattern 58: Sorting-Based Greedy

## Overview
The Sorting-Based Greedy pattern solves optimization problems by first sorting the input according to a specific criterion, then making locally optimal decisions while scanning the sorted data. The key insight is that sorting reveals the natural order for making greedy choices, whether it's assigning resources, matching pairs, or selecting items. This pattern combines the power of sorting with greedy strategy to achieve globally optimal solutions.

## Key Characteristics
- Sort input by relevant criterion (size, value, ratio, etc.)
- Process sorted elements in order making greedy decisions
- Each local decision is optimal given the current state
- Time Complexity: O(n log n) dominated by sorting
- Space Complexity: O(1) to O(n) depending on problem

## The Greedy Choice

**General Greedy Strategy:** After sorting by appropriate criterion, process elements in order making locally optimal assignments/selections.

**Common Sorting Criteria:**
1. **Ascending/Descending by value** - assign smallest/largest first
2. **By ratio or efficiency** - maximize value per unit cost
3. **By end time** - activity selection, intervals
4. **By height and count** - queue reconstruction
5. **Custom comparator** - problem-specific ordering

**Why Sorting Helps:**
1. Reveals natural processing order for greedy choices
2. Makes local optimal choice also globally optimal
3. Simplifies decision-making (no need to search)
4. Often enables O(1) space solutions after sorting

**Proof Pattern (Exchange Argument):**
- Assume optimal solution differs from greedy solution
- Identify first position where they differ
- Show we can "exchange" to greedy choice without worsening solution
- Contradiction: greedy solution is optimal

## When to Use This Pattern
- Assignment problems (cookies to children, tasks to workers)
- Matching problems (pair elements optimally)
- Selection problems (choose subset satisfying constraints)
- Queue reconstruction with constraints
- Two-city scheduling or pairing problems
- When problem has natural ordering for greedy approach

## Template Code

```python
def greedy_assignment_ascending(items, capacities):
    """
    Template: Assign items to capacities using ascending order
    Example: Assign cookies (items) to children (capacities)
    """
    items.sort()
    capacities.sort()

    i = 0  # Items pointer
    j = 0  # Capacities pointer
    count = 0

    while i < len(items) and j < len(capacities):
        if items[i] <= capacities[j]:
            # Can assign item[i] to capacity[j]
            count += 1
            i += 1
            j += 1
        else:
            # Item too large, try next capacity
            j += 1

    return count

def greedy_two_groups_minimum_difference(nums):
    """
    Template: Divide into two groups to minimize difference
    Example: Two city scheduling
    """
    nums.sort()

    n = len(nums) // 2
    # After sorting by some criterion,
    # assign first n to group A, rest to group B
    group_a = nums[:n]
    group_b = nums[n:]

    return group_a, group_b

def greedy_custom_comparator(items):
    """
    Template: Sort by custom criterion then process
    Example: Queue reconstruction by height
    """
    # Sort by custom comparator
    # Example: sort by (height desc, count asc)
    items.sort(key=lambda x: (-x[0], x[1]))

    result = []
    for item in items:
        # Process in sorted order
        # Make greedy placement decision
        result.insert(item[1], item)

    return result

def greedy_ratio_based(items):
    """
    Template: Sort by ratio/efficiency
    Example: Maximize value per weight
    """
    # Calculate ratios
    ratios = [(val/weight, val, weight) for val, weight in items]

    # Sort by ratio descending
    ratios.sort(reverse=True)

    result = []
    for ratio, val, weight in ratios:
        # Greedy: take items with best ratio first
        result.append((val, weight))

    return result
```

```java
import java.util.*;

class Solution {
    public int greedyAssignmentAscending(int[] items, int[] capacities) {
        Arrays.sort(items);
        Arrays.sort(capacities);

        int i = 0, j = 0;
        int count = 0;

        while (i < items.length && j < capacities.length) {
            if (items[i] <= capacities[j]) {
                count++;
                i++;
                j++;
            } else {
                j++;
            }
        }

        return count;
    }

    public int[][] greedyTwoGroups(int[][] nums) {
        // Sort by some criterion
        Arrays.sort(nums, (a, b) -> {
            // Custom comparator
            return Integer.compare(a[0] - a[1], b[0] - b[1]);
        });

        int n = nums.length / 2;
        int[][] result = new int[2][];

        // First n to group A, rest to group B
        result[0] = Arrays.copyOfRange(nums, 0, n);
        result[1] = Arrays.copyOfRange(nums, n, nums.length);

        return result;
    }

    public int[][] greedyCustomComparator(int[][] items) {
        // Sort by custom criterion
        Arrays.sort(items, (a, b) -> {
            if (a[0] != b[0]) {
                return Integer.compare(b[0], a[0]);  // Descending
            }
            return Integer.compare(a[1], b[1]);  // Ascending
        });

        List<int[]> result = new ArrayList<>();
        for (int[] item : items) {
            result.add(item[1], item);
        }

        return result.toArray(new int[result.size()][]);
    }
}
```

## Visual Representation

```
Example 1: Assign Cookies (LC 455)
Children greed: [1, 2, 3]
Cookie sizes:   [1, 1, 2]

Sort both ascending:
Children: [1, 2, 3]
Cookies:  [1, 1, 2]

Greedy matching:
Child 1 (greed=1) ← Cookie 1 (size=1) ✓
Child 2 (greed=2) ← Cookie 2 (size=1) ✗ (too small)
                  ← Cookie 3 (size=2) ✓
Child 3 (greed=3) ← No cookie left ✗

Answer: 2 children satisfied

Example 2: Two City Scheduling (LC 1029)
Costs: [[10,20], [30,200], [400,50], [30,20]]
       [cost_A, cost_B]

Calculate differences (cost_A - cost_B):
[10-20=-10, 30-200=-170, 400-50=350, 30-20=10]

Sort by difference ascending:
[-170, -10, 10, 350]
→ [30,200], [10,20], [30,20], [400,50]

Send first n/2 to city A, rest to city B:
City A: [30,200]→30, [10,20]→10  (sum=40)
City B: [30,20]→20, [400,50]→50  (sum=70)
Total: 110

Greedy: Prefer city A for those with most negative difference

Example 3: Queue Reconstruction (LC 406)
People: [[7,0], [4,4], [7,1], [5,0], [6,1], [5,2]]
        [height, count_taller_or_equal_in_front]

Sort: height desc, then count asc
→ [[7,0], [7,1], [6,1], [5,0], [5,2], [4,4]]

Insert by count (greedy):
[7,0] → [[7,0]]
[7,1] → [[7,0], [7,1]]
[6,1] → [[7,0], [6,1], [7,1]]
[5,0] → [[5,0], [7,0], [6,1], [7,1]]
[5,2] → [[5,0], [7,0], [5,2], [6,1], [7,1]]
[4,4] → [[5,0], [7,0], [5,2], [6,1], [4,4], [7,1]]

Result: [[5,0], [7,0], [5,2], [6,1], [4,4], [7,1]]
```

## Problems from Spreadsheet

### 1. LC 455: Assign Cookies
**Difficulty:** Easy

**Problem:** Assign cookies to children. Each child has greed factor g[i] (minimum cookie size), each cookie has size s[j]. Maximize number of content children.

**Approach:**
- Sort both greed factors and cookie sizes ascending
- Use two pointers: try to assign smallest cookie that satisfies each child
- Greedy: smallest available cookie for each child minimizes waste
- If cookie too small, try next larger cookie

**Python Solution:**
```python
def findContentChildren(g, s):
    g.sort()  # Children greed factors
    s.sort()  # Cookie sizes

    child = 0
    cookie = 0

    while child < len(g) and cookie < len(s):
        if s[cookie] >= g[child]:
            # Cookie satisfies child
            child += 1
            cookie += 1
        else:
            # Cookie too small, try next cookie
            cookie += 1

    return child
```

**Java Solution:**
```java
public int findContentChildren(int[] g, int[] s) {
    Arrays.sort(g);
    Arrays.sort(s);

    int child = 0;
    int cookie = 0;

    while (child < g.length && cookie < s.length) {
        if (s[cookie] >= g[child]) {
            child++;
            cookie++;
        } else {
            cookie++;
        }
    }

    return child;
}
```

**Time Complexity:** O(n log n + m log m)
**Space Complexity:** O(1)

**Key Insight:** Sorting both arrays allows greedy assignment from smallest to largest, ensuring we don't waste large cookies on children with small greed.

---

### 2. LC 135: Candy
**Difficulty:** Hard

**Problem:** Children stand in line with ratings. Each child must get at least 1 candy. Children with higher rating than neighbors must get more candies. Minimize total candies.

**Approach:**
- Two-pass greedy after sorting consideration
- Left to right: if rating[i] > rating[i-1], give more candy
- Right to left: if rating[i] > rating[i+1], ensure more candy
- Take maximum from both passes
- Greedy: satisfy local constraints in each direction

**Python Solution:**
```python
def candy(ratings):
    n = len(ratings)
    if n == 0:
        return 0

    candies = [1] * n

    # Left to right: ensure right neighbor gets more if higher rating
    for i in range(1, n):
        if ratings[i] > ratings[i-1]:
            candies[i] = candies[i-1] + 1

    # Right to left: ensure left neighbor gets more if higher rating
    for i in range(n-2, -1, -1):
        if ratings[i] > ratings[i+1]:
            candies[i] = max(candies[i], candies[i+1] + 1)

    return sum(candies)
```

**Java Solution:**
```java
public int candy(int[] ratings) {
    int n = ratings.length;
    if (n == 0) return 0;

    int[] candies = new int[n];
    Arrays.fill(candies, 1);

    // Left to right
    for (int i = 1; i < n; i++) {
        if (ratings[i] > ratings[i-1]) {
            candies[i] = candies[i-1] + 1;
        }
    }

    // Right to left
    for (int i = n-2; i >= 0; i--) {
        if (ratings[i] > ratings[i+1]) {
            candies[i] = Math.max(candies[i], candies[i+1] + 1);
        }
    }

    int total = 0;
    for (int c : candies) {
        total += c;
    }

    return total;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Key Insight:** Two passes ensure all constraints are satisfied. Don't actually sort the array; sort order is implicit by position.

---

### 3. LC 406: Queue Reconstruction by Height
**Difficulty:** Medium

**Problem:** Array of people [h, k] where h is height and k is number of people with height ≥ h in front. Reconstruct the queue.

**Approach:**
- Sort by height descending, then by k ascending
- Insert each person at position k in result list
- Greedy: taller people first, so k accurately represents position
- When inserting shorter people, they don't affect k of taller people

**Python Solution:**
```python
def reconstructQueue(people):
    # Sort: height descending, k ascending
    people.sort(key=lambda x: (-x[0], x[1]))

    result = []

    for person in people:
        height, k = person
        # Insert at position k
        result.insert(k, person)

    return result
```

**Java Solution:**
```java
public int[][] reconstructQueue(int[][] people) {
    // Sort by height descending, then k ascending
    Arrays.sort(people, (a, b) -> {
        if (a[0] != b[0]) {
            return Integer.compare(b[0], a[0]);  // Height descending
        }
        return Integer.compare(a[1], b[1]);  // k ascending
    });

    List<int[]> result = new ArrayList<>();

    for (int[] person : people) {
        result.add(person[1], person);
    }

    return result.toArray(new int[result.size()][]);
}
```

**Time Complexity:** O(n²) due to insertions
**Space Complexity:** O(n)

**Key Insight:** Processing tallest first means k value directly indicates position, as all remaining people are shorter.

---

### 4. LC 1029: Two City Scheduling
**Difficulty:** Medium

**Problem:** 2n people, costs[i] = [cost_A, cost_B]. Send n people to city A, n to city B. Minimize total cost.

**Approach:**
- Calculate difference: cost_A - cost_B for each person
- Sort by this difference ascending
- Send first n to city A (most prefer A), rest to city B
- Greedy: prioritize by relative advantage

**Python Solution:**
```python
def twoCitySchedCost(costs):
    # Sort by difference (cost_A - cost_B)
    costs.sort(key=lambda x: x[0] - x[1])

    n = len(costs) // 2
    total = 0

    # First n go to city A
    for i in range(n):
        total += costs[i][0]

    # Rest go to city B
    for i in range(n, 2*n):
        total += costs[i][1]

    return total
```

**Java Solution:**
```java
public int twoCitySchedCost(int[][] costs) {
    // Sort by cost_A - cost_B
    Arrays.sort(costs, (a, b) -> {
        return Integer.compare(a[0] - a[1], b[0] - b[1]);
    });

    int n = costs.length / 2;
    int total = 0;

    for (int i = 0; i < n; i++) {
        total += costs[i][0];  // City A
    }

    for (int i = n; i < 2 * n; i++) {
        total += costs[i][1];  // City B
    }

    return total;
}
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

**Key Insight:** Sort by relative preference (difference) rather than absolute cost. This reveals optimal assignment.

---

## Additional Practice Problems

### 5. LC 452: Minimum Number of Arrows to Burst Balloons
**Difficulty:** Medium

**Why It's Good Practice:**
- Interval scheduling variant
- Sort by end point, greedy selection
- Classic greedy proof by exchange argument
- Similar to activity selection problem

**Problem:** Balloons at positions [x_start, x_end]. Arrow at x bursts all balloons where x_start ≤ x ≤ x_end. Find minimum arrows needed.

**Approach:**
- Sort balloons by end position
- Shoot arrow at end of first balloon
- Skip all balloons this arrow can burst
- Shoot next arrow when we encounter unburst balloon

**Python Solution:**
```python
def findMinArrowShots(points):
    if not points:
        return 0

    # Sort by end position
    points.sort(key=lambda x: x[1])

    arrows = 1
    arrow_pos = points[0][1]

    for start, end in points[1:]:
        # If balloon starts after current arrow, need new arrow
        if start > arrow_pos:
            arrows += 1
            arrow_pos = end

    return arrows
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

### 6. LC 881: Boats to Save People
**Difficulty:** Medium

**Why It's Good Practice:**
- Two-pointer approach after sorting
- Greedy pairing of lightest and heaviest
- Good for understanding optimal pairing
- Similar to two-sum with constraint

**Problem:** Each boat carries at most 2 people and has weight limit. Find minimum boats needed.

**Approach:**
- Sort people by weight
- Use two pointers: try to pair lightest with heaviest
- If both fit, pair them (move both pointers)
- If not, heaviest goes alone (move right pointer only)

**Python Solution:**
```python
def numRescueBoats(people, limit):
    people.sort()

    left = 0
    right = len(people) - 1
    boats = 0

    while left <= right:
        # Try to pair lightest with heaviest
        if people[left] + people[right] <= limit:
            left += 1  # Pair them
            right -= 1
        else:
            right -= 1  # Heaviest goes alone

        boats += 1

    return boats
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

### 7. LC 1710: Maximum Units on a Truck
**Difficulty:** Easy

**Why It's Good Practice:**
- Classic greedy knapsack variant
- Sort by value (units per box)
- Take highest value items first
- Good introduction to greedy optimization

**Problem:** Truck has capacity, boxes have [number_of_boxes, units_per_box]. Maximize total units.

**Approach:**
- Sort by units_per_box descending
- Greedily take boxes with most units first
- Take whole box or partial to fill capacity

**Python Solution:**
```python
def maximumUnits(boxTypes, truckSize):
    # Sort by units per box descending
    boxTypes.sort(key=lambda x: -x[1])

    total_units = 0

    for boxes, units_per_box in boxTypes:
        if truckSize >= boxes:
            # Take all boxes
            total_units += boxes * units_per_box
            truckSize -= boxes
        else:
            # Take remaining capacity
            total_units += truckSize * units_per_box
            break

    return total_units
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

## When Greedy Fails

While sorting-based greedy is powerful, here are scenarios where it fails:

### Counterexample 1: 0/1 Knapsack
**Problem:** Items with weights and values. Maximize value within weight limit. Can take each item at most once.

**Why Greedy Fails:**
```
Items: [(weight, value)]
  A: (10, 60)  → ratio = 6.0
  B: (20, 100) → ratio = 5.0
  C: (30, 120) → ratio = 4.0
Capacity: 50

Greedy (by ratio): Take A (10, 60) and B (20, 100)
  Total: weight=30, value=160

Optimal: Take B (20, 100) and C (30, 120)
  Total: weight=50, value=220

Greedy by ratio doesn't work for 0/1 knapsack!
```

**Correct Approach:** Dynamic programming.

---

### Counterexample 2: Job Scheduling with Deadlines and Profits
**Problem:** Jobs with deadlines and profits. Each job takes 1 unit time. Maximize total profit.

**Why Greedy Fails:**
```
Jobs: [(deadline, profit)]
  A: (2, 100)
  B: (1, 19)
  C: (2, 27)
  D: (1, 25)

Greedy (by profit): A, B → total = 119
  Schedule: [_, A, B] or [B, A, _] → B misses deadline!

Optimal: A, C → total = 127
  Schedule: [C, A]

Need to consider both profit and feasibility of deadline.
```

**Correct Approach:** Sort by profit, use disjoint set or priority queue to schedule feasibly.

---

### Counterexample 3: Minimum Cost with Dependencies
**Problem:** Tasks with costs and dependencies. Minimize total cost.

**Why Greedy Fails:**
```
Tasks: [(cost, dependencies)]
  A: (10, [])
  B: (5, [A])
  C: (3, [])
  D: (20, [B, C])

Greedy (by cost): C, B, ... but B requires A!
Must pay 10 for A before doing B.

Need topological sort + cost consideration.
```

**Correct Approach:** Topological sort with DP.

---

## Common Pitfalls

1. **Wrong Sorting Criterion**
   ```python
   # WRONG: Sorting by cost_A alone
   costs.sort(key=lambda x: x[0])

   # CORRECT: Sort by difference (relative preference)
   costs.sort(key=lambda x: x[0] - x[1])
   ```

2. **Forgetting to Sort Both Arrays**
   ```python
   # WRONG: Only sorting one array
   g.sort()
   # Forgot to sort s!

   # CORRECT: Sort both
   g.sort()
   s.sort()
   ```

3. **Wrong Sort Direction**
   ```python
   # WRONG: Ascending for max-heap simulation
   items.sort()

   # CORRECT: Descending for processing largest first
   items.sort(reverse=True)
   ```

4. **Complex Comparator Errors**
   ```python
   # WRONG: Not handling ties correctly
   people.sort(key=lambda x: -x[0])  # Only by height

   # CORRECT: Secondary sort for ties
   people.sort(key=lambda x: (-x[0], x[1]))
   ```

5. **Not Considering Edge Cases**
   ```python
   # WRONG: Assuming non-empty input
   candies = [1] * len(ratings)  # Crashes if empty

   # CORRECT: Check first
   if not ratings:
       return 0
   ```

6. **Inefficient Insertion**
   ```python
   # WRONG: Repeatedly shifting array elements
   for person in people:
       result.insert(person[1], person)  # O(n) per insert

   # CORRECT: Use list insert (acceptable) or optimize with segment tree
   # For Python, list.insert() is acceptable for this problem
   ```

## Tips and Tricks

1. **Identify the Greedy Criterion**
   - What should we sort by?
   - Size, value, ratio, difference, end time?
   - Try different criteria and verify correctness

2. **Exchange Argument for Proof**
   - Assume optimal solution differs from greedy
   - Show we can swap without worsening
   - Proves greedy is optimal

3. **Two-Pointer After Sorting**
   - Common pattern: sort then use two pointers
   - Examples: assign cookies, boats to save people
   - Process from both ends or same direction

4. **When to Sort Descending**
   - Processing largest/highest first
   - Simulating max-heap behavior
   - Queue reconstruction (height descending)

5. **Relative vs Absolute Values**
   - Sometimes sort by difference/ratio, not raw values
   - Example: two city scheduling uses (cost_A - cost_B)
   - Captures relative preference

6. **Two-Pass Greedy**
   - Some problems need left-to-right then right-to-left
   - Example: LC 135 Candy
   - Each pass satisfies constraints in one direction

7. **Insertion Order Matters**
   - Queue reconstruction: why height descending, k ascending?
   - Ensures k remains valid as we insert
   - Taller people don't affect shorter people's k value

8. **Sorting Stability**
   - Sometimes need stable sort to preserve order of ties
   - Python's sort is stable
   - Java's Arrays.sort() for primitives is not stable (use Collections.sort for stability)

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Assign Cookies (LC 455) | O(n log n) | O(1) | Sort both arrays |
| Candy (LC 135) | O(n) | O(n) | Two-pass, no sort needed |
| Queue Reconstruction (LC 406) | O(n²) | O(n) | Sort + insertions |
| Two City Scheduling (LC 1029) | O(n log n) | O(1) | Sort by difference |
| Minimum Arrows (LC 452) | O(n log n) | O(1) | Sort by end point |
| Boats to Save People (LC 881) | O(n log n) | O(1) | Sort + two pointers |
| Maximum Units (LC 1710) | O(n log n) | O(1) | Sort by value |

## Related Patterns
- Pattern 1: Converging Two Pointers (after sorting)
- Pattern 53: Interval Merging (sort intervals by start)
- Pattern 42: Top K Elements (heap vs sorting)
- Activity Selection (classic greedy problem)
- Fractional Knapsack (greedy works, 0/1 doesn't)

---

**Previous Pattern:** [Pattern 57: Task Scheduling](../Pattern-57-Task-Scheduling/README.md)

**Back to Main:** [Greedy Patterns Overview](../../README.md)
