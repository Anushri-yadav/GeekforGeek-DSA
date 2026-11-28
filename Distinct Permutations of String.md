## 01. Distinct Permutations of String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/permutations-of-a-given-string2041/1)

### Problem Description

**Task:** Given a string s, which may contain duplicate characters, generate all possible unique permutations of the string.Note: You may return the permutations in any order.Examples:Input: s = "ABC"

#### Examples

##### Example 1

- **Output:**
```text
["ABC", "ACB", "BAC", "BCA", "CAB", "CBA"]
```
- **Explanation:** Given string ABC has 6 unique permutations.

##### Example 2

- **Input:**
```text
s = "ABSG"
```
- **Output:**
```text
["ABGS", "ABSG", "AGBS", "AGSB", "ASBG", "ASGB", "BAGS", "BASG", "BGAS", "BGSA", "BSAG", "BSGA", "GABS", "GASB", "GBAS", "GBSA", "GSAB", "GSBA", "SABG", "SAGB", "SBAG", "SBGA", "SGAB", "SGBA"]
```
- **Explanation:** Given string ABSG has 24 unique permutations.

##### Example 3

- **Input:**
```text
s = "AAA"
```
- **Output:**
```text
["AAA"]Explanation: No other unique permutations can be formed as all the characters are same.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n! * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-29 04:55:51
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    static ArrayList<String> findPermutation(String s) {
       ArrayList<String> list=new ArrayList<>();
       boolean[] check=new boolean[s.length()];
       char[] arr = s.toCharArray();
       Arrays.sort(arr);
       s = new String(arr);
        per(s,list,"",check);
        return list;
    }
    static void per(String s,ArrayList<String> list,String s1,boolean[] check){
        if(s1.length()==s.length()){
            list.add(s1);
            return;
        }
        for(int i=0;i<s.length();i++){
            if(i>0 &&( !check[i-1] && s.charAt(i)==s.charAt(i-1))) continue;
          if(!check[i]){
              check[i]=true;
              per(s,list,s1+s.charAt(i),check);
              check[i]=false;
          }   
        }
    }
}
```

*Generated on: 29/11/2026, 04:56:22*