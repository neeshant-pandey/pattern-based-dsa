# Pattern 3: Fixed Separation Two Pointers

## Overview
The Fixed Separation pattern uses two pointers that maintain a constant distance (k) apart as they traverse a data structure. This pattern is particularly useful for problems involving looking ahead or behind by a fixed distance, such as finding the nth node from the end or removing elements at specific positions.

## Key Characteristics
- Two pointers maintain constant gap of k nodes
- First pointer gets a "head start" of k positions
- Both pointers move at the same speed
- When first reaches end, second is at target position
- Time Complexity: O(n)
- Space Complexity: O(1)

## When to Use This Pattern
- Finding kth element from the end of a linked list
- Removing nth node from end
- Finding node k positions away
- Comparing elements at fixed distance apart
- Splitting list at specific positions

## Template Code

```python
def nth_from_end(head, n):
    """
    Template for fixed separation - find nth node from end
    """
    if not head:
        return None

    # Initialize both pointers at head
    first = head
    second = head

    # Move first pointer n steps ahead
    for _ in range(n):
        if not first:
            return None  # n is larger than list length
        first = first.next

    # Move both pointers together
    # When first reaches end, second is at nth from end
    while first:
        first = first.next
        second = second.next

    return second
```

```java
class Solution {
    public ListNode nthFromEnd(ListNode head, int n) {
        if (head == null) return null;

        ListNode first = head;
        ListNode second = head;

        // Create gap of n nodes
        for (int i = 0; i < n; i++) {
            if (first == null) return null;
            first = first.next;
        }

        // Move both until first reaches end
        while (first != null) {
            first = first.next;
            second = second.next;
        }

        return second;
    }
}
```

## Visual Representation

```
Finding 2nd node from end in: 1 -> 2 -> 3 -> 4 -> 5 -> null

Step 1: Create gap of 2
        1 -> 2 -> 3 -> 4 -> 5 -> null
        ^         ^
      second    first

Step 2: Move both together
        1 -> 2 -> 3 -> 4 -> 5 -> null
                  ^              ^
               second         first

Step 3: First at null, second at answer
        1 -> 2 -> 3 -> 4 -> 5 -> null
                       ^
                    second (2nd from end)
```

## Problems from Spreadsheet

### 1. LC 19: Remove Nth Node From End of List
**Difficulty:** Medium

**Problem:** Remove the nth node from the end of a linked list.

**Approach:**
- Use dummy node to handle edge cases (removing head)
- Create gap of n+1 between pointers (to get node before target)
- Move both pointers together
- Remove the target node

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def removeNthFromEnd(head, n):
    dummy = ListNode(0)
    dummy.next = head

    first = dummy
    second = dummy

    # Create gap of n+1
    for _ in range(n + 1):
        first = first.next

    # Move both together
    while first:
        first = first.next
        second = second.next

    # Remove nth node
    second.next = second.next.next

    return dummy.next
```

**Key Insight:** Using n+1 gap positions second at the node BEFORE the one to remove, making deletion easier.

---

### 2. LC 876: Middle of the Linked List
**Difficulty:** Easy

**Problem:** Find the middle node of a linked list. If two middle nodes exist, return the second one.

**Approach:**
- This can be solved with fast/slow pointers (Pattern 2)
- But also relates to fixed separation concept
- Fast moves 2x speed, effectively maintaining dynamic separation

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def middleNode(head):
    slow = fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow
```

---

### 3. LC 2095: Delete the Middle Node of a Linked List
**Difficulty:** Medium

**Problem:** Delete the middle node of a linked list.

**Approach:**
- Find middle using fast/slow pointers
- Need pointer to node before middle for deletion
- Use dummy node to handle edge cases

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def deleteMiddle(head):
    if not head or not head.next:
        return None

    dummy = ListNode(0)
    dummy.next = head

    slow = dummy
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    # slow is now at node before middle
    slow.next = slow.next.next

    return dummy.next
```

**Key Insight:** Starting slow at dummy while fast at head positions slow at the node before middle.

---

## Additional Practice Problems

### 4. LC 61: Rotate List
**Difficulty:** Medium

**Why It's Good Practice:**
- Requires finding length and kth node from end
- Combines multiple concepts (cycle + fixed separation)
- Good practice for pointer manipulation

**Approach:**
- Find length of list
- Normalize k: k = k % length
- Find (length - k)th node from start OR kth from end
- Break and reconnect list

---

### 5. LC 86: Partition List
**Difficulty:** Medium

**Why It's Good Practice:**
- Uses two separate pointer chains
- Maintains relative ordering
- Practice with multiple pointer management

**Approach:**
- Create two dummy lists: less and greater/equal
- Traverse original list, append to appropriate list
- Connect the two lists

---

### 6. LC 1721: Swapping Nodes in a Linked List
**Difficulty:** Medium

**Why It's Good Practice:**
- Find kth node from beginning and kth from end
- Swap their values
- Direct application of fixed separation

**Approach:**
- Use fixed separation to find kth from end
- Use simple traversal for kth from beginning
- Swap values (not nodes themselves)

**Code:**
```python
def swapNodes(head, k):
    # Find kth from beginning
    first = head
    for _ in range(k - 1):
        first = first.next

    # Use fixed separation to find kth from end
    slow = head
    fast = first
    while fast.next:
        fast = fast.next
        slow = slow.next

    # Swap values
    first.val, slow.val = slow.val, first.val

    return head
```

---

## Common Pitfalls

1. **Off-by-one errors:** Gap of n vs n+1 depending on whether you want the node or node before it
2. **Not using dummy node:** Makes handling edge cases (removing head) much harder
3. **Null pointer checks:** Always verify pointers before accessing `.next`
4. **Gap validation:** Ensure gap size doesn't exceed list length
5. **Wrong separation size:** For removing nth from end, need n+1 gap to get previous node

## Tips and Tricks

1. **Dummy node is your friend** - Use it for problems involving deletion or modification at head
2. **Gap size matters** - n vs n+1 gap depends on whether you need target node or previous node
3. **Validate gap size** - Check if list is long enough for the gap
4. **Draw it out** - Visualize pointer positions at each step
5. **Edge cases** - Single node, removing head, removing tail, k equals length

## Variations

### Finding Kth from Beginning
```python
def kth_from_start(head, k):
    current = head
    for _ in range(k - 1):
        if not current:
            return None
        current = current.next
    return current
```

### Splitting List at Kth Node
```python
def split_at_k(head, k):
    if not head:
        return None, None

    # Find (k-1)th node
    current = head
    for _ in range(k - 1):
        if not current:
            return head, None
        current = current.next

    # Split
    second_half = current.next
    current.next = None

    return head, second_half
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Find Kth from End | O(n) | O(1) |
| Remove Nth from End | O(n) | O(1) |
| Split at Kth | O(n) | O(1) |
| Swap Kth Nodes | O(n) | O(1) |

## When NOT to Use This Pattern

- When you need to find elements based on values rather than positions
- When the gap isn't fixed and changes dynamically
- When you need to track more than two positions

## Related Patterns
- Pattern 2: Fast & Slow Pointers (similar concept, different speeds)
- Pattern 74: In-place Reversal (often combined with fixed separation)
- Pattern 78: Reordering/Partitioning

---

**Previous Pattern:** [Pattern 2: Fast & Slow Pointers](../Pattern-02-Fast-Slow-Cycle-Detection/README.md)
**Next Pattern:** [Pattern 4: In-place Array Modification](../Pattern-04-In-Place-Array-Modification/README.md)
