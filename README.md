# Longest-Valid-Parentheses
Python solution for the Longest Valid Parentheses problem using a stack-based approach with O(n) time complexity and O(n) space complexity.


# Longest Valid Parentheses

## Problem Statement
Given a string containing only opening `(` and closing `)` parentheses, find the length of the longest valid (well-formed) parentheses substring.

## Approach: Stack

This problem is solved using a stack-based approach.

- Initialize a stack with `-1` as the base index.
- If the current character is `(`, push its index onto the stack.
- If the character is `)`, pop the top element.
- If the stack becomes empty, push the current index as the new base.
- Otherwise, calculate the valid substring length and update the maximum length.

## Python Solution

```python
class Solution:
    def longestValidParentheses(self, s: str) -> int:
        stack = [-1]
        max_length = 0

        for i in range(len(s)):
            if s[i] == '(':
                stack.append(i)
            else:
                stack.pop()

                if not stack:
                    stack.append(i)
                else:
                    max_length = max(max_length, i - stack[-1])

        return max_length
```

## Examples

| Input | Output |
|---|---|
| `"(()"` | `2` |
| `")()())"` | `4` |
| `""` | `0` |

## Complexity Analysis

- **Time Complexity:** O(n) – The string is traversed once.
- **Space Complexity:** O(n) – The stack stores indices of parentheses.

## Language
Python 3

## Topic
Stack | String | Problem Solving
