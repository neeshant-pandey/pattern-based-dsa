# Pattern 26: Strongly Connected Components (SCC)

## Overview
A Strongly Connected Component (SCC) is a maximal set of vertices in a directed graph where every vertex is reachable from every other vertex in the set. Algorithms like Kosaraju's and Tarjan's efficiently find all SCCs in a graph. This pattern is fundamental for understanding graph structure, condensation graphs, and solving problems involving circular dependencies.

## Key Characteristics
- Applies only to directed graphs
- Vertices in same SCC can reach each other
- Uses DFS-based algorithms (Kosaraju, Tarjan)
- Tarjan's algorithm: single DFS pass
- Kosaraju's algorithm: two DFS passes
- Time Complexity: O(V + E)
- Space Complexity: O(V)

## When to Use This Pattern
- Finding circular dependencies
- Critical connections in directed graphs
- Social network analysis (mutual followers)
- Web page connectivity
- Compiler optimization
- Database schema analysis
- Identifying cycles in directed graphs

## Template Code

```python
from collections import defaultdict, deque

# Kosaraju's Algorithm (Two-pass DFS)
def kosaraju_scc(n, edges):
    """
    Find all strongly connected components using Kosaraju's algorithm
    n: number of vertices (0 to n-1)
    edges: list of directed edges [(u, v), ...]
    Returns: list of SCCs, each SCC is a list of vertices
    """
    # Build graph and reverse graph
    graph = defaultdict(list)
    reverse_graph = defaultdict(list)

    for u, v in edges:
        graph[u].append(v)
        reverse_graph[v].append(u)

    # Step 1: DFS to get finish times
    visited = set()
    stack = []

    def dfs1(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs1(neighbor)
        stack.append(node)  # Add to stack when done

    for i in range(n):
        if i not in visited:
            dfs1(i)

    # Step 2: DFS on reverse graph in reverse finish time order
    visited.clear()
    sccs = []

    def dfs2(node, scc):
        visited.add(node)
        scc.append(node)
        for neighbor in reverse_graph[node]:
            if neighbor not in visited:
                dfs2(neighbor, scc)

    while stack:
        node = stack.pop()
        if node not in visited:
            scc = []
            dfs2(node, scc)
            sccs.append(scc)

    return sccs


# Tarjan's Algorithm (Single-pass DFS)
def tarjan_scc(n, edges):
    """
    Find all strongly connected components using Tarjan's algorithm
    More efficient as it uses single DFS pass
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)

    index = [0]  # Current index
    stack = []
    on_stack = set()
    indices = {}  # Discovery time
    lowlinks = {}  # Lowest reachable index
    sccs = []

    def strongconnect(v):
        indices[v] = index[0]
        lowlinks[v] = index[0]
        index[0] += 1
        stack.append(v)
        on_stack.add(v)

        # Explore neighbors
        for w in graph[v]:
            if w not in indices:
                # Neighbor not yet visited
                strongconnect(w)
                lowlinks[v] = min(lowlinks[v], lowlinks[w])
            elif w in on_stack:
                # Back edge to node in current SCC
                lowlinks[v] = min(lowlinks[v], indices[w])

        # If v is root of SCC
        if lowlinks[v] == indices[v]:
            scc = []
            while True:
                w = stack.pop()
                on_stack.remove(w)
                scc.append(w)
                if w == v:
                    break
            sccs.append(scc)

    for v in range(n):
        if v not in indices:
            strongconnect(v)

    return sccs


# Build condensation graph
def build_condensation(n, edges):
    """
    Build condensation graph (DAG of SCCs)
    Each SCC becomes a single node
    """
    sccs = tarjan_scc(n, edges)

    # Map nodes to SCC id
    node_to_scc = {}
    for scc_id, scc in enumerate(sccs):
        for node in scc:
            node_to_scc[node] = scc_id

    # Build condensation graph
    condensation = defaultdict(set)
    for u, v in edges:
        scc_u = node_to_scc[u]
        scc_v = node_to_scc[v]
        if scc_u != scc_v:
            condensation[scc_u].add(scc_v)

    return sccs, condensation
```

```java
import java.util.*;

class Solution {
    // Kosaraju's Algorithm
    public List<List<Integer>> kosarajuSCC(int n, int[][] edges) {
        // Build graph and reverse graph
        List<Integer>[] graph = new ArrayList[n];
        List<Integer>[] reverseGraph = new ArrayList[n];

        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
            reverseGraph[i] = new ArrayList<>();
        }

        for (int[] edge : edges) {
            graph[edge[0]].add(edge[1]);
            reverseGraph[edge[1]].add(edge[0]);
        }

        // First DFS to get finish times
        boolean[] visited = new boolean[n];
        Stack<Integer> stack = new Stack<>();

        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                dfs1(i, graph, visited, stack);
            }
        }

        // Second DFS on reverse graph
        Arrays.fill(visited, false);
        List<List<Integer>> sccs = new ArrayList<>();

        while (!stack.isEmpty()) {
            int node = stack.pop();
            if (!visited[node]) {
                List<Integer> scc = new ArrayList<>();
                dfs2(node, reverseGraph, visited, scc);
                sccs.add(scc);
            }
        }

        return sccs;
    }

    private void dfs1(int node, List<Integer>[] graph,
                      boolean[] visited, Stack<Integer> stack) {
        visited[node] = true;

        for (int neighbor : graph[node]) {
            if (!visited[neighbor]) {
                dfs1(neighbor, graph, visited, stack);
            }
        }

        stack.push(node);
    }

    private void dfs2(int node, List<Integer>[] graph,
                      boolean[] visited, List<Integer> scc) {
        visited[node] = true;
        scc.add(node);

        for (int neighbor : graph[node]) {
            if (!visited[neighbor]) {
                dfs2(neighbor, graph, visited, scc);
            }
        }
    }
}

// Tarjan's Algorithm
class TarjanSCC {
    private int time;
    private int[] disc;
    private int[] low;
    private boolean[] onStack;
    private Stack<Integer> stack;
    private List<List<Integer>> sccs;
    private List<Integer>[] graph;

    public List<List<Integer>> findSCCs(int n, int[][] edges) {
        graph = new ArrayList[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new ArrayList<>();
        }

        for (int[] edge : edges) {
            graph[edge[0]].add(edge[1]);
        }

        time = 0;
        disc = new int[n];
        low = new int[n];
        onStack = new boolean[n];
        stack = new Stack<>();
        sccs = new ArrayList<>();

        Arrays.fill(disc, -1);

        for (int i = 0; i < n; i++) {
            if (disc[i] == -1) {
                dfs(i);
            }
        }

        return sccs;
    }

    private void dfs(int u) {
        disc[u] = low[u] = time++;
        stack.push(u);
        onStack[u] = true;

        for (int v : graph[u]) {
            if (disc[v] == -1) {
                dfs(v);
                low[u] = Math.min(low[u], low[v]);
            } else if (onStack[v]) {
                low[u] = Math.min(low[u], disc[v]);
            }
        }

        // If u is root of SCC
        if (low[u] == disc[u]) {
            List<Integer> scc = new ArrayList<>();
            while (true) {
                int v = stack.pop();
                onStack[v] = false;
                scc.add(v);
                if (v == u) break;
            }
            sccs.add(scc);
        }
    }
}
```

## Visual Representation

```
Example Graph:
0 → 1 → 2
↓   ↑   ↓
3 ← 4 ← 5

SCCs:
SCC1: {0, 1, 3, 4} - all can reach each other
SCC2: {2, 5} - can reach each other
SCC3: {6} - single node

Kosaraju's Algorithm:

Step 1: DFS to get finish times
Visit order: 0 → 1 → 2 → 5 → 4 → 3
Finish times (stack): [3, 4, 5, 2, 1, 0]

Step 2: Reverse graph DFS
Reverse: 0 ← 1 ← 2
         ↑   ↓   ↑
         3 → 4 → 5

Process in reverse finish time:
0 → finds SCC {0, 1, 3, 4}
2 → finds SCC {2, 5}

Tarjan's Algorithm:

Track: disc (discovery time), low (lowest reachable)

Visit 0: disc[0]=0, low[0]=0, stack=[0]
Visit 1: disc[1]=1, low[1]=1, stack=[0,1]
Visit 2: disc[2]=2, low[2]=2, stack=[0,1,2]
Visit 5: disc[5]=3, low[5]=3, stack=[0,1,2,5]
  Back to 2: low[2]=min(2,3)=2
  Pop SCC: {5, 2}
Visit 4: disc[4]=4, low[4]=4, stack=[0,1,4]
  Edge to 1: low[4]=min(4,1)=1
Visit 3: disc[3]=5, low[3]=5, stack=[0,1,4,3]
  Edge to 0: low[3]=min(5,0)=0
  Back propagate: low values updated
  Pop SCC: {3, 4, 1, 0}
```

## Problems from Spreadsheet

### 1. LC 210: Course Schedule II (SCC Approach)
**Difficulty:** Medium

**Problem:** Return course ordering or detect if impossible (uses topological sort, related to SCC).

**Approach:**
- If SCCs exist (cycles), impossible
- Otherwise topological sort
- Can use SCC to verify DAG

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def findOrder(numCourses, prerequisites):
    # Build graph
    graph = defaultdict(list)
    for course, prereq in prerequisites:
        graph[prereq].append(course)

    # Check for cycles using SCC
    # If any SCC has size > 1, cycle exists
    sccs = tarjan_scc(numCourses, prerequisites)

    for scc in sccs:
        if len(scc) > 1:
            return []  # Cycle detected

    # Topological sort (could also use condensation graph)
    # ... (implementation from Pattern 21)
```

---

### 2. LC 547: Number of Provinces (SCC Version)
**Difficulty:** Medium

**Problem:** Count connected components (undirected graph, but shows SCC concept).

**Approach:**
- For undirected graph, connected components = SCCs
- Each province is an SCC

**Time Complexity:** O(n^2)
**Space Complexity:** O(n)

---

### 3. LC 1192: Critical Connections in Network
**Difficulty:** Hard

**Problem:** Find all critical connections (bridges) whose removal disconnects the network.

**Approach:**
- Use Tarjan's algorithm modified for bridges
- Bridge exists when low[v] > disc[u]
- Not quite SCC but uses similar technique

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Code:**
```python
def criticalConnections(n, connections):
    graph = defaultdict(list)
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = [0]
    bridges = []

    def dfs(u, parent):
        disc[u] = low[u] = time[0]
        time[0] += 1

        for v in graph[u]:
            if v == parent:
                continue

            if disc[v] == -1:
                dfs(v, u)
                low[u] = min(low[u], low[v])

                # Check if bridge
                if low[v] > disc[u]:
                    bridges.append([u, v])
            else:
                low[u] = min(low[u], disc[v])

    dfs(0, -1)
    return bridges
```

---

### 4. LC 2127: Maximum Employees to Invite
**Difficulty:** Hard

**Problem:** Maximum employees invited considering mutual favorites (related to SCC cycles).

**Approach:**
- Find cycles in favorite graph
- Each cycle can form invitation group
- Use SCC to identify cycles

**Time Complexity:** O(n)
**Space Complexity:** O(n)

**Code:**
```python
def maximumInvitations(favorite):
    n = len(favorite)

    # Build graph
    edges = [(i, favorite[i]) for i in range(n)]

    # Find SCCs
    sccs = tarjan_scc(n, edges)

    # Process cycles
    max_invited = 0

    # Case 1: Cycles of length 2 (mutual favorites)
    two_cycles = []
    for scc in sccs:
        if len(scc) == 2:
            a, b = scc
            if favorite[a] == b and favorite[b] == a:
                two_cycles.append((a, b))

    # Case 2: Cycles of length > 2
    for scc in sccs:
        if len(scc) > 2:
            # Check if valid cycle
            is_cycle = all(favorite[scc[i]] == scc[(i+1) % len(scc)]
                          for i in range(len(scc)))
            if is_cycle:
                max_invited = max(max_invited, len(scc))

    # Calculate for 2-cycles with tails
    if two_cycles:
        total = 0
        for a, b in two_cycles:
            # Find longest path to a (not from b)
            # Find longest path to b (not from a)
            # Add 2 + both paths
            # (Detailed implementation omitted for brevity)
            pass

    return max_invited
```

---

## Additional Practice Problems

### 1. Social Network Mutual Followers
**Difficulty:** Medium

**Why It's Good Practice:**
- Real-world SCC application
- Finding communities
- Understanding bidirectional relationships

**Code:**
```python
def findMutualGroups(n, follows):
    """
    Find groups of mutually following users
    follows: [(user_a, user_b)] meaning a follows b
    """
    sccs = kosaraju_scc(n, follows)

    # Filter to groups with mutual follows
    mutual_groups = []
    for scc in sccs:
        if len(scc) > 1:
            mutual_groups.append(scc)

    return mutual_groups
```

---

### 2. Package Dependency Cycles
**Difficulty:** Medium

**Why It's Good Practice:**
- Detecting circular dependencies
- Real software engineering problem
- Good for understanding DAG requirement

**Code:**
```python
def findCircularDependencies(packages, dependencies):
    """
    Find groups of packages with circular dependencies
    """
    # Map package names to indices
    pkg_to_id = {pkg: i for i, pkg in enumerate(packages)}

    edges = [(pkg_to_id[a], pkg_to_id[b]) for a, b in dependencies]

    sccs = tarjan_scc(len(packages), edges)

    # Circular dependencies are SCCs with size > 1
    circular = []
    for scc in sccs:
        if len(scc) > 1:
            circular.append([packages[i] for i in scc])

    return circular
```

---

### 3. Website Link Structure Analysis
**Difficulty:** Hard

**Why It's Good Practice:**
- Analyzing web graph structure
- Finding strongly connected web communities
- Understanding information flow

---

## Common Pitfalls

1. **Confusing with connected components** - SCC is for directed graphs only
2. **Wrong DFS order in Kosaraju** - Must use reverse finish time order
3. **Not handling disconnected components** - Must try all unvisited nodes
4. **Forgetting to build reverse graph** - Kosaraju requires it
5. **Stack management in Tarjan** - Must track what's on stack
6. **Not initializing discovery times** - Use -1 for unvisited

## Tips and Tricks

1. **Kosaraju Template:**
   ```python
   # Pass 1: Get finish times
   def dfs1(node):
       visited.add(node)
       for neighbor in graph[node]:
           if neighbor not in visited:
               dfs1(neighbor)
       stack.append(node)

   # Pass 2: Find SCCs
   def dfs2(node, scc):
       visited.add(node)
       scc.append(node)
       for neighbor in reverse_graph[node]:
           if neighbor not in visited:
               dfs2(neighbor, scc)
   ```

2. **Tarjan Low-Link Update:**
   ```python
   # For tree edge
   low[u] = min(low[u], low[v])

   # For back edge (v on stack)
   low[u] = min(low[u], disc[v])
   ```

3. **Detecting SCC Root:**
   ```python
   if low[v] == disc[v]:
       # v is root of SCC
       # Pop stack until v
   ```

4. **Building Condensation:**
   ```python
   node_to_scc = {}
   for scc_id, scc in enumerate(sccs):
       for node in scc:
           node_to_scc[node] = scc_id
   ```

5. **Checking if DAG:**
   ```python
   # If all SCCs have size 1, it's a DAG
   is_dag = all(len(scc) == 1 for scc in sccs)
   ```

## Pattern Variations

### SCC with Node Values
```python
def scc_with_values(n, edges, values):
    """Find SCC and sum values in each component"""
    sccs = tarjan_scc(n, edges)

    scc_values = []
    for scc in sccs:
        total = sum(values[node] for node in scc)
        scc_values.append((scc, total))

    return scc_values
```

### Largest SCC
```python
def largest_scc(n, edges):
    """Find the largest strongly connected component"""
    sccs = tarjan_scc(n, edges)
    return max(sccs, key=len) if sccs else []
```

### Count SCCs by Size
```python
from collections import Counter

def count_sccs_by_size(n, edges):
    """Count how many SCCs of each size"""
    sccs = tarjan_scc(n, edges)
    sizes = [len(scc) for scc in sccs]
    return Counter(sizes)
```

## Complexity Analysis Summary

| Algorithm | Time | Space | Passes |
|-----------|------|-------|--------|
| Kosaraju | O(V + E) | O(V) | 2 DFS |
| Tarjan | O(V + E) | O(V) | 1 DFS |
| Condensation | O(V + E) | O(V) | + SCC |

## Optimization Techniques

### 1. Early Termination
```python
# If looking for any cycle
if len(scc) > 1:
    return True  # Cycle found
```

### 2. Iterative Tarjan
```python
# Use explicit stack to avoid recursion limit
def tarjan_iterative(n, edges):
    # Implementation using explicit stack
    # More complex but avoids stack overflow
    pass
```

### 3. Parallel SCC
```python
# For very large graphs, can parallelize
# Different SCCs are independent
```

## Common Extensions

### SCC in Undirected Graph
```python
# In undirected graph, SCC = connected components
# Use simpler DFS or Union-Find
```

### Path Between SCCs
```python
def path_exists_sccs(sccs, condensation, u, v, node_to_scc):
    """Check if path exists in condensation graph"""
    scc_u = node_to_scc[u]
    scc_v = node_to_scc[v]

    if scc_u == scc_v:
        return True  # Same SCC

    # BFS on condensation graph
    from collections import deque
    queue = deque([scc_u])
    visited = {scc_u}

    while queue:
        scc = queue.popleft()
        if scc == scc_v:
            return True

        for next_scc in condensation[scc]:
            if next_scc not in visited:
                visited.add(next_scc)
                queue.append(next_scc)

    return False
```

## Related Patterns
- Pattern 20: DFS Cycle Detection (finds cycles, SCC extends this)
- Pattern 21: BFS Topological Sort (condensation graph is DAG)
- Pattern 27: Bridges & Articulation Points (related Tarjan technique)
- Pattern 18: DFS Connected Components (undirected version)

---

**Next Pattern:** [Pattern 27: Bridges & Articulation Points](../Pattern-27-Bridges-Articulation-Points/README.md)
