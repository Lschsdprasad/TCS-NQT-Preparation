# 🔄 Recursion - Complete Guide

## Overview

**Recursion** is a technique where a function calls itself to solve a problem by breaking it into smaller subproblems.

**Key Principle:** Solve smaller version of same problem.

---

## 📚 Table of Contents

1. [Recursion Basics](#recursion-basics)
2. [Types of Recursion](#types-of-recursion)
3. [Classic Problems](#classic-problems)
4. [Recursion with Backtracking](#recursion-with-backtracking)
5. [TCS NQT Problems](#tcs-nqt-problems)

---

## Recursion Basics

### Components of Recursion

1. **Base Case:** Condition to stop recursion
2. **Recursive Case:** Function calls itself with modified input

### Structure

```cpp
returnType function(parameters) {
    // Base case
    if (condition) {
        return baseValue;
    }

    // Recursive case
    return function(modifiedParameters);
}
```

---

### Simple Example: Factorial

```cpp
#include <iostream>
using namespace std;

int factorial(int n) {
    // Base case
    if (n == 0 || n == 1) {
        return 1;
    }

    // Recursive case
    return n * factorial(n - 1);
}

int main() {
    int n = 5;
    cout << "Factorial of " << n << " = " << factorial(n) << endl;

    return 0;
}
```

**Dry Run:**

```
factorial(5)
= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 5 * 4 * 3 * 2 * 1
= 120
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n) - recursion stack

---

## Types of Recursion

### 1. Direct Recursion ⭐⭐⭐⭐⭐

Function calls itself directly.

```cpp
void directRecursion(int n) {
    if (n <= 0) return;

    cout << n << " ";
    directRecursion(n - 1);  // Direct call
}
```

---

### 2. Indirect Recursion ⭐⭐⭐

Function A calls Function B, which calls Function A.

```cpp
void functionB(int n);

void functionA(int n) {
    if (n <= 0) return;
    cout << "A" << n << " ";
    functionB(n - 1);
}

void functionB(int n) {
    if (n <= 0) return;
    cout << "B" << n << " ";
    functionA(n - 1);
}
```

---

### 3. Tail Recursion ⭐⭐⭐⭐

Recursive call is the last operation.

```cpp
// Tail recursive
void printN(int n) {
    if (n == 0) return;

    cout << n << " ";
    printN(n - 1);  // Last statement
}

// NOT tail recursive
void printNReverse(int n) {
    if (n == 0) return;

    printNReverse(n - 1);
    cout << n << " ";  // Recursive call not last
}
```

**Advantage:** Can be optimized by compiler to iterative.

---

### 4. Head Recursion ⭐⭐⭐

Recursive call is the first operation.

```cpp
void headRecursion(int n) {
    if (n == 0) return;

    headRecursion(n - 1);  // First statement
    cout << n << " ";
}
```

---

### 5. Tree Recursion ⭐⭐⭐⭐

Function makes multiple recursive calls.

```cpp
void treeRecursion(int n) {
    if (n <= 0) return;

    cout << n << " ";
    treeRecursion(n - 1);  // First recursive call
    treeRecursion(n - 1);  // Second recursive call
}
```

---

## Classic Problems

### 1. Fibonacci Series ⭐⭐⭐⭐⭐

**Problem:** Find nth Fibonacci number.

```cpp
#include <iostream>
using namespace std;

int fibonacci(int n) {
    // Base cases
    if (n == 0) return 0;
    if (n == 1) return 1;

    // Recursive case
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    int n = 10;
    cout << "Fibonacci(" << n << ") = " << fibonacci(n) << endl;

    return 0;
}
```

**Recursion Tree:**

```
            fib(5)
           /      \
        fib(4)    fib(3)
        /  \      /   \
     fib(3) fib(2) fib(2) fib(1)
     /  \   /  \   /  \
  fib(2) fib(1)...
```

**Time Complexity:** O(2ⁿ) - exponential!  
**Space Complexity:** O(n) - recursion depth

**Optimization:** Use dynamic programming (memoization).

---

### 2. Power Function ⭐⭐⭐⭐⭐

**Problem:** Calculate x^n efficiently.

```cpp
long long power(long long x, int n) {
    // Base case
    if (n == 0) return 1;

    // Recursive case
    long long half = power(x, n / 2);

    if (n % 2 == 0) {
        return half * half;
    } else {
        return x * half * half;
    }
}
```

**Time Complexity:** O(log n)  
**Space Complexity:** O(log n)

---

### 3. Sum of Digits ⭐⭐⭐⭐

```cpp
int sumOfDigits(int n) {
    if (n == 0) return 0;

    return (n % 10) + sumOfDigits(n / 10);
}

// Example: sumOfDigits(12345) = 1+2+3+4+5 = 15
```

---

### 4. Reverse a String ⭐⭐⭐⭐

```cpp
#include <iostream>
using namespace std;

void reverseString(string& s, int start, int end) {
    // Base case
    if (start >= end) return;

    // Swap and recurse
    swap(s[start], s[end]);
    reverseString(s, start + 1, end - 1);
}

int main() {
    string s = "hello";
    reverseString(s, 0, s.length() - 1);
    cout << s << endl;  // "olleh"

    return 0;
}
```

---

### 5. Check Palindrome ⭐⭐⭐⭐

```python
def isPalindrome(s, start, end):
    # Base case
    if start >= end:
        return True

    # Check first and last
    if s[start] != s[end]:
        return False

    # Recursive case
    return isPalindrome(s, start + 1, end - 1)

s = "racecar"
print(isPalindrome(s, 0, len(s) - 1))  # True
```

---

### 6. Tower of Hanoi ⭐⭐⭐⭐⭐

**Problem:** Move n disks from source to destination using auxiliary.

**Rules:**

1. Only one disk at a time
2. Larger disk cannot be on smaller

```cpp
void towerOfHanoi(int n, char source, char dest, char aux) {
    // Base case
    if (n == 1) {
        cout << "Move disk 1 from " << source << " to " << dest << endl;
        return;
    }

    // Move n-1 disks from source to aux
    towerOfHanoi(n - 1, source, aux, dest);

    // Move nth disk from source to dest
    cout << "Move disk " << n << " from " << source << " to " << dest << endl;

    // Move n-1 disks from aux to dest
    towerOfHanoi(n - 1, aux, dest, source);
}

int main() {
    int n = 3;
    towerOfHanoi(n, 'A', 'C', 'B');

    return 0;
}
```

**Output for n=3:**

```
Move disk 1 from A to C
Move disk 2 from A to B
Move disk 1 from C to B
Move disk 3 from A to C
Move disk 1 from B to A
Move disk 2 from B to C
Move disk 1 from A to C
```

**Time Complexity:** O(2ⁿ)  
**Moves Required:** 2ⁿ - 1

---

### 7. Generate All Subsets ⭐⭐⭐⭐

```cpp
#include <iostream>
#include <vector>
using namespace std;

void generateSubsets(vector<int>& arr, int index, vector<int>& current) {
    // Base case: reached end
    if (index == arr.size()) {
        // Print current subset
        cout << "{ ";
        for (int x : current) {
            cout << x << " ";
        }
        cout << "}" << endl;
        return;
    }

    // Include current element
    current.push_back(arr[index]);
    generateSubsets(arr, index + 1, current);
    current.pop_back();

    // Exclude current element
    generateSubsets(arr, index + 1, current);
}

int main() {
    vector<int> arr = {1, 2, 3};
    vector<int> current;

    cout << "All subsets:" << endl;
    generateSubsets(arr, 0, current);

    return 0;
}
```

**Output:**

```
{ 1 2 3 }
{ 1 2 }
{ 1 3 }
{ 1 }
{ 2 3 }
{ 2 }
{ 3 }
{ }
```

**Time Complexity:** O(2ⁿ)

---

## Recursion with Backtracking

### 1. Print All Permutations ⭐⭐⭐⭐⭐

```cpp
void permute(string& s, int start, int end) {
    // Base case
    if (start == end) {
        cout << s << endl;
        return;
    }

    for (int i = start; i <= end; i++) {
        // Swap
        swap(s[start], s[i]);

        // Recurse
        permute(s, start + 1, end);

        // Backtrack
        swap(s[start], s[i]);
    }
}

int main() {
    string s = "ABC";
    permute(s, 0, s.length() - 1);

    return 0;
}
```

**Output:**

```
ABC
ACB
BAC
BCA
CAB
CBA
```

---

### 2. N-Queens Problem ⭐⭐⭐⭐⭐

**Problem:** Place N queens on N×N board so no two attack each other.

```cpp
bool isSafe(vector<vector<int>>& board, int row, int col, int n) {
    // Check column
    for (int i = 0; i < row; i++) {
        if (board[i][col] == 1)
            return false;
    }

    // Check upper left diagonal
    for (int i = row, j = col; i >= 0 && j >= 0; i--, j--) {
        if (board[i][j] == 1)
            return false;
    }

    // Check upper right diagonal
    for (int i = row, j = col; i >= 0 && j < n; i--, j++) {
        if (board[i][j] == 1)
            return false;
    }

    return true;
}

bool solveNQueens(vector<vector<int>>& board, int row, int n) {
    // Base case: all queens placed
    if (row >= n)
        return true;

    for (int col = 0; col < n; col++) {
        if (isSafe(board, row, col, n)) {
            board[row][col] = 1;  // Place queen

            if (solveNQueens(board, row + 1, n))
                return true;

            board[row][col] = 0;  // Backtrack
        }
    }

    return false;
}
```

---

## TCS NQT Problems

### Problem 1: Print 1 to N ⭐⭐⭐⭐⭐

```cpp
void print1ToN(int n) {
    if (n == 0) return;

    print1ToN(n - 1);  // Recursive call first
    cout << n << " ";  // Print after
}

// Output for n=5: 1 2 3 4 5
```

---

### Problem 2: Print N to 1 ⭐⭐⭐⭐⭐

```cpp
void printNTo1(int n) {
    if (n == 0) return;

    cout << n << " ";  // Print first
    printNTo1(n - 1);  // Then recursive call
}

// Output for n=5: 5 4 3 2 1
```

---

### Problem 3: Sum of Array ⭐⭐⭐⭐

```python
def arraySum(arr, n):
    if n == 0:
        return 0

    return arr[n-1] + arraySum(arr, n-1)

arr = [1, 2, 3, 4, 5]
print(arraySum(arr, len(arr)))  # 15
```

---

### Problem 4: Binary Search (Recursive) ⭐⭐⭐⭐⭐

```java
public class RecursiveBinarySearch {
    static int binarySearch(int[] arr, int left, int right, int target) {
        if (left > right) {
            return -1;
        }

        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            return mid;
        }
        else if (arr[mid] < target) {
            return binarySearch(arr, mid + 1, right, target);
        }
        else {
            return binarySearch(arr, left, mid - 1, target);
        }
    }

    public static void main(String[] args) {
        int[] arr = {2, 3, 4, 10, 40};
        int target = 10;

        int result = binarySearch(arr, 0, arr.length - 1, target);
        System.out.println("Found at index: " + result);
    }
}
```

---

## Recursion vs Iteration

| Feature       | Recursion               | Iteration    |
| ------------- | ----------------------- | ------------ |
| Code          | Concise, elegant        | More verbose |
| Space         | O(n) stack space        | O(1) usually |
| Time          | Often slower (overhead) | Faster       |
| Use case      | Tree, backtracking      | Simple loops |
| Overflow risk | Yes (stack limit)       | No           |

---

## Advanced Concepts

### 1. Tail Recursion Optimization

```cpp
// Not tail recursive - keeps stack
int fact(int n) {
    if (n <= 1) return 1;
    return n * fact(n - 1);  // Multiplication pending
}

// Tail recursive - can be optimized
int factHelper(int n, int acc) {
    if (n <= 1) return acc;
    return factHelper(n - 1, n * acc);  // No pending operation
}

int factTail(int n) {
    return factHelper(n, 1);
}
```

### 2. Memoization in Recursion

```cpp
unordered_map<int, long long> memo;

long long fibonacci(int n) {
    if (n <= 1) return n;

    if (memo.find(n) != memo.end()) {
        return memo[n];
    }

    memo[n] = fibonacci(n - 1) + fibonacci(n - 2);
    return memo[n];
}

// Time: O(n), Space: O(n) instead of O(2^n)
```

### 3. Recursion with Backtracking

```cpp
void backtrack(vector<int>& current, vector<int>& remaining) {
    if (remaining.empty()) {
        results.push_back(current);
        return;
    }

    for (int i = 0; i < remaining.size(); i++) {
        current.push_back(remaining[i]);

        vector<int> newRemaining;
        for (int j = 0; j < remaining.size(); j++) {
            if (i != j) newRemaining.push_back(remaining[j]);
        }

        backtrack(current, newRemaining);
        current.pop_back();  // Undo choice
    }
}
```

### 4. Mutual Recursion

```cpp
// Two or more functions calling each other
bool isEven(int n) {
    if (n == 0) return true;
    return isOdd(n - 1);
}

bool isOdd(int n) {
    if (n == 0) return false;
    return isEven(n - 1);
}
```

### 5. Recursion with Multiple Branches

```cpp
// Binary search tree height
int maxHeight(TreeNode* root) {
    if (!root) return 0;

    int leftHeight = maxHeight(root->left);
    int rightHeight = maxHeight(root->right);

    return 1 + max(leftHeight, rightHeight);
}

// Time: O(n), Space: O(log n) for balanced tree, O(n) worst case
```

---

## 20 Practice Problems with Solutions

### **Level 1: Basic (Problems 1-5)**

#### Problem 1: Power of Two ⭐⭐⭐⭐

```cpp
bool isPowerOfTwo(int n) {
    if (n <= 0) return false;
    if (n == 1) return true;
    if (n % 2 != 0) return false;

    return isPowerOfTwo(n / 2);
}

// Time: O(log n), Space: O(log n)
```

---

#### Problem 2: Sum of Digits ⭐⭐⭐⭐

```cpp
int sumOfDigits(int n) {
    if (n == 0) return 0;
    return (n % 10) + sumOfDigits(n / 10);
}

// Time: O(log n), Space: O(log n)
```

---

#### Problem 3: Count Occurrences ⭐⭐⭐⭐

```cpp
int countOccurrences(vector<int>& arr, int target, int idx = 0) {
    if (idx == arr.size()) return 0;

    int count = (arr[idx] == target) ? 1 : 0;
    return count + countOccurrences(arr, target, idx + 1);
}

// Time: O(n), Space: O(n)
```

---

#### Problem 4: First Unique Character ⭐⭐⭐⭐

```cpp
int firstUnique(string s, int idx = 0) {
    if (idx == s.length()) return -1;

    bool isUnique = true;
    for (int j = 0; j < s.length(); j++) {
        if (idx != j && s[idx] == s[j]) {
            isUnique = false;
            break;
        }
    }

    if (isUnique) return idx;
    return firstUnique(s, idx + 1);
}

// Time: O(n²), Space: O(n)
```

---

#### Problem 5: String Palindrome ⭐⭐⭐⭐

```cpp
bool isPalindrome(string s, int left = 0, int right = -1) {
    if (right == -1) right = s.length() - 1;

    if (left >= right) return true;
    if (s[left] != s[right]) return false;

    return isPalindrome(s, left + 1, right - 1);
}

// Time: O(n), Space: O(n)
```

---

### **Level 2: Intermediate (Problems 6-13)**

#### Problem 6: Search in Array ⭐⭐⭐⭐

```cpp
int searchArray(vector<int>& arr, int target, int idx = 0) {
    if (idx == arr.size()) return -1;
    if (arr[idx] == target) return idx;

    return searchArray(arr, target, idx + 1);
}

// Time: O(n), Space: O(n)
```

---

#### Problem 7: Binary Representation ⭐⭐⭐⭐⭐

```cpp
string toBinary(int n) {
    if (n == 0) return "0";
    if (n == 1) return "1";

    return toBinary(n / 2) + to_string(n % 2);
}

// Time: O(log n), Space: O(log n)
```

---

#### Problem 8: Minimum in Array ⭐⭐⭐⭐⭐

```cpp
int findMin(vector<int>& arr, int idx = 0, int minVal = INT_MAX) {
    if (idx == arr.size()) return minVal;

    minVal = min(minVal, arr[idx]);
    return findMin(arr, idx + 1, minVal);
}

// Time: O(n), Space: O(n)
```

---

#### Problem 9: Generate All Subsets ⭐⭐⭐⭐⭐

```cpp
void subsetsHelper(vector<int>& nums, int idx, vector<int>& current, vector<vector<int>>& result) {
    result.push_back(current);

    for (int i = idx; i < nums.size(); i++) {
        current.push_back(nums[i]);
        subsetsHelper(nums, i + 1, current, result);
        current.pop_back();
    }
}

vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> result;
    vector<int> current;
    subsetsHelper(nums, 0, current, result);
    return result;
}

// Time: O(2^n), Space: O(2^n)
```

---

#### Problem 10: Reverse String ⭐⭐⭐⭐

```cpp
void reverseString(vector<char>& s, int left = 0, int right = -1) {
    if (right == -1) right = s.size() - 1;
    if (left >= right) return;

    swap(s[left], s[right]);
    reverseString(s, left + 1, right - 1);
}

// Time: O(n), Space: O(n)
```

---

#### Problem 11: Count Vowels ⭐⭐⭐⭐

```cpp
int countVowels(string s, int idx = 0) {
    if (idx == s.length()) return 0;

    bool isVowel = s[idx] == 'a' || s[idx] == 'e' ||
                   s[idx] == 'i' || s[idx] == 'o' || s[idx] == 'u';

    return (isVowel ? 1 : 0) + countVowels(s, idx + 1);
}

// Time: O(n), Space: O(n)
```

---

#### Problem 12: Product of Array Except Self ⭐⭐⭐⭐⭐

```cpp
void productExcept(vector<int>& nums, vector<int>& result, int idx, int product) {
    if (idx == nums.size()) return;

    int temp = nums[idx];
    result[idx] = product;

    if (temp != 0) {
        productExcept(nums, result, idx + 1, product * temp);
    } else {
        // Handle zero separately
        productExcept(nums, result, idx + 1, product);
    }
}

// Time: O(n), Space: O(n)
```

---

#### Problem 13: Sorted Array Check ⭐⭐⭐⭐

```cpp
bool isSorted(vector<int>& arr, int idx = 0) {
    if (idx == arr.size() - 1) return true;
    if (arr[idx] > arr[idx + 1]) return false;

    return isSorted(arr, idx + 1);
}

// Time: O(n), Space: O(n)
```

---

### **Level 3: Advanced (Problems 14-20)**

#### Problem 14: Partition Equal Subset Sum ⭐⭐⭐⭐⭐

```cpp
bool canPartition(vector<int>& nums, int idx, int sum1, int sum2) {
    if (idx == nums.size()) {
        return sum1 == sum2;
    }

    // Put in first subset
    if (canPartition(nums, idx + 1, sum1 + nums[idx], sum2)) {
        return true;
    }

    // Put in second subset
    return canPartition(nums, idx + 1, sum1, sum2 + nums[idx]);
}

// Time: O(2^n), Space: O(n) - Can optimize with DP
```

---

#### Problem 15: Combination Sum ⭐⭐⭐⭐⭐

```cpp
void combinationSumHelper(vector<int>& candidates, int target, vector<int>& path,
                          vector<vector<int>>& result, int idx) {
    if (target == 0) {
        result.push_back(path);
        return;
    }

    if (target < 0) return;

    for (int i = idx; i < candidates.size(); i++) {
        path.push_back(candidates[i]);
        combinationSumHelper(candidates, target - candidates[i], path, result, i);
        path.pop_back();
    }
}

vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    vector<vector<int>> result;
    vector<int> path;
    combinationSumHelper(candidates, target, path, result, 0);
    return result;
}

// Time: O(2^n), Space: O(target)
```

---

#### Problem 16: Restore IP Addresses ⭐⭐⭐⭐⭐

```cpp
void restoreIPHelper(string s, int idx, vector<int>& dots, vector<string>& result) {
    if (idx == s.length()) {
        if (dots.size() == 3) {
            string ip = "";
            int prev = 0;
            for (int dot : dots) {
                ip += s.substr(prev, dot - prev) + ".";
                prev = dot + 1;
            }
            ip += s.substr(prev);
            result.push_back(ip);
        }
        return;
    }

    if (dots.size() < 3) {
        dots.push_back(idx);
        string part = s.substr((dots.size() == 1) ? 0 : dots[dots.size() - 2] + 1, idx);

        if (isValidIPPart(part)) {
            restoreIPHelper(s, idx + 1, dots, result);
        }
        dots.pop_back();
    }
}

// Time: O(3^4), Space: O(4)
```

---

#### Problem 17: Longest Increasing Subsequence ⭐⭐⭐⭐⭐

```cpp
int lisFast(vector<int>& nums, int idx, int prev, map<pair<int, int>, int>& memo) {
    if (idx == nums.size()) return 0;

    auto key = make_pair(idx, prev);
    if (memo.find(key) != memo.end()) return memo[key];

    // Include current element
    int include = (prev == -1 || nums[idx] > nums[prev]) ?
                  1 + lisFast(nums, idx + 1, idx, memo) : 0;

    // Exclude current element
    int exclude = lisFast(nums, idx + 1, prev, memo);

    return memo[key] = max(include, exclude);
}

// Time: O(n²), Space: O(n²)
```

---

#### Problem 18: Subset II (with duplicates) ⭐⭐⭐⭐⭐

```cpp
void subsetsWithDupHelper(vector<int>& nums, int idx, vector<int>& current, vector<vector<int>>& result) {
    result.push_back(current);

    for (int i = idx; i < nums.size(); i++) {
        // Skip duplicates
        if (i > idx && nums[i] == nums[i - 1]) continue;

        current.push_back(nums[i]);
        subsetsWithDupHelper(nums, i + 1, current, result);
        current.pop_back();
    }
}

vector<vector<int>> subsetsWithDup(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> result;
    vector<int> current;
    subsetsWithDupHelper(nums, 0, current, result);
    return result;
}

// Time: O(2^n), Space: O(2^n)
```

---

#### Problem 19: Strobogrammatic Number ⭐⭐⭐⭐⭐

```cpp
void strobogrammaticHelper(int n, int length, string current, vector<string>& result) {
    if (current.length() == length) {
        result.push_back(current);
        return;
    }

    map<char, char> pairs = {{'0', '0'}, {'1', '1'}, {'6', '9'}, {'8', '8'}, {'9', '6'}};

    for (auto& p : pairs) {
        if (current.length() == 0 && p.first == '0') continue;  // No leading zero

        strobogrammaticHelper(n, length, p.first + current + p.second, result);
    }
}

vector<string> strobogrammaticNumbers(int length) {
    vector<string> result;
    string current = "";
    strobogrammaticHelper(length, length, current, result);
    return result;
}

// Time: O(5^(n/2)), Space: O(n)
```

---

#### Problem 20: Interleaving Strings ⭐⭐⭐⭐⭐

```cpp
bool isInterleave(string s1, string s2, string s3, int i, int j, int k, unordered_map<string, bool>& memo) {
    if (i == s1.length() && j == s2.length() && k == s3.length()) {
        return true;
    }

    if (k >= s3.length()) return false;

    string key = to_string(i) + "," + to_string(j) + "," + to_string(k);
    if (memo.find(key) != memo.end()) return memo[key];

    bool result = false;

    if (i < s1.length() && s1[i] == s3[k]) {
        result = isInterleave(s1, s2, s3, i + 1, j, k + 1, memo);
    }

    if (!result && j < s2.length() && s2[j] == s3[k]) {
        result = isInterleave(s1, s2, s3, i, j + 1, k + 1, memo);
    }

    return memo[key] = result;
}

// Time: O(m*n), Space: O(m*n)
```

---

## 💡 TCS NQT Tips

1. **Always define base case** - prevents infinite recursion
2. **Visualize recursion tree** - helps understand flow
3. **Stack overflow** - be aware of deep recursion
4. **Time complexity** - often exponential (2ⁿ, n!)
5. **Tail recursion** - can be optimized
6. **Convert to iteration** - if memory is concern
7. **Practice problems:** Factorial, Fibonacci, Tower of Hanoi, Permutations

---

## Common Mistakes

1. ❌ Missing base case
2. ❌ Wrong recursive call
3. ❌ Not returning value
4. ❌ Modifying parameters incorrectly
5. ❌ Stack overflow from deep recursion

---

## When to Use Recursion?

✅ **Good for:**

- Tree/graph traversal
- Divide and conquer
- Backtracking
- Mathematical problems

❌ **Avoid for:**

- Simple iterations
- Limited stack space
- Performance-critical code

---

**Master recursion for TCS NQT success!** 🚀
