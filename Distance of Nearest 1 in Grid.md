## 01. Distance of Nearest 1 in Grid

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/distance-of-nearest-cell-having-1-1587115620/1)

### Problem Description

**Task:** Given a binary grid[][], where each cell contains either 0 or 1, find the distance of the nearest 1 for every cell in the grid.The distance between two cells (i_1, j_1) and (i_2, j_2) is calculated as |i_1 - i_2| + |j_1 - j_2|_. You need to return a matrix of the same size, where each cell (i, j) contains the minimum distance from grid[i][j] to the nearest cell having value 1.Note: It is guaranteed that there is at least one cell with value 1 in the grid.ExamplesInput: grid[][] = [[0, 1, 1, 0], [1, 1, 0, 0], [0, 0, 1, 1]]

#### Examples

##### Example 1

- **Output:**
```text
[[1, 0, 0, 1], [0, 0, 1, 1], [1, 1, 0, 0]]
```
- **Explanation:** The grid is - - 0's at (0,0), (0,3), (1,2), (1,3), (2,0) and (2,1) are at a distance of 1 from 1's at (0,1), (0,2), (0,2), (2,3), (1,0) and (1,1) respectively.

##### Example 2

- **Input:**
```text
grid[][] = [[1, 0, 1], [1, 1, 0], [1, 0, 0]]
```
- **Output:**
```text
[[0, 1, 0], [0, 0, 1], [0, 1, 2]]
```
- **Explanation:** The grid is - - 0's at (0,1), (1,2), (2,1) and (2,2) are at a distance of 1, 1, 1 and 2 from 1's at (0,0), (0,2), (2,0) and (1,1) respectively.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 23:19:35
- **Status:** Correct
- **Marks:** 4

```java
class Triplet{
   int row;
   int col;
   int dis;
   Triplet(int row,int col,int dis){
       this.row=row;
       this.col=col;
       this.dis=dis;
   }
}
class Solution {
    public ArrayList<ArrayList<Integer>> nearest(int[][] grid) {
    Queue<Triplet> q=new LinkedList<>();
    int n=grid.length;
    int m=grid[0].length;
    for(int i=0;i<n;i++){
        for(int j=0;j<m;j++){
           if(grid[i][j]==1){
            q.add(new Triplet(i,j,0));
               grid[i][j]=-1;
           }
        }
    }
    while(q.size()!=0){
    Triplet data=q.remove();
    if(data.row>0 && grid[data.row-1][data.col]==0){
        grid[data.row-1][data.col]=data.dis+1;
        q.add(new Triplet(data.row-1,data.col,data.dis+1));
    }
    if(data.row<grid.length-1 && grid[data.row+1][data.col]==0){
        grid[data.row+1][data.col]=data.dis+1;
        q.add(new Triplet(data.row+1,data.col,data.dis+1));
    }
    if(data.col>0 && grid[data.row][data.col-1]==0){
        grid[data.row][data.col-1]=data.dis+1;
        q.add(new Triplet(data.row,data.col-1,data.dis+1));
    }
    if(data.col<grid[0].length-1 && grid[data.row][data.col+1]==0){
        grid[data.row][data.col+1]=data.dis+1;
        q.add(new Triplet(data.row,data.col+1,data.dis+1));
    }
     }
     ArrayList<ArrayList<Integer>> list=new ArrayList<>();
    for(int i=0;i<grid.length;i++){
        ArrayList<Integer> temp=new ArrayList<>();
      for(int j=0;j<grid[i].length;j++){
         if(grid[i][j]==-1) grid[i][j]=0;
         temp.add(grid[i][j]);
      }
      list.add(new ArrayList<>(temp));
     }
     return list;
    }
    }
```

*Generated on: 01/12/2026, 23:20:02*