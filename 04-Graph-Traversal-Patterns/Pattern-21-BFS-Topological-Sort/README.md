# Pattern 21: BFS Topological Sort (Kahn's Algorithm)

## Overview
BFS Topological Sort, also known as Kahn's Algorithm, finds a linear ordering of vertices in a Directed Acyclic Graph (DAG) such that for every directed edge u→v, vertex u comes before v in the ordering. This pattern uses BFS with in-degree tracking to process nodes level by level, making it ideal for dependency resolution, task scheduling, and course prerequisite problems.

## Key Characteristics
- Only works on Directed Acyclic Graphs (DAGs)
- Tracks in-degree (number of incoming edges) for each node
- Processes nodes with in-degree 0 first (no dependencies)
- Detects cycles (if topological sort impossible)
- Time Complexity: O(V + E)
- Space Complexity: O(V)

## When to Use This Pattern
- Course scheduling with prerequisites
- Build order determination
- Package dependency resolution
- Task ordering with dependencies
- Compilation order
- Detecting if DAG exists
- Finding valid execution sequence

## Template Code

```python
from collections import deque, defaultdict

def topological_sort(n, edges):
    """
    Kahn's Algorithm for topological sorting
    n: number of nodes
    edges: list of [from, to] pairs
    Returns: topological order or [] if cycle exists
    """
    # Build graph and calculate in-degrees
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    # Start with nodes having no dependencies
    queue = deque()
    for node in range(n):
        if in_degree[node] == 0:
            queue.append(node)

    topo_order = []

    while queue:
        node = queue.popleft()
        topo_order.append(node)

        # Reduce in-degree for neighbors
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    # Check if all nodes processed (no cycle)
    if len(topo_order) == n:
        return topo_order
    else:
        return []  # Cycle detected

# Find all possible topological orders
def all_topological_sorts(n, edges):
    """Find all valid topological orderings"""
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    result = []

    def backtrack(path, current_in_degree):
        if len(path) == n:
            result.append(path[:])
            return

        # Try all nodes with in-degree 0
        for node in range(n):
            if current_in_degree[node] == 0 and node not in path:
                # Choose node
                path.append(node)
                new_in_degree = current_in_degree[:]

                # Update in-degrees
                for neighbor in graph[node]:
                    new_in_degree[neighbor] -= 1

                backtrack(path, new_in_degree)

                # Backtrack
                path.pop()

    backtrack([], in_degree[:])
    return result

# Minimum height/levels topological sort
def min_height_topo(n, edges):
    """Find topological order minimizing height"""
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    queue = deque()
    for i in range(n):
        if in_degree[i] == 0:
            queue.append(i)

    levels = []

    while queue:
        level_size = len(queue)
        current_level = []

        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node)

            for neighbor in graph[node]:
                in_degree[neighbor] -= 1
                if in_degree[neighbor] == 0:
                    queue.append(neighbor)

        levels.append(current_level)

    return levels
```

```java
import java.util.*;

class Solution {
    public int[] topologicalSort(int n, int[][] edges) {
        // Build graph and in-degree array
        List<Integer>[] graph = new ArrayList[n];
        int[] inDegree = new int[n];

        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }

        for (int[] edge : edges) {
            graph[edge[0]].add(edge[1]);
            inDegree[edge[1]]++;
        }

        // Initialize queue with nodes having no dependencies
        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < n; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        int[] topoOrder = new int[n];
        int index = 0;

        while (!queue.isEmpty()) {
            int node = queue.poll();
            topoOrder[index++] = node;

            for (int neighbor : graph[node]) {
                inDegree[neighbor]--;
                if (inDegree[neighbor] == 0) {
                    queue.offer(neighbor);
                }
            }
        }

        // Check if all nodes processed
        if (index == n) {
            return topoOrder;
        } else {
            return new int[0];  // Cycle detected
        }
    }
}

// Course Schedule II solution
class CourseSchedule {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<Integer>[] graph = new ArrayList[numCourses];
        int[] inDegree = new int[numCourses];

        for (int i = 0; i < numCourses; i++) {
            graph[i] = new ArrayList<>();
        }

        for (int[] prereq : prerequisites) {
            int course = prereq[0];
            int pre = prereq[1];
            graph[pre].add(course);
            inDegree[course]++;
        }

        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        int[] order = new int[numCourses];
        int idx = 0;

        while (!queue.isEmpty()) {
            int course = queue.poll();
            order[idx++] = course;

            for (int next : graph[course]) {
                inDegree[next]--;
                if (inDegree[next] == 0) {
                    queue.offer(next);
                }
            }
        }

        return idx == numCourses ? order : new int[0];
    }
}
```

## Visual Representation

```
Example Graph:
    0 → 1 → 3
    ↓       ↑
    2 ──────┘

In-degrees:
Node 0: 0 (start here)
Node 1: 1
Node 2: 1
Node 3: 2

Step-by-step execution:
Initial queue: [0] (in-degree 0)

Process 0:
- Add 0 to result: [0]
- Reduce in-degree: 1→0, 2→0
- Queue: [1, 2]

Process 1:
- Add 1 to result: [0, 1]
- Reduce in-degree: 3→1
- Queue: [2]

Process 2:
- Add 2 to result: [0, 1, 2]
- Reduce in-degree: 3→0
- Queue: [3]

Process 3:
- Add 3 to result: [0, 1, 2, 3]
- Queue: []

Final order: [0, 1, 2, 3]

Cycle Detection:
Graph with cycle:
1 → 2
↑   ↓
└── 3

In-degrees: 1:1, 2:1, 3:1
Queue: [] (no nodes with in-degree 0)
Result: [] (cycle detected!)
```

## Problems from Spreadsheet

### 1. LC 210: Course Schedule II
**Difficulty:** Medium

**Problem:** Return the ordering of courses to take to finish all courses. If impossible, return empty array.

**Approach:**
- Build graph from prerequisites
- Use Kahn's algorithm
- Return order if all courses can be taken

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
from collections import deque, defaultdict

def findOrder(numCourses, prerequisites):
    graph = defaultdict(list)
    in_degree = [0] * numCourses

    # Build graph
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    # Start with courses having no prerequisites
    queue = deque()
    for i in range(numCourses):
        if in_degree[i] == 0:
            queue.append(i)

    order = []

    while queue:
        course = queue.popleft()
        order.append(course)

        for next_course in graph[course]:
            in_degree[next_course] -= 1
            if in_degree[next_course] == 0:
                queue.append(next_course)

    return order if len(order) == numCourses else []
```

---

### 2. LC 269: Alien Dictionary
**Difficulty:** Hard

**Problem:** Derive the order of characters in an alien language from a sorted dictionary of words.

**Approach:**
- Build graph by comparing adjacent words
- Find first different character to establish ordering
- Topological sort to get character order
- Handle edge cases (invalid orderings)

**Time Complexity:** O(C) where C = total characters
**Space Complexity:** O(1) - at most 26 characters

**Code:**
```python
def alienOrder(words):
    # Initialize graph with all characters
    graph = {c: set() for word in words for c in word}
    in_degree = {c: 0 for word in words for c in word}

    # Build graph by comparing adjacent words
    for i in range(len(words) - 1):
        word1, word2 = words[i], words[i + 1]
        min_len = min(len(word1), len(word2))

        # Check for invalid case
        if len(word1) > len(word2) and word1[:min_len] == word2[:min_len]:
            return ""

        # Find first different character
        for j in range(min_len):
            if word1[j] != word2[j]:
                if word2[j] not in graph[word1[j]]:
                    graph[word1[j]].add(word2[j])
                    in_degree[word2[j]] += 1
                break

    # Topological sort
    queue = deque([c for c in in_degree if in_degree[c] == 0])
    order = []

    while queue:
        char = queue.popleft()
        order.append(char)

        for neighbor in graph[char]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    # Check if all characters processed
    if len(order) < len(in_degree):
        return ""  # Cycle detected

    return ''.join(order)
```

---

### 3. LC 310: Minimum Height Trees
**Difficulty:** Medium

**Problem:** Find all nodes that can be roots of minimum height trees.

**Approach:**
- Trim leaves level by level (reverse topological sort)
- Last remaining nodes are the centers
- These make minimum height trees

**Time Complexity:** O(V)
**Space Complexity:** O(V)

**Code:**
```python
def findMinHeightTrees(n, edges):
    if n == 1:
        return [0]

    # Build adjacency list and degree count
    graph = defaultdict(list)
    degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
        degree[u] += 1
        degree[v] += 1

    # Start with all leaves (degree 1)
    queue = deque([i for i in range(n) if degree[i] == 1])

    remaining = n

    while remaining > 2:
        level_size = len(queue)
        remaining -= level_size

        for _ in range(level_size):
            leaf = queue.popleft()

            for neighbor in graph[leaf]:
                degree[neighbor] -= 1
                if degree[neighbor] == 1:
                    queue.append(neighbor)

    return list(queue)
```

---

### 4. LC 444: Sequence Reconstruction
**Difficulty:** Medium

**Problem:** Check if org sequence is the unique topological sort of sequences.

**Approach:**
- Build graph from sequences
- Perform topological sort
- Check if result matches org and is unique

**Time Complexity:** O(n + s) where s = sum of sequence lengths
**Space Complexity:** O(n)

**Code:**
```python
def sequenceReconstruction(org, seqs):
    # Build graph
    graph = defaultdict(set)
    in_degree = defaultdict(int)
    nodes = set()

    for seq in seqs:
        for num in seq:
            nodes.add(num)
        for i in range(len(seq) - 1):
            if seq[i + 1] not in graph[seq[i]]:
                graph[seq[i]].add(seq[i + 1])
                in_degree[seq[i + 1]] += 1

    # Check all nodes from org are present
    if set(org) != nodes:
        return False

    # Topological sort
    queue = deque([node for node in nodes if in_degree[node] == 0])
    result = []

    while queue:
        if len(queue) > 1:  # Not unique
            return False

        node = queue.popleft()
        result.append(node)

        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return result == org
```

---

### 5. LC 1136: Parallel Courses
**Difficulty:** Medium

**Problem:** Return minimum semesters to finish all courses when you can take courses in parallel.

**Approach:**
- Topological sort with level tracking
- Each level represents one semester
- Count number of levels

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def minimumSemesters(n, relations):
    graph = defaultdict(list)
    in_degree = [0] * (n + 1)

    for prev, next in relations:
        graph[prev].append(next)
        in_degree[next] += 1

    queue = deque()
    for i in range(1, n + 1):
        if in_degree[i] == 0:
            queue.append(i)

    semesters = 0
    studied = 0

    while queue:
        semesters += 1
        level_size = len(queue)

        for _ in range(level_size):
            course = queue.popleft()
            studied += 1

            for next_course in graph[course]:
                in_degree[next_course] -= 1
                if in_degree[next_course] == 0:
                    queue.append(next_course)

    return semesters if studied == n else -1
```

---

### 6. LC 1857: Largest Color Value in Directed Graph
**Difficulty:** Hard

**Problem:** Find the largest color value in any path of the graph.

**Approach:**
- Topological sort with DP
- Track color counts for each node
- Propagate counts along edges

**Time Complexity:** O(V + E)
**Space Complexity:** O(V * 26)

**Code:**
```python
def largestPathValue(colors, edges):
    n = len(colors)
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    # dp[i][c] = max count of color c ending at node i
    dp = [[0] * 26 for _ in range(n)]
    queue = deque()

    for i in range(n):
        if in_degree[i] == 0:
            queue.append(i)
            dp[i][ord(colors[i]) - ord('a')] = 1

    processed = 0
    max_value = 0

    while queue:
        node = queue.popleft()
        processed += 1

        color_idx = ord(colors[node]) - ord('a')
        max_value = max(max_value, dp[node][color_idx])

        for neighbor in graph[node]:
            # Update neighbor's color counts
            for c in range(26):
                if c == ord(colors[neighbor]) - ord('a'):
                    dp[neighbor][c] = max(dp[neighbor][c], dp[node][c] + 1)
                else:
                    dp[neighbor][c] = max(dp[neighbor][c], dp[node][c])

            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return max_value if processed == n else -1
```

---

### 7. LC 2050: Parallel Courses III
**Difficulty:** Hard

**Problem:** Return minimum time to complete all courses when courses have different durations.

**Approach:**
- Topological sort with time tracking
- Track maximum time to reach each node
- Process prerequisites before course

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def minimumTime(n, relations, time):
    graph = defaultdict(list)
    in_degree = [0] * (n + 1)

    for prev, next in relations:
        graph[prev].append(next)
        in_degree[next] += 1

    queue = deque()
    max_time = [0] * (n + 1)

    for i in range(1, n + 1):
        if in_degree[i] == 0:
            queue.append(i)
            max_time[i] = time[i - 1]

    while queue:
        course = queue.popleft()

        for next_course in graph[course]:
            # Update time for next course
            max_time[next_course] = max(
                max_time[next_course],
                max_time[course] + time[next_course - 1]
            )

            in_degree[next_course] -= 1
            if in_degree[next_course] == 0:
                queue.append(next_course)

    return max(max_time)
```

---

### 8. LC 2115: Find All Possible Recipes
**Difficulty:** Medium

**Problem:** Find which recipes can be made from available ingredients.

**Approach:**
- Build dependency graph
- Topological sort starting from available ingredients
- Track which recipes become available

**Time Complexity:** O(R * I) where R = recipes, I = ingredients
**Space Complexity:** O(R + I)

**Code:**
```python
def findAllRecipes(recipes, ingredients, supplies):
    graph = defaultdict(list)
    in_degree = defaultdict(int)
    recipe_set = set(recipes)

    # Build graph
    for i, recipe in enumerate(recipes):
        for ingredient in ingredients[i]:
            if ingredient not in supplies:
                graph[ingredient].append(recipe)
                in_degree[recipe] += 1

    # Start with available supplies
    queue = deque(supplies)
    result = []

    while queue:
        item = queue.popleft()

        for recipe in graph[item]:
            in_degree[recipe] -= 1
            if in_degree[recipe] == 0:
                if recipe in recipe_set:
                    result.append(recipe)
                queue.append(recipe)

    return result
```

---

### 9. LC 2392: Build Matrix with Conditions
**Difficulty:** Hard

**Problem:** Build matrix satisfying row and column conditions.

**Approach:**
- Topological sort for rows and columns separately
- Detect cycles
- Place elements based on both orderings

**Time Complexity:** O(k + n^2)
**Space Complexity:** O(k + n^2)

**Code:**
```python
def buildMatrix(k, rowConditions, colConditions):
    def topoSort(conditions):
        graph = defaultdict(list)
        in_degree = [0] * (k + 1)

        for u, v in conditions:
            graph[u].append(v)
            in_degree[v] += 1

        queue = deque([i for i in range(1, k + 1) if in_degree[i] == 0])
        order = []

        while queue:
            node = queue.popleft()
            order.append(node)

            for neighbor in graph[node]:
                in_degree[neighbor] -= 1
                if in_degree[neighbor] == 0:
                    queue.append(neighbor)

        return order if len(order) == k else []

    row_order = topoSort(rowConditions)
    col_order = topoSort(colConditions)

    if not row_order or not col_order:
        return []

    # Build position maps
    row_pos = {num: i for i, num in enumerate(row_order)}
    col_pos = {num: i for i, num in enumerate(col_order)}

    # Build matrix
    matrix = [[0] * k for _ in range(k)]
    for num in range(1, k + 1):
        matrix[row_pos[num]][col_pos[num]] = num

    return matrix
```

---

## Additional Practice Problems

### 1. LC 207: Course Schedule
**Difficulty:** Medium

**Why It's Good Practice:**
- Basic topological sort application
- Cycle detection
- Foundation for more complex problems

**Code:**
```python
def canFinish(numCourses, prerequisites):
    graph = defaultdict(list)
    in_degree = [0] * numCourses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    count = 0

    while queue:
        course = queue.popleft()
        count += 1

        for next_course in graph[course]:
            in_degree[next_course] -= 1
            if in_degree[next_course] == 0:
                queue.append(next_course)

    return count == numCourses
```

---

### 2. LC 802: Find Eventual Safe States (BFS Version)
**Difficulty:** Medium

**Why It's Good Practice:**
- Reverse topological sort
- Understanding reverse dependencies
- Safe state determination

---

### 3. LC 1203: Sort Items by Groups Respecting Dependencies
**Difficulty:** Hard

**Why It's Good Practice:**
- Two-level topological sort
- Group ordering and item ordering
- Complex dependency management

---

## Common Pitfalls

1. **Not checking for cycles** - Verify all nodes processed
2. **Forgetting to initialize in-degrees** - Must count all incoming edges
3. **Building graph in wrong direction** - prereq → course, not course → prereq
4. **Not handling disconnected components** - Check all nodes with in-degree 0
5. **Off-by-one in node numbering** - Some problems use 0-indexed, others 1-indexed
6. **Not validating input** - Empty graph, single node, etc.

## Tips and Tricks

1. **In-degree Initialization:**
   ```python
   in_degree = [0] * n
   for u, v in edges:
       in_degree[v] += 1  # v depends on u
   ```

2. **Finding Starting Nodes:**
   ```python
   queue = deque([i for i in range(n) if in_degree[i] == 0])
   ```

3. **Level-by-Level Processing:**
   ```python
   level = 0
   while queue:
       level_size = len(queue)
       for _ in range(level_size):
           # Process current level
       level += 1
   ```

4. **Cycle Detection:**
   ```python
   if len(result) != n:
       # Cycle exists
       return []
   ```

5. **Multiple Valid Orders:**
   ```python
   # If queue has >1 element, multiple valid orders exist
   if len(queue) > 1:
       # Not unique
   ```

## Pattern Variations

### Count Topological Orders
```python
def countTopoSorts(n, edges):
    """Count number of valid topological orderings"""
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    def backtrack(remaining, current_in_degree):
        if not remaining:
            return 1

        count = 0
        for node in remaining:
            if current_in_degree[node] == 0:
                # Choose this node
                new_remaining = remaining - {node}
                new_in_degree = current_in_degree[:]

                for neighbor in graph[node]:
                    new_in_degree[neighbor] -= 1

                count += backtrack(new_remaining, new_in_degree)

        return count

    return backtrack(set(range(n)), in_degree)
```

### Longest Path in DAG
```python
def longestPath(n, edges, values):
    """Find longest weighted path in DAG"""
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    queue = deque([i for i in range(n) if in_degree[i] == 0])
    dp = values[:]  # dp[i] = longest path ending at i

    while queue:
        node = queue.popleft()

        for neighbor in graph[node]:
            dp[neighbor] = max(dp[neighbor], dp[node] + values[neighbor])
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return max(dp)
```

### Lexicographically Smallest Topological Order
```python
import heapq

def smallestTopoSort(n, edges):
    """Find lexicographically smallest topological order"""
    graph = defaultdict(list)
    in_degree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1

    # Use min-heap instead of queue
    heap = [i for i in range(n) if in_degree[i] == 0]
    heapq.heapify(heap)
    result = []

    while heap:
        node = heapq.heappop(heap)
        result.append(node)

        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                heapq.heappush(heap, neighbor)

    return result if len(result) == n else []
```

## Complexity Analysis Summary

| Operation | Time | Space |
|-----------|------|-------|
| Basic Topological Sort | O(V + E) | O(V) |
| With Level Tracking | O(V + E) | O(V) |
| All Topological Orders | O(V! * E) | O(V) |
| Longest Path in DAG | O(V + E) | O(V) |
| Lexicographically Smallest | O(V log V + E) | O(V) |

## Related Patterns
- Pattern 20: DFS Cycle Detection (alternative cycle detection)
- Pattern 26: Strongly Connected Components (related to DAG condensation)
- Pattern 23: Dijkstra's Algorithm (shortest path in DAG)
- Pattern 18: DFS Connected Components (graph traversal foundation)

---

**Next Pattern:** [Pattern 22: Deep Copy/Cloning](../Pattern-22-Deep-Copy-Cloning/README.md)
