## 01. Network Delay Time

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/network-delay-time/1)

### Problem Description

**Task:** Given a network of nodes numbered from 0 to V- 1, represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing a directed connection from node u to node v with a signal propagation time of w units.A signal is transmitted from a source node src at time 0. Find the minimum time required for the signal to reach all nodes. If any node is unreachable from the source, return -1.Note: There are no multiple edges between the same pair of nodes.Examples:Input: adj[][][] = [[[2, 1], [1, 4]], [], [[1, 2]]], src = 0

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** In 3 units of time the signal can cover all the nodes by following this path: 0 - > 2 - > 1.Input: adj[][][] = [[], [[0, 5]]], src = 0Output: -1Explanation: There is no connection from 0 to 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(E*logV)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-04 02:30:46
- **Status:** Correct
- **Marks:** 0

```java
class pair implements Comparable<pair> {
    int idx;
    int edge;

    pair(int idx, int edge) {
        this.idx = idx;
        this.edge = edge;
    }

    public int compareTo(pair p) {
        return Integer.compare(this.edge, p.edge);
    }
}

class Solution {
    public int findDelayTime(ArrayList<ArrayList<ArrayList<Integer>>> adj, int k) {
        int n=adj.size();
      int[] a=new int[n];
      Arrays.fill(a,Integer.MAX_VALUE);
      a[k]=0;
      PriorityQueue<pair> pq=new PriorityQueue<>();
      pq.add(new pair(k,0));
      while(pq.size()!=0){
        pair x=pq.remove();
        if(a[x.idx]<x.edge) continue;
        for(ArrayList<Integer> ele:adj.get(x.idx)){
            if(a[ele.get(0)]>ele.get(1)+x.edge){
                a[ele.get(0)]=ele.get(1)+x.edge;
                pq.add(new pair(ele.get(0),a[ele.get(0)]));
            } 
        }
      }
      int max=Integer.MIN_VALUE;
      for(int i=0;i<n;i++){
        if(i!=k &&a[i]==Integer.MAX_VALUE) return -1;
        max=Math.max(max,a[i]);
      }
      return max;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-04 02:28:58
- **Status:** Correct
- **Marks:** 4

```java
class pair implements Comparable<pair> {
    int idx;
    int edge;

    pair(int idx, int edge) {
        this.idx = idx;
        this.edge = edge;
    }

    public int compareTo(pair p) {
        return Integer.compare(this.edge, p.edge);
    }
}

class Solution {
    public int findDelayTime(ArrayList<ArrayList<ArrayList<Integer>>> adj, int src) {

        int n = adj.size();

        int[] a = new int[n];
        Arrays.fill(a, Integer.MAX_VALUE);

        a[src] = 0;

        PriorityQueue<pair> pq = new PriorityQueue<>();
        pq.add(new pair(src, 0));

        while (!pq.isEmpty()) {

            pair x = pq.remove();

            if (a[x.idx] < x.edge) continue;

            for (ArrayList<Integer> ele : adj.get(x.idx)) {

                int node = ele.get(0);
                int weight = ele.get(1);

                if (a[node] > weight + x.edge) {

                    a[node] = weight + x.edge;

                    pq.add(new pair(node, a[node]));
                }
            }
        }

        int max = Integer.MIN_VALUE;

        for (int i = 0; i < n; i++) {

            if (a[i] == Integer.MAX_VALUE) return -1;

            max = Math.max(max, a[i]);
        }

        return max;
    }
}
```

*Generated on: 04/12/2026, 02:31:16*