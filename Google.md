## Google

- UIImage with URL (fetch and cache)
- Encode and Decode ab10(cd) -> abcdcdcd...
- Matrix rectangle
- Common ancestor of a list of nodes
- A list of emails, remove duplicated

```swift
class Solution {
    func lengthLongestPath(_ input: String) -> Int {
        var stack = [Int]() // stack stores length
        
        // dir \n           level: 0
        // \t subdir2 \n    level: 1
        //  0 1234567
        // \t subdir1 \n    level: 1
        // \t \t file.ext   level: 2
        
        var maxLength = 0
        var lines: [[Character]] = input.characters.split(separator: "\n").map { Array($0) }
        for line in lines {
            let level = (findLastIndex(of: "\t", in: line) ?? -1) + 1 // index starts from 0, + 1 corrects it's level
            
            // stack.count stands for level of current directory
            // need to cd.. if current level is smaller than stack level
            while stack.count > level {
                stack.popLast()
            }
            
            let parentPathLength: Int
            // = stack.last ?? 0
            if let parent = stack.last {
                parentPathLength = parent + 1 // 1 is for "/"
            } else {
                parentPathLength = 0
            }
            
            let currentPathLength = line.count - level // 8 - 1 = 7
            let current = parentPathLength + currentPathLength
            
            stack.append(current)
            
            // If this is a file, record the max length
            if line.index(of: ".") != nil {
                maxLength = max(maxLength, current)
            }
        }
        
        return maxLength
    }
    
    func findLastIndex(of target: Character, in array: [Character]) -> Int? {
        for i in stride(from: array.count - 1, to: -1, by: -1) {
            if array[i] == target {
                return i
            }
        }
        return nil
    }
}
```
