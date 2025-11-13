# Pattern 76: Number Addition

## Overview
The Number Addition pattern involves adding numbers represented as linked lists, where each node contains a single digit. This pattern simulates manual addition with carry propagation, processing digits from least significant to most significant (right to left). It's commonly used to handle very large numbers that exceed standard integer limits.

## Key Characteristics
- Each node represents one digit
- Process from least significant digit (ones place)
- Track carry between additions
- May need to reverse lists depending on digit order
- Time Complexity: O(max(m, n)) where m, n are list lengths
- Space Complexity: O(max(m, n)) for result list

## When to Use This Pattern
- Adding numbers represented as linked lists
- Handling arbitrarily large integers
- Digit-by-digit operations
- Carry propagation scenarios
- Building calculators or arithmetic systems
- Big integer arithmetic

## Template Code

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def add_two_numbers(l1, l2):
    """
    Add two numbers represented as linked lists
    Digits stored in reverse order (least significant first)
    """
    dummy = ListNode(0)
    curr = dummy
    carry = 0

    while l1 or l2 or carry:
        # Get values (0 if list exhausted)
        val1 = l1.val if l1 else 0
        val2 = l2.val if l2 else 0

        # Calculate sum and carry
        total = val1 + val2 + carry
        carry = total // 10
        digit = total % 10

        # Create new node with digit
        curr.next = ListNode(digit)
        curr = curr.next

        # Move to next nodes
        l1 = l1.next if l1 else None
        l2 = l2.next if l2 else None

    return dummy.next
```

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        int carry = 0;

        while (l1 != null || l2 != null || carry != 0) {
            int val1 = (l1 != null) ? l1.val : 0;
            int val2 = (l2 != null) ? l2.val : 0;

            int total = val1 + val2 + carry;
            carry = total / 10;
            int digit = total % 10;

            curr.next = new ListNode(digit);
            curr = curr.next;

            if (l1 != null) l1 = l1.next;
            if (l2 != null) l2 = l2.next;
        }

        return dummy.next;
    }
}
```

## Visual Representation

```
Adding 342 + 465 = 807

List 1: 2 -> 4 -> 3 (represents 342)
List 2: 5 -> 6 -> 4 (represents 465)

Step 1: 2 + 5 = 7, carry = 0
Result: 7

Step 2: 4 + 6 = 10, carry = 1
Result: 7 -> 0

Step 3: 3 + 4 + 1 (carry) = 8, carry = 0
Result: 7 -> 0 -> 8

Final: 7 -> 0 -> 8 (represents 807)

With carry at end:
999 + 1 = 1000

List 1: 9 -> 9 -> 9
List 2: 1

Step 1: 9 + 1 = 10, digit = 0, carry = 1
Step 2: 9 + 0 + 1 = 10, digit = 0, carry = 1
Step 3: 9 + 0 + 1 = 10, digit = 0, carry = 1
Step 4: 0 + 0 + 1 = 1, digit = 1, carry = 0

Result: 0 -> 0 -> 0 -> 1 (represents 1000)
```

## Problems from Spreadsheet

### 1. LC 2: Add Two Numbers
**Difficulty:** Medium

**Problem:** Add two numbers represented as linked lists where digits are stored in reverse order.

**Approach:**
- Traverse both lists simultaneously
- Add corresponding digits plus carry
- Calculate new carry (total // 10)
- Store digit (total % 10)
- Continue until both lists exhausted and no carry

**Time Complexity:** O(max(m, n))
**Space Complexity:** O(max(m, n))

**Code:**
```python
def addTwoNumbers(l1, l2):
    dummy = ListNode(0)
    curr = dummy
    carry = 0

    while l1 or l2 or carry:
        val1 = l1.val if l1 else 0
        val2 = l2.val if l2 else 0

        total = val1 + val2 + carry
        carry = total // 10
        digit = total % 10

        curr.next = ListNode(digit)
        curr = curr.next

        l1 = l1.next if l1 else None
        l2 = l2.next if l2 else None

    return dummy.next

# Alternative: More concise
def addTwoNumbers(l1, l2):
    dummy = curr = ListNode(0)
    carry = 0

    while l1 or l2 or carry:
        carry, digit = divmod(
            (l1.val if l1 else 0) + (l2.val if l2 else 0) + carry,
            10
        )
        curr.next = ListNode(digit)
        curr = curr.next

        l1 = l1.next if l1 else None
        l2 = l2.next if l2 else None

    return dummy.next
```

---

### 2. LC 369: Plus One Linked List
**Difficulty:** Medium

**Problem:** Add 1 to a number represented as a linked list (most significant digit first).

**Approach:**
- Method 1: Reverse list, add 1, reverse back
- Method 2: Use recursion to add from right
- Method 3: Find rightmost non-9 digit and update
- Handle carry at the end

**Time Complexity:** O(n)
**Space Complexity:** O(1) for method 3, O(n) for recursion

**Code:**
```python
# Method 1: Reverse and add
def plusOne(head):
    # Reverse list
    head = reverse_list(head)

    # Add one
    curr = head
    carry = 1

    while curr and carry:
        total = curr.val + carry
        curr.val = total % 10
        carry = total // 10
        if carry and not curr.next:
            curr.next = ListNode(carry)
            carry = 0
        curr = curr.next

    # Reverse back
    return reverse_list(head)

def reverse_list(head):
    prev = None
    curr = head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev

# Method 2: Recursive
def plusOne(head):
    def add_one(node):
        if not node:
            return 1

        carry = add_one(node.next)
        total = node.val + carry
        node.val = total % 10
        return total // 10

    carry = add_one(head)
    if carry:
        new_head = ListNode(carry)
        new_head.next = head
        return new_head
    return head

# Method 3: Find rightmost non-9
def plusOne(head):
    # Find rightmost non-9 digit
    sentinel = ListNode(0)
    sentinel.next = head
    not_nine = sentinel

    # Find the rightmost not-nine digit
    while head:
        if head.val != 9:
            not_nine = head
        head = head.next

    # Increase this rightmost not-nine digit by 1
    not_nine.val += 1
    not_nine = not_nine.next

    # Set all the following nines to zeros
    while not_nine:
        not_nine.val = 0
        not_nine = not_nine.next

    return sentinel if sentinel.val else sentinel.next
```

---

## Additional Practice Problems

### 3. LC 445: Add Two Numbers II
**Difficulty:** Medium

**Why It's Good Practice:**
- Numbers stored in forward order (most significant first)
- Can't modify input lists
- Multiple solution approaches

**Code:**
```python
# Method 1: Reverse both lists
def addTwoNumbers(l1, l2):
    # Reverse both lists
    l1 = reverse_list(l1)
    l2 = reverse_list(l2)

    # Add as usual
    dummy = ListNode(0)
    curr = dummy
    carry = 0

    while l1 or l2 or carry:
        val1 = l1.val if l1 else 0
        val2 = l2.val if l2 else 0

        total = val1 + val2 + carry
        carry = total // 10
        digit = total % 10

        curr.next = ListNode(digit)
        curr = curr.next

        l1 = l1.next if l1 else None
        l2 = l2.next if l2 else None

    # Reverse result
    return reverse_list(dummy.next)

# Method 2: Using stacks (no list modification)
def addTwoNumbers(l1, l2):
    stack1, stack2 = [], []

    # Push all values to stacks
    while l1:
        stack1.append(l1.val)
        l1 = l1.next

    while l2:
        stack2.append(l2.val)
        l2 = l2.next

    # Add from stacks
    carry = 0
    head = None

    while stack1 or stack2 or carry:
        val1 = stack1.pop() if stack1 else 0
        val2 = stack2.pop() if stack2 else 0

        total = val1 + val2 + carry
        carry = total // 10
        digit = total % 10

        # Build result in reverse
        new_node = ListNode(digit)
        new_node.next = head
        head = new_node

    return head
```

---

## Common Pitfalls

1. **Forgetting final carry:**
   ```python
   # Wrong: Loop ends, but carry might still exist
   while l1 or l2:
       # Process

   # Correct: Include carry in condition
   while l1 or l2 or carry:
       # Process
   ```

2. **Not handling different length lists:**
   ```python
   # Need to check both lists exist
   val1 = l1.val if l1 else 0
   val2 = l2.val if l2 else 0
   ```

3. **Integer overflow assumptions:**
   - In languages like C++/Java, be careful with int limits
   - This pattern is designed for arbitrary precision

4. **Reversing when not needed:**
   - LC 2: Already in reverse order
   - LC 369/445: Need to handle forward order differently

## Tips and Tricks

1. **Use divmod for cleaner code:**
   ```python
   carry, digit = divmod(total, 10)
   # Instead of:
   # carry = total // 10
   # digit = total % 10
   ```

2. **Dummy node simplifies:**
   ```python
   dummy = ListNode(0)
   curr = dummy
   # No special case for head
   return dummy.next
   ```

3. **Handle carry elegantly:**
   ```python
   # Continue loop while carry exists
   while l1 or l2 or carry:
       # Automatically handles final carry
   ```

4. **Stack for forward order:**
   ```python
   # When can't reverse, use stack
   # Push all, then pop and add
   ```

## Pattern Variations

### Basic Addition (Reverse Order)
```python
def add_reverse(l1, l2):
    dummy = curr = ListNode(0)
    carry = 0

    while l1 or l2 or carry:
        total = (l1.val if l1 else 0) + (l2.val if l2 else 0) + carry
        carry, digit = divmod(total, 10)
        curr.next = ListNode(digit)
        curr = curr.next
        l1 = l1.next if l1 else None
        l2 = l2.next if l2 else None

    return dummy.next
```

### Plus One (Forward Order)
```python
def plus_one(head):
    def helper(node):
        if not node:
            return 1
        carry = helper(node.next)
        total = node.val + carry
        node.val = total % 10
        return total // 10

    carry = helper(head)
    if carry:
        new_head = ListNode(carry)
        new_head.next = head
        return new_head
    return head
```

### Addition with Stacks (Forward Order)
```python
def add_forward(l1, l2):
    s1, s2 = [], []

    while l1:
        s1.append(l1.val)
        l1 = l1.next

    while l2:
        s2.append(l2.val)
        l2 = l2.next

    carry = 0
    head = None

    while s1 or s2 or carry:
        total = (s1.pop() if s1 else 0) + (s2.pop() if s2 else 0) + carry
        carry, digit = divmod(total, 10)
        node = ListNode(digit)
        node.next = head
        head = node

    return head
```

## Complexity Analysis Summary

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Add Two Numbers (Reverse) | O(max(m,n)) | O(max(m,n)) | Result list |
| Add Two Numbers (Forward) | O(m+n) | O(m+n) | With stacks |
| Plus One | O(n) | O(1) or O(n) | Depends on method |
| With Reversal | O(n) | O(1) | Three passes |

## Related Patterns
- Pattern 74: In-place Reversal (for forward order)
- Pattern 83: Plus One (Carry) for arrays
- Pattern 90: Multiply Strings
- General arithmetic on non-standard representations

---

**Previous Pattern:** [Pattern 75: Merging Sorted Lists](../Pattern-75-Merging-Sorted-Lists/README.md)
**Next Pattern:** [Pattern 77: Intersection Detection](../Pattern-77-Intersection-Detection/README.md)
