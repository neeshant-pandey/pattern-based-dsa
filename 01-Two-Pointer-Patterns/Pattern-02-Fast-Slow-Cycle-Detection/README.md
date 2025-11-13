# Pattern 2: Fast & Slow Pointers (Floyd's Cycle Detection)

## Overview
The Fast & Slow Pointers pattern, also known as Floyd's Cycle Detection Algorithm or the "Tortoise and Hare" algorithm, uses two pointers moving at different speeds. This pattern is exceptionally powerful for detecting cycles in linked structures and finding middle elements.

## Key Characteristics
- Two pointers: slow (moves 1 step) and fast (moves 2 steps)
- If there's a cycle, fast will eventually meet slow
- If no cycle, fast reaches the end
- Time Complexity: O(n)
- Space Complexity: O(1)

## When to Use This Pattern
- Detecting cycles in linked lists
- Finding the middle of a linked list
- Detecting cycles in sequences (like happy numbers)
- Finding the start of a cycle
- Determining if a value is a duplicate in certain array problems

## Template Code

```python
def has_cycle(head):
    """
    Template for cycle detection using fast & slow pointers
    """
    if not head or not head.next:
        return False

    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next          # Move 1 step
        fast = fast.next.next     # Move 2 steps

        if slow == fast:          # Cycle detected
            return True

    return False  # No cycle


def find_cycle_start(head):
    """
    Find the node where cycle begins
    """
    if not head or not head.next:
        return None

    # Phase 1: Detect cycle
    slow = fast = head
    has_cycle = False

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            has_cycle = True
            break

    if not has_cycle:
        return None

    # Phase 2: Find cycle start
    # Reset slow to head, move both at same speed
    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next

    return slow  # Cycle start node
```

```java
class Solution {
    public boolean hasCycle(ListNode head) {
        if (head == null || head.next == null) {
            return false;
        }

        ListNode slow = head;
        ListNode fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;

            if (slow == fast) {
                return true;
            }
        }

        return false;
    }

    public ListNode detectCycle(ListNode head) {
        if (head == null || head.next == null) {
            return null;
        }

        ListNode slow = head;
        ListNode fast = head;
        boolean hasCycle = false;

        // Phase 1: Detect cycle
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;

            if (slow == fast) {
                hasCycle = true;
                break;
            }
        }

        if (!hasCycle) return null;

        // Phase 2: Find start
        slow = head;
        while (slow != fast) {
            slow = slow.next;
            fast = fast.next;
        }

        return slow;
    }
}
```

## Mathematical Proof

**Why does this work?**

When slow and fast meet in a cycle:
- Let's say slow has traveled distance `d`
- Fast has traveled `2d` (twice as fast)
- The difference `d` must be a multiple of the cycle length

When finding cycle start:
- Distance from head to cycle start = Distance from meeting point to cycle start
- This is why resetting one pointer to head and moving both at same speed works

## Problems from Spreadsheet

### 1. LC 141: Linked List Cycle
**Difficulty:** Easy

**Problem:** Determine if a linked list has a cycle.

**Approach:**
- Classic application of fast & slow pointers
- If fast catches up to slow, there's a cycle
- If fast reaches null, no cycle exists

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def hasCycle(head):
    if not head or not head.next:
        return False

    slow, fast = head, head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True

    return False
```

---

### 2. LC 202: Happy Number
**Difficulty:** Easy

**Problem:** Determine if a number is happy (sum of squares of digits eventually reaches 1).

**Approach:**
- Treat it as cycle detection in a sequence
- Slow pointer: one transformation
- Fast pointer: two transformations
- If they meet at 1, it's happy
- If they meet elsewhere, there's a cycle (not happy)

**Time Complexity:** O(log n)
**Space Complexity:** O(1)

**Code:**
```python
def isHappy(n):
    def get_next(num):
        total = 0
        while num > 0:
            digit = num % 10
            total += digit * digit
            num //= 10
        return total

    slow = n
    fast = get_next(n)

    while fast != 1 and slow != fast:
        slow = get_next(slow)
        fast = get_next(get_next(fast))

    return fast == 1
```

---

### 3. LC 287: Find the Duplicate Number
**Difficulty:** Medium

**Problem:** Find the duplicate number in an array where values are in range [1, n] and one value repeats.

**Approach:**
- Treat array as linked list where arr[i] points to arr[arr[i]]
- Use Floyd's algorithm to find cycle
- The duplicate number is the cycle start

**Key Insight:** If there's a duplicate, it creates a cycle because multiple indices point to the same value

**Time Complexity:** O(n)
**Space Complexity:** O(1)

**Code:**
```python
def findDuplicate(nums):
    # Phase 1: Find intersection
    slow = fast = nums[0]

    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break

    # Phase 2: Find entrance to cycle
    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = nums[fast]

    return slow
```

---

### 4. LC 392: Is Subsequence
**Difficulty:** Easy

**Problem:** Check if string s is a subsequence of string t.

**Approach:**
- Use two pointers (not strictly fast/slow, but similar concept)
- One pointer for s, one for t
- Match characters and advance pointers accordingly

**Time Complexity:** O(n + m)
**Space Complexity:** O(1)

**Code:**
```python
def isSubsequence(s, t):
    i, j = 0, 0

    while i < len(s) and j < len(t):
        if s[i] == t[j]:
            i += 1
        j += 1

    return i == len(s)
```

---

## Additional Practice Problems

### 5. LC 876: Middle of the Linked List
**Difficulty:** Easy

**Why It's Good Practice:**
- Perfect introduction to fast/slow pointer technique
- When fast reaches end, slow is at middle
- Foundation for more complex problems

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

### 6. LC 142: Linked List Cycle II
**Difficulty:** Medium

**Why It's Good Practice:**
- Extension of cycle detection
- Requires understanding of the mathematical proof
- Practice finding cycle start point

---

### 7. LC 457: Circular Array Loop
**Difficulty:** Medium

**Why It's Good Practice:**
- Advanced application with additional constraints
- Must ensure cycle is all forward or all backward
- Combines cycle detection with validation logic

---

## Common Pitfalls

1. **Null pointer exceptions:** Always check `fast.next` before accessing `fast.next.next`
2. **Wrong initialization:** Starting both pointers at different positions can break the algorithm
3. **Off-by-one in middle finding:** Depending on whether you want first or second middle node
4. **Forgetting the two-phase approach:** For finding cycle start, you need both detection and location phases

## Tips and Tricks

1. **Speed ratio doesn't have to be 2:1** - Can use 3:1, but 2:1 is optimal for most cases
2. **Visual debugging** - Draw the linked list and trace pointer movements
3. **For middle node** - When fast reaches end, slow is at middle
4. **Cycle length** - Keep fast at meeting point, move slow until they meet again to find cycle length
5. **Edge cases** - Test with no cycle, cycle at head, cycle at end, single node

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Cycle Detection | O(n) | O(1) |
| Find Cycle Start | O(n) | O(1) |
| Find Middle | O(n) | O(1) |
| Find Cycle Length | O(n) | O(1) |

## Why This Works: Intuitive Explanation

Imagine a race track with a loop:
- Slow runner goes 1 mph, fast runner goes 2 mph
- If there's a loop, fast runner will lap slow runner
- The meeting point has mathematical properties that help find where the loop starts

## Related Patterns
- Pattern 1: Converging Two Pointers
- Pattern 3: Fixed Separation
- Pattern 74: In-place Reversal (for linked lists)

---

**Previous Pattern:** [Pattern 1: Converging](../Pattern-01-Converging/README.md)
**Next Pattern:** [Pattern 3: Fixed Separation](../Pattern-03-Fixed-Separation/README.md)
