## 01. Easiest Solution 🚀 || Beginner friendly 🫡💪🏻 || C++ & Java

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/1s-surrounded-by-0s/1)

### Problem Description

**Task:** Given a binary matrix grid[][], find the total count of all cells containing 1 that are unable to move out of the grid through a path of adjacent 1s.Adjacency means you can only move in four directions: Up, Down, Left, and Right.Assume that the space immediately outside the grid is an open path. Any 1 located directly on the outer boundary of the grid (first row, last row, first column, or last column) can immediately step out, and any 1 connected to it can follow and also step out of the grid.Examples:Input: grid[][] = [[0, 0, 0, 0], [1, 0, 1, 0], [0, 1, 1, 0], [0, 0, 0, 0]]

#### Examples

##### Example 1

- **Output:**
```text
6
```
- **Explanation:** The highlighted cells represent the land cells.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 21:45:52
- **Status:** Correct
- **Marks:** 4

```java
class pair{
    int row;
    int col;
    pair(int row,int col){
        this.row=row;
        this.col=col;
    }
}
class Solution {
    public int cntOnes(int[][] grid) {
        int n=grid.length;
        int m=grid[0].length;
        Queue<pair> q=new LinkedList<>();
        for(int i=0;i<n;i++){
         for(int j=0;j<m;j++){
            if(grid[i][j]==1 && ((i==0 || i+1==n) || (j==0 || j+1==m))){
            grid[i][j]=-1;
            q.add(new pair(i,j));
            }    
         }
        }
        while(q.size()!=0){
            pair data=q.remove();
            if(data.row>0 && grid[data.row-1][data.col]==1){
                grid[data.row-1][data.col]=-1;
                q.add(new pair(data.row-1,data.col));
            }
            if(data.row<n-1 && grid[data.row+1][data.col]==1){
                grid[data.row+1][data.col]=-1;
                q.add(new pair(data.row+1,data.col));
            }
            if(data.col>0 && grid[data.row][data.col-1]==1){
                grid[data.row][data.col-1]=-1;
                q.add(new pair(data.row,data.col-1));
            }
            if(data.col<m-1 && grid[data.row][data.col+1]==1){
                grid[data.row][data.col+1]=-1;
                q.add(new pair(data.row,data.col+1));
            }
        }
        int count=0;
        for(int i=0;i<n;i++){
         for(int j=0;j<m;j++){
            if(grid[i][j]==1) count++;
         }
        }
        return count;
    }
};
```

*Generated on: 01/12/2026, 21:46:40*