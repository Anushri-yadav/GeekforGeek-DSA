## 01. Is Sudoku Valid

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/is-sudoku-valid4820/1)

### Problem Description

**Task:** Given an incomplete Sudoku configuration in terms of a 9x9 2-D square matrix(mat[][]) the task to check if the current configuration is valid or not where a 0 represents an empty block.Note: Current valid configuration does not ensure validity of the final solved sudoku. Examples:Input: mat[][] = [
[3, 0, 6, 5, 0, 8, 4, 0, 0]
[5, 2, 0, 0, 0, 0, 0, 0, 0]
[0, 8, 7, 0, 0, 0, 0, 3, 1]
[0, 0, 3, 0, 1, 0, 0, 8, 0]
[9, 0, 0, 8, 6, 3, 0, 0, 5]
[0, 5, 0, 0, 9, 0, 6, 0, 0]
[1, 3, 0, 0, 0, 0, 2, 5, 0]
[0, 0, 0, 0, 0, 0, 0, 7, 4]
[0, 0, 5, 2, 0, 6, 3, 0, 0]
]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** It is not possible to have a proper sudoku.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 02:17:27
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean isValid(int mat[][]) {
         int n=mat.length;
      for(int i=0;i<n;i++){
        for(int j=0;j<n;j++){
            if(mat[i][j]==0) continue;
            if(!check(mat,i,j)) return false;
        }
      }
      return true;  
    }
    boolean check(int arr[][] ,int i,int j){
        int val=arr[i][j];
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

*Generated on: 30/11/2026, 02:17:48*