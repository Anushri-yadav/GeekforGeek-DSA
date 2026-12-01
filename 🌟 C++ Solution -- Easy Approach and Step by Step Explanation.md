## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices adjacent to vertex u, find if the graph contains a cycle.Return true if the graph contains a cycle; otherwise, return false.Note: The graph may consist of multiple connected components.Examples:Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]

#### Examples

##### Example 1

- **Output:**
```text
true 1 - > 2 - > 0 - > 1 is a cycle.
```

##### Example 2

- **Input:**
```text
adj[][] = [[1], [0, 2], [1, 3], [2]]
```
- **Output:**
```text
false No cycle in the graph.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 04:00:50
- **Status:** Correct
- **Marks:** 4

```java
class pair{
    int vtx;
    int parent;
    pair(int vtx,int parent){
        this.vtx=vtx;
        this.parent=parent;
    }
}
class Solution {
    public boolean isCycle(ArrayList<ArrayList<Integer>> adj) {
        int n=adj.size();
        boolean vis[]=new boolean[n];
        Queue<pair> q=new LinkedList<>();
        for(int i=0;i<n;i++){
            if(!vis[i]){
           vis[i]=true;
           q.add(new pair(i,-1));
           while(q.size()!=0){
               pair data=q.remove();
               for(int ele :adj.get(data.vtx)){
                   if(!vis[ele]){
                       q.add(new pair(ele,data.vtx));
                       vis[ele]=true;
                   }
                   else if(ele!=data.parent) return true;
               }
           }
        }
        }
        return false;
    }
}
```

*Generated on: 02/12/2026, 04:01:45*