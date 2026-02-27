# 🔥 TCS NQT Practice Problems - Hard Level

## Overview

This section contains **challenging problems** that test advanced problem-solving skills. While TCS NQT typically focuses on easy-medium problems, practicing these will give you a competitive edge.

---

## 📝 Problem Categories

1. **Dynamic Programming** (5 problems)
2. **Backtracking** (3 problems)
3. **Advanced Arrays** (4 problems)
4. **Trees & Graphs** (3 problems)

**Total: 15 Hard Problems**

---

## Dynamic Programming

### Problem 1: 0/1 Knapsack Problem ⭐⭐⭐⭐⭐

**Problem Statement:** Given weights and values of n items, put these items in a knapsack of capacity W to get maximum total value.

**Input:**

```
n = 3, W = 50
weights[] = {10, 20, 30}
values[] = {60, 100, 120}
```

**Output:** `220` (items with weight 20 and 30)

**Solution (C++):**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

// Recursive with Memoization
int knapsackMemo(int W, vector<int>& wt, vector<int>& val, int n, vector<vector<int>>& dp) {
    // Base case
    if (n == 0 || W == 0)
        return 0;

    // Check if already computed
    if (dp[n][W] != -1)
        return dp[n][W];

    // If weight of nth item is more than capacity W
    if (wt[n-1] > W) {
        return dp[n][W] = knapsackMemo(W, wt, val, n-1, dp);
    }

    // Return max of two cases:
    // 1. nth item included
    // 2. nth item not included
    return dp[n][W] = max(
        val[n-1] + knapsackMemo(W - wt[n-1], wt, val, n-1, dp),
        knapsackMemo(W, wt, val, n-1, dp)
    );
}

// Tabulation (Bottom-Up)
int knapsackTabulation(int W, vector<int>& wt, vector<int>& val, int n) {
    vector<vector<int>> dp(n+1, vector<int>(W+1, 0));

    for (int i = 1; i <= n; i++) {
        for (int w = 1; w <= W; w++) {
            if (wt[i-1] <= w) {
                dp[i][w] = max(
                    val[i-1] + dp[i-1][w - wt[i-1]],
                    dp[i-1][w]
                );
            } else {
                dp[i][w] = dp[i-1][w];
            }
        }
    }

    return dp[n][W];
}

int main() {
    vector<int> val = {60, 100, 120};
    vector<int> wt = {10, 20, 30};
    int W = 50;
    int n = val.size();

    // Memoization approach
    vector<vector<int>> dp(n+1, vector<int>(W+1, -1));
    cout << "Maximum value (Memo): " << knapsackMemo(W, wt, val, n, dp) << endl;

    // Tabulation approach
    cout << "Maximum value (Tab): " << knapsackTabulation(W, wt, val, n) << endl;

    return 0;
}
```

**Dry Run (Tabulation):**

```
DP Table (n=3, W=50):
     0  10  20  30  40  50
0    0   0   0   0   0   0
1    0  60  60  60  60  60  (item 1: wt=10, val=60)
2    0  60 100 160 160 160  (item 2: wt=20, val=100)
3    0  60 100 160 180 220  (item 3: wt=30, val=120)

Answer: dp[3][50] = 220
```

**Time Complexity:** O(n × W)  
**Space Complexity:** O(n × W)

---

### Problem 2: Longest Common Subsequence (LCS) ⭐⭐⭐⭐⭐

**Problem Statement:** Find length of longest common subsequence between two strings.

**Input:** `s1 = "AGGTAB"`, `s2 = "GXTXAYB"`  
**Output:** `4` (GTAB)

**Solution (Python):**

```python
def lcs(s1, s2):
    m, n = len(s1), len(s2)

    # Create DP table
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Fill DP table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1]
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    return dp[m][n]

# Print the actual LCS
def printLCS(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Build DP table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1]
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    # Backtrack to find LCS
    lcs_str = []
    i, j = m, n

    while i > 0 and j > 0:
        if s1[i-1] == s2[j-1]:
            lcs_str.append(s1[i-1])
            i -= 1
            j -= 1
        elif dp[i-1][j] > dp[i][j-1]:
            i -= 1
        else:
            j -= 1

    return ''.join(reversed(lcs_str))

s1 = "AGGTAB"
s2 = "GXTXAYB"

print(f"Length of LCS: {lcs(s1, s2)}")
print(f"LCS: {printLCS(s1, s2)}")
```

**Time Complexity:** O(m × n)  
**Space Complexity:** O(m × n)

---

### Problem 3: Coin Change Problem ⭐⭐⭐⭐

**Problem Statement:** Given coins of different denominations and a total amount, find minimum number of coins needed.

**Input:** `coins = [1, 2, 5], amount = 11`  
**Output:** `3` (5 + 5 + 1)

**Solution (C++):**

```cpp
#include <iostream>
#include <vector>
#include <climits>
#include <algorithm>
using namespace std;

int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;  // 0 coins needed for amount 0

    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (i >= coin && dp[i - coin] != INT_MAX) {
                dp[i] = min(dp[i], dp[i - coin] + 1);
            }
        }
    }

    return dp[amount] == INT_MAX ? -1 : dp[amount];
}

int main() {
    vector<int> coins = {1, 2, 5};
    int amount = 11;

    int result = coinChange(coins, amount);

    if (result != -1)
        cout << "Minimum coins: " << result << endl;
    else
        cout << "Not possible" << endl;

    return 0;
}
```

**DP Table for amount = 11:**

```
dp[0] = 0
dp[1] = 1 (1)
dp[2] = 1 (2)
dp[3] = 2 (2+1)
dp[4] = 2 (2+2)
dp[5] = 1 (5)
dp[6] = 2 (5+1)
dp[7] = 2 (5+2)
dp[8] = 3 (5+2+1)
dp[9] = 3 (5+2+2)
dp[10] = 2 (5+5)
dp[11] = 3 (5+5+1)
```

**Time Complexity:** O(amount × n)  
**Space Complexity:** O(amount)

---

### Problem 4: Longest Increasing Subsequence (LIS) ⭐⭐⭐⭐

**Problem Statement:** Find length of longest increasing subsequence.

**Input:** `[10, 9, 2, 5, 3, 7, 101, 18]`  
**Output:** `4` (2, 3, 7, 101 or 2, 5, 7, 101)

**Solution (Java):**

```java
public class LIS {
    // O(n²) DP approach
    static int lengthOfLIS(int[] nums) {
        if (nums.length == 0) return 0;

        int n = nums.length;
        int[] dp = new int[n];

        // Each element is LIS of length 1
        for (int i = 0; i < n; i++) {
            dp[i] = 1;
        }

        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
                    dp[i] = Math.max(dp[i], dp[j] + 1);
                }
            }
        }

        // Find max in dp array
        int maxLen = 0;
        for (int len : dp) {
            maxLen = Math.max(maxLen, len);
        }

        return maxLen;
    }

    public static void main(String[] args) {
        int[] nums = {10, 9, 2, 5, 3, 7, 101, 18};
        System.out.println("LIS length: " + lengthOfLIS(nums));
    }
}
```

**Dry Run:**

```
Array: [10, 9, 2, 5, 3, 7, 101, 18]
dp:    [ 1, 1, 1, 2, 2, 3,   4,  4]

Explanation:
- dp[3] = 2: [2, 5]
- dp[5] = 3: [2, 3, 7] or [2, 5, 7]
- dp[6] = 4: [2, 3, 7, 101] or [2, 5, 7, 101]
```

**Time Complexity:** O(n²)  
**Space Complexity:** O(n)

---

### Problem 5: Edit Distance ⭐⭐⭐⭐

**Problem Statement:** Minimum operations (insert, delete, replace) to convert string s1 to s2.

**Input:** `s1 = "horse"`, `s2 = "ros"`  
**Output:** `3` (replace 'h'→'r', remove 'r', remove 'e')

**Solution (Python):**

```python
def minDistance(s1, s2):
    m, n = len(s1), len(s2)

    # DP table
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    # Base cases
    for i in range(m + 1):
        dp[i][0] = i  # Delete all from s1

    for j in range(n + 1):
        dp[0][j] = j  # Insert all from s2

    # Fill table
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1]  # No operation
            else:
                dp[i][j] = 1 + min(
                    dp[i-1][j],      # Delete
                    dp[i][j-1],      # Insert
                    dp[i-1][j-1]     # Replace
                )

    return dp[m][n]

s1 = "horse"
s2 = "ros"
print(f"Min operations: {minDistance(s1, s2)}")
```

**Time Complexity:** O(m × n)  
**Space Complexity:** O(m × n)

---

## Backtracking

### Problem 6: N-Queens Problem ⭐⭐⭐⭐⭐

**Problem Statement:** Place N queens on N×N chessboard so no two queens attack each other.

**Input:** `n = 4`  
**Output:** Number of solutions = 2

**Solution (C++):**

```cpp
#include <iostream>
#include <vector>
using namespace std;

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

void printBoard(vector<vector<int>>& board, int n) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            cout << (board[i][j] ? "Q " : ". ");
        }
        cout << endl;
    }
}

int main() {
    int n = 4;
    vector<vector<int>> board(n, vector<int>(n, 0));

    if (solveNQueens(board, 0, n)) {
        cout << "Solution found:" << endl;
        printBoard(board, n);
    } else {
        cout << "No solution exists" << endl;
    }

    return 0;
}
```

**Output for n=4:**

```
. Q . .
. . . Q
Q . . .
. . Q .
```

**Time Complexity:** O(n!)  
**Space Complexity:** O(n²)

---

### Problem 7: Sudoku Solver ⭐⭐⭐⭐⭐

**Problem Statement:** Solve a 9×9 Sudoku puzzle.

**Solution (Python):**

```python
def isValid(board, row, col, num):
    # Check row
    for j in range(9):
        if board[row][j] == num:
            return False

    # Check column
    for i in range(9):
        if board[i][col] == num:
            return False

    # Check 3×3 box
    start_row, start_col = 3 * (row // 3), 3 * (col // 3)
    for i in range(start_row, start_row + 3):
        for j in range(start_col, start_col + 3):
            if board[i][j] == num:
                return False

    return True

def solveSudoku(board):
    for i in range(9):
        for j in range(9):
            if board[i][j] == 0:  # Empty cell
                for num in range(1, 10):
                    if isValid(board, i, j, num):
                        board[i][j] = num

                        if solveSudoku(board):
                            return True

                        board[i][j] = 0  # Backtrack

                return False  # No valid number found

    return True  # All cells filled

# Example usage
board = [
    [5, 3, 0, 0, 7, 0, 0, 0, 0],
    [6, 0, 0, 1, 9, 5, 0, 0, 0],
    [0, 9, 8, 0, 0, 0, 0, 6, 0],
    [8, 0, 0, 0, 6, 0, 0, 0, 3],
    [4, 0, 0, 8, 0, 3, 0, 0, 1],
    [7, 0, 0, 0, 2, 0, 0, 0, 6],
    [0, 6, 0, 0, 0, 0, 2, 8, 0],
    [0, 0, 0, 4, 1, 9, 0, 0, 5],
    [0, 0, 0, 0, 8, 0, 0, 7, 9]
]

if solveSudoku(board):
    for row in board:
        print(row)
else:
    print("No solution exists")
```

**Time Complexity:** O(9^(n²)) worst case  
**Space Complexity:** O(1) excluding recursion stack

---

## Advanced Arrays

### Problem 8: Trapping Rain Water ⭐⭐⭐⭐⭐

**Problem Statement:** Calculate how much water can be trapped after raining.

**Input:** `height = [0,1,0,2,1,0,1,3,2,1,2,1]`  
**Output:** `6`

**Solution (C++):**

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int trap(vector<int>& height) {
    int n = height.size();
    if (n == 0) return 0;

    vector<int> leftMax(n), rightMax(n);

    // Calculate max height to the left of each bar
    leftMax[0] = height[0];
    for (int i = 1; i < n; i++) {
        leftMax[i] = max(leftMax[i-1], height[i]);
    }

    // Calculate max height to the right of each bar
    rightMax[n-1] = height[n-1];
    for (int i = n-2; i >= 0; i--) {
        rightMax[i] = max(rightMax[i+1], height[i]);
    }

    // Calculate trapped water
    int water = 0;
    for (int i = 0; i < n; i++) {
        water += min(leftMax[i], rightMax[i]) - height[i];
    }

    return water;
}

int main() {
    vector<int> height = {0,1,0,2,1,0,1,3,2,1,2,1};
    cout << "Water trapped: " << trap(height) << endl;

    return 0;
}
```

**Visualization:**

```
       █
   █xxx█x█
 █x█x█xxx█x█
[0,1,0,2,1,0,1,3,2,1,2,1]

x = trapped water
Total = 6 units
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

**Two-Pointer Optimized (O(1) space):**

```cpp
int trapOptimized(vector<int>& height) {
    int left = 0, right = height.size() - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;

    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= leftMax) {
                leftMax = height[left];
            } else {
                water += leftMax - height[left];
            }
            left++;
        } else {
            if (height[right] >= rightMax) {
                rightMax = height[right];
            } else {
                water += rightMax - height[right];
            }
            right--;
        }
    }

    return water;
}
```

---

## 🎯 Practice Strategy

### Daily Routine:

- **Morning:** 1 DP problem
- **Afternoon:** 1 Backtracking/recursion problem
- **Evening:** Review and optimize solutions

### Weekly Goal:

- Week 1: Master DP basics (Knapsack, LCS, Coin Change)
- Week 2: Advanced DP (LIS, Edit Distance)
- Week 3: Backtracking (N-Queens, Sudoku)
- Week 4: Advanced arrays and optimization

---

## 💡 Tips for Hard Problems

1. **Break Down:** Divide into smaller subproblems
2. **Pattern Recognition:** Identify DP states, backtracking structure
3. **Draw Examples:** Visualize with small inputs
4. **Optimize Later:** Get working solution first
5. **Learn from Solutions:** Understand why approach works

---

**These problems will give you a strong competitive advantage!** 🚀
