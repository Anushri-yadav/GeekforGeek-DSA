## 01. Java | BFS | Graph | 300% Accuracy | You won't regret Babygirl!

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/rotten-oranges2536/1)

### Problem Description

**Task:** Given a matrix mat[][], where each cell in the matrix can have values 0, 1 or 2 which has the following meaning:0 : Empty cell1 : Cell have fresh oranges2 : Cell have rotten orangesDetermine the minimum time required so that all the oranges become rotten. A rotten orange at index (i, j) can rot other fresh orange at indexes (i-1, j), (i+1, j), (i, j-1), (i, j+1) (up, down, left and right) in a unit time.Note: If it is impossible to rot every orange then simply return -1.Examples:Input: mat[][] = [[2, 1, 0, 2, 1], [1, 0, 1, 2, 1], [1, 0, 0, 2, 1]]

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** Oranges at positions (0,0), (0,3), (1,3), and (2,3) rot some fresh oranges,but the fresh orange at (2,0) can never be reached, so not all oranges can rot.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 18:44:28
- **Status:** Correct
- **Marks:** 4

```java
class Triplet{
int row;
int col;
int time;
Triplet(int row,int col,int time){
    this.row=row;
    this.col=col;
    this.time=time;
}
}
class Solution {
public int orangesRot(int[][] grid) {
    Queue<Triplet> q=new LinkedList<>();
       for(int i=0;i<grid.length;i++){
        for(int j=0;j<grid[i].length;j++){
           if(grid[i][j]==2) q.add(new Triplet(i,j,0));
        }
       }
       int max=0;
       while(q.size()!=0){
        Triplet data=q.remove();
        max=Math.max(max,data.time);
        if(data.row>0 && grid[data.row-1][data.col]==1){
            grid[data.row-1][data.col]=2;
            q.add(new Triplet(data.row-1,data.col,data.time+1));
        }
        if(data.row<grid.length-1 && grid[data.row+1][data.col]==1){
            grid[data.row+1][data.col]=2;
            q.add(new Triplet(data.row+1,data.col,data.time+1));
        }
        if(data.col>0 && grid[data.row][data.col-1]==1){
            grid[data.row][data.col-1]=2;
            q.add(new Triplet(data.row,data.col-1,data.time+1));
        }
        if(data.col<grid[0].length-1 && grid[data.row][data.col+1]==1){
            grid[data.row][data.col+1]=2;
            q.add(new Triplet(data.row,data.col+1,data.time+1));
        }
       }
      for(int i=0;i<grid.length;i++){
        for(int j=0;j<grid[i].length;j++){
           if(grid[i][j]==1) return -1;
        }
       }
       return max;
    }
    }
```

*Generated on: 01/12/2026, 18:44:59*