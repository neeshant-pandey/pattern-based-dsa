# Pattern 1: Converging Two Pointers

## Overview
The Converging Two Pointers pattern uses two pointers that start at opposite ends of a data structure (typically an array) and move toward each other. This pattern is highly efficient for problems involving pairs or triplets in sorted or sortable arrays.

## Key Characteristics
- Two pointers start at opposite ends (left at start, right at end)
- Pointers move toward each other based on some condition
- Usually works on sorted arrays or requires sorting
- Time Complexity: O(n) for the pointer traversal
- Space Complexity: O(1) if done in-place

## When to Use This Pattern
- Finding pairs with a target sum in a sorted array
- Finding triplets or quadruplets with specific properties
- Removing duplicates or specific elements
- Container/volume problems
- Palindrome verification with modifications

## Template Code

```python
def converging_two_pointers(arr, target):
    """
    Template for converging two pointers pattern
    """
    # Sort if needed
    arr.sort()

    left = 0
    right = len(arr) - 1

    while left < right:
        current_sum = arr[left] + arr[right]

        if current_sum == target:
            # Found the answer
            return [left, right]
        elif current_sum < target:
            # Need larger sum, move left pointer right
            left += 1
        else:
            # Need smaller sum, move right pointer left
            right -= 1

    return None  # No solution found
```

```java
class Solution {
    public int[] convergingTwoPointers(int[] arr, int target) {
        Arrays.sort(arr);
        int left = 0;
        int right = arr.length - 1;

        while (left < right) {
            int currentSum = arr[left] + arr[right];

            if (currentSum == target) {
                return new int[]{left, right};
            } else if (currentSum < target) {
                left++;
            } else {
                right--;
            }
        }

        return new int[]{-1, -1};
    }
}
```

## Problems from Spreadsheet

### 1. LC 11: Container With Most Water
**Difficulty:** Medium

**Problem:** Find two lines that together with the x-axis form a container that holds the most water.

**Approach:**
- Start with pointers at both ends (widest container)
- Calculate area = min(height[left], height[right]) × (right - left)
- Move the pointer with smaller height inward (the only way to potentially increase area)
- Track maximum area

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 2. LC 15: 3Sum
**Difficulty:** Medium

**Problem:** Find all unique triplets that sum to zero.

**Approach:**
- Sort the array first
- Fix one element, use two pointers for the other two
- Skip duplicates to avoid duplicate triplets
- For each fixed element, apply two-pointer technique

**Time Complexity:** O(n²)
**Space Complexity:** O(1) excluding output

---

### 3. LC 16: 3Sum Closest
**Difficulty:** Medium

**Problem:** Find three integers whose sum is closest to a target.

**Approach:**
- Similar to 3Sum but track closest sum instead
- Sort array and fix one element
- Use two pointers to find pair closest to (target - fixed element)

**Time Complexity:** O(n²)
**Space Complexity:** O(1)

---

### 4. LC 18: 4Sum
**Difficulty:** Medium

**Problem:** Find all unique quadruplets that sum to target.

**Approach:**
- Extension of 3Sum pattern
- Fix two elements (nested loops), use two pointers for remaining two
- Skip duplicates at all levels

**Time Complexity:** O(n³)
**Space Complexity:** O(1) excluding output

---

### 5. LC 167: Two Sum II - Input Array Is Sorted
**Difficulty:** Easy

**Problem:** Find two numbers that add up to target in a sorted array.

**Approach:**
- Classic converging two pointers application
- Start from both ends, adjust based on sum comparison
- Perfect example of why this pattern works

**Time Complexity:** O(n)
**Space Complexity:** O(1)

---

### 6. LC 349: Intersection of Two Arrays
**Difficulty:** Easy

**Problem:** Find intersection of two arrays.

**Approach:**
- Sort both arrays
- Use two pointers, one for each array
- When elements match, add to result
- Move pointer with smaller element

**Time Complexity:** O(n log n + m log m)
**Space Complexity:** O(1) excluding output

---

### 7. LC 881: Boats to Save People
**Difficulty:** Medium

**Problem:** Find minimum boats needed where each boat carries at most 2 people and has weight limit.

**Approach:**
- Sort people by weight
- Pair heaviest with lightest if possible
- Greedy approach with two pointers

**Time Complexity:** O(n log n)
**Space Complexity:** O(1)

---

### 8. LC 977: Squares of a Sorted Array
**Difficulty:** Easy

**Problem:** Return squares of sorted array in sorted order.

**Approach:**
- Two pointers at both ends
- Compare absolute values and fill result from end
- Handles negative numbers efficiently

**Time Complexity:** O(n)
**Space Complexity:** O(n)

---

### 9. LC 259: 3Sum Smaller
**Difficulty:** Medium

**Problem:** Count triplets with sum less than target.

**Approach:**
- Sort array, fix one element
- Use two pointers: if sum < target, all elements between pointers work
- Count efficiently without generating all triplets

**Time Complexity:** O(n²)
**Space Complexity:** O(1)

---

## Additional Practice Problems

### 10. LC 26: Remove Duplicates from Sorted Array
**Difficulty:** Easy

**Why It's Good Practice:**
- Reinforces in-place modification with two pointers
- One pointer scans, another marks position for unique elements
- Builds foundation for more complex patterns

---

### 11. LC 125: Valid Palindrome
**Difficulty:** Easy

**Why It's Good Practice:**
- Classic converging pointers for string verification
- Practice with character comparison and filtering
- Foundation for more complex palindrome problems

---

### 12. LC 42: Trapping Rain Water
**Difficulty:** Hard

**Why It's Good Practice:**
- Advanced application of converging pointers
- Requires understanding of min/max at boundaries
- Combines multiple concepts (two pointers + greedy)

---

## Common Pitfalls

1. **Not handling duplicates:** In problems like 3Sum, forgetting to skip duplicates leads to duplicate results
2. **Incorrect pointer movement:** Moving both pointers simultaneously when you should move only one
3. **Off-by-one errors:** Using `left <= right` instead of `left < right` inappropriately
4. **Forgetting to sort:** Many converging pointer problems require sorted input

## Tips and Tricks

1. **Always consider sorting first** - If not explicitly sorted, check if sorting helps
2. **Visualize the movement** - Draw arrays and pointer positions to understand flow
3. **For sum problems** - Think about what moving each pointer does to the sum
4. **Extend patterns** - 2Sum → 3Sum → 4Sum → kSum follows similar pattern
5. **Edge cases** - Always test with empty arrays, single elements, and all same values

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Two Pointers Scan | O(n) | O(1) |
| With Sorting | O(n log n) | O(1) |
| 3Sum Pattern | O(n²) | O(1) |
| 4Sum Pattern | O(n³) | O(1) |

## Related Patterns
- Pattern 4: In-place Array Modification
- Pattern 8: Fixed Size Sliding Window
- Pattern 86: Palindrome Check

---

**Next Pattern:** [Pattern 2: Fast & Slow Pointers](../Pattern-02-Fast-Slow-Cycle-Detection/README.md)
