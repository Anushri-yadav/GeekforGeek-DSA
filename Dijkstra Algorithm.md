## 01. Dijkstra Algorithm

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1)

### Problem Description

**Task:** Given a connected, weighted, undirected graph with V vertices and no negative edge weights, represented by an adjacency list adj[][][], and a source vertex src, calculate the shortest distance from src to every vertex in the graph. Each adj[u] contains pairs [v, wt], where v is an adjacent vertex and wt is the weight of the edge connecting vertices u and v.Return an array of integers where the ith element represents the shortest distance from the source vertex src to vertex i.Note: It is guaranteed that all the shortest distance will fit in a 32-bit integer.Examples:Input: adj[][][] = [[[1, 1], [2, 6]], [[0, 1], [2, 3]], [[0, 6], [1, 3]]], src = 2

#### Examples

##### Example 1

- **Output:**
```text
[0, 4, 8, 10, 10]
```
- **Explanation:** Shortest Paths: For 0 to 1 minimum distance will be 4. By following path 0 - > 1 For 0 to 2 minimum distance will be 8. By following path 0 - > 2 For 0 to 3 minimum distance will be 10. By following path 0 - > 2 - > 3 For 0 to 4 minimum distance will be 10. By following path 0 - > 1 - > 4

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 23:51:51
- **Status:** Correct
- **Marks:** 4

```java
class pair implements Comparable<pair>{
    int idx;
    int edge;
    pair(int idx,int edge){
        this.idx=idx;
        this.edge=edge;
    }
    public int compareTo(pair p){
        return this.edge-p.edge;
    }
}
class Solution {
    public ArrayList<Integer> dijkstra(ArrayList<ArrayList<ArrayList<Integer>>> adj, int src) {
      int n=adj.size();
      int []a=new int[n];
      Arrays.fill(a,Integer.MAX_VALUE);
      a[src]=0;
      PriorityQueue<pair> pq=new PriorityQueue<>();
      pq.add(new pair(src,0));
      while(pq.size()!=0){
        pair x=pq.remove();
         if(x.edge > a[x.idx]) continue;
        for(ArrayList<Integer> ele: adj.get(x.idx)){
            if(a[ele.get(0)]>ele.get(1)+x.edge){
              a[ele.get(0)]=ele.get(1)+x.edge;
              pq.add(new pair(ele.get(0),ele.get(1)+x.edge));
            } 
        }
      }
      ArrayList<Integer> list=new ArrayList<>();
      for(int i=0;i<n;i++){
        list.add(a[i]);  
      }
      return list;
    }
}
```

*Generated on: 03/12/2026, 23:52:20*