## 01. Distinct Permutations of Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/all-unique-permutations-of-an-array/1)

### Problem Description

**Task:** Given an array arr[] that may contain duplicates. Find all possible distinct permutations of the array in sorted order. Note: A sequence A is greater than sequence B if there is an index i such that A_i > B_i and for all j < i, A_j = B_j Examples:Input: arr[] = [1, 3, 3]

#### Examples

##### Example 1

- **Output:**
```text
[[1, 3, 3], [3, 1, 3], [3, 3, 1]]
```
- **Explanation:** These are the only possible distinct permutations for the given array.

##### Example 2

- **Input:**
```text
arr[] = [2, 3]
```
- **Output:**
```text
[[2, 3], [3, 2]]Explanation: These are the only possible distinct permutations for the given array.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n! * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-29 03:13:17
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public static ArrayList<ArrayList<Integer>> uniquePerms(int[] nums) {
        ArrayList<ArrayList<Integer>> list=new ArrayList<>();
           ArrayList<Integer> a=new ArrayList<>();
           boolean[] check=new boolean[nums.length];
           Arrays.sort(nums);
           per(nums,list,a,check);
         return list;  
       }
       static void per(int[] arr,ArrayList<ArrayList<Integer>> list,ArrayList<Integer> a,boolean[] check){
           if(a.size()==arr.length){
               list.add(new ArrayList<>(a));
               return;
           }
           for(int i=0;i<arr.length;i++){
               if(i>0 &&( !check[i-1] &&arr[i]==arr[i-1])) continue;
               if(!check[i]){
                   a.add(arr[i]);
                   check[i]=true;
                   per(arr,list,a,check);
                   a.remove(a.size()-1);
                   check[i]=false;
               }
           }
        }
   }
```

*Generated on: 29/11/2026, 03:13:47*