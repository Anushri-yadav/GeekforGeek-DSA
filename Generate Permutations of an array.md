## 01. Generate Permutations of an array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/generate-permutations-of-an-array/1)

### Problem Description

**Task:** Given an array arr[] of unique elements. Generate all possible permutations of the elements in the array.Note: You can return the permutations in any order, the driver code will print them in sorted order.Examples:Input: arr[] = [1, 2, 3]

#### Examples

##### Example 1

- **Output:**
```text
[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```
- **Explanation:** There are 6 possible permutations (3! = 6) of the array.

##### Example 2

- **Input:**
```text
arr[] = [1, 3]
```
- **Output:**
```text
[[1, 3], [3, 1]]Explanation: There are 2 possible permutations (2! = 2) of the array.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n! * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-29 03:08:04
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public static ArrayList<ArrayList<Integer>> permuteDist(int[] nums) {
        ArrayList<ArrayList<Integer>> list=new ArrayList<>();
                ArrayList<Integer> a=new ArrayList<>();
                boolean[] check=new boolean[nums.length];
                per(nums,list,a,check);
              return list;  
            }
            static void per(int[] arr,ArrayList<ArrayList<Integer>> list,ArrayList<Integer> a,boolean[] check){
                if(a.size()==arr.length){
                    list.add(new ArrayList<>(a));
                    return;
                }
                for(int i=0;i<arr.length;i++){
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

*Generated on: 29/11/2026, 03:08:30*