A **priority queue data** structure is concerned with storing the elements by their associated priority (i.e. elements with lower priorities are stored first or elements with higher priority are stored first). 

A heap specifically a binary heap is a common way of implementing a priority queue. A binary heap comes in two types
either it's a max heap or a min heap. 

A binary heap is fundamentally a binary tree, the binary in it's name comes from a binary tree. In a binary heap the children in the sub tree 
are always <= or >=  to the root of the sub tree depending on whether it's a min or max heap. A binary heap has a few properties:
1) The height is always lg n. 
2) It has maximum number of nodes at all depth except at depth h. 
3) The tree is filled from left to right. 

We can implement a binary heap as either a tree or ingeniously impose a tree structure on an array. Imposing the tree structure on the array is the most common way of implementing a binary heap. We can use level order numbering to achieve this. Let's define p(r) to return the position of the root R. If we define the root of the tree to be p(r) = 1, then we can define it's children as 2p(r) and 2p(r) + 1 for left and right children respectively. With this in mind every node in the tree has a unique number and that unique number can be used to as an index into the array.

See **Introduction to Algorithms Section 6** for a better explanation. 

### Representation
### Creation
### Destruction
### Insertion
### Deletion

