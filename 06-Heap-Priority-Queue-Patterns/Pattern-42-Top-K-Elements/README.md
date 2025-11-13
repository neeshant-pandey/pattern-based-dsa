# Pattern 42: Top K Elements

## Overview
The Top K Elements pattern uses a heap (priority queue) to efficiently find and maintain the K largest or smallest elements from a dataset. This pattern is fundamental for problems involving ranking, finding extremes, or maintaining a running set of top/bottom elements.

## Key Characteristics
- Uses min-heap for K largest elements, max-heap for K smallest elements
- Maintains heap of size K for optimal space efficiency
- Heap operations are O(log K) for insertion and deletion
- Time Complexity: O(n log K) where n is the number of elements
- Space Complexity: O(K) for the heap

## When to Use This Pattern
- Finding K largest or smallest elements in a collection
- Finding the Kth largest/smallest element
- Maintaining a dynamic set of top K elements
- Problems involving frequency counts and rankings
- Last stone weight problems
- Distance-based problems (K closest points)

## Template Code

```python
import heapq

def top_k_largest(nums, k):
    """
    Template for finding K largest elements using min-heap
    """
    # Use min-heap of size K
    # Smallest element at top, so we can pop when size > K
    min_heap = []

    for num in nums:
        heapq.heappush(min_heap, num)

        # Maintain heap size of K
        if len(min_heap) > k:
            heapq.heappop(min_heap)

    # Heap contains K largest elements
    return min_heap

def top_k_smallest(nums, k):
    """
    Template for finding K smallest elements using max-heap
    """
    # Python heapq is min-heap, use negative values for max-heap
    max_heap = []

    for num in nums:
        heapq.heappush(max_heap, -num)

        if len(max_heap) > k:
            heapq.heappop(max_heap)

    # Convert back to positive and return
    return [-x for x in max_heap]

def kth_largest(nums, k):
    """
    Template for finding Kth largest element
    """
    min_heap = []

    for num in nums:
        heapq.heappush(min_heap, num)
        if len(min_heap) > k:
            heapq.heappop(min_heap)

    # Top of min-heap is Kth largest
    return min_heap[0]
```

```java
import java.util.*;

class Solution {
    public List<Integer> topKLargest(int[] nums, int k) {
        // Min-heap for K largest elements
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        for (int num : nums) {
            minHeap.offer(num);

            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }

        return new ArrayList<>(minHeap);
    }

    public List<Integer> topKSmallest(int[] nums, int k) {
        // Max-heap for K smallest elements
        PriorityQueue<Integer> maxHeap = new PriorityQueue<>(
            Collections.reverseOrder()
        );

        for (int num : nums) {
            maxHeap.offer(num);

            if (maxHeap.size() > k) {
                maxHeap.poll();
            }
        }

        return new ArrayList<>(maxHeap);
    }

    public int kthLargest(int[] nums, int k) {
        PriorityQueue<Integer> minHeap = new PriorityQueue<>();

        for (int num : nums) {
            minHeap.offer(num);
            if (minHeap.size() > k) {
                minHeap.poll();
            }
        }

        return minHeap.peek();
    }
}
```

## Problems from Spreadsheet

### 1. LC 215: Kth Largest Element in an Array
**Difficulty:** Medium

**Problem:** Find the kth largest element in an unsorted array.

**Approach:**
- Use min-heap of size k
- As we iterate through array, maintain heap size of k
- The root of min-heap will be the kth largest element
- Elements larger than kth largest push out smaller elements

**Python Solution:**
```python
def findKthLargest(nums, k):
    min_heap = []

    for num in nums:
        heapq.heappush(min_heap, num)
        if len(min_heap) > k:
            heapq.heappop(min_heap)

    return min_heap[0]
```

**Java Solution:**
```java
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();

    for (int num : nums) {
        minHeap.offer(num);
        if (minHeap.size() > k) {
            minHeap.poll();
        }
    }

    return minHeap.peek();
}
```

**Time Complexity:** O(n log k)
**Space Complexity:** O(k)

---

### 2. LC 347: Top K Frequent Elements
**Difficulty:** Medium

**Problem:** Return the k most frequent elements from an array.

**Approach:**
- Count frequency of each element using hash map
- Use min-heap of size k to store (frequency, element) pairs
- Heap ordered by frequency keeps k most frequent elements
- Alternative: Use bucket sort for O(n) time

**Python Solution:**
```python
def topKFrequent(nums, k):
    # Count frequencies
    count = {}
    for num in nums:
        count[num] = count.get(num, 0) + 1

    # Min-heap of size k, ordered by frequency
    min_heap = []
    for num, freq in count.items():
        heapq.heappush(min_heap, (freq, num))
        if len(min_heap) > k:
            heapq.heappop(min_heap)

    # Extract elements
    return [num for freq, num in min_heap]
```

**Java Solution:**
```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    for (int num : nums) {
        count.put(num, count.getOrDefault(num, 0) + 1);
    }

    PriorityQueue<int[]> minHeap = new PriorityQueue<>(
        (a, b) -> a[1] - b[1]  // Compare by frequency
    );

    for (Map.Entry<Integer, Integer> entry : count.entrySet()) {
        minHeap.offer(new int[]{entry.getKey(), entry.getValue()});
        if (minHeap.size() > k) {
            minHeap.poll();
        }
    }

    int[] result = new int[k];
    for (int i = 0; i < k; i++) {
        result[i] = minHeap.poll()[0];
    }

    return result;
}
```

**Time Complexity:** O(n log k)
**Space Complexity:** O(n)

---

### 3. LC 451: Sort Characters By Frequency
**Difficulty:** Medium

**Problem:** Sort characters in a string by frequency in descending order.

**Approach:**
- Count frequency of each character
- Use max-heap to sort by frequency
- Build result string by extracting from heap
- Alternative: Use bucket sort for linear time

**Python Solution:**
```python
def frequencySort(s):
    # Count frequencies
    count = {}
    for char in s:
        count[char] = count.get(char, 0) + 1

    # Max-heap (use negative frequencies)
    max_heap = []
    for char, freq in count.items():
        heapq.heappush(max_heap, (-freq, char))

    # Build result
    result = []
    while max_heap:
        freq, char = heapq.heappop(max_heap)
        result.append(char * (-freq))

    return ''.join(result)
```

**Java Solution:**
```java
public String frequencySort(String s) {
    Map<Character, Integer> count = new HashMap<>();
    for (char c : s.toCharArray()) {
        count.put(c, count.getOrDefault(c, 0) + 1);
    }

    PriorityQueue<Character> maxHeap = new PriorityQueue<>(
        (a, b) -> count.get(b) - count.get(a)
    );
    maxHeap.addAll(count.keySet());

    StringBuilder result = new StringBuilder();
    while (!maxHeap.isEmpty()) {
        char c = maxHeap.poll();
        int freq = count.get(c);
        for (int i = 0; i < freq; i++) {
            result.append(c);
        }
    }

    return result.toString();
}
```

**Time Complexity:** O(n log k) where k is number of unique characters
**Space Complexity:** O(n)

---

### 4. LC 506: Relative Ranks
**Difficulty:** Easy

**Problem:** Given scores of athletes, assign ranks: 1st place gets "Gold Medal", 2nd gets "Silver Medal", 3rd gets "Bronze Medal", others get their rank number.

**Approach:**
- Use max-heap to sort scores in descending order
- Map each score to its rank
- Build result array by looking up each original score

**Python Solution:**
```python
def findRelativeRanks(score):
    # Max-heap with (score, index) pairs
    max_heap = []
    for i, s in enumerate(score):
        heapq.heappush(max_heap, (-s, i))

    result = [''] * len(score)
    rank = 1

    while max_heap:
        _, idx = heapq.heappop(max_heap)
        if rank == 1:
            result[idx] = "Gold Medal"
        elif rank == 2:
            result[idx] = "Silver Medal"
        elif rank == 3:
            result[idx] = "Bronze Medal"
        else:
            result[idx] = str(rank)
        rank += 1

    return result
```

**Java Solution:**
```java
public String[] findRelativeRanks(int[] score) {
    PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
        (a, b) -> b[0] - a[0]  // Sort by score descending
    );

    for (int i = 0; i < score.length; i++) {
        maxHeap.offer(new int[]{score[i], i});
    }

    String[] result = new String[score.length];
    int rank = 1;

    while (!maxHeap.isEmpty()) {
        int[] pair = maxHeap.poll();
        int idx = pair[1];

        if (rank == 1) {
            result[idx] = "Gold Medal";
        } else if (rank == 2) {
            result[idx] = "Silver Medal";
        } else if (rank == 3) {
            result[idx] = "Bronze Medal";
        } else {
            result[idx] = String.valueOf(rank);
        }
        rank++;
    }

    return result;
}
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(n)

---

### 5. LC 703: Kth Largest Element in a Stream
**Difficulty:** Easy

**Problem:** Design a class to find the kth largest element in a stream.

**Approach:**
- Maintain min-heap of size k
- The root is always the kth largest element
- When adding new element, push to heap and maintain size k
- Efficient for streaming data

**Python Solution:**
```python
class KthLargest:
    def __init__(self, k, nums):
        self.k = k
        self.min_heap = []

        for num in nums:
            self.add(num)

    def add(self, val):
        heapq.heappush(self.min_heap, val)
        if len(self.min_heap) > self.k:
            heapq.heappop(self.min_heap)

        return self.min_heap[0]
```

**Java Solution:**
```java
class KthLargest {
    private PriorityQueue<Integer> minHeap;
    private int k;

    public KthLargest(int k, int[] nums) {
        this.k = k;
        this.minHeap = new PriorityQueue<>();

        for (int num : nums) {
            add(num);
        }
    }

    public int add(int val) {
        minHeap.offer(val);
        if (minHeap.size() > k) {
            minHeap.poll();
        }

        return minHeap.peek();
    }
}
```

**Time Complexity:** O(log k) per add operation
**Space Complexity:** O(k)

---

### 6. LC 973: K Closest Points to Origin
**Difficulty:** Medium

**Problem:** Find k closest points to origin (0, 0) from array of points.

**Approach:**
- Calculate distance for each point (can use squared distance to avoid sqrt)
- Use max-heap of size k to maintain k closest points
- Max-heap allows us to remove farthest point when size exceeds k

**Python Solution:**
```python
def kClosest(points, k):
    # Max-heap with (-distance, point)
    max_heap = []

    for x, y in points:
        dist = x * x + y * y
        heapq.heappush(max_heap, (-dist, [x, y]))

        if len(max_heap) > k:
            heapq.heappop(max_heap)

    return [point for _, point in max_heap]
```

**Java Solution:**
```java
public int[][] kClosest(int[][] points, int k) {
    PriorityQueue<int[]> maxHeap = new PriorityQueue<>(
        (a, b) -> (b[0] * b[0] + b[1] * b[1]) -
                  (a[0] * a[0] + a[1] * a[1])
    );

    for (int[] point : points) {
        maxHeap.offer(point);
        if (maxHeap.size() > k) {
            maxHeap.poll();
        }
    }

    int[][] result = new int[k][2];
    for (int i = 0; i < k; i++) {
        result[i] = maxHeap.poll();
    }

    return result;
}
```

**Time Complexity:** O(n log k)
**Space Complexity:** O(k)

---

### 7. LC 1046: Last Stone Weight
**Difficulty:** Easy

**Problem:** Smash two heaviest stones together repeatedly. If weights are x and y (x <= y), the stone of weight y - x remains. Return weight of last stone.

**Approach:**
- Use max-heap to always access two heaviest stones
- Simulate the smashing process
- Keep going until 0 or 1 stone remains

**Python Solution:**
```python
def lastStoneWeight(stones):
    # Max-heap (use negative values)
    max_heap = [-s for s in stones]
    heapq.heapify(max_heap)

    while len(max_heap) > 1:
        first = -heapq.heappop(max_heap)   # Heaviest
        second = -heapq.heappop(max_heap)  # Second heaviest

        if first != second:
            heapq.heappush(max_heap, -(first - second))

    return -max_heap[0] if max_heap else 0
```

**Java Solution:**
```java
public int lastStoneWeight(int[] stones) {
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(
        Collections.reverseOrder()
    );

    for (int stone : stones) {
        maxHeap.offer(stone);
    }

    while (maxHeap.size() > 1) {
        int first = maxHeap.poll();
        int second = maxHeap.poll();

        if (first != second) {
            maxHeap.offer(first - second);
        }
    }

    return maxHeap.isEmpty() ? 0 : maxHeap.peek();
}
```

**Time Complexity:** O(n log n)
**Space Complexity:** O(n)

---

### 8. LC 2558: Take Gifts From the Richest Pile
**Difficulty:** Easy

**Problem:** You have k seconds. Each second, pick the pile with max gifts, take sqrt(pile) gifts (rounded down), and leave the remaining. Return total gifts remaining after k seconds.

**Approach:**
- Use max-heap to efficiently find pile with most gifts
- For k iterations, pop max, take sqrt, and push back remainder
- Sum all remaining gifts

**Python Solution:**
```python
import math

def pickGifts(gifts, k):
    # Max-heap (use negative values)
    max_heap = [-g for g in gifts]
    heapq.heapify(max_heap)

    for _ in range(k):
        max_gifts = -heapq.heappop(max_heap)
        remaining = int(math.sqrt(max_gifts))
        heapq.heappush(max_heap, -remaining)

    return -sum(max_heap)
```

**Java Solution:**
```java
public long pickGifts(int[] gifts, int k) {
    PriorityQueue<Integer> maxHeap = new PriorityQueue<>(
        Collections.reverseOrder()
    );

    for (int gift : gifts) {
        maxHeap.offer(gift);
    }

    for (int i = 0; i < k; i++) {
        int maxGifts = maxHeap.poll();
        int remaining = (int) Math.sqrt(maxGifts);
        maxHeap.offer(remaining);
    }

    long sum = 0;
    while (!maxHeap.isEmpty()) {
        sum += maxHeap.poll();
    }

    return sum;
}
```

**Time Complexity:** O(n + k log n)
**Space Complexity:** O(n)

---

## Additional Practice Problems

### 9. LC 692: Top K Frequent Words
**Difficulty:** Medium

**Why It's Good Practice:**
- Combines frequency counting with heap operations
- Requires custom comparator (frequency desc, lexicographically asc)
- Practice with string comparison in heap
- Similar to LC 347 but with tie-breaking logic

---

### 10. LC 658: Find K Closest Elements
**Difficulty:** Medium

**Why It's Good Practice:**
- Variation on closest elements using heap
- Can solve with heap or two pointers (compare approaches)
- Good for understanding distance-based ranking
- Practice maintaining k elements with custom distance metric

---

### 11. LC 1337: The K Weakest Rows in a Matrix
**Difficulty:** Easy

**Why It's Good Practice:**
- Reinforces heap usage with multiple criteria (strength, then index)
- Practice with counting soldiers and maintaining order
- Good warm-up for more complex ranking problems
- Introduces heap with tuples/pairs

---

## Common Pitfalls

1. **Wrong heap type:** Using max-heap for k largest instead of min-heap (or vice versa)
2. **Not maintaining heap size:** Forgetting to pop when heap size exceeds k
3. **Python max-heap:** Forgetting Python heapq is min-heap only (use negative values)
4. **Comparing wrong values:** In problems with pairs/tuples, comparing by wrong field
5. **Not handling ties:** Forgetting secondary comparison criteria (e.g., lexicographic order)
6. **Heap initialization:** Not properly initializing heap with first k elements

## Tips and Tricks

1. **Min-heap for K largest:** Counterintuitive but correct - keep k largest by removing smallest
2. **Max-heap for K smallest:** Similarly, keep k smallest by removing largest
3. **Heap size = K:** Optimal space complexity by maintaining exactly k elements
4. **Python max-heap trick:** Use negative values: `heappush(heap, -val)`
5. **Custom comparator:** Java PriorityQueue allows custom Comparator for complex objects
6. **Frequency problems:** Count first, then heap - don't heap raw elements
7. **Distance problems:** Can use squared distance to avoid expensive sqrt operations
8. **Stream problems:** Heap is perfect for maintaining top k in dynamic data

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Build heap of size k from n elements | O(n log k) | O(k) |
| Find kth largest/smallest | O(n log k) | O(k) |
| Top k frequent (with counting) | O(n log k) | O(n) |
| Add to stream (LC 703) | O(log k) | O(k) |
| Heap operations (push/pop) | O(log k) | - |
| Heapify all n elements | O(n) | O(n) |

## Related Patterns
- Pattern 43: Two Heaps for Median
- Pattern 44: K-way Merge
- Pattern 45: Scheduling/Minimum Cost
- Pattern 14: Frequency Counting

---

**Next Pattern:** [Pattern 43: Two Heaps for Median](../Pattern-43-Two-Heaps-Median/README.md)
