## 01. Minimum Cost to Connect Houses

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-cost-to-connect-all-houses-in-a-city/1)

### Problem Description

**Task:** Given a 2D array houses[][], consisting 2D coordinates {x, y} where each coordinate represents the location of each house, find the minimum cost to connect all the houses of the city.The cost of connecting two houses is the Manhattan Distance between the two points (x_i, y_i) and (x_j, y_j) i.e., |x_i – x_j| + |y_i – y_j|, where |p| denotes the absolute value of p.Examples :Input: n = 5 houses[][] = [[0, 7], [0, 9], [20, 7], [30, 7], [40, 70]]

#### Examples

##### Example 1

- **Output:**
```text
7Explanation: Connect house 1 (0, 0) with house 2 (1, 1) with cost = 2 Connect house 2 (1, 1) with house 3 (1, 3) with cost = 2 Connect house 1 (0, 0) with house 4 (3, 0) with cost = 3 The overall minimum cost is 3 + 2 + 2 = 7.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2 log n)
- **Expected Auxiliary Space Complexity:** O(n^2)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-05 02:19:30
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int minCost(int[][] points) {
       int n=points.length;
        ArrayList<ArrayList<pair>> adj=new ArrayList<>();
        for(int i=0;i<n;i++){
            adj.add(new ArrayList<>());
        }
        for(int i=0;i<n;i++){
            for(int j=0;j<n;j++){
                if(i!=j){
                adj.get(i).add(new pair(j,Math.abs(points[i][0]-points[j][0])+Math.abs(points[i][1]-points[j][1])));
                }
            }
        }
        boolean vis[]=new boolean[n];
        PriorityQueue<pair> pq=new PriorityQueue<>();
        int sum=0;
        pq.add(new pair(0,0));
        while(pq.size()!=0){
            if(check(vis)) break;
            pair x=pq.remove();
            if(vis[x.ver]) continue;
            for(pair ele :adj.get(x.ver)){
                if(!vis[ele.ver]) pq.add(new pair(ele.ver,ele.edge));
            }
            if(!vis[x.ver]){
                sum+=x.edge;
                vis[x.ver]=true;
            }
        }
        return sum;
    }
    boolean check(boolean[] arr){
        for(int i=0;i<arr.length;i++){
            if(!arr[i]) return false;
        }
        return true;
    }
}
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
```

*Generated on: 05/12/2026, 02:19:54*