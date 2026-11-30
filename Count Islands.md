## 01. Count Islands

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-the-number-of-islands/1)

### Problem Description

**Task:** Given a 2d matrix grid[][] of size n*m, consisting of 'W's (Water) and 'L's (Land). Find the number of islands.Note: An island is either surrounded by water or the boundary of a grid and is formed by connecting adjacent lands horizontally or vertically or diagonally i.e., in all 8 directions.Examples:Input: grid[][] = [['L', 'L', 'W', 'W', 'W'], ['W', 'L', 'W', 'W', 'L'], ['L', 'W', 'W', 'L', 'L'], ['W', 'W', 'W', 'W', 'W'], ['L', 'W', 'L', 'L', 'W']]

#### Examples

##### Example 1

- **Output:**
```text
2 The image below shows 2 islands in the grid.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 00:57:15
- **Status:** Correct
- **Marks:** 4

```java
class pair{
    int idx;
    int jdx;
    pair(int idx,int jdx){
        this.idx=idx;
        this.jdx=jdx;
    }
}
class Solution {
    public int countIslands(ArrayList<String> a) {
     Queue<pair> q=new LinkedList<>();
     int n=a.size();
     int m=a.get(0).length();
      boolean[][] arr=new boolean[n][m];
      int count=0;
      for(int i=0;i<n;i++){
      for(int j=0;j<m;j++){
          char ch=a.get(i).charAt(j);
          if(!arr[i][j] &&ch=='L'){
              count++;
              q.add(new pair(i,j));
              arr[i][j]=true;
              while(q.size()!=0){
                  pair data=q.remove();
                  if(data.idx>0 && !arr[data.idx-1][data.jdx] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx-1,data.jdx));
                      arr[data.idx-1][data.jdx]=true;
                  }
                   if(data.idx<n-1 && !arr[data.idx+1][data.jdx] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx+1,data.jdx));
                      arr[data.idx+1][data.jdx]=true;
                  }
                   if(data.jdx>0 && !arr[data.idx][data.jdx-1] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx,data.jdx-1));
                      arr[data.idx][data.jdx-1]=true;
                  }
                   if(data.jdx<m-1 && !arr[data.idx][data.jdx+1] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx,data.jdx+1));
                      arr[data.idx][data.jdx+1]=true;
                  }
                  if(data.idx>0 && data.jdx>0 && !arr[data.idx-1][data.jdx-1] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx-1,data.jdx-1));
                      arr[data.idx-1][data.jdx-1]=true;
                  }
                   if(data.idx<n-1 &&data.jdx<m-1 && !arr[data.idx+1][data.jdx+1] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx+1,data.jdx+1));
                      arr[data.idx+1][data.jdx+1]=true;
                  }
                   if(data.jdx>0 &&data.idx<n-1 && !arr[data.idx+1][data.jdx-1] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx+1,data.jdx-1));
                      arr[data.idx+1][data.jdx-1]=true;
                  }
                   if(data.jdx<m-1 && data.idx>0 && !arr[data.idx-1][data.jdx+1] && a.get(data.idx).charAt(data.jdx)=='L'){
                      q.add(new pair(data.idx-1,data.jdx+1));
                      arr[data.idx-1][data.jdx+1]=true;
                  }
              }
          }
      }
    }
      return count;
        }
    }
```

*Generated on: 01/12/2026, 00:57:44*