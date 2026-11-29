## 01. Next Permutation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/next-permutation5226/1)

### Problem Description

**Task:** Given an array of integers arr[] representing a permutation, implement the next permutation that rearranges the numbers into the lexicographically smallest greater (or next) permutation. If no next permutation exists, rearrange the numbers into the lowest possible order (i.e., sorted in ascending order). Examples:Input: arr[] = [2, 4, 1, 7, 5, 0]

#### Examples

##### Example 1

- **Output:**
```text
[3, 4, 5, 1, 2]
```
- **Explanation:** The next permutation of the given array is [3, 4, 5, 1, 2].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-29 06:08:15
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    void nextPermutation(int[] arr) {
        int n = arr.length;
        int i = n - 2;

        // Find the first decreasing element from the right
        while (i >= 0 && arr[i] >= arr[i + 1]) {
            i--;
        }

        // If a pivot exists
        if (i >= 0) {
            int j = n - 1;

            // Find the smallest element greater than pivot
            while (arr[j] <= arr[i]) {
                j--;
            }

            // Swap
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
        }

        // Reverse the suffix
        reverse(arr, i + 1, n - 1);
    }

    void reverse(int[] arr, int i, int j) {
        while (i < j) {
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
            i++;
            j--;
        }
    }
}
```

*Generated on: 29/11/2026, 06:08:43*