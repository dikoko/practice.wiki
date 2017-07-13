### 7-1. Basic Graph Operations
- DFS (iterative, recursive)<br>
- BFS<br>
- Dijkstra<br>
- Bellman-ford<br>
- All Path<br>
- Connected Set<br>


### 7-2. Stock Share Graph
given a graph: example -> A company holds 10% of B company’s share, 
B company holds 5% of C company’s share, A company holds 2% of C company’s share, 
what percent of C company’s share does A company hold?


### 7-3. Path Finding
Given a 2D character array of size NxN. Find if there is a path from the cell 'R' to the cell 'T'. You can go left, right, up, down from a cell and you cannot pass through any cell marked with 'X'. 
```
Example input: 
X__R_X 
X_XXX_ 
______ 
_XX_XX 
XT__X_ 
Output: True
```

### 7-4. Room size check by a Robot
There is a robot in a room. The initial location of the robot is unknown. 
The shape or area of the room is unknown. 
You have a remote that could walk the robot into any of the four directions - up, left, down or right. 
Here is the move method: boolean move(int direction), direction: 0, 1, 2, 3. 
If the robot hits the wall, the method returns false. 
Otherwise returns true and the robot moves on to the direction given. 
Find out the area of the room. 
```
e.g. 
X 
XXX X 
XXXXX 
'X' marks the floor plan of the room. 
A room like such has an area of 10.
```

### 7-5. Guards in the Museum
A museum was represented by a square matrix that was filled with O, G, and W where O represented open space G represented guards, and W represented walls. Write a function that accepts the square matrix and returns another square matrix where all of the O's in the matrix are replaced with the number of how many spaces they are away from a guard, without being able to go through any walls.
```
WWWWWOW
WOOGOOW
OGOOOOO
WWOOOWW
WOOWGWW
```

### 7-6. Biggest Plus Sign in Graph
Finding biggest plus sign "+" in a sparse matrix(matrix with elements 0 and 1) 
For example, the biggest plus sign for following matrix is located at (2,2), with length 1 for each edge(Yes, each edge should have same length) 
```
0 0 1 0 0 1 0 
1 0 1 0 1 0 1 
1 1 1 1 1 1 1 
0 0 1 0 0 0 0 
0 0 0 0 0 0 0 
```
