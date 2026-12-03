## 01. Approach using DAG concept! - Java

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/prerequisite-tasks/1)

### Problem Description

**Task:** Given n tasks numbered from 0 to n - 1 and a list of prerequisite pairs pre[][], where each pair [a, b] means that task b must be completed before task a, determine whether it is possible to complete all the tasks.Return true if all tasks can be finished; otherwise, return false.Examples:Input: n = 4, pre[][] = [[2, 0], [2, 1], [3, 2]]Output: trueExplanation: To finish task 2, you must first finish 0 and 1.To finish task 3, you must first finish 2.
All tasks can be completed in the order [0, 1, 2, 3] or [1, 0, 2, 3].Input: n = 3, pre[][] = [[0, 1], [1, 2], [2, 0]]Output: falseExplanation: To finish task 0, you must first finish 1. To finish task 1, you must first finish 2. To finish task 2, you must first finish 0.
Since each task depends on the other, it is impossible to complete all.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + p)
- **Expected Auxiliary Space Complexity:** O(n + p)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 06:26:48
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean prerequisiteTasks(int n, int[][] pre) {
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
                   }
                  } 
               }
           }
           if(count==n) return true;
           return false;
           }
       }
```

*Generated on: 03/12/2026, 06:27:15*