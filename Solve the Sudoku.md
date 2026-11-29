## 01. Solve the Sudoku

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/solve-the-sudoku-1587115621/1)

### Problem Description

**Task:** Given a 9*9 matrix mat[][] representing an incomplete Sudoku puzzle. Each cell contains a digit from 0 to 9, where 0 represents an empty cell and non-zero digits represent fixed values. Fill the empty cells to complete the puzzle. It is guaranteed that the puzzle has exactly one valid solution.A valid Sudoku solution must satisfy the following conditions:Each digit from 1 to 9 appears exactly once in every row.Each digit from 1 to 9 appears exactly once in every column.Each digit from 1 to 9 appears exactly once in each of the nine 3*3 subgrids.Examples:Input: mat[][] =

#### Examples

##### Example 1

- **Output:**
```text
Explanation: Each row, column and 3 x 3 box of the output matrix contains unique numbers.
```
- **Explanation:** Each row, column and 3 x 3 box of the output matrix contains unique numbers.Input: mat[][] =

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(9 ^ (n * n))
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 03:39:47
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    public void solveSudoku(int[][] mat) {
         int n=mat.length;
        tour(0,0,mat);
    }
    boolean tour(int i,int j,int[][] arr){
        if(i == arr.length) return true;
        if(j == arr.length) return tour(i+1,0,arr);
        if(arr[i][j] != 0) return tour(i,j+1,arr);
       for(int data = 1; data <= 9; data++) {
    if(check(data, arr, i, j)) {
        arr[i][j] = data;
        if(tour(i,j+1,arr)) return true;
        arr[i][j] = 0;
    }
}
return false;
    }
     boolean check(int val,int arr[][] ,int i,int j){
        int row=i;
        int col=0;
        while(col<arr.length){
            if(col!=j &&val==arr[row][col]) return false;
            col++;
        }
        row=0;
        col=j;
        while(row<arr.length){
            if(row!=i &&val==arr[row][col]) return false;
            row++;
        }
        if(i>=3) row=i-(i%3);
        else row=0;
        if(j>=3) col=j-(j%3);
        else col=0;
        for(int k=row;k<row+3;k++){
        for(int p=col;p<col+3;p++){
            if((k!=i || p!=j) && val==arr[k][p]) return false;
        }
        }
        return true;
    }
}
```

*Generated on: 30/11/2026, 03:40:12*