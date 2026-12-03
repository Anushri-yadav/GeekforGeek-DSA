## 01. C++ solution using kahn's algorithm | BFS TRAVERSAL

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/course-schedule/1)

### Problem Description

**Task:** Given n tasks, labeled from 0 to n - 1 and a 2d array prerequisites, pre[][] where pre[i] = [x, y] indicates that task y must be completed before task x. Find an ordering of tasks in which all the tasks can be completed.Note: There may be multiple correct orders, you just need to return any one of them. If it is impossible to finish all tasks, return an empty array. The Driver code will print true if you return any correct order of tasks else it will print false. Examples:Input: n = 4, pre[][] = [[2, 0], [2, 1], [3, 2]]

#### Examples

##### Example 1

- **Output:**
```text
true [This output is only by driver code, you need to return an array]
```
- **Explanation:** The only valid order is [0, 1, 2]. To complete task 1, you must finish task 0 first. To complete task 2, you must finish task 1 first. Constraints:1 ≤ n ≤ 10⁴¹ ≤ pre.size() ≤ 10⁵⁰ ≤ pre[i][0], pre[i][1] < n

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + p)
- **Expected Auxiliary Space Complexity:** O(n + p)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 06:30:09
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<Integer> findOrder(int n, int[][] pre) {
         ArrayList<Integer> ans=new ArrayList<>();
                int m=0;
           ArrayList<ArrayList<Integer>> adj=new ArrayList<>();
            for(int i=0;i<n;i++){
                adj.add(new ArrayList<>());
            } 
            int a[]=new int[n];
            for(int i=0;i<pre.length;i++){
                adj.get(pre[i][1]).add(pre[i][0]);
                a[pre[i][0]]++;
            }
            Queue<Integer> q=new LinkedList<>();
            int count=0;
            for(int i=0;i<n;i++){
              if(a[i]==0){
                  q.add(i);
                  count++;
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
                    count++;
                    ans.add(ele);
                    }
                   } 
                }
            }
            if(count==n) return ans;
            return new ArrayList<>();
            }
        }
```

*Generated on: 03/12/2026, 06:30:37*