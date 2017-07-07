
### 1-01. Prime Numbers
Given a number N, find all prime numbers equal or less than N.

### 1-02. Prime Factors
Given a number N, return the prime factor multiplication.<br>
_e.g. 90 = 2\*3\*3\*5  -> [2, 3, 3, 5]_

### 1-03. GCD
Given a, b. Find the GCD (Greatest Common Divisor) of them.
Please give both recursive and iterative solutions.

### 1-04. Fibonacci Generator
Given N, find all fibonacci numbers equal or less than N

### 1-05. Total Number of Digits
Given an integer N, count all non-negative integers equal or less than N in which digit 3 is appearing.<br>
_e.g. N = 30 -> 4 (3, 13, 23, 30)_

### 1-06. N-th Number with the Removal of Digit 9
Find the N-th number without considering any number containing digit 9 like 9, 19, 29, 91, 92, ...
_e.g. new_number(8) = 8, new_number(9) = 10_

### 1-07. Power Form
Given a positive integer which fits in a 32bit signed integer,<br>
Find if it can be expressed as A^P where P > 1 and A > 0. (A and P are both integers)<br>
_e.g. 2562890625 → True, 15^8_

### 1-08. Stepping Number
Given both positive integer M and N (M < N), find all stepping numbers in range M to N. <br>
A number is called a stepping number if the adjacent digits have a only one difference.
_e.g. 234 or 232 is a stepping number but 346 is not a stepping number._

### 1-09. Goldbach Conjecture
Given an even number which is greater than 2, <br>
find 2 prime numbers whose sum will be equal to the even number.
The solution will always exists according to the Goldbach's conjecture.
_e.g. 4 → [2, 2]_ <br>
If there are more than one solutions, return the lexicographically smaller solution. If [a, b] is one solution with a <= b, and [c,d] is another solution with c <= d, then [a, b] < [c, d] If a < c OR a==c AND b < d. 

### 1-10. Number of 1 Bits
Give a function that takes an unsigned integer and returns the number of 1 bits. <br>
_e.g. 11 (0b1011) -> 3_

### 1-11. Binary Representation
Given a positive integer N, <br>
find the number of integers which are equal or less than N,<br>
whose binary representation doesn't have consecutive 1s. <br>
_e.g. 4 -> 4 (0, 1, 2, 4)_

### 1-12. Check Fibonacci
Given an array, Find a subset array with Fibonacci numbers. <br>
_e.g. [4,2,8,5,20,1,40,13,23] → [2,5,1,8,13]_

### 1-13. Sorted Squares
Given a sorted array of integers (including negatives), <br>
return a sorted array of squares of those integers. <br>
_e.g. [-6, -4, 1, 2, 3 ,5] → [1, 4, 9, 16, 25, 36]_

### 1-14. K-th Largest Value
Given an unsorted array, Find the k-th largest number from the array.<br>
_e.g. [4, 2, 5, 3, 9, 1] / 0 → 9_

### 1-15. Reverse Bits
Reverse bits of a 32 bit unsigned integer.<br>
e.g. x = 3, <br>
00000000000000000000000000000011 <br>
→ 11000000000000000000000000000000 (3221225472)

### 1-16. Version Numbers
Compare two version numbers version1 and version2. <br>
If version1 > version2 return 1, <br>
If version1 < version2 return -1, <br>
otherwise return 0. <br>
You may assume that the version strings are non-empty and contain only digits and the . character.
The . character does not represent a decimal point and is used to separate number sequences.
e.g.
0.1 < 1.1 < 1.2 < 1.13 < 1.13.4
1.0 == 1

### 1-17. Graycode
The gray code is a binary numeral system where two successive values differ in only one bit.
Given a non-negative integer n representing the total number of bits in the code, print the sequence of gray code. A gray code sequence must begin with 0.<br>
For example, given n = 2, return [0,1,3,2]. Its gray code sequence is:<br>
00 - 0<br>
01 - 1<br>
11 - 3<br>
10 - 2<br>

### 1-18. Factorial Trailing Zeros
Given an integer n, return the number of trailing zeroes in n!.
Note: Your solution should be in logarithmic time complexity.
e.g. :<br>
n = 5<br>
n! = 120<br> 
Number of trailing zeros = 1<br>

### 1-19. Excel Number
Given a positive integer, return its corresponding column title as appear in an Excel sheet.<br>
e.g:
    1 -> A<br>
    2 -> B<br>
    3 -> C<br>
    ...<br>
    26 -> Z<br>
    27 -> AA<br>
    28 -> AB<br>
    980089 -> BCSUS<br>


### 1-20. Excel Number 2
Given a column title as appears in an Excel sheet, return its corresponding column number.<br>
e.g.:<br>
    A -> 1<br>
    B -> 2<br>
    C -> 3<br>
    ...<br>
    Z -> 26<br>
    AA -> 27<br>
    AB -> 28<br>
    ...<br>
    BCSUS → 980089<br>


 