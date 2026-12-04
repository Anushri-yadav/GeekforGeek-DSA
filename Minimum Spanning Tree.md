## 01. Minimum Spanning Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

### Problem Description

**Task:** Given a weighted, undirected, and connected graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge from u to v with weight w.Find the total weight of its Minimum Spanning Tree (MST) using Prim's Algorithm.Examples:Input: adj[][][] = [[[1, 5], [2, 1]], [[0, 5], [2, 3]], [[0, 1], [1, 3]]]

#### Examples

##### Example 1

- **Output:**
```text
4 The MST contains edges (0, 2) with weight 1 and (1, 2) with weight 3. The total weight is 1 + 3 = 4.Input: adj[][][] = [[[1, 5]], [[0, 5]]] Output: 5 Explanation: Only one Spanning Tree is possible which has a weight of 5.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-05 01:26:34
- **Status:** Correct
- **Marks:** 4

```java
class pair implements Comparable<pair>{
    int ver;
    int edge;
    pair(int ver,int edge){
        this.ver=ver;
        this.edge=edge;
    }
    public int compareTo(pair p){
        return this.edge-p.edge;
    }
    
}
class Solution {
    public int primMST(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int n=adj.size();
        boolean []vis=new boolean[n];
        PriorityQueue<pair> pq=new PriorityQueue<>();
        pq.add(new pair(0,0));
        int sum=0;
        while(pq.size()!=0){
            pair x=pq.remove();
            for(ArrayList<Integer> ele:adj.get(x.ver)){
            if(!vis[ele.get(0)]) pq.add(new pair(ele.get(0),ele.get(1)));
            }
             if(!vis[x.ver]){
                sum+=x.edge;
                vis[x.ver]=true;
        }
            
        }
        return sum;
    }
}
```

*Generated on: 05/12/2026, 01:27:15*