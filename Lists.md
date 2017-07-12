### 5-1. Single linked list iteration
Iterate over a singly linked list backwards. Call print on each node. <br>
e.g.: The list A->B->C should print as <br>
"C B A"<br>
Give  4 solutions <br>
1) recursive <br>
2) iterative with O(n) memory <br>
3) iterative with O(1) memory and O(n²) runtime <br>
4) iterative with O(1) memory and O(n) runtime (for this solution the initial list may be modified) 

### 5-2. Swap list items
Given a singly linked list, swap the list items in pairs (reconnect the pointers, not simply swap the values). e.g: <br>
Before: A->B->C->D <br>
After: B->A->D->C<br>

### 5-3. Reverse a singly linked list
with iterative, recursive.

### 5-4. Insert into a Circular sorted linked list
Insert node with a given value in a circular sorted linked list.

### 5-5. Find the Intersection of the Two lists
Suppose there are two singly linked list both of which intersect at some point and become a single linked list. The head or start pointers of both the lists are known, but the intersecting node is not known. Also, the number of nodes in each of the lists before they intersect is unknown and may be different in each list. <br>
List1 may have n nodes before it reaches the intersection point, and List2 might have m nodes before it reaches the intersection point where m and n may be m = n, m < n, or m > n. <br>
Give an algorithm for finding the merging point.

### 5-6. Merge List
Given two sorted linked lists of integers. <br>
Write an algorithm to merge the two linked lists. <br>
such that the resulting linked list is in sorted order. <br>
You are expected to define the data structure for linked list as well. <br>
e.g.<br>
5->10->15->30  +  2->3->20  →  2->3->5->10->15->20-> 30.


### 5-7. Linked List Swap
Given a singly linked list: 1->2->3->4->5 <br>
Change it to 1->5->2->4->3 using O(1) space

### 5-8. Flatten List
Given Nodes such as
```
M → N → T → D → E
|    |   |    |	
C    X   Y    L
|    |
A    Z

def flatten(head):

class Node(object): 
right 
down 
char a 
```
Output should be <br>
M->C->A->N->X->Z->T->Y->D-L>E

### 5-9. Loop detection in the linked list
Given a linked list, return the node where the cycle begins. <br>
If there is no cycle, return null.<br>
Try solving it using constant additional space.<br>
```
e.g.<br>
Input : 
                  ______
                 |     |
                 \/    |
        1 -> 2 -> 3 -> 4
```
Return the node corresponding to node 3. 

