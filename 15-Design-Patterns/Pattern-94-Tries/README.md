# Pattern 94: Tries

## Overview
The Trie (Prefix Tree) pattern implements a tree-like data structure for efficient string storage and retrieval, particularly useful for prefix-based operations. Each node represents a character, and paths from root to nodes form strings.

## Key Characteristics
- Tree structure for string storage
- Each node represents a character
- Efficient prefix-based operations
- Insert, search, startsWith in O(m) where m is string length
- Space complexity: O(ALPHABET_SIZE × N × M)
- Used for autocomplete, spell check, IP routing

## Template Code

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end

    def startsWith(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

## Problems from Spreadsheet

### LC 208: Implement Trie

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end

    def startsWith(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

### LC 211: Design Add and Search Words Data Structure

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def addWord(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word):
        def dfs(node, i):
            if i == len(word):
                return node.is_end

            if word[i] == '.':
                for child in node.children.values():
                    if dfs(child, i + 1):
                        return True
                return False

            if word[i] not in node.children:
                return False

            return dfs(node.children[word[i]], i + 1)

        return dfs(self.root, 0)
```

### LC 720: Longest Word in Dictionary

```python
def longestWord(words):
    trie = {}
    for word in words:
        node = trie
        for char in word:
            if char not in node:
                node[char] = {}
            node = node[char]
        node['#'] = word

    def dfs(node):
        result = ""
        for char in node:
            if char != '#' and '#' in node[char]:
                word = node[char]['#']
                next_word = dfs(node[char])

                if len(next_word) > len(result) or (len(next_word) == len(result) and next_word < result):
                    result = next_word

                if len(word) > len(result) or (len(word) == len(result) and word < result):
                    result = word

        return result

    return dfs(trie)
```

### LC 648: Replace Words

```python
def replaceWords(dictionary, sentence):
    trie = {}

    for word in dictionary:
        node = trie
        for char in word:
            if char not in node:
                node[char] = {}
            node = node[char]
        node['#'] = word

    def find_root(word):
        node = trie
        for char in word:
            if '#' in node:
                return node['#']
            if char not in node:
                return word
            node = node[char]
        return word

    words = sentence.split()
    return ' '.join(find_root(word) for word in words)
```

### LC 425: Word Squares

```python
def wordSquares(words):
    trie = {}

    for word in words:
        node = trie
        for char in word:
            if char not in node:
                node[char] = {'#': []}
            node[char]['#'].append(word)
            node = node[char]

    def build(square):
        if len(square) == len(words[0]):
            result.append(square[:])
            return

        prefix = ''.join(word[len(square)] for word in square)
        node = trie

        for char in prefix:
            if char not in node:
                return
            node = node[char]

        for word in node.get('#', []):
            square.append(word)
            build(square)
            square.pop()

    result = []
    for word in words:
        build([word])

    return result
```

### LC 642: Design Search Autocomplete System

```python
class AutocompleteSystem:
    class TrieNode:
        def __init__(self):
            self.children = {}
            self.sentences = {}

    def __init__(self, sentences, times):
        self.root = self.TrieNode()
        self.current = self.root
        self.search_term = ""

        for sentence, time in zip(sentences, times):
            self._insert(sentence, time)

    def _insert(self, sentence, time):
        node = self.root
        for char in sentence:
            if char not in node.children:
                node.children[char] = self.TrieNode()
            node = node.children[char]
            node.sentences[sentence] = node.sentences.get(sentence, 0) + time

    def input(self, c):
        if c == '#':
            self._insert(self.search_term, 1)
            self.search_term = ""
            self.current = self.root
            return []

        self.search_term += c

        if c not in self.current.children:
            self.current.children[c] = self.TrieNode()

        self.current = self.current.children[c]

        items = [(-count, sentence) for sentence, count in self.current.sentences.items()]
        items.sort()

        return [sentence for _, sentence in items[:3]]
```

### LC 745: Prefix and Suffix Search

```python
class WordFilter:
    def __init__(self, words):
        self.trie = {}

        for weight, word in enumerate(words):
            for i in range(len(word) + 1):
                key = word[i:] + '#' + word
                node = self.trie

                for char in key:
                    if char not in node:
                        node[char] = {}
                    node = node[char]
                    node['weight'] = weight

    def f(self, pref, suff):
        key = suff + '#' + pref
        node = self.trie

        for char in key:
            if char not in node:
                return -1
            node = node[char]

        return node.get('weight', -1)
```

## Common Operations

### Insert
- Time: O(m) where m is word length
- Space: O(m) per word

### Search
- Time: O(m)
- Space: O(1)

### Delete (not commonly used)
- Mark is_end as False
- Optionally prune empty branches

## When to Use Tries

- Prefix-based searching
- Autocomplete systems
- Spell checkers
- IP routing tables
- String matching with wildcards
- Dictionary implementations

## Advantages
- O(m) search time
- Better than hash table for prefix queries
- No hash collisions
- Alphabetically ordered traversal

## Disadvantages
- More space than hash table
- Slower than hash table for exact match
- Complex implementation

## Related Patterns
- DFS/BFS for trie traversal
- Backtracking for word search
- Hash map alternative for some problems

---

**Previous:** [Pattern 93: General/Specific Design](../Pattern-93-General-Specific-Design/README.md)
