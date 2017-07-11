### 3-1. Inplace Reverse a Sentence
You given a sentence of english words and spaces between them. 
1) no double spaces 
2) no empty words 
3) no spaces at the ends of a sentence
Reverse the string as the example.

Example: <br>
input "I wish you a merry Christmas" <br>
output "Christmas merry a you wish I" <br>

Constrains: O(1) additional memory

### 3-2. Common Characters
Write a function that takes two strings as arguments and returns a string containing only the characters found in both strings. Have them write 2 versions – one that is O(n) and one that is O(n^2).<br>
e.g. <br>
“I am a boy!”<br>
“You! don’t mind it”  → “imoy!”

### 3-3. Edit Distance
Given two strings, return boolean True/False, if they are only one edit apart. 
Edit can be insert/delete/update of only one character in the string. 
Eg: <br>
-True <br> 
xyz,xz <br>
xyz, xyk <br>
xy, xyz <br>
<br>
-False<br> 
xyz, xyz <br>
xyz,xzy <br>
x, xyz<br>

### 3-4. String Interleaved
String C is said to be interleaving of string A and B if it contains all the characters of A and B and the relative order of characters of both the string is preserved in C. 
Given three string A, B and C, write a function to check if third string is the interleaving of first and second string.<br>
e.g. <br>
A = xyz  B = abcd  C = xabyczd  → True<br>
A = bcc  B = bbca  C = bbcbcac → True<br>
A = bcc  B = bbca  C = bbbbcac  → False<br>

### 3-5. Longest Common Subsequence
A subsequence of a string S, is a set of characters that appear in the string in left-to-right order, but not necessarily consecutively.  A string of length n can have 2^n subsequences (including the null sequence and the entire array.)
Given two strings, write a function that returns the total number of characters in their Longest Common Subsequences (LCS). And print the LCS <br>
e.g <br>
ex1)<br>
s1 = ABCD<br>
s2 = AEBD<br>
LCS = ABD / 3<br>
ex2)<br>
s1 = AAACCGTGAGTTATTCGTTCTAGAA<br>
s2 = CACCCCTAAGGTACCTTTGGTTC<br>
LCS = ACCTAGTATTGTTC / 14<br>

### 3-6. Generate Interleaving Strings
Given two strings, print all the interleavings of the strings. <br>
e.g.  AB,XY ⇒ ABXY, AXBY, AXYB, XABY, XAYB, XYAB


### 3-7. String Permutation Tweak
Given a string, find all possible combinations of the upper 
and lower case of each Alphabet char, keep the none Alphabet char as it is.<br>
example1 s = "ab", return: "Ab", "ab", "aB", "AB"<br>
example2 s = "a1b", return: "A1b", "a1b", "a1B", "A1B"<br>

### 3-8. Grouping with Substring
Group a list of words so that the same group of words have a common substring, 
and this common substring is also in the word lists, <br>
e.g.<br> 
```
["cow","cold","an","co","can"] →  [["can "," an "], [" cow ","cold ","co"]]
["can", "cow", "cold"] →  [["can"], ["cow"], ["cold"]]
["c", "ca", "can"] →  [["c", "ca", "can"]]
```

### 3-9 Character Decoding
Write code to decode strings. <br>
For example, String str = "3[a2[bd]g4[ef]h]", the output should be <br> "abdbdgefefefefhabdbdgefefefefhabdbdgefefefefh". 

### 3-10. Generate by Swapping
GIven a string "str" and pair of "N" swapping indices, generate a lexicographically largest string. Swapping indices can be reused any number times. <br>
e.g. 1) <br>
String = "abdc" <br>
Indices: <br>
(1,4) <br>
(3,4) <br>
Answer: <br>
cdba, cbad, dbac,dbca <br>
​you should print only "dbca" which is lexicographically largest.<br>


### 3-11. Dictionary Words
Given an input string and a dictionary of words, find out if the input string can be segmented into a space-separated sequence of dictionary words. <br>
Ex: "bedbathandbeyond" would be "bed bath and beyond" which are all dictionary words.<br>



### 3-12. Shortest Substring
Given an input string "aabbccba", find the shortest substring from the alphabet "abc". <br>
In the above example, there are these substrings "aabbc", "aabbcc", "ccba" and "cba". 
However the shortest substring that contains all the characters in the alphabet is 
"cba", so "cba" must be the output. <br>
Output doesn’t need to maintain the ordering as in the alphabet. <br>
e.g.:<br> 
input = "abbcac", alphabet="abc" Output : shortest substring = "bca".

### 3-13. Wild Card
Write a basic Regex engine implementing the "." (any character) and "*" (previous rule, 0 to many). <br>
The function receives a string (letters only, no need for escaping) and a string pattern. <br>
It returns a bool whether the string matches the pattern. For example, the pattern "AB.*E" should match both "ABCDE" and "ABEEE".  


### 3-14. Shortest Unique Prefix
Find shortest unique prefix to represent each word in the list.<br>

e.g.<br>
Input: ['zebra', 'dog', 'duck', 'dove']<br>
Output: {z, dog, du, dov}<br>
where we can see that<br>
zebra = z<br>
dog = dog<br>
duck = du<br>
dove = dov<br>

### 3-15. Zigzag Text
The string "PAYPALISHIRING" is written in a zigzag pattern on a given number of rows like this: 
```
P.......A........H.......N
..A..P....L....S....I...I....G
....Y.........I........R
```
And then read line by line: PAHNAPLSIIGYIR<br>
Write the code that will take a string and make this conversion given a number of rows:<br>

convert("PAYPALISHIRING", 3) should return "PAHNAPLSIIGYIR"
e.g.2 : <br>
ABCD, 2 can be written as<br>
A....C<br>
...B....D<br>
and hence the answer would be ACBD.<br>


### 3-16. Longest Palindromic Subsequence
Given a string, find longest palindromic subsequence in this string.<br>
instr = 'agbdba' → 'abdba'

