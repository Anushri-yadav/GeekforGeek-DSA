## 01. N-Queen Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/n-queen-problem0315/1)

### Problem Description

**Task:** The N-Queens puzzle is the problem of placing N queens on an N * N chessboard such that no two queens attack each other. Two queens attack each other if they are placed in the same row, the same column, or the same diagonal.
Given an integer n representing the number of queens, find all distinct solutions to this puzzle. Each solution should be represented as an array of size n, where the ith element (1-based indexing) denotes the column position of the queen placed in the ith row.

> **Note:** You may return the solutions in any order.

#### Examples

##### Example 1

- **Input:**
```text
n = 1
```
- **Output:**
```text
[1]
```
- **Explanation:** Only one queen can be placed in the single cell available.

##### Example 2

- **Input:**
```text
n = 4
```
- **Output:**
```text
[[2, 4, 1, 3], [3, 1, 4, 2]]
```
- **Explanation:** There are 2 possible solutions for n = 4.

##### Example 3

- **Input:**
```text
n = 3
```
- **Output:**
```text
[]
```
- **Explanation:** There are no possible solutions for n = 3.

#### Constraints

- **1.** `1 ≤ n ≤ 10`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n!)
- **Expected Auxiliary Space Complexity:** O(n^2)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-29 00:32:11
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    public ArrayList<ArrayList<Integer>> nQueen(int n) {
         char[][] board=new char[n][n]; 
                for(char[] row : board) Arrays.fill(row,'.');
                ArrayList<ArrayList<Integer>> list=new ArrayList<>();
                Queen(0,board,list);
                return list;
            }
            void Queen(int row,char[][] board,ArrayList<ArrayList<Integer>> list){
                int n=board.length;
              if(row==n){
                ArrayList<Integer> temp=new ArrayList<>();
                for(int i=0;i<n;i++){
                    int s=0;
                    for(int j=0;j<n;j++){
                      if(board[i][j]=='Q')s=j+1;  
                    }
                    temp.add(s);
                }
                list.add(temp);
                return;
              }
              for(int col=0;col<n;col++){
                if(check(row,col,board)){
                    board[row][col]='Q';
                    Queen(row+1,board,list);
                    board[row][col]='.';
                }
              } 
            }
            boolean check(int row,int col,char[][] arr){
                int i=row-1;
                while(i>=0){
                    if(arr[i][col]=='Q') return false;
                    i--;
                }
               i=row;
               int j=col;
               while(i!=0 && j!=0){
                i--;
                j--;
                if(arr[i][j]=='Q') return false;
               }
               i=row;
               j=col;
               while(i!=0 && j!=arr.length-1){
                i--;
                j++;
                if(arr[i][j]=='Q') return false;
               }
               return true;
            }
        }
```

*Generated on: 29/11/2026, 00:32:39*