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

