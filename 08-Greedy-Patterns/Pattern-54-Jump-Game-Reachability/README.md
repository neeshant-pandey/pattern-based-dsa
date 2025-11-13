# Pattern 54: Jump Game Reachability (Greedy)

## Overview
The Jump Game Reachability pattern uses a greedy approach to determine if we can reach the end of an array where each element represents the maximum jump length from that position. The greedy choice is to always track the farthest position we can reach and update it as we scan the array. This pattern efficiently solves reachability and minimum jump problems without exploring all possible paths.

## Key Characteristics
- Track the farthest reachable position as we scan
- Process array left to right, updating reachable range
- No backtracking needed - greedy choice is sufficient
- Time Complexity: O(n) for single pass
- Space Complexity: O(1) constant space

## The Greedy Choice

**Greedy Strategy:** At each position, track the farthest we can reach. If current position is reachable and extends our range, update the farthest point.

**Why It Works:**
1. If we can reach position i, we can reach any position j where i ≤ j ≤ i + nums[i]
2. The farthest position reachable from [0...i] is max(farthest, i + nums[i]) for all reachable i
3. We only need to know if a position is reachable, not the path to reach it
4. Scanning left to right ensures we process all positions in order of potential reachability

**Proof of Correctness (Reachability):**
- **Base case:** Position 0 is always reachable
- **Inductive step:** If position i is reachable (i ≤ farthest), then all positions j where i < j ≤ i + nums[i] are reachable
- **Conclusion:** If at any point current position i > farthest, then i is unreachable from start
- **Optimality:** We reach the last position iff last ≤ farthest at any point during scan

**Proof of Correctness (Minimum Jumps):**
- **Greedy Choice:** Jump as far as possible within the current reachable range
- **Exchange Argument:** Suppose optimal solution makes different jump at position i. We can replace it with our greedy jump (farthest in range) without increasing total jumps, because our jump reaches at least as far.
- **Optimal Substructure:** After making optimal jump from [0...currentEnd], the subproblem is finding minimum jumps from [currentEnd+1...n-1]

## When to Use This Pattern
- Jump game variants (can reach end, minimum jumps)
- Array traversal with variable step sizes
- Reachability problems with constraints
- Coverage problems (maximum reach from positions)
- Interval-based greedy problems where you process left to right

## Template Code

```python
def can_reach_end(nums):
    """
    Template for checking if we can reach the end
    Returns True if last index is reachable
    """
    farthest = 0  # Farthest index we can reach

    for i in range(len(nums)):
        # If current position is unreachable
        if i > farthest:
            return False

        # Update farthest reachable position
        farthest = max(farthest, i + nums[i])

        # Early exit if we can already reach the end
        if farthest >= len(nums) - 1:
            return True

    return True

def minimum_jumps(nums):
    """
    Template for finding minimum number of jumps
    Returns minimum jumps needed to reach end
    """
    if len(nums) <= 1:
        return 0

    jumps = 0
    current_end = 0      # End of current jump range
    farthest = 0         # Farthest we can reach

    for i in range(len(nums) - 1):  # Don't need to jump from last position
        # Update farthest reachable from current position
        farthest = max(farthest, i + nums[i])

        # If we've reached the end of current jump
        if i == current_end:
            jumps += 1
            current_end = farthest  # Make the next jump

            # Early exit if we can reach the end
            if current_end >= len(nums) - 1:
                break

    return jumps
```

```java
class Solution {
    public boolean canReachEnd(int[] nums) {
        int farthest = 0;

        for (int i = 0; i < nums.length; i++) {
            // Current position unreachable
            if (i > farthest) {
                return false;
            }

            // Update farthest reachable
            farthest = Math.max(farthest, i + nums[i]);

            // Can reach end
            if (farthest >= nums.length - 1) {
                return true;
            }
        }

        return true;
    }

    public int minimumJumps(int[] nums) {
        if (nums.length <= 1) return 0;

        int jumps = 0;
        int currentEnd = 0;
        int farthest = 0;

        for (int i = 0; i < nums.length - 1; i++) {
            farthest = Math.max(farthest, i + nums[i]);

            if (i == currentEnd) {
                jumps++;
                currentEnd = farthest;

                if (currentEnd >= nums.length - 1) {
                    break;
                }
            }
        }

        return jumps;
    }
}
```

## Visual Representation

```
Array: [2, 3, 1, 1, 4]
Index:  0  1  2  3  4

Reachability Analysis:
Position 0: nums[0]=2, can reach [1,2]
  [2, 3, 1, 1, 4]
   ^  →→

Position 1: nums[1]=3, can reach [2,4]
  [2, 3, 1, 1, 4]
      ^  →→→→

Farthest reachable from each position:
i=0: farthest = max(0, 0+2) = 2
i=1: farthest = max(2, 1+3) = 4
i=2: farthest = max(4, 2+1) = 4
Result: Can reach index 4 ✓

Minimum Jumps Example:
Array: [2, 3, 1, 1, 4]

Jump 1: From index 0, can reach [1,2]
  [2, 3, 1, 1, 4]
   ^  →→
  current_end = 0, after processing: current_end = 2

Jump 2: From range [1,2], can reach up to index 4
  [2, 3, 1, 1, 4]
      ^  →→→→
  current_end = 2, after processing: current_end = 4

Total jumps: 2
```

## Problems from Spreadsheet

### 1. LC 45: Jump Game II
**Difficulty:** Medium

**Problem:** Given an array of non-negative integers, find the minimum number of jumps to reach the last index. You can assume you can always reach the last index.

**Approach:**
- Track current jump range and farthest reachable
- When we reach end of current jump range, increment jump counter
- Update current range to farthest reachable from previous range
- Greedy: always jump to farthest reachable position

**Python Solution:**
```python
def jump(nums):
    if len(nums) <= 1:
        return 0

    jumps = 0
    current_end = 0      # End of current jump's reach
    farthest = 0         # Farthest position reachable

    # Don't need to jump from last position
    for i in range(len(nums) - 1):
        # Update farthest reachable position
        farthest = max(farthest, i + nums[i])

        # If we've reached the end of current jump
        if i == current_end:
            jumps += 1
            current_end = farthest  # Next jump goes to farthest point

    return jumps
```

**Java Solution:**
```java
public int jump(int[] nums) {
    if (nums.length <= 1) return 0;

    int jumps = 0;
    int currentEnd = 0;
    int farthest = 0;

    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);

        if (i == currentEnd) {
            jumps++;
            currentEnd = farthest;
        }
    }

    return jumps;
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Key Insight:** We don't need to track the actual jump positions. We just need to know when to increment the jump counter (when we exhaust current range) and where the next range extends to (farthest).

---

### 2. LC 55: Jump Game
**Difficulty:** Medium

**Problem:** Determine if you can reach the last index starting from the first index.

**Approach:**
- Track the farthest index reachable so far
- For each position, if it's reachable, update farthest
- If at any point current position > farthest, it's unreachable
- Return true if farthest reaches or exceeds last index

**Python Solution:**
```python
def canJump(nums):
    farthest = 0

    for i in range(len(nums)):
        # Current position is unreachable
        if i > farthest:
            return False

        # Update farthest reachable position
        farthest = max(farthest, i + nums[i])

        # Can already reach the end
        if farthest >= len(nums) - 1:
            return True

    return True
```

**Java Solution:**
```java
public boolean canJump(int[] nums) {
    int farthest = 0;

    for (int i = 0; i < nums.length; i++) {
        if (i > farthest) {
            return false;
        }

        farthest = Math.max(farthest, i + nums[i]);

        if (farthest >= nums.length - 1) {
            return true;
        }
    }

    return true;
}
```

**Alternative Approach (Backward Scan):**
```python
def canJump(nums):
    # Start from the end, track leftmost position that can reach end
    target = len(nums) - 1

    # Scan backward
    for i in range(len(nums) - 2, -1, -1):
        if i + nums[i] >= target:
            target = i  # Can reach current target from position i

    return target == 0  # Check if we can reach start
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Key Insight:** We only care about reachability, not the actual path. If any position is unreachable (i > farthest), everything after it is also unreachable.

---

## Additional Practice Problems

### 3. LC 1306: Jump Game III
**Difficulty:** Medium

**Why It's Good Practice:**
- Variation where you can jump left or right
- Combines reachability with target finding
- Can use BFS/DFS or modified greedy approach
- Good for understanding bidirectional jumps

**Problem:** Given an array and start index, determine if you can reach any index with value 0. At index i, you can jump to i + arr[i] or i - arr[i].

**Approach:**
- Use BFS or DFS to explore reachable positions
- Mark visited positions to avoid cycles
- Return true if we reach any position with value 0
- Not purely greedy due to bidirectional nature

**Python Solution:**
```python
def canReach(arr, start):
    n = len(arr)
    visited = set()
    queue = [start]

    while queue:
        i = queue.pop(0)

        # Check if we've reached a zero
        if arr[i] == 0:
            return True

        # Skip if already visited
        if i in visited:
            continue
        visited.add(i)

        # Jump right
        if i + arr[i] < n:
            queue.append(i + arr[i])

        # Jump left
        if i - arr[i] >= 0:
            queue.append(i - arr[i])

    return False
```

**Time Complexity:** O(n)
**Space Complexity:** O(n)

---

### 4. LC 1871: Jump Game VII
**Difficulty:** Medium

**Why It's Good Practice:**
- Combines jump game with range constraints
- Jump length must be in range [minJump, maxJump]
- Can only land on positions with value '0'
- Practice with sliding window + greedy/BFS

**Problem:** You can jump from index i to index j if i + minJump ≤ j ≤ i + maxJump and s[j] == '0'. Start at index 0, can you reach the last index?

**Approach:**
- Use BFS with queue or greedy with reachability tracking
- For each reachable position, mark all valid jump destinations
- Use sliding window to efficiently check range
- Track farthest processed position to avoid redundant work

**Python Solution:**
```python
def canReach(s, minJump, maxJump):
    n = len(s)
    if s[-1] == '1':
        return False

    # Track reachable positions
    reachable = [False] * n
    reachable[0] = True

    # Track farthest position we've processed
    farthest = 0

    for i in range(n):
        if not reachable[i]:
            continue

        # Check all positions in valid jump range
        start = max(i + minJump, farthest + 1)
        end = min(i + maxJump, n - 1)

        for j in range(start, end + 1):
            if s[j] == '0':
                reachable[j] = True

        farthest = max(farthest, end)

    return reachable[-1]
```

**Time Complexity:** O(n)
**Space Complexity:** O(n)

---

### 5. LC 1345: Jump Game IV
**Difficulty:** Hard

**Why It's Good Practice:**
- Jump to indices with same value (not just adjacent)
- Requires graph-based thinking (BFS)
- Practice with hash map for same-value indices
- Shows when greedy alone isn't sufficient (need BFS for shortest path)

**Problem:** Given an array, find minimum jumps to reach last index. You can jump to i+1, i-1, or any index j where arr[j] == arr[i].

**Approach:**
- Build hash map: value → list of indices with that value
- BFS to find shortest path
- Track visited to avoid revisiting
- Prune edges after visiting all same-value indices once

**Python Solution:**
```python
def minJumps(arr):
    if len(arr) <= 1:
        return 0

    n = len(arr)

    # Build graph: value -> list of indices
    graph = {}
    for i, val in enumerate(arr):
        if val not in graph:
            graph[val] = []
        graph[val].append(i)

    # BFS
    queue = [(0, 0)]  # (index, jumps)
    visited = {0}

    while queue:
        i, jumps = queue.pop(0)

        # Reached the end
        if i == n - 1:
            return jumps

        # Jump to adjacent indices
        for next_i in [i - 1, i + 1]:
            if 0 <= next_i < n and next_i not in visited:
                visited.add(next_i)
                queue.append((next_i, jumps + 1))

        # Jump to indices with same value
        if arr[i] in graph:
            for next_i in graph[arr[i]]:
                if next_i not in visited:
                    visited.add(next_i)
                    queue.append((next_i, jumps + 1))

            # Clear to avoid revisiting same-value edges
            del graph[arr[i]]

    return -1
```

**Time Complexity:** O(n)
**Space Complexity:** O(n)

---

## When Greedy Fails

While jump game reachability is perfectly suited for greedy, here are related scenarios where simple greedy approaches fail:

### Counterexample 1: Minimum Cost Jump Game
**Problem:** Each position has a cost. Find path to end with minimum total cost.

**Why Greedy Fails:**
```
Array: [1, 3, 1, 1, 1, 1]
Costs: [5, 1, 9, 1, 1, 1]
Index:  0  1  2  3  4  5

Greedy (lowest cost next): 0→1→5 (cost = 5+1+1 = 7)
But path 0→2→3→4→5 might have lower cost if costs change
Or even 0→2→5 (cost = 5+9+1 = 15)

Actual optimal depends on specific cost values.
```

**Why It Fails:** Local minimum cost choice doesn't guarantee global minimum.

**Correct Approach:** Dynamic programming with min cost tracking.

---

### Counterexample 2: Jump Game with Forbidden Indices
**Problem:** Some indices are forbidden. Can you reach the end without landing on forbidden indices?

**Why Simple Greedy Fails:**
```
Array: [2, 1, 1, 1, 4]
Forbidden: {2}

From index 0: can jump to 1 or 2
Greedy (maximum reach): jumps to 2 → FORBIDDEN
Better: jump to 1, then continue

Simple farthest-tracking greedy doesn't account for
forbidden positions.
```

**Why It Fails:** Need to explore alternative paths, not just track farthest reachable.

**Correct Approach:** BFS/DFS to explore valid paths only.

---

### Counterexample 3: Maximum Points Collection
**Problem:** Each position has points. Maximize points collected while reaching the end.

**Why Greedy Fails:**
```
Array (jumps): [2, 3, 1, 1, 4]
Points:        [5, 1, 10, 8, 2]

Greedy (maximum reach): 0→2→4 (points = 5+10+2 = 17)
But path: 0→1→4 (points = 5+1+2 = 8) is worse
And path: 0→1→3→4 (points = 5+1+8+2 = 16)

Need to explore all paths to find maximum points.
```

**Why It Fails:** Optimal reachability doesn't correlate with optimal point collection.

**Correct Approach:** Dynamic programming to track maximum points at each position.

---

## Common Pitfalls

1. **Off-by-One in Loop Boundary**
   ```python
   # WRONG: Processing last position unnecessarily
   for i in range(len(nums)):
       if i == current_end:
           jumps += 1

   # CORRECT: Don't need to jump from last position
   for i in range(len(nums) - 1):
       if i == current_end:
           jumps += 1
   ```

2. **Not Handling Single Element Array**
   ```python
   # WRONG: Returns 1 for single element
   def jump(nums):
       jumps = 0
       for i in range(len(nums) - 1):
           # ...

   # CORRECT: Check length first
   def jump(nums):
       if len(nums) <= 1:
           return 0
       # ...
   ```

3. **Updating Farthest Incorrectly**
   ```python
   # WRONG: Not taking maximum
   farthest = i + nums[i]

   # CORRECT: Keep track of maximum reach
   farthest = max(farthest, i + nums[i])
   ```

4. **Incrementing Jumps Too Early**
   ```python
   # WRONG: Incrementing before checking range
   if farthest >= len(nums) - 1:
       jumps += 1
       return jumps

   # CORRECT: Increment when exhausting current range
   if i == current_end:
       jumps += 1
       current_end = farthest
   ```

5. **Not Checking Reachability First**
   ```python
   # WRONG: Assuming position is reachable
   farthest = max(farthest, i + nums[i])

   # CORRECT: Check if position is reachable first
   if i > farthest:
       return False
   farthest = max(farthest, i + nums[i])
   ```

6. **Confusing Jumps with Reachability**
   ```python
   # Jump Game (LC 55): Just check reachability
   if farthest >= len(nums) - 1:
       return True

   # Jump Game II (LC 45): Count minimum jumps
   if i == current_end:
       jumps += 1
   ```

## Tips and Tricks

1. **Track Current Range and Farthest Separately**
   ```python
   current_end = 0   # End of current jump range
   farthest = 0      # Farthest we can reach overall
   ```

2. **Early Exit Optimization**
   ```python
   if farthest >= len(nums) - 1:
       return True  # or return jumps
   ```

3. **Don't Process Last Position**
   ```python
   for i in range(len(nums) - 1):  # Not len(nums)
       # We don't need to jump FROM the last position
   ```

4. **Backward Scan Alternative**
   - For reachability (LC 55), can scan backward
   - Track leftmost position that can reach end
   - Simpler for some to understand

   ```python
   target = len(nums) - 1
   for i in range(len(nums) - 2, -1, -1):
       if i + nums[i] >= target:
           target = i
   return target == 0
   ```

5. **BFS for Complex Variants**
   - When jumps can go both directions
   - When there are forbidden positions
   - When you need shortest path with additional constraints
   - Use BFS instead of pure greedy

6. **Visualization Helps**
   - Draw the array with arrows showing jump ranges
   - Mark the "current range" and "farthest reachable"
   - Trace through iterations to see jump points

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Jump Game (Reachability) | O(n) | O(1) | Single pass, track farthest |
| Jump Game II (Min Jumps) | O(n) | O(1) | Single pass, count ranges |
| Jump Game III (Bidirectional) | O(n) | O(n) | BFS with visited set |
| Jump Game IV (Same Values) | O(n) | O(n) | BFS with graph |
| Jump Game VII (Range Constraints) | O(n × maxJump) | O(n) | Can optimize to O(n) |
| Backward Scan (Reachability) | O(n) | O(1) | Alternative approach |

## Related Patterns
- Pattern 53: Interval Merging (processing ranges left to right)
- Pattern 55: Buy/Sell Stock (scanning array with state tracking)
- Pattern 9: Variable Size Sliding Window (range-based processing)
- BFS for shortest path (when greedy insufficient)

---

**Next Pattern:** [Pattern 55: Buy/Sell Stock](../Pattern-55-Buy-Sell-Stock/README.md)
