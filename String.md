## String [1/1]

 # | ✥ | Title | Difficulty 
:-:|:-:| :---- | :--------: 
1 | ⛔️ | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Easy
2 | ✅ | [Count and Say](https://leetcode.com/problems/count-and-say/)| Easy
3 | ✅ | [Flip Game](https://leetcode.com/problems/flip-game/)| Easy
4 | ✅ | [Implement strStr()](https://leetcode.com/problems/implement-strstr/)| Easy
5 | ✅ | [Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)| Easy
6 | ✅ | [Reverse String](https://leetcode.com/problems/reverse-string/)| Easy
7 | ✅ | [Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/)| Easy
8 | ✅ | [Length of Last Word](https://leetcode.com/problems/length-of-last-word/)| Easy
9 | ✅ | [Palindrome Permutation](https://leetcode.com/problems/palindrome-permutation/)| Easy
10 | ✅ | [Valid Anagram](https://leetcode.com/problems/valid-anagram/)| Easy
11 | ✅ | [Ransom Note](https://leetcode.com/problems/ransom-note/)| Easy
12 | ✅ | [Group Anagrams](https://leetcode.com/problems/anagrams/)| Medium
13 | ✅ | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)| Easy
14 | ✅ | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) ★ | Medium
15 | ⛔️ | [One Edit Distance](https://leetcode.com/problems/one-edit-distance/)| Medium
16 | ✅ | [Word Pattern](https://leetcode.com/problems/word-pattern/)| Easy
17 | ⛔️ | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Hard
18 | ✅ | [Text Justification](https://leetcode.com/problems/text-justification/)| Hard
19 | ✅ | [Reverse Words in a String II](#reverse-words-in-a-string-ii) | Medium

*****************************************************************************************************************
#### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
> 

<details><summary>Solution Summary</summary><p>
```swift
// Swift
```
</p></details>

*****************************************************************************************************************
#### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
> 

<details><summary>Solution Summary</summary><p>
```swift
// Swift
```
</p></details>

*****************************************************************************************************************
#### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
> 

<details><summary>Solution Summary</summary><p>
```swift
// Swift
```
</p></details>

*****************************************************************************************************************
#### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
> 

<details><summary>Solution Summary</summary><p>
```swift
// Swift
```
</p></details>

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
// Java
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

```objective-c
// Objective-C
+ (void)reverseWords:(NSMutableString *)s
{
	// step1: reverse each word
	NSInteger start = 0;
	for (NSInteger i = 0; i < s.length; i++) {
		if ([[s substringWithRange:NSMakeRange(i, 1)] isEqualTo:@" "]) {
			[self reverse:s from:start to:i];
			start = i + 1;
		}
		
		if (i == s.length - 1) {
			[self reverse:s from:start to:i + 1];
		}
	}
	
	// step2: reverse the whole string
	[self reverse:s from:0 to:s.length];
}

+ (void)reverse:(NSMutableString *)s from:(NSInteger)from to:(NSInteger)to
{
	NSInteger left = from;
	NSInteger right = to - 1;
	while (left < right) {
		NSString *temp = [s substringWithRange:NSMakeRange(left, 1)];
		[s replaceCharactersInRange:NSMakeRange(left, 1)
						 withString:[s substringWithRange:NSMakeRange(right, 1)]];
		[s replaceCharactersInRange:NSMakeRange(right, 1)
						 withString:temp];
		
		left += 1;
		right -= 1;
	}
}
```

</p></details>