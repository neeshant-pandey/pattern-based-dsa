# Pattern 74: In-place Reversal

## Overview
The In-place Reversal pattern reverses portions or entire linked lists by manipulating pointers without using extra space for a new list. This is a fundamental linked list technique that forms the basis for many complex list manipulation problems. The pattern can reverse entire lists, sublists, or groups of nodes.

## Key Characteristics
- Reverses links by changing `next` pointers
- Uses three pointers: previous, current, next
- Can reverse entire list or specific portions
- No extra space needed (O(1) space)
- Time Complexity: O(n) for single pass
- Space Complexity: O(1) for iterative, O(n) for recursive

## When to Use This Pattern
- Reversing entire linked list
- Reversing sublist between positions
- Reversing in groups of k nodes
- Palindrome checking for lists
- Reordering lists in specific patterns
- Removing duplicates from sorted lists
- Any problem requiring pointer manipulation

## Template Code

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def reverse_list(head):
    """
    Reverse entire linked list iteratively
    """
    prev = None
    curr = head

    while curr:
        # Save next node
        next_node = curr.next
        # Reverse pointer
        curr.next = prev
        # Move prev and curr forward
        prev = curr
        curr = next_node

    return prev  # New head

def reverse_between(head, left, right):
    """
    Reverse nodes from position left to right
    """
    if not head or left == right:
        return head

    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    # Move to node before left
    for _ in range(left - 1):
        prev = prev.next

    # Reverse the sublist
    curr = prev.next
    for _ in range(right - left):
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next
```

```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;

        while (curr != null) {
            ListNode nextNode = curr.next;
            curr.next = prev;
            prev = curr;
            curr = nextNode;
        }

        return prev;
    }

    public ListNode reverseBetween(ListNode head, int left, int right) {
        if (head == null || left == right) return head;

        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode prev = dummy;

        for (int i = 0; i < left - 1; i++) {
            prev = prev.next;
        }

        ListNode curr = prev.next;
        for (int i = 0; i < right - left; i++) {
            ListNode nextNode = curr.next;
            curr.next = nextNode.next;
            nextNode.next = prev.next;
            prev.next = nextNode;
        }

        return dummy.next;
    }
}
```

## Visual Representation

```
Reversing entire list:
Original: 1 -> 2 -> 3 -> 4 -> null
          ↑
         head

Step 1: prev=null, curr=1, next=2
        null <- 1    2 -> 3 -> 4 -> null

Step 2: prev=1, curr=2, next=3
        null <- 1 <- 2    3 -> 4 -> null

Step 3: prev=2, curr=3, next=4
        null <- 1 <- 2 <- 3    4 -> null

Step 4: prev=3, curr=4, next=null
        null <- 1 <- 2 <- 3 <- 4

Result: 4 -> 3 -> 2 -> 1 -> null
        ↑
       prev (new head)

Reversing sublist (positions 2 to 4):
Original: 1 -> 2 -> 3 -> 4 -> 5 -> null
                ↑         ↑
              left      right

Result:   1 -> 4 -> 3 -> 2 -> 5 -> null
```

## Problems from Spreadsheet

### 1. LC 83: Remove Duplicates from Sorted List
**Difficulty:** Easy

**Problem:** Remove duplicates from a sorted linked list.

**Approach:**
- Traverse the list with a pointer
- If current.val == current.next.val, skip the next node
- Otherwise, move to next node
- No need for full reversal, but uses similar pointer manipulation

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def deleteDuplicates(head):
    curr = head

    while curr and curr.next:
        if curr.val == curr.next.val:
            # Skip duplicate
            curr.next = curr.next.next
        else:
            curr = curr.next

    return head
```

---

### 2. LC 92: Reverse Linked List II
**Difficulty:** Medium

**Problem:** Reverse nodes from position left to right.

**Approach:**
- Use dummy node to handle edge cases
- Navigate to node before left position
- Reverse the sublist by moving nodes one by one
- Each node is moved to front of reversed portion

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def reverseBetween(head, left, right):
    if not head or left == right:
        return head

    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    # Move to node before position left
    for _ in range(left - 1):
        prev = prev.next

    # Start reversing
    curr = prev.next
    for _ in range(right - left):
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next

# Alternative: Three-part approach
def reverseBetween(head, left, right):
    if not head or left == right:
        return head

    dummy = ListNode(0)
    dummy.next = head
    pre_left = dummy

    # Navigate to node before left
    for _ in range(left - 1):
        pre_left = pre_left.next

    # Reverse the middle portion
    prev = None
    curr = pre_left.next
    for _ in range(right - left + 1):
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    # Connect three parts
    pre_left.next.next = curr  # tail of reversed connects to rest
    pre_left.next = prev       # pre_left connects to new head of reversed

    return dummy.next
```

---

### 3. LC 206: Reverse Linked List
**Difficulty:** Easy

**Problem:** Reverse a singly linked list.

**Approach:**
- Iterative: Use three pointers (prev, curr, next)
- Recursive: Reverse rest of list, then fix current node
- Both achieve O(n) time

**Time Complexity:** O(n)
**Space Complexity:** O(1) iterative, O(n) recursive

**Code:**
```python
# Iterative approach
def reverseList(head):
    prev = None
    curr = head

    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    return prev

# Recursive approach
def reverseList(head):
    if not head or not head.next:
        return head

    # Reverse rest of list
    new_head = reverseList(head.next)

    # Fix current node
    head.next.next = head
    head.next = None

    return new_head

# More concise recursive
def reverseList(head):
    def reverse(curr, prev=None):
        if not curr:
            return prev
        next_node = curr.next
        curr.next = prev
        return reverse(next_node, curr)

    return reverse(head)
```

---

### 4. LC 25: Reverse Nodes in k-Group
**Difficulty:** Hard

**Problem:** Reverse nodes in groups of k, leave remainder as is.

**Approach:**
- Check if we have k nodes remaining
- Reverse k nodes using standard reversal
- Connect with previous group
- Recursively process rest of list

**Time Complexity:** O(n)
**Space Complexity:** O(1) iterative, O(n/k) recursive

**Code:**
```python
def reverseKGroup(head, k):
    # Count nodes
    count = 0
    curr = head
    while curr and count < k:
        curr = curr.next
        count += 1

    # If we have k nodes, reverse them
    if count == k:
        reversed_head = reverse_k_nodes(head, k)
        head.next = reverseKGroup(curr, k)  # Recursively process rest
        return reversed_head

    return head

def reverse_k_nodes(head, k):
    prev = None
    curr = head

    for _ in range(k):
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    return prev

# Iterative version
def reverseKGroup(head, k):
    dummy = ListNode(0)
    dummy.next = head
    prev_group = dummy

    while True:
        # Check if we have k nodes
        kth = prev_group
        for _ in range(k):
            kth = kth.next
            if not kth:
                return dummy.next

        # Reverse k nodes
        group_prev = kth.next
        curr = prev_group.next

        for _ in range(k):
            next_node = curr.next
            curr.next = group_prev
            group_prev = curr
            curr = next_node

        # Connect with previous group
        temp = prev_group.next
        prev_group.next = kth
        prev_group = temp

    return dummy.next
```

---

### 5. LC 234: Palindrome Linked List
**Difficulty:** Easy

**Problem:** Check if linked list is a palindrome.

**Approach:**
- Find middle using fast/slow pointers
- Reverse second half
- Compare first and second halves
- Optional: restore list to original state

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def isPalindrome(head):
    if not head or not head.next:
        return True

    # Find middle
    slow = fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    # Reverse second half
    second_half = reverse_list(slow.next)

    # Compare two halves
    first_half = head
    while second_half:
        if first_half.val != second_half.val:
            return False
        first_half = first_half.next
        second_half = second_half.next

    return True

def reverse_list(head):
    prev = None
    curr = head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev

# With restoration
def isPalindrome(head):
    if not head or not head.next:
        return True

    # Find middle
    slow = fast = head
    while fast.next and fast.next.next:
        slow = slow.next
        fast = fast.next.next

    # Reverse second half
    second_half = reverse_list(slow.next)
    second_half_copy = second_half

    # Compare
    is_palindrome = True
    first_half = head
    while second_half:
        if first_half.val != second_half.val:
            is_palindrome = False
            break
        first_half = first_half.next
        second_half = second_half.next

    # Restore list
    slow.next = reverse_list(second_half_copy)

    return is_palindrome
```

---

### 6. LC 82: Remove Duplicates from Sorted List II
**Difficulty:** Medium

**Problem:** Remove all nodes that have duplicate values, keeping only distinct numbers.

**Approach:**
- Use dummy node to handle head removal
- Track previous node
- Skip all nodes with duplicate values
- Move to next distinct value

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def deleteDuplicates(head):
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    while head:
        # If duplicate exists
        if head.next and head.val == head.next.val:
            # Skip all nodes with this value
            while head.next and head.val == head.next.val:
                head = head.next
            # Connect prev to node after duplicates
            prev.next = head.next
        else:
            # No duplicate, move prev forward
            prev = prev.next

        head = head.next

    return dummy.next
```

---

## Common Pitfalls

1. **Losing reference to nodes:**
   ```python
   # Wrong: Lost reference to rest of list
   curr.next = prev
   curr = next  # 'next' not saved!

   # Correct: Save next first
   next_node = curr.next
   curr.next = prev
   curr = next_node
   ```

2. **Not handling edge cases:**
   - Empty list (head is None)
   - Single node list
   - Two node list
   - Always use dummy node for sublist reversal

3. **Off-by-one errors in positions:**
   - Positions are often 1-indexed, not 0-indexed
   - Need to move `left - 1` times to get before left position

4. **Not returning correct head:**
   ```python
   # After reversal, new head is last node (prev)
   return prev  # Not head!
   ```

## Tips and Tricks

1. **Use dummy node:**
   ```python
   dummy = ListNode(0)
   dummy.next = head
   # Simplifies handling head changes
   ```

2. **Three pointer technique:**
   ```python
   prev, curr, next = None, head, None
   while curr:
       next = curr.next
       curr.next = prev
       prev, curr = curr, next
   ```

3. **Check for k nodes before reversing:**
   ```python
   # Count ahead to ensure we have k nodes
   count = 0
   temp = head
   while temp and count < k:
       temp = temp.next
       count += 1
   if count < k:
       return head  # Not enough nodes
   ```

4. **Reversal pattern for sublists:**
   ```python
   # For reversing m to n:
   # 1. Navigate to m-1
   # 2. Reverse n-m+1 nodes
   # 3. Fix connections
   ```

## Pattern Variations

### Complete Reversal
```python
def reverse_list(head):
    prev = None
    curr = head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev
```

### Sublist Reversal
```python
def reverse_between(head, left, right):
    dummy = ListNode(0)
    dummy.next = head
    prev = dummy

    for _ in range(left - 1):
        prev = prev.next

    curr = prev.next
    for _ in range(right - left):
        next_node = curr.next
        curr.next = next_node.next
        next_node.next = prev.next
        prev.next = next_node

    return dummy.next
```

### Group Reversal
```python
def reverse_k_group(head, k):
    count = 0
    curr = head
    while curr and count < k:
        curr = curr.next
        count += 1

    if count == k:
        reversed_head = reverse_k_nodes(head, k)
        head.next = reverse_k_group(curr, k)
        return reversed_head

    return head
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Reverse Entire List | O(n) | O(1) | Iterative |
| Reverse Entire List (Recursive) | O(n) | O(n) | Call stack |
| Reverse Sublist | O(n) | O(1) | Navigate + reverse |
| Reverse in k-Groups | O(n) | O(1) | Multiple reversals |
| Remove Duplicates | O(n) | O(1) | Single pass |

## Related Patterns
- Pattern 2: Fast & Slow Pointers (finding middle)
- Pattern 75: Merging Sorted Lists
- Pattern 78: Reordering/Partitioning
- Pattern 1: Two Pointers (general pointer manipulation)

---

**Next Pattern:** [Pattern 75: Merging Sorted Lists](../Pattern-75-Merging-Sorted-Lists/README.md)
