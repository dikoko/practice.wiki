### 4-1. Find Pivot in Rotated Sorted Array
Consider an array of distinct numbers sorted in increasing order. <br>
The array has been rotated (anti-clockwise) k number of times. <br>
Given such an array, find the value of k.<br>
e.g. <br>
[15, 18, 2, 3, 6, 12] → 2<br>
[7, 9, 11, 12, 5] → 4<br>
[7, 9, 11, 12, 15] → 0<br>

### 4-2. A Pair with a Given Sum in Sorted and Rotated Array.
Given an array that is sorted and then rotated around an unknown point. <br>
Find if array has a pair with given sum ‘X’. <br>
It may be assumed that all elements in array are distinct. O(n)<br>
e.g.<br>
[11, 15, 6, 8, 9, 10], x = 16 → True, (6, 10)<br>
[11, 15, 26, 38, 9, 10], x = 35 → True (26, 9)<br>
[11, 15, 26, 38, 9, 10], x = 45 → False <br>

### 4-3. Rotated Array Search
Given a sorted array of n integers that has been rotated an unknown number of times,<br>
give a O(logn) algorithm that finds an element in the array.<br>
[15, 16, 19, 20, 25, 1, 3, 4, 5, 7, 10, 14] / 5 → 8 (the index of the 5 in the array)<br>
Can it be done in one scan? (find pivot point and search same time)<br>
[5, 6, 7, 8, 9, 10, 1, 2, 3] / 3 → 8<br>
[5, 6, 7, 8, 9, 10, 1, 2, 3] / 30 → -1<br>
[30, 40, 50, 10, 20] / 10 → 3<br>

### 4-4. Find a Rotation Point
I want to learn some big words so people think I'm smart. <br>
I opened up a dictionary to a page in the middle and started flipping through, looking for words I didn't know. I put each word I didn't know at increasing indices in a huge array I created in memory. When I reached the end of the dictionary, I started from the beginning and did the same thing until I reached the page I started at. <br>

Now I have an array of words that are mostly alphabetical, except they start somewhere in the middle of the alphabet, reach the end, and then start from the beginning of the alphabet. In other words, this is an alphabetically ordered array that has been "rotated." <br>
<br>
```
words = [ "ptolemaic", 
"retrograde", 
"supplant", 
"undulate", 
"xenoepist", 
"asymptote", 
"babka", 
"banoffee", 
"engender", 
"karpatka", 
"othellolagkage" ]
```
Write a function for finding the index of the "rotation point," which is where I started working from the beginning of the dictionary. This array is huge (there are lots of words I don't know) so we want to be efficient here.

### 4-5. Finding a Peak Point 
Let A be an array of n distinct integers. <br>
Suppose A has the following property: <br>
there exists an index 1 <= k <= n such that A[1],...,A[k] is an increasing sequence <br>
and A[k+1],...,A[n] is a decreasing sequence.<br>
Design and analyze an efficient algorithm for finding k.<br>
[1, 3, 8, 7, 5, 4, 2]  → 3<br>
[1, 2, 3, 4, 5, 6, 7]  → 7<br>
[7, 6, 5, 4, 3, 2, 1] → 1<br>

### 4-6. Finding a Peak Point 2 - Monotonic Increasing Function
Let us assume that the given array is sorted<br> 
but starts with negative numbers and ends with positive numbers.<br>
In this array, find the starting index of the positive numbers.<br>
Assume that we know the length of the input array. <br>
Design a O(log n) algorithm<br>
[-4, -3, 0, 1, 2, 4, 6, 7, 8] → 3<br>
[-6, -4, -3, -2, 0, 1] → 5<br>
[-6, -4, -3, -2] → -1<br>
[1, 2, 3, 4] → 0<br>




