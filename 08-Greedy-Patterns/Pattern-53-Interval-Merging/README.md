# Pattern 53: Interval Merging (Greedy)

## Overview
The Interval Merging pattern uses a greedy approach to merge overlapping intervals by sorting intervals by start time and then merging consecutive overlapping intervals. This pattern is fundamental for scheduling problems, range management, and interval-based computations. The greedy choice is to always process intervals in sorted order and merge when overlap is detected.

## Key Characteristics
- Sort intervals by start time (or end time, depending on problem)
- Merge overlapping intervals greedily as we scan
- Maintains a list or count of merged intervals
- Time Complexity: O(n log n) due to sorting
- Space Complexity: O(n) for result storage

## The Greedy Choice

**Greedy Strategy:** Sort intervals by start time, then scan left to right merging any overlapping intervals.

**Why It Works:**
1. After sorting by start time, any interval that overlaps with current interval must start within current's range
2. If intervals[i] and intervals[j] overlap where i < j, they must be merged before considering intervals[j+1]
3. By processing in order, we never miss an overlap
4. The optimal solution requires merging all overlapping intervals, which this approach guarantees

**Proof of Correctness:**
- **Claim:** After sorting by start time, if interval A ends before interval B starts, they can never be part of the same merged interval
- **Proof:** If A.end < B.start and A < B in sorted order, then for any interval C where A < C < B, we have A.end < C.start (otherwise C would violate sorted order). Therefore, A and B are in separate components of the overlap graph.
- **Optimal Substructure:** The problem of merging intervals [i+1...n] is independent of how we merged [0...i], given we know the merged result up to i.

## When to Use This Pattern
- Merging overlapping intervals or ranges
- Finding free time slots in schedules
- Interval intersection problems
- Meeting room scheduling
- Range overlap detection
- Minimum platforms/rooms needed

## Template Code

```python
def merge_intervals(intervals):
    """
    Template for merging overlapping intervals
    Returns list of merged intervals
    """
    if not intervals:
        return []

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    merged = [intervals[0]]

    for current in intervals[1:]:
        last_merged = merged[-1]

        # Check if current overlaps with last merged interval
        if current[0] <= last_merged[1]:
            # Merge: extend the end time
            merged[-1] = [last_merged[0], max(last_merged[1], current[1])]
        else:
            # No overlap: add as new interval
            merged.append(current)

    return merged

def count_overlapping_intervals(intervals):
    """
    Template for counting overlapping intervals at any point
    Useful for meeting rooms, minimum platforms problems
    """
    if not intervals:
        return 0

    # Create events: start times and end times
    events = []
    for start, end in intervals:
        events.append((start, 1))   # 1 for start
        events.append((end, -1))    # -1 for end

    # Sort events (if tie, process ends before starts)
    events.sort(key=lambda x: (x[0], x[1]))

    max_overlap = 0
    current_overlap = 0

    for time, event_type in events:
        current_overlap += event_type
        max_overlap = max(max_overlap, current_overlap)

    return max_overlap
```

```java
import java.util.*;

class Solution {
    public int[][] mergeIntervals(int[][] intervals) {
        if (intervals.length == 0) return new int[0][0];

        // Sort by start time
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        List<int[]> merged = new ArrayList<>();
        merged.add(intervals[0]);

        for (int i = 1; i < intervals.length; i++) {
            int[] current = intervals[i];
            int[] lastMerged = merged.get(merged.size() - 1);

            if (current[0] <= lastMerged[1]) {
                // Merge: extend end time
                lastMerged[1] = Math.max(lastMerged[1], current[1]);
            } else {
                // No overlap: add new interval
                merged.add(current);
            }
        }

        return merged.toArray(new int[merged.size()][]);
    }

    public int countOverlappingIntervals(int[][] intervals) {
        if (intervals.length == 0) return 0;

        // Create events
        int[][] events = new int[intervals.length * 2][2];
        for (int i = 0; i < intervals.length; i++) {
            events[2 * i] = new int[]{intervals[i][0], 1};      // start
            events[2 * i + 1] = new int[]{intervals[i][1], -1}; // end
        }

        // Sort events (ends before starts on tie)
        Arrays.sort(events, (a, b) -> {
            if (a[0] != b[0]) return Integer.compare(a[0], b[0]);
            return Integer.compare(a[1], b[1]);
        });

        int maxOverlap = 0;
        int currentOverlap = 0;

        for (int[] event : events) {
            currentOverlap += event[1];
            maxOverlap = Math.max(maxOverlap, currentOverlap);
        }

        return maxOverlap;
    }
}
```

## Problems from Spreadsheet

### 1. LC 56: Merge Intervals
**Difficulty:** Medium

**Problem:** Given an array of intervals, merge all overlapping intervals.

**Approach:**
- Sort intervals by start time
- Scan through sorted intervals
- If current interval overlaps with last merged interval, extend it
- Otherwise, add current interval as a new merged interval

**Python Solution:**
```python
def merge(intervals):
    if not intervals:
        return []

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    merged = [intervals[0]]

    for current in intervals[1:]:
        last = merged[-1]

        if current[0] <= last[1]:
            # Overlapping: merge by extending end time
            merged[-1][1] = max(last[1], current[1])
        else:
            # Non-overlapping: add new interval
            merged.append(current)

    return merged
```

**Java Solution:**
```java
public int[][] merge(int[][] intervals) {
    if (intervals.length == 0) return new int[0][0];

    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

    List<int[]> merged = new ArrayList<>();
    merged.add(intervals[0]);

    for (int i = 1; i < intervals.length; i++) {
        int[] current = intervals[i];
        int[] last = merged.get(merged.size() - 1);

        if (current[0] <= last[1]) {
            last[1] = Math.max(last[1], current[1]);
        } else {
            merged.add(current);
        }
    }

    return merged.toArray(new int[merged.size()][]);
}
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(n)

---

### 2. LC 57: Insert Interval
**Difficulty:** Medium

**Problem:** Insert a new interval into a sorted list of non-overlapping intervals and merge if necessary.

**Approach:**
- Add all intervals that end before new interval starts
- Merge all overlapping intervals with new interval
- Add all intervals that start after new interval ends
- Can be done in O(n) since input is already sorted

**Python Solution:**
```python
def insert(intervals, newInterval):
    result = []
    i = 0
    n = len(intervals)

    # Add all intervals ending before newInterval starts
    while i < n and intervals[i][1] < newInterval[0]:
        result.append(intervals[i])
        i += 1

    # Merge all overlapping intervals with newInterval
    while i < n and intervals[i][0] <= newInterval[1]:
        newInterval[0] = min(newInterval[0], intervals[i][0])
        newInterval[1] = max(newInterval[1], intervals[i][1])
        i += 1
    result.append(newInterval)

    # Add all intervals starting after newInterval ends
    while i < n:
        result.append(intervals[i])
        i += 1

    return result
```

**Java Solution:**
```java
public int[][] insert(int[][] intervals, int[] newInterval) {
    List<int[]> result = new ArrayList<>();
    int i = 0;
    int n = intervals.length;

    // Add all intervals ending before newInterval
    while (i < n && intervals[i][1] < newInterval[0]) {
        result.add(intervals[i]);
        i++;
    }

    // Merge overlapping intervals
    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
        newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
        i++;
    }
    result.add(newInterval);

    // Add remaining intervals
    while (i < n) {
        result.add(intervals[i]);
        i++;
    }

    return result.toArray(new int[result.size()][]);
}
```

**Time Complexity:** O(n)
**Space Complexity:** O(n)

---

### 3. LC 759: Employee Free Time
**Difficulty:** Hard

**Problem:** Given a list of employee work schedules, find the common free time intervals for all employees.

**Approach:**
- Flatten all intervals from all employees into one list
- Sort by start time
- Merge overlapping intervals (this gives busy time)
- Gaps between merged intervals are free time
- Alternative: Use event sweep with priority queue

**Python Solution:**
```python
def employeeFreeTime(schedule):
    # Flatten all intervals
    intervals = []
    for employee in schedule:
        for interval in employee:
            intervals.append([interval.start, interval.end])

    # Sort by start time
    intervals.sort()

    # Merge intervals to find busy time
    merged = [intervals[0]]
    for current in intervals[1:]:
        last = merged[-1]
        if current[0] <= last[1]:
            merged[-1][1] = max(last[1], current[1])
        else:
            merged.append(current)

    # Find gaps (free time)
    free_time = []
    for i in range(1, len(merged)):
        if merged[i][0] > merged[i-1][1]:
            free_time.append([merged[i-1][1], merged[i][0]])

    return free_time
```

**Java Solution:**
```java
public List<Interval> employeeFreeTime(List<List<Interval>> schedule) {
    List<Interval> intervals = new ArrayList<>();

    // Flatten all intervals
    for (List<Interval> employee : schedule) {
        intervals.addAll(employee);
    }

    // Sort by start time
    Collections.sort(intervals, (a, b) -> Integer.compare(a.start, b.start));

    // Merge overlapping intervals
    List<Interval> merged = new ArrayList<>();
    merged.add(intervals.get(0));

    for (int i = 1; i < intervals.size(); i++) {
        Interval current = intervals.get(i);
        Interval last = merged.get(merged.size() - 1);

        if (current.start <= last.end) {
            last.end = Math.max(last.end, current.end);
        } else {
            merged.add(current);
        }
    }

    // Find gaps
    List<Interval> freeTime = new ArrayList<>();
    for (int i = 1; i < merged.size(); i++) {
        if (merged.get(i).start > merged.get(i - 1).end) {
            freeTime.add(new Interval(merged.get(i - 1).end, merged.get(i).start));
        }
    }

    return freeTime;
}
```

**Time Complexity:** O(n log n) where n is total number of intervals
**Space Complexity:** O(n)

---

### 4. LC 986: Interval List Intersections
**Difficulty:** Medium

**Problem:** Given two lists of closed intervals, find the intersection of these two interval lists.

**Approach:**
- Use two pointers, one for each list
- Find intersection of current intervals from both lists
- Intersection exists if max(start1, start2) <= min(end1, end2)
- Move pointer of interval that ends first
- No sorting needed as both lists are already sorted

**Python Solution:**
```python
def intervalIntersection(firstList, secondList):
    result = []
    i, j = 0, 0

    while i < len(firstList) and j < len(secondList):
        # Find intersection
        start = max(firstList[i][0], secondList[j][0])
        end = min(firstList[i][1], secondList[j][1])

        # If valid intersection
        if start <= end:
            result.append([start, end])

        # Move pointer of interval that ends first
        if firstList[i][1] < secondList[j][1]:
            i += 1
        else:
            j += 1

    return result
```

**Java Solution:**
```java
public int[][] intervalIntersection(int[][] firstList, int[][] secondList) {
    List<int[]> result = new ArrayList<>();
    int i = 0, j = 0;

    while (i < firstList.length && j < secondList.length) {
        int start = Math.max(firstList[i][0], secondList[j][0]);
        int end = Math.min(firstList[i][1], secondList[j][1]);

        if (start <= end) {
            result.add(new int[]{start, end});
        }

        if (firstList[i][1] < secondList[j][1]) {
            i++;
        } else {
            j++;
        }
    }

    return result.toArray(new int[result.size()][]);
}
```

**Time Complexity:** O(n + m)
**Space Complexity:** O(1) excluding output

---

### 5. LC 2406: Divide Intervals Into Minimum Number of Groups
**Difficulty:** Medium

**Problem:** Divide intervals into minimum number of groups such that no two intervals in a group intersect.

**Approach:**
- This is equivalent to finding maximum number of overlapping intervals
- Use event sweep: create start and end events
- Track current overlap count
- Maximum overlap is the answer (minimum groups needed)
- Greedy: assign each interval to earliest available group

**Python Solution:**
```python
def minGroups(intervals):
    events = []

    # Create events: +1 for start, -1 for end+1 (exclusive)
    for start, end in intervals:
        events.append((start, 1))
        events.append((end + 1, -1))  # end+1 because intervals are inclusive

    # Sort events
    events.sort()

    max_groups = 0
    current_groups = 0

    for time, change in events:
        current_groups += change
        max_groups = max(max_groups, current_groups)

    return max_groups
```

**Java Solution:**
```java
public int minGroups(int[][] intervals) {
    List<int[]> events = new ArrayList<>();

    for (int[] interval : intervals) {
        events.add(new int[]{interval[0], 1});
        events.add(new int[]{interval[1] + 1, -1});
    }

    Collections.sort(events, (a, b) -> {
        if (a[0] != b[0]) return Integer.compare(a[0], b[0]);
        return Integer.compare(a[1], b[1]);
    });

    int maxGroups = 0;
    int currentGroups = 0;

    for (int[] event : events) {
        currentGroups += event[1];
        maxGroups = Math.max(maxGroups, currentGroups);
    }

    return maxGroups;
}
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(n)

---

## Additional Practice Problems

### 6. LC 252: Meeting Rooms
**Difficulty:** Easy

**Why It's Good Practice:**
- Simplest interval problem: check if any intervals overlap
- Foundation for interval merging concepts
- Practice sorting and checking consecutive intervals
- Good warm-up for more complex interval problems

**Approach:**
- Sort intervals by start time
- Check if any two consecutive intervals overlap
- If previous end > current start, there's overlap

**Python Solution:**
```python
def canAttendMeetings(intervals):
    if not intervals:
        return True

    intervals.sort(key=lambda x: x[0])

    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i-1][1]:
            return False  # Overlap found

    return True
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

### 7. LC 253: Meeting Rooms II
**Difficulty:** Medium

**Why It's Good Practice:**
- Classic interval overlap counting problem
- Introduces event sweep technique
- Practice with priority queue for interval management
- Common interview question

**Approach:**
- Count maximum number of overlapping intervals
- Use event sweep or min heap
- Each overlap requires one additional room

**Python Solution:**
```python
def minMeetingRooms(intervals):
    if not intervals:
        return 0

    events = []
    for start, end in intervals:
        events.append((start, 1))
        events.append((end, -1))

    events.sort(key=lambda x: (x[0], x[1]))

    max_rooms = 0
    current_rooms = 0

    for time, event in events:
        current_rooms += event
        max_rooms = max(max_rooms, current_rooms)

    return max_rooms
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(n)

---

### 8. LC 1288: Remove Covered Intervals
**Difficulty:** Medium

**Why It's Good Practice:**
- Different interval relationship: covering vs overlapping
- Practice with custom sorting (by start, then by end descending)
- Reinforces interval comparison logic
- Good for understanding interval containment

**Approach:**
- Sort by start time, then by end time descending
- Track maximum end seen so far
- If current end <= max end, it's covered (remove it)
- Count non-covered intervals

**Python Solution:**
```python
def removeCoveredIntervals(intervals):
    # Sort by start ascending, end descending
    intervals.sort(key=lambda x: (x[0], -x[1]))

    count = 0
    max_end = 0

    for start, end in intervals:
        if end > max_end:
            count += 1  # Not covered
            max_end = end
        # else: covered, don't count

    return count
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

## When Greedy Fails

While interval merging problems are naturally suited to greedy approaches, here are scenarios where naive greedy might fail:

### Counterexample 1: Weighted Interval Scheduling
**Problem:** Select non-overlapping intervals to maximize total value (each interval has a weight).

**Why Greedy Fails:**
```
Intervals: [(1,4,val=100), (2,3,val=10), (3,5,val=100)]
Greedy (earliest end): selects (2,3,val=10) → total = 10
Optimal: select (1,4,val=100) → total = 100

Or:
Greedy (highest value first): selects (1,4) → total = 100
But optimal: select (2,3) and (3,5) → total = 200
```

**Why It Fails:** No single greedy criterion (earliest end, latest start, highest value) guarantees optimality. Need dynamic programming.

**Correct Approach:** Dynamic programming with sorting by end time.

---

### Counterexample 2: Interval Covering with Minimum Cost
**Problem:** Cover all points with intervals, each interval has a cost. Minimize total cost.

**Why Simple Greedy Fails:**
```
Points to cover: [1, 2, 3, 4, 5]
Intervals available:
  [1,3] cost=10
  [2,4] cost=8
  [3,5] cost=10
  [1,5] cost=15

Greedy (lowest cost first): [2,4] + [1,3] + [3,5] = 28
Optimal: [1,5] = 15
```

**Why It Fails:** Local optimal choice doesn't lead to global optimum.

**Correct Approach:** Dynamic programming or more sophisticated greedy with proper subproblem formulation.

---

### Counterexample 3: Interval Partitioning with Constraints
**Problem:** Partition intervals into k groups minimizing maximum group size, with group constraints.

**Why Greedy Fails:**
```
Intervals: [(1,5), (2,3), (6,8)]
k = 2 groups
Constraint: total overlap in each group <= threshold

Greedy assignment might violate constraints that
optimal assignment would satisfy.
```

**Why It Fails:** Greedy doesn't look ahead to see if current choice blocks better future choices.

---

## Common Pitfalls

1. **Forgetting to Sort**
   - Interval merging requires sorted input
   - Always sort by start time (sometimes by end time)

2. **Wrong Overlap Condition**
   ```python
   # WRONG: Missing equality
   if current[0] < last[1]:  # Should be <=

   # CORRECT: Intervals [1,3] and [3,5] overlap at point 3
   if current[0] <= last[1]:
   ```

3. **Not Updating End Time Correctly**
   ```python
   # WRONG: Always using current end
   merged[-1][1] = current[1]

   # CORRECT: Take maximum
   merged[-1][1] = max(last[1], current[1])
   ```

4. **Off-by-One in Event Sweep**
   ```python
   # For inclusive intervals [start, end]
   # WRONG: Using end as close event
   events.append((end, -1))

   # CORRECT: Using end+1 as close event
   events.append((end + 1, -1))
   ```

5. **Wrong Sort Key for Events**
   ```python
   # When events have same time, order matters
   # WRONG: Random order
   events.sort()

   # CORRECT: End events before start events (or vice versa, depending on problem)
   events.sort(key=lambda x: (x[0], x[1]))  # x[1] is +1 or -1
   ```

6. **Not Handling Empty Input**
   ```python
   # WRONG: Assuming non-empty
   merged = [intervals[0]]  # Crashes if intervals is empty

   # CORRECT: Check first
   if not intervals:
       return []
   ```

## Tips and Tricks

1. **Sort by Start Time First**
   - Most interval problems become easier after sorting
   - Sorting reveals the natural order of processing

2. **Event Sweep Technique**
   - Convert intervals to start/end events
   - Process events in chronological order
   - Track state changes (overlaps, coverage, etc.)
   - Useful for counting overlaps, minimum platforms

3. **Two-Pointer for Two Lists**
   - When given two sorted interval lists
   - Use two pointers instead of merging and sorting
   - Example: LC 986 Interval Intersections

4. **Merge Template**
   ```python
   merged = [intervals[0]]
   for current in intervals[1:]:
       if overlaps(current, merged[-1]):
           merged[-1] = merge(current, merged[-1])
       else:
           merged.append(current)
   ```

5. **Handle Inclusive vs Exclusive Endpoints**
   - [1,3] and [3,5] overlap if endpoints inclusive
   - [1,3) and [3,5) don't overlap if exclusive
   - Be consistent throughout solution

6. **Use Classes for Clarity**
   ```python
   class Interval:
       def __init__(self, start, end):
           self.start = start
           self.end = end
   ```

7. **Priority Queue for Multiple Intervals**
   - When tracking multiple active intervals
   - Use min heap keyed by end time
   - Example: Meeting Rooms II alternative solution

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge Intervals | O(n log n) | O(n) | Sorting dominates |
| Insert Interval | O(n) | O(n) | Input already sorted |
| Interval Intersection | O(n + m) | O(k) | k is number of intersections |
| Event Sweep | O(n log n) | O(n) | Creating and sorting events |
| Overlap Count | O(n log n) | O(n) | Event-based approach |
| Meeting Rooms (check) | O(n log n) | O(1) | Just checking overlaps |
| Meeting Rooms II (count) | O(n log n) | O(n) | Event sweep or heap |

## Related Patterns
- Pattern 54: Jump Game Reachability (interval-based greedy)
- Pattern 45: Scheduling/Minimum Cost (heap + intervals)
- Pattern 58: Sorting-Based Greedy
- Pattern 1: Converging Two Pointers (for sorted intervals)

---

**Next Pattern:** [Pattern 54: Jump Game Reachability](../Pattern-54-Jump-Game-Reachability/README.md)
