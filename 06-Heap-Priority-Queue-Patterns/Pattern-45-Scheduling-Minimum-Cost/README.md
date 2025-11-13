# Pattern 45: Scheduling/Minimum Cost

## Overview
The Scheduling/Minimum Cost pattern uses heaps to solve problems involving task scheduling, resource allocation, and cost optimization. This pattern often combines greedy algorithms with heaps to make optimal local decisions that lead to global optimization. Common applications include meeting room allocation, task scheduling with constraints, and minimizing costs.

## Key Characteristics
- Uses heap to track available resources or upcoming events
- Often paired with greedy strategy for optimal decisions
- May use timeline/event-based processing
- Frequently involves sorting by start time, then heap by end time
- Time Complexity: Typically O(N log N) due to sorting + heap operations
- Space Complexity: O(N) for heap storage

## When to Use This Pattern
- Meeting room allocation problems
- Task scheduling with deadlines or dependencies
- Minimizing maximum load/cost
- Interval scheduling optimization
- Resource allocation with constraints
- Problems requiring "next available" tracking

## Template Code

```python
import heapq

def meeting_rooms_template(intervals):
    """
    Template for meeting room problems
    """
    if not intervals:
        return 0

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    # Min-heap to track end times of ongoing meetings
    min_heap = []

    for start, end in intervals:
        # If earliest ending meeting finishes before current starts
        if min_heap and min_heap[0] <= start:
            heapq.heappop(min_heap)

        # Add current meeting's end time
        heapq.heappush(min_heap, end)

    # Heap size = minimum rooms needed
    return len(min_heap)

def task_scheduling_template(tasks):
    """
    Template for task scheduling with priorities
    """
    # Sort tasks by deadline or priority
    tasks.sort(key=lambda x: x.deadline)

    max_heap = []  # For task selection
    result = []

    for task in tasks:
        # Process based on task constraints
        heapq.heappush(max_heap, -task.profit)  # Max-heap

        # Make greedy decision
        if len(max_heap) > task.deadline:
            heapq.heappop(max_heap)

    return -sum(max_heap)
```

```java
import java.util.*;

class Solution {
    public int meetingRoomsTemplate(int[][] intervals) {
        if (intervals.length == 0) {
            return 0;
        }

        // Sort by start time
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        // Min-heap for end times
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        for (int[] interval : intervals) {
            int start = interval[0];
            int end = interval[1];

            // Remove meetings that have ended
            if (!minHeap.isEmpty() && minHeap.peek() <= start) {
                minHeap.poll();
            }

            // Add current meeting
            minHeap.offer(end);
        }

        return minHeap.size();
    }

    public int taskSchedulingTemplate(Task[] tasks) {
        // Sort by deadline
        Arrays.sort(tasks, (a, b) -> Integer.compare(a.deadline, b.deadline));

        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(
            Collections.reverseOrder()
        );

        for (Task task : tasks) {
            maxHeap.offer(task.profit);

            if (maxHeap.size() > task.deadline) {
                maxHeap.poll();
            }
        }

        int totalProfit = 0;
        while (!maxHeap.isEmpty()) {
            totalProfit += maxHeap.poll();
        }

        return totalProfit;
    }
}
```

## Problems from Spreadsheet

### 1. LC 253: Meeting Rooms II
**Difficulty:** Medium

**Problem:** Given array of meeting time intervals, find minimum number of conference rooms required.

**Approach:**
- Sort meetings by start time
- Use min-heap to track end times of ongoing meetings
- For each meeting, check if earliest ending meeting has finished
- If yes, reuse that room (pop from heap)
- Add current meeting's end time to heap
- Heap size at any point = rooms needed

**Python Solution:**
```python
def minMeetingRooms(intervals):
    if not intervals:
        return 0

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    # Min-heap for end times
    min_heap = []

    for start, end in intervals:
        # If room is free, remove it
        if min_heap and min_heap[0] <= start:
            heapq.heappop(min_heap)

        # Allocate room for current meeting
        heapq.heappush(min_heap, end)

    return len(min_heap)
```

**Java Solution:**
```java
public int minMeetingRooms(int[][] intervals) {
    if (intervals.length == 0) {
        return 0;
    }

    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

    PriorityQueue<Integer> minHeap = new PriorityQueue<>();

    for (int[] interval : intervals) {
        if (!minHeap.isEmpty() && minHeap.peek() <= interval[0]) {
            minHeap.poll();
        }
        minHeap.offer(interval[1]);
    }

    return minHeap.size();
}
```

**Time Complexity:** O(N log N)
**Space Complexity:** O(N)

---

### 2. LC 767: Reorganize String
**Difficulty:** Medium

**Problem:** Rearrange string so no two adjacent characters are the same. Return empty string if impossible.

**Approach:**
- Count character frequencies
- Use max-heap to always pick most frequent character
- Pick most frequent, then second most frequent alternately
- This greedy approach maximizes spacing between same characters

**Python Solution:**
```python
def reorganizeString(s):
    # Count frequencies
    count = {}
    for char in s:
        count[char] = count.get(char, 0) + 1

    # Max-heap by frequency
    max_heap = []
    for char, freq in count.items():
        heapq.heappush(max_heap, (-freq, char))

    result = []
    prev_freq, prev_char = 0, ''

    while max_heap:
        freq, char = heapq.heappop(max_heap)
        result.append(char)

        # Add back previous character if it still has occurrences
        if prev_freq < 0:
            heapq.heappush(max_heap, (prev_freq, prev_char))

        # Update previous
        prev_freq, prev_char = freq + 1, char

    result_str = ''.join(result)
    return result_str if len(result_str) == len(s) else ''
```

**Java Solution:**
```java
public String reorganizeString(String s) {
    Map<Character, Integer> count = new HashMap<>();
    for (char c : s.toCharArray()) {
        count.put(c, count.getOrDefault(c, 0) + 1);
    }

    PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
        (a, b) -> b[1] - a[1]  // Sort by frequency
    );

    for (Map.Entry<Character, Integer> entry : count.entrySet()) {
        maxHeap.offer(new int[]{entry.getKey(), entry.getValue()});
    }

    StringBuilder result = new StringBuilder();
    int[] prev = new int[]{-1, 0};

    while (!maxHeap.isEmpty()) {
        int[] curr = maxHeap.poll();
        result.append((char) curr[0]);

        if (prev[1] > 0) {
            maxHeap.offer(prev);
        }

        curr[1]--;
        prev = curr;
    }

    return result.length() == s.length() ? result.toString() : "";
}
```

**Time Complexity:** O(N log K) where K is number of unique characters
**Space Complexity:** O(K)

---

### 3. LC 857: Minimum Cost to Hire K Workers
**Difficulty:** Hard

**Problem:** Hire K workers where each worker has quality and minimum wage expectation. Wage must be proportional to quality. Find minimum cost to hire K workers.

**Approach:**
- Key insight: Fix wage/quality ratio at one worker's ratio
- Sort workers by wage/quality ratio
- Use max-heap to track K workers with smallest qualities
- For each ratio, calculate cost for current K workers
- Keep minimum cost

**Python Solution:**
```python
def mincostToHireWorkers(quality, wage, k):
    workers = []
    for i in range(len(quality)):
        workers.append((wage[i] / quality[i], quality[i]))

    # Sort by ratio
    workers.sort()

    min_cost = float('inf')
    quality_sum = 0
    max_heap = []  # Max-heap of qualities

    for ratio, q in workers:
        heapq.heappush(max_heap, -q)
        quality_sum += q

        if len(max_heap) > k:
            quality_sum += heapq.heappop(max_heap)  # Remove largest quality

        if len(max_heap) == k:
            min_cost = min(min_cost, quality_sum * ratio)

    return min_cost
```

**Java Solution:**
```java
public double mincostToHireWorkers(int[] quality, int[] wage, int k) {
    int n = quality.length;
    double[][] workers = new double[n][2];

    for (int i = 0; i < n; i++) {
        workers[i] = new double[]{
            (double) wage[i] / quality[i],  // ratio
            (double) quality[i]
        };
    }

    Arrays.sort(workers, (a, b) -> Double.compare(a[0], b[0]));

    PriorityQueue<Double> maxHeap = new PriorityQueue<>(
        Collections.reverseOrder()
    );

    double minCost = Double.MAX_VALUE;
    double qualitySum = 0;

    for (double[] worker : workers) {
        double ratio = worker[0];
        double q = worker[1];

        maxHeap.offer(q);
        qualitySum += q;

        if (maxHeap.size() > k) {
            qualitySum -= maxHeap.poll();
        }

        if (maxHeap.size() == k) {
            minCost = Math.min(minCost, qualitySum * ratio);
        }
    }

    return minCost;
}
```

**Time Complexity:** O(N log N)
**Space Complexity:** O(N)

---

### 4. LC 1642: Furthest Building You Can Reach
**Difficulty:** Medium

**Problem:** Given building heights, bricks, and ladders, find furthest building reachable. Use bricks for small climbs, ladders for large climbs.

**Approach:**
- Greedy: Use bricks first, save ladders for largest climbs
- Use min-heap to track climbs where we used bricks
- When out of bricks, replace smallest brick climb with ladder
- Max-heap alternative: Track largest climbs to use ladders on

**Python Solution:**
```python
def furthestBuilding(heights, bricks, ladders):
    min_heap = []  # Climbs where we used bricks

    for i in range(len(heights) - 1):
        climb = heights[i + 1] - heights[i]

        if climb <= 0:
            continue

        # Use bricks
        heapq.heappush(min_heap, climb)

        # If out of bricks, use ladder on smallest climb
        if sum(min_heap) > bricks:
            if ladders == 0:
                return i

            # Use ladder on smallest brick climb
            heapq.heappop(min_heap)
            ladders -= 1

    return len(heights) - 1
```

**Alternative (Max-Heap for Ladders):**
```python
def furthestBuilding(heights, bricks, ladders):
    max_heap = []  # Track largest climbs for ladders

    for i in range(len(heights) - 1):
        climb = heights[i + 1] - heights[i]

        if climb <= 0:
            continue

        bricks -= climb
        heapq.heappush(max_heap, -climb)

        # If out of bricks, use ladder on largest climb
        if bricks < 0:
            if ladders == 0:
                return i

            bricks += -heapq.heappop(max_heap)
            ladders -= 1

    return len(heights) - 1
```

**Java Solution:**
```java
public int furthestBuilding(int[] heights, int bricks, int ladders) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();

    for (int i = 0; i < heights.length - 1; i++) {
        int climb = heights[i + 1] - heights[i];

        if (climb <= 0) {
            continue;
        }

        minHeap.offer(climb);

        int bricksUsed = 0;
        for (int val : minHeap) {
            bricksUsed += val;
        }

        if (bricksUsed > bricks) {
            if (ladders == 0) {
                return i;
            }
            minHeap.poll();
            ladders--;
        }
    }

    return heights.length - 1;
}
```

**Time Complexity:** O(N log N)
**Space Complexity:** O(N)

---

### 5. LC 1792: Maximum Average Pass Ratio
**Difficulty:** Medium

**Problem:** Given classes with [pass, total] students and extra students to assign, maximize average pass ratio.

**Approach:**
- Greedy: Add student to class with maximum gain in pass ratio
- Use max-heap with gain as priority
- Gain = new_ratio - current_ratio
- After adding student, recalculate gain and push back to heap

**Python Solution:**
```python
def maxAverageRatio(classes, extraStudents):
    def gain(passes, total):
        # Gain from adding one student
        return (passes + 1) / (total + 1) - passes / total

    # Max-heap with (-gain, passes, total)
    max_heap = []
    for passes, total in classes:
        heapq.heappush(max_heap, (-gain(passes, total), passes, total))

    # Assign extra students
    for _ in range(extraStudents):
        _, passes, total = heapq.heappop(max_heap)
        passes += 1
        total += 1
        heapq.heappush(max_heap, (-gain(passes, total), passes, total))

    # Calculate average ratio
    total_ratio = 0
    while max_heap:
        _, passes, total = heapq.heappop(max_heap)
        total_ratio += passes / total

    return total_ratio / len(classes)
```

**Java Solution:**
```java
public double maxAverageRatio(int[][] classes, int extraStudents) {
    PriorityQueue<double[]> maxHeap = new PriorityQueue<>(
        (a, b) -> Double.compare(b[0], a[0])  // Sort by gain
    );

    for (int[] c : classes) {
        double gain = gain(c[0], c[1]);
        maxHeap.offer(new double[]{gain, c[0], c[1]});
    }

    for (int i = 0; i < extraStudents; i++) {
        double[] top = maxHeap.poll();
        int passes = (int) top[1] + 1;
        int total = (int) top[2] + 1;
        double newGain = gain(passes, total);
        maxHeap.offer(new double[]{newGain, passes, total});
    }

    double totalRatio = 0;
    while (!maxHeap.isEmpty()) {
        double[] c = maxHeap.poll();
        totalRatio += c[1] / c[2];
    }

    return totalRatio / classes.length;
}

private double gain(int passes, int total) {
    return (double)(passes + 1) / (total + 1) - (double)passes / total;
}
```

**Time Complexity:** O((N + E) log N) where E is extraStudents
**Space Complexity:** O(N)

---

### 6. LC 1834: Single-Threaded CPU
**Difficulty:** Medium

**Problem:** Given tasks with [enqueueTime, processingTime], simulate single-threaded CPU that processes shortest task first.

**Approach:**
- Sort tasks by enqueue time
- Use min-heap for available tasks (by processing time, then index)
- Simulate time: when CPU idle, jump to next task's enqueue time
- Process shortest available task, add newly available tasks to heap

**Python Solution:**
```python
def getOrder(tasks):
    # Add index to tasks
    indexed_tasks = [(enqueue, process, i) for i, (enqueue, process) in enumerate(tasks)]

    # Sort by enqueue time
    indexed_tasks.sort()

    result = []
    min_heap = []
    time = 0
    i = 0

    while i < len(tasks) or min_heap:
        # Add all tasks that can be enqueued now
        while i < len(tasks) and indexed_tasks[i][0] <= time:
            enqueue, process, idx = indexed_tasks[i]
            heapq.heappush(min_heap, (process, idx))
            i += 1

        if min_heap:
            # Process shortest task
            process_time, idx = heapq.heappop(min_heap)
            time += process_time
            result.append(idx)
        else:
            # CPU idle, jump to next task
            if i < len(tasks):
                time = indexed_tasks[i][0]

    return result
```

**Java Solution:**
```java
public int[] getOrder(int[][] tasks) {
    int n = tasks.length;
    int[][] indexedTasks = new int[n][3];

    for (int i = 0; i < n; i++) {
        indexedTasks[i] = new int[]{tasks[i][0], tasks[i][1], i};
    }

    Arrays.sort(indexedTasks, (a, b) -> Integer.compare(a[0], b[0]));

    PriorityQueue<int[]> minHeap = new PriorityQueue<>(
        (a, b) -> a[0] == b[0] ?
            Integer.compare(a[1], b[1]) :
            Integer.compare(a[0], b[0])
    );

    int[] result = new int[n];
    long time = 0;
    int taskIdx = 0;
    int resultIdx = 0;

    while (taskIdx < n || !minHeap.isEmpty()) {
        while (taskIdx < n && indexedTasks[taskIdx][0] <= time) {
            minHeap.offer(new int[]{
                indexedTasks[taskIdx][1],
                indexedTasks[taskIdx][2]
            });
            taskIdx++;
        }

        if (!minHeap.isEmpty()) {
            int[] task = minHeap.poll();
            time += task[0];
            result[resultIdx++] = task[1];
        } else if (taskIdx < n) {
            time = indexedTasks[taskIdx][0];
        }
    }

    return result;
}
```

**Time Complexity:** O(N log N)
**Space Complexity:** O(N)

---

### 7. LC 1942: The Number of the Smallest Unoccupied Chair
**Difficulty:** Medium

**Problem:** Friends arrive and leave at specific times. Each sits in smallest available chair. Find which chair target friend sits in.

**Approach:**
- Track available chairs with min-heap
- Track occupied chairs with min-heap (by leave time)
- Sort friends by arrival time
- When friend arrives, free up chairs from friends who left
- Assign smallest available chair

**Python Solution:**
```python
def smallestChair(times, targetFriend):
    n = len(times)
    arrivals = [(times[i][0], times[i][1], i) for i in range(n)]
    arrivals.sort()

    available_chairs = list(range(n))  # All chairs initially available
    heapq.heapify(available_chairs)

    occupied = []  # (leave_time, chair)

    for arrival, leave, friend_idx in arrivals:
        # Free up chairs from friends who left
        while occupied and occupied[0][0] <= arrival:
            _, chair = heapq.heappop(occupied)
            heapq.heappush(available_chairs, chair)

        # Assign smallest available chair
        chair = heapq.heappop(available_chairs)

        if friend_idx == targetFriend:
            return chair

        # Mark chair as occupied
        heapq.heappush(occupied, (leave, chair))

    return -1
```

**Java Solution:**
```java
public int smallestChair(int[][] times, int targetFriend) {
    int n = times.length;
    int[][] arrivals = new int[n][3];

    for (int i = 0; i < n; i++) {
        arrivals[i] = new int[]{times[i][0], times[i][1], i};
    }

    Arrays.sort(arrivals, (a, b) -> Integer.compare(a[0], b[0]));

    PriorityQueue<Integer> availableChairs = new PriorityQueue<>();
    for (int i = 0; i < n; i++) {
        availableChairs.offer(i);
    }

    PriorityQueue<int[]> occupied = new PriorityQueue<>(
        (a, b) -> Integer.compare(a[0], b[0])
    );

    for (int[] arrival : arrivals) {
        int arriveTime = arrival[0];
        int leaveTime = arrival[1];
        int friendIdx = arrival[2];

        while (!occupied.isEmpty() && occupied.peek()[0] <= arriveTime) {
            availableChairs.offer(occupied.poll()[1]);
        }

        int chair = availableChairs.poll();

        if (friendIdx == targetFriend) {
            return chair;
        }

        occupied.offer(new int[]{leaveTime, chair});
    }

    return -1;
}
```

**Time Complexity:** O(N log N)
**Space Complexity:** O(N)

---

### 8. LC 2402: Meeting Rooms III
**Difficulty:** Hard

**Problem:** Given n rooms and meetings with start/end times, assign meetings to rooms. If multiple rooms free, use lowest numbered. If no room free, wait and assign to earliest available. Return room that held most meetings.

**Approach:**
- Sort meetings by start time
- Two heaps: available rooms, occupied rooms (by end time)
- For each meeting:
  - Free rooms that finished by current start time
  - If no free room, advance time to earliest end time
  - Assign to lowest numbered available room
- Count meetings per room

**Python Solution:**
```python
def mostBooked(n, meetings):
    meetings.sort()

    available = list(range(n))
    heapq.heapify(available)

    occupied = []  # (end_time, room)
    count = [0] * n

    for start, end in meetings:
        # Free rooms that finished
        while occupied and occupied[0][0] <= start:
            end_time, room = heapq.heappop(occupied)
            heapq.heappush(available, room)

        if available:
            # Room available
            room = heapq.heappop(available)
            heapq.heappush(occupied, (end, room))
        else:
            # No room available, use earliest ending
            earliest_end, room = heapq.heappop(occupied)
            heapq.heappush(occupied, (earliest_end + (end - start), room))

        count[room] += 1

    # Return room with most meetings
    return count.index(max(count))
```

**Java Solution:**
```java
public int mostBooked(int n, int[][] meetings) {
    Arrays.sort(meetings, (a, b) -> Integer.compare(a[0], b[0]));

    PriorityQueue<Integer> available = new PriorityQueue<>();
    for (int i = 0; i < n; i++) {
        available.offer(i);
    }

    PriorityQueue<long[]> occupied = new PriorityQueue<>(
        (a, b) -> a[0] == b[0] ?
            Long.compare(a[1], b[1]) :
            Long.compare(a[0], b[0])
    );

    int[] count = new int[n];

    for (int[] meeting : meetings) {
        long start = meeting[0];
        long end = meeting[1];

        while (!occupied.isEmpty() && occupied.peek()[0] <= start) {
            available.offer((int) occupied.poll()[1]);
        }

        int room;
        if (!available.isEmpty()) {
            room = available.poll();
            occupied.offer(new long[]{end, room});
        } else {
            long[] earliest = occupied.poll();
            room = (int) earliest[1];
            occupied.offer(new long[]{earliest[0] + (end - start), room});
        }

        count[room]++;
    }

    int maxRoom = 0;
    for (int i = 1; i < n; i++) {
        if (count[i] > count[maxRoom]) {
            maxRoom = i;
        }
    }

    return maxRoom;
}
```

**Time Complexity:** O(M log M + M log N) where M is meetings
**Space Complexity:** O(N)

---

## Additional Practice Problems

### 9. LC 621: Task Scheduler
**Difficulty:** Medium

**Why It's Good Practice:**
- Combines frequency counting with scheduling
- Uses max-heap for greedy task selection
- Introduces cooling period constraint
- Good for understanding idle time calculation
- Alternative mathematical approach available for comparison

---

### 10. LC 1353: Maximum Number of Events That Can Be Attended
**Difficulty:** Medium

**Why It's Good Practice:**
- Event scheduling with greedy approach
- Uses heap to track available events each day
- Practice with timeline-based processing
- Good for understanding event-driven simulation
- Similar structure to meeting rooms but different goal

---

### 11. LC 1405: Longest Happy String
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar to reorganize string (LC 767) but with counts
- Practice with constraint-based string construction
- Uses max-heap for greedy character selection
- Good for understanding lookahead in greedy algorithms
- Multi-character constraint handling

---

## Common Pitfalls

1. **Wrong sort order:** Sorting by end time instead of start time for scheduling
2. **Not freeing resources:** Forgetting to check and free completed tasks/meetings
3. **Heap overflow:** Not limiting heap size when it should be bounded
4. **Integer overflow:** Using int for time calculations that might overflow
5. **Greedy proof:** Not verifying greedy approach is optimal for the problem
6. **Tie-breaking:** Forgetting secondary sort criteria (e.g., room number)
7. **Off-by-one:** Incorrectly handling start/end time equality

## Tips and Tricks

1. **Sort first:** Almost always sort by start time for scheduling problems
2. **Min-heap for end times:** Track when resources become available
3. **Max-heap for priorities:** When selecting highest priority task/resource
4. **Two heap pattern:** Available resources + occupied resources
5. **Greedy verification:** Ask "Does local optimum lead to global optimum?"
6. **Gain calculation:** For optimization problems, calculate benefit of each choice
7. **Simulation:** Step through time, processing events as they occur
8. **Count separately:** Track counts/statistics in separate array, not in heap

## Complexity Analysis Summary

| Problem Type | Time | Space |
|-----------|------|-------|
| Meeting Rooms II | O(N log N) | O(N) |
| Reorganize String | O(N log K) | O(K) |
| Minimum Cost K Workers | O(N log N) | O(K) |
| Single-Threaded CPU | O(N log N) | O(N) |
| Meeting Rooms III | O(M log M + M log N) | O(N) |
| Task Scheduler | O(N log K) | O(K) |
| Furthest Building | O(N log N) | O(N) |

## Related Patterns
- Pattern 42: Top K Elements
- Pattern 43: Two Heaps for Median
- Pattern 44: K-way Merge
- Pattern 12: Greedy Algorithms
- Pattern 18: Interval Problems

---

**Previous Pattern:** [Pattern 44: K-way Merge](../Pattern-44-K-Way-Merge/README.md)
