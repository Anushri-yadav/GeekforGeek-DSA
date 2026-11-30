## 01. Count Paths Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[i] contains all vertices reachable from vertex i through a directed edge. You are also given two vertices u and v, count the total number of distinct paths from vertex u to vertex v. If no path exists between vertex u and vertex v, return 0.Note: Since the number of distinct paths can be very large, return modulo 10⁹ + 7.Examples:Input: adj[][] = [[1, 2, 4], [3, 4], [4], [2], []], u = 0, v = 4Output: 4

#### Examples

##### Example 1

- **Explanation:** There are 4 paths from 0 to 4. 0 - > 4 0 - > 1 - > 4 0 - > 2 - > 4 0 - > 1 - > 3 - > 2 - > 4.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 3], [2, 3], [3], []], u = 0, v = 3Output: 3 There are 3 paths from 0 to 3. 0 - > 3 0 - > 1 - > 3 0 - > 1 - > 2 - > 3.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 23:19:00
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    private static final int MOD = 1000000007;

    public int countPaths(ArrayList<ArrayList<Integer>> adj, int u, int v) {
        int V = adj.size();
        int[] inDegree = new int[V];

        for (int i = 0; i < V; i++) {
            for (int next : adj.get(i)) {
                inDegree[next]++;
            }
        }

        Queue<Integer> queue = new ArrayDeque<>();
        for (int i = 0; i < V; i++) {
            if (inDegree[i] == 0) {
                queue.offer(i);
            }
        }

        long[] ways = new long[V];
        ways[u] = 1;
        boolean seenSource = false;

        while (!queue.isEmpty()) {
            int curr = queue.poll();

            if (curr == u) {
                seenSource = true;
            }

            for (int next : adj.get(curr)) {
                // Propagate paths once source u has been reached in topological order
                if (seenSource && ways[curr] > 0) {
                    ways[next] = (ways[next] + ways[curr]) % MOD;
                }
                inDegree[next]--;
                if (inDegree[next] == 0) {
                    queue.offer(next);
                }
            }
        }

        return (int) (ways[v] % MOD);
    }
}
```

*Generated on: 30/11/2026, 23:19:44*