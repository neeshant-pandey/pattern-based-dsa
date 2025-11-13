# Pattern 44: K-way Merge

## Overview
The K-way Merge pattern uses a min-heap to efficiently merge K sorted sequences into one sorted sequence. By keeping track of the smallest element from each sequence in the heap, we can build the merged result in sorted order. This pattern is fundamental for merging multiple sorted lists, matrices, or ranges.

## Key Characteristics
- Works with K sorted input sequences (arrays, lists, streams)
- Min-heap of size K tracks current minimum from each sequence
- Each heap element contains (value, sequence_id, index)
- Output produced in sorted order
- Time Complexity: O(N log K) where N is total elements
- Space Complexity: O(K) for the heap

## When to Use This Pattern
- Merging K sorted lists or arrays
- Finding smallest/largest K elements from K sorted sequences
- Merging sorted ranges or intervals
- Finding Kth smallest element in sorted matrix
- Problems involving multiple sorted data sources

## Template Code

```python
import heapq

def k_way_merge(lists):
    """
    Template for K-way merge using min-heap
    """
    min_heap = []
    result = []

    # Initialize heap with first element from each list
    for i, lst in enumerate(lists):
        if lst:  # Check if list is not empty
            heapq.heappush(min_heap, (lst[0], i, 0))

    # Extract min and add next element from same list
    while min_heap:
        val, list_idx, elem_idx = heapq.heappop(min_heap)
        result.append(val)

        # Add next element from same list
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(min_heap, (next_val, list_idx, elem_idx + 1))

    return result

def k_way_merge_generators(iterators):
    """
    Template for merging K iterators/generators
    Useful for streams or large datasets
    """
    min_heap = []

    # Initialize heap with first element from each iterator
    for i, it in enumerate(iterators):
        try:
            val = next(it)
            heapq.heappush(min_heap, (val, i, it))
        except StopIteration:
            pass

    # Extract min and get next from same iterator
    while min_heap:
        val, idx, it = heapq.heappop(min_heap)
        yield val

        try:
            next_val = next(it)
            heapq.heappush(min_heap, (next_val, idx, it))
        except StopIteration:
            pass
```

```java
import java.util.*;

class Solution {
    public List<Integer> kWayMerge(List<List<Integer>> lists) {
        List<Integer> result = new ArrayList<>();

        // Min-heap with custom comparator
        PriorityQueue<int[]> minHeap = new PriorityQueue<>(
            (a, b) -> Integer.compare(a[0], b[0])
        );

        // Initialize heap: [value, listIndex, elementIndex]
        for (int i = 0; i < lists.size(); i++) {
            if (!lists.get(i).isEmpty()) {
                minHeap.offer(new int[]{lists.get(i).get(0), i, 0});
            }
        }

        // Extract minimum and add next element
        while (!minHeap.isEmpty()) {
            int[] curr = minHeap.poll();
            int val = curr[0];
            int listIdx = curr[1];
            int elemIdx = curr[2];

            result.add(val);

            // Add next element from same list
            if (elemIdx + 1 < lists.get(listIdx).size()) {
                int nextVal = lists.get(listIdx).get(elemIdx + 1);
                minHeap.offer(new int[]{nextVal, listIdx, elemIdx + 1});
            }
        }

        return result;
    }
}
```

## Problems from Spreadsheet

### 1. LC 23: Merge k Sorted Lists
**Difficulty:** Hard

**Problem:** Merge K sorted linked lists into one sorted linked list.

**Approach:**
- Use min-heap to track smallest node from each list
- Initially add head of each list to heap
- Extract minimum, add to result, push next node from same list
- Heap ensures we always process nodes in sorted order

**Python Solution:**
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def mergeKLists(lists):
    min_heap = []

    # Initialize heap with head of each list
    for i, node in enumerate(lists):
        if node:
            heapq.heappush(min_heap, (node.val, i, node))

    dummy = ListNode(0)
    current = dummy

    while min_heap:
        val, i, node = heapq.heappop(min_heap)

        # Add to result
        current.next = node
        current = current.next

        # Add next node from same list
        if node.next:
            heapq.heappush(min_heap, (node.next.val, i, node.next))

    return dummy.next
```

**Java Solution:**
```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> minHeap = new PriorityQueue<>(
        (a, b) -> Integer.compare(a.val, b.val)
    );

    // Initialize heap
    for (ListNode node : lists) {
        if (node != null) {
            minHeap.offer(node);
        }
    }

    ListNode dummy = new ListNode(0);
    ListNode current = dummy;

    while (!minHeap.isEmpty()) {
        ListNode node = minHeap.poll();
        current.next = node;
        current = current.next;

        if (node.next != null) {
            minHeap.offer(node.next);
        }
    }

    return dummy.next;
}
```

**Time Complexity:** O(N log K) where N is total nodes, K is number of lists
**Space Complexity:** O(K)

---

### 2. LC 373: Find K Pairs with Smallest Sums
**Difficulty:** Medium

**Problem:** Given two sorted arrays, find K pairs (u, v) where u from nums1 and v from nums2, with smallest sums.

**Approach:**
- Use min-heap with (sum, index1, index2)
- Start with pairs from first element of nums1 with all of nums2
- Alternative: Start with (nums1[0], nums2[0]), expand intelligently
- For each pair popped, push next pair from same row

**Python Solution:**
```python
def kSmallestPairs(nums1, nums2, k):
    if not nums1 or not nums2:
        return []

    min_heap = []
    result = []

    # Initialize with first element of nums1 paired with first of nums2
    heapq.heappush(min_heap, (nums1[0] + nums2[0], 0, 0))
    visited = set([(0, 0)])

    while min_heap and len(result) < k:
        _, i, j = heapq.heappop(min_heap)
        result.append([nums1[i], nums2[j]])

        # Add next pairs
        if i + 1 < len(nums1) and (i + 1, j) not in visited:
            heapq.heappush(min_heap, (nums1[i + 1] + nums2[j], i + 1, j))
            visited.add((i + 1, j))

        if j + 1 < len(nums2) and (i, j + 1) not in visited:
            heapq.heappush(min_heap, (nums1[i] + nums2[j + 1], i, j + 1))
            visited.add((i, j + 1))

    return result
```

**Java Solution:**
```java
public List<List<Integer>> kSmallestPairs(int[] nums1, int[] nums2, int k) {
    List<List<Integer>> result = new ArrayList<>();
    if (nums1.length == 0 || nums2.length == 0) {
        return result;
    }

    PriorityQueue<int[]> minHeap = new PriorityQueue<>(
        (a, b) -> Integer.compare(a[0], b[0])
    );

    // Initialize with first row
    for (int j = 0; j < Math.min(nums2.length, k); j++) {
        minHeap.offer(new int[]{nums1[0] + nums2[j], 0, j});
    }

    while (!minHeap.isEmpty() && result.size() < k) {
        int[] curr = minHeap.poll();
        int i = curr[1];
        int j = curr[2];

        result.add(Arrays.asList(nums1[i], nums2[j]));

        // Add next from same column
        if (i + 1 < nums1.length) {
            minHeap.offer(new int[]{nums1[i + 1] + nums2[j], i + 1, j});
        }
    }

    return result;
}
```

**Time Complexity:** O(K log K)
**Space Complexity:** O(K)

---

### 3. LC 378: Kth Smallest Element in a Sorted Matrix
**Difficulty:** Medium

**Problem:** Given n x n matrix where each row and column is sorted, find kth smallest element.

**Approach:**
- Treat each row as a sorted list
- Use K-way merge with min-heap
- Extract k elements, the kth is the answer
- Alternative: Binary search on value range

**Python Solution:**
```python
def kthSmallest(matrix, k):
    n = len(matrix)
    min_heap = []

    # Initialize heap with first element of each row
    for r in range(min(n, k)):  # Only need k rows max
        heapq.heappush(min_heap, (matrix[r][0], r, 0))

    result = 0
    for _ in range(k):
        result, r, c = heapq.heappop(min_heap)

        # Add next element from same row
        if c + 1 < n:
            heapq.heappush(min_heap, (matrix[r][c + 1], r, c + 1))

    return result
```

**Java Solution:**
```java
public int kthSmallest(int[][] matrix, int k) {
    int n = matrix.length;
    PriorityQueue<int[]> minHeap = new PriorityQueue<>(
        (a, b) -> Integer.compare(a[0], b[0])
    );

    // Initialize with first column
    for (int r = 0; r < Math.min(n, k); r++) {
        minHeap.offer(new int[]{matrix[r][0], r, 0});
    }

    int result = 0;
    for (int i = 0; i < k; i++) {
        int[] curr = minHeap.poll();
        result = curr[0];
        int r = curr[1];
        int c = curr[2];

        if (c + 1 < n) {
            minHeap.offer(new int[]{matrix[r][c + 1], r, c + 1});
        }
    }

    return result;
}
```

**Time Complexity:** O(K log min(N, K))
**Space Complexity:** O(min(N, K))

**Alternative Binary Search Approach:**
```python
def kthSmallest(matrix, k):
    n = len(matrix)
    left, right = matrix[0][0], matrix[n-1][n-1]

    def count_less_equal(mid):
        count = 0
        j = n - 1
        for i in range(n):
            while j >= 0 and matrix[i][j] > mid:
                j -= 1
            count += j + 1
        return count

    while left < right:
        mid = (left + right) // 2
        if count_less_equal(mid) < k:
            left = mid + 1
        else:
            right = mid

    return left
```

**Time Complexity:** O(N log(max - min))
**Space Complexity:** O(1)

---

### 4. LC 632: Smallest Range Covering Elements from K Lists
**Difficulty:** Hard

**Problem:** Given K sorted lists, find smallest range that includes at least one number from each list.

**Approach:**
- Use min-heap with (value, list_idx, elem_idx)
- Track current maximum value as we process
- Range is [heap_min, current_max]
- Move window by popping min and adding next from same list
- Update best range when we find smaller one

**Python Solution:**
```python
def smallestRange(nums):
    min_heap = []
    current_max = float('-inf')

    # Initialize heap with first element from each list
    for i, lst in enumerate(nums):
        heapq.heappush(min_heap, (lst[0], i, 0))
        current_max = max(current_max, lst[0])

    result = [float('-inf'), float('inf')]

    while len(min_heap) == len(nums):
        current_min, list_idx, elem_idx = heapq.heappop(min_heap)

        # Update result if current range is smaller
        if current_max - current_min < result[1] - result[0]:
            result = [current_min, current_max]

        # Add next element from same list
        if elem_idx + 1 < len(nums[list_idx]):
            next_val = nums[list_idx][elem_idx + 1]
            heapq.heappush(min_heap, (next_val, list_idx, elem_idx + 1))
            current_max = max(current_max, next_val)
        else:
            # Can't include element from this list anymore
            break

    return result
```

**Java Solution:**
```java
public int[] smallestRange(List<List<Integer>> nums) {
    PriorityQueue<int[]> minHeap = new PriorityQueue<>(
        (a, b) -> Integer.compare(a[0], b[0])
    );

    int currentMax = Integer.MIN_VALUE;

    // Initialize heap
    for (int i = 0; i < nums.size(); i++) {
        int val = nums.get(i).get(0);
        minHeap.offer(new int[]{val, i, 0});
        currentMax = Math.max(currentMax, val);
    }

    int[] result = new int[]{Integer.MIN_VALUE, Integer.MAX_VALUE};

    while (minHeap.size() == nums.size()) {
        int[] curr = minHeap.poll();
        int currentMin = curr[0];
        int listIdx = curr[1];
        int elemIdx = curr[2];

        // Update result
        if (currentMax - currentMin < result[1] - result[0]) {
            result[0] = currentMin;
            result[1] = currentMax;
        }

        // Add next element
        if (elemIdx + 1 < nums.get(listIdx).size()) {
            int nextVal = nums.get(listIdx).get(elemIdx + 1);
            minHeap.offer(new int[]{nextVal, listIdx, elemIdx + 1});
            currentMax = Math.max(currentMax, nextVal);
        } else {
            break;
        }
    }

    return result;
}
```

**Time Complexity:** O(N log K) where N is total elements
**Space Complexity:** O(K)

---

## Additional Practice Problems

### 5. LC 786: K-th Smallest Prime Fraction
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar to finding K pairs with smallest sums
- Works with fractions formed from sorted array
- Practice with K-way merge on implicit sorted sequences
- Good for understanding heap with custom comparisons
- Can optimize by only adding necessary fractions

---

### 6. LC 719: Find K-th Smallest Pair Distance
**Difficulty:** Hard

**Why It's Good Practice:**
- Combines K-way merge concept with binary search
- Practice counting pairs efficiently
- Alternative approach to pure heap solution
- Understanding trade-offs between heap and binary search
- Good for optimization thinking

---

### 7. LC 88: Merge Sorted Array
**Difficulty:** Easy

**Why It's Good Practice:**
- Foundation problem for K-way merge (K=2 case)
- Simple two-pointer approach teaches merge basics
- Good warm-up before tackling K > 2 cases
- In-place variant teaches space optimization
- Building block for understanding merge patterns

---

## Common Pitfalls

1. **Not handling empty lists:** Forgetting to check if lists are empty before accessing
2. **Wrong heap size:** Not maintaining exactly K elements in heap initially
3. **Missing elements:** Forgetting to add next element after popping from heap
4. **Index out of bounds:** Not checking if next index is valid before pushing
5. **Comparator mistakes:** In Java, comparing wrong fields in custom comparator
6. **Visited set:** In LC 373, forgetting visited set leads to duplicates
7. **Range tracking:** In LC 632, forgetting to update max as we process

## Tips and Tricks

1. **Heap initialization:** Start with first element from each sequence
2. **Tuple format:** Use (value, sequence_id, index) for easy tracking
3. **Next element logic:** Always check bounds before adding next element
4. **K optimization:** Only initialize min(K, N) elements if K < N
5. **Python tuple comparison:** Tuples compare element-by-element, useful for multi-criteria sorting
6. **Java comparator:** For arrays in heap: `(a, b) -> Integer.compare(a[0], b[0])`
7. **Generator pattern:** For large datasets, use iterators instead of loading all data
8. **Visited tracking:** For 2D problems (pairs), use set to avoid duplicates

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Initialize heap with K lists | O(K log K) | O(K) |
| K-way merge N total elements | O(N log K) | O(K) |
| Find Kth smallest | O(K log K) | O(K) |
| Merge K sorted lists | O(N log K) | O(K) |
| Smallest range (worst case) | O(N log K) | O(K) |
| Binary search alternative | O(N log(max-min)) | O(1) |

## Related Patterns
- Pattern 42: Top K Elements
- Pattern 43: Two Heaps for Median
- Pattern 45: Scheduling/Minimum Cost
- Pattern 1: Converging Two Pointers (for K=2 merge)
- Pattern 35: Binary Search on Answer

---

**Next Pattern:** [Pattern 45: Scheduling/Minimum Cost](../Pattern-45-Scheduling-Minimum-Cost/README.md)
