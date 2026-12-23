# Data Structures, Algorithms and Complexity for Security Engineers

## Why DSA matters

Security tools parse large logs, analyse traffic, traverse identity graphs, correlate indicators and process large datasets. Data structures affect correctness, memory, speed and denial-of-service exposure. An algorithm with poor worst-case behaviour can be abused with crafted input.

## Complexity

Big-O describes asymptotic growth as input size grows, ignoring constants and lower-order terms. Common orders:

- O(1): constant access/operation, e.g. array indexing.
- O(log n): logarithmic, e.g. balanced-tree search.
- O(n): linear scan.
- O(n log n): efficient comparison sorting.
- O(n²): nested pairwise work.
- O(2^n), O(n!): exponential/factorial; rapidly infeasible.

Average-case, worst-case and amortised complexity differ. Hash-table lookup is expected O(1) under good hashing but can degrade with collisions. A claimed complexity must include the relevant input dimension.

## Core structures

- Array/list: indexed sequential storage; dynamic arrays append amortised O(1), insert/remove in middle O(n).
- Linked list: node references; access O(n), insert at known node O(1).
- Stack: LIFO; push/pop O(1).
- Queue/deque: FIFO/double-ended operations; often O(1).
- Hash map/set: key lookup; average O(1), collision and resizing considerations.
- Tree: hierarchical structure; balanced search tree operations O(log n); unbalanced can be O(n).
- Heap/priority queue: get min/max O(1), insert/remove O(log n).
- Graph: vertices/edges; adjacency list uses O(V+E) space; matrix O(V²).
- Trie: prefix lookup, useful for strings/IP prefix structures depending on implementation.

## Algorithms

Learn linear/binary search, sorting (merge, quick, heap, insertion), recursion, divide-and-conquer, greedy methods, dynamic programming, backtracking, BFS, DFS, topological sorting, shortest paths (Dijkstra/Bellman-Ford), minimum spanning tree and union-find.

Binary search requires sorted input and careful boundary invariants. BFS finds shortest paths in unweighted graphs. Dijkstra assumes non-negative edge weights. Bellman-Ford handles negative edges but detects reachable negative cycles.

## Python examples

Two Sum with a hash map:

```python
def two_sum(nums: list[int], target: int) -> tuple[int, int] | None:
    seen: dict[int, int] = {}
    for i, value in enumerate(nums):
        needed = target - value
        if needed in seen:
            return seen[needed], i
        seen[value] = i
    return None
```

Expected time O(n), additional space O(n). The complement approach avoids checking every pair. In a nested-loop version, time is O(n²) and extra space is O(1).

## Security applications

- Hash maps for deduplication and IOC lookups.
- Tries/radix trees for IP prefix lookup.
- Graphs for AD relationships and attack-path analysis.
- Heaps for priority scheduling and alert queues.
- Streaming algorithms for approximate counts.
- Dynamic programming for sequence alignment and some cryptanalysis tasks.

## Algorithmic denial of service

Beware pathological regexes, collision-heavy hashes, deeply nested parsers, decompression bombs, huge graph inputs, recursive parsing and unbounded sorting/join operations. Set request-size/time limits, choose worst-case-resilient algorithms and monitor resource use.

## Interview and implementation quality

Explain constraints, invariants, edge cases, time/space complexity and tests. Test empty input, duplicates, negative values, large input, invalid types and boundary conditions. Prefer correctness and clarity before micro-optimisation.
