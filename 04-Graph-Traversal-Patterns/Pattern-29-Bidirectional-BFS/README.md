# Pattern 29: Bidirectional BFS

## Overview
Bidirectional BFS searches from both the source and target simultaneously, meeting in the middle. This approach can dramatically reduce search space from O(b^d) to O(b^(d/2)) where b is branching factor and d is depth. It's particularly effective for shortest path problems where both start and end are known, essentially cutting the search space in half.

## Key Characteristics
- Searches from both start and goal simultaneously
- Meets in the middle
- Reduces search space exponentially
- Requires knowing both source and destination
- Works on undirected or bidirectional graphs
- Time Complexity: O(b^(d/2)) vs O(b^d) for regular BFS
- Space Complexity: O(b^(d/2))

## When to Use This Pattern
- Word ladder problems
- Shortest transformation sequence
- Two-ended search problems
- Large search spaces with known endpoints
- Social network distance
- Shortest path in large graphs
- Optimization over single-direction BFS

## Template Code

```python
from collections import deque, defaultdict

def bidirectional_bfs(start, end, graph):
    """
    Bidirectional BFS for shortest path
    Returns: distance or -1 if no path exists
    """
    if start == end:
        return 0

    # Two frontiers
    front_forward = {start}
    front_backward = {end}

    # Visited sets
    visited_forward = {start: 0}  # node: distance
    visited_backward = {end: 0}

    distance = 1

    while front_forward and front_backward:
        # Always expand smaller frontier
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward
            visited_forward, visited_backward = visited_backward, visited_forward

        next_front = set()

        for node in front_forward:
            for neighbor in graph.get(node, []):
                # Check if reached other side
                if neighbor in visited_backward:
                    return distance + visited_backward[neighbor]

                if neighbor not in visited_forward:
                    visited_forward[neighbor] = distance
                    next_front.add(neighbor)

        front_forward = next_front
        distance += 1

    return -1  # No path found


def bidirectional_bfs_path(start, end, graph):
    """
    Bidirectional BFS that returns actual path
    Returns: path from start to end or None
    """
    if start == end:
        return [start]

    front_forward = {start}
    front_backward = {end}
    visited_forward = {start: None}
    visited_backward = {end: None}

    while front_forward and front_backward:
        # Expand smaller frontier
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward
            visited_forward, visited_backward = visited_backward, visited_forward
            reverse = True
        else:
            reverse = False

        next_front = set()

        for node in front_forward:
            for neighbor in graph.get(node, []):
                if neighbor in visited_backward:
                    # Found connection
                    path1 = reconstruct_path(visited_forward, start, node)
                    path2 = reconstruct_path(visited_backward, end, neighbor)

                    if reverse:
                        return path2[::-1] + path1[1:]
                    else:
                        return path1 + path2[::-1][1:]

                if neighbor not in visited_forward:
                    visited_forward[neighbor] = node
                    next_front.add(neighbor)

        front_forward = next_front

    return None


def reconstruct_path(visited, start, end):
    """Reconstruct path from visited dictionary"""
    path = []
    curr = end

    while curr is not None:
        path.append(curr)
        curr = visited[curr]

    return path[::-1]


# Word transformation variant
def bidirectional_word_ladder(start, end, word_list):
    """
    Bidirectional BFS for word ladder
    Transform start to end one letter at a time
    """
    if end not in word_list:
        return 0

    word_set = set(word_list)
    front_forward = {start}
    front_backward = {end}
    visited = set([start, end])
    distance = 1

    while front_forward and front_backward:
        # Expand smaller frontier
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward

        next_front = set()

        for word in front_forward:
            for i in range(len(word)):
                for c in 'abcdefghijklmnopqrstuvwxyz':
                    next_word = word[:i] + c + word[i+1:]

                    if next_word in front_backward:
                        return distance + 1

                    if next_word in word_set and next_word not in visited:
                        visited.add(next_word)
                        next_front.add(next_word)

        front_forward = next_front
        distance += 1

    return 0


# Generic bidirectional search with custom neighbor function
def bidirectional_search(start, end, get_neighbors):
    """
    Generic bidirectional search
    get_neighbors: function that returns neighbors of a node
    """
    if start == end:
        return 0

    front_forward = {start}
    front_backward = {end}
    visited_forward = {start}
    visited_backward = {end}
    steps = 1

    while front_forward and front_backward:
        # Choose smaller frontier
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward
            visited_forward, visited_backward = visited_backward, visited_forward

        next_front = set()

        for node in front_forward:
            for neighbor in get_neighbors(node):
                if neighbor in visited_backward:
                    return steps

                if neighbor not in visited_forward:
                    visited_forward.add(neighbor)
                    next_front.add(neighbor)

        front_forward = next_front
        steps += 1

    return -1
```

```java
import java.util.*;

class Solution {
    public int bidirectionalBFS(String start, String end,
                                Map<String, List<String>> graph) {
        if (start.equals(end)) {
            return 0;
        }

        Set<String> frontForward = new HashSet<>();
        Set<String> frontBackward = new HashSet<>();
        Set<String> visitedForward = new HashSet<>();
        Set<String> visitedBackward = new HashSet<>();

        frontForward.add(start);
        frontBackward.add(end);
        visitedForward.add(start);
        visitedBackward.add(end);

        int distance = 1;

        while (!frontForward.isEmpty() && !frontBackward.isEmpty()) {
            // Expand smaller frontier
            if (frontForward.size() > frontBackward.size()) {
                Set<String> temp = frontForward;
                frontForward = frontBackward;
                frontBackward = temp;

                temp = visitedForward;
                visitedForward = visitedBackward;
                visitedBackward = temp;
            }

            Set<String> nextFront = new HashSet<>();

            for (String node : frontForward) {
                for (String neighbor : graph.getOrDefault(node,
                                                         new ArrayList<>())) {
                    if (visitedBackward.contains(neighbor)) {
                        return distance;
                    }

                    if (!visitedForward.contains(neighbor)) {
                        visitedForward.add(neighbor);
                        nextFront.add(neighbor);
                    }
                }
            }

            frontForward = nextFront;
            distance++;
        }

        return -1;
    }
}

// Word Ladder implementation
class WordLadder {
    public int ladderLength(String beginWord, String endWord,
                           List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);

        if (!wordSet.contains(endWord)) {
            return 0;
        }

        Set<String> frontForward = new HashSet<>();
        Set<String> frontBackward = new HashSet<>();
        Set<String> visited = new HashSet<>();

        frontForward.add(beginWord);
        frontBackward.add(endWord);
        visited.add(beginWord);
        visited.add(endWord);

        int distance = 1;

        while (!frontForward.isEmpty() && !frontBackward.isEmpty()) {
            if (frontForward.size() > frontBackward.size()) {
                Set<String> temp = frontForward;
                frontForward = frontBackward;
                frontBackward = temp;
            }

            Set<String> nextFront = new HashSet<>();

            for (String word : frontForward) {
                char[] chars = word.toCharArray();

                for (int i = 0; i < chars.length; i++) {
                    char oldChar = chars[i];

                    for (char c = 'a'; c <= 'z'; c++) {
                        chars[i] = c;
                        String nextWord = new String(chars);

                        if (frontBackward.contains(nextWord)) {
                            return distance + 1;
                        }

                        if (wordSet.contains(nextWord) &&
                            !visited.contains(nextWord)) {
                            visited.add(nextWord);
                            nextFront.add(nextWord);
                        }
                    }

                    chars[i] = oldChar;
                }
            }

            frontForward = nextFront;
            distance++;
        }

        return 0;
    }
}
```

## Visual Representation

```
Regular BFS (searching for node 8):
Level 0:           1
Level 1:       2       3
Level 2:     4   5   6   7
Level 3:   8 9 10...

Nodes explored: 1 + 2 + 4 + 8 = 15 nodes (if binary tree)

Bidirectional BFS:
From start (1):        From end (8):
Level 0: 1             Level 0: 8
Level 1: 2, 3          Level 1: 4
                       Meet at level 2!

Nodes explored: 1 + 2 + 2 + 1 = 6 nodes

Search Space Reduction:
Regular BFS: O(b^d) = O(2^3) = 8
Bidirectional: O(b^(d/2)) = O(2^1.5) ≈ 3

Example Execution:
start = "hit"
end = "cog"
wordList = ["hot","dot","dog","lot","log","cog"]

Forward: hit
Backward: cog

Step 1:
Forward: {hot}        (hit → hot)
Backward: {dog, log}  (cog → dog, log)

Step 2:
Forward: {dot, lot}   (hot → dot, lot)
Backward: {dot, dog}  (log → dog, dot)

MEET at "dot"!
Path: hit → hot → dot → dog → cog
Length: 5
```

## Problems from Spreadsheet

### 1. LC 127: Word Ladder
**Difficulty:** Hard

**Problem:** Find shortest transformation sequence from beginWord to endWord.

**Approach:**
- Bidirectional BFS from both ends
- Generate neighbors by changing one letter
- Meet in the middle for optimal solution

**Time Complexity:** O(M * N) where M = word length, N = word count
**Space Complexity:** O(N)

**Code:**
```python
def ladderLength(beginWord, endWord, wordList):
    if endWord not in wordList:
        return 0

    word_set = set(wordList)
    front_forward = {beginWord}
    front_backward = {endWord}
    visited = {beginWord, endWord}
    length = 1

    while front_forward and front_backward:
        # Expand smaller frontier
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward

        next_front = set()

        for word in front_forward:
            for i in range(len(word)):
                for c in 'abcdefghijklmnopqrstuvwxyz':
                    next_word = word[:i] + c + word[i+1:]

                    if next_word in front_backward:
                        return length + 1

                    if next_word in word_set and next_word not in visited:
                        visited.add(next_word)
                        next_front.add(next_word)

        front_forward = next_front
        length += 1

    return 0
```

---

### 2. LC 126: Word Ladder II
**Difficulty:** Hard

**Problem:** Find all shortest transformation sequences.

**Approach:**
- Bidirectional BFS to find shortest path length
- Then reconstruct all paths of that length
- More complex as needs all paths

**Time Complexity:** O(M * N)
**Space Complexity:** O(N)

**Code:**
```python
from collections import defaultdict, deque

def findLadders(beginWord, endWord, wordList):
    if endWord not in wordList:
        return []

    word_set = set(wordList)
    word_set.add(beginWord)

    # Build graph of transformations
    graph = defaultdict(list)

    def get_neighbors(word):
        neighbors = []
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + c + word[i+1:]
                if next_word in word_set:
                    neighbors.append(next_word)
        return neighbors

    # Bidirectional BFS to find shortest distance
    def bfs_distance():
        front_forward = {beginWord}
        front_backward = {endWord}
        visited_forward = {beginWord: 0}
        visited_backward = {endWord: 0}
        dist = 1

        while front_forward and front_backward:
            if len(front_forward) > len(front_backward):
                front_forward, front_backward = front_backward, front_forward
                visited_forward, visited_backward = visited_backward, visited_forward

            next_front = set()

            for word in front_forward:
                for next_word in get_neighbors(word):
                    if next_word in visited_backward:
                        return dist + visited_backward[next_word]

                    if next_word not in visited_forward:
                        visited_forward[next_word] = dist
                        next_front.add(next_word)

            front_forward = next_front
            dist += 1

        return -1

    target_len = bfs_distance()
    if target_len == -1:
        return []

    # DFS to find all paths of target length
    paths = []

    def dfs(word, path):
        if len(path) == target_len:
            if word == endWord:
                paths.append(path[:])
            return

        for next_word in get_neighbors(word):
            if next_word not in path:
                path.append(next_word)
                dfs(next_word, path)
                path.pop()

    dfs(beginWord, [beginWord])
    return paths
```

---

### 3. LC 815: Bus Routes
**Difficulty:** Hard

**Problem:** Find minimum buses to take from source to target stop.

**Approach:**
- Bidirectional BFS on routes (not stops)
- Each route is a node in graph
- Meet in middle to find minimum

**Time Complexity:** O(N * M) where N = routes, M = stops per route
**Space Complexity:** O(N * M)

**Code:**
```python
from collections import defaultdict, deque

def numBusesToDestination(routes, source, target):
    if source == target:
        return 0

    # Build graph: stop -> list of routes
    stop_to_routes = defaultdict(set)
    for i, route in enumerate(routes):
        for stop in route:
            stop_to_routes[stop].add(i)

    # BFS on routes
    visited_routes = set()
    queue = deque([(source, 0)])  # (stop, buses)
    visited_stops = {source}

    while queue:
        stop, buses = queue.popleft()

        if stop == target:
            return buses

        # Try all routes through this stop
        for route_idx in stop_to_routes[stop]:
            if route_idx in visited_routes:
                continue

            visited_routes.add(route_idx)

            # Add all stops on this route
            for next_stop in routes[route_idx]:
                if next_stop not in visited_stops:
                    visited_stops.add(next_stop)
                    queue.append((next_stop, buses + 1))

    return -1
```

**Bidirectional Version:**
```python
def numBusesToDestination(routes, source, target):
    if source == target:
        return 0

    stop_to_routes = defaultdict(set)
    for i, route in enumerate(routes):
        for stop in route:
            stop_to_routes[stop].add(i)

    front_forward = {source}
    front_backward = {target}
    visited_forward = set()
    visited_backward = set()
    buses = 0

    while front_forward and front_backward:
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward
            visited_forward, visited_backward = visited_backward, visited_forward

        buses += 1
        next_front = set()

        for stop in front_forward:
            for route_idx in stop_to_routes[stop]:
                if route_idx in visited_forward:
                    continue

                visited_forward.add(route_idx)

                for next_stop in routes[route_idx]:
                    if next_stop in front_backward:
                        return buses

                    next_front.add(next_stop)

        front_forward = next_front

    return -1
```

---

## Additional Practice Problems

### 1. LC 752: Open the Lock
**Difficulty:** Medium

**Why It's Good Practice:**
- State space search
- Bidirectional optimization
- Classic puzzle problem

**Code:**
```python
def openLock(deadends, target):
    dead = set(deadends)

    if "0000" in dead:
        return -1
    if target == "0000":
        return 0

    def neighbors(node):
        for i in range(4):
            digit = int(node[i])
            for d in [-1, 1]:
                new_digit = (digit + d) % 10
                yield node[:i] + str(new_digit) + node[i+1:]

    front_forward = {"0000"}
    front_backward = {target}
    visited = {"0000", target}
    steps = 0

    while front_forward and front_backward:
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward

        next_front = set()

        for node in front_forward:
            for neighbor in neighbors(node):
                if neighbor in front_backward:
                    return steps + 1

                if neighbor not in dead and neighbor not in visited:
                    visited.add(neighbor)
                    next_front.add(neighbor)

        front_forward = next_front
        steps += 1

    return -1
```

---

### 2. Six Degrees of Separation
**Difficulty:** Medium

**Why It's Good Practice:**
- Social network application
- Finding shortest path between people
- Real-world bidirectional BFS use case

---

### 3. Minimum Genetic Mutation
**Difficulty:** Medium

**Why It's Good Practice:**
- Similar to word ladder
- Gene sequence transformation
- Good practice for bidirectional technique

---

## Common Pitfalls

1. **Not swapping frontiers correctly** - Must swap both frontier and visited sets
2. **Forgetting to check intersection** - Check if neighbor in opposite frontier
3. **Not choosing smaller frontier** - Key optimization
4. **Incorrect path reconstruction** - Need to merge paths from both directions
5. **Not handling initial state** - Check if start equals end
6. **Wrong distance calculation** - Remember to add distances from both sides

## Tips and Tricks

1. **Basic Template:**
   ```python
   front_forward = {start}
   front_backward = {end}
   visited_forward = {start}
   visited_backward = {end}

   while front_forward and front_backward:
       # Expand smaller
       if len(front_forward) > len(front_backward):
           front_forward, front_backward = front_backward, front_forward
           visited_forward, visited_backward = visited_backward, visited_forward

       next_front = set()
       for node in front_forward:
           for neighbor in get_neighbors(node):
               if neighbor in visited_backward:
                   return distance  # Found!
   ```

2. **Choosing Smaller Frontier:**
   ```python
   if len(front_forward) > len(front_backward):
       # Swap to always expand smaller
   ```

3. **Meeting Condition:**
   ```python
   if neighbor in visited_backward:
       return dist_forward + dist_backward
   ```

4. **Path Reconstruction:**
   ```python
   path1 = reconstruct(start, meeting_point, visited_forward)
   path2 = reconstruct(end, meeting_point, visited_backward)
   return path1 + path2[::-1][1:]
   ```

5. **State Space Problems:**
   ```python
   def get_next_states(state):
       # Generate all valid next states
       return next_states
   ```

## Pattern Variations

### Bidirectional A*
```python
def bidirectional_a_star(start, end, heuristic):
    """Bidirectional search with heuristic"""
    import heapq

    heap_forward = [(0, start)]
    heap_backward = [(0, end)]
    g_forward = {start: 0}
    g_backward = {end: 0}

    while heap_forward and heap_backward:
        # Expand from both ends with heuristic
        # Meet in middle
        pass
```

### Multi-Source Bidirectional
```python
def multi_source_bidirectional(sources, targets, graph):
    """Bidirectional BFS from multiple sources to multiple targets"""
    front_forward = set(sources)
    front_backward = set(targets)
    visited_forward = set(sources)
    visited_backward = set(targets)

    steps = 0

    while front_forward and front_backward:
        if len(front_forward) > len(front_backward):
            front_forward, front_backward = front_backward, front_forward
            visited_forward, visited_backward = visited_backward, visited_forward

        next_front = set()

        for node in front_forward:
            for neighbor in graph[node]:
                if neighbor in visited_backward:
                    return steps

                if neighbor not in visited_forward:
                    visited_forward.add(neighbor)
                    next_front.add(neighbor)

        front_forward = next_front
        steps += 1

    return -1
```

## Complexity Analysis Summary

| Operation | Time | Space | vs Regular BFS |
|-----------|------|-------|----------------|
| Bidirectional BFS | O(b^(d/2)) | O(b^(d/2)) | ~√ reduction |
| Regular BFS | O(b^d) | O(b^d) | Baseline |
| Path Reconstruction | O(d) | O(d) | Same |

b = branching factor, d = depth of solution

## When NOT to Use

1. **Unknown target** - Need to know destination
2. **Very low branching factor** - Overhead not worth it
3. **Shallow searches** - Regular BFS sufficient
4. **One-way edges** - Need bidirectional connectivity
5. **Asymmetric costs** - Forward and backward must have same costs

## Related Patterns
- Pattern 19: BFS Connected Components (foundation)
- Pattern 23: Dijkstra's Algorithm (weighted version)
- A* Algorithm (heuristic bidirectional search)
- Pattern 18: DFS Connected Components (alternative traversal)

---

**End of Graph Traversal Patterns**

This completes all 12 Graph Traversal Patterns (Patterns 18-29). These patterns cover the fundamental graph algorithms essential for technical interviews and real-world applications.
