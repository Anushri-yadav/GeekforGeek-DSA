## 01. Intuition

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-path-in-a-binary-maze-1655453161/1)

### Problem Description

**Task:** Given a binary matrix mat[][] containing values 0 and 1, and a source cell src[] and destination cell dest[], find the minimum number of steps required to reach the destination cell from the source cell. From any cell, you can move to its adjacent cells in the up, down, left, and right directions.1 represents a traversable cell.0 represents a blocked cell that cannot be visited.If the destination cannot be reached from the source, return -1.Examples:Input: mat[][] = [[1, 1, 1, 1], [1, 1, 0, 1], [1, 1, 1, 1], [1, 1, 0, 0], [1, 0, 0, 1]], src[] = [0, 1], dest[] = [2, 2]

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** From (0,0), the destination (3,4) cannot be reached because all possible paths are blocked by 0 cells, so no valid route exists.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 00:10:00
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
    public int shortestPath(int[][] grid, int[] src, int[] dest) {
        int n=grid.length;
       int m=grid[0].length;
       Queue<Triplet> q=new LinkedList<>(); 
       if(grid[dest[0]][dest[1]]!=1 ||grid[src[0]][src[1]]!=1) return -1;
       if(src[0]==dest[0] &&src[1]==dest[1]) return 0;
       for(int i=0;i<n;i++){
        for(int j=0;j<m;j++){
           if(grid[i][j]==1) grid[i][j]=-1; 
        }
        }
       q.add(new Triplet(src[0],src[1],0));
       while(q.size()!=0){
        Triplet data=q.remove();
        if(data.row>0 && grid[data.row-1][data.col]==-1){
        grid[data.row-1][data.col]=data.dis+1;
        q.add(new Triplet(data.row-1,data.col,data.dis+1));
    }
    if(data.row<grid.length-1 && grid[data.row+1][data.col]==-1){
        grid[data.row+1][data.col]=data.dis+1;
        q.add(new Triplet(data.row+1,data.col,data.dis+1));
    }
    if(data.col>0 && grid[data.row][data.col-1]==-1){
        grid[data.row][data.col-1]=data.dis+1;
        q.add(new Triplet(data.row,data.col-1,data.dis+1));
    }
    if(data.col<grid[0].length-1 && grid[data.row][data.col+1]==-1){
        grid[data.row][data.col+1]=data.dis+1;
        q.add(new Triplet(data.row,data.col+1,data.dis+1));
    }
       }
       if(grid[dest[0]][dest[1]]==-1) return -1;
       return grid[dest[0]][dest[1]];
    }
};
```

*Generated on: 02/12/2026, 00:10:27*