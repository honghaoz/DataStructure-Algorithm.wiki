## Array [24/30]

 # | ✥ | Title | Difficulty | Time | Space |
:-:|:-:| :---- | :--------: | :--: | :---: |
1 | ✅ | [Summary Ranges](#summary-ranges) | Medium | O(n) | O(n)
2 | ✅ | [Majority Element](#majority-element)| Easy | O(n) | O(1)
3 | ✅ | [Majority Element II](#majority-element-ii)| Easy | O(n) | O(1)
4 | ✅ | [Intersection of Two Arrays](#intersection-of-two-arrays)| Easy | O(n) | O(n)
5 | ✅ | [Intersection of Two Arrays II](#intersection-of-two-arrays-ii) | Easy| O(nlogn)| O(n)
6 | ✅ | [Contains Duplicate](#contains-duplicate)| Easy | O(n) | O(n)
7 | ✅ | [Contains Duplicate II](#contains-duplicate-ii)| Easy| O(n)| O(n)|
8 | ✅ | [Remove Duplicates from Sorted Array](#remove-duplicates-from-sorted-array)| Easy| O(n)| O(1)|
9 | ✅ | [Remove Duplicates from Sorted Array II](#remove-duplicates-from-sorted-array-ii)| Medium| O(n)| O(1)|
10 | ✅ | [Move Zeroes](#move-zeroes)| Easy| O(n)| O(1)|
11 | ✅ | [Remove Element](#remove-element)| Easy| O(n)| O(1)|
12 | ✅ | [Two Sum](#two-sum)| Easy| O(n)| O(nC2)|
13 | ✅ | [3Sum](#3sum)| Medium| O(n^2)| O(nC3)|
14 | ✅ | [3Sum Closest](#3sum-closest)| Medium| O(n^2)| O(nC3)|
15 | ✅ | [4Sum](#4sum)| Medium| O(n^3)| O(nC4)|
16 | ❌ | [Shortest Word Distance](#shortest-word-distance) | Easy | O(n) | O(1)
17 | ❌ | [Shortest Word Distance II](#shortest-word-distance-ii) | - | - | -
18 | ❌ | [Shortest Word Distance III](#shortest-word-distance-iii) | - | - | -
19 | ✅ | [Maximum Size Subarray Sum Equals k](#maximum-size-subarray-sum-equals-k)| Easy| O(n)| O(n)|
20 | ✅ | [Product of Array Except Self](#product-of-array-except-self)| Medium| O(n)| O(n)|
21 | ✅ | [Rotate Array](#rotate-array)| Easy| O(n)| O(1)|
22 | ✅ | [Rotate Image](#rotate-image)| Medium| O(n^2)| O(1)|
23 | ✅ | [Spiral Matrix](#spiral-matrix)| Medium| O(n^2)| O(1)|
24 | ✅ | [Spiral Matrix II](#spiral-matrix-ii)| Medium| O(n^2)| O(1)|
25 | ✅ | [Valid Sudoku](#valid-sudoku)| Easy| O(n^2)| O(n)|
26 | ❌ | [Set Matrix Zeroes](#set-matrix-zeroes) | Medium | O(n^2) | O(1)
27 | ❌ | [Next Permutation](#next-permutation) | Medium | O(n) | O(1)
28 | ❌ | [Gas Station](#gas-station) | Medium | O(n) | O(1)
29 | ✅ | [Sliding Window Maximum](#sliding-window-maximum)| Hard| O(n)| O(n)|
30 | ✅ | [Longest Consecutive Sequence](#longest-consecutive-sequence)| Hard| O(n)| O(n)|

*****************************************************************************************************************
#### [Summary Ranges](https://leetcode.com/problems/summary-ranges/)

> Given a sorted integer array without duplicates, return the summary of its ranges.

> For example, given [0,1,2,4,5,7], return ["0->2","4->5","7"].

<details><summary>Straight forward method</summary><p>

```swift
// Go through from left to right, if found any gaps (nums[i] - nums[i - 1] > 1), construct a string and append it to `res`
class Solution {
    func summaryRanges(_ nums: [Int]) -> [String] {
        var res: [String] = []
        
        if nums.count == 0 {
            return res
        }
        
        var start = 0 // last start index
        for i in 0..<nums.count {
            // if i is the last index, process and break
            if i == nums.count - 1 {
                if start == i {
                    res.append("\(nums[i])")
                }
                else {
                    res.append("\(nums[start])->\(nums[i])")
                }
                break
            }
            
            // No gap, continue
            if nums[i + 1] - nums[i] == 1 {
                continue
            }
            // Process a new string and update start index
            else {
                if start == i {
                    res.append("\(nums[i])")
                }
                else {
                    res.append("\(nums[start])->\(nums[i])")
                }
                start = i + 1
            }
        }
        
        return res
        
        // [1] -> "1"
        // [1,3] -> "1", "3"
        // [1,2,3] -> "1->3"
        // [1,2,3,5,6,9] -> "1->3", "5->6", "9"
        //            s
        //            i
    }
}
```

```objective-c
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Solution: NSObject
  
+ (NSArray *)summaryRange:(NSArray *)nums;

@end

@implementation Solution
  
+ (NSArray *)summaryRange:(NSArray *)nums
{
    NSMutableArray *res = [NSMutableArray new];
    
    if (nums.count == 0) {
        return res;
    }
  
    NSInteger start = 0;
    for (NSInteger i = 0; i < nums.count; i++) {
        if (i == nums.count - 1) {
            if (start == i) {
                [res addObject:[NSString stringWithFormat:@"%@", nums[i]]];
            }
            else {
                [res addObject:[NSString stringWithFormat:@"%@->%@", nums[start], nums[i]]];
            }
            break;
        }
    
        if ([nums[i + 1] integerValue] - [nums[i] integerValue] == 1) {
            continue;
        }
        else {
            if (start == i) {
                [res addObject:[NSString stringWithFormat:@"%ld", (long)[nums[i] integerValue]]];
            }
            else {
                [res addObject:[NSString stringWithFormat:@"%ld->%ld", (long)[nums[start] integerValue], (long)[nums[i] integerValue]]];
            }
            start = i + 1;
        }
    }
    return res;
}

@end

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSArray *nums = @[@1, @2, @3, @5, @6, @8];
        NSArray *res = [Solution summaryRange:nums];
        NSLog(@"%@", [NSString stringWithFormat:@"%@", res]);
    }
}
```

</p></details>

<details><summary>Functional Way</summary><p>

```swift
// 先go through numbers，在gap处插入separator (nums[0] - 1, because it's a sorted array, this is guaranteed to be a good separator)，然后split by separator，then process each segment
class Solution {
    func summaryRanges(_ nums: [Int]) -> [String] {
        guard nums.count > 1 else { return nums.map { return "\($0)" } }
        
        let separator = nums[0] - 1
        var processedNums: [Int] = []
        for num in nums {
            if let lastNum = processedNums.last {
                if num - lastNum > 1 {
                    processedNums.append(separator)
                }
                processedNums.append(num)
            } else {
                processedNums.append(num)
            }
        }
        
        let segments = processedNums.split(separator: separator)
        return segments.map { segment -> String in
            guard let first = segment.first, let last = segment.last else {
                return ""
            }
            
            if first == last {
                return "\(first)"
            } else {
                return "\(first)->\(last)"
            }
        }
    }
}
```

</p></details>

*****************************************************************************************************************
#### [Majority Element](https://leetcode.com/problems/majority-element/)
> Given an array of size n, find the majority element. 

> The majority element is the element that appears more than ⌊ n/2 ⌋ times.

> You may assume that the array is non-empty and the majority element always exist in the array.


<details><summary>Use dictionary</summary><p>
```swift
// Use a dictionary to record num frequency
class Solution {
    func majorityElement(_ nums: [Int]) -> Int {
        var numCount: [Int : Int] = [:]
        var major: Int = nums[0]
        nums.forEach {
            if let count = numCount[$0] {
                numCount[$0] = count + 1
                if count + 1 > nums.count / 2 {
                    major = $0
                }
            } else {
                numCount[$0] = 1
            }
        }
        
        return major
    }
}
```
</p></details>

<details><summary>Use Count</summary><p>

```swift
// A better solution, just use a count
class Solution {
    func majorityElement(_ nums: [Int]) -> Int {
        if nums.count == 0 {
            // never goes here
            return 0
        }
        
        var count = 1
        var major = nums[0]
        
        for i in 1..<nums.count {
            if nums[i] == major {
                count += 1
            } else {
                count -= 1
            }
            
            if count == 0 {
                major = nums[i]
                count = 1
            }
        }
        
        return major
    }
}
```

```objective-c
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Solution: NSObject
  
+ (NSInteger)majorityElement:(NSArray *)nums;

@end

@implementation Solution
  
+ (NSInteger)majorityElement:(NSArray *)nums
{
    if (nums.count == 0) {
        return 0;
    }
    
    NSInteger count = 1;
    NSInteger major = [nums[0] integerValue];
    
    for (int i = 1; i < nums.count; i++) {
        if ([nums[i] integerValue] == major) {
            count += 1;
        }
        else {
            count -= 1;
        }
        
        if (count == 0) {
            major = [nums[i] integerValue];
            count = 1;
        }
    }
    
    return major;
}

@end

int main (int argc, const char * argv[])
{
    @autoreleasepool {
        NSArray *nums = @[@1, @2, @2, @2, @6, @8];
        NSInteger res = [Solution majorityElement:nums];
        NSLog(@"%@", [NSString stringWithFormat:@"%ld", (long)res]);
    }
}
```

</p></details>


*****************************************************************************************************************
#### [Majority Element II](https://leetcode.com/problems/majority-element-ii/)
> Given an integer array of size n, find all elements that appear more than ⌊ n/3 ⌋ times. The algorithm should run in linear time and in O(1) space.

<details><summary>Use 2 Count</summary><p>
```swift
// Since there are at most 2 major elements, use two `count`s and `major`s to record majors, and needs to verify those potential majors are actually majors. 
class Solution {
    func majorityElement(_ nums: [Int]) -> [Int] {
        var count1 = 0
        var count2 = 0
        var major1: Int?
        var major2: Int?
        
        for num in nums {
            if let major1 = major1, major1 == num {
                count1 += 1
            }
            else if let major2 = major2, major2 == num {
                count2 += 1
            }
            else if count1 == 0 {
                major1 = num
                count1 += 1
            }
            else if count2 == 0 {
                major2 = num
                count2 += 1
            }
            else {
                count1 -= 1
                count2 -= 1
            }
        }
        
        count1 = 0
        count2 = 0
        for num in nums {
            if num == major1 {
                count1 += 1
            }
            else if num == major2 {
                count2 += 1
            }
        }
        
        var res = [Int]()
        if count1 > nums.count / 3 {
            res.append(major1!)
        }
        if count2 > nums.count / 3 {
            res.append(major2!)
        }
        
        return res
    }
}
```
</p></details>


*****************************************************************************************************************
#### [Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/)
> Given two arrays, write a function to compute their intersection.

> Example:
> Given nums1 = [1, 2, 2, 1], nums2 = [2, 2], return [2].

> Note:
> Each element in the result must be unique.
> The result can be in any order.

<details><summary>Use Set</summary><p>
```swift
class Solution {
    func intersection(_ nums1: [Int], _ nums2: [Int]) -> [Int] {
        var results = Set<Int>()
		
		for num1 in nums1 {
			for num2 in nums2 {
				if num1 == num2 {
					results.insert(num1)
				}
			}
		}
		
		return Array(results)
    }
}
```
</p></details>

<details><summary>Set Intersection</summary><p>
```swift
class Solution {
    func intersection(_ nums1: [Int], _ nums2: [Int]) -> [Int] {
        return Array(Set<Int>(nums1).intersection(Set<Int>(nums2)))
    }
}
```
</p></details>

*****************************************************************************************************************
#### [Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/)

*****************************************************************************************************************
#### [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)

*****************************************************************************************************************
#### [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/)

*****************************************************************************************************************
#### [Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

*****************************************************************************************************************
#### [Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)

*****************************************************************************************************************
#### [Move Zeroes](https://leetcode.com/problems/move-zeroes/)

*****************************************************************************************************************
#### [Remove Element](https://leetcode.com/problems/remove-element/)

*****************************************************************************************************************
#### [Two Sum](https://leetcode.com/problems/two-sum/)

*****************************************************************************************************************
#### [3Sum](https://leetcode.com/problems/3sum/)

*****************************************************************************************************************
#### [3Sum Closest](https://leetcode.com/problems/3sum-closest/)

*****************************************************************************************************************
#### [4Sum](https://leetcode.com/problems/4sum/)

*****************************************************************************************************************
#### [Shortest Word Distance](https://leetcode.com/problems/shortest-word-distance)

*****************************************************************************************************************
#### [Shortest Word Distance II](https://leetcode.com/problems/shortest-word-distance-ii)

*****************************************************************************************************************
#### [Shortest Word Distance III](https://leetcode.com/problems/shortest-word-distance-iii)

*****************************************************************************************************************
#### [Maximum Size Subarray Sum Equals k](https://leetcode.com/problems/maximum-size-subarray-sum-equals-k/)

*****************************************************************************************************************
#### [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)

*****************************************************************************************************************
#### [Rotate Array](https://leetcode.com/problems/rotate-array/)

*****************************************************************************************************************
#### [Rotate Image](https://leetcode.com/problems/rotate-image/)

*****************************************************************************************************************
#### [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/)

*****************************************************************************************************************
#### [Spiral Matrix II](https://leetcode.com/problems/spiral-matrix-ii/)

*****************************************************************************************************************
#### [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/)

*****************************************************************************************************************
#### [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)

*****************************************************************************************************************
#### [Next Permutation](https://leetcode.com/problems/next-permutation/)

*****************************************************************************************************************
#### [Gas Station](https://leetcode.com/problems/gas-station/)

*****************************************************************************************************************
#### [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)

*****************************************************************************************************************
#### [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)