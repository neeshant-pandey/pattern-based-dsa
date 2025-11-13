# Pattern 57: Task Scheduling (Greedy)

## Overview
The Task Scheduling pattern uses greedy strategies to arrange tasks optimally while respecting constraints like cooldown periods, dependencies, or frequency requirements. The key insight is to process tasks in a specific order (usually most frequent first) to minimize idle time or total completion time. This pattern leverages priority queues and counting techniques to make locally optimal scheduling decisions.

## Key Characteristics
- Schedule tasks to minimize idle time or maximize throughput
- Respect cooldown periods between identical tasks
- Use frequency counting and priority queues
- Greedy choice: schedule most frequent/urgent tasks first
- Time Complexity: O(n log k) where k is number of unique tasks
- Space Complexity: O(k) for tracking task frequencies

## The Greedy Choice

**Greedy Strategy:** Always schedule the most frequent remaining task (that's not in cooldown).

**Why It Works:**
1. Most frequent tasks are most likely to cause idle time
2. Scheduling them early and spreading them out minimizes waiting
3. Less frequent tasks fill gaps between frequent tasks
4. If we can't avoid idle time, it's better to use it between frequent tasks

**Intuition (LC 621):**
- Tasks with highest frequency determine minimum time
- If max frequency is f, we need at least (f-1) * (n+1) + count_of_max_freq tasks
- Where n is cooldown period
- Example: "AAABBB", n=2
  - Need: A _ _ A _ _ A pattern
  - Fill gaps with B: A B _ A B _ A B
  - Time: (3-1) * (2+1) + 2 = 6 + 2 = 8

**Proof of Correctness:**

**Claim 1:** Scheduling most frequent tasks first minimizes idle time.
- **Proof:** Consider tasks with frequencies f₁ ≥ f₂ ≥ ... ≥ fₖ
- The task with frequency f₁ creates (f₁ - 1) gaps of size n
- We have (f₁ - 1) * n slots to fill with other tasks
- If sum of other frequencies ≥ (f₁ - 1) * n, no idle time needed
- Otherwise, idle time = (f₁ - 1) * n - sum_of_other_frequencies

**Claim 2:** The formula (max_freq - 1) * (n + 1) + count_max gives minimum time.
- **Proof:** Tasks with max frequency define the structure
- (max_freq - 1) groups separated by n cooldown slots
- Each group has size (n + 1) to fit max task + n others
- Last group only needs count_max tasks (all max-frequency tasks)
- If this is less than total tasks, answer is just len(tasks)

## When to Use This Pattern
- Task scheduling with cooldown periods
- CPU scheduling with idle time minimization
- Arranging items/tasks to satisfy frequency constraints
- Rearranging strings to avoid consecutive duplicates
- Meeting room scheduling with constraints
- Any problem minimizing waiting/idle time

## Template Code

```python
from collections import Counter
import heapq

def task_scheduling_with_cooldown(tasks, n):
    """
    Template for task scheduling with cooldown
    Returns minimum time units needed
    """
    if not tasks:
        return 0

    # Count task frequencies
    freq = Counter(tasks)

    # Find maximum frequency
    max_freq = max(freq.values())

    # Count how many tasks have maximum frequency
    max_count = sum(1 for f in freq.values() if f == max_freq)

    # Calculate minimum time
    # (max_freq - 1) intervals of (n + 1) size + max_count tasks at end
    min_time = (max_freq - 1) * (n + 1) + max_count

    # Answer is at least the number of tasks
    return max(min_time, len(tasks))

def task_scheduling_greedy_heap(tasks, n):
    """
    Alternative: Simulation using max-heap
    More intuitive but same complexity
    """
    if not tasks or n == 0:
        return len(tasks)

    freq = Counter(tasks)
    max_heap = [-f for f in freq.values()]
    heapq.heapify(max_heap)

    time = 0

    while max_heap:
        cycle = n + 1  # Size of one cycle including the task itself
        temp = []

        # Schedule tasks for one cycle
        for _ in range(cycle):
            if max_heap:
                freq = -heapq.heappop(max_heap)
                if freq > 1:
                    temp.append(-(freq - 1))
                time += 1
            else:
                # Idle time (only if there are more tasks to schedule)
                if max_heap or temp:
                    time += 1
                break

        # Push back remaining tasks
        for f in temp:
            heapq.heappush(max_heap, f)

    return time

def rearrange_string_k_distance(s, k):
    """
    Template for rearranging string with minimum distance k
    Returns rearranged string or "" if impossible
    """
    if k == 0:
        return s

    freq = Counter(s)
    max_heap = [(-f, c) for c, f in freq.items()]
    heapq.heapify(max_heap)

    result = []
    queue = []  # Queue to track cooldown (freq, char, available_at)

    time = 0

    while max_heap or queue:
        # Make available any characters whose cooldown has expired
        while queue and queue[0][2] <= time:
            _, f, char, _ = queue.pop(0)
            heapq.heappush(max_heap, (f, char))

        if max_heap:
            f, char = heapq.heappop(max_heap)
            result.append(char)

            if f + 1 < 0:  # Still has frequency remaining
                queue.append((f + 1, char, time + k))

            time += 1
        else:
            # Need idle time but can't proceed (impossible)
            if queue:
                return ""
            break

    return ''.join(result) if len(result) == len(s) else ""
```

```java
import java.util.*;

class Solution {
    public int taskSchedulingWithCooldown(char[] tasks, int n) {
        if (tasks.length == 0) return 0;

        // Count frequencies
        int[] freq = new int[26];
        int maxFreq = 0;

        for (char task : tasks) {
            freq[task - 'A']++;
            maxFreq = Math.max(maxFreq, freq[task - 'A']);
        }

        // Count tasks with max frequency
        int maxCount = 0;
        for (int f : freq) {
            if (f == maxFreq) {
                maxCount++;
            }
        }

        // Calculate minimum time
        int minTime = (maxFreq - 1) * (n + 1) + maxCount;

        return Math.max(minTime, tasks.length);
    }

    public int taskSchedulingGreedyHeap(char[] tasks, int n) {
        if (tasks.length == 0) return 0;

        // Count frequencies
        Map<Character, Integer> freq = new HashMap<>();
        for (char task : tasks) {
            freq.put(task, freq.getOrDefault(task, 0) + 1);
        }

        // Max-heap
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(
            Collections.reverseOrder()
        );
        maxHeap.addAll(freq.values());

        int time = 0;

        while (!maxHeap.isEmpty()) {
            List<Integer> temp = new ArrayList<>();
            int cycle = n + 1;

            for (int i = 0; i < cycle; i++) {
                if (!maxHeap.isEmpty()) {
                    int f = maxHeap.poll();
                    if (f > 1) {
                        temp.add(f - 1);
                    }
                    time++;
                } else {
                    if (!maxHeap.isEmpty() || !temp.isEmpty()) {
                        time++;
                    }
                    break;
                }
            }

            maxHeap.addAll(temp);
        }

        return time;
    }
}
```

## Visual Representation

```
Example: Task Scheduling with Cooldown
Tasks: "AAABBB", n = 2

Step 1: Count frequencies
A: 3
B: 3

Step 2: Calculate structure
Max frequency = 3
Tasks with max frequency = 2 (A and B)

Pattern: A _ _ A _ _ A
         ↑ n=2 ↑ n=2 ↑
         gaps     last

Step 3: Fill gaps
A B _ A B _ A B
↑ ↑ ↑ ↑ ↑ ↑ ↑ ↑
1 2 3 4 5 6 7 8

Formula: (3-1) * (2+1) + 2 = 6 + 2 = 8 ✓

Example with idle time:
Tasks: "AAABBC", n = 2

Frequencies:
A: 3, B: 2, C: 1

Pattern: A B C A B idle A
Time: 7

Formula: (3-1) * (2+1) + 1 = 6 + 1 = 7 ✓
(Only 1 task with max freq)

Example where formula < len(tasks):
Tasks: "AAAABBBBCCCCDDDD", n = 1

Max frequency = 4, count = 4
Formula: (4-1) * (1+1) + 4 = 6 + 4 = 10
But len(tasks) = 16

Answer: 16 (no idle time needed!)
Can arrange: ABCDABCDABCDABCD
```

## Problems from Spreadsheet

### 1. LC 621: Task Scheduler
**Difficulty:** Medium

**Problem:** Given array of CPU tasks and cooldown period n, find minimum time units to complete all tasks. Same tasks must be at least n units apart.

**Approach:**
- Count frequency of each task
- Find max frequency and count of tasks with max frequency
- Calculate: (max_freq - 1) * (n + 1) + max_count
- Answer is max of this formula and total number of tasks
- Formula gives time if idle slots are needed; otherwise just len(tasks)

**Python Solution:**
```python
def leastInterval(tasks, n):
    # Count frequencies
    freq = {}
    for task in tasks:
        freq[task] = freq.get(task, 0) + 1

    # Find max frequency
    max_freq = max(freq.values())

    # Count tasks with max frequency
    max_count = sum(1 for f in freq.values() if f == max_freq)

    # Calculate minimum time
    # (max_freq - 1) intervals, each of size (n + 1)
    # Plus max_count tasks at the end
    min_time = (max_freq - 1) * (n + 1) + max_count

    # Can't be less than total number of tasks
    return max(min_time, len(tasks))
```

**Java Solution:**
```java
public int leastInterval(char[] tasks, int n) {
    int[] freq = new int[26];
    int maxFreq = 0;

    for (char task : tasks) {
        freq[task - 'A']++;
        maxFreq = Math.max(maxFreq, freq[task - 'A']);
    }

    int maxCount = 0;
    for (int f : freq) {
        if (f == maxFreq) {
            maxCount++;
        }
    }

    int minTime = (maxFreq - 1) * (n + 1) + maxCount;
    return Math.max(minTime, tasks.length);
}
```

**Time Complexity:** O(n) where n is number of tasks
**Space Complexity:** O(1) - at most 26 different tasks

**Key Insight:** Most frequent task defines structure. Other tasks fill gaps. If not enough other tasks, we have idle time.

---

### 2. LC 767: Reorganize String
**Difficulty:** Medium

**Problem:** Rearrange string so no two adjacent characters are the same. Return rearranged string or "" if impossible.

**Approach:**
- Count character frequencies
- Use max-heap to always pick most frequent available character
- After using a character, put it in cooldown (can't use for next position)
- If we can't pick any character (all in cooldown), impossible
- Greedy: most frequent characters should be spread out

**Python Solution:**
```python
from collections import Counter
import heapq

def reorganizeString(s):
    freq = Counter(s)

    # Check if possible
    max_freq = max(freq.values())
    if max_freq > (len(s) + 1) // 2:
        return ""  # Impossible

    # Max-heap of (-frequency, char)
    max_heap = [(-f, c) for c, f in freq.items()]
    heapq.heapify(max_heap)

    result = []
    prev_freq, prev_char = 0, ''

    while max_heap:
        # Get most frequent available character
        freq, char = heapq.heappop(max_heap)

        result.append(char)

        # Put previous character back if it still has frequency
        if prev_freq < 0:
            heapq.heappush(max_heap, (prev_freq, prev_char))

        # Update previous (this char goes to cooldown for next iteration)
        prev_freq, prev_char = freq + 1, char

    result_str = ''.join(result)
    return result_str if len(result_str) == len(s) else ""
```

**Java Solution:**
```java
public String reorganizeString(String s) {
    int[] freq = new int[26];
    int maxFreq = 0;

    for (char c : s.toCharArray()) {
        freq[c - 'a']++;
        maxFreq = Math.max(maxFreq, freq[c - 'a']);
    }

    // Check if possible
    if (maxFreq > (s.length() + 1) / 2) {
        return "";
    }

    // Max-heap
    PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
        (a, b) -> b[0] - a[0]  // Compare by frequency
    );

    for (int i = 0; i < 26; i++) {
        if (freq[i] > 0) {
            maxHeap.offer(new int[]{freq[i], i});
        }
    }

    StringBuilder result = new StringBuilder();
    int[] prev = new int[]{0, 0};

    while (!maxHeap.isEmpty()) {
        int[] curr = maxHeap.poll();
        result.append((char) ('a' + curr[1]));

        if (prev[0] > 0) {
            maxHeap.offer(prev);
        }

        curr[0]--;
        prev = curr;
    }

    return result.length() == s.length() ? result.toString() : "";
}
```

**Time Complexity:** O(n log k) where k is number of unique characters
**Space Complexity:** O(k)

**Key Insight:** If max frequency > ⌈n/2⌉, impossible. Otherwise, greedily pick most frequent available character.

---

### 3. LC 1054: Distant Barcodes
**Difficulty:** Medium

**Problem:** Rearrange array so no two adjacent elements are equal. Return any valid rearrangement (guaranteed to exist).

**Approach:**
- Same as LC 767 but for integers instead of characters
- Count frequencies
- Use max-heap to pick most frequent available number
- Keep previous number in cooldown for one position
- Guaranteed to have solution

**Python Solution:**
```python
from collections import Counter
import heapq

def rearrangeBarcodes(barcodes):
    freq = Counter(barcodes)

    # Max-heap: (-frequency, value)
    max_heap = [(-f, val) for val, f in freq.items()]
    heapq.heapify(max_heap)

    result = []
    prev_freq, prev_val = 0, 0

    while max_heap:
        freq, val = heapq.heappop(max_heap)

        result.append(val)

        # Put previous back if still has frequency
        if prev_freq < 0:
            heapq.heappush(max_heap, (prev_freq, prev_val))

        # Current goes to cooldown
        prev_freq, prev_val = freq + 1, val

    return result
```

**Java Solution:**
```java
public int[] rearrangeBarcodes(int[] barcodes) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int num : barcodes) {
        freq.put(num, freq.getOrDefault(num, 0) + 1);
    }

    PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
        (a, b) -> b[0] - a[0]
    );

    for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
        maxHeap.offer(new int[]{entry.getValue(), entry.getKey()});
    }

    int[] result = new int[barcodes.length];
    int idx = 0;
    int[] prev = new int[]{0, 0};

    while (!maxHeap.isEmpty()) {
        int[] curr = maxHeap.poll();
        result[idx++] = curr[1];

        if (prev[0] > 0) {
            maxHeap.offer(prev);
        }

        curr[0]--;
        prev = curr;
    }

    return result;
}
```

**Time Complexity:** O(n log k) where k is number of unique values
**Space Complexity:** O(k)

**Key Insight:** Problem guarantees solution exists. Always picking most frequent available element ensures valid arrangement.

---

## Additional Practice Problems

### 4. LC 358: Rearrange String k Distance Apart
**Difficulty:** Hard

**Why It's Good Practice:**
- Extends reorganize string to distance k instead of 1
- Requires queue to track cooldown periods
- More complex state management
- Good for understanding cooldown mechanisms

**Problem:** Rearrange string so same characters are at least k distance apart.

**Approach:**
- Use max-heap for available characters
- Use queue to track characters in cooldown (char, remaining_freq, available_at)
- Simulate time, make characters available after k time units
- If we need to advance time but heap is empty (and queue not empty), impossible

**Python Solution:**
```python
from collections import Counter
import heapq

def rearrangeString(s, k):
    if k == 0:
        return s

    freq = Counter(s)
    max_heap = [(-f, c) for c, f in freq.items()]
    heapq.heapify(max_heap)

    result = []
    queue = []  # (char, freq, available_at)

    while max_heap or queue:
        # Make available characters whose cooldown expired
        while queue and queue[0][2] <= len(result):
            _, f, char, _ = queue.pop(0)
            heapq.heappush(max_heap, (f, char))

        if max_heap:
            f, char = heapq.heappop(max_heap)
            result.append(char)

            if f + 1 < 0:
                queue.append((char, f + 1, len(result) + k))
        else:
            # Can't proceed (impossible)
            if queue:
                return ""
            break

    return ''.join(result)
```

**Time Complexity:** O(n log k)
**Space Complexity:** O(k)

---

### 5. LC 1953: Maximum Number of Weeks for Which You Can Work
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar reasoning to task scheduling
- Tests understanding of balance between max and rest
- Greedy calculation without simulation
- Good for mathematical insight

**Problem:** Array of milestones per project. Each week work on one milestone. Can't work on same project for consecutive weeks. Find maximum weeks you can work.

**Approach:**
- If max_milestones ≤ sum_of_rest + 1, can complete all
- Otherwise, limited by balance: can do 2 * sum_of_rest + 1 weeks
- Similar to task scheduling: most frequent task limits throughput

**Python Solution:**
```python
def numberOfWeeks(milestones):
    total = sum(milestones)
    max_milestone = max(milestones)
    rest = total - max_milestone

    # If max is not too large, can complete all
    if max_milestone <= rest + 1:
        return total

    # Otherwise, limited by balance
    return 2 * rest + 1
```

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 6. LC 1882: Process Tasks Using Servers
**Difficulty:** Medium

**Why It's Good Practice:**
- Scheduling with server assignment
- Use two heaps: available and busy servers
- Time-based simulation with priority queues
- Complex but realistic scheduling scenario

**Problem:** Assign tasks to servers (with weights). When multiple servers available, pick lowest weight, then lowest index. Find which server handles each task.

**Approach:**
- Two heaps: available (weight, index) and busy (free_at, weight, index)
- For each task, advance time to when it arrives or a server frees
- Assign to best available server
- Move server to busy heap with completion time

**Python Solution:**
```python
import heapq

def assignTasks(servers, tasks):
    # Available heap: (weight, index)
    available = [(servers[i], i) for i in range(len(servers))]
    heapq.heapify(available)

    # Busy heap: (free_time, weight, index)
    busy = []

    result = []
    time = 0

    for task_idx, task_duration in enumerate(tasks):
        time = max(time, task_idx)

        # Free up servers that are available now
        while busy and busy[0][0] <= time:
            free_time, weight, idx = heapq.heappop(busy)
            heapq.heappush(available, (weight, idx))

        # If no server available, advance time
        if not available:
            free_time, weight, idx = heapq.heappop(busy)
            time = free_time
            heapq.heappush(available, (weight, idx))

            # Free up all servers available at this time
            while busy and busy[0][0] <= time:
                free_time, weight, idx = heapq.heappop(busy)
                heapq.heappush(available, (weight, idx))

        # Assign to best available server
        weight, idx = heapq.heappop(available)
        result.append(idx)

        # Server becomes busy
        heapq.heappush(busy, (time + task_duration, weight, idx))

    return result
```

**Time Complexity:** O(n log m + m log m) where n=tasks, m=servers
**Space Complexity:** O(m)

---

## When Greedy Fails

While task scheduling often uses greedy approaches effectively, here are scenarios where greedy alone fails:

### Counterexample 1: Task Scheduling with Dependencies
**Problem:** Tasks have precedence constraints (must complete task A before task B).

**Why Greedy Fails:**
```
Tasks: A(freq=5), B(freq=1), C(freq=1)
Cooldown: n=2
Dependency: Must do B before C

Greedy (frequency): A B A C A ... might schedule C before B
Need topological sort + scheduling
```

**Correct Approach:** Topological sort followed by constrained scheduling.

---

### Counterexample 2: Weighted Task Scheduling
**Problem:** Tasks have values/priorities. Maximize value completed within time limit.

**Why Greedy Fails:**
```
Tasks with (duration, value, cooldown):
A: (1, 10, 2)
B: (1, 8, 0)
C: (1, 8, 0)
Time limit: 3

Greedy (value): A B wait → value = 18
Optimal: B C A → value = 26 (if possible)
Or: B C B → value = 24

Need to consider cooldown and value together.
```

**Correct Approach:** Dynamic programming or branch-and-bound.

---

### Counterexample 3: Minimum Total Completion Time
**Problem:** Minimize sum of completion times (sum of finish times for all tasks).

**Why Greedy Fails:**
```
Tasks with processing times: [5, 1, 1]
Cooldown: 0

Greedy (longest first): 5, 1, 1
  Completion times: 5, 6, 7 → sum = 18

Optimal (shortest first): 1, 1, 5
  Completion times: 1, 2, 7 → sum = 10

Need shortest-job-first for this metric.
```

**Correct Approach:** Shortest Job First (SJF) scheduling.

---

## Common Pitfalls

1. **Wrong Heap Type**
   ```python
   # WRONG: Using min-heap for most frequent
   heap = list(freq.values())
   heapq.heapify(heap)

   # CORRECT: Use negative for max-heap behavior
   heap = [-f for f in freq.values()]
   heapq.heapify(heap)
   ```

2. **Not Checking Feasibility**
   ```python
   # WRONG: Assuming solution always exists
   # (True for LC 1054, but not LC 767)

   # CORRECT: Check if max_freq > (n + 1) // 2
   if max(freq.values()) > (len(s) + 1) // 2:
       return ""
   ```

3. **Forgetting to Put Character Back**
   ```python
   # WRONG: Losing characters that still have frequency
   if prev_freq < 0:
       # Forgot to push back!
       pass

   # CORRECT: Push back to heap
   if prev_freq < 0:
       heapq.heappush(max_heap, (prev_freq, prev_char))
   ```

4. **Incorrect Formula Application**
   ```python
   # WRONG: Forgetting to take max with total tasks
   return (max_freq - 1) * (n + 1) + max_count

   # CORRECT: Can't be less than total tasks
   return max((max_freq - 1) * (n + 1) + max_count, len(tasks))
   ```

5. **Off-by-One in Cooldown**
   ```python
   # WRONG: Available after k-1 positions
   available_at = current_time + k - 1

   # CORRECT: Available after k positions
   available_at = current_time + k
   ```

6. **Not Handling Idle Time Correctly**
   ```python
   # WRONG: Counting idle in wrong place
   time += 1  # Always incrementing

   # CORRECT: Only increment if tasks remain
   if max_heap or temp:
       time += 1
   ```

## Tips and Tricks

1. **Frequency-Based Ordering**
   - Most frequent tasks should be scheduled first
   - They're most likely to cause conflicts/idle time
   - Spread them out to minimize waiting

2. **Math Formula for Task Scheduler**
   ```
   min_time = (max_freq - 1) * (n + 1) + max_count
   answer = max(min_time, len(tasks))
   ```
   - Memorize and understand this formula
   - Saves time compared to simulation

3. **Feasibility Check for Reorganize**
   ```python
   if max_freq > (len(s) + 1) // 2:
       return ""  # Impossible
   ```
   - Quick check before attempting rearrangement

4. **Previous Character Cooldown Pattern**
   ```python
   prev_freq, prev_char = 0, ''
   while heap:
       freq, char = heappop(heap)
       result.append(char)
       if prev_freq < 0:
           heappush(heap, (prev_freq, prev_char))
       prev_freq, prev_char = freq + 1, char
   ```
   - Standard pattern for n=1 cooldown

5. **Queue for Longer Cooldowns**
   - For cooldown > 1, use queue to track availability
   - Store (char, freq, available_at)
   - Check queue at each time step

6. **Two-Heap Pattern for Server Scheduling**
   - available heap: (priority, id)
   - busy heap: (free_time, priority, id)
   - Move between heaps as time advances

7. **Simulation vs Formula**
   - Simple problems: use formula (faster)
   - Complex constraints: simulation (clearer)
   - Both have similar complexity

## Complexity Analysis Summary

| Problem | Time | Space | Notes |
|---------|------|-------|-------|
| Task Scheduler (LC 621) | O(n) | O(1) | Using formula, 26 tasks max |
| Task Scheduler (Simulation) | O(n log k) | O(k) | Using heap |
| Reorganize String (LC 767) | O(n log k) | O(k) | Heap-based |
| Rearrange Barcodes (LC 1054) | O(n log k) | O(k) | Same as LC 767 |
| K Distance Apart (LC 358) | O(n log k) | O(k) | With cooldown queue |
| Server Assignment (LC 1882) | O(n log m) | O(m) | n=tasks, m=servers |

## Related Patterns
- Pattern 42: Top K Elements (frequency-based priority queue)
- Pattern 45: Scheduling/Minimum Cost (heap for scheduling)
- Pattern 53: Interval Merging (scheduling meetings)
- Greedy Algorithms (local optimal choices)

---

**Next Pattern:** [Pattern 58: Sorting-Based Greedy](../Pattern-58-Sorting-Based/README.md)
