# Complete Pattern-Based DSA Study Guide

> A comprehensive, pattern-oriented approach to mastering Data Structures and Algorithms for technical interviews and competitive programming.

## 📚 About This Guide

This study guide organizes **400+ LeetCode problems** into **94 distinct patterns** across **15 major categories**. Each pattern includes:

- 📖 **Comprehensive explanations** of the pattern and when to use it
- 💻 **Template code** in Python and Java
- 🎯 **Detailed solutions** for all problems with complexity analysis
- 📊 **Visual representations** and step-by-step examples
- ⚠️ **Common pitfalls** and how to avoid them
- 💡 **Tips and tricks** for optimization
- 🔗 **Related patterns** for deeper understanding

## 🎯 Study Tip

> "Try to solve one medium and 1 hard per each pattern and see if others you could understand through them."
>
> — From [thita.ai DSA Patterns Sheet](https://thita.ai/dsa-patterns-sheet)

## 📋 Table of Contents

### [I. Two Pointer Patterns](./01-Two-Pointer-Patterns) (7 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 1 | [Converging](./01-Two-Pointer-Patterns/Pattern-01-Converging) | 11, 15, 16, 18, 167, 349, 881, 977, 259 | Start from ends, move toward center |
| 2 | [Fast & Slow (Cycle Detection)](./01-Two-Pointer-Patterns/Pattern-02-Fast-Slow-Cycle-Detection) | 141, 202, 287, 392 | Floyd's algorithm, detect cycles |
| 3 | [Fixed Separation](./01-Two-Pointer-Patterns/Pattern-03-Fixed-Separation) | 19, 876, 2095 | Maintain constant gap between pointers |
| 4 | [In-place Array Modification](./01-Two-Pointer-Patterns/Pattern-04-In-Place-Array-Modification) | 26, 27, 75, 80, 283, 443, 905, 2337, 2938 | Read/write pointers for O(1) space |
| 5 | [String Comparison with Backspaces](./01-Two-Pointer-Patterns/Pattern-05-String-Comparison-Backspaces) | 844, 1598, 2390 | Process from right to left |
| 6 | [Expanding From Center](./01-Two-Pointer-Patterns/Pattern-06-Expanding-From-Center) | 5, 647 | Palindrome detection and expansion |
| 7 | [String Reversal](./01-Two-Pointer-Patterns/Pattern-07-String-Reversal) | 151, 344, 345, 541 | Swap elements from ends |

### [II. Sliding Window Patterns](./02-Sliding-Window-Patterns) (4 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 8 | [Fixed Size](./02-Sliding-Window-Patterns/Pattern-08-Fixed-Size) | 346, 643, 2985, 3254, 3318 | Window of constant size k |
| 9 | [Variable Size](./02-Sliding-Window-Patterns/Pattern-09-Variable-Size) | 3, 76, 209, 219, 424, 713, 904, 1004, 1438, 1493, 1658, 1838, 2461, 2516, 2762, 2779, 2981, 3026, 3346, 3347 | Expand/shrink window dynamically |
| 10 | [Monotonic Queue](./02-Sliding-Window-Patterns/Pattern-10-Monotonic-Queue) | 239, 862, 1696 | Deque for O(n) max/min in window |
| 11 | [Character Frequency Matching](./02-Sliding-Window-Patterns/Pattern-11-Character-Frequency-Matching) | 1, 438, 567 | HashMap for pattern matching |

### [III. Tree Traversal Patterns](./03-Tree-Traversal-Patterns) (6 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 12 | [BFS Level Order](./03-Tree-Traversal-Patterns/Pattern-12-BFS-Level-Order) | 102, 103, 199, 515, 1161 | Queue-based level traversal |
| 13 | [DFS Preorder](./03-Tree-Traversal-Patterns/Pattern-13-DFS-Preorder) | 100, 101, 105, 114, 226, 257, 988 | Root → Left → Right |
| 14 | [DFS Inorder](./03-Tree-Traversal-Patterns/Pattern-14-DFS-Inorder) | 94, 98, 173, 230, 501, 530 | Left → Root → Right (BST sorted) |
| 15 | [DFS Postorder](./03-Tree-Traversal-Patterns/Pattern-15-DFS-Postorder) | 104, 110, 124, 145, 337, 366, 543, 863, 1110, 2458 | Left → Right → Root (bottom-up) |
| 16 | [Lowest Common Ancestor](./03-Tree-Traversal-Patterns/Pattern-16-Lowest-Common-Ancestor) | 235, 236 | Find LCA in trees |
| 17 | [Serialization/Deserialization](./03-Tree-Traversal-Patterns/Pattern-17-Serialization-Deserialization) | 297, 572, 652 | Encode/decode trees |

### [IV. Graph Traversal Patterns](./04-Graph-Traversal-Patterns) (12 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 18 | [DFS Connected Components](./04-Graph-Traversal-Patterns/Pattern-18-DFS-Connected-Components) | 130, 200, 417, 547, 695, 733, 841, 1020, 1254, 1905, 2101 | Find islands/components with DFS |
| 19 | [BFS Connected Components](./04-Graph-Traversal-Patterns/Pattern-19-BFS-Connected-Components) | 542, 994, 1091 | Multi-source BFS, level tracking |
| 20 | [DFS Cycle Detection](./04-Graph-Traversal-Patterns/Pattern-20-DFS-Cycle-Detection) | 207, 210, 802, 1059 | Three-color marking |
| 21 | [BFS Topological Sort](./04-Graph-Traversal-Patterns/Pattern-21-BFS-Topological-Sort) | 210, 269, 310, 444, 1136, 1857, 2050, 2115, 2392 | Kahn's algorithm, in-degree |
| 22 | [Deep Copy/Cloning](./04-Graph-Traversal-Patterns/Pattern-22-Deep-Copy-Cloning) | 133, 1334, 138, 1490 | Clone complex structures |
| 23 | [Dijkstra's Algorithm](./04-Graph-Traversal-Patterns/Pattern-23-Dijkstras-Algorithm) | 743, 778, 1514, 1631, 1976, 2045, 2203, 2290, 2577, 2812 | Shortest paths in weighted graphs |
| 24 | [Bellman-Ford/BFS+K](./04-Graph-Traversal-Patterns/Pattern-24-Bellman-Ford-BFS-K) | 787, 1129 | Negative weights, K constraints |
| 25 | [Union-Find (DSU)](./04-Graph-Traversal-Patterns/Pattern-25-Union-Find-DSU) | 200, 261, 305, 323, 547, 684, 721, 737, 947, 952, 959, 1101 | Disjoint sets, path compression |
| 26 | [Strongly Connected Components](./04-Graph-Traversal-Patterns/Pattern-26-Strongly-Connected-Components) | 210, 547, 1192, 2127 | Kosaraju's, Tarjan's algorithms |
| 27 | [Bridges & Articulation Points](./04-Graph-Traversal-Patterns/Pattern-27-Bridges-Articulation-Points) | 1192, 2360 | Critical connections |
| 28 | [Minimum Spanning Tree](./04-Graph-Traversal-Patterns/Pattern-28-Minimum-Spanning-Tree) | 1135, 1584, 1168, 1489 | Kruskal's, Prim's algorithms |
| 29 | [Bidirectional BFS](./04-Graph-Traversal-Patterns/Pattern-29-Bidirectional-BFS) | 127, 126, 815 | Two-way search optimization |

### [V. Dynamic Programming Patterns](./05-Dynamic-Programming-Patterns) (12 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 30 | [1D Array (Fibonacci)](./05-Dynamic-Programming-Patterns/Pattern-30-1D-Array-Fibonacci) | 70, 91, 198, 213, 337, 509, 740, 746 | dp[i] = f(dp[i-1], dp[i-2]) |
| 31 | [Kadane's Algorithm](./05-Dynamic-Programming-Patterns/Pattern-31-Kadanes-Algorithm) | 53, 918, 2321, 1749, 152 | Maximum subarray sum |
| 32 | [Coin Change/Unbounded Knapsack](./05-Dynamic-Programming-Patterns/Pattern-32-Coin-Change-Unbounded-Knapsack) | 322, 377, 518 | Unlimited items available |
| 33 | [0/1 Knapsack Subset Sum](./05-Dynamic-Programming-Patterns/Pattern-33-01-Knapsack-Subset-Sum) | 416, 494 | Each item used once |
| 34 | [Word Break](./05-Dynamic-Programming-Patterns/Pattern-34-Word-Break) | 139, 140 | String segmentation with dictionary |
| 35 | [Longest Common Subsequence](./05-Dynamic-Programming-Patterns/Pattern-35-Longest-Common-Subsequence) | 1143, 1092, 1312 | 2D DP for two sequences |
| 36 | [Edit Distance](./05-Dynamic-Programming-Patterns/Pattern-36-Edit-Distance) | 72, 583, 712 | Minimum operations to transform |
| 37 | [Unique Paths on Grid](./05-Dynamic-Programming-Patterns/Pattern-37-Unique-Paths-Grid) | 62, 63, 64, 120, 221, 931, 1277 | Grid traversal DP |
| 38 | [Interval DP](./05-Dynamic-Programming-Patterns/Pattern-38-Interval-DP) | 312, 546 | Divide intervals optimally |
| 39 | [Catalan Numbers](./05-Dynamic-Programming-Patterns/Pattern-39-Catalan-Numbers) | 95, 96, 241 | Structural counting problems |
| 40 | [Longest Increasing Subsequence](./05-Dynamic-Programming-Patterns/Pattern-40-Longest-Increasing-Subsequence) | 300, 354, 1671, 2407 | O(n²) and O(n log n) approaches |
| 41 | [Stock Problems](./05-Dynamic-Programming-Patterns/Pattern-41-Stock-Problems) | 121, 122, 123, 188, 309 | State machine DP |

### [VI. Heap (Priority Queue) Patterns](./06-Heap-Priority-Queue-Patterns) (4 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 42 | [Top K Elements](./06-Heap-Priority-Queue-Patterns/Pattern-42-Top-K-Elements) | 215, 347, 451, 506, 703, 973, 1046, 2558 | Min-heap of size k |
| 43 | [Two Heaps for Median](./06-Heap-Priority-Queue-Patterns/Pattern-43-Two-Heaps-Median) | 295, 1825 | Max-heap + min-heap balance |
| 44 | [K-way Merge](./06-Heap-Priority-Queue-Patterns/Pattern-44-K-Way-Merge) | 23, 373, 378, 632 | Merge k sorted sequences |
| 45 | [Scheduling/Minimum Cost](./06-Heap-Priority-Queue-Patterns/Pattern-45-Scheduling-Minimum-Cost) | 253, 767, 857, 1642, 1792, 1834, 1942, 2402 | Greedy with heap optimization |

### [VII. Backtracking Patterns](./07-Backtracking-Patterns) (7 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 46 | [Subsets (Include/Exclude)](./07-Backtracking-Patterns/Pattern-46-Subsets-Include-Exclude) | 17, 77, 78, 90 | Binary choice tree |
| 47 | [Permutations](./07-Backtracking-Patterns/Pattern-47-Permutations) | 31, 46, 60 | Swap and explore all orders |
| 48 | [Combination Sum](./07-Backtracking-Patterns/Pattern-48-Combination-Sum) | 39, 40 | Choose with/without repetition |
| 49 | [Parentheses Generation](./07-Backtracking-Patterns/Pattern-49-Parentheses-Generation) | 22, 301 | Valid sequences with constraints |
| 50 | [Word Search/Path Finding](./07-Backtracking-Patterns/Pattern-50-Word-Search-Path-Finding) | 79, 212, 2018 | DFS with backtracking on grid |
| 51 | [N-Queens/Constraint Satisfaction](./07-Backtracking-Patterns/Pattern-51-N-Queens-Constraint-Satisfaction) | 37, 51 | Multiple constraints validation |
| 52 | [Palindrome Partitioning](./07-Backtracking-Patterns/Pattern-52-Palindrome-Partitioning) | 131, 132, 1457 | Split into valid palindromes |

### [VIII. Greedy Patterns](./08-Greedy-Patterns) (6 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 53 | [Interval Merging](./08-Greedy-Patterns/Pattern-53-Interval-Merging) | 56, 57, 759, 986, 2406 | Sort and merge overlapping |
| 54 | [Jump Game Reachability](./08-Greedy-Patterns/Pattern-54-Jump-Game-Reachability) | 45, 55 | Track farthest reachable |
| 55 | [Buy/Sell Stock](./08-Greedy-Patterns/Pattern-55-Buy-Sell-Stock) | 121, 122 | Track min/max optimally |
| 56 | [Gas Station Circuit](./08-Greedy-Patterns/Pattern-56-Gas-Station-Circuit) | 134, 2202 | Single-pass validation |
| 57 | [Task Scheduling](./08-Greedy-Patterns/Pattern-57-Task-Scheduling) | 621, 767, 1054 | Frequency-based scheduling |
| 58 | [Sorting-Based](./08-Greedy-Patterns/Pattern-58-Sorting-Based) | 455, 135, 406, 1029 | Sort then greedy choice |

### [IX. Binary Search Patterns](./09-Binary-Search-Patterns) (5 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 59 | [On Sorted Array](./09-Binary-Search-Patterns/Pattern-59-On-Sorted-Array) | 35, 69, 74, 278, 374, 540, 704, 1539 | Classic binary search |
| 60 | [Rotated Sorted Array](./09-Binary-Search-Patterns/Pattern-60-Rotated-Sorted-Array) | 33, 81, 153, 162, 852, 1095 | Identify sorted half |
| 61 | [On Answer/Condition](./09-Binary-Search-Patterns/Pattern-61-On-Answer-Condition) | 410, 774, 875, 1011, 1482, 1760, 2064, 2226 | Search on answer space |
| 62 | [First/Last Occurrence](./09-Binary-Search-Patterns/Pattern-62-First-Last-Occurrence) | 34, 658 | Find boundaries |
| 63 | [Median/Kth Across Arrays](./09-Binary-Search-Patterns/Pattern-63-Median-Kth-Across-Arrays) | 4, 719, 378 | Partition-based search |

### [X. Stack Patterns](./10-Stack-Patterns) (6 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 64 | [Parentheses Matching](./10-Stack-Patterns/Pattern-64-Parentheses-Matching) | 20, 32, 921, 1249, 1963 | Push/pop for validation |
| 65 | [Monotonic Stack](./10-Stack-Patterns/Pattern-65-Monotonic-Stack) | 402, 496, 503, 739, 901, 907, 962, 1475, 1673 | Next greater/smaller element |
| 66 | [Expression Evaluation](./10-Stack-Patterns/Pattern-66-Expression-Evaluation) | 150, 224, 227, 772 | Operators and operands |
| 67 | [Simulation/Backtracking](./10-Stack-Patterns/Pattern-67-Simulation-Backtracking) | 71, 394, 735 | State tracking with stack |
| 68 | [Min Stack Design](./10-Stack-Patterns/Pattern-68-Min-Stack-Design) | 155, 895, 901 | O(1) getMin() operation |
| 69 | [Largest Rectangle](./10-Stack-Patterns/Pattern-69-Largest-Rectangle) | 84, 85 | Histogram with monotonic stack |

### [XI. Bit Manipulation Patterns](./11-Bit-Manipulation-Patterns) (4 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 70 | [Bitwise XOR](./11-Bit-Manipulation-Patterns/Pattern-70-Bitwise-XOR) | 136, 137, 268, 389 | a ⊕ a = 0, cancellation |
| 71 | [Bitwise AND](./11-Bit-Manipulation-Patterns/Pattern-71-Bitwise-AND) | 191, 231, 477 | n & (n-1) removes rightmost 1 |
| 72 | [Bitwise DP](./11-Bit-Manipulation-Patterns/Pattern-72-Bitwise-DP) | 338, 1494, 1442 | Bitmask states in DP |
| 73 | [Power of Two/Four Check](./11-Bit-Manipulation-Patterns/Pattern-73-Power-Of-Two-Four) | 231, 342 | Single bit manipulation |

### [XII. Linked List Patterns](./12-Linked-List-Patterns) (5 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 74 | [In-place Reversal](./12-Linked-List-Patterns/Pattern-74-In-Place-Reversal) | 83, 92, 206, 25, 234, 82 | Reverse pointers in-place |
| 75 | [Merging Sorted Lists](./12-Linked-List-Patterns/Pattern-75-Merging-Sorted-Lists) | 21, 23 | Two/k-way merge |
| 76 | [Number Addition](./12-Linked-List-Patterns/Pattern-76-Number-Addition) | 2, 369 | Carry propagation |
| 77 | [Intersection Detection](./12-Linked-List-Patterns/Pattern-77-Intersection-Detection) | 160, 599 | Find common nodes |
| 78 | [Reordering/Partitioning](./12-Linked-List-Patterns/Pattern-78-Reordering-Partitioning) | 24, 61, 86, 143, 328 | Rearrange list structure |

### [XIII. Array/Matrix Patterns](./13-Array-Matrix-Patterns) (7 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 79 | [In-place Rotation](./13-Array-Matrix-Patterns/Pattern-79-In-Place-Rotation) | 48, 189, 867 | Reverse technique |
| 80 | [Spiral Traversal](./13-Array-Matrix-Patterns/Pattern-80-Spiral-Traversal) | 54, 59, 885, 2326 | Layer-by-layer processing |
| 81 | [Set Matrix Zeroes](./13-Array-Matrix-Patterns/Pattern-81-Set-Matrix-Zeroes) | 73, 289, 498 | In-place marking |
| 82 | [Product Except Self](./13-Array-Matrix-Patterns/Pattern-82-Product-Except-Self) | 238, 845, 2483 | Prefix/suffix products |
| 83 | [Plus One (Carry)](./13-Array-Matrix-Patterns/Pattern-83-Plus-One-Carry) | 66, 43, 989, 67 | Digit-by-digit carry |
| 84 | [Merge Sorted Array](./13-Array-Matrix-Patterns/Pattern-84-Merge-Sorted-Array) | 88, 977 | Backward merging |
| 85 | [Cyclic Sort](./13-Array-Matrix-Patterns/Pattern-85-Cyclic-Sort) | 41, 268, 287, 442, 448 | Place elements at index=value |

### [XIV. String Manipulation Patterns](./14-String-Manipulation-Patterns) (7 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 86 | [Palindrome Check](./14-String-Manipulation-Patterns/Pattern-86-Palindrome-Check) | 9, 125, 680 | Two pointers comparison |
| 87 | [Anagram Check](./14-String-Manipulation-Patterns/Pattern-87-Anagram-Check) | 49, 242 | Frequency counting |
| 88 | [Roman Conversion](./14-String-Manipulation-Patterns/Pattern-88-Roman-Conversion) | 13, 12 | Symbol mapping rules |
| 89 | [String to Integer](./14-String-Manipulation-Patterns/Pattern-89-String-To-Integer) | 8, 65 | State machine parsing |
| 90 | [Multiply Strings](./14-String-Manipulation-Patterns/Pattern-90-Multiply-Strings) | 43, 415, 67 | Grade-school multiplication |
| 91 | [String Matching (KMP)](./14-String-Manipulation-Patterns/Pattern-91-String-Matching-KMP) | 28, 214, 686, 796, 3008 | Pattern matching algorithm |
| 92 | [Repeated Substring](./14-String-Manipulation-Patterns/Pattern-92-Repeated-Substring) | 459, 28, 686 | Pattern detection |

### [XV. Design Patterns](./15-Design-Patterns) (2 patterns)

| # | Pattern | Problems | Key Concept |
|---|---------|----------|-------------|
| 93 | [General/Specific Design](./15-Design-Patterns/Pattern-93-General-Specific-Design) | 146, 155, 225, 232, 251, 271, 295, 341, 346, 353, 359, 362, 379, 380, 432, 460, 604, 622, 641, 642, 706, 715, 900, 981, 1146, 1348, 1352, 1381, 1756, 2013, 2034, 2296, 2336 | Data structure design |
| 94 | [Tries](./15-Design-Patterns/Pattern-94-Tries) | 208, 211, 720, 648, 425, 642, 745 | Prefix tree implementation |

## 🚀 How to Use This Guide

### For Beginners
1. **Start with fundamentals:** Begin with Two Pointer and Sliding Window patterns
2. **Master one pattern at a time:** Don't rush through patterns
3. **Solve recommended problems:** Focus on 1 medium + 1 hard per pattern
4. **Understand, don't memorize:** Focus on the "why" behind each approach
5. **Use the beginner order:** Visit [thita.ai/dsa-patterns-sheet?order=beginner](https://thita.ai/dsa-patterns-sheet?order=beginner)

### For Interview Preparation
1. **Identify your weak areas:** Focus on patterns you struggle with
2. **Practice pattern recognition:** Learn to identify which pattern applies
3. **Time yourself:** Practice under interview conditions
4. **Explain your approach:** Practice articulating your thought process
5. **Review common pitfalls:** Learn from typical mistakes

### For Advanced Learners
1. **Explore pattern combinations:** Many hard problems combine multiple patterns
2. **Optimize solutions:** Focus on space/time complexity improvements
3. **Study edge cases:** Master boundary conditions and corner cases
4. **Contribute:** Add alternative solutions or improvements

## 📈 Recommended Study Path

### Phase 1: Foundations (Weeks 1-3)
- Two Pointer Patterns (all 7)
- Sliding Window Patterns (all 4)
- Binary Search Patterns (patterns 59, 60)

### Phase 2: Data Structures (Weeks 4-6)
- Tree Traversal Patterns (all 6)
- Stack Patterns (patterns 64, 65, 68)
- Linked List Patterns (all 5)
- Heap Patterns (patterns 42, 43)

### Phase 3: Algorithms (Weeks 7-10)
- Graph Traversal (patterns 18, 19, 20, 21, 23, 25)
- Dynamic Programming (patterns 30, 31, 32, 33, 35, 37, 40, 41)
- Greedy Patterns (all 6)
- Backtracking Patterns (patterns 46, 47, 48)

### Phase 4: Advanced Topics (Weeks 11-12)
- Advanced Graph (patterns 24, 26, 27, 28, 29)
- Advanced DP (patterns 34, 36, 38, 39)
- Advanced Backtracking (patterns 49, 50, 51, 52)
- Bit Manipulation (all 4)
- Design Patterns (all 2)

## 📊 Statistics

- **Total Patterns:** 94
- **Total Problems:** 400+
- **Programming Languages:** Python, Java
- **Sections:** 15
- **Estimated Study Time:** 12-16 weeks (15-20 hours/week)

## 🎓 Additional Resources

### Original Spreadsheet
- **Main Sheet:** [thita.ai/dsa-patterns-sheet](https://thita.ai/dsa-patterns-sheet)
- **Beginner Order:** [thita.ai/dsa-patterns-sheet?order=beginner](https://thita.ai/dsa-patterns-sheet?order=beginner)
- **Theory Resources:** [thita.ai/dashboard/learning-path/dsa](https://thita.ai/dashboard/learning-path/dsa)

### Community
- **Discord:** [discord.gg/zxywjSuvDT](https://discord.gg/zxywjSuvDT)

### Credits
- **Original Spreadsheet by:** Swati Ahuja
- **Pattern Organization:** Based on proven interview preparation methodologies
- **Study Guide Compilation:** Comprehensive educational resource for DSA mastery

## 💡 Tips for Success

1. **Consistency over intensity:** 1-2 hours daily beats weekend marathons
2. **Active learning:** Code solutions yourself, don't just read
3. **Pattern recognition:** After solving, identify which pattern(s) were used
4. **Spaced repetition:** Review patterns weekly, then monthly
5. **Mock interviews:** Practice explaining solutions out loud
6. **Edge cases:** Always test empty inputs, single elements, large inputs
7. **Complexity analysis:** Always analyze time and space complexity
8. **Multiple approaches:** Try to find 2-3 ways to solve each problem

## 🔄 Progress Tracking

Create a simple tracking system:

```markdown
## My Progress

### Two Pointer Patterns
- [x] Pattern 1: Converging - ✅ LC 11, 15 solved
- [ ] Pattern 2: Fast & Slow - 🔄 In progress
- [ ] Pattern 3: Fixed Separation
...

### Current Focus
- Pattern: Fast & Slow
- Problems solved today: 2
- Key insight learned: Floyd's algorithm proof
```

## 🤝 Contributing

Found an error? Have a better solution? Want to add more problems?

1. Fork this repository
2. Make your improvements
3. Submit a pull request
4. Help others learn!

## 📝 License

This study guide is created for educational purposes. All LeetCode problems are property of LeetCode. This guide provides educational content, explanations, and template solutions to help learners understand algorithmic patterns.

## ⭐ Star This Repository

If you find this guide helpful, please star this repository and share it with others preparing for technical interviews!

---

**Happy Coding! 🚀**

*Remember: Understanding patterns is more valuable than memorizing solutions. Focus on the "why" and the "when" of each pattern.*
