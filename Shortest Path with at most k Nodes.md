## 01. Shortest Path with at most k Nodes

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-path-with-at-most-k-nodes/1)

### Problem Description

**Task:** Given a weighted directed graph of V vertices numbered from 0 to V - 1, represented by a 2D array edges[][], where each element edges[i] = {u, v, w} denotes a directed edge from vertex u to vertex v with cost w, and three integers src, dst, and k.Find the minimum cost to travel from src to dst using at most k intermediate nodes. If no such path exists, return -1.Note: Since the graph is directed, the cost from vertex u to vertex v may differ from the cost from vertex v to vertex u.Example: Input: V = 6, edges[][] = [[0, 1, 10], [1, 2, 20], [1, 3, 10], [2, 5, 30], [3, 4, 10], [4, 5, 10]], src = 0, dst = 5, k = 2

#### Examples

##### Example 1

- **Output:**
```text
20Explanation: Since k is 1, the the green-colored path can be taken with a minimum cost of 20.
```
- **Explanation:** There can be a route marked with a red arrow that takes cost = 10 + 10 + 10 + 10 = 40 using three nodes. And route marked with green arrow takes cost = 10 + 20 + 30 = 60 using two nodes. Since there can be at most 2 nodes, the answer will be 60. Input: V = 3, edges[][] = [[0, 1, 10], [0, 2, 50], [1, 2, 10]], src = 0, dst = 2, k = 1

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(k*edges.size())
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-04 22:47:05
- **Status:** Correct
- **Marks:** 4

```java
class Triplet{
    int ver;
    int price;
    int kk;
    Triplet(int ver,int price,int kk){
        this.ver=ver;
        this.price=price;
        this.kk=kk;
    }
}
class pair{
    int ver;
    int price;
    pair(int ver,int price){
        this.ver=ver;
        this.price=price;
    }
}
class Solution {
    public static int findCheapestCost(int n, int[][] flights, int src, int dst, int k) {
        ArrayList<ArrayList<pair>> adj=new ArrayList<>();
               for(int i=0;i<n;i++){
                   adj.add(new ArrayList<>());
               }
               for(int i=0;i<flights.length;i++){
                   adj.get(flights[i][0]).add(new pair(flights[i][1],flights[i][2]));
               }
               int a[]=new int[n];
               Arrays.fill(a,Integer.MAX_VALUE);
               a[src]=0;
               Queue<Triplet> q=new LinkedList<>();
               q.add(new Triplet(src,0,k));
               while(q.size()!=0){
                   Triplet x=q.remove();
                   for(pair ele :adj.get(x.ver)){
                   if(x.kk>=0 && a[ele.ver]>x.price+ele.price){
                     a[ele.ver]=x.price+ele.price; 
                     q.add(new Triplet(ele.ver,a[ele.ver],x.kk-1)); 
                   }
                   }  
               }
               if(a[dst]==Integer.MAX_VALUE) return -1;
               return a[dst];
           }
       }
```

*Generated on: 04/12/2026, 22:47:39*