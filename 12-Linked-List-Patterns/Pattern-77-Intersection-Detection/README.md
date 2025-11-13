# Pattern 77: Intersection Detection

## Overview
The Intersection Detection pattern finds the node where two linked lists intersect (share nodes). This pattern uses clever pointer manipulation to detect intersection points without extra space. The key insight is that two pointers traversing both lists will meet at the intersection point if one exists.

## Key Characteristics
- Two lists may share tail nodes (Y-shaped structure)
- After intersection, all nodes are shared
- Uses two pointers that traverse both lists
- When pointers meet, that's the intersection
- Time Complexity: O(m + n)
- Space Complexity: O(1)

## When to Use This Pattern
- Finding intersection of two linked lists
- Detecting if lists merge
- Finding common suffix in lists
- Y-shaped list detection
- Cycle detection in modified scenarios
- Common tail identification

## Template Code

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def get_intersection_node(headA, headB):
    """
    Find intersection node of two linked lists
    """
    if not headA or not headB:
        return None

    # Two pointers
    ptrA = headA
    ptrB = headB

    # Traverse both lists
    # When one reaches end, switch to other list's head
    # They will meet at intersection or both reach null
    while ptrA != ptrB:
        ptrA = ptrA.next if ptrA else headB
        ptrB = ptrB.next if ptrB else headA

    return ptrA  # Could be None if no intersection
```

```java
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        if (headA == null || headB == null) return null;

        ListNode ptrA = headA;
        ListNode ptrB = headB;

        while (ptrA != ptrB) {
            ptrA = (ptrA != null) ? ptrA.next : headB;
            ptrB = (ptrB != null) ? ptrB.next : headA;
        }

        return ptrA;
    }
}
```

## Visual Representation

```
Intersection example:

List A: 1 -> 2 \
                  -> 7 -> 8 -> 9
List B: 3 -> 4 /

Lengths: A = 5, B = 4
Intersection at node 7

Pointer traversal:
ptrA: 1 -> 2 -> 7 -> 8 -> 9 -> null -> 3 -> 4 -> 7
ptrB: 3 -> 4 -> 7 -> 8 -> 9 -> null -> 1 -> 2 -> 7
                                                  ↑
                                               Meet here!

Both pointers travel same total distance: m + n

No intersection:
List A: 1 -> 2 -> 3
List B: 4 -> 5

ptrA: 1 -> 2 -> 3 -> null -> 4 -> 5 -> null
ptrB: 4 -> 5 -> null -> 1 -> 2 -> 3 -> null
                                          ↑
                                       Both null
```

## Problems from Spreadsheet

### 1. LC 160: Intersection of Two Linked Lists
**Difficulty:** Easy

**Problem:** Find the node at which two singly linked lists intersect.

**Approach:**
- Method 1: Two pointers switching lists
- Method 2: Calculate lengths, align starts
- Method 3: Hash set (uses O(n) space)
- Two pointer method is most elegant

**Time Complexity:** O(m + n)
**Space Complexity:** O(1)

**Code:**
```python
# Method 1: Two pointers (optimal)
def getIntersectionNode(headA, headB):
    if not headA or not headB:
        return None

    ptrA, ptrB = headA, headB

    while ptrA != ptrB:
        ptrA = ptrA.next if ptrA else headB
        ptrB = ptrB.next if ptrB else headA

    return ptrA

# Method 2: Length difference
def getIntersectionNode(headA, headB):
    def get_length(head):
        length = 0
        while head:
            length += 1
            head = head.next
        return length

    lenA = get_length(headA)
    lenB = get_length(headB)

    # Align starting points
    while lenA > lenB:
        headA = headA.next
        lenA -= 1

    while lenB > lenA:
        headB = headB.next
        lenB -= 1

    # Find intersection
    while headA != headB:
        headA = headA.next
        headB = headB.next

    return headA

# Method 3: Hash set
def getIntersectionNode(headA, headB):
    seen = set()

    while headA:
        seen.add(headA)
        headA = headA.next

    while headB:
        if headB in seen:
            return headB
        headB = headB.next

    return None
```

---

### 2. LC 599: Minimum Index Sum of Two Lists
**Difficulty:** Easy

**Problem:** Find common strings with minimum index sum.

**Approach:**
- Different from linked list intersection
- Uses hash map to store indices
- Find common elements with minimum sum of indices
- Not a linked list problem but tests intersection concept

**Time Complexity:** O(m + n)
**Space Complexity:** O(m)

**Code:**
```python
def findRestaurant(list1, list2):
    # Create index map for list1
    index_map = {restaurant: i for i, restaurant in enumerate(list1)}

    result = []
    min_sum = float('inf')

    # Check list2
    for j, restaurant in enumerate(list2):
        if restaurant in index_map:
            index_sum = index_map[restaurant] + j

            if index_sum < min_sum:
                min_sum = index_sum
                result = [restaurant]
            elif index_sum == min_sum:
                result.append(restaurant)

    return result
```

---

## Additional Practice Problems

### 3. LC 142: Linked List Cycle II
**Difficulty:** Medium

**Why It's Good Practice:**
- Finding intersection point in cycle
- Uses similar two-pointer technique
- Related to intersection detection

**Code:**
```python
def detectCycle(head):
    if not head or not head.next:
        return None

    # Find if cycle exists
    slow = fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            # Cycle detected
            # Find start of cycle
            slow = head
            while slow != fast:
                slow = slow.next
                fast = fast.next
            return slow

    return None
```

---

### 4. LC 141: Linked List Cycle
**Difficulty:** Easy

**Why It's Good Practice:**
- Basic cycle detection
- Foundation for intersection problems
- Uses fast/slow pointers

**Code:**
```python
def hasCycle(head):
    if not head or not head.next:
        return False

    slow = head
    fast = head.next

    while slow != fast:
        if not fast or not fast.next:
            return False
        slow = slow.next
        fast = fast.next.next

    return True
```

---

## Common Pitfalls

1. **Not handling null lists:**
   ```python
   # Must check both lists exist
   if not headA or not headB:
       return None
   ```

2. **Infinite loop with wrong condition:**
   ```python
   # Wrong: May loop forever if no intersection
   while ptrA != ptrB and ptrA and ptrB:
       # This doesn't switch lists

   # Correct: Switch to other list when reaching end
   while ptrA != ptrB:
       ptrA = ptrA.next if ptrA else headB
       ptrB = ptrB.next if ptrB else headA
   ```

3. **Comparing values instead of nodes:**
   ```python
   # Wrong: Compare node references, not values
   while ptrA.val != ptrB.val:  # ✗

   # Correct:
   while ptrA != ptrB:  # ✓
   ```

4. **Not understanding the algorithm:**
   - Both pointers travel distance m + n
   - They sync up at intersection or both reach null

## Tips and Tricks

1. **Two pointer trick explanation:**
   ```
   Length A = a + c (a = unique, c = common)
   Length B = b + c

   PtrA travels: a + c + b
   PtrB travels: b + c + a

   Both travel a + b + c, meet at intersection
   ```

2. **Why switching works:**
   ```python
   # After ptrA reaches end, start from headB
   # After ptrB reaches end, start from headA
   # This eliminates length difference
   ```

3. **Hash set alternative:**
   ```python
   # When space is not constrained
   # Store all nodes from one list
   # Check nodes from other list
   ```

4. **Length alignment:**
   ```python
   # Move longer list pointer ahead by difference
   # Then both move together
   ```

## Pattern Variations

### Two Pointer Switching
```python
def find_intersection(headA, headB):
    if not headA or not headB:
        return None

    ptrA, ptrB = headA, headB

    while ptrA != ptrB:
        ptrA = ptrA.next if ptrA else headB
        ptrB = ptrB.next if ptrB else headA

    return ptrA
```

### Length Alignment
```python
def find_intersection(headA, headB):
    def length(head):
        count = 0
        while head:
            count += 1
            head = head.next
        return count

    lenA, lenB = length(headA), length(headB)

    # Align
    while lenA > lenB:
        headA = headA.next
        lenA -= 1
    while lenB > lenA:
        headB = headB.next
        lenB -= 1

    # Find intersection
    while headA != headB:
        headA = headA.next
        headB = headB.next

    return headA
```

### Hash Set
```python
def find_intersection(headA, headB):
    seen = set()

    while headA:
        seen.add(headA)
        headA = headA.next

    while headB:
        if headB in seen:
            return headB
        headB = headB.next

    return None
```

## Complexity Analysis Summary

| Method | Time | Space | Notes |
|--------|------|-------|-------|
| Two Pointer Switch | O(m + n) | O(1) | Optimal |
| Length Alignment | O(m + n) | O(1) | Two passes |
| Hash Set | O(m + n) | O(m) | Uses extra space |
| Brute Force | O(m × n) | O(1) | Not practical |

## Why Two Pointer Method Works

```
Mathematical proof:

Let:
- a = length of unique part in list A
- b = length of unique part in list B
- c = length of common part

List A length = a + c
List B length = b + c

Pointer A path: a + c (end of A) + b (start to intersection of B) = a + b + c
Pointer B path: b + c (end of B) + a (start to intersection of A) = a + b + c

Both pointers travel the same distance and meet at intersection!
```

## Related Patterns
- Pattern 2: Fast & Slow Pointers (for cycle detection)
- Pattern 74: In-place Reversal
- Pattern 1: Two Pointers
- Hash table patterns for set intersection

---

**Previous Pattern:** [Pattern 76: Number Addition](../Pattern-76-Number-Addition/README.md)
**Next Pattern:** [Pattern 78: Reordering/Partitioning](../Pattern-78-Reordering-Partitioning/README.md)
