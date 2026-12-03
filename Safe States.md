## 01. Safe States

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/eventual-safe-states/1)

### Problem Description

**Task:** Given a directed graph represented by an adjacency list adj[][], where adj[u] contains all vertices reachable from vertex u through a directed edge, find all the safe nodes in the graph.A terminal node is a vertex with no outgoing edges. A vertex is called safe if every possible path starting from it eventually reaches a terminal node. All terminal nodes are also considered safe nodes.Return all safe nodes in sorted order.Examples: Input: adj[][] = [[], [0, 2, 3, 4], [3], [4], []]Output: [0, 1, 2, 3, 4]

#### Examples

##### Example 1

- **Explanation:** Node 0 is a terminal node. Nodes 2 and 3 form a cycle, so they are not safe. Node 1 leads to the cycle, making it unsafe. Hence, only node 0 is a safe node.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 09:12:06
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<Integer> safeNodes(ArrayList<ArrayList<Integer>> graph) {
        int a[]=new int[graph.size()];
           ArrayList<ArrayList<Integer>> adj=new ArrayList<>();
           for(int i=0;i<graph.size();i++){
              adj.add(new ArrayList<>());
           }
            for(int i=0;i<graph.size();i++){
               for(int j=0;j<graph.get(i).size();j++){
                   adj.get(graph.get(i).get(j)).add(i);
                   a[i]++;
               }
           }
           int n=adj.size();
           ArrayList<Integer> ans=new ArrayList<>();
           Queue<Integer> q=new LinkedList<>();
           for(int i=0;i<n;i++){
              if(a[i]==0){
               q.add(i);
               ans.add(i);
              }
           }
           while(q.size()!=0){
               int x=q.remove();
               for(int ele :adj.get(x)){
                  if(a[ele]!=0){
                   a[ele]--;
                   if(a[ele]==0){
                   q.add(ele);
                   ans.add(ele);
                   }
                  } 
               }
           }
           Collections.sort(ans);
            return ans;
           }
       }
```

*Generated on: 03/12/2026, 09:12:45*