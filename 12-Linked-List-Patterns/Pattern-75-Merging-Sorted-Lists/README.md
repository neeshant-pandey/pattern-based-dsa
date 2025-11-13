# Pattern 75: Merging Sorted Lists

## Overview
The Merging Sorted Lists pattern combines two or more sorted linked lists into a single sorted list by comparing values and rearranging pointers. This pattern is fundamental for understanding merge operations and forms the basis for merge sort on linked lists. It can be extended to merge k sorted lists using heaps or divide-and-conquer.

## Key Characteristics
- Compares heads of lists and picks smaller value
- Uses dummy node to simplify head handling
- Can merge 2 lists in O(n+m) time
- For k lists: O(Nk log k) using heap, where N is total nodes
- Space Complexity: O(1) for iterative merging, O(k) for heap
- Maintains sorted order throughout

## When to Use This Pattern
- Merging two or more sorted lists
- Implementing merge sort for linked lists
- Combining sorted data from multiple sources
- K-way merge problems
- External sorting scenarios
- Priority-based list merging

## Template Code

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def merge_two_lists(l1, l2):
    """
    Merge two sorted linked lists
    """
    dummy = ListNode(0)
    curr = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next

    # Attach remaining nodes
    curr.next = l1 if l1 else l2

    return dummy.next

def merge_k_lists(lists):
    """
    Merge k sorted linked lists using divide and conquer
    """
    if not lists:
        return None
    if len(lists) == 1:
        return lists[0]

    mid = len(lists) // 2
    left = merge_k_lists(lists[:mid])
    right = merge_k_lists(lists[mid:])

    return merge_two_lists(left, right)
```

```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

class Solution {
    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;

        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }

        curr.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```

## Visual Representation

```
Merging two sorted lists:

List 1: 1 -> 3 -> 5 -> null
List 2: 2 -> 4 -> 6 -> null

Step by step:
dummy -> 1 (pick 1, advance l1)
dummy -> 1 -> 2 (pick 2, advance l2)
dummy -> 1 -> 2 -> 3 (pick 3, advance l1)
dummy -> 1 -> 2 -> 3 -> 4 (pick 4, advance l2)
dummy -> 1 -> 2 -> 3 -> 4 -> 5 (pick 5, advance l1)
dummy -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 (attach remaining)

Result: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> null

Merging k lists using divide and conquer:
[L1, L2, L3, L4, L5, L6, L7, L8]
       ↓ Divide
[L1,L2,L3,L4]  [L5,L6,L7,L8]
     ↓ Divide      ↓ Divide
[L1,L2] [L3,L4]  [L5,L6] [L7,L8]
  ↓       ↓        ↓       ↓
Merge   Merge    Merge   Merge
  ↓       ↓        ↓       ↓
  M1      M2       M3      M4
     ↓ Merge          ↓ Merge
     M12              M34
          ↓ Merge
           Final
```

## Problems from Spreadsheet

### 1. LC 21: Merge Two Sorted Lists
**Difficulty:** Easy

**Problem:** Merge two sorted linked lists into one sorted list.

**Approach:**
- Use dummy node to avoid head special case
- Compare values at current positions of both lists
- Attach smaller node to result
- Move pointer in that list forward
- Continue until one list is exhausted
- Attach remaining list

**Time Complexity:** O(n + m)
**Space Complexity:** O(1)

**Code:**
```python
def mergeTwoLists(l1, l2):
    # Iterative approach
    dummy = ListNode(0)
    curr = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next

    curr.next = l1 if l1 else l2

    return dummy.next

# Recursive approach
def mergeTwoLists(l1, l2):
    if not l1:
        return l2
    if not l2:
        return l1

    if l1.val <= l2.val:
        l1.next = mergeTwoLists(l1.next, l2)
        return l1
    else:
        l2.next = mergeTwoLists(l1, l2.next)
        return l2
```

---

### 2. LC 23: Merge k Sorted Lists
**Difficulty:** Hard

**Problem:** Merge k sorted linked lists into one sorted list.

**Approach:**
- Method 1: Divide and Conquer - pair up lists and merge
- Method 2: Min Heap - use priority queue to track smallest elements
- Method 3: Sequential merging (less efficient)
- Divide and conquer gives O(Nk log k) where N is average list length

**Time Complexity:** O(Nk log k) for both heap and D&C
**Space Complexity:** O(k) for heap, O(log k) for D&C recursion

**Code:**
```python
# Method 1: Divide and Conquer
def mergeKLists(lists):
    if not lists:
        return None
    if len(lists) == 1:
        return lists[0]

    mid = len(lists) // 2
    left = mergeKLists(lists[:mid])
    right = mergeKLists(lists[mid:])

    return mergeTwoLists(left, right)

def mergeTwoLists(l1, l2):
    dummy = ListNode(0)
    curr = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next

    curr.next = l1 if l1 else l2
    return dummy.next

# Method 2: Min Heap
import heapq

def mergeKLists(lists):
    heap = []
    dummy = ListNode(0)
    curr = dummy

    # Add first node from each list to heap
    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))

    # Process heap
    while heap:
        val, i, node = heapq.heappop(heap)
        curr.next = node
        curr = curr.next

        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))

    return dummy.next

# Method 3: Iterative Divide and Conquer (more space efficient)
def mergeKLists(lists):
    if not lists:
        return None

    while len(lists) > 1:
        merged = []
        for i in range(0, len(lists), 2):
            l1 = lists[i]
            l2 = lists[i + 1] if i + 1 < len(lists) else None
            merged.append(mergeTwoLists(l1, l2))
        lists = merged

    return lists[0]
```

---

## Additional Practice Problems

### 3. LC 1634: Merge In Between Linked Lists
**Difficulty:** Medium

**Why It's Good Practice:**
- Combines list traversal with merging
- Practice with pointer manipulation
- Understanding list connections

**Code:**
```python
def mergeInBetween(list1, a, b, list2):
    # Find node before position a
    prev_a = list1
    for _ in range(a - 1):
        prev_a = prev_a.next

    # Find node at position b
    node_b = prev_a
    for _ in range(b - a + 2):
        node_b = node_b.next

    # Connect list2
    prev_a.next = list2

    # Find end of list2
    end = list2
    while end.next:
        end = end.next

    # Connect to node after b
    end.next = node_b

    return list1
```

---

### 4. LC 148: Sort List
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses merge sort on linked list
- Combines finding middle with merging
- Complete sorting algorithm implementation

**Code:**
```python
def sortList(head):
    if not head or not head.next:
        return head

    # Find middle using fast/slow pointers
    slow = fast = head
    prev = None

    while fast and fast.next:
        prev = slow
        slow = slow.next
        fast = fast.next.next

    # Split list
    prev.next = None

    # Recursively sort both halves
    left = sortList(head)
    right = sortList(slow)

    # Merge sorted halves
    return mergeTwoLists(left, right)

def mergeTwoLists(l1, l2):
    dummy = ListNode(0)
    curr = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next

    curr.next = l1 if l1 else l2
    return dummy.next
```

---

## Common Pitfalls

1. **Not handling null lists:**
   ```python
   # Wrong: Will crash if l1 or l2 is None
   while l1 and l2:
       # ...
   # Missing final attachment
   # return dummy.next

   # Correct:
   curr.next = l1 if l1 else l2
   ```

2. **Losing reference to remaining nodes:**
   - Always attach remaining list after while loop
   - Check which list has remaining nodes

3. **Heap comparison issues with nodes:**
   ```python
   # In Python 3, comparing ListNode objects fails
   # Need to use tuple with unique identifier
   heapq.heappush(heap, (node.val, index, node))
   ```

4. **Stack overflow with recursion:**
   - Deep recursion for large lists
   - Prefer iterative for k-list merge

## Tips and Tricks

1. **Always use dummy node:**
   ```python
   dummy = ListNode(0)
   curr = dummy
   # Simplifies edge cases
   return dummy.next
   ```

2. **Divide and conquer for k lists:**
   ```python
   # More efficient than sequential merging
   # O(Nk log k) vs O(Nk²)
   ```

3. **Recursive merge template:**
   ```python
   def merge(l1, l2):
       if not l1: return l2
       if not l2: return l1

       if l1.val <= l2.val:
           l1.next = merge(l1.next, l2)
           return l1
       else:
           l2.next = merge(l1, l2.next)
           return l2
   ```

4. **For k-way merge with heap:**
   ```python
   # Include index to break ties
   heap.append((node.val, idx, node))
   ```

## Pattern Variations

### Two List Merge (Iterative)
```python
def merge_two(l1, l2):
    dummy = ListNode(0)
    curr = dummy

    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next

    curr.next = l1 or l2
    return dummy.next
```

### K List Merge (Divide & Conquer)
```python
def merge_k(lists):
    if not lists: return None
    if len(lists) == 1: return lists[0]

    mid = len(lists) // 2
    left = merge_k(lists[:mid])
    right = merge_k(lists[mid:])
    return merge_two(left, right)
```

### K List Merge (Heap)
```python
def merge_k_heap(lists):
    import heapq
    heap = []

    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))

    dummy = ListNode(0)
    curr = dummy

    while heap:
        val, i, node = heapq.heappop(heap)
        curr.next = node
        curr = curr.next
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))

    return dummy.next
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge 2 Lists | O(n + m) | O(1) | Iterative |
| Merge 2 Lists (Recursive) | O(n + m) | O(n + m) | Call stack |
| Merge k Lists (D&C) | O(Nk log k) | O(log k) | Recursion stack |
| Merge k Lists (Heap) | O(Nk log k) | O(k) | Heap size |
| Merge k Lists (Sequential) | O(Nk²) | O(1) | Inefficient |

## Related Patterns
- Pattern 74: In-place Reversal
- Pattern 42: Top K Elements (for heap-based merge)
- Pattern 44: K-Way Merge
- Pattern 2: Fast & Slow Pointers (for finding middle)

---

**Previous Pattern:** [Pattern 74: In-place Reversal](../Pattern-74-In-Place-Reversal/README.md)
**Next Pattern:** [Pattern 76: Number Addition](../Pattern-76-Number-Addition/README.md)
