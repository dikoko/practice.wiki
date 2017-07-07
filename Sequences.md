### 2-1. Stock Prices
Given predicted stock prices for next n days for a stock,<br>
find the maximum profit that can be made with a single buy-sell transaction.<br> 
If no profit can be made return 0. <br>
e.g<br>
[20, 40, 52, 15, 30, 50, 10, 25] -> 35 / buying at 15 and selling at 50 gives maximum profit.

### 2-2. Stock Prices K
Given predicted stock prices for next n days for a stock,<br>
find the maximum profit that can be made with K buy-sell transactions.<br> 
If no profit can be made return 0. <br>
e.g<br>
[20, 50, 70, 10, 40, 30, 10, 30] K=3

### 2-3. Maxsum Subarray
Given an array of n numbers, give an algorithm for finding a contiguous subsequence A(i)...A(j) for which the sum of elements is maximum. <br>
e.g. [-2, 11, -4, 13, -5, 2] -> 20 [11, -4, 13] <br>
 [1, -3, 4, -2, -1, 6] -> 7 [4, -2, -1, 6] <br>
 
### 2-4. Maxsum Subarray K
For a given array, find the subarray (containing at least k number) which has the largest sum.<br>
e.g.: <br>
nums1 =  [-4, -2, 1, -3], k = 2 --> -1 [-2, 1] <br>
nums2 =  [1, 1, 1, 1, 1, 1], k = 3 --> 6 [1, 1, 1, 1, 1, 1] <br>
Try to do it in O(n) time <br>

### 2-5. Nonnegative Subarray Sum
Given an array of 'nonnegative' integers and an integer T,
find whether there is a ‘continuous sequence’ of the array that sums up to exactly T. <br> 
e.g.)<br> 
[23, 5, 4, 7, 2, 11], 20 => [7, 2, 11]<br> 
[1, 3, 5, 23, 2], 8 => [3, 5]<br> 

### 2-6. Nonnegative Subset Sum
Given an array of nonnegative integers and a positive number X, 
determine if there exists a subset of the elements of array with sum equal to X. <br>
e.g. [3, 2, 7, 1] / 6 → True (3, 2, 1)<br>

### 2-7. Subset Sum K
Find all subsets of size K in an array that sum up to target T. The array may contains negative number.<br>
def combination_sum(nums, T, K)<br> 
Returns a list of subset numbers<br>
e.g. [3, 2, 7, 1] / T=6, K=3 / [1, 2, 3]<br>
e.g. [-3, 2, -1, 4, 5, 3, 7] / T=3, K=3 / [4, 2, -3], [7,-1,-3]<br>

### 2-8. Multi Subset Sum to 0
Determine if any 3 integers in an array sum to 0.<br>
Note: The following situation assumes that repetitions <br>
(i.e. can choose the same array element more than once. so the array [-5,1,10] contains a zero sum (-5-5+10) and so does [0] (0+0+0) )

### 2-9. Subset 2 Sum
Given an array of n elements. Find two elements in the array such that their sum is equal to given T<br>
[3, 2, 7, 1, 4], 7<br>

### 2-10. Subset2 Sum Close to Zero
Given an array with both positive and negative numbers, find the two elements such that their sum is closest to zero. <br>
i.e. [1, 60, -10, 70, -80, 85] => -80, 85<br>

### 2-11. Subset 3 Sum
Given an array of n elements. Find three elements in the array such that their sum is equal to given element T?<br>
[3, 2, 7, 1, 4] / 10 → [2,7,1]<br>
[1, 2, 3, 4]  / 10 -> False<br>

### 2-12. Maximum Index Difference
Given an array A[ ], find the maximum j - i such that A[j] > A[i]. <br>
e.g. [34, 8, 10, 3, 2, 80, 30, 33, 1] -> 6 (j = 7, i = 1)


### 2-13. Pattern Generating
Write a program to find pattern. <br>
0: 1 <br>
1: 11 <br>
2: 21 <br>
3: 1211 <br>
4: 111221 <br>
5: 312211 <br>
Iterate over the previous number, and find count for same number number. Append that count before number. <br>
e.g.,<br> 
If input = 4, function should return 111221.


### 2-14. Recursive Adjacent Pairs
Given a string “ABCCBCBA”, give an algorithm for recursively removing the adjacent characters if they are the same.<br>
e.g. ABCCBCBA -> ABBCBA -> ACBA

### 2-15. Segregate 0’s, 1’s and 2’s
Given an array A[ ] consisting of 0’s, 1’s and 2’s, give a algorithm for sorting A[ ]. 
The algorithm should put all 0’s first, then all 1’s second and finally all 2’s at the end. <br>
e.g. [0, 1, 1, 0, 1, 2, 1, 2, 0, 0, 0, 1] -> [0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2]

### 2-16. Shuffling an Array
Given an array of 2n integers in the following format a1 a2 a3 … an b1 b2 b3... bn. <br>
Shuffle the array to a1 b1 a2 b2 a3 b3 … an bn without any extra memory.

### 2-17. Find Duplicates (Negation)
Given an array of n elements which contains elements from 0 to n-1, 
with any of these numbers appearing any number of times. 
Find these repeating numbers in O(n) and using only constant memory space. 
Try to do it in one pass. <br>
e.g <br>
[4, 2, 0, 5, 2, 0, 1] -> [0, 2] <br>
[1, 2, 3, 0, 0, 1, 3, 6, 6,6] -> [0, 1, 3, 6]<br>

### 2-18. Missing Positive
Given an unsorted integer array, find the first missing positive integer.<br>
e.g.:<br>
[1,2,0] -> 3,<br>
[3,4,-1,1] -> 2,<br>
[-8, -7, -6] -> 1

### 2-19. Find Duplicates and Missing
You are given a read only array of n integers from 1 to n.
Each integer appears exactly once except A which appears twice and B which is missing.
Return A and B.<br>
Note: Your algorithm should have a linear runtime complexity. <br>
Could you implement it without using extra memory?<br>
Note that in your output A should precede B.<br>
e.g.:<br>
[3 1 2 5 3] -> [3, 4] <br>
A = 3, B = 4<br>
Your algorithm should run in O(n) time and use constant space.

### 2-20. Rearrange the Array
Gives an array of unsorted int (may have negative number), 
rearrange the array such that the num at the odd index 
is greater than the num at the even index. <br>
e.g. <br>
giving 5, 2, 3, 4, 1, one of the expected result is 1,4,2,5,3, <br>
please solve it in o(n) time, where n is the length of the array <br>


### 2-21. Remove Element
Given an array and a value, 
remove all the instances of that value in the array. 
Also return the number of elements left in the array after the operation.
It does not matter what is left beyond the expected length.<br>
e.g:<br>
[4, 1, 1, 2, 1, 3] and value is 1, -> [4, 2, 3]<br>
Try to do it in less than linear additional space complexity.

### 2-22. Remove Duplicates
Remove duplicates from Sorted Array.
Given a sorted array, remove the duplicates in place such that each element appears only once and return the new length.<br>
Note that even though we want you to return the new length, make sure to change the original array as well in place.<br>
Do not allocate extra space for another array, you must do this in place with constant memory.<br>
e.g:<br> 
[1,1,2] -> 2, [1,2]


### 2-23. Remove Duplicates from Sorted Array 2
Given a sorted array, remove the duplicates in place such that each element can appear at most twice and return the new length.<br>
Do not allocate extra space for another array, you must do this in place with constant memory.<br>
Note that even though we want you to return the new length, make sure to change the original array as well in place.<br>
e.g.<br>
[1,1,1,2] -> 3, [1,1,2]

### 2-24. Diff K
Given an array A of sorted integers and another non negative integer k, <br>
find if there exists 2 indices i and j such that A[i] - A[j] = k, i != j.<br>
e.g.<br>
A : [1 3 5] / k : 4 --> True<br>
Try doing this in less than linear space complexity.


### 2-25. Diff K 2
Given an array A of integers and another non negative integer k, <br>
find if there exists 2 indices i and j such that A[i] - A[j] = k, i != j.<br>
e.g.<br>
A : [1 5 3] / k : 2 --> True

### 2-26. Transform an Array
Given an array of elements, convert it into an array such that A < B > C < D >E < F <br>
e.g. [1, 3, 2, 5, 4, 6]

### 2-27. Longest substring of the same half sums
Find length of longest substring of a given string of digits, <br>
such that sum of digits in the first half and second half of the substring is same.<br>
e.g. “142124” -> 6, “9430723” -> 4

### 2-28. Print Diamond
Given an ODD number, print diamond pattern of stars recursively.<br>
n = 5, Diamond shape is as follows:<br>
```  
  *
 ***
*****
 ***
  *
```

### 2-29. Find the Number Occurring an Odd Number of Times
Given an array of positive integers, all numbers occur an even number of times except one number which occurs an odd number of times. Find the number O(n) time & constant space.<br>
e.g. [1, 2, 3, 2, 3, 1, 3] -> 3

### 2-30. Alternative Sort
Given an unsorted array, sort it in such a way that the first 
element is the largest value, the second element is the smallest, 
the third element is the second largest element and so on. <br>
[2, 4, 3, 5, 1] -> [5, 1, 4, 2, 3] <br>
Can you do it without using extra space?

### 2-31. Same Sum Split
Given an array of integers greater than zero, 
find if it is possible to split it in two (without reordering the elements), 
such that the sum of the two resulting arrays is the same. 
Print the resulting arrays.<br>
[1,2,3,4,5,6,21], → [1,2,3,4,5,6][21] <br>
[1,90, 50, 30, 5, 3, 2, 1 ], → [1,90][50,30,5,3,2,1]<br>
[1, 50, 900, 1000 ] → none 

### 2-32. Longest Increasing Subsequence
Given an array find longest increasing subsequence in this array.<br>
e.g.<br>
[3, 4, -1, 0, 6, 2, 3] → [3, 4, -1, 0, 6, 2, 3]   size 4 <br>
[2, 5, 1, 8, 3] → [2, 5, 1, 8, 3]  size 3<br>


### 2-33. Longest Bitonic Subsequence
Find longest bitonic subsequence in given array. Bitonic subsequence first increases then decreases.<br>
nums = [2, -1, 4, 3, 5, -1, 3, 2] → longest bitonic subsequence: 2, 3, 5, 3, 2 → 5<br>


### 2-34. Minimum Jump to Reach End [1]
Each cell value means the number of steps you can jump. Find the minimum number of steps to reach end.
e.g. nums = [2, 3, 1, 1, 2, 4, 2, 0, 1, 1] → 4 steps : 0, 1, 4, 5, 9


### 2-35. Coin Game
There are N coins (Assume N is even) in a line. Two players take turns to take a coin from one of the ends of the line until there are no more coins left. The player with the larger amount of money wins. Assume that you go first.<br>
Write a program which computes the maximum amount of money you can win.<br>
```
e.g.
suppose that there are 4 coins which have value
1 2 3 4
now you are first so you pick 4
then in next term
next person picks 3 then
you pick 2 and
then next person picks 1
so total of your money is 4 + 2 = 6
next/opposite person will get 1 + 3 = 4
so maximum amount of value you can get is 6
```

### 2-36. Height Order
You are given the following :
A positive number N<br>
Heights : A list of heights of N persons standing in a queue.<br>
Infronts : A list of numbers corresponding to each person (P) that gives the number of persons who are taller than P and standing in front of P<br>
You need to return list of actual order of person’s height. Consider that heights will be unique.<br>
```
e.g.
Input : 
Heights: [5, 3, 2, 6, 1, 4]
InFronts: [0, 1, 2, 0, 3, 2]
Output : 
actual order is: 5 3 2 1 6 4 
```
So, you can see that for the person with height 5, there is no one taller than him who is in front of him, and hence Infronts has 0 for him.<br>
For person with height 3, there is 1 person ( Height : 5 ) in front of him who is taller than him.
You can do similar inference for other people in the list.

### 2-37. Sliding Max
A long array A[] is given to you. There is a sliding window of size w which is moving from the very left of the array to the very right. You can only see the w numbers in the window. Each time the sliding window moves rightwards by one position.
```
e.g:
The array is [1 3 -1 -3 5 3 6 7], and w is 3.
Window position	Max	 
[1 3 -1] -3 5 3 6 7	3
1 [3 -1 -3] 5 3 6 7	3
1 3 [-1 -3 5] 3 6 7	5
1 3 -1 [-3 5 3] 6 7	5
1 3 -1 -3 [5 3 6] 7	6
1 3 -1 -3 5 [3 6 7]	7
Input: A long array A[], and a window width w
Output: An array B[], B[i] is the maximum value of from A[i] to A[i+w-1]
Requirement: Find a good optimal way to get B[i]
```
Note: If w > length of the array, return 1 element with the max of the array.

### 2-38. Coin Change Problem
Give an infinite supply of coins of N different denominations (values), (V1, V2, … , VN). <br>
Find the minimum number of coins that sum up to a number S. <br>
e.g.<br>
- Coins = [1, 2, 5, 10, 20, 50] / S=65 → 3 (50+10+5)<br>
- Coins = [1, 2, 5, 10, 12, 20, 50] / S=65 → 3 (50+10+5)<br>
- Coins = [1, 5, 6, 9] / S=11 → 2 (6+5)

### 2-39. Container
Given n non-negative integers a1, a2, ..., an,<br>
where each represents a point at coordinate (i, ai).<br>
'n' vertical lines are drawn such that the two endpoints of line i is at (i, ai) and (i, 0).<br>
<br>
Find two lines, which together with x-axis forms a container, <br>
such that the container contains the most water.<br>

Your program should return an integer which corresponds to the maximum area of water that can be contained ( Yes, we know maximum area instead of maximum volume sounds weird. But this is 2D plane we are working with for simplicity ).<br>
Note: You may not slant the container.
```
e.g.
Input : [1, 5, 4, 3]
Output : 6
5 and 3 are distance 2 apart. So size of the base = 2. 
Height of container = min(5, 3) = 3. 
So total area = 3 * 2 = 6
```


### 2-40. Bulbs
N light bulbs are connected by a wire. Each bulb has a switch associated with it, however due to faulty wiring, a switch also changes the state of all the bulbs to the right of current bulb. Given an initial state of all bulbs, find the minimum number of switches you have to press to turn on all the bulbs. You can press the same switch multiple times.
Note : 0 represents the bulb is off and 1 represents the bulb is on.
```
e.g:
Input : [0 1 0 1]
Return : 4
	press switch 0 : [1 0 1 0]
	press switch 1 : [1 1 0 1]
	press switch 2 : [1 1 1 0]
	press switch 3 : [1 1 1 1]
```

### 2-41. Minimal Task Sequence
Given a task sequence tasks such as ABBABBC, and an integer k, which is the cool down time between two same tasks. Assume the execution for each individual task is 1 unit. 
rearrange the task sequence such that the execution time is minimal. 
```
e.g. 
S = AAABBBCCC, K = 3 
Result: ABC_ABC_ABC (all 'A's are 3 distance apart, similarly with B's and C's), thus return 11 
S = AAABC, K=2 
Result: ABCA__A, thus return 7 
S = AAADBBCC, K = 2: 
Result: ABCABCDA, thus return 8 
```

### 2-42. TV Time
There's a room with a TV and people are coming in and out to watch it. The TV is on only when there's at least a person in the room. 
For each person that comes in, we record the start and end time. We want to know for how long the TV has been on. In other words: 
Given a list of arrays of time intervals, write a function that calculates the total amount of time covered by the intervals. 
```
e.g. 
input = [(1,4), (2,3)] 
> 3 
input = [(4,6), (1,2)] 
> 3 
input = [(1,4), (6,8), (2,4), (7,9), (10, 15)]
> 11
```

### 2-43. With a given string,<br>
- permutations of all characters : e.g. abc => abc, bac, acb, cab, bca, cba (anagrams)
- permutation k
- repetitive permutation k
- combination k
- repetitive combination k

### 2-44. Digit-Letter Replace
Given a mapping from digits to list of letters and a string of digits of arbitrary length determine all possible ways to replace the digits with letters. 
```
Input Mapping = { 
'1' → ['A', 'B', 'C'], 
'2' → ['D', 'E', 'F'], 
... 
} 

Avg length of map values - N 
Input String = “12” - K 
Expected Output = [“AD”, “AE”, “AF”, “BD”, “BE”, “BF”, “CD”, “CE”, “CF”]
```

### 2-45. Dearangement
A "derangement" of a sequence is a permutation where no element appears in its original position. For example ECABD is a derangement of ABCDE, given a string, may contain duplicate char, please out put all the derangement 

### 2-46. Character Encoding
Given: <br>
a encoded to 1 <br>
b encoded to 2 <br>
.... <br>
z encoded to 26 <br>
<br>
You can translate a number to a string: <br>
'123' can be translated to 'abc' <br>
but also can be translated to 'aw','lc' which gives 3 total translations <br>
'12' can be translated to 'ab' and 'l' -> 2 translations <br>
<br>
Write a function to get the number of valid combinations from a number like '123123123'<br>

### 2-47. Calculator
You have a string of numbers, i.e. 123. You can insert a + or - sign in front of every number, or you can leave it empty. Find all of the different possibilities, make the calculation and return the sum. <br>
e.g.<br>
+1+2+3 = 6 <br>
+12+3 = 15 <br>
+123 = 123 <br>
+1+23 = 24 <br>
... <br>
-1-2-3 = 6 <br>
... <br>
Return the sum of all the results.<br>

### 2-48 Lottery Number
Find out if the given string forms a valid lottery number. <br>
- A valid lottery number contains 7 unique digits between 1 and 59. <br>
e.g. <br>
4938532894754 (True) -> 49 38 53 28 9 47 54 <br>
1634616512 (True) -> 1 6 34 6 16 51 2 <br>
1122334 (False) <br>

### 2-49. IP Address Parsing
Given a string containing only digits, <br>
restore it by returning all possible valid IP address combinations.<br>
A valid IP address must be in the form of A.B.C.D, where A,B,C and D are numbers from 0-255. The numbers cannot be 0 prefixed unless they are 0.<br>
```
e.g.:
Given “25525511135”,
-> [“255.255.11.135”, “255.255.111.35”]. 
(Make sure the returned strings are sorted in order)
```

### 2-50. Colorful Number
Given Number N find if its COLORFUL number or not.<br>
COLORFUL number:
A number can be broken into different contiguous sub-subsequence parts. 
Suppose, a number 3245 can be broken into parts like 3 2 4 5 32 24 45 324 245 3245. 
And this number is a COLORFUL number, 
since product of every digit of a contiguous subsequence is different
```
e.g.
N = 23
2 3 23
2 -> 2
3 -> 3
23 -> 6
this number is a COLORFUL number since product of every digit of a sub-sequence are different. 
Output : True
```

### 2-51. Permutation Sequence
The set [1,2,3,…,n] contains a total of n! unique permutations.<br>
By listing and labeling all of the permutations in order,<br>
We get the following sequence (ie, for n = 3 ) :<br>
(1)"123”, (2)"132", (3)"213", (4)"231", (5)"312", (6)"321"<br>
Given n and k, return the kth permutation sequence.<br>
<br>
For example, given n = 3, k = 4, ans = "231"<br>

### 2-52. Horses and Stables
You are given a sequence of black and white horses, and a set of K stables numbered 1 to K. You have to accommodate the horses into the stables in such a way that the following conditions are satisfied:<br>
<br>
You fill the horses into the stables preserving the relative order of horses. For instance, you cannot put horse 1 into stable 2 and horse 2 into stable 1. You have to preserve the ordering of the horses.
No stable should be empty and no horse should be left unaccommodated.
Take the product (number of white horses * number of black horses) for each stable and take the sum of all these products. This value should be the minimum among all possible accommodation arrangements<br>
```
e.g.
Input: {WWWB} , K = 2
Output: 0

We have 3 choices {W, WWB}, {WW, WB}, {WWW, B}
for first choice we will get 1*0 + 2*1 = 2.
for second choice we will get 2*0 + 1*1 = 1.
for third choice we will get 3*0 + 0*1 = 0.
Of the 3 choices, the third choice is the best option. 
```

### 2-53. Weighted Meeting Plan
Given a series of meetings, how to schedule them. 
Cannot attend more than a meeting at the same time. 
Goal is to find maximum weight subset of mutually non-overlap meetings.
```
class Meeting:
def __init__(self):
	self.startTime
	self.endTime
	self.weight
e.g.
M1:  (1, 2, 50) 
M2:  (3, 5, 20)
M3:  (6, 19, 100)
M4:  (2, 100, 200)
Output: The maximum profit is 250.
```

### 2-54. Diagonal Matrix
Give a N*N square matrix, return an array of its anti-diagonals. Look at the example for more details.
```
Input: 	
1 2 3
4 5 6
7 8 9
Return the following :
[ 
  [1],
  [2, 4],
  [3, 5, 7],
  [6, 8],
  [9]
]

Input : 
1 2
3 4

Return the following  : 
[
  [1],
  [2, 3],
  [4]
]
```

