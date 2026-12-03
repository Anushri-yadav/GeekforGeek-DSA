## 01. Alien Dictionary

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/alien-dictionary/1)

### Problem Description

**Task:** An alien language uses the lowercase English alphabet, but the order of its letters is unknown. You are given an array of strings words[] that is claimed to be sorted lexicographically according to the rules of the alien language.
Determine the order of the letters in the alien alphabet.
If a valid ordering exists, return a string containing all unique letters in lexicographical order according to the alien language.
Otherwise, return an empty string.
If a string s1 is lexicographically smaller than a string s2, and the first position at which they differ contains letter a in s1 and letter b in s2, then a must appear before b in the alien alphabet.If one word is a prefix of the other, the shorter word must appear before the longer word.

> **Note:** The driver code prints true if the returned order is valid; otherwise, it prints false.

#### Examples

##### Example 1

- **Input:**
```text
words[] = ["baa", "abcd", "abca", "cab", "cad"]Output: trueExplanation: A possible correct order of letters in the alien dictionary is "bdac".The pair "baa" and "abcd" suggests 'b' appears before 'a' in the alien dictionary. The pair "abcd" and "abca" suggests 'd' appears before 'a' in the alien dictionary. The pair "abca" and "cab" suggests 'a' appears before 'c' in the alien dictionary. The pair "cab" and "cad" suggests 'b' appears before 'd' in the alien dictionary. So, 'b' - > 'd' - > 'a' - > 'c' is a valid ordering.
```

##### Example 2

- **Input:**
```text
words[] = ["caa", "aaa", "aab"]Output: trueExplanation: A possible correct order of letters in the alien dictionary is "cab".The pair "caa" and "aaa" suggests 'c' appears before 'a'.The pair "aaa" and "aab" suggests 'a' appear before 'b' in the alien dictionary. So, 'c' - > 'a' - > 'b' is a valid ordering.
```

##### Example 3

- **Input:**
```text
words[] = ["ab", "cd", "ef", "ad"]Output: ""Explanation: No valid ordering of letters is possible.The pair "ab" and "ef" suggests "a" appears before "e".The pair "ef" and "ad" suggests "e" appears before "a", which contradicts the ordering rules.
```

#### Constraints

- **1.** `1 ≤ words.size() * words[i].size() ≤ 10⁶words[i] consists only of lowercase English letters.`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 21:36:12
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    public String findOrder(String[] words) {
       ArrayList<ArrayList<Integer>> adj=new ArrayList<>();
       for(int i=0;i<26;i++){
           adj.add(new ArrayList<>());
       }
       int []a=new int[26];
       boolean[] present = new boolean[26];
       int total=0;
       for(String word : words){
                  for(char ch : word.toCharArray()){
                     if(!present[ch-'a']){
                         present[ch-'a'] = true;
                         total++;
                     }
                  }
              }
       for(int i=0;i<words.length-1;i++){
           String s1=words[i];
           String s2=words[i+1];
           int j=0;
           while(j<s1.length() && j<s2.length() &&s1.charAt(j)==s2.charAt(j)){
               j++;
           }
           if(j < s1.length() && j < s2.length()){
               adj.get(s1.charAt(j)-'a').add(s2.charAt(j)-'a');  
            a[s2.charAt(j)-'a']++;
           }
           else if(s1.length() > s2.length()){
               return "";
           }
           
       }
       Queue<Integer> q=new LinkedList<>();
       StringBuilder sb=new StringBuilder();
           for(int i=0;i<adj.size();i++){
             if(a[i]==0 &&present[i]){
                 q.add(i);
                sb.append((char)('a'+i));
             }
           }
           while(q.size()!=0){
               int x=q.remove();
               for(int ele :adj.get(x)){
                   a[ele]--;
                   if(a[ele]==0 &&present[ele]){
                       q.add(ele);
                        sb.append((char)('a'+ele));
                   }
               }
           }
           if(sb.length() != total){
                      return "";
                  }

                  return sb.toString();
           }
       }
```

*Generated on: 03/12/2026, 21:36:40*