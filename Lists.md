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

### 5-10. Scoped Reverse the Linked List
Reverse a linked list from position m to n. Do it in-place and in one-pass.<br>
e.g:<br>
Given 1->2->3->4->5->NULL, m = 2 and n = 4,<br>
return 1->4->3->2->5->NULL.<br>
```
Note:
Given m, n satisfy the following condition:
1 ≤ m ≤ n ≤ length of list.
Note 2:
Usually the version often seen in the interviews is reversing the whole linked list which is obviously an easier version of this question.
```

### 5-11. Insertion Sort of the Linked List
Sort a linked list using insertion sort.<br>
Insertion Sort Wiki has some details on Insertion Sort as well.
e.g.:<br>
Input : 1 -> 3 -> 2<br>
Return 1 -> 2 -> 3<br>


### 5-12. Partition List
Given a linked list and a value x, partition it such that all nodes less than x come before nodes greater than or equal to x.<br>
You should preserve the original relative order of the nodes in each of the two partitions.
e.g.<br>
Given 1->4->3->2->5->2 and x = 3,<br>
return 1->2->2->4->3->5.<br>


### 5-13. Remove N from the End of List
Given a linked list, remove the nth node from the end of list and return its head.<br>
e.g.<br>
Given linked list: 1->2->3->4->5, and n = 2.<br>
After removing the second node from the end, the linked list becomes 1->2->3->5.<br>
<br>
Note:<br>
* If n is greater than the size of the list, remove the first node of the list.<br>
Try doing it using constant additional space.<br>


### 5-14. Add Num in List
You are given two linked lists representing two non-negative numbers. The digits are stored in reverse order and each of their nodes contain a single digit. Add the two numbers and return it as a linked list.<br>
<br>
Input: (2 -> 4 -> 3) + (5 -> 6 -> 4)<br>
Output: 7 -> 0 -> 8<br>
<br>
    342 + 465 = 807<br>
Make sure there are no trailing zeros in the output list<br>
So, 7 -> 0 -> 8 -> 0 is not a valid response even though the value is still 807.

### 5-15. Remove Duplicates
Given a sorted linked list, delete all duplicates such that each element appear only once.<br>
e.g.<br>
Given 1->1->2, return 1->2.<br>
Given 1->1->2->3->3, return 1->2->3.<br>

### 5-16. Remove Duplicates 2
Given a sorted linked list, delete all nodes that have duplicate numbers, leaving only distinct numbers from the original list.<br>
<br>
e.g.<br>
Given 1->2->3->3->4->4->5, return 1->2->5.<br>
Given 1->1->1->2->3, return 2->3

### 5-17. Rotate List
Given a list, rotate the list to the right by k places, where k is non-negative.<br>
e.g.<br>
Given 1->2->3->4->5->NULL and k = 2,<br>
return 4->5->1->2->3->NULL.<br>


### 5-18.  Sort List
Sort a linked list in O(n log n) time using constant space complexity.<br>
e.g.<br>
Input : 1 -> 5 -> 4 -> 3<br>
Returned list : 1 -> 3 -> 4 -> 5<br>

