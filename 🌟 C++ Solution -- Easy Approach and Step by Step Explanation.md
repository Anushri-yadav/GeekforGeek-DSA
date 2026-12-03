## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)

### Problem Description

**Task:** Given an undirected graph consisting of V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer m, check whether the graph can be colored using at most m different colors such that no two adjacent vertices have the same color.Note: The graph may be connected or disconnected.Examples:Input: adj[][] = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** It is possible to color the given graph using 3 colors, for example, one of the possible ways vertices can be colored as follows:Vertex 0: Color 1 Vertex 1: Color 2 Vertex 2: Color 2 Vertex 3: Color 3

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 2], [0, 1]], m = 2
```
- **Output:**
```text
falseExplanation: It is not possible to color the given graph using only 2 colors because vertices 0, 1, and 2 form a triangle.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O( V  * m ^ V))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 23:57:13
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean graphColoring(ArrayList<ArrayList<Integer>> adj, int m) {
        int n = adj.size();
        int col[] = new int[n];

        return solve(0, n, m, col, adj);
    }

    boolean solve(int node, int n, int m, int col[],
                  ArrayList<ArrayList<Integer>> adj) {

        if(node == n) return true;

        for(int c = 1; c <= m; c++) {

            boolean safe = true;

            for(int ele : adj.get(node)) {
                if(col[ele] == c) {
                    safe = false;
                    break;
                }
            }

            if(safe) {
                col[node] = c;

                if(solve(node + 1, n, m, col, adj)) {
                    return true;
                }

                col[node] = 0;
            }
        }

        return false;
    }
}
```

*Generated on: 03/12/2026, 23:57:39*