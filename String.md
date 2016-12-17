## String [1/1]

 # | ✥ | Title | Difficulty 
:-:|:-:| :---- | :--------: 
1 | ✅ | [Reverse Words in a String II](#reverse-words-in-a-string-ii) | Medium

*****************************************************************************************************************
#### [Reverse Words in a String II](https://leetcode.com/problems/reverse-words-in-a-string-ii/)

<details><summary>Solution Summary</summary><p>

```java
public class Solution {
    public void reverseWords(char[] s) {
        // step1: reverse each word
        int start = 0;
        for (int i = 0; i < s.length; i++) {
            if (s[i] == ' ') {
                reverse(s, start, i);
                start = i + 1;
            }
            
            // last word has no space
            if (i == s.length - 1) {
                reverse(s, start, i + 1);
            }
        }
        
        // step2: reverse the whole string
        reverse(s, 0, s.length);
    }
    
    public void reverse(char[] s, int from, int to) {
        int left = from;
        int right = to - 1;
        while (left < right) {
            char temp = s[left];
            s[left] = s[right];
            s[right] = temp;
            
            left += 1;
            right -= 1;
        }
    }
}
```

</p></details>
