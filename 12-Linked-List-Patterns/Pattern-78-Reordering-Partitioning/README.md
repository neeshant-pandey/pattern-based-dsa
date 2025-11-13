# Pattern 78: Reordering/Partitioning

## Overview
The Reordering/Partitioning pattern rearranges linked list nodes based on specific criteria such as value comparison, position, or alternating patterns. This includes partitioning around a pivot value, swapping adjacent nodes, rotating lists, and creating specific ordering patterns like odd-even positioning.

## Key Characteristics
- Rearranges nodes without creating new nodes
- May partition based on value or position
- Often uses multiple pointers to track different groups
- Maintains relative order within groups
- Time Complexity: O(n) for single pass
- Space Complexity: O(1) for in-place operations

## When to Use This Pattern
- Partitioning list around a pivot value
- Swapping adjacent pairs
- Rotating list by k positions
- Reordering in specific patterns (odd-even, zigzag)
- Separating nodes based on criteria
- Creating specific arrangements

## Template Code

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def partition(head, x):
    """
    Partition list: nodes < x before nodes >= x
    """
    # Two dummy nodes for two partitions
    less_dummy = ListNode(0)
    greater_dummy = ListNode(0)
    less = less_dummy
    greater = greater_dummy

    while head:
        if head.val < x:
            less.next = head
            less = less.next
        else:
            greater.next = head
            greater = greater.next
        head = head.next

    # Connect two partitions
    greater.next = None  # Important: end the list
    less.next = greater_dummy.next

    return less_dummy.next

def swap_pairs(head):
    """
    Swap every two adjacent nodes
    """
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next and prev.next.next:
        # Nodes to swap
        first = prev.next
        second = first.next

        # Swap
        first.next = second.next
        second.next = first
        prev.next = second

        # Move forward
        prev = first

    return dummy.next
```

```java
class Solution {
    public ListNode partition(ListNode head, int x) {
        ListNode lessDummy = new ListNode(0);
        ListNode greaterDummy = new ListNode(0);
        ListNode less = lessDummy;
        ListNode greater = greaterDummy;

        while (head != null) {
            if (head.val < x) {
                less.next = head;
                less = less.next;
            } else {
                greater.next = head;
                greater = greater.next;
            }
            head = head.next;
        }

        greater.next = null;
        less.next = greaterDummy.next;

        return lessDummy.next;
    }
}
```

## Visual Representation

```
Partitioning around x = 3:
Input:  1 -> 4 -> 3 -> 2 -> 5 -> 2
Output: 1 -> 2 -> 2 -> 4 -> 3 -> 5

Less than 3:    1 -> 2 -> 2
Greater/Equal:  4 -> 3 -> 5
Connect them:   1 -> 2 -> 2 -> 4 -> 3 -> 5

Swapping pairs:
Input:  1 -> 2 -> 3 -> 4
        ↓    ↓
       swap

Step 1: 2 -> 1 -> 3 -> 4
                  ↓    ↓
                 swap

Output: 2 -> 1 -> 4 -> 3

Rotating right by 2:
Input:  1 -> 2 -> 3 -> 4 -> 5
                       ↑
                  new head

Output: 4 -> 5 -> 1 -> 2 -> 3
```

## Problems from Spreadsheet

### 1. LC 24: Swap Nodes in Pairs
**Difficulty:** Medium

**Problem:** Swap every two adjacent nodes.

**Approach:**
- Use dummy node for easier head handling
- Track previous, first, and second nodes
- Rewire pointers to swap pairs
- Move prev forward by 2

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def swapPairs(head):
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while prev.next and prev.next.next:
        first = prev.next
        second = first.next

        # Swap
        first.next = second.next
        second.next = first
        prev.next = second

        # Move prev forward
        prev = first

    return dummy.next

# Recursive approach
def swapPairs(head):
    if not head or not head.next:
        return head

    # Nodes to swap
    first = head
    second = head.next

    # Swap
    first.next = swapPairs(second.next)
    second.next = first

    return second
```

---

### 2. LC 61: Rotate List
**Difficulty:** Medium

**Problem:** Rotate list to the right by k places.

**Approach:**
- Find length of list
- Calculate effective rotations: k % length
- Find new tail (at position length - k - 1)
- Make circular, then break at new tail

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def rotateRight(head, k):
    if not head or not head.next or k == 0:
        return head

    # Find length and last node
    length = 1
    tail = head
    while tail.next:
        tail = tail.next
        length += 1

    # Effective rotations
    k = k % length
    if k == 0:
        return head

    # Find new tail (at position length - k - 1)
    new_tail = head
    for _ in range(length - k - 1):
        new_tail = new_tail.next

    # New head
    new_head = new_tail.next

    # Break and reconnect
    new_tail.next = None
    tail.next = head

    return new_head

# Alternative: Make circular first
def rotateRight(head, k):
    if not head or not head.next:
        return head

    # Make circular and find length
    length = 1
    tail = head
    while tail.next:
        tail = tail.next
        length += 1

    tail.next = head  # Make circular

    # Find new tail
    k = k % length
    steps_to_new_tail = length - k - 1

    new_tail = head
    for _ in range(steps_to_new_tail):
        new_tail = new_tail.next

    new_head = new_tail.next
    new_tail.next = None

    return new_head
```

---

### 3. LC 86: Partition List
**Difficulty:** Medium

**Problem:** Partition list so all nodes < x come before nodes >= x.

**Approach:**
- Create two separate lists: less and greater
- Traverse original list, add to appropriate list
- Connect less list to greater list
- Important: Set greater list tail to None

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def partition(head, x):
    less_dummy = ListNode(0)
    greater_dummy = ListNode(0)
    less = less_dummy
    greater = greater_dummy

    while head:
        if head.val < x:
            less.next = head
            less = less.next
        else:
            greater.next = head
            greater = greater.next
        head = head.next

    # Important: end the greater list
    greater.next = None
    # Connect lists
    less.next = greater_dummy.next

    return less_dummy.next
```

---

### 4. LC 143: Reorder List
**Difficulty:** Medium

**Problem:** Reorder list to L0→Ln→L1→Ln-1→L2→Ln-2→...

**Approach:**
- Find middle using fast/slow pointers
- Reverse second half
- Merge two halves alternately
- Three-step process

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def reorderList(head):
    if not head or not head.next:
        return

    # Step 1: Find middle
    slow = fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    # Step 2: Reverse second half
    second = slow.next
    slow.next = None  # Split list

    prev = None
    while second:
        next_node = second.next
        second.next = prev
        prev = second
        second = next_node

    second = prev  # Head of reversed second half

    # Step 3: Merge two halves
    first = head
    while second:
        # Save next pointers
        first_next = first.next
        second_next = second.next

        # Interleave
        first.next = second
        second.next = first_next

        # Move forward
        first = first_next
        second = second_next

# Alternative: Using list/array
def reorderList(head):
    if not head:
        return

    # Store nodes in array
    nodes = []
    curr = head
    while curr:
        nodes.append(curr)
        curr = curr.next

    # Reorder using two pointers
    left, right = 0, len(nodes) - 1

    while left < right:
        nodes[left].next = nodes[right]
        left += 1

        if left == right:
            break

        nodes[right].next = nodes[left]
        right -= 1

    nodes[left].next = None
```

---

### 5. LC 328: Odd Even Linked List
**Difficulty:** Medium

**Problem:** Group all odd-indexed nodes together followed by even-indexed nodes.

**Approach:**
- Two pointers: one for odd, one for even
- Build odd and even lists separately
- Connect odd list to even list
- Indices start at 1

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def oddEvenList(head):
    if not head or not head.next:
        return head

    odd = head
    even = head.next
    even_head = even

    while even and even.next:
        # Connect odd nodes
        odd.next = even.next
        odd = odd.next

        # Connect even nodes
        even.next = odd.next
        even = even.next

    # Connect odd list to even list
    odd.next = even_head

    return head
```

---

## Common Pitfalls

1. **Not ending the list properly:**
   ```python
   # Wrong: Creates cycle
   less.next = greater_dummy.next
   # Missing: greater.next = None

   # Correct:
   greater.next = None
   less.next = greater_dummy.next
   ```

2. **Losing node references:**
   ```python
   # Save next pointers before modifying
   first_next = first.next
   second_next = second.next
   # Then modify pointers
   ```

3. **Off-by-one in rotation:**
   ```python
   # Effective rotations
   k = k % length
   # Not just using k directly
   ```

4. **Not handling edge cases:**
   - Empty list
   - Single node
   - k = 0 or k = multiple of length

## Tips and Tricks

1. **Use dummy nodes for partitioning:**
   ```python
   less_dummy = ListNode(0)
   greater_dummy = ListNode(0)
   # Simplifies code
   ```

2. **For rotation, make circular first:**
   ```python
   # Connect tail to head
   tail.next = head
   # Find new tail
   # Break circle
   ```

3. **For reordering, think in steps:**
   ```python
   # 1. Find middle
   # 2. Reverse second half
   # 3. Merge alternately
   ```

4. **Pattern for swapping:**
   ```python
   # Save next pointers
   # Rewire current nodes
   # Move forward
   ```

## Pattern Variations

### Partition Pattern
```python
def partition(head, x):
    less_dummy = greater_dummy = ListNode(0)
    less = less_dummy
    greater = greater_dummy

    while head:
        if head.val < x:
            less.next = head
            less = less.next
        else:
            greater.next = head
            greater = greater.next
        head = head.next

    greater.next = None
    less.next = greater_dummy.next
    return less_dummy.next
```

### Swap Adjacent Pattern
```python
def swap_pairs(head):
    dummy = ListNode(0, head)
    prev = dummy

    while prev.next and prev.next.next:
        first = prev.next
        second = first.next

        first.next = second.next
        second.next = first
        prev.next = second
        prev = first

    return dummy.next
```

### Rotation Pattern
```python
def rotate(head, k):
    if not head or not head.next:
        return head

    length, tail = 1, head
    while tail.next:
        tail = tail.next
        length += 1

    k %= length
    if k == 0:
        return head

    new_tail = head
    for _ in range(length - k - 1):
        new_tail = new_tail.next

    new_head = new_tail.next
    new_tail.next = None
    tail.next = head

    return new_head
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Partition | O(n) | O(1) | Single pass |
| Swap Pairs | O(n) | O(1) | Iterative |
| Rotate | O(n) | O(1) | Find length + rotate |
| Reorder | O(n) | O(1) | Three steps |
| Odd-Even | O(n) | O(1) | Two pointers |

## Related Patterns
- Pattern 74: In-place Reversal
- Pattern 75: Merging Sorted Lists
- Pattern 1: Two Pointers
- Pattern 2: Fast & Slow Pointers

---

**Previous Pattern:** [Pattern 77: Intersection Detection](../Pattern-77-Intersection-Detection/README.md)
