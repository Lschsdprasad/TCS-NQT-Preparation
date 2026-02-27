# 🔙 Backtracking - Complete Guide

## Overview

**Backtracking** is a recursive technique to explore all possible solutions by **undoing choices** when they don't work.

**Key Idea:** Build solutions step-by-step, backtrack when dead-end.

---

## 📚 When to Use?

✅ **Use backtracking when:**

- Need to explore all possible combinations/permutations
- Problem has multiple constraints
- Solution requires trying different paths
- Keywords: "all solutions", "valid combinations", "arrangements"

---

## Template

```cpp
void backtrack(vector<...>& current, /* parameters */) {
    // Base case: solution found
    if (isSolution(current)) {
        result.push_back(current);
        return;
    }

    // Try all choices
    for (int choice : choices) {
        if (isValid(choice, current)) {
            // Make choice
            current.push_back(choice);

            // Recurse
            backtrack(current, /* updated params */);

            // Undo choice (backtrack)
            current.pop_back();
        }
    }
}
```

---

## Problems

### 1. Permutations ⭐⭐⭐⭐⭐

**Problem:** Generate all permutations of array.

```cpp
#include <iostream>
#include <vector>
using namespace std;

void permuteHelper(vector<int>& nums, int start, vector<vector<int>>& result) {
    // Base case
    if (start == nums.size()) {
        result.push_back(nums);
        return;
    }

    // Try swapping with all positions
    for (int i = start; i < nums.size(); i++) {
        // Swap
        swap(nums[start], nums[i]);

        // Recurse
        permuteHelper(nums, start + 1, result);

        // Backtrack
        swap(nums[start], nums[i]);
    }
}

vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> result;
    permuteHelper(nums, 0, result);
    return result;
}

int main() {
    vector<int> nums = {1, 2, 3};
    vector<vector<int>> result = permute(nums);

    for (auto& perm : result) {
        for (int x : perm) cout << x << " ";
        cout << endl;
    }

    return 0;
}
```

**Output:**

```
1 2 3
1 3 2
2 1 3
2 3 1
3 1 2
3 2 1
```

**Time Complexity:** O(n!)  
**Space Complexity:** O(n)

---

### 2. Combinations ⭐⭐⭐⭐⭐

**Problem:** Generate all combinations of k numbers from 1 to n.

```cpp
void combineHelper(int n, int k, int start, vector<int>& current, vector<vector<int>>& result) {
    // Base case: combination complete
    if (current.size() == k) {
        result.push_back(current);
        return;
    }

    // Try all numbers from start to n
    for (int i = start; i <= n; i++) {
        // Make choice
        current.push_back(i);

        // Recurse
        combineHelper(n, k, i + 1, current, result);

        // Backtrack
        current.pop_back();
    }
}

vector<vector<int>> combine(int n, int k) {
    vector<vector<int>> result;
    vector<int> current;
    combineHelper(n, k, 1, current, result);
    return result;
}
```

**Time Complexity:** O(C(n,k))  
**Space Complexity:** O(k)

---

### 3. N-Queens ⭐⭐⭐⭐⭐

**Problem:** Place N queens on NxN board, no two attack.

```python
def solveNQueens(n):
    result = []
    board = [['.' for _ in range(n)] for _ in range(n)]

    def isSafe(row, col):
        # Check column
        for i in range(row):
            if board[i][col] == 'Q':
                return False

        # Check left diagonal
        i, j = row, col
        while i >= 0 and j >= 0:
            if board[i][j] == 'Q':
                return False
            i -= 1
            j -= 1

        # Check right diagonal
        i, j = row, col
        while i >= 0 and j < n:
            if board[i][j] == 'Q':
                return False
            i -= 1
            j += 1

        return True

    def backtrack(row):
        if row == n:
            result.append([''.join(row) for row in board])
            return

        for col in range(n):
            if isSafe(row, col):
                board[row][col] = 'Q'
                backtrack(row + 1)
                board[row][col] = '.'

    backtrack(0)
    return result
```

**Time Complexity:** O(n!)  
**Space Complexity:** O(n²)

---

### 4. Word Search ⭐⭐⭐⭐⭐

**Problem:** Search for word in 2D grid.

```cpp
bool exist(vector<vector<char>>& board, string word) {
    if (board.empty()) return false;

    int rows = board.size();
    int cols = board[0].size();

    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            if (dfs(board, word, 0, i, j, rows, cols)) {
                return true;
            }
        }
    }

    return false;
}

bool dfs(vector<vector<char>>& board, string& word, int index,
         int row, int col, int rows, int cols) {
    // Base case
    if (index == word.size()) {
        return true;
    }

    // Out of bounds or char mismatch
    if (row < 0 || row >= rows || col < 0 || col >= cols ||
        board[row][col] != word[index]) {
        return false;
    }

    // Mark as visited
    board[row][col] = '*';

    // Try 4 directions
    bool found = dfs(board, word, index + 1, row + 1, col, rows, cols) ||
                 dfs(board, word, index + 1, row - 1, col, rows, cols) ||
                 dfs(board, word, index + 1, row, col + 1, rows, cols) ||
                 dfs(board, word, index + 1, row, col - 1, rows, cols);

    // Backtrack
    board[row][col] = word[index];

    return found;
}
```

**Time Complexity:** O(n × m × 4^l) where l = word length  
**Space Complexity:** O(l)

---

### 5. Sudoku Solver ⭐⭐⭐⭐⭐

```java
public void solveSudoku(char[][] board) {
    solve(board);
}

private boolean solve(char[][] board) {
    // Find empty cell
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] == '.') {
                // Try digits 1-9
                for (char c = '1'; c <= '9'; c++) {
                    if (isValid(board, i, j, c)) {
                        board[i][j] = c;

                        if (solve(board)) {
                            return true;
                        }

                        // Backtrack
                        board[i][j] = '.';
                    }
                }

                return false;
            }
        }
    }

    return true;  // All cells filled
}

private boolean isValid(char[][] board, int row, int col, char c) {
    // Check row
    for (int i = 0; i < 9; i++) {
        if (board[row][i] == c) return false;
    }

    // Check column
    for (int i = 0; i < 9; i++) {
        if (board[i][col] == c) return false;
    }

    // Check 3x3 box
    int boxRow = row / 3 * 3;
    int boxCol = col / 3 * 3;

    for (int i = boxRow; i < boxRow + 3; i++) {
        for (int j = boxCol; j < boxCol + 3; j++) {
            if (board[i][j] == c) return false;
        }
    }

    return true;
}
```

---

### 6. Palindrome Partitioning ⭐⭐⭐⭐⭐

```cpp
vector<vector<string>> partition(string s) {
    vector<vector<string>> result;
    vector<string> current;
    backtrack(s, 0, current, result);
    return result;
}

void backtrack(string& s, int start, vector<string>& current,
               vector<vector<string>>& result) {
    // Base case
    if (start == s.size()) {
        result.push_back(current);
        return;
    }

    // Try all substrings
    for (int end = start; end < s.size(); end++) {
        if (isPalindrome(s, start, end)) {
            current.push_back(s.substr(start, end - start + 1));
            backtrack(s, end + 1, current, result);
            current.pop_back();
        }
    }
}

bool isPalindrome(string& s, int left, int right) {
    while (left < right) {
        if (s[left] != s[right]) return false;
        left++;
        right--;
    }
    return true;
}
```

---

### 7. Letter Combinations of Phone Number ⭐⭐⭐⭐

```python
def letterCombinations(digits):
    if not digits:
        return []

    mapping = {
        '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
        '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
    }

    result = []

    def backtrack(index, current):
        if index == len(digits):
            result.append(current)
            return

        letters = mapping[digits[index]]
        for letter in letters:
            backtrack(index + 1, current + letter)

    backtrack(0, '')
    return result
```

---

### 8. Generate Parentheses ⭐⭐⭐⭐⭐

```cpp
vector<string> generateParenthesis(int n) {
    vector<string> result;
    string current;
    backtrack(current, 0, 0, n, result);
    return result;
}

void backtrack(string& current, int open, int close, int max,
               vector<string>& result) {
    // Base case
    if (current.size() == max * 2) {
        result.push_back(current);
        return;
    }

    // Add opening paren
    if (open < max) {
        current.push_back('(');
        backtrack(current, open + 1, close, max, result);
        current.pop_back();
    }

    // Add closing paren
    if (close < open) {
        current.push_back(')');
        backtrack(current, open, close + 1, max, result);
        current.pop_back();
    }
}
```

---

## TCS NQT Problems

### Problem 1: Rat in Maze ⭐⭐⭐⭐⭐

```cpp
bool solveMaze(vector<vector<int>>& maze, vector<vector<int>>& path) {
    int n = maze.size();
    path.assign(n, vector<int>(n, 0));

    if (ratMazeHelper(maze, 0, 0, path, n)) {
        return true;
    }

    return false;
}

bool ratMazeHelper(vector<vector<int>>& maze, int x, int y,
                   vector<vector<int>>& path, int n) {
    // Reached destination
    if (x == n - 1 && y == n - 1) {
        path[x][y] = 1;
        return true;
    }

    // Valid move
    if (isSafe(maze, x, y, n)) {
        path[x][y] = 1;

        // Move down
        if (ratMazeHelper(maze, x + 1, y, path, n))
            return true;

        // Move right
        if (ratMazeHelper(maze, x, y + 1, path, n))
            return true;

        // Backtrack
        path[x][y] = 0;
    }

    return false;
}

bool isSafe(vector<vector<int>>& maze, int x, int y, int n) {
    return x >= 0 && x < n && y >= 0 && y < n && maze[x][y] == 1;
}
```

---

## 💡 TCS NQT Tips

1. **State space tree** - visualize decision tree
2. **Pruning** - eliminate invalid branches early
3. **Backtracking vs DFS** - backtracking undoes changes
4. **Time complexity** - usually factorial or exponential
5. **Constraints matter** - use to prune search space
6. **Practice problems:** Permutations, combinations, N-Queens
7. **Common patterns:** Build solution step-by-step, undo, retry

---

## Common Patterns

### Pattern 1: Permute

```
Swap elements, recurse, swap back
```

### Pattern 2: Combination

```
Include/exclude each element, move forward
```

### Pattern 3: Add more constraints

```
Check validity before recursing
```

---

## Optimization Techniques

1. **Pruning** - Skip invalid branches
2. **Memoization** - Store results
3. **Constraint propagation** - Reduce search space
4. **Ordering** - Try promising choices first

---

## Complexity

**Worst case:** O(n!) or O(2^n)  
**Effective:** Usually much better with pruning

---

**Master backtracking for exploration problems!** 🔙
