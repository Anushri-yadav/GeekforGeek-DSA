## 01. Knight's Tour

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/the-knights-tour-problem/1)

### Problem Description

**Task:** Given an integer n, representing the size of an n × n chessboard. A Knight moves two cells in one direction and one cell perpendicular to that direction. Knight starts at the top-left corner (0, 0) of the board. Your task is to find a valid tour, in which the Knight visits every cell of the board exactly once. Return an n × n matrix in which each cell contains the order in which it is visited. If a valid tour does not exist, return an empty list. There can be multiple valid tours, you may return any one.Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
[[0, 11, 2, 17, 20],[3, 16, 19, 12, 7],[10, 1, 6, 21, 18],[15, 4, 23, 8, 13],[24, 9, 14, 5, 22]]
```
- **Explanation:** A possible knight's tour in a 5 x 5 chessboard is given above where each number represents the step at which the Knight visits that cell, starting from (0, 0) as step 0.

##### Example 2

- **Input:**
```text
n = 4
```
- **Output:**
```text
[]
```
- **Explanation:** For n = 4, no sequence of knight moves can visit all 16 cells exactly once, starting from the top-left cell. Hence, the answer is an empty array [].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(8 ^ (n * n) )
- **Expected Auxiliary Space Complexity:** O(n^2)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 00:00:31
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public ArrayList<ArrayList<Integer>> knightTour(int n) {
        int[][] arr=new int[n][n];
        for(int[] row : arr) Arrays.fill(row,-1);
        int[][] arr2=new int[n][n];
        boolean data=tour(0,0,arr,0,arr2);
         if(data==false) return new ArrayList<>();
         ArrayList<ArrayList<Integer>> ans = new ArrayList<>();
         for (int[] row : arr2) {
             ArrayList<Integer> list = new ArrayList<>();
             for (int val : row) {
                 list.add(val);
             }
             ans.add(list);
         }
         return ans;
    }
    boolean tour(int i,int j,int[][]arr,int data,int[][] arr2){
        if(i>=arr.length ||j>=arr.length ||i<0 || j<0) return false;
        if(arr[i][j]!=-1) return false;
        if(i==0 && j==0) arr[i][j]=0;
        arr[i][j]=data;
        if(data==arr.length*arr.length-1){
           for(i=0;i<arr.length;i++){
               for(j=0;j<arr.length;j++){
                   arr2[i][j]=arr[i][j];
               }
           } 
            return true;
        }
        if (tour(i-2, j+1, arr, data+1, arr2)) return true;
        if (tour(i-2, j-1, arr, data+1, arr2)) return true;
        if (tour(i+2, j+1, arr, data+1, arr2)) return true;
        if (tour(i+2, j-1, arr, data+1, arr2)) return true;
        if (tour(i+1, j+2, arr, data+1, arr2)) return true;
        if (tour(i+1, j-2, arr, data+1, arr2)) return true;
        if (tour(i-1, j+2, arr, data+1, arr2)) return true;
        if (tour(i-1, j-2, arr, data+1, arr2)) return true;
        arr[i][j]=-1;
        return false;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-11-29 23:59:33
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<ArrayList<Integer>> knightTour(int n) {
        int[][] arr = new int[n][n];
        for(int[] row : arr) Arrays.fill(row, -1);

        int[][] arr2 = new int[n][n];

        boolean data = tour(0, 0, arr, 0, arr2);
        if(data == false) return new ArrayList<>();

        ArrayList<ArrayList<Integer>> ans = new ArrayList<>();

        for(int[] row : arr2) {
            ArrayList<Integer> list = new ArrayList<>();
            for(int val : row) {
                list.add(val);
            }
            ans.add(list);
        }

        return ans;
    }

    boolean tour(int i, int j, int[][] arr, int data, int[][] arr2) {

        if(i >= arr.length || j >= arr.length || i < 0 || j < 0)
            return false;

        if(arr[i][j] != -1)
            return false;

        arr[i][j] = data;

        if(data == arr.length * arr.length - 1) {
            for(int r = 0; r < arr.length; r++) {
                for(int c = 0; c < arr.length; c++) {
                    arr2[r][c] = arr[r][c];
                }
            }
            return true;
        }

        if(tour(i-2, j+1, arr, data+1, arr2)) return true;
        if(tour(i-2, j-1, arr, data+1, arr2)) return true;
        if(tour(i+2, j+1, arr, data+1, arr2)) return true;
        if(tour(i+2, j-1, arr, data+1, arr2)) return true;
        if(tour(i+1, j+2, arr, data+1, arr2)) return true;
        if(tour(i+1, j-2, arr, data+1, arr2)) return true;
        if(tour(i-1, j+2, arr, data+1, arr2)) return true;
        if(tour(i-1, j-2, arr, data+1, arr2)) return true;

        arr[i][j] = -1;
        return false;
    }
}
```

*Generated on: 30/11/2026, 00:01:01*