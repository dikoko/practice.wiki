### 6-1. Find in BT 
Give a algorithm for finding maximum element in binary tree.<br>
Recursive and Iterative (inorder, preorder, postorder, levelorder)


### 6-2. Binary Tree Serialization
Given a binary tree of integers, write code to store the tree into a list of integers and recreate the original tree from a list of integers. 
```
def store(root) 
def restore(inlist) 
e.g.: 
5 
/ \ 
3 2 
/ / \ 
1 6 1
```

### 6-3. Diameter of the BT
Give a algorithm for finding the diameter of the binary tree. The diameter of the binary tree is the number of nodes on the longest path between two leaves in the tree


### 6-4. Root to leaf paths of BT
Given a binary tree, print out all its root-to-leaf paths

### 6-5. LCA of BT
Given pointers to two nodes in a binary tree, find the lowest common ancestor (LCA). Assume that both values already exist in the tree


### 6-6. LCA of BST
Given pointers to two nodes in a binary search tree, find the lowest common ancestor (LCA). Assume that both values already exist in the tree

### 6-7. BST check
Write a function to check a binary tree is a binary search tree.<br>
[8, 3, 13, 1, 5, 10, 17, None, None, 4, 7, None, 12, 15]

### 6-8. Path for sum in BT
You are given a binary tree in which each node contains a value.Design an algorithm to print all paths which sum up to that value. Note that it can be any path in the tree - it does not have to start at the root.

### 6-9. Build BST from sorted array
Given a sorted (increasing order) array, 
write an algorithm to create a binary search tree with minimal height.<br>
[1, 3, 4, 5, 7, 8, 10, 12, 13, 15, 17]


### 6-10. Mirroring BT
Give an algorithm for converting a tree to its mirror. Mirror of a tree is another tree with left and right children of all non-leaf nodes interchanged.

### 6-11. Symmetric Tree
Given a binary tree, check whether it is a mirror of itself (ie, symmetric around its center).<br>
```
e.g
    1
   / \
  2   2
 / \ / \
3  4 4  3
The above binary tree is symmetric. But the following is not:
    1
   / \
  2   2
   \   \
   3    3
```

### 6-12. Constructing BT from orders
Give an algorithm for constructing binary tree from given Inorder and Preorder traversals.<br>
```
e.g. Inorder sequence: ['D','B','E','A','F','C']
   Preorder sequence: ['A','B','D','E','C','F']
        A
       /   \
     /       \
    B         C
   / \        /
 /     \    /
D       E  F
```

### 6-13. BST Preorder to Inorder
Given a preorder traversal of a BST, print out the inorder traversal of the BST <br>
e.g.[10, 5, 1, 7, 40, 50]


### 6-14. BST Mis-matching Leaves by Pre-order
Print first pair of mis-matching leaves (first pair as in in-order) given two pre-order traversal arrays of BSTs. <br>
```
e.g. For
                  5
              4      8
            2  4    6  9
            Pre-order Sequence as [5,4,2,4,8,6,9]
                &
                  5
              3     8
            2  4   7  9
            Pre-order Sequence2 as [5,3,2,4,8,7,9]
            Print “4, 3”.
```

### 6-15. Print Postorder traversal from given Inorder and Preorder traversal
Given Inorder and Preorder traversals of a binary tree, <br>
print Postorder traversal.<br>
```
Input:
inorder_list = [4, 2, 5, 1, 3, 6]
preorder_list = [1, 2, 4, 5, 3, 6]
Output:
Postorder traversal is [4, 5, 2, 6, 3, 1]
```

### 6-16. BST leaf check in preorder
given preorder traversal [5,3,2,4,8,7,9] of a BST, how do we identify the leaf nodes without building the tree ? 

### 6-17. Ternary Expression
convert a ternary expression into a Binary tree structure.
```
     a?b:c 
       a
      / \
     b   c

  a?b?c:d:e
     a
    / \
   b   e
  / \
 c   d
```
try to do it in o(n) time complexity, n is the size of the string

### 6-18. Binary Search Tree to Doubly Linked List
Convert a binary search tree to a doubly linked list


### 6-19.  Zigzag Tree
Given a binary tree, return the zigzag level order traversal of its nodes’ values. (ie, from left to right, then right to left for the next level and alternate between).<br>
```
e.g. 
Given binary tree
    3
   / \
  9  20
    /  \
   15   7
return
[
         [3],
         [20, 9],
         [15, 7]
]
```

### 6-20. Closest Leaf in a BT
```
              A
            /    \    
           B       C
                 /   \  
                E     F   
               /       \
              G         H
             / \       /
            I   J     K
```
Closest leaf to 'H' is 'K', so distance is 1 for 'H'<br>
Closest leaf to 'C' is 'B', so distance is 2 for 'C'<br>
Closest leaf to 'E' is either 'I' or 'J', so distance is 2 for 'E' <br>
Closest leaf to 'B' is 'B' itself, so distance is 0 for 'B' <br>

