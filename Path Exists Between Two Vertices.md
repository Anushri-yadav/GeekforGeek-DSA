## 01. Path Exists Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/path-exists/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[i] contains all vertices adjacent to vertex i. Also given two vertices u and v, check whether a path exists between them.Return true if a path exists, otherwise return false.Examples: Input: adj[][] = [[2, 3], [2], [0, 1], [0], [5], [4]], u = 1, v = 5Output: falseExplanation: There is no path from vertex 1 to vertex 5.Input: adj[][] = [[2, 3], [2], [0, 1], [0], [5], [4]], u = 2, v = 3

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** We can reach vertex 3 from vertex 2 via vertex 0.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 02:20:41
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public boolean checkPath(ArrayList<ArrayList<Integer>> list, int source, int dest) {
             Queue<Integer> q=new LinkedList<>();
             boolean vis[]=new boolean[list.size()];
             q.add(source);
             vis[source]=true;
             while(q.size()!=0){
               int x=q.remove();
               for(int ele :list.get(x)){
                   if(!vis[ele]){
                       q.add(ele);
                       vis[ele]=true;
                   }
               }
             }
             if(vis[dest]) return true;
             return false;
           }
       }
```

*Generated on: 03/12/2026, 02:21:08*