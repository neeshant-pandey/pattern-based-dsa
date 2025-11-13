# Pattern 93: General/Specific Design

## Overview
The General/Specific Design pattern implements data structures with specific operations like stacks, queues, LRU caches, and other specialized containers. This requires careful design of APIs and efficient implementation of operations.

## Key Characteristics
- Custom data structure design
- Specific time complexity requirements
- Often combines multiple data structures
- API design and implementation
- Operations: insert, delete, getRandom, etc.

## Problems from Spreadsheet

### LC 146: LRU Cache

```python
class LRUCache:
    class Node:
        def __init__(self, key=0, val=0):
            self.key = key
            self.val = val
            self.prev = self.next = None

    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.head = self.Node()
        self.tail = self.Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def get(self, key):
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add_to_head(node)
        return node.val

    def put(self, key, value):
        if key in self.cache:
            self._remove(self.cache[key])
        node = self.Node(key, value)
        self._add_to_head(node)
        self.cache[key] = node

        if len(self.cache) > self.capacity:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_to_head(self, node):
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node
```

### LC 155: Min Stack

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self):
        if self.stack.pop() == self.min_stack[-1]:
            self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]
```

### LC 225: Implement Stack using Queues

```python
from collections import deque

class MyStack:
    def __init__(self):
        self.q = deque()

    def push(self, x):
        self.q.append(x)
        for _ in range(len(self.q) - 1):
            self.q.append(self.q.popleft())

    def pop(self):
        return self.q.popleft()

    def top(self):
        return self.q[0]

    def empty(self):
        return len(self.q) == 0
```

### LC 232: Implement Queue using Stacks

```python
class MyQueue:
    def __init__(self):
        self.s1 = []
        self.s2 = []

    def push(self, x):
        self.s1.append(x)

    def pop(self):
        self._move()
        return self.s2.pop()

    def peek(self):
        self._move()
        return self.s2[-1]

    def empty(self):
        return not self.s1 and not self.s2

    def _move(self):
        if not self.s2:
            while self.s1:
                self.s2.append(self.s1.pop())
```

### LC 295: Find Median from Data Stream

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []  # max heap
        self.large = []  # min heap

    def addNum(self, num):
        heapq.heappush(self.small, -num)

        if self.small and self.large and -self.small[0] > self.large[0]:
            heapq.heappush(self.large, -heapq.heappop(self.small))

        if len(self.small) > len(self.large) + 1:
            heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def findMedian(self):
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2.0
```

### LC 380: Insert Delete GetRandom O(1)

```python
import random

class RandomizedSet:
    def __init__(self):
        self.dict = {}
        self.list = []

    def insert(self, val):
        if val in self.dict:
            return False
        self.dict[val] = len(self.list)
        self.list.append(val)
        return True

    def remove(self, val):
        if val not in self.dict:
            return False
        idx = self.dict[val]
        last = self.list[-1]
        self.list[idx] = last
        self.dict[last] = idx
        self.list.pop()
        del self.dict[val]
        return True

    def getRandom(self):
        return random.choice(self.list)
```

### LC 460: LFU Cache

```python
from collections import defaultdict

class LFUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.min_freq = 0
        self.key_to_val = {}
        self.key_to_freq = {}
        self.freq_to_keys = defaultdict(OrderedDict)

    def get(self, key):
        if key not in self.key_to_val:
            return -1

        freq = self.key_to_freq[key]
        self.freq_to_keys[freq].pop(key)

        if not self.freq_to_keys[freq] and freq == self.min_freq:
            self.min_freq += 1

        self.key_to_freq[key] = freq + 1
        self.freq_to_keys[freq + 1][key] = None

        return self.key_to_val[key]

    def put(self, key, value):
        if self.capacity == 0:
            return

        if key in self.key_to_val:
            self.key_to_val[key] = value
            self.get(key)
            return

        if len(self.key_to_val) >= self.capacity:
            evict = next(iter(self.freq_to_keys[self.min_freq]))
            self.freq_to_keys[self.min_freq].pop(evict)
            del self.key_to_val[evict]
            del self.key_to_freq[evict]

        self.key_to_val[key] = value
        self.key_to_freq[key] = 1
        self.freq_to_keys[1][key] = None
        self.min_freq = 1
```

## Related Patterns
- Hash map + Doubly Linked List for LRU
- Two heaps for median
- Array + Hash map for O(1) operations

---

**Next:** [Pattern 94: Tries](../Pattern-94-Tries/README.md)
