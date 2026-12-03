# Java DSA Theory Preparation Handbook
**Java placement preparation | 100 concept notes | 60 practice exercises | Java-focused**

Use this handbook to build strong Java DSA fundamentals and practise applying them to placement-style questions. The exercises are for learning and revision; they are not a prediction or disclosure of any particular test paper.

## How to use this handbook

- Study the 100 concept notes in sequence or by topic.
- Practise each question without checking the answer first.
- Explain the reason behind each answer, not just the option letter.
- For algorithms, learn the conditions under which they work and their time/space costs.
- Use the descriptive model answers as examples of clear technical writing.

The question styles include single-choice, multiple-select, short response and long-form explanation. Similar concepts are tested in different ways so students practise understanding rather than memorising wording.

## How students should study

1. Learn the definition and purpose of each topic.
2. Memorize the key operation complexities, but understand why they apply.
3. Practise explaining differences (Stack vs Queue, Array vs Linked List, BFS vs DFS).
4. For algorithms, learn the input conditions, main steps, use cases and complexity.
5. Attempt the 60 practice questions before checking the answer key.
6. For longer answers, write in this order: definition → working/steps → example → complexity → use case.

---
# Part A — 100 Important DSA Theory Topics

### Topic 1: What is a Data Structure?

A data structure is a way to organize, store and manage data so operations such as access, insertion, deletion and searching can be performed efficiently.

**Remember:** Examples: arrays, linked lists, stacks, queues, trees, graphs and hash tables.

### Topic 2: Abstract Data Type (ADT)

An ADT defines what operations are available and what they mean, without prescribing the internal implementation.

**Remember:** A Stack ADT supports push, pop and peek; it can be implemented using an array or linked list.

### Topic 3: Linear Data Structures

Elements are arranged in a sequence. Except for ends, each element generally has a predecessor and successor.

**Remember:** Array, linked list, stack and queue are common linear structures.

### Topic 4: Non-Linear Data Structures

Elements form hierarchical or network relationships rather than one simple sequence.

**Remember:** Trees represent hierarchy; graphs represent general relationships.

### Topic 5: Static vs Dynamic Structures

Static structures have a fixed size after creation; dynamic structures can grow or shrink during execution.

**Remember:** Java arrays have fixed length; ArrayList and linked lists can change size.

### Topic 6: Algorithm

An algorithm is a finite, ordered set of unambiguous steps that solves a problem.

**Remember:** A search algorithm receives data and a target, then reports its position or absence.

### Topic 7: Time Complexity

Time complexity describes how an algorithm's running work grows with input size n, usually expressed using asymptotic notation.

**Remember:** Linear search is O(n); binary search is O(log n) on sorted data.

### Topic 8: Space Complexity

Space complexity describes memory usage as input size grows. Auxiliary space excludes the input storage itself in many interview conventions.

**Remember:** Iterative binary search uses O(1) auxiliary space; recursive binary search uses O(log n) call-stack space.

### Topic 9: Big O Notation

Big O gives an asymptotic upper bound, commonly used to describe worst-case growth.

**Remember:** O(n²) grows faster than O(n log n) for sufficiently large n.

### Topic 10: Constant Time O(1)

The number of basic operations stays bounded independently of n.

**Remember:** Reading arr[i] in an array is O(1).

### Topic 11: Logarithmic Time O(log n)

The problem size is reduced by a constant factor at each step.

**Remember:** Binary search halves the remaining search interval each iteration.

### Topic 12: Linear Time O(n)

Work grows proportionally to the number of input elements.

**Remember:** Finding the maximum in an unsorted array requires one pass.

### Topic 13: Linearithmic Time O(n log n)

Commonly occurs when there are log n levels and O(n) work per level.

**Remember:** Merge Sort and average-case Heap Sort run in O(n log n).

### Topic 14: Quadratic Time O(n²)

Work often involves comparing pairs or using two nested loops over n elements.

**Remember:** Bubble Sort and Selection Sort have O(n²) time in typical/worst cases.

### Topic 15: Recursion

A method solves a problem by calling itself on a smaller input. Each call has its own local state on the call stack.

**Remember:** A recursive factorial method calls factorial(n-1) until n reaches the base case.

### Topic 16: Base Case and Recursive Case

The base case stops recursion. The recursive case makes progress toward that stopping condition.

**Remember:** For factorial: n==0 is the base case; n*factorial(n-1) is the recursive case.

### Topic 17: Call Stack

The call stack stores active method-call frames, including local variables and return locations.

**Remember:** Nested and recursive Java method calls use the call stack.

### Topic 18: Array

An array stores a fixed-length sequence of same-typed elements in indexed positions.

**Remember:** Java array indexes start at 0; valid indexes are 0 through length-1.

### Topic 19: Array Access and Traversal

Array access by index is O(1); traversing all elements is O(n).

**Remember:** Use a for loop from 0 to arr.length-1 to visit every element.

### Topic 20: Array Insertion and Deletion

At an arbitrary position, elements may need shifting, making insertion or deletion O(n).

**Remember:** Appending into a preallocated free slot can be O(1), but resizing or shifting changes the cost.

### Topic 21: ArrayList

ArrayList is a resizable-array implementation of Java's List interface.

**Remember:** get(index) is O(1); append is amortized O(1); insertion/removal near the beginning is O(n).

### Topic 22: Array vs ArrayList

An array has fixed length and can store primitives directly. ArrayList resizes dynamically and stores object references.

**Remember:** Use int[] for fixed-size primitive data; use ArrayList<Integer> for a resizable collection of integers.

### Topic 23: Linked List

A linked list consists of nodes containing data and references to other nodes; nodes need not be contiguous in memory.

**Remember:** A singly linked node stores data and next; a doubly linked node stores prev and next.

### Topic 24: Singly Linked List

Each node points to the next node; traversal normally proceeds only forward.

**Remember:** With a head reference, insertion at the beginning is O(1).

### Topic 25: Doubly Linked List

Each node points to both its previous and next nodes, allowing traversal in both directions.

**Remember:** Deletion can be O(1) when the target node reference is already known and links are updated.

### Topic 26: Array vs Linked List

Arrays offer O(1) indexed access and good cache locality. Linked lists support efficient relinking when the insertion/deletion position is already known.

**Remember:** Finding the kth linked-list node is O(n), not O(1).

### Topic 27: Stack ADT

A stack follows LIFO: Last In, First Out. The most recently inserted item is removed first.

**Remember:** Push inserts; pop removes and returns the top; peek reads the top without removing it.

### Topic 28: Stack Operations and Complexity

Push, pop and peek are O(1) in a standard array- or linked-list-based stack, excluding occasional resizing costs.

**Remember:** Check isEmpty before pop when underflow is possible.

### Topic 29: Stack Applications

Stacks are used for function calls, undo operations, expression evaluation, bracket matching and depth-first search.

**Remember:** Balanced-bracket checking pushes opening brackets and matches them when closing brackets arrive.

### Topic 30: Java Stack Choices

Java has the legacy Stack class, but Deque implementations such as ArrayDeque are generally preferred for stack operations.

**Remember:** Use Deque<Integer> stack = new ArrayDeque<>(); then push, pop and peek.

### Topic 31: Queue ADT

A queue follows FIFO: First In, First Out. The earliest inserted item is removed first.

**Remember:** Offer/enqueue inserts at the rear; poll/dequeue removes from the front.

### Topic 32: Queue Operations and Complexity

A well-implemented queue supports insertion and removal in O(1).

**Remember:** A circular array or linked list avoids shifting every element after each removal.

### Topic 33: Queue Applications

Queues are used in CPU scheduling, printer queues, buffering, request handling and breadth-first search.

**Remember:** BFS processes vertices in the order they are discovered.

### Topic 34: Priority Queue

A priority queue removes the element with the highest or lowest priority rather than necessarily the earliest inserted element.

**Remember:** Java PriorityQueue is a min-heap by default; the smallest element is at peek().

### Topic 35: Heap

A binary heap is a complete binary tree that satisfies a heap-order property.

**Remember:** In a min-heap each parent is <= its children; in a max-heap each parent is >= its children.

### Topic 36: Heap Operations

Peek is O(1); insertion and removal of the root are O(log n); building a heap from n elements can be O(n).

**Remember:** Insertion bubbles upward; removal replaces the root with the last item and heapifies downward.

### Topic 37: Hashing

Hashing maps a key to a hash value used to locate a bucket in a hash table.

**Remember:** A good hash function spreads keys across buckets to reduce collisions.

### Topic 38: Hash Function and hashCode

In Java, hashCode() supplies an integer hash code; the collection uses it to help choose a bucket.

**Remember:** Equal objects must have equal hash codes; unequal objects may still share a hash code.

### Topic 39: Hash Collision

A collision occurs when different keys map to the same bucket or hash value.

**Remember:** A collision does not mean keys are equal; equality must still be checked.

### Topic 40: Collision Resolution

Common methods include separate chaining and open addressing, such as linear or quadratic probing.

**Remember:** Java HashMap uses bucket-based collision handling, not simple linear probing.

### Topic 41: HashMap

HashMap stores key-value pairs and provides expected O(1) get and put under good hash distribution.

**Remember:** It permits one null key and null values, does not guarantee iteration order, and keys are unique.

### Topic 42: HashSet

HashSet stores unique elements and is backed by a hash table.

**Remember:** Adding an existing element does not create a duplicate; iteration order is not guaranteed.

### Topic 43: LinkedHashMap and LinkedHashSet

These hash-based collections preserve insertion order during iteration.

**Remember:** Use them when average fast lookup and predictable insertion order are both useful.

### Topic 44: TreeMap and TreeSet

TreeMap stores sorted key-value pairs; TreeSet stores sorted unique elements. They are based on balanced search trees.

**Remember:** Basic search, insertion and deletion are O(log n).

### Topic 45: equals() and hashCode() Contract

If a.equals(b) is true, a.hashCode() must equal b.hashCode(). Consistent implementations are essential for hash collections.

**Remember:** Overriding equals without a compatible hashCode can make HashMap and HashSet behave unexpectedly.

### Topic 46: Searching

Searching determines whether a target exists and may return its position.

**Remember:** Linear search works on unsorted data; binary search requires sorted data.

### Topic 47: Linear Search

Check each element until the target is found or the sequence ends.

**Remember:** Best case O(1); worst case O(n); works without sorting.

### Topic 48: Binary Search

Compare the target with the middle element and discard half of the remaining sorted search range.

**Remember:** Time O(log n); iterative auxiliary space O(1).

### Topic 49: Binary Search Preconditions

The searched range must be sorted according to the same ordering used by the comparisons.

**Remember:** Applying ordinary binary search to unsorted data can produce incorrect results.

### Topic 50: Sorting

Sorting arranges elements according to an ordering, such as ascending or descending.

**Remember:** Sorting can simplify searching, grouping and duplicate detection.

### Topic 51: Bubble Sort

Repeatedly compare adjacent elements and swap them when they are out of order.

**Remember:** Worst-case O(n²); stable; in-place; optimized version can stop if a pass makes no swaps.

### Topic 52: Selection Sort

Repeatedly select the smallest remaining element and place it at the next sorted position.

**Remember:** O(n²) comparisons; typically in-place and not stable in its standard form.

### Topic 53: Insertion Sort

Build a sorted prefix by inserting each next element into its correct position.

**Remember:** Best O(n) on already sorted input; worst O(n²); stable and in-place.

### Topic 54: Merge Sort

Divide the array into halves, sort each half, then merge the sorted halves.

**Remember:** O(n log n) time in all cases; typically O(n) extra array space; stable.

### Topic 55: Quick Sort

Choose a pivot, partition values around it, then recursively sort the partitions.

**Remember:** Average O(n log n), worst O(n²); typically in-place apart from recursion stack; standard partition variants may not be stable.

### Topic 56: Heap Sort

Build a heap, then repeatedly move the root to the end and restore the heap.

**Remember:** O(n log n) worst-case time; O(1) auxiliary array space in standard in-place implementation; not stable.

### Topic 57: Stable Sorting

A stable sort preserves the relative order of records with equal keys.

**Remember:** Merge Sort and Insertion Sort are stable in their standard forms; standard Quick Sort and Heap Sort are not.

### Topic 58: In-Place Sorting

An in-place algorithm uses only a small or constant amount of extra storage, depending on the definition used.

**Remember:** Heap Sort is in-place; Merge Sort on arrays generally needs O(n) auxiliary storage.

### Topic 59: Divide and Conquer

Break a problem into smaller subproblems, solve them, and combine their results.

**Remember:** Merge Sort and Quick Sort are classic examples.

### Topic 60: Greedy Algorithms

Make a locally best choice at each step, aiming for a globally optimal solution.

**Remember:** Kruskal, Prim and Dijkstra with non-negative edges are greedy algorithms.

### Topic 61: Dynamic Programming

DP stores solutions to overlapping subproblems and uses them to solve a larger problem.

**Remember:** Common examples: Fibonacci, 0/1 Knapsack and Longest Common Subsequence.

### Topic 62: Overlapping Subproblems

A problem has overlapping subproblems when the same smaller cases are solved repeatedly.

**Remember:** Naive recursive Fibonacci recalculates many F(k) values.

### Topic 63: Optimal Substructure

A problem has optimal substructure when an optimal solution can be built from optimal solutions to smaller subproblems.

**Remember:** This property helps justify many DP and greedy formulations.

### Topic 64: Memoization

Memoization is top-down DP: solve recursively and cache results to avoid recomputing them.

**Remember:** A map or array can store the computed result for each state.

### Topic 65: Tabulation

Tabulation is bottom-up DP: compute smaller states first and build toward the desired state.

**Remember:** For Fibonacci, initialize F(0), F(1), then compute each later value in order.

### Topic 66: 0/1 Knapsack

Each item can be selected at most once; maximize value without exceeding capacity.

**Remember:** A standard DP solution uses O(nW) time and O(nW) space, where W is capacity.

### Topic 67: Longest Common Subsequence

LCS finds the longest sequence appearing in both strings in the same relative order, not necessarily contiguously.

**Remember:** The standard DP solution takes O(mn) time and O(mn) space for lengths m and n.

### Topic 68: Fibonacci with DP

F(n)=F(n-1)+F(n-2), with base values F(0)=0 and F(1)=1.

**Remember:** Memoization or tabulation reduces exponential naive recursion to O(n) time.

### Topic 69: Graph

A graph consists of vertices (nodes) and edges connecting them.

**Remember:** Graphs model roads, networks, dependencies and social connections.

### Topic 70: Directed and Undirected Graphs

Directed edges have a direction; undirected edges represent a two-way relationship.

**Remember:** A prerequisite relation is often directed; a two-way road can be modeled as undirected.

### Topic 71: Adjacency Matrix

A V-by-V matrix records whether or what weight an edge exists between each pair of vertices.

**Remember:** Space O(V²); edge lookup O(1); useful for dense graphs.

### Topic 72: Adjacency List

Each vertex stores a list of its neighbors.

**Remember:** Space O(V+E); efficient for sparse graphs and common traversal implementations.

### Topic 73: BFS

Breadth-First Search explores vertices level by level using a queue.

**Remember:** With an adjacency list it runs in O(V+E); finds shortest paths in unweighted graphs.

### Topic 74: DFS

Depth-First Search explores as far as possible before backtracking, using recursion or an explicit stack.

**Remember:** With an adjacency list it runs in O(V+E); useful for components and cycle-related analysis.

### Topic 75: Cycle Detection

A cycle is a path that returns to a previously visited vertex under the graph's edge rules.

**Remember:** DFS can detect cycles; directed and undirected graphs require slightly different visited/parent handling.

### Topic 76: Shortest Path

A shortest-path algorithm finds a minimum-cost route from one vertex to another or from a source to all reachable vertices.

**Remember:** Algorithm choice depends on edge weights and whether negative weights are allowed.

### Topic 77: Dijkstra's Algorithm

Dijkstra finds shortest paths from a source when all edge weights are non-negative.

**Remember:** A priority queue implementation commonly runs in O((V+E) log V) with adjacency lists.

### Topic 78: Bellman-Ford Algorithm

Bellman-Ford relaxes all edges repeatedly and can handle negative edge weights.

**Remember:** It detects a negative-weight cycle reachable from the source; time O(VE).

### Topic 79: Floyd-Warshall Algorithm

Floyd-Warshall computes shortest paths between all pairs of vertices using DP.

**Remember:** Time O(V³), space O(V²); can handle negative edges but not meaningful shortest paths with negative cycles.

### Topic 80: Minimum Spanning Tree

An MST of a connected, weighted, undirected graph connects all vertices with minimum total edge weight and no cycles.

**Remember:** Kruskal and Prim are common MST algorithms.

### Topic 81: Kruskal's Algorithm

Sort edges by weight and add an edge if it joins two different components.

**Remember:** Disjoint Set Union (Union-Find) efficiently checks and merges components; sorting dominates at O(E log E).

### Topic 82: Prim's Algorithm

Grow an MST from a starting vertex by repeatedly adding the cheapest edge crossing from the tree to an unvisited vertex.

**Remember:** A priority queue supports an efficient implementation.

### Topic 83: Tree

A tree is a connected acyclic undirected graph; in a rooted tree, nodes have parent-child relationships.

**Remember:** A tree with n nodes has n-1 edges.

### Topic 84: Binary Tree

A binary tree is a tree in which each node has at most two children, usually called left and right.

**Remember:** A binary tree is not necessarily sorted or balanced.

### Topic 85: Binary Search Tree

A BST orders keys so left-subtree keys are smaller and right-subtree keys are greater, under the distinct-key convention.

**Remember:** Search, insertion and deletion are O(h), where h is tree height.

### Topic 86: BST Traversals

Preorder visits root-left-right; inorder visits left-root-right; postorder visits left-right-root.

**Remember:** Inorder traversal of a BST with distinct keys returns keys in sorted order.

### Topic 87: Level Order Traversal

Level order visits nodes breadth-first, one level at a time.

**Remember:** A queue is commonly used; time O(n) for n nodes.

### Topic 88: BST Deletion

Deletion handles a leaf, a node with one child, or a node with two children.

**Remember:** For two children, replace with inorder successor or predecessor, then remove that replacement node.

### Topic 89: Balanced Trees

Balanced search trees keep height proportional to log n, preventing a chain-like worst case.

**Remember:** AVL and Red-Black trees maintain balance through rotations and coloring/balance rules.

### Topic 90: AVL Tree

An AVL tree is a self-balancing BST where each node's left and right subtree heights differ by at most one.

**Remember:** Rotations restore balance after insertion or deletion; operations are O(log n).

### Topic 91: Red-Black Tree

A Red-Black tree is a self-balancing BST governed by coloring properties.

**Remember:** It guarantees O(log n) height; Java TreeMap and TreeSet use a Red-Black tree implementation.

### Topic 92: Two Pointers

Two indexes move through an array or string to reduce repeated work.

**Remember:** Examples: reverse an array, check a palindrome, or find a pair in a sorted array.

### Topic 93: Sliding Window

Maintain a contiguous range and move its boundaries while updating useful state.

**Remember:** Useful for longest substring, fixed-size maximum sum and subarray constraints.

### Topic 94: Prefix Sum

prefix[i] stores the sum of elements before or through a position, depending on convention.

**Remember:** Range sums can be answered in O(1) after O(n) preprocessing.

### Topic 95: Fast and Slow Pointers

Two pointers move at different speeds through a sequence or linked list.

**Remember:** Floyd's method detects a linked-list cycle in O(n) time and O(1) extra space.

### Topic 96: Kadane's Algorithm

Maintains the best subarray ending at the current position and the best overall sum.

**Remember:** Maximum subarray sum is found in O(n) time and O(1) auxiliary space.

### Topic 97: Frequency Counting

Count occurrences of values or characters using an array or map.

**Remember:** Useful for duplicates, anagrams and first non-repeating character problems.

### Topic 98: Java Collections Framework

A set of interfaces and classes for storing and processing groups of objects.

**Remember:** Important interfaces include List, Set, Queue, Deque and Map.

### Topic 99: List, Set and Map

List is ordered and allows duplicates; Set stores unique elements; Map stores key-value pairs with unique keys.

**Remember:** ArrayList implements List; HashSet implements Set; HashMap implements Map.

### Topic 100: Comparable and Comparator

Comparable defines a class's natural ordering through compareTo; Comparator defines an external/custom ordering through compare.

**Remember:** Use Comparator.comparing(...) to sort objects by a selected field.


---
# Part B — 60 Practice Questions

These exercises use placement-style formats and test the concepts taught above. They are intentionally phrased as independent practice prompts; students should focus on the underlying reasoning rather than memorising sentences.

## Section 1 — 30 Single-Answer MCQs

### MCQ 1. A program reads the element at index 12 of an existing Java ArrayList. Which growth rate best describes this indexed read?
A. O(n)
B. O(1)
C. O(log n)
D. O(n²)

**Answer:** B  
**Why:** ArrayList is backed by a resizable array, so an indexed read uses direct index access. This is constant time; finding an element by value is a different operation.

### MCQ 2. A browser's Back feature removes the most recently visited page from its history. Which ADT best models this behaviour?
A. Queue
B. Stack
C. Graph
D. Priority queue

**Answer:** B  
**Why:** Back history follows last-in, first-out order. A stack's pop operation removes the most recently added item.

### MCQ 3. An unsorted list contains n values. In the worst case, how many elements may a sequential search inspect?
A. At most 1
B. About log₂ n
C. All n
D. Exactly n/2

**Answer:** C  
**Why:** If the target is last or absent, every item must be checked. Therefore worst-case time is O(n).

### MCQ 4. A customer-service system serves requests in arrival order. Which structure naturally represents the waiting line?
A. Stack
B. Queue
C. Heap
D. Binary search tree

**Answer:** B  
**Why:** A queue follows FIFO: the first request added is the first request removed.

### MCQ 5. A sorted array has 1,024 elements. Approximately how many halvings are needed for binary search to reduce the search range to one element?
A. 10
B. 32
C. 512
D. 1,024

**Answer:** A  
**Why:** Since 1,024 = 2¹⁰, ten halvings reduce the range to one. Binary search is logarithmic.

### MCQ 6. Which Java collection is suitable when a program must prevent duplicate membership values?
A. ArrayList
B. HashSet
C. LinkedList
D. PriorityQueue

**Answer:** B  
**Why:** Set implementations enforce uniqueness according to their equality rules. HashSet is a common hash-based choice.

### MCQ 7. What is the last valid index of a Java array containing 18 elements?
A. 18
B. 17
C. 16
D. 19

**Answer:** B  
**Why:** Java arrays start at index 0, so the final index is length - 1, or 17.

### MCQ 8. Which algorithm is quadratic in the worst case because it repeatedly compares neighbouring items and swaps them?
A. Merge Sort
B. Heap Sort
C. Bubble Sort
D. Counting Sort

**Answer:** C  
**Why:** Bubble Sort makes repeated passes over adjacent pairs. Its average and worst-case time are O(n²).

### MCQ 9. When a Java method calls itself repeatedly, where are its active call frames normally maintained?
A. Heap only
B. Call stack
C. Hash table
D. Queue

**Answer:** B  
**Why:** Each method invocation has a stack frame containing call state, local variables and return information.

### MCQ 10. A hash table places many distinct keys into the same bucket. What can happen to lookup time in the worst case?
A. It must remain O(1)
B. It can become O(n)
C. It becomes O(log log n)
D. It becomes O(n²) in every implementation

**Answer:** B  
**Why:** Severe collisions can force a search through many entries in one bucket. The general worst-case discussion is linear, although Java HashMap may treeify certain buckets.

### MCQ 11. A BST stores distinct integer keys. Which traversal visits them in non-decreasing sorted order?
A. Preorder
B. Inorder
C. Postorder
D. Reverse level order

**Answer:** B  
**Why:** Inorder traversal visits left subtree, current node, then right subtree. The BST ordering property makes the result sorted.

### MCQ 12. A map of city connections has equal cost for every road. Which traversal finds the route with the fewest edges from a start city?
A. DFS
B. BFS
C. Heap Sort
D. Kruskal

**Answer:** B  
**Why:** BFS explores vertices by increasing number of edges from the source, so it finds shortest paths in an unweighted graph.

### MCQ 13. A well-balanced partition is usually achieved by Quick Sort. What is its expected time growth?
A. O(n²)
B. O(log n)
C. O(n log n)
D. O(1)

**Answer:** C  
**Why:** With reasonably balanced partitions, there are O(log n) levels and O(n) partition work per level.

### MCQ 14. Which sorting method has a guaranteed O(n log n) worst-case running time and commonly uses an auxiliary array?
A. Bubble Sort
B. Merge Sort
C. Insertion Sort
D. Selection Sort

**Answer:** B  
**Why:** Merge Sort divides the input and merges sorted halves. It guarantees O(n log n) time and usually uses O(n) extra array space.

### MCQ 15. A social-network graph traversal should visit all immediate friends before friends-of-friends. Which algorithm fits?
A. DFS
B. BFS
C. Quick Sort
D. Binary Search

**Answer:** B  
**Why:** BFS processes vertices in layers, using a queue to visit immediate neighbours before the next layer.

### MCQ 16. A perfect binary tree has its root at level 0. What is the maximum number of nodes at level 4?
A. 4
B. 8
C. 16
D. 32

**Answer:** C  
**Why:** The maximum number of nodes at level L is 2^L. At level 4 this is 16.

### MCQ 17. Which operation reads the top stack item without removing it?
A. push
B. pop
C. peek
D. poll

**Answer:** C  
**Why:** peek returns the top element while leaving the stack unchanged.

### MCQ 18. An algorithm splits a list into halves, solves each half and merges the results. Which design strategy is this?
A. Greedy
B. Divide and conquer
C. Backtracking
D. Hashing

**Answer:** B  
**Why:** Divide and conquer breaks a problem into smaller subproblems, solves them, then combines their results. Merge Sort is a classic example.

### MCQ 19. A new node is linked before the current head of a singly linked list. Assuming the head reference is available, what is the time complexity?
A. O(n)
B. O(log n)
C. O(1)
D. O(n log n)

**Answer:** C  
**Why:** Only a small fixed number of reference updates are needed: set newNode.next to head, then update head.

### MCQ 20. A hospital triage system should remove the patient with the highest priority rather than the earliest arrival. Which structure is appropriate?
A. Ordinary FIFO queue
B. Priority queue
C. Stack
D. Unsorted array with no selection

**Answer:** B  
**Why:** A priority queue removes elements according to priority. A heap is a common efficient implementation.

### MCQ 21. A BST is height-balanced and contains n keys. What is the typical search complexity?
A. O(n²)
B. O(log n)
C. O(1)
D. O(n log n)

**Answer:** B  
**Why:** A balanced BST has height proportional to log n, and search follows one root-to-leaf path.

### MCQ 22. Which Java type is designed to order elements by priority and exposes methods such as offer, poll and peek?
A. HashSet
B. PriorityQueue
C. ArrayList
D. TreeMap

**Answer:** B  
**Why:** PriorityQueue is Java's heap-based queue implementation. Its default ordering places the smallest element at the head.

### MCQ 23. A road network needs a minimum-cost set of edges connecting every location without cycles. Which algorithm is suitable?
A. Kruskal
B. Binary Search
C. Bellman-Ford
D. Boyer-Moore

**Answer:** A  
**Why:** Kruskal constructs a minimum spanning tree by considering edges in increasing weight order and avoiding cycles.

### MCQ 24. An iterative binary search stores only low, high and mid indexes. What is its auxiliary space complexity?
A. O(n)
B. O(log n)
C. O(1)
D. O(n²)

**Answer:** C  
**Why:** The algorithm uses a fixed number of variables, so its auxiliary space is constant.

### MCQ 25. A knapsack has a weight limit and each item can be chosen at most once. Which general technique is commonly used for the classic exact solution?
A. Dynamic Programming
B. Binary Search alone
C. BFS alone
D. Bubble Sort

**Answer:** A  
**Why:** The 0/1 Knapsack problem is commonly solved using DP states indexed by item and remaining capacity.

### MCQ 26. A program needs the 40th item in a singly linked list but has only the head reference. What is the access cost in terms of n nodes?
A. O(1)
B. O(log n)
C. O(n)
D. O(1) amortized

**Answer:** C  
**Why:** A linked list has no direct index addressing; nodes must be followed sequentially from the head.

### MCQ 27. Which algorithm can report a negative-weight cycle reachable from a chosen source?
A. Dijkstra
B. Bellman-Ford
C. Prim
D. BFS

**Answer:** B  
**Why:** Bellman-Ford relaxes all edges V-1 times and checks whether another relaxation is still possible.

### MCQ 28. A dynamic-programming table compares prefixes of two strings of lengths p and q. How many states are in the standard LCS table, asymptotically?
A. O(p+q)
B. O(pq)
C. O(log(pq))
D. O(p²q²)

**Answer:** B  
**Why:** The standard LCS table has (p+1)(q+1) entries, giving O(pq) time and space in the usual implementation.

### MCQ 29. A recursive solution repeatedly solves the same smaller inputs. Which improvement stores previously computed results?
A. Memoization
B. Partitioning
C. Linear probing
D. Heapify

**Answer:** A  
**Why:** Memoization caches results for states already solved, avoiding repeated recursive computation.

### MCQ 30. Which data structure is most suitable for repeatedly retrieving the smallest available task in logarithmic insertion/removal time?
A. Min-heap
B. Stack
C. Singly linked list without ordering
D. Adjacency matrix

**Answer:** A  
**Why:** A min-heap keeps the smallest key at the root; peek is O(1), and insertion/removal is O(log n).


## Section 2 — 15 Multiple-Select Questions
*Select every correct option. More than one answer may be correct.*

### MSQ 1. Which structures are usually classified as linear?
A. Array
B. Queue
C. Stack
D. Graph

**Answers:** A;B;C  
**Why:** Arrays, queues and stacks arrange elements in a sequence. A graph is non-linear.

### MSQ 2. A stack implementation is expected to support which standard operations?
A. Insert at top
B. Remove top item
C. Inspect top item
D. Remove oldest item

**Answers:** A;B;C  
**Why:** Push, pop and peek are the standard stack operations. Removing the oldest item is queue behaviour.

### MSQ 3. Which algorithms compare elements to determine their ordering?
A. Insertion Sort
B. Merge Sort
C. Quick Sort
D. Counting Sort

**Answers:** A;B;C  
**Why:** Insertion, Merge and Quick Sort are comparison-based. Counting Sort uses key frequencies.

### MSQ 4. Which statements can be true advantages of a linked list compared with a fixed-size array?
A. It can grow node by node
B. Insertion after a known node can be constant time
C. It supports constant-time access to any index
D. Nodes can be allocated separately

**Answers:** A;B;D  
**Why:** Linked lists grow by adding nodes and can relink in O(1) when the location is known. Reaching an index requires traversal.

### MSQ 5. Which Java classes implement the Set interface?
A. HashSet
B. TreeSet
C. LinkedHashSet
D. ArrayDeque

**Answers:** A;B;C  
**Why:** HashSet, TreeSet and LinkedHashSet implement Set. ArrayDeque implements Deque.

### MSQ 6. Which algorithms are commonly described as greedy?
A. Prim
B. Kruskal
C. Dijkstra with non-negative edge weights
D. Floyd-Warshall

**Answers:** A;B;C  
**Why:** Prim and Kruskal build MSTs greedily; Dijkstra makes a greedy closest-vertex choice under non-negative weights. Floyd-Warshall is DP.

### MSQ 7. Which are graph traversal techniques?
A. Breadth-First Search
B. Depth-First Search
C. Insertion Sort
D. Merge Sort

**Answers:** A;B  
**Why:** BFS and DFS visit graph vertices systematically.

### MSQ 8. Which tasks have standard dynamic-programming formulations?
A. 0/1 Knapsack
B. Longest Common Subsequence
C. Fibonacci with cached states
D. Finding an array maximum in one pass

**Answers:** A;B;C  
**Why:** Knapsack, LCS and Fibonacci have reusable subproblems. A simple maximum scan needs no DP.

### MSQ 9. Which statements about Java HashMap are accurate?
A. It stores key-value mappings
B. It allows one null key
C. It guarantees insertion-order iteration
D. A key's hashCode helps locate its bucket

**Answers:** A;B;D  
**Why:** HashMap supports one null key and uses hashCode as part of bucket selection. It does not guarantee insertion order.

### MSQ 10. Which properties hold for a conventional BST with distinct keys?
A. Keys in the left subtree are smaller than the node
B. Keys in the right subtree are greater than the node
C. Inorder traversal is sorted
D. Every node must have two children

**Answers:** A;B;C  
**Why:** BST nodes may have zero, one or two children. The ordering property produces sorted inorder traversal.

### MSQ 11. Which activities are naturally modelled by queues?
A. Printer jobs waiting in order
B. BFS frontier processing
C. Requests waiting for service
D. Undo history

**Answers:** A;B;C  
**Why:** Queues model FIFO waiting. Undo history is commonly modelled by a stack.

### MSQ 12. Which statements about recursion are correct?
A. A base case stops further recursive calls
B. Each active call needs execution state
C. Unbounded recursion may cause StackOverflowError
D. Recursive code always uses O(1) auxiliary space

**Answers:** A;B;C  
**Why:** Recursive calls consume call-stack space. The depth determines stack usage; it is not always constant.

### MSQ 13. Which algorithms address shortest-path tasks?
A. Dijkstra
B. Bellman-Ford
C. Floyd-Warshall
D. Kruskal

**Answers:** A;B;C  
**Why:** The first three solve shortest-path variants. Kruskal solves a minimum spanning tree problem.

### MSQ 14. Which patterns are frequently useful for arrays and strings?
A. Sliding Window
B. Two Pointers
C. Prefix Sums
D. Tree Rotations

**Answers:** A;B;C  
**Why:** Sliding windows, two pointers and prefix sums reduce repeated sequence work. Tree rotations rebalance search trees.

### MSQ 15. Which are established ways to resolve hash-table collisions?
A. Separate Chaining
B. Linear Probing
C. Quadratic Probing
D. Topological Sorting

**Answers:** A;B;C  
**Why:** Chaining stores colliding entries in a bucket structure; probing searches for another table slot.


## Section 3 — 10 Short-Answer Practice Prompts

### Short Answer 1. What is meant by an Abstract Data Type (ADT)?

**Model answer:** An ADT specifies the values and operations a data type supports without specifying its internal implementation. For example, a Stack ADT defines push, pop and peek; it may be implemented with an array or linked list.

### Short Answer 2. State two differences between a stack and a queue.

**Model answer:** A stack follows LIFO and inserts/removes at the top. A queue follows FIFO and inserts at the rear while removing from the front. Example: undo history uses a stack; a print line uses a queue.

### Short Answer 3. What does auxiliary space mean?

**Model answer:** Auxiliary space is the extra memory an algorithm uses beyond the input storage itself. For example, iterative binary search uses O(1) auxiliary space, while a merge-sort array implementation typically uses O(n).

### Short Answer 4. Describe a circular linked list.

**Model answer:** A circular linked list is a linked structure in which the final node points back to the first node instead of storing null as its next reference. It can support cyclic traversal, such as round-robin scheduling.

### Short Answer 5. Why is a base condition necessary in a recursive method?

**Model answer:** A base condition defines when recursion stops. Without a reachable base case, calls may continue until the Java call stack is exhausted, causing StackOverflowError.

### Short Answer 6. What is a hash collision, and why does it not necessarily mean two keys are equal?

**Model answer:** A collision occurs when different keys map to the same hash bucket or hash value. Hash codes can be shared by unequal objects; equals() is used to determine key equality.

### Short Answer 7. Give one key difference between a breadth-first and depth-first traversal.

**Model answer:** BFS explores vertices in increasing distance layers and uses a queue. DFS explores deeply before backtracking and uses recursion or an explicit stack.

### Short Answer 8. What does stability mean in sorting?

**Model answer:** A stable sorting algorithm preserves the original relative order of records whose sort keys are equal. This matters when sorting records by multiple fields in stages.

### Short Answer 9. Explain memoization in one or two sentences.

**Model answer:** Memoization is a top-down DP technique that caches the result of each solved subproblem. If the same state is requested again, the stored result is reused instead of recomputing it.

### Short Answer 10. When would you choose a TreeMap instead of a HashMap?

**Model answer:** Choose TreeMap when keys must be kept in sorted order or when ordered range/navigation operations are needed. HashMap is generally preferable for expected constant-time key lookup when ordering is unnecessary.


## Section 4 — 5 Long-Answer Practice Prompts

### Descriptive Practice 1. A developer must choose between an array, ArrayList and linked list for a workload. Compare their memory/access behaviour and explain when each is appropriate.

**Model answer:** An array has a fixed length, stores primitive values directly when using primitive arrays, and offers O(1) indexed access. Inserting or deleting in the middle usually requires shifting and costs O(n). ArrayList is a resizable-array List: indexed get is O(1), append is amortized O(1), and middle insertion/removal is O(n) due to shifting. A linked list stores nodes connected by references and can grow node by node. Access by position is O(n), but insertion/removal can be O(1) when the node/location is already known. Choose arrays for fixed-size indexed data, ArrayList for most resizable indexed collections, and linked lists only when their node-based insertion/removal pattern is genuinely useful.

### Descriptive Practice 2. Explain how a hash-based map stores and retrieves key-value pairs. Include hashCode(), equals(), collisions and resizing.

**Model answer:** A hash map uses a key's hash code to help choose an internal bucket. When retrieving a key, it locates the bucket and compares candidate keys using equality. In Java, equal keys must return the same hashCode(); unequal keys may still collide. Collisions are handled within the bucket; modern HashMap implementations may convert sufficiently crowded buckets to tree structures under applicable conditions. As entries grow beyond a threshold determined by capacity and load factor, the table resizes and entries are redistributed. Expected get/put performance is O(1) with a good hash distribution, while severe collisions can degrade performance. HashMap does not guarantee insertion order.

### Descriptive Practice 3. Compare BFS and DFS with their working steps, supporting data structures, applications and complexity.

**Model answer:** BFS starts at a source, marks it visited and places it in a queue. It repeatedly removes the front vertex and adds each unvisited neighbour. It explores level by level and finds shortest paths by edge count in an unweighted graph. DFS marks a vertex and explores an unvisited neighbour as deeply as possible before backtracking; it uses recursion or an explicit stack. With an adjacency list, both run in O(V+E), where V is vertices and E is edges. BFS is useful for unweighted shortest paths and level traversal; DFS is useful for connected components, cycle detection and topological ordering.

### Descriptive Practice 4. Describe Dynamic Programming and explain top-down memoization versus bottom-up tabulation using a recurrence.

**Model answer:** Dynamic Programming applies when a problem has overlapping subproblems and optimal substructure. Consider Fibonacci: F(0)=0, F(1)=1 and F(n)=F(n-1)+F(n-2). A naive recursive implementation repeats the same calculations and takes exponential time. Memoization is top-down: solve recursively and store each computed state. Tabulation is bottom-up: initialize base states and compute later states in dependency order. Both approaches take O(n) time for Fibonacci; a table uses O(n) space, while an iterative two-variable version can reduce auxiliary space to O(1).

### Descriptive Practice 5. Explain BST search, insertion and deletion. Why can a BST become inefficient, and how do balanced trees help?

**Model answer:** A Binary Search Tree maintains an ordering: for a node with distinct keys, smaller keys occur in its left subtree and larger keys in its right subtree. Search compares the target with the current node and follows one branch. Insertion follows the same comparisons until an empty child position is found. Deletion has three cases: remove a leaf directly; replace a node with its only child; or for two children, replace it with its inorder successor or predecessor and remove that replacement from its old position. Operations cost O(h), where h is tree height. A skewed tree can have height O(n), making operations O(n). AVL and Red-Black trees maintain balance so height remains O(log n), keeping operations logarithmic.

---
# Part C — Complexity Quick Reference

| Structure / algorithm | Typical complexity | Conditions / notes |
|---|---|---|
| Array index access | O(1) | Valid index |
| Array linear search | O(n) | Works on unsorted input |
| Array middle insertion/deletion | O(n) | Elements shift |
| ArrayList indexed get | O(1) | Resizable array |
| ArrayList append | Amortized O(1) | An individual resize can cost O(n) |
| Singly linked-list head insertion | O(1) | Head reference available |
| Linked-list positional access | O(n) | Sequential traversal |
| Stack push/pop/peek | O(1) | Typical implementation |
| Queue offer/poll | O(1) | Typical deque/circular queue |
| Binary heap peek | O(1) | Root holds min/max |
| Binary heap insert/remove | O(log n) | Restore heap order |
| HashMap get/put | Expected O(1) | Good hash distribution |
| Hash-table worst-case lookup | O(n) | Severe collisions |
| Binary Search | O(log n) | Sorted input |
| Bubble / Selection Sort | O(n²) | Typical/worst case |
| Insertion Sort | O(n²) worst; O(n) best | Nearly sorted input is favourable |
| Merge Sort | O(n log n) | Usually O(n) auxiliary array space |
| Quick Sort | O(n log n) average; O(n²) worst | Pivot/partition dependent |
| Heap Sort | O(n log n) worst | Standard in-place form |
| BFS / DFS | O(V+E) | Adjacency list |
| Balanced BST operations | O(log n) | Height remains balanced |
| Skewed BST operations | O(n) | Tree behaves like a chain |
| Dijkstra | O((V+E) log V) common implementation | Non-negative edge weights |
| Bellman-Ford | O(VE) | Negative edges; detects reachable negative cycles |
| Floyd-Warshall | O(V³) | All-pairs shortest paths |
| Kruskal | O(E log E) | MST; often uses DSU |
| LCS dynamic programming | O(mn) | Strings of lengths m and n |
| 0/1 Knapsack DP | O(nW) | W is capacity |

# Part D — Descriptive Answer Framework

For a longer theory response, use this order:

1. **Definition:** State what the concept is.
2. **Purpose:** Explain what problem it solves.
3. **Working:** Describe the internal steps or operations.
4. **Example:** Give a small real-world or technical example.
5. **Complexity:** State time and auxiliary space, with conditions.
6. **Use case / limitation:** Mention when it is useful and any important restriction.

# Part E — Final Revision Checklist

- [ ] Big O, Omega, Theta; time and auxiliary-space complexity
- [ ] Arrays, ArrayList, linked lists and their operation costs
- [ ] Stack (LIFO), Queue (FIFO), Deque and PriorityQueue
- [ ] Heap properties and insertion/removal
- [ ] HashMap, HashSet, TreeMap and TreeSet
- [ ] hashCode(), equals(), collisions and resizing
- [ ] Linear Search and Binary Search preconditions
- [ ] Bubble, Selection, Insertion, Merge, Quick and Heap Sort
- [ ] Stable vs unstable; in-place vs extra-space sorting
- [ ] Recursion, base cases and call-stack memory
- [ ] Divide and conquer, greedy algorithms and backtracking
- [ ] DP, memoization, tabulation, Knapsack and LCS
- [ ] Graph representation: adjacency matrix and adjacency list
- [ ] BFS, DFS, connected components and cycle detection
- [ ] Dijkstra, Bellman-Ford and Floyd-Warshall
- [ ] Minimum spanning tree, Prim, Kruskal and DSU
- [ ] Trees, BST, traversals, AVL, Red-Black tree and Trie
- [ ] Two pointers, sliding window, prefix sum and Kadane's algorithm
- [ ] Java Collections interfaces and Comparable / Comparator

**Student reminder:** Understand why an answer is correct, and why the alternatives are incorrect. This is more reliable than memorising option letters.
