# Data Structures & Algorithms in Java — From Logic Building to Advanced DSA
> A structured, implementation-first roadmap for learning problem solving and DSA with Java. > **Goal:** understand how to think, choose the right technique, analyze complexity, implement reliably, and recognize patterns in unfamiliar problems.
---
## Table of Contents
• [1. How to Use This Guide](#1-how-to-use-this-guide)
• [2. The Problem-Solving Mindset](#2-the-problem-solving-mindset) 
• [3. Java Foundations for DSA](#3-java-foundations-for-dsa) 
• [4. Complexity Analysis](#4-complexity-analysis) 
• [5. Logic-Building Fundamentals](#5-logic-building-fundamentals) 
• [6. Mathematics for DSA](#6-mathematics-for-dsa) 
• [7. Arrays](#7-arrays) 
• [8. Strings](#8-strings) 
• [9. Searching](#9-searching) 
• [10. Sorting](#10-sorting) 
• [11. Two Pointers](#11-two-pointers) 
• [12. Sliding Window](#12-sliding-window) 
• [13. Prefix Sums and Difference Arrays](#13-prefix-sums-and-difference-arrays) 
• [14. Hashing](#14-hashing) 
• [15. Recursion](#15-recursion) 
• [16. Backtracking](#16-backtracking) 
• [17. Linked Lists](#17-linked-lists) 
• [18. Stacks](#18-stacks) 
• [19. Queues and Deques](#19-queues-and-deques) 
• [20. Monotonic Data Structures](#20-monotonic-data-structures) 
• [21. Trees and Binary Trees](#21-trees-and-binary-trees) 
• [22. Binary Search Trees](#22-binary-search-trees) 
• [23. Heaps and Priority Queues](#23-heaps-and-priority-queues) 
• [24. Tries](#24-tries) 
• [25. Greedy Algorithms](#25-greedy-algorithms) 
• [26. Graphs](#26-graphs) 
• [27. Disjoint Set Union](#27-disjoint-set-union) 
• [28. Topological Sorting](#28-topological-sorting) 
• [29. Shortest Paths and Minimum Spanning Trees](#29-shortest-paths-and-minimum-spanning-trees) 
• [30. Dynamic Programming](#30-dynamic-programming) 
• [31. Bit Manipulation](#31-bit-manipulation) 
• [32. Advanced Data Structures](#32-advanced-data-structures) 
• [33. Advanced Algorithms](#33-advanced-algorithms) 
• [34. Java Collections Quick Reference](#34-java-collections-quick-reference) 
• [35. Correctness, Testing, and Debugging](#35-correctness-testing-and-debugging) 
• [36. Interview and Contest Strategy](#36-interview-and-contest-strategy) 
• [37. A Practical Learning Roadmap](#37-a-practical-learning-roadmap) 
• [38. Practice Checklist](#38-practice-checklist) 
• [39. Recommended Practice Platforms](#39-recommended-practice-platforms) 
• [40. Final Principles](#40-final-principles)
---
## 1. How to Use This Guide
This guide is a learning map, not a list to memorize. Study each topic in this order:
1. Understand the problem a data structure or algorithm solves.
2. Learn the invariant or core idea behind it.
3. Implement it from scratch in Java at least once.
4. Learn the standard library version and its trade-offs.
5. Solve easy problems, then variations, then mixed problems.
6. Explain the time and space complexity without guessing.
7. Revisit the pattern after a few days and solve a problem without notes.
For every problem, maintain a small record: Problem statement in your own words. • Input constraints and edge cases. • Brute-force approach and its complexity. • Optimized approach and why it works. • Important invariant or proof idea. • Time and auxiliary-space complexity. • Mistakes discovered during implementation.
**Do not jump directly to advanced topics.** Strong fundamentals make advanced algorithms easier to understand.
## 2. The Problem-Solving Mindset
A problem-solving process should be repeatable.
### 2.1 Understand the input
Identify input types, sizes, ranges, and guarantees. • Determine whether values can be negative, duplicated, or missing. • Check whether the input is sorted. • Identify whether mutation is allowed. • Clarify whether the answer must be returned, printed, counted, or reconstructed.
### 2.2 Convert the statement into a model
Ask what the problem is structurally: Sequence or range problem? • Lookup or frequency problem? • Pair, triplet, or subarray problem? • Hierarchical relationship? • Network of connected entities? • Choice among many possibilities? • Optimization under constraints? • Repeated states with overlapping subproblems?
### 2.3 Build a baseline
Write the simplest correct approach first. A brute-force solution gives you: A correctness reference. • A way to understand the search space. • A baseline for measuring improvement. • A fallback when constraints are small.
### 2.4 Optimize deliberately
Look for repeated work: Repeated scans → hashing, sorting, or preprocessing. • Repeated range sums → prefix sums. • Repeated contiguous-window work → sliding window. • Repeated subproblems → memoization or tabulation. • Repeated minimum/maximum selection → heap or monotonic structure. • Repeated connectivity queries → DSU. • Repeated path exploration → graph algorithms.
### 2.5 Prove before trusting
State why the algorithm cannot miss a valid answer and cannot accept an invalid one. Use an invariant, induction, exchange argument, or graph property.
## 3. Java Foundations for DSA
### 3.1 Essential syntax
Be comfortable with: Primitive types: `int`, `long`, `double`, `char`, `boolean`. • Reference types, objects, classes, constructors, and methods. • `if`, `switch`, `for`, enhanced `for`, `while`, and `do-while`. • Arrays, multidimensional arrays, and strings. • Methods, parameter passing, return values, and scope. • `static`, `final`, access modifiers, and `this`. • Generics and interfaces. • Exceptions and basic input/output.
### 3.2 Numeric safety
Use `int` for values that safely fit within the 32-bit signed range. • Use `long` for large sums, products, counts, and distances. • Promote before multiplication: `(long) a * b`. • Watch integer division and overflow. • Avoid assuming that a large array sum fits in `int`. • Use `Math.floorDiv` when mathematical floor division is required for negative values.
### 3.3 Arrays and strings
```java
int[] values = {4, 2, 7};
int[][] matrix = new int[3][4];

String word = "algorithm";
char ch = word.charAt(0);
String part = word.substring(1, 4);
```
Arrays have fixed length. `String` is immutable. Use `StringBuilder` for repeated string construction.
### 3.4 Methods and reusable code
Prefer small methods with one responsibility:
```java
static long sum(int[] values) {
    long total = 0;
    for (int value : values) total += value;
    return total;
}
```
Separate input parsing, algorithm logic, and output formatting when the environment permits it.
### 3.5 Input and output
`Scanner` is simple but can be slow for large input. • `BufferedReader` with parsing is faster for many competitive-programming tasks. • `StringBuilder` reduces repeated output concatenation. • Follow the platform's required class name and method signature.
## 4. Complexity Analysis
Complexity describes how resource usage grows with input size.
### 4.1 Time complexity
Common growth rates, from generally better to worse:
| Complexity | Typical example |
|---|---|
| `O(1)` | Array index access |
| `O(log n)` | Binary search |
| `O(n)` | Single traversal |
| `O(n log n)` | Efficient comparison sorting |
| `O(n²)` | Two nested full traversals |
| `O(n³)` | Three nested full traversals |
| `O(2^n)` | Enumerating subsets |
| `O(n!)` | Enumerating permutations |
Big-O is an upper-bound growth description. Also understand: **Big-O:** asymptotic upper bound. • **Big-Omega:** asymptotic lower bound. • **Big-Theta:** tight asymptotic bound. • Best, average, and worst cases. • Amortized complexity across a sequence of operations.
### 4.2 Space complexity
Distinguish total space from auxiliary space. Auxiliary space is extra memory beyond the input. Examples:
A few variables: `O(1)`. • A copied array of length `n`: `O(n)`. • A recursion stack of depth `n`: `O(n)`. • An `n × n` DP table: `O(n²)`.
### 4.3 Constraint-based estimation
Use constraints to eliminate impossible approaches: Small `n` may allow `O(n²)` or even exponential search. • Large `n` usually requires near-linear or `O(n log n)` work. • Large values may require `long`. • Deep recursion may overflow Java's call stack. • Memory limits may rule out a full DP table.
Always analyze nested loops carefully. A loop inside another loop is not automatically `O(n²)` if the inner pointer only moves forward across the entire execution.
## 5. Logic-Building Fundamentals
This section develops the ability to derive an algorithm rather than recall one.
### 5.1 Trace manually
For each loop, record: Current index or pointer. • Current value. • State variables. • Condition result. • State after the iteration.
Use a small input first. Then test boundaries.
### 5.2 Dry-run tables
For a two-pointer algorithm, a trace may look like:
| Step | Left | Right | Decision |
|---|---:|---:|---|
| 1 | 0 | 4 | Evaluate pair |
| 2 | 1 | 4 | Move one pointer |
| 3 | 1 | 3 | Evaluate pair |
The exact values depend on the problem; the purpose is to make state transitions explicit.
### 5.3 Loop invariants
An invariant is a statement that remains true at a specific point in every iteration. To use one:
1. Establish it before the first iteration.
2. Show that each iteration preserves it.
3. Show that termination plus the invariant implies the answer.
Example: in binary search, if the target exists, it remains inside the active search interval.
### 5.4 Boundary reasoning
Test: Empty input. • One element. • Two elements. • All values equal. • Already sorted and reverse sorted input. • Negative values and zero. • Duplicates. • Minimum and maximum allowed values. • No valid answer. • Answer at the first or last position.
### 5.5 Pattern recognition
Do not label a problem from one keyword. Identify the structure and constraints. “Subarray” often suggests a contiguous range, but the correct technique may be prefix sums, hashing, a sliding window, or DP depending on the value conditions.
## 6. Mathematics for DSA
### 6.1 Arithmetic and number theory
Divisibility and remainders. • Prime numbers and primality testing. • Factors and divisors. • Greatest common divisor (GCD). • Least common multiple (LCM). • Euclidean algorithm. • Sieve of Eratosthenes. • Modular arithmetic. • Modular exponentiation. • Modular inverse where applicable.
### 6.2 Counting
Sum of first `n` integers. • Arithmetic and geometric progressions. • Factorials. • Permutations and combinations. • Binomial coefficients. • Pigeonhole principle. • Inclusion-exclusion principle.
### 6.3 Useful identities
`a + b` can overflow even when each operand fits in `int`. • `lcm(a, b) = (a / gcd(a, b)) * b`, with safe type handling. • For non-negative `n`, the number of subsets is `2^n`. • The number of ways to choose `r` items from `n` is `nCr`.
### 6.4 Coordinate and geometry basics
Absolute difference and Manhattan distance. • Euclidean distance. • Orientation / cross product. • Line-segment intersection concepts. • Sorting points by coordinates. • Floating-point precision and epsilon comparisons.
## 7. Arrays
An array stores a fixed-size sequence with constant-time indexed access.
### Core operations
Traversal, insertion by shifting, deletion by shifting. • Minimum, maximum, sum, and average. • Reverse and rotate. • Copy and merge. • Frequency counting. • In-place updates. • Two-dimensional traversal.
### Important problem patterns
Find second largest / smallest. • Remove duplicates from sorted arrays. • Move zeroes. • Rotate by `k`. • Merge sorted arrays. • Kadane's maximum subarray sum. • Maximum product subarray. • Majority element. • Stock buy/sell variants. • Leaders in an array. • Longest consecutive sequence. • Product of array except self. • Trapping rain water. • Subarray sum and range queries.
### Key decisions
Is the array sorted? • Must the solution be in-place? • Are duplicates meaningful? • Is the question about a subsequence or a contiguous subarray? • Can values be negative? • Is a frequency array feasible given the value range?
## 8. Strings
Strings are immutable sequences of UTF-16 code units in Java. For many interview problems, ASCII or lowercase English constraints simplify processing, but do not assume that without checking.
### Core concepts
Character access and traversal. • `equals` versus `==`. • `StringBuilder`. • Character arrays. • Frequency maps. • Substrings and subsequences. • Palindromes. • Anagrams. • Case normalization. • Unicode considerations.
### Common patterns
Reverse a string or words. • Valid palindrome. • Valid anagram. • First non-repeating character. • Longest common prefix. • Longest substring without repeating characters. • Group anagrams. • String compression. • Pattern matching. • Minimum window substring. • Longest palindromic substring. • Edit distance.
## 9. Searching
### 9.1 Linear search
Inspect each element. Time: `O(n)`, auxiliary space: `O(1)`.
### 9.2 Binary search
Requires a monotonic search condition, commonly a sorted array. Core rules:
Maintain a valid interval. • Calculate midpoint safely: `mid = left + (right - left) / 2`. • Ensure every iteration shrinks the interval. • Decide whether the interval is closed or half-open and stay consistent.
### 9.3 Binary-search variations
First occurrence and last occurrence. • Lower bound and upper bound. • First element greater than or equal to target. • Last element less than or equal to target. • Search in rotated sorted array. • Find minimum in rotated sorted array. • Search a 2D matrix. • Peak element. • Integer square root. • Binary search on answer / answer-space search.
### 9.4 Binary search on answer
Use when feasibility changes monotonically with a candidate answer. Define a `can(mid)` function, prove monotonicity, and binary-search the boundary.
## 10. Sorting
Sorting reorganizes data according to an ordering relation.
| Algorithm | Average time | Worst time | Stable? |
|---|---:|---:|---|
| Bubble sort | `O(n²)` | `O(n²)` | Yes |
| Selection sort | `O(n²)` | `O(n²)` | No |
| Insertion sort | `O(n²)` | `O(n²)` | Yes |
| Merge sort | `O(n log n)` | `O(n log n)` | Yes |
| Quicksort | `O(n log n)` | `O(n²)` | Usually no |
| Heap sort | `O(n log n)` | `O(n log n)` | No |
| Counting sort | `O(n + k)` | `O(n + k)` | Can be |
| Radix sort | Depends on digits | Depends on digits | Can be |
### Learn and implement
Bubble, selection, and insertion sort for fundamentals. • Merge sort for divide-and-conquer and stable sorting. • Quicksort for partitioning concepts. • Heap sort for heap mechanics. • Counting and radix sort for constrained integer domains.
### Java sorting
`Arrays.sort` for arrays. • `Collections.sort` or `List.sort` for lists. • `Comparator` for custom ordering. • Use `Integer.compare(a, b)` rather than `a - b` in comparators to avoid overflow.
## 11. Two Pointers
Two pointers maintain two indices that move according to a rule.
### Common forms
Opposite ends: palindrome checks, pair sum in sorted arrays. • Same direction: remove duplicates, partitioning, merging. • Fast and slow: cycle detection and linked-list middle. • Multiple arrays: merge sorted sequences.
### Recognition clues
Sorted array with pair/triplet conditions. • Need to compare both ends. • Need an in-place partition. • A slow pointer tracks the next write position. Always prove why moving one pointer cannot discard a valid solution.
## 12. Sliding Window
A sliding window maintains a contiguous region while moving through a sequence.
### Fixed-size window
Use when the window length `k` is fixed:
1. Build the first window.
2. Add the incoming element.
3. Remove the outgoing element.
4. Update the answer.
Typical problems: maximum sum of size `k`, averages, and fixed-length frequency checks.
### Variable-size window
Expand and shrink based on a condition. Typical examples: Longest substring without repeated characters. • Smallest subarray with sum at least a target (under suitable non-negative constraints). • Longest window satisfying a frequency constraint. • Minimum window substring.
**Important:** the classic sum-based variable window generally relies on non-negative values. Negative numbers can break the monotonic behavior; prefix sums and other techniques may be required.
## 13. Prefix Sums and Difference Arrays
### Prefix sums
Define `prefix[i]` as the sum of elements before index `i`. Then: `sum(left, right) = prefix[right + 1] - prefix[left]`
Use a `long[]` if cumulative sums may exceed `int`. Applications:
Repeated range-sum queries. • Subarray sum equals `k`. • Equilibrium index. • 2D matrix range sums. • Counting ranges with a target sum.
### Difference arrays
A difference array supports efficient range updates: Add `x` to every position in `[left, right]`. • Record `+x` at `left`. • Record `-x` after `right`, if within bounds. • Build the final values using a prefix sum.
## 14. Hashing
Hashing maps keys to buckets to support efficient average-case lookup.
### Java structures
`HashMap<K, V>`: key-value mapping. • `HashSet<E>`: unique values. • `LinkedHashMap`: predictable insertion order. • `TreeMap`: sorted keys, typically `O(log n)` operations.
### Common patterns
Frequency counting. • Two Sum. • Detect duplicates. • Group anagrams. • Longest consecutive sequence. • Prefix sum + frequency map. • Pair counts and complement lookup.
### Engineering considerations
Average-case operations are commonly `O(1)`, not a universal worst-case guarantee. • Correctly implement `equals` and `hashCode` for custom keys. • Do not mutate fields used by a key's hash while it is stored in a hash collection. • Choose a key representation that is simple and unambiguous.
## 15. Recursion
Recursion solves a problem by calling the same method on smaller subproblems. Every recursive solution needs:
1. A base case.
2. Progress toward the base case.
3. A recursive relation.
4. A clear return-value meaning.
### Concepts
Call stack and stack frames. • Recursion tree. • Tail recursion concept. • Multiple recursive calls. • Recurrence relations. • Memoization. • Recursion depth and stack overflow.
### Practice
Factorial and Fibonacci. • Sum of array. • Reverse string. • Binary search recursively. • Tree traversals. • Subset generation. • Merge sort. Prefer iterative approaches when recursion depth can be very large and the algorithm permits it.
## 16. Backtracking
Backtracking explores a decision tree and undoes choices when returning. Template:
```java
void search(/* state */) {
    if (/* complete solution */) {
        // Record the solution.
        return;
    }

    for (/* each candidate */) {
        if (/* candidate is valid */) {
            // Choose.
            search(/* updated state */);
            // Undo the choice.
        }
    }
}
```
### Core ideas
Choose → explore → unchoose. • State representation. • Validity constraints. • Pruning impossible branches. • Avoiding shared mutable-state bugs.
### Standard problems
Subsets and subsets with duplicates. • Permutations. • Combination Sum. • N-Queens. • Sudoku solver. • Word Search. • Palindrome partitioning. • Generate parentheses. Analyze the size of the search tree; pruning improves practical performance but may not change worst-case exponential complexity.
## 17. Linked Lists
A linked list stores nodes connected by references rather than contiguous indexing.
### Variants
Singly linked list. • Doubly linked list. • Circular linked list.
### Core operations
Traverse, search, insert, and delete. • Insert/delete at head and tail. • Reverse iteratively and recursively. • Find middle using slow/fast pointers. • Detect a cycle using Floyd's algorithm. • Find cycle entry. • Merge sorted lists. • Remove nth node from end. • Check palindrome. • Add numbers represented by lists. • Reverse nodes in groups.
### Important details
Handle `null` and one-node lists. • Preserve the next reference before rewiring links. • Use a dummy/sentinel node to simplify head changes. • Random access is `O(n)`, unlike arrays.
## 18. Stacks
A stack follows Last In, First Out (LIFO).
### Java
Use `Deque<E>` with `ArrayDeque<E>` for most stack use cases:
```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
int top = stack.peek();
int value = stack.pop();
```
### Applications
Balanced parentheses. • Expression evaluation. • Infix, postfix, and prefix conversion. • Undo operations. • DFS. • Monotonic stack problems. • Next greater/smaller element. • Largest rectangle in histogram. • Stock span. • Remove adjacent duplicates. Understand underflow and avoid calling `pop()` on an empty stack.
## 19. Queues and Deques
A queue follows First In, First Out (FIFO).
### Java
```java
Queue<Integer> queue = new ArrayDeque<>();
queue.offer(10);
int front = queue.peek();
int value = queue.poll();
```
A deque supports insertion and removal at both ends.
### Applications
BFS. • Level-order tree traversal. • Task scheduling. • Producer-consumer concepts. • Sliding-window maximum using a deque. • 0-1 BFS using a deque. Prefer `offer`, `poll`, and `peek` when empty-queue handling should be explicit.
## 20. Monotonic Data Structures
A monotonic stack or deque maintains elements in increasing or decreasing order.
### Monotonic stack
Useful for: Next greater element. • Next smaller element. • Previous greater/smaller element. • Daily temperatures. • Largest rectangle in histogram. • Sum of subarray minimums / maximums.
### Monotonic deque
Useful for: Sliding-window maximum/minimum. • Maintaining candidates in a moving range.
The key is to define what each stored index represents and why removed candidates can never become optimal again.
## 21. Trees and Binary Trees
A tree is a connected acyclic structure. A binary tree allows at most two children per node.
### Terminology
Root, parent, child, sibling. • Leaf, internal node. • Depth, height, subtree. • Ancestor and descendant. • Balanced, complete, full, and perfect trees.
### Traversals
Preorder: root, left, right. • Inorder: left, root, right. • Postorder: left, right, root. • Level order: breadth-first by level.
### Core problems
Maximum depth / minimum depth. • Diameter. • Balanced tree check. • Same tree and subtree. • Invert tree. • Path sum. • Root-to-leaf paths. • Lowest common ancestor. • Right/left side view. • Zigzag traversal. • Vertical order concepts. • Build tree from traversal arrays. • Serialize and deserialize.
### Complexity
Most traversals visit each node once: `O(n)` time. Auxiliary space depends on recursion depth or queue width.
## 22. Binary Search Trees
A BST maintains an ordering invariant: values in the left subtree are smaller and values in the right subtree are larger, subject to the chosen duplicate policy.
### Operations
Search, insert, and delete. • Find minimum and maximum. • Inorder traversal. • Predecessor and successor. • Validate BST. • Kth smallest/largest. • Lowest common ancestor. • Sorted array to balanced BST. An unbalanced BST can degrade to `O(n)` height. Balanced search trees maintain logarithmic height.
## 23. Heaps and Priority Queues
A heap is a complete binary tree commonly represented in an array. Min-heap: smallest element at the root. • Max-heap: largest element at the root. • Insert and remove root: `O(log n)`. • Peek: `O(1)`. • Build heap: `O(n)`.
### Java
```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
PriorityQueue<Integer> maxHeap =
    new PriorityQueue<>(Comparator.reverseOrder());
```
### Applications
Kth largest/smallest. • Top K frequent elements. • Merge K sorted lists. • K closest points. • Running median with two heaps. • Scheduling and event simulation. • Dijkstra's algorithm. A priority queue is not a fully sorted collection; only the head is guaranteed to be the highest-priority element.
## 24. Tries
A trie is a prefix tree used for string and prefix operations.
### Concepts
Child links per character. • End-of-word marker. • Insert, search, and prefix search. • Delete with careful pruning. • Word dictionary and wildcard search. • Prefix-based autocomplete. For an alphabet of size `A` and word length `L`, a basic operation is typically `O(L)` with fixed-size child arrays. Hash-map children save space for sparse alphabets but add lookup overhead.
## 25. Greedy Algorithms
A greedy algorithm makes a locally optimal choice at each step.
### Common applications
Activity selection / interval scheduling. • Merge intervals. • Non-overlapping intervals. • Minimum platforms / resource allocation. • Fractional knapsack. • Huffman coding. • Job sequencing variants. • Gas station. • Jump Game. • Minimum number of arrows for intervals.
### How to validate greediness
A greedy-looking rule is not proof. Use: Exchange argument. • Stays-ahead argument. • Cut property for suitable graph problems. • Structural proof tied to sorted order.
If local choices cannot be proven safe, consider DP or graph search.
## 26. Graphs
A graph consists of vertices and edges. Edges may be directed/undirected and weighted/unweighted.
### Representations
Adjacency list: efficient for sparse graphs. • Adjacency matrix: convenient for dense graphs and constant-time edge checks. • Edge list: useful for edge-centric algorithms.
### Traversal
BFS: explores by distance in an unweighted graph. • DFS: explores deeply and supports cycle detection, components, and structural analysis.
### Core concepts
Connected components. • Directed acyclic graph (DAG). • Cycle detection. • Bipartite graph. • Bridges and articulation points. • Strongly connected components. • Multi-source BFS. • Grid as a graph. • Flood fill and islands. • Path existence and reachability.
### Complexity
With adjacency lists, BFS and DFS are `O(V + E)` time and typically `O(V)` auxiliary space, excluding graph storage.
## 27. Disjoint Set Union
Disjoint Set Union (DSU), also called Union-Find, tracks connected components under merge operations.
### Operations
`find(x)`: identify the representative. • `union(a, b)`: merge two components. • Path compression. • Union by size or rank. With both optimizations, operations have near-constant amortized complexity, commonly described using the inverse Ackermann function.
### Applications
Dynamic connectivity under edge additions. • Cycle detection in undirected graphs. • Kruskal's minimum spanning tree. • Grouping equivalent elements. • Counting connected components.
## 28. Topological Sorting
Topological order exists only for a directed acyclic graph.
### Kahn's algorithm
1. Calculate indegree of every vertex.
2. Add all zero-indegree vertices to a queue.
3. Remove one, append it to the order, and reduce its neighbors' indegrees.
4. If fewer than `V` vertices are processed, the graph contains a cycle.
### DFS approach
Use three states (unvisited, visiting, visited) or a recursion-stack marker. A back edge to a visiting node indicates a cycle.
### Applications
Course prerequisites. • Build systems and task dependencies. • Dependency resolution. • Scheduling with precedence constraints. Time: `O(V + E)` with adjacency lists.
## 29. Shortest Paths and Minimum Spanning Trees
### Shortest paths
BFS: unweighted graphs. • 0-1 BFS: edge weights are only 0 or 1. • Dijkstra: non-negative edge weights. • Bellman-Ford: supports negative edges and detects reachable negative cycles. • Floyd-Warshall: all-pairs shortest paths, `O(V³)` time and `O(V²)` space. Do not use Dijkstra when negative edge weights are allowed.
### Minimum spanning tree (MST)
An MST connects all vertices in a connected, undirected, weighted graph with minimum total edge weight. Kruskal: sort edges and use DSU. • Prim: grow a tree using a priority queue.
For disconnected graphs, the equivalent result is a minimum spanning forest.
## 30. Dynamic Programming
Dynamic Programming (DP) solves problems with overlapping subproblems and optimal substructure by storing results.
### 30.1 DP workflow
1. Define the state precisely.
2. Define what the state means.
3. Write the transition.
4. Identify base cases.
5. Choose evaluation order.
6. Return the target state.
7. Optimize memory only after correctness is clear.
### 30.2 Memoization vs tabulation
Memoization: top-down recursion plus cache. • Tabulation: bottom-up iteration. • Space optimization: retain only states needed by future transitions.
### 30.3 Core DP families
**One-dimensional DP** Fibonacci. • Climbing stairs. • Min cost climbing stairs. • House Robber. • Maximum sum with non-adjacent elements.
**Grid DP** Unique paths. • Minimum path sum. • Obstacles in grid. • Triangle minimum path. • Falling path sum.
**Knapsack-style DP** 0/1 Knapsack. • Unbounded Knapsack. • Subset sum. • Partition equal subset sum. • Count subsets with target sum. • Coin change: minimum coins and number of combinations.
**String DP** Longest common subsequence. • Longest common substring. • Edit distance. • Distinct subsequences. • Longest palindromic subsequence. • Shortest common supersequence.
**Subsequence / LIS DP** Longest increasing subsequence. • Number of LIS. • Longest bitonic subsequence. • Russian Doll Envelopes.
**Interval DP** Matrix chain multiplication. • Burst Balloons. • Palindrome partitioning. • Optimal merge patterns.
**Tree DP** Tree diameter variants. • Maximum path sum. • House Robber on a tree. • Rerooting DP concepts.
**Bitmask DP** State compression for small `n`. • Assignment problems. • Traveling Salesperson Problem for small vertex counts.
**DP on DAGs** Longest path in a DAG. • Count paths in a DAG.
### 30.4 DP correctness
Write down the state meaning in one sentence. If you cannot explain exactly what `dp[i][j]` represents, do not start coding yet.
## 31. Bit Manipulation
Integers are represented using bits. Java's `int` is 32-bit and `long` is 64-bit, using two's-complement representation.
### Operators
AND: `&` • OR: `|` • XOR: `^` • NOT: `~` • Left shift: `<<` • Signed right shift: `>>` • Unsigned right shift: `>>>`
### Common techniques
Check a bit: `(n & (1 << bit)) != 0`. • Set a bit: `n | (1 << bit)`. • Clear a bit: `n & ~(1 << bit)`. • Toggle a bit: `n ^ (1 << bit)`. • Check power of two for positive `n`: `(n & (n - 1)) == 0`. • Remove lowest set bit: `n & (n - 1)`. • Isolate lowest set bit: `n & -n`. Use `1L` for long shifts. Be careful with signed values and Java's shift-distance masking.
### Applications
XOR properties. • Single number variants. • Bit masks and subset enumeration. • Counting set bits. • State compression. • Bitwise tries.
## 32. Advanced Data Structures
Learn these after arrays, trees, heaps, hashing, and basic graphs are solid.
### Fenwick Tree (Binary Indexed Tree)
Point updates and prefix sums. • Range sums using two prefix queries. • Typically `O(log n)` update/query. • Coordinate compression for large value domains.
### Segment Tree
Range sum/min/max queries. • Point updates. • Lazy propagation for range updates. • Iterative and recursive implementations. • Merge logic defined by the node aggregate.
### Sparse Table
Static range queries, often idempotent operations such as min/max/GCD. • Preprocessing `O(n log n)`. • Query `O(1)` for suitable operations. • No efficient arbitrary point updates.
### Ordered structures
Balanced BST concepts. • Order statistics. • Coordinate compression. • Sweep-line event ordering.
### Other structures
LRU cache using hash map + doubly linked list. • LFU cache concepts. • Skip list concepts. • B-tree / B+ tree concepts for storage systems. • Bloom filter: probabilistic membership with false positives. • Rope / interval structures for specialized sequence workloads.
## 33. Advanced Algorithms
### Divide and conquer
Merge sort. • Quick sort. • Binary search. • Closest pair of points. • Divide-and-conquer recurrence analysis.
### String algorithms
KMP prefix-function / failure function. • Z algorithm. • Rabin-Karp rolling hash. • Manacher's algorithm. • Aho-Corasick automaton. • Suffix array and LCP concepts.
### Graph algorithms
Tarjan's strongly connected components. • Kosaraju's strongly connected components. • Bridges and articulation points. • Eulerian path and circuit. • Hierholzer's algorithm. • Network flow: Ford-Fulkerson and Edmonds-Karp. • Dinic's algorithm. • Bipartite matching. • 2-SAT concepts.
### Optimization and specialized topics
Meet in the middle. • Square-root decomposition. • Mo's algorithm. • Offline query processing. • Sweep line. • Convex hull. • Line sweep and computational geometry. • Digit DP. • Matrix exponentiation. • Game theory: Nim and Grundy numbers. • Randomized algorithms and hashing. These topics are specialized. Learn them when problem constraints or a target domain justify them.
## 34. Java Collections Quick Reference
| Need | Java type | Typical operation |
|---|---|---|
| Dynamic array | `ArrayList<E>` | `add`, `get`, `remove` |
| Unique values | `HashSet<E>` | `add`, `contains` |
| Key-value lookup | `HashMap<K,V>` | `put`, `get`, `getOrDefault` |
| Sorted keys | `TreeMap<K,V>` | `firstKey`, `ceilingKey` |
| Sorted unique values | `TreeSet<E>` | `first`, `higher`, `lower` |
| FIFO queue | `ArrayDeque<E>` | `offer`, `poll` |
| Stack | `ArrayDeque<E>` | `push`, `pop`, `peek` |
| Priority queue | `PriorityQueue<E>` | `offer`, `poll`, `peek` |
| Dynamic text | `StringBuilder` | `append`, `reverse` |
### Useful APIs
`Arrays.sort(array)` • `Arrays.binarySearch(array, key)` • `Arrays.fill(array, value)` • `Arrays.copyOf(array, newLength)` • `Collections.reverse(list)` • `Collections.sort(list)` • `Collections.frequency(collection, value)` • `Map.getOrDefault(key, defaultValue)` • `Map.merge(key, value, remappingFunction)` Check each method's complexity and semantics in the Java documentation. A method name alone does not tell you whether it copies, mutates, sorts, or returns a view.
## 35. Correctness, Testing, and Debugging
### 35.1 Test systematically
For every implementation, test: Normal case. • Smallest valid input. • Empty input if permitted. • Duplicates. • Negative values. • Large values and overflow boundaries. • Already optimal / reverse order. • No-solution case. • Multiple valid answers.
### 35.2 Differential testing
For small random inputs:
1. Implement a simple brute-force reference.
2. Generate random test cases.
3. Run both implementations.
4. Compare outputs.
5. Print the failing input when results differ.
This is especially effective for arrays, strings, sorting, and DP.
### 35.3 Debug with evidence
Reproduce the failing case. • Inspect the first incorrect state transition. • Check loop boundaries and update order. • Verify integer types. • Check null handling. • Check whether a collection is modified during iteration. • Reduce the failing input to a minimal counterexample.
### 35.4 Common Java pitfalls
Comparing strings with `==` instead of `equals`. • Integer overflow in sums, products, and comparators. • Incorrect array bounds. • Modifying a collection while iterating over it. • Assuming `PriorityQueue` is fully sorted. • Using mutable objects as hash keys. • Forgetting to reset state between test cases. • Deep recursion causing `StackOverflowError`. • Confusing `poll()` returning `null` with a valid stored value. • Using `int` for large graph distances or DP totals.
## 36. Interview and Contest Strategy
### Before coding
Restate the problem. • Ask about constraints and edge cases. • Give a baseline approach. • Explain the optimization. • State complexity. • Confirm assumptions.
### While coding
Use descriptive variable names. • Keep methods focused. • Avoid clever but opaque expressions. • Handle boundaries explicitly. • Explain important invariants. • Compile mentally for syntax and type issues.
### After coding
Dry-run a representative case. • Test edge cases. • State time and space complexity. • Discuss trade-offs and alternatives.
### During timed contests
Read all problems first. • Secure straightforward points. • Avoid spending too long on one dead end. • Track constraints before selecting an algorithm. • Use a known template only when you understand its assumptions. • Reserve time for testing and submission checks.
## 37. A Practical Learning Roadmap
A reasonable sequence is more valuable than trying to learn everything simultaneously. Adjust the pace to your available study time.
| Phase | Focus | Exit criteria |
|---|---|---|
| 1 | Java basics, loops, methods, arrays | Implement basic operations without help |
| 2 | Complexity, math, strings | Explain complexity and handle edge cases |
| 3 | Sorting, binary search, hashing | Recognize lookup and ordering patterns |
| 4 | Two pointers, sliding window, prefix sums | Solve common contiguous-range problems |
| 5 | Recursion and backtracking | Draw and control a recursion tree |
| 6 | Linked lists, stacks, queues | Implement pointer and state-based operations |
| 7 | Trees, BSTs, heaps, tries | Traverse and query hierarchical structures |
| 8 | Greedy and graphs | Select and justify traversal/optimization methods |
| 9 | Dynamic programming | Define states, transitions, and base cases |
| 10 | Advanced structures and algorithms | Choose specialized tools from constraints |
### Suggested weekly rhythm
5 days: learn one concept and solve focused problems. • 1 day: mixed practice without topic labels. • 1 day: review mistakes and re-solve previously failed problems. A productive session is often: 15 minutes concept review, 45–60 minutes problem solving, and 10 minutes documenting the lesson. Increase or decrease the duration to fit your schedule.
## 38. Practice Checklist
Track mastery by whether you can solve and explain problems independently.
### Foundations
[ ] Loops, conditions, methods, arrays • [ ] Time and space complexity • [ ] Number theory basics • [ ] String manipulation
### Core patterns
[ ] Sorting and binary search • [ ] Hashing and frequency maps • [ ] Two pointers • [ ] Sliding window • [ ] Prefix sums and difference arrays
### Linear data structures
[ ] Recursion and backtracking • [ ] Linked lists • [ ] Stacks and queues • [ ] Monotonic stack and deque
### Non-linear data structures
[ ] Binary trees and BSTs • [ ] Heaps and priority queues • [ ] Tries • [ ] Graph representation and traversal • [ ] DSU and topological sorting
### Algorithms
[ ] Greedy • [ ] Shortest paths and MST • [ ] Dynamic programming • [ ] Bit manipulation • [ ] Segment tree / Fenwick tree • [ ] Advanced string and graph algorithms For each checkbox, aim to: explain the concept, implement the core operation, solve multiple problems, and identify when the technique does **not** apply.
## 39. Recommended Practice Platforms
[LeetCode](https://leetcode.com/) — interview-style problems and topic-based practice. • [GeeksforGeeks](https://www.geeksforgeeks.org/) — explanations, implementations, and structured topic coverage. • [HackerRank](https://www.hackerrank.com/domains/algorithms) — guided foundations and language practice. • [Codeforces](https://codeforces.com/) — competitive programming and problem-solving depth. • [AtCoder](https://atcoder.jp/) — well-structured contests and algorithmic practice. • [CSES Problem Set](https://cses.fi/problemset/) — a strong curated progression across core algorithms. • [USACO Guide](https://usaco.guide/) — detailed topic explanations and practice roadmaps. Use one primary platform consistently. Switching platforms is not a substitute for solving and reviewing problems.
## 40. Final Principles
1. Learn the reasoning behind a pattern, not just its code template.
2. Start with a correct brute-force solution, then optimize.
3. Let constraints guide algorithm selection.
4. Prove the invariant or transition before trusting the implementation.
5. Treat edge cases and numeric limits as part of the problem.
6. Re-solve failed problems after a delay; reading an editorial is not mastery.
7. Mix topics once individual patterns are understood.
8. Write clean Java and understand the collections you use.
9. Measure progress by independent problem solving, not by the number of videos watched.
10. Build consistency. DSA skill compounds through deliberate practice.
---
**A useful definition of mastery:** given an unfamiliar problem, you can model it, identify viable approaches, justify the selected algorithm, implement it in Java, analyze its complexity, and validate it with meaningful tests.
