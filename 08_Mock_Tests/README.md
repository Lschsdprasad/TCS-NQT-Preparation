# 🎯 TCS NQT Mock Test - Complete Simulation

## 📋 Test Overview

**Duration:** 90 minutes  
**Total Questions:** 4 coding problems  
**Difficulty Mix:** 1 Easy + 2 Medium + 1 Medium-Hard  
**Instructions:**

- Solve all problems in any order
- Partial marking for test cases passed
- Focus on correctness first, then optimization
- Handle all edge cases

---

## ⏰ Time Allocation Suggestion

| Problem   | Difficulty  | Time Allocation |
| --------- | ----------- | --------------- |
| Problem 1 | Easy        | 15-20 minutes   |
| Problem 2 | Medium      | 20-25 minutes   |
| Problem 3 | Medium      | 20-25 minutes   |
| Problem 4 | Medium-Hard | 25-30 minutes   |

---

## 📝 Problem 1: Find Missing Number (Easy) ⭐⭐⭐⭐⭐

### Problem Statement

You are given an array containing n distinct numbers taken from `0, 1, 2, ..., n`. Find the one number that is missing from the array.

### Input Format

- First line: `n` (size of array)
- Second line: `n` space-separated integers

### Output Format

- Print the missing number

### Constraints

- 1 ≤ n ≤ 10⁴
- Array contains distinct integers

### Sample Test Cases

**Test Case 1:**

```
Input:
3
3 0 1

Output:
2
```

**Test Case 2:**

```
Input:
4
0 1 3 4

Output:
2
```

**Test Case 3:**

```
Input:
5
5 2 3 1 0

Output:
4
```

### Hints

<details>
<summary>Click to see hint 1</summary>

Think about the sum of first n natural numbers formula.

</details>

<details>
<summary>Click to see hint 2</summary>

Formula: Sum = n × (n + 1) / 2
Missing = Expected Sum - Actual Sum

</details>

### Solution Template (C++)

```cpp
#include <iostream>
using namespace std;

int findMissingNumber(int arr[], int n) {
    // YOUR CODE HERE
}

int main() {
    int n;
    cin >> n;

    int arr[n];
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    cout << findMissingNumber(arr, n) << endl;

    return 0;
}
```

### Complete Solution (Revealed After Attempt)

<details>
<summary>Click to see solution</summary>

```cpp
#include <iostream>
using namespace std;

int findMissingNumber(int arr[], int n) {
    // Calculate expected sum: 0+1+2+...+n
    int expectedSum = (n * (n + 1)) / 2;

    // Calculate actual sum
    int actualSum = 0;
    for (int i = 0; i < n; i++) {
        actualSum += arr[i];
    }

    // Missing number
    return expectedSum - actualSum;
}

// Alternative: XOR approach
int findMissingNumberXOR(int arr[], int n) {
    int xorAll = 0;
    int xorArray = 0;

    // XOR all numbers from 0 to n
    for (int i = 0; i <= n; i++) {
        xorAll ^= i;
    }

    // XOR all array elements
    for (int i = 0; i < n; i++) {
        xorArray ^= arr[i];
    }

    // Missing number
    return xorAll ^ xorArray;
}

int main() {
    int n;
    cin >> n;

    int arr[n];
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }

    cout << findMissingNumber(arr, n) << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Key Points:**

- Use mathematical formula for efficiency
- XOR approach avoids overflow for large numbers
- Both methods are O(1) space
</details>

---

## 📝 Problem 2: Longest Palindromic Substring (Medium) ⭐⭐⭐⭐

### Problem Statement

Given a string `s`, find the length of the longest palindromic substring.

A palindrome reads the same backward as forward (e.g., "racecar", "aba").

### Input Format

- Single line: string `s`

### Output Format

- Print the length of longest palindromic substring

### Constraints

- 1 ≤ length of s ≤ 1000
- String contains only lowercase English letters

### Sample Test Cases

**Test Case 1:**

```
Input:
babad

Output:
3

Explanation: "bab" or "aba" (both length 3)
```

**Test Case 2:**

```
Input:
cbbd

Output:
2

Explanation: "bb" is longest palindrome
```

**Test Case 3:**

```
Input:
racecar

Output:
7

Explanation: Entire string is palindrome
```

**Test Case 4:**

```
Input:
a

Output:
1
```

### Hints

<details>
<summary>Click to see hint 1</summary>

Expand around center approach: Each character can be center of palindrome.

</details>

<details>
<summary>Click to see hint 2</summary>

Consider both odd-length (single center) and even-length (two centers) palindromes.

</details>

### Solution Template (Python)

```python
def longestPalindrome(s):
    # YOUR CODE HERE
    pass

s = input().strip()
print(longestPalindrome(s))
```

### Complete Solution

<details>
<summary>Click to see solution</summary>

```cpp
#include <iostream>
#include <string>
using namespace std;

// Expand around center
int expandAroundCenter(string s, int left, int right) {
    while (left >= 0 && right < s.length() && s[left] == s[right]) {
        left--;
        right++;
    }
    return right - left - 1;
}

int longestPalindrome(string s) {
    if (s.length() < 1) return 0;

    int maxLen = 0;

    for (int i = 0; i < s.length(); i++) {
        // Odd length palindrome (single center)
        int len1 = expandAroundCenter(s, i, i);

        // Even length palindrome (two centers)
        int len2 = expandAroundCenter(s, i, i + 1);

        int len = max(len1, len2);
        maxLen = max(maxLen, len);
    }

    return maxLen;
}

int main() {
    string s;
    cin >> s;

    cout << longestPalindrome(s) << endl;

    return 0;
}
```

**Python Solution:**

```python
def longestPalindrome(s):
    def expandAroundCenter(left, right):
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return right - left - 1

    if len(s) < 1:
        return 0

    max_len = 0

    for i in range(len(s)):
        # Odd length
        len1 = expandAroundCenter(i, i)
        # Even length
        len2 = expandAroundCenter(i, i + 1)

        max_len = max(max_len, len1, len2)

    return max_len

s = input().strip()
print(longestPalindrome(s))
```

**Time Complexity:** O(n²)  
**Space Complexity:** O(1)

**Approach:**

- Expand around each character as potential center
- Check both odd and even length palindromes
- Track maximum length found
</details>

---

## 📝 Problem 3: Matrix Diagonal Sum (Medium) ⭐⭐⭐⭐

### Problem Statement

Given a square matrix `mat`, return the sum of the matrix diagonals.

Only include the sum of all elements on the **primary diagonal** and **secondary diagonal** that are not part of both diagonals.

### Input Format

- First line: `n` (matrix size n×n)
- Next n lines: `n` space-separated integers per row

### Output Format

- Print the sum of diagonals

### Constraints

- 1 ≤ n ≤ 100
- 1 ≤ mat[i][j] ≤ 100

### Sample Test Cases

**Test Case 1:**

```
Input:
3
1 2 3
4 5 6
7 8 9

Output:
25

Explanation:
Primary diagonal: 1 + 5 + 9 = 15
Secondary diagonal: 3 + 5 + 7 = 15
Middle element 5 counted twice, so: 15 + 15 - 5 = 25
```

**Test Case 2:**

```
Input:
4
1 1 1 1
1 1 1 1
1 1 1 1
1 1 1 1

Output:
8

Explanation:
Primary: 1+1+1+1 = 4
Secondary: 1+1+1+1 = 4
No overlap for even size
Total: 4 + 4 = 8
```

**Test Case 3:**

```
Input:
1
5

Output:
5

Explanation: Only one element
```

### Hints

<details>
<summary>Click to see hint 1</summary>

Primary diagonal: elements where row == col (i == j)

</details>

<details>
<summary>Click to see hint 2</summary>

Secondary diagonal: elements where row + col == n - 1

</details>

<details>
<summary>Click to see hint 3</summary>

For odd-sized matrix, middle element is counted twice - subtract it once.

</details>

### Solution Template (Java)

```java
import java.util.Scanner;

public class MatrixDiagonalSum {
    static int diagonalSum(int[][] mat) {
        // YOUR CODE HERE
        return 0;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        int[][] mat = new int[n][n];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                mat[i][j] = sc.nextInt();
            }
        }

        System.out.println(diagonalSum(mat));
    }
}
```

### Complete Solution

<details>
<summary>Click to see solution</summary>

```cpp
#include <iostream>
using namespace std;

int diagonalSum(int mat[][100], int n) {
    int sum = 0;

    for (int i = 0; i < n; i++) {
        // Primary diagonal
        sum += mat[i][i];

        // Secondary diagonal
        sum += mat[i][n - 1 - i];
    }

    // If odd size, subtract middle element (counted twice)
    if (n % 2 == 1) {
        sum -= mat[n / 2][n / 2];
    }

    return sum;
}

int main() {
    int n;
    cin >> n;

    int mat[100][100];

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            cin >> mat[i][j];
        }
    }

    cout << diagonalSum(mat, n) << endl;

    return 0;
}
```

**Python Solution:**

```python
def diagonalSum(mat):
    n = len(mat)
    total = 0

    for i in range(n):
        # Primary diagonal
        total += mat[i][i]
        # Secondary diagonal
        total += mat[i][n - 1 - i]

    # Subtract middle if odd size
    if n % 2 == 1:
        total -= mat[n // 2][n // 2]

    return total

n = int(input())
mat = []
for _ in range(n):
    row = list(map(int, input().split()))
    mat.append(row)

print(diagonalSum(mat))
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Key Observations:**

- Single loop through rows
- Access both diagonals simultaneously
- Handle odd/even size differently
</details>

---

## 📝 Problem 4: Valid Parentheses with Removal (Medium-Hard) ⭐⭐⭐⭐

### Problem Statement

Given a string containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, along with lowercase letters.

Determine the **minimum number of parentheses** you need to remove to make the string valid.

A string is valid if:

1. Open brackets are closed by the same type
2. Open brackets are closed in the correct order
3. Every close bracket has a corresponding open bracket of the same type

### Input Format

- Single line: string `s`

### Output Format

- Print minimum number of removals needed

### Constraints

- 1 ≤ length of s ≤ 10⁵
- String contains only `(){}[]` and lowercase letters

### Sample Test Cases

**Test Case 1:**

```
Input:
lee(t(c)o)de)

Output:
1

Explanation: Remove one ')', string becomes "lee(t(c)o)de" which is valid
```

**Test Case 2:**

```
Input:
a)b(c)d

Output:
1

Explanation: Remove the first ')'
```

**Test Case 3:**

```
Input:
))((

Output:
4

Explanation: All brackets are invalid, remove all 4
```

**Test Case 4:**

```
Input:
(a(b(c)d)e)

Output:
0

Explanation: Already valid
```

### Hints

<details>
<summary>Click to see hint 1</summary>

Use stack to track unmatched opening brackets.

</details>

<details>
<summary>Click to see hint 2</summary>

Count unmatched closing brackets separately.

</details>

<details>
<summary>Click to see hint 3</summary>

Answer = unmatched opening + unmatched closing

</details>

### Solution Template (C++)

```cpp
#include <iostream>
#include <string>
using namespace std;

int minRemoveToMakeValid(string s) {
    // YOUR CODE HERE
}

int main() {
    string s;
    cin >> s;

    cout << minRemoveToMakeValid(s) << endl;

    return 0;
}
```

### Complete Solution

<details>
<summary>Click to see solution</summary>

```cpp
#include <iostream>
#include <string>
#include <stack>
using namespace std;

int minRemoveToMakeValid(string s) {
    stack<int> st;
    int unmatchedClose = 0;

    for (int i = 0; i < s.length(); i++) {
        char c = s[i];

        if (c == '(' || c == '{' || c == '[') {
            st.push(i);
        } else if (c == ')' || c == '}' || c == ']') {
            // Check if matching bracket type
            if (!st.empty()) {
                char top = s[st.top()];
                if ((c == ')' && top == '(') ||
                    (c == '}' && top == '{') ||
                    (c == ']' && top == '[')) {
                    st.pop();  // Valid pair
                } else {
                    unmatchedClose++;  // Wrong type
                }
            } else {
                unmatchedClose++;  // No opening bracket
            }
        }
        // Ignore letters
    }

    // Unmatched opening brackets remaining in stack
    int unmatchedOpen = st.size();

    return unmatchedOpen + unmatchedClose;
}

int main() {
    string s;
    cin >> s;

    cout << minRemoveToMakeValid(s) << endl;

    return 0;
}
```

**Python Solution:**

```python
def minRemoveToMakeValid(s):
    stack = []
    unmatched_close = 0

    bracket_pairs = {'(': ')', '{': '}', '[': ']'}
    closing = set(')}]')

    for i, char in enumerate(s):
        if char in bracket_pairs:  # Opening bracket
            stack.append((i, char))
        elif char in closing:  # Closing bracket
            if stack:
                top_idx, top_char = stack[-1]
                if bracket_pairs.get(top_char) == char:
                    stack.pop()  # Valid match
                else:
                    unmatched_close += 1  # Wrong type
            else:
                unmatched_close += 1  # No opening

    unmatched_open = len(stack)

    return unmatched_open + unmatched_close

s = input().strip()
print(minRemoveToMakeValid(s))
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

**Algorithm:**

1. Use stack for opening brackets
2. On closing bracket, check if matches top of stack
3. Count unmatched closing brackets
4. Stack size at end = unmatched opening brackets
5. Total removals = unmatched opening + unmatched closing
</details>

---

## 📊 Self-Evaluation Checklist

After completing the mock test:

### Problem 1 (Missing Number)

- [ ] Passes all sample test cases
- [ ] Handles edge case: n = 1
- [ ] Handles edge case: missing number is 0
- [ ] Handles edge case: missing number is n
- [ ] Time complexity: O(n)
- [ ] Space complexity: O(1)

### Problem 2 (Longest Palindrome)

- [ ] Passes all sample test cases
- [ ] Handles single character
- [ ] Handles no palindrome (all different chars)
- [ ] Handles entire string as palindrome
- [ ] Considers both odd and even length palindromes

### Problem 3 (Matrix Diagonal)

- [ ] Passes all sample test cases
- [ ] Handles 1×1 matrix
- [ ] Handles even-sized matrix
- [ ] Handles odd-sized matrix correctly (middle element)
- [ ] Time complexity: O(n)

### Problem 4 (Valid Parentheses)

- [ ] Passes all sample test cases
- [ ] Handles all bracket types
- [ ] Handles letters in string
- [ ] Handles empty/no brackets
- [ ] Handles mismatched bracket types

---

## 🎯 Expected Scores

| Score        | Performance | Feedback                     |
| ------------ | ----------- | ---------------------------- |
| 4/4 problems | Excellent   | TCS NQT ready!               |
| 3/4 problems | Good        | Practice medium problems     |
| 2/4 problems | Average     | Review fundamentals          |
| 1/4 problems | Needs Work  | Focus on easy problems first |

---

## 📚 Post-Test Analysis

### If you struggled with:

**Problem 1:** Review array traversal, mathematical formulas  
→ Go to: `01_Basics/` and `03_Data_Structures/Arrays/`

**Problem 2:** Review string manipulation, two-pointer technique  
→ Go to: `03_Data_Structures/Strings/` and `06_Coding_Patterns/Two_Pointer/`

**Problem 3:** Review 2D arrays, matrix operations  
→ Go to: `03_Data_Structures/Arrays/` (2D array section)

**Problem 4:** Review stack operations, string parsing  
→ Go to: `03_Data_Structures/Stack/` and practice parentheses problems

---

## 💡 TCS NQT Exam Tips

1. **Read Carefully:** Understand problem completely before coding
2. **Sample Tests:** Verify your logic with samples first
3. **Edge Cases:** Think about boundary conditions
4. **Compile & Test:** Always test code before submission
5. **Time Management:** Don't get stuck on one problem
6. **Partial Credit:** Even partial solution earns marks

---

**Good luck with your TCS NQT preparation!** 🚀

_Practice more mock tests in different combinations to simulate real exam conditions._
