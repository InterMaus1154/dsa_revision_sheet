# Revision sheet

# Data structures general

## Array

- simple data structure - block of slots in memory
- collection of same type elements
- fixed size
- indexed elements - O(1) access (when index is known)
- insertion BigO:
    - into unsorted array: O(1) (at the end)
    - into sorted array O(n) → location must be looked first
- search:
    - if sorted can be O(logn) with binary search
    - for unsorted O(n)
- deletion:
    - O(n) → elements need to be shifted after an item is deleted

## Data structure classifications

### Linear structure

- unique predecessor and unique successor (except first and last)

### Hierarchical structure

- unique predecessor and many successors

### Graph structure

- many predecessors, many successors

### Set structure

- unordered
- no duplicates
- no predecessor, no successor

## Abstract data types (ADT)

- collection of data, and associated methods in a single module
- data can only be accessed through access methods

### Stack

- linear data structure
- only the top element can be accessed at any time
    - like a pile of books
- last-in-first-out (LIFO)
    - last added item is the first to be removed
- methods/operations associated with it:
    - push - add item on top
    - pop - remove item on top
    - peek - examine item on top
    - empty - determine if the stack is empty
    - full - determine if the stack is full

### Queue

- linear data structure
- the longest element sitting in the queue will be the next one removed
- insert data at one end, and remove at the other
- first-in-first-out (FIFO)
    - example: a queue at the kiosk, if you arrive first, you’ll be the first to be served
- methods/operations associated with it:
    - enqueue - add to tail
    - dequeue - remove at head
        - O(n) complexity operation; elements need to be shifted up

### Linked lists

- linear data structure
- dynamic data structure
    - number of nodes is not fixed
    - can grow and shrink
- each node has two components:
    - information (data)
    - reference/link to next node
- no direct access to each element → list has to be traversed
- more memory than array → storing reference of next node
- singly linked lists:
    - each node only points one way (to the next node)
- double linked lists:
    - nodes are pointing backwards and forwards
- search:
    - O(n) → traverse through the list
- insertion:
    - O(1)
- deletion:
    - O(n) → traverse the list to find the record, then delete

### SkipLists

- probabilistic data structure
- set of parallel linked lists
- more efficient than SLL
- data sorted in order
- additional forward links are added in a randomized way → probabilistic, never the same skiplist with same items
- during search, we can skip parts of the list
- average time complexity is O(logn)

![image.png](image.png)

### Circular queue

- fixed size queue
- first element is connected to the last element
- reuses the empty block created during dequeue operation

# BigO

- determines the efficiency of an algorithm
- always only the largest contributor is taken into account
    - if a block of code has both O(n) and O(1), then it will be considered O(n)
- constants are dismissed
    - O(2n) or O(3n) will be considered as O(n)

### Types

- O(1)
    - constant
    - independent from the input
    - example:
        - array access by index arr[1] → doesn’t matter if array has 2 or 1000 items
- O(n)
    - linear
    - linearly dependent on the input → the bigger the input size, the slower it is proportionally
    - example:
        - list all items of an array using a for loop
        - list all items twice of an array using a for loop → O(2n) → O(n) (still, constant dismissed)
- O(n^2)
    - quadratic
    - example:
        - print all pairs of an array using nested loops
            - first loop runs O(n) times
            - second loop runs O(n) times
            - combined time → n * n → (O^2)
- O(log n)
    - logarithmic
    - example:
        - binary search
        - an array of 32 items need to but 5 times into half to get a single item
            - 2^5 → 32 (inverse operation)
- O(n log n)
    - log-linear
- O(2^n)
    - exponential
    - example:
        - Fibonacci using recursion
        - each function call makes 2 more function calls → many branches
- O(n!)
    - factorial
    - worst/slowest case

![image.png](image%201.png)

# Recursion

- repeat code implicitly
- function/method calls itself
- there must be a stopping case (base condition)
    - otherwise the program would run forever - until it runs out of memory
- call stack will be eliminated from top to bottom
    - last function call will be evaluated first, until the call stack is empty

![image.png](image%202.png)

## Backtracking

- trial and error approach to find a solution
- creating partial solution
    - if the next step is not acceptable by the algorithm, go back one step and try a different solution/path
- many initial solutions, but only a few survive the tests/algorithm conditions

# Searching algorithms

## Linear search

- O(n)
- start at the beginning, then check each item
- best case: O(1) → searched item is at the first checked position
- worst case: O(n) → searched item is at the last checked position

## Binary search

- O(log n)
- !!!Array has to be sorted for it!!!
- each iteration search space is reduced to half of the previous
- check middle element
    - if middle is less than target, shift left pointer to middle + 1
    - if middle is bigger than target, shift right pointer to middle -1
    - repeat process until found or until one element remains
- best case: O(1) → searched item is at the first checked position
- worst case: O(log n) → searched item is at the last checked position

# Sorting algorithms

## Selection sort

- always O(n^2) time
    - due to nested loops → always runs
    - no best or worst case
- sorting steps:
    - nested loops
    - each outer iteration a minimum (the index of it) is picked
    - inner iteration: compared with the rest of the array
    - if new minimum found, index is replaced
    - at the end of outer loop, new minimum and old minimum are swapped

## Bubble sort

- best case: O(n) → list already sorted
- worst case/average case: O(n^2)
- sorting steps:
    - using nested loops
    - going through the list, we compare adjacent items and swap them if in wrong order
    - using a flag, we can terminate early after first outer iteration  - if no swaps occurred in inner loop → resulting in O(n)

## Insertion sort

- best case: O(n) → list already sorted
- worst case/average case: O(n^2)
- sorting steps:
    - pick a number (skip the first (0th) one)
    - walk backwards while there is a bigger one than the current
    - shift everything by one index to the right
    - if smaller found, then stop, and insert the number there

## Merge sort

- sorting algorithm using recursion
- “divide and conquer” algorithm → the “problem” is split into smaller “problems” and solved like that
- O(n * logn) time complexity always
- O(n) space complexity
    - due to subarray created
- sorting steps:
    - split array in half recursively until one element is in the list
    - remerge subarray in sorted order until call stack is empty
        - each subarray will be sorted when remerged
        - using a 2 pointer for the two subarrays, and incrementing whenever we take the smaller number from one
        - at the end, we take the remainder items (if any) from the subarrays

## Quick sort

- sorting algorithm using recursion
- “divide and conquer” algorithm → the “problem” is split into smaller “problems” and solved like that
- time complexity:
    - worst case: O(n^2)
    - best and average case: O(n * logn)
- space complexity:
    - O(n) due to creating subarrays
- sorting steps:
    - choose a pivot element
        - either 1st, last or middle element
    - elements less or equal than pivot goes to left subarray
    - elements greater than pivot goes to right subarray
    - call quicksort recursively on both
    - base case for recursion until array size is 1
    - remerge subarrays

## Heap sort

- max-heap → ascending order
- min-heap → descending order
- swap last element with root, then heapify → restore heap property
- heap is now shrunk to one element smaller → the swapped element is already in its correct place
- repeat until size of heap is 1

# Algorithms time complexity summary table

| Algorithm/Cases | Best case | Average Case | Worst case | Space |
| --- | --- | --- | --- | --- |
| Bubble sort | O(n) | O(n^2) | O(n^2) |  |
| Selection sort | O(n^2) | O(n^2) | O(n^2) |  |
| Insertion sort | O(n) | O(n^2) | O(n^2) |  |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick sort | O(n log n) | O(n log n) | O(n^2) | O(n) |
| Linear search | O(1) | O(n) | O(n) |  |
| Binary search | O(1) | O(log n) | O(log n) |  |
| Heap sort | O(n log n) | O(n log n) | O(n log n) |  |

# Data structures time complexity table

| Structure/Cases | Best | Average | Worst |
| --- | --- | --- | --- |
| **Hash table** |  |  |  |
| -Search | O(1) | O(1) | O(n) |
| -Delete | O(1) | O(1) | O(n) |
| -Insert | O(1) | O(1) | O(n) |
| **Array** |  |  |  |
| -Search | O(1) - first item | O(n) | O(n) |
| -Delete | O(1) - unsorted, index known
O(n) - ordered, need to shift | O(1) - unsorted, index known
O(n) - ordered, need to shift | O(1) - unsorted, index known
O(n) - ordered, need to shift |
| -Insert | O(1) - unsorted
O(n) - sorted | O(1) - unsorted
O(n) - sorted | O(1) - unsorted
O(n) - sorted |
| **Linked list** |  |  |  |
| -Search | O(1) - first item | O(n) | O(n) |
| -Delete | O(1) - if pointer is known | O(n) - need to locate item | O(n) |
| -Insert | O(1) - if pointer is known or at head | O(n) - search required | O(n) |
| **Skip list** |  |  |  |
| -Search | O(log n) | O(log n) | O(n) |
| -Delete | O(log n) | O(log n) | O(n) |
| -Insert | O(log n) | O(log n) | O(n) |
| **Queue - simple array implementation** |  |  |  |
| -Delete (dequeue at head) | O(1) - queue size 1 | O(n) - need shifting | O(n) |
| -Insert (enqueue at tail) | O(1) | O(1) | O(1) |
| **Queue - better implementation (circular queue or linked list)** |  |  |  |
| -Delete (dequeue at head) | O(1) | O(1) | O(1) |
| -Insert (enqueue at tail) | O(1) | O(1) | O(1) |
| **Binary search tree** |  |  |  |
| -Search | O(1) - first item (root) | O(log n) | O(n) - unbalanced, linked list type |
| -Delete | O(1) - first item (root) and has 1 child | O(log n) | O(n) - unbalanced, linked list type |
| -Insert | O(1) - tree is empty, or direct child of root | O(log n) | O(n) - unbalanced, linked list type |
| **AVL tree - self balancing BST** |  |  |  |
| -Search | O(log n) | O(log n) | O(log n) |
| -Delete | O(log n) | O(log n) | O(log n) |
| -Insert | O(log n) | O(log n) | O(log n) |
| **Priority queue - implemented using unsorted array** |  |  |  |
| -Search | O(1) - first item | O(n) | O(n) |
| -Delete | O(1) - first item | O(n) | O(n) |
| -Insert | O(1) | O(1) | O(1) |
| **Priority queue - binary heap** |  |  |  |
| -Search for min/max | O(1) | O(1) | O(1) |
| -Search for arbitrary | O(1) - first item | O(n) | O(n) |
| -Delete | O(1) - no swaps needed | O(log n) | O(log n) |
| -Insert | O(1) - no swaps needed | O(log n) | O(log n) |

# Binary trees

- a hierarchical data structure
- no node has more than 2 children → hence binary
- leaf: a node without any children
- maximum number of nodes on the nth level: 2^n
- maximum number of nodes of a height h: (2^h)- 1
- if the tree is unbalanced, it is like a singly linked list
- a binary tree is complete if:
    - all leaf nodes lean towards the left
    - all levels are completely filled except the last ones, which may be filled from the left
- a binary tree is full if:
    - each node has either 0 or 2 children
- in a perfect binary tree all levels are completely filled
- search is always O(n) → each node needs to be visited

![image.png](image%203.png)

## Binary search trees (BST)

- type of binary tree
- node values are arranged in a certain order:
    - root node is greater than the left child
    - root node is smaller than right child
- left most node is the smallest value in the BST
- right most node is the greatest value in the BST
- searching:
    - if tree is balanced (has height factor of +1, 0 or -1):
        - O(log n) complexity → tree is halved each iteration
    - if tree is unbalanced:
        - like a linked list, where need to traverse each node
        - O(n) complexity
- deletion:
    - if leaf node → just remove
    - if node only has one child:
        - remove the node, and connect its child with its parent → remains a valid BST
    - if node has two children, replace node with:
        - largest value from the left subtree or
        - smallest value in the right subtree
- when a BST is balanced, all operations are O(log n) time

### Depth-first traversal (DFT)

- focus is on depth
- goes to the left most element (deepest)
- if no element, return to previous
- pre-order traversal:
    - process current
    - process left
    - process right
- in-order traversal:
    - process left
    - process current
    - process right
- post-order traversal:
    - process left
    - process right
    - process current

### Reconstruct BST from a given pre-order traversal

- (exam likely question)
- the first is always the root node
- then split the remaining elements into smaller and greater groups (smaller and greater than the root)
- insert the next element from each group
- do these steps recursively (always split the remainder of the groups into two halves, smaller and greater than the just inserted root)
- example:
    - 8 5 1 7 10 12
    - root: 8
    - smaller: 5 1 7
    - greater: 10 12
    - pick next: 5 (goes to left)
    - smaller: 1 (from its own group only!!)
    - greater: 7 (from its own group only!!)
    - insert 1 and 7 into the BST, this part is done
    - pick 10, goes to the right of 8
    - 12 is the only one, goes right to the 10

### Breadth first traversal (BFT)

- level order traversal
- tree is visited level-by-level
- visit neighbours before going deeper
- usually implemented using a queue

![image.png](image%204.png)

![image.png](image%205.png)

## AVL trees

- issue with regular BST:
    - during insertion and deletion it can easily become unbalanced
- self-balancing binary search tree
    - keeping the height of the BST as small as possible during all times
- balance factor:
    - height of left subtree - height of right subtree
    - H(l_subtree)- H(r_subtree)
- height of the left subtree and right subtree differ by at most one
    - balance factor of +1, 0, -1
    - left and right subtrees are also AVL trees → recursive definition
- unbalanced trees need to be balanced using rotations

### AVL tree rotations

- rotations take place around the unbalanced node with a balance factor of +- 2
- single rotations (child of the unbalanced node replaces the unbalanced node)
    - left-left rotation (LL)
        - unbalanced node and the left subtree are left heavy
        - single rotation to the right around the unbalanced node
    - right-right rotation (RR)
        - unbalanced node and the right subtree are right heavy
        - single rotation to the left around the unbalanced node
    - right-left rotation (RL)
        - unbalanced node is right heavy, right subtree is left heavy
        - right rotation around the child
        - left rotation around the unbalanced node
    - left-right rotation (LR)
        - unbalanced node is left heavy, right subtree is right heavy
        - left rotation around the child
        - right rotation around the unbalanced node

![image.png](image%206.png)

## Splay trees

- self-organising binary search tree
- recently accessed elements are splayed (rotated) using rotations to the top of the tree for quick access again
    - based on the principle that if you used something, you are likely to use it again
    - keeps the most commonly used data near the top of the tree
- self-organising is done after every operation - search, deletion, insertion
- balance is not kept
    - splay trees DO NOT do rebalancing like AVL trees after operations

### Splaying

- movement of a node to the root
    - achieved through series of rotations
    - similar rotations of AVL tree

### Rotations

- Single rotations
    - move node up by one level
    - zig rotation (like LL and RR in AVL)
    - only when accessed node is the child of the root node
- Double rotations
    - move node up by two levels
    - zigzag rotation (LR and RL in AVL)
    - zigzig rotation - no AVL equivalent, height of the tree is not reduced

### Insertion

- locate where to insert item
    - inserted into a leaf as in a normal BST
- the inserted item is moved to the root using rotations - splaying

### Searching

- do search as in normal BST
- if item found:
    - splay item to the root
- if item not found:
    - splay last accessed item to the root

### Deletion

- if item found:
    - splay item to be deleted to the root
    - delete item
    - replace with the inorder successor or predecessor
    - or splay parent of deleted node to the root
- if not found
    - splay last accessed item to the root

# 2-3 Trees

- multi-way search trees
- each node contains 1 or 2 data items
- every internal node has either 2 or 3 children
- all leaves are on the same level
- always balanced
- number of data items in a node: M - 1
- values in the left subtree are less than the left data item
- values in the centre are greater than the left but less than the right
- values in the right subtree are greater than the right item
- 2-3 tree of height has between 2^(h-1) and 3^(h-1) leaf nodes

## Operations

### Insertion

- locate where to insert (leaf node) like in a BST
    - if node not full, insert data
    - if node is full, insert data, then split the node
    - promote middle item into parent node
        - recursive operation, do it until there is no overflow in any node
        - a new root may be created, and height is increased

### Deletion

- locate node like in BST
- if data is in leaf node
    - if node is full, simply delete it
    - if node becomes empty, pull parent and merge with the sibling node if half empty

## 2 node

- contains one data item
- has either 2 children or no children

## 3 node

- contains two data items
- has either 3 children or node children

![image.png](image%207.png)

# B-Trees

- self-balancing multi-way search tree of degree/order M
- root node has no children or between 2 and M children
- internal nodes (all except root) have between  ⌈M / 2⌉ and M children
    - keep minimum nodes to keep balance
- each node except root have minimum 2 keys
- number of keys(data items) in each node: M - 1
    - example: a B-tree of degree 3
        - 3/2 and 3 children → between 2 and 3 children
        - 2 keys in each node
- each node requires a minimum of 2 keys - except the root
- all leaf nodes are on the same level
    - it always takes the same amount of steps from root to leaf when searching → efficient
- number of data items for a tree of height h:
    - between  (⌈M / 2⌉^h)-1 and (m^h)-1
- maximum number of data items in a tree of degree M and height h
    - (M^h) - 1

### Advantages of B-Trees

- each node represents a block of secondary storage
    - when accessing a node, it requires IO operation → reading storage → more expensive (slower) than reading memory
    - B-Tree increases the number of comparisons → quicker than reading storage
- fewer nodes the better

### Operations

- searching:
    - similar to BST
    - slightly more complex due to more intervals → more comparison within one node
- insertion
    - locate which leaf to insert to
    - if node not full, insert data
    - if node is full, split into two and middle key is promoted upwards into parent node
        - recursive operation if parent is full
    - only time the root increases its height, if the root node is full and need to split it
        - always grows in root, not leaf
- deletion
    - locate item like normal search
    - if no underflow, simply delete
        - if node has more than minimum key count
    - if underflow, we take from a sibling
        - smallest from the right
        - or largest from the left
        - taking directly from a sibling would violate BST rules
        - we take the parent to the underflowing node
        - then make the taken sibling the new parent (separator)
    - if we are not able to take from the sibling:
        - both siblings have minimum key count
        - take the sibling, the node we deleted, and their separator (parent) and merge them
        - apply this recursively if parent node ends up too few keys → either take from sibling if possible, or merging
    - if we delete from internal node, not leaf
        - we need a new separator
            - largest from left subtree
            - largest from right subtree
        - if the node we took a new separator underflows, we take from sibling or merge

## B+ Tree

- a variation of B-tree
    - self-balancing multi-way search tree
    - data is in sorted order
- has 2 type of nodes:
    - internal nodes
        - pointers to children → like sign post
        - navigational purposes only
        - doesn’t hold actual data
    - leaf nodes
        - hold the actual data
        - chained together like a linked list
            - faster retrieval
            - can go easily from one leaf to the next without going back up the tree
            - efficient range query
- min keys: CEIL(((m-1)/2)
    - for leaf node

### Searching

- number of steps from root to leaf always the same
    - all leaves are on the same level
    - O(log n) search time

### Insertion

- find place like in search
- insert key in sorted order
    - if node has space, insertion is done
    - if node is full, split node, and promote middle element to parent as a separator
    - recursive operation

### Deletion

- locate data item
- if node underflows after deletion
    - check if can borrow from sibling
        - if they would underflow after borrowing, we can’t
        - if not merge with one of the siblings
        - if a parent key becomes obsolete, delete it → it is just a separator, not actual data
    - if borrowing is possible
        - borrow from left or right sibling one node
        - update parent separator to not violate the BST rule

# Hashing

- efficient retrieval of data
    - keep storage and retrieval of data in constant O(1) - as much as possible
- mapping the input key to an output index of the array
    - quick lookup
    - will NOT keep sorted array of keys
- hash table:
    - store key value pairs
    - fast lookup of data based on hash value
- hash function:
    - quick and easy to compute
    - minimise collisions
    - achieve an even distribution of keys
    - takes the key as input
    - returns the location where the corresponding data is
    - always produces the same hash for same input
- type of hash functions:
    - truncation
        - ignore parts of the key and uses remaining parts as the hash value
        - example: h(56754234) → 234 (take last 3 digits)
        - fast but can fail to distribute keys evenly
    - folding
        - split keys into several parts then combine the parts to obtain hash value
        - example: h(56754234) → 567 + 542 + 34 ⇒ 1143 (divide into 3 digit groups then sum)
        - gives better spread than truncation
    - modulo arithmetic
        - divide key by table size, use remainder as the hash value
        - example: h(56754234) → 56754234 % 35 ⇒ 19
- if the hashing algorithm is effective, it will be constant O(1) time for operations
- if too many collisions happen, it will degrade to linear O(n) time

## Collision

- occurs when an index produces by the hash function is already occupied
    - multiple ways to resolve collision
- open addressing
    - linear probing → find the next available location O(n)
    - plus 3 rehash → check every 3rd space
    - quadratic probing → square number of failed attempts from the original position
    - double hashing → (another) second hash function applied
- closed addressing
    - chaining collided items in a linked list

![image.png](image%208.png)

# Heap & priority queue

## Priority queue

- insert an element into the queue with an associated priority
- remove element from the queue with the highest priority
- insertion: O(1) → into an empty space
- deletion: O(n) → searching the array for the next element with the highest priority

## Heap

- complete binary tree
- satisfies heap property for every node
- used to implement priority queues

### Min-heap

- each node is smaller than or equal to its children

![image.png](image%209.png)

### Max-heap

- each node is greater than or equal to its children

![image.png](image%2010.png)

### Insertion

- inserted on the bottom level
- look for next available spot
- inserted as next leaf
    - if level is full, inserted as first node on the next level on the left
- insertion may destroy the heap property → needs to be corrected
    - inserted item is moved up the tree until heat property is restored → shifting up
    - inserted item may become the new root

### Deletion

- root node is deleted (highest/lowest priority)
- heat property needs to be corrected
    - take the last node from the bottom to the root
    - swap items with the root to restore heap property → shifting down
    - always swap with largest/lowest depending if max-heap or min-heap

### Array representation

- node relationship with array indexes, if array indexed from 0:
    - index_left_child ⇒ index_parent * 2 + 1
    - index_right_child ⇒ index_parent * 2 + 2
    - index_parent = (index_child - 1) / 2

![image.png](image%2011.png)

# Huffman coding

## Data compression

- represent information as accurately as possible using the fewest number of bits
- reduces storage space and cost
- sender and receiver must understand the same encoding scheme

### Lossless compression

- original data can always be reproduced
- used in text compression
    - where losing data cannot be afforded

### Lossy compression

- decompressed data is different from the original
- certain loss of accuracy in exchange for a substantial increase in compression
- used for sound, images, or videos

### Variable length encoding

- code-words to represent characters differ in length
- shorter code-words for more frequent characters/words
- longer code-words for less frequent

## Huffman coding

- compression method
- convert characters into variable length bit strings

### Huffman tree

- binary tree
- leaves are characters to be encoded
- branches are labelled with 0 (left) and 1 (right)
- Huffman code is determined by following the path from the root to the leaf node
- no ambiguity when decoding, each character has only one way when decoding via the tree

### Creating Huffman tree

- create nodes containing characters and their frequencies (appearance)
- sort the leaf nodes by frequency
- combine two nodes with lowest frequencies
- start creating a binary tree where parent of leaf nodes is the sum of its frequencies
- repeating until all done

![image.png](image%2012.png)

# Graphical data structures

- each node has a predecessor and a successor
    - like a social network with friends
- node(s) = vertex/vertices
- edges = connections between nodes/vertices
- undirected graph
    - edges have no direction
- directed graph
    - edges have direction
    - explicit predecessor and successor
- degree of vertex in an undirected graph:
    - number of edges connecting to the vertex
- degree of vertex in a directed graph:
    - out-degree → sum of leaving edges
    - in-degree → sum of entering edges
- weighted graph:
    - each edge is assigned with a weight
    - usually represents cost, distance or other measuring unit

![image.png](image%2013.png)

## Adjacency matrix

- n-by-n boolean matrix
    - one row and one column for each of the n vertices
    - element in i-th row and j-th column is 1, if there is an edge from i to j, otherwise 0
    - for a weighted graph, it is the weight of the edge
- O(1) lookup for edge from vertex X to Y
- undirected graph → symmetrical around the diagonal
- insertion/deletion O(1)
- space complexity O(n^2)
    - each element is stored twice

 

![image.png](image%2014.png)

![image.png](image%2015.png)

## Adjacency list

- list of singly linked lists (SLL)
- each vertex is an SLL
    - show connection to its adjacent vertices
- for a graph of v vertices and e edges:
    - insertion O(1) → insert at head of list
    - deletion O(e) → traverse list to locate corresponding vertex
    - determine if edge exists from X to Y, search X’s linked list O(v)

![image.png](image%2016.png)

## Matrix and list comparison

- v vertices and e edges

| Property | Matrix | List |
| --- | --- | --- |
| Space | O(v^2) | O(v+e) |
| Vertex insertion | O(v^2) | O(1) |
| Vertex deletion | O(v^2) | O(v+e) |
| Edge insertion | O(1) | O(1) |
| Edge deletion | O(1) | O(e) |
| Adjacency check | O(1) | O(e) |

## Depth first search (DFS)

- start an arbitrary node to start from
- traverse as deep as possible to a dead end
- once dead end reached, backtrack to find another path to a dead end
- time O(v+e)

## Breadth first search (BFS)

- time O(v+e)
- start at an arbitrary node
- explore neighbours first, before visiting next level neighbours
- implemented using a queue

## Greedy algorithms

- follows the problem solving approach of making the locally optimal choice at each stage with the hope of finding a global optimum
- no consideration of future consequences of the choices
    - they appear to be the best at that stage
    - decision never reconsidered
- advantages:
    - easy to implement
    - runs fast
- disadvantages:
    - often they don’t provide a globally optimum solution
    - do not work exhaustively on all data

## Shortest path trees

- a shortest path tree of a graph is a tree that contains all the vertices and a subset of the edges
    - path from the root to any other vertex with the shortest distance

## Dijkstra’s algorithm

- finds all the shortest paths from a given vertex in a graph to all vertices
- better to watch a video with an example cause no way I can explain this shit in text

## Spanning tree

- spanning tree of a graph is a tree (or subgraph) that contains all the nodes only one path between pair of nodes
    - a graph can have many different spanning trees

### Minimum spanning tree

- the spanning tree with the lowest total cost among all other spanning trees

### Kruskal’s algorithm

- finding the minimum spanning tree from a connected, undirected graph
- greedy algorithm
    - sort the edges
    - start by picking the smallest edge between two vertices
    - at each iteration adds the next lowest-weight edge one by one, such that the edges picked until now does not form a cycle
    - continue until all the nodes are connected

### Prim’s algorithm

- greedy algorithm
    - start at an arbitrary vertex
    - select the smallest edge that connects to an unvisited node
    - continue until all the nodes are connected

# Video resources

My recommendation of videos to watch that helped me for each topic - it may not always be the best explanation for you.

- Selection sort: [https://www.youtube.com/watch?v=EwjnF7rFLns](https://www.youtube.com/watch?v=EwjnF7rFLns)
- Bubble sort: [https://www.youtube.com/watch?v=Dv4qLJcxus8](https://www.youtube.com/watch?v=Dv4qLJcxus8)
- Insertion sort: [https://www.youtube.com/watch?v=8mJ-OhcfpYg](https://www.youtube.com/watch?v=8mJ-OhcfpYg)
- Merge sort 1: [https://www.youtube.com/watch?v=3j0SWDX4AtU](https://www.youtube.com/watch?v=3j0SWDX4AtU&t=569s)
- Merge sort 2: [https://www.youtube.com/watch?v=ho05egqcPl4](https://www.youtube.com/watch?v=ho05egqcPl4)
- Quick sort 1: [https://www.youtube.com/watch?v=Vtckgz38QHs](https://www.youtube.com/watch?v=Vtckgz38QHs)
- Quick sort 2: [https://www.youtube.com/watch?v=Hoixgm4-P4M](https://www.youtube.com/watch?v=Hoixgm4-P4M)
- Binary tree 1: [https://www.youtube.com/watch?v=Etpc_-br5rI](https://www.youtube.com/watch?v=Etpc_-br5rI)
- Binary tree 2: [https://www.youtube.com/watch?v=H5JubkIy_p8](https://www.youtube.com/watch?v=H5JubkIy_p8)
- Binary search tree (very good and detailed explanation): [https://www.youtube.com/watch?v=pYT9F8_LFTM](https://www.youtube.com/watch?v=pYT9F8_LFTM)
- BST breadth first traversal: [https://www.youtube.com/watch?v=86g8jAQug04](https://www.youtube.com/watch?v=86g8jAQug04)
- BST depth first traversal: [https://www.youtube.com/watch?v=gm8DUJJhmY4](https://www.youtube.com/watch?v=gm8DUJJhmY4)
- AVL tree & rotations: [https://www.youtube.com/watch?v=vRwi_UcZGjU](https://www.youtube.com/watch?v=vRwi_UcZGjU)
- B trees: [https://www.youtube.com/watch?v=K1a2Bk8NrYQ](https://www.youtube.com/watch?v=K1a2Bk8NrYQ)
- B+ trees: [https://www.youtube.com/watch?v=o_2psWN8k_c](https://www.youtube.com/watch?v=o_2psWN8k_c&t=246s)
- Hash tables 1: [https://www.youtube.com/watch?v=KyUTuwz_b7Q](https://www.youtube.com/watch?v=KyUTuwz_b7Q)
- Hash tables 2: [https://www.youtube.com/watch?v=0Xv6wSguIlQ](https://www.youtube.com/watch?v=0Xv6wSguIlQ)
- Creating Huffman tree: [https://www.youtube.com/watch?v=iEm1NRyEe5c](https://www.youtube.com/watch?v=iEm1NRyEe5c)
- Graph : [https://www.youtube.com/watch?v=-VgHk7UMPP4](https://www.youtube.com/watch?v=-VgHk7UMPP4)
- Graph BFS: [https://www.youtube.com/watch?v=oDqjPvD54Ss](https://www.youtube.com/watch?v=oDqjPvD54Ss)
- Graph DSF :[https://www.youtube.com/watch?v=7fujbpJ0LB4](https://www.youtube.com/watch?v=7fujbpJ0LB4)
- Greedy algorithms 1: [https://www.youtube.com/watch?v=lfQvPHGtu6Q](https://www.youtube.com/watch?v=lfQvPHGtu6Q)
- Greedy algorithms 2: [https://www.youtube.com/watch?v=HzeK7g8cD0Y](https://www.youtube.com/watch?v=HzeK7g8cD0Y)
- Shortest path algorithms 1 (Dijkstra): [https://www.youtube.com/watch?v=j0OUwduDOS0](https://www.youtube.com/watch?v=j0OUwduDOS0)
- Dijkstra 2: [https://www.youtube.com/watch?v=EFg3u_E6eHU](https://www.youtube.com/watch?v=EFg3u_E6eHU)
- Prim’s algorithm: [https://www.youtube.com/watch?v=cplfcGZmX7I](https://www.youtube.com/watch?v=cplfcGZmX7I)
- Kruskal’s algorithm: [https://www.youtube.com/watch?v=71UQH7Pr9kU](https://www.youtube.com/watch?v=71UQH7Pr9kU)
- Heap sort: [https://www.youtube.com/watch?v=qpRHbGpKoPA](https://www.youtube.com/watch?v=qpRHbGpKoPA)