## 01. Number of Connected Components

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-provinces/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V-1 and E edges, represented as a 2D array edges[][], where each entry edges[i] = [u, v] denotes an edge between vertices u and v. Count the number of connected components in the graph. Two vertices belong to the same connected component if there is a path between them.Examples :Input: V = 5, edges[][] = [[0, 1], [2, 1], [3, 4]]

#### Examples

##### Example 1

- **Output:**
```text
3Explanation:
```
- **Explanation:** Input: V = 7, edges[][] = [[0, 1], [6, 0], [2, 4], [2, 3], [3, 4]]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V^2)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 18:32:55
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    int countConnected(int V, ArrayList<ArrayList<Integer>> list) {
    int[][] a=new int[V][V];
    for(int i=0;i<list.size();i++){
     a[list.get(i).get(0)][list.get(i).get(1)]=1;
     a[list.get(i).get(1)][list.get(i).get(0)]=1;
    }
    Queue<Integer> q=new LinkedList<>();
        boolean[] arr=new boolean[a.length];
        int count=0;
        for(int i=0;i<a.length;i++){
            if(!arr[i]){
                count++;
                q.add(i);
                arr[i]=true;
                while(q.size()!=0){
                    int x=q.remove();
                    for(int k=0;k<a.length;k++){
                        if(a[x][k]==1 &&!arr[k]){
                            q.add(k);
                            arr[k]=true;
                        }
                    }
                }
            }
        }
        return count;
    }
}
```

*Generated on: 30/11/2026, 18:33:23*