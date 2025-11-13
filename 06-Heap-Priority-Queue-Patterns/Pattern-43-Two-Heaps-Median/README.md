# Pattern 43: Two Heaps for Median

## Overview
The Two Heaps pattern uses a max-heap and a min-heap together to efficiently track the median of a stream of numbers. The max-heap stores the smaller half of numbers, while the min-heap stores the larger half. This pattern provides O(1) median retrieval and O(log n) insertion.

## Key Characteristics
- Max-heap stores smaller half (left side)
- Min-heap stores larger half (right side)
- Heaps balanced: sizes differ by at most 1
- Median at top(s) of heaps for O(1) access
- Insertion: O(log n) for heap operations
- Space Complexity: O(n) to store all elements

## When to Use This Pattern
- Finding median in a data stream
- Maintaining running median as elements arrive
- Sliding window median problems
- Problems requiring quick access to "middle" elements
- Balancing two halves of a dataset

## Template Code

```python
import heapq

class MedianFinder:
    """
    Template for two heaps median pattern
    """
    def __init__(self):
        # Max-heap for smaller half (use negative values)
        self.small = []  # max-heap
        # Min-heap for larger half
        self.large = []  # min-heap

    def addNum(self, num):
        """
        Add number to data structure
        Maintain: len(small) >= len(large)
        And: len(small) - len(large) <= 1
        """
        # Add to max-heap (smaller half)
        heapq.heappush(self.small, -num)

        # Balance: largest from small should <= smallest from large
        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)

        # Balance sizes: small should have at most 1 more element
        if len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)

        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)

    def findMedian(self):
        """
        Return median in O(1) time
        """
        if len(self.small) > len(self.large):
            return -self.small[0]
        else:
            return (-self.small[0] + self.large[0]) / 2.0
```

```java
import java.util.*;

class MedianFinder {
    private PriorityQueue<Integer> small;  // max-heap
    private PriorityQueue<Integer> large;  // min-heap

    public MedianFinder() {
        small = new PriorityQueue<>(Collections.reverseOrder());
        large = new PriorityQueue<>();
    }

    public void addNum(int num) {
        // Add to max-heap (smaller half)
        small.offer(num);

        // Balance: move largest from small to large if needed
        if (!small.isEmpty() && !large.isEmpty() &&
            small.peek() > large.peek()) {
            large.offer(small.poll());
        }

        // Balance sizes
        if (large.size() > small.size()) {
            small.offer(large.poll());
        }

        if (small.size() > large.size() + 1) {
            large.offer(small.poll());
        }
    }

    public double findMedian() {
        if (small.size() > large.size()) {
            return small.peek();
        } else {
            return (small.peek() + large.peek()) / 2.0;
        }
    }
}
```

## Problems from Spreadsheet

### 1. LC 295: Find Median from Data Stream
**Difficulty:** Hard

**Problem:** Design a data structure that supports adding numbers and finding the median in O(1) time.

**Approach:**
- Maintain two heaps: max-heap for smaller half, min-heap for larger half
- Keep heaps balanced (sizes differ by at most 1)
- Median is either top of larger heap or average of both tops
- Key insight: top of max-heap <= top of min-heap

**Python Solution:**
```python
class MedianFinder:
    def __init__(self):
        self.small = []  # max-heap (negative values)
        self.large = []  # min-heap

    def addNum(self, num):
        # Always add to small first
        heapq.heappush(self.small, -num)

        # Ensure max(small) <= min(large)
        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)

        # Balance sizes: small can have at most 1 extra
        if len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)

        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)

    def findMedian(self):
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2.0
```

**Java Solution:**
```java
class MedianFinder {
    private PriorityQueue<Integer> small;
    private PriorityQueue<Integer> large;

    public MedianFinder() {
        small = new PriorityQueue<>(Collections.reverseOrder());
        large = new PriorityQueue<>();
    }

    public void addNum(int num) {
        small.offer(num);

        if (!small.isEmpty() && !large.isEmpty() &&
            small.peek() > large.peek()) {
            large.offer(small.poll());
        }

        if (large.size() > small.size()) {
            small.offer(large.poll());
        }
        if (small.size() > large.size() + 1) {
            large.offer(small.poll());
        }
    }

    public double findMedian() {
        if (small.size() > large.size()) {
            return small.peek();
        }
        return (small.peek() + large.peek()) / 2.0;
    }
}
```

**Time Complexity:**
- addNum: O(log n)
- findMedian: O(1)

**Space Complexity:** O(n)

**Key Points:**
- This is the canonical two heaps problem
- Order of operations matters: add, then balance values, then balance sizes
- Max-heap (small) typically stores one extra element for odd-length streams

---

### 2. LC 1825: Finding MK Average
**Difficulty:** Hard

**Problem:** Design MKAverage class that calculates average of middle elements after removing m smallest and m largest from last k elements.

**Approach:**
- Maintain sliding window of k elements
- Use three data structures:
  - Two heaps to track m smallest and m largest
  - Middle container for remaining elements
- Keep sum of middle elements for O(1) average calculation
- When adding/removing elements, rebalance between containers

**Python Solution:**
```python
from sortedcontainers import SortedList

class MKAverage:
    def __init__(self, m, k):
        self.m = m
        self.k = k
        self.queue = []
        self.small = SortedList()   # m smallest
        self.middle = SortedList()  # middle elements
        self.large = SortedList()   # m largest
        self.middle_sum = 0

    def addElement(self, num):
        self.queue.append(num)

        # Add to appropriate container
        if len(self.small) < self.m:
            self.small.add(num)
        elif len(self.large) < self.m:
            self.large.add(num)
        else:
            self.middle.add(num)
            self.middle_sum += num

        # Rebalance
        if len(self.queue) > self.k:
            old = self.queue.pop(0)
            if old in self.small:
                self.small.remove(old)
            elif old in self.large:
                self.large.remove(old)
            else:
                self.middle.remove(old)
                self.middle_sum -= old

        # Balance containers
        self._rebalance()

    def _rebalance(self):
        # Move elements between small, middle, large
        while len(self.small) > self.m:
            val = self.small.pop()
            self.middle.add(val)
            self.middle_sum += val

        while self.small and self.middle and self.small[-1] > self.middle[0]:
            val_small = self.small.pop()
            val_middle = self.middle.pop(0)
            self.small.add(val_middle)
            self.middle.add(val_small)
            self.middle_sum += val_small - val_middle

        while len(self.large) > self.m:
            val = self.large.pop(0)
            self.middle.add(val)
            self.middle_sum += val

        while self.large and self.middle and self.large[0] < self.middle[-1]:
            val_large = self.large.pop(0)
            val_middle = self.middle.pop()
            self.large.add(val_middle)
            self.middle.add(val_large)
            self.middle_sum += val_large - val_middle

        while len(self.small) < self.m and self.middle:
            val = self.middle.pop(0)
            self.small.add(val)
            self.middle_sum -= val

        while len(self.large) < self.m and self.middle:
            val = self.middle.pop()
            self.large.add(val)
            self.middle_sum -= val

    def calculateMKAverage(self):
        if len(self.queue) < self.k:
            return -1
        return self.middle_sum // len(self.middle)
```

**Java Solution:**
```java
class MKAverage {
    private int m, k;
    private Queue<Integer> queue;
    private TreeMap<Integer, Integer> small, middle, large;
    private long middleSum;
    private int smallSize, middleSize, largeSize;

    public MKAverage(int m, int k) {
        this.m = m;
        this.k = k;
        this.queue = new LinkedList<>();
        this.small = new TreeMap<>();
        this.middle = new TreeMap<>();
        this.large = new TreeMap<>();
        this.middleSum = 0;
        this.smallSize = 0;
        this.middleSize = 0;
        this.largeSize = 0;
    }

    public void addElement(int num) {
        queue.offer(num);
        addToMiddle(num);

        if (queue.size() > k) {
            int old = queue.poll();
            removeElement(old);
        }

        rebalance();
    }

    private void addToMiddle(int num) {
        middle.put(num, middle.getOrDefault(num, 0) + 1);
        middleSum += num;
        middleSize++;
    }

    private void removeElement(int num) {
        if (small.containsKey(num)) {
            removeFrom(small, num);
            smallSize--;
        } else if (large.containsKey(num)) {
            removeFrom(large, num);
            largeSize--;
        } else {
            removeFrom(middle, num);
            middleSum -= num;
            middleSize--;
        }
    }

    private void removeFrom(TreeMap<Integer, Integer> map, int num) {
        map.put(num, map.get(num) - 1);
        if (map.get(num) == 0) {
            map.remove(num);
        }
    }

    private void rebalance() {
        // Move from middle to small
        while (smallSize < m && middleSize > 0) {
            int val = middle.firstKey();
            removeFrom(middle, val);
            middleSum -= val;
            middleSize--;
            small.put(val, small.getOrDefault(val, 0) + 1);
            smallSize++;
        }

        // Move from middle to large
        while (largeSize < m && middleSize > 0) {
            int val = middle.lastKey();
            removeFrom(middle, val);
            middleSum -= val;
            middleSize--;
            large.put(val, large.getOrDefault(val, 0) + 1);
            largeSize++;
        }

        // Move from small to middle if needed
        while (smallSize > 0 && middleSize > 0 &&
               small.lastKey() > middle.firstKey()) {
            int smallVal = small.lastKey();
            int middleVal = middle.firstKey();
            removeFrom(small, smallVal);
            smallSize--;
            removeFrom(middle, middleVal);
            middleSum -= middleVal;
            middleSize--;
            small.put(middleVal, small.getOrDefault(middleVal, 0) + 1);
            smallSize++;
            middle.put(smallVal, middle.getOrDefault(smallVal, 0) + 1);
            middleSum += smallVal;
            middleSize++;
        }

        // Move from large to middle if needed
        while (largeSize > 0 && middleSize > 0 &&
               large.firstKey() < middle.lastKey()) {
            int largeVal = large.firstKey();
            int middleVal = middle.lastKey();
            removeFrom(large, largeVal);
            largeSize--;
            removeFrom(middle, middleVal);
            middleSum -= middleVal;
            middleSize--;
            large.put(middleVal, large.getOrDefault(middleVal, 0) + 1);
            largeSize++;
            middle.put(largeVal, middle.getOrDefault(largeVal, 0) + 1);
            middleSum += largeVal;
            middleSize++;
        }
    }

    public int calculateMKAverage() {
        if (queue.size() < k) {
            return -1;
        }
        return (int) (middleSum / middleSize);
    }
}
```

**Time Complexity:**
- addElement: O(log n) average
- calculateMKAverage: O(1)

**Space Complexity:** O(k)

**Key Points:**
- More complex variant requiring three containers
- Uses TreeMap/SortedList for efficient insertion and removal
- Maintains sum for O(1) average calculation
- Careful rebalancing required when window slides

---

## Additional Practice Problems

### 3. LC 480: Sliding Window Median
**Difficulty:** Hard

**Why It's Good Practice:**
- Combines two heaps pattern with sliding window
- Requires handling removal of elements from heaps (challenging)
- Must maintain balance while window slides
- Good preparation for LC 1825
- Can use TreeMap/SortedList or lazy deletion approach

---

### 4. LC 2102: Sequentially Ordinal Rank Tracker
**Difficulty:** Hard

**Why It's Good Practice:**
- Uses two heaps to maintain kth best element dynamically
- Similar to median but with variable k
- Requires rebalancing as k changes
- Practice with custom objects and comparators
- Good extension of two heaps concept

---

### 5. LC 703: Kth Largest Element in a Stream
**Difficulty:** Easy

**Why It's Good Practice:**
- Simpler version using single heap
- Good warm-up before tackling two heaps
- Understand why one heap suffices for kth largest
- Compare with two heaps approach for median
- Foundation for understanding heap-based streaming problems

---

## Common Pitfalls

1. **Wrong balance condition:** Not maintaining size difference <= 1
2. **Order of operations:** Balancing values before balancing sizes (or vice versa incorrectly)
3. **Odd vs even handling:** Incorrectly returning median for odd/even number of elements
4. **Python max-heap:** Forgetting to use negative values for max-heap
5. **Removal from heap:** Heaps don't support efficient removal (use TreeMap or lazy deletion)
6. **Empty heap check:** Not checking if heaps are empty before accessing tops
7. **Integer overflow:** In Java, using int for sum in MK Average (use long)

## Tips and Tricks

1. **Size invariant:** Always maintain `len(small) == len(large)` or `len(small) == len(large) + 1`
2. **Value invariant:** All elements in small <= all elements in large
3. **Add to one side first:** Simplifies logic - always add to small, then rebalance
4. **Median from sizes:**
   - If small.size > large.size: median is small.top
   - Otherwise: median is (small.top + large.top) / 2
5. **Debugging:** Print heap sizes and tops to verify invariants
6. **Removal problem:** Use TreeMap (Java) or SortedList (Python) when removal needed
7. **Lazy deletion:** Alternative - mark elements deleted, clean up periodically

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Initialize | O(1) | O(1) |
| Add element | O(log n) | O(n) total |
| Find median | O(1) | - |
| Rebalance heaps | O(log n) | - |
| Remove element (with TreeMap) | O(log n) | O(n) |
| MK Average add | O(log k) | O(k) |
| MK Average calculate | O(1) | - |

## Related Patterns
- Pattern 42: Top K Elements
- Pattern 10: Sliding Window Maximum/Minimum
- Pattern 44: K-way Merge
- Pattern 45: Scheduling/Minimum Cost

---

**Next Pattern:** [Pattern 44: K-way Merge](../Pattern-44-K-Way-Merge/README.md)
