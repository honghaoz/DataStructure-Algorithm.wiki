## String [1/1]

 # | ✥ | Title | Difficulty 
:-:|:-:| :---- | :--------: 
1 | ✅ | [Reverse Words in a String II](#reverse-words-in-a-string-ii) | Medium

*****************************************************************************************************************
#### [Reverse Words in a String II](https://leetcode.com/problems/reverse-words-in-a-string-ii/)

> Given an input string, reverse the string word by word. A word is defined as a sequence of non-space characters.

> The input string does not contain leading or trailing spaces and the words are always separated by a single space.

>
```
For example,
Given s = "the sky is blue",
return "blue is sky the".
```

> Could you do it in-place without allocating extra space?

> Related problem: [Rotate Array](https://github.com/honghaoz/CrackingTheCodingInterview/wiki/Array#rotate-array)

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