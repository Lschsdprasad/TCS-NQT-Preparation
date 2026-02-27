# 💎 Dynamic Programming - Complete Guide

## Overview

**Dynamic Programming (DP)** is an optimization technique that solves complex problems by breaking them into overlapping subproblems and storing results.

**Key Principle:** Solve each subproblem once and store the result.

---

## 📚 Table of Contents

1. [DP Basics](#dp-basics)
2. [Approaches](#approaches)
3. [Classic Problems](#classic-problems)
4. [TCS NQT Problems](#tcs-nqt-problems)
5. [Pattern Recognition](#pattern-recognition)

---

## DP Basics

### When to Use DP?

1. **Optimal Substructure:** Solution can be built from solutions of subproblems
2. **Overlapping Subproblems:** Same subproblems solved multiple times

### DP vs Recursion

| Recursion                             | Dynamic Programming         |
| ------------------------------------- | --------------------------- |
| Solves same subproblem multiple times | Solves each subproblem once |
| O(2ⁿ) for Fibonacci                   | O(n) for Fibonacci          |
| No storage                            | Stores results              |
| May cause stack overflow              | Iterative approach possible |

---

## Approaches

### 1. Memoization (Top-Down) ⭐⭐⭐⭐⭐

Start with original problem, solve recursively, **cache results**.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int fibMemo(int n, vector<int>& dp) {
    // Base case
    if (n <= 1) return n;

    // Check if already computed
    if (dp[n] != -1) return dp[n];

    // Compute and store
    dp[n] = fibMemo(n-1, dp) + fibMemo(n-2, dp);
    return dp[n];
}

int main() {
    int n = 10;
    vector<int> dp(n+1, -1);  // Initialize with -1

    cout << "Fibonacci(" << n << ") = " << fibMemo(n, dp) << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n) - dp array + recursion stack

---

### 2. Tabulation (Bottom-Up) ⭐⭐⭐⭐⭐

Start from base case, build solution **iteratively**.

```cpp
int fibTabulation(int n) {
    if (n <= 1) return n;

    vector<int> dp(n+1);

    // Base cases
    dp[0] = 0;
    dp[1] = 1;

    // Fill table
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2];
    }

    return dp[n];
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

### 3. Space Optimized ⭐⭐⭐⭐

Use only necessary variables.

```cpp
int fibOptimized(int n) {
    if (n <= 1) return n;

    int prev2 = 0;
    int prev1 = 1;

    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }

    return prev1;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1) ✅

---

## Classic Problems

### 1. Climbing Stairs ⭐⭐⭐⭐⭐

**Problem:** You can climb 1 or 2 steps. How many ways to reach nth step?

```cpp
int climbStairs(int n) {
    if (n <= 2) return n;

    vector<int> dp(n+1);
    dp[1] = 1;
    dp[2] = 2;

    for (int i = 3; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2];
    }

    return dp[n];
}
```

**Logic:** To reach step i, come from step (i-1) or (i-2)

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

### 2. 0/1 Knapsack ⭐⭐⭐⭐⭐

**Problem:** Given weights and values of items, maximize value with capacity W.

```cpp
int knapsack(int W, int wt[], int val[], int n) {
    vector<vector<int>> dp(n+1, vector<int>(W+1, 0));

    for (int i = 1; i <= n; i++) {
        for (int w = 1; w <= W; w++) {
            if (wt[i-1] <= w) {
                // Include or exclude item
                dp[i][w] = max(val[i-1] + dp[i-1][w - wt[i-1]],
                               dp[i-1][w]);
            } else {
                // Exclude item
                dp[i][w] = dp[i-1][w];
            }
        }
    }

    return dp[n][W];
}

int main() {
    int val[] = {60, 100, 120};
    int wt[] = {10, 20, 30};
    int W = 50;
    int n = 3;

    cout << "Maximum value: " << knapsack(W, wt, val, n) << endl;
    // Output: 220 (items 2 and 3)

    return 0;
}
```

**DP Table (W=50):**

```
Item\Weight   0   10   20   30   40   50
    0         0    0    0    0    0    0
    1        0   60   60   60   60   60
    2        0   60  100  160  160  160
    3        0   60  100  160  180  220
```

**Time Complexity:** O(n×W)  
**Space Complexity:** O(n×W)

---

### 3. Longest Common Subsequence (LCS) ⭐⭐⭐⭐⭐

**Problem:** Find length of longest subsequence common to both strings.

```python
def lcs(s1, s2):
    m, n = len(s1), len(s2)

    dp = [[0] * (n+1) for _ in range(m+1)]

    for i in range(1, m+1):
        for j in range(1, n+1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1]
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    return dp[m][n]

s1 = "AGGTAB"
s2 = "GXTXAYB"
print("LCS length:", lcs(s1, s2))  # Output: 4 (GTAB)
```

**Recurrence Relation:**

```
if s1[i] == s2[j]:
    dp[i][j] = 1 + dp[i-1][j-1]
else:
    dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

**Time Complexity:** O(m×n)  
**Space Complexity:** O(m×n)

---

### 4. Coin Change ⭐⭐⭐⭐⭐

**Problem:** Minimum coins needed to make amount.

```java
public class CoinChange {
    static int minCoins(int[] coins, int amount) {
        int[] dp = new int[amount + 1];

        // Initialize with max value
        for (int i = 1; i <= amount; i++) {
            dp[i] = Integer.MAX_VALUE;
        }

        dp[0] = 0;  // Base case

        for (int i = 1; i <= amount; i++) {
            for (int coin : coins) {
                if (coin <= i && dp[i - coin] != Integer.MAX_VALUE) {
                    dp[i] = Math.min(dp[i], dp[i - coin] + 1);
                }
            }
        }

        return dp[amount] == Integer.MAX_VALUE ? -1 : dp[amount];
    }

    public static void main(String[] args) {
        int[] coins = {1, 2, 5};
        int amount = 11;

        System.out.println("Minimum coins: " + minCoins(coins, amount));
        // Output: 3 (5+5+1)
    }
}
```

**Time Complexity:** O(amount × coins)  
**Space Complexity:** O(amount)

---

### 5. Longest Increasing Subsequence (LIS) ⭐⭐⭐⭐⭐

**Problem:** Find length of longest increasing subsequence.

```cpp
int longestIncreasingSubsequence(vector<int>& arr) {
    int n = arr.size();
    vector<int> dp(n, 1);  // Each element is LIS of length 1

    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (arr[j] < arr[i]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
    }

    return *max_element(dp.begin(), dp.end());
}

int main() {
    vector<int> arr = {10, 9, 2, 5, 3, 7, 101, 18};
    cout << "LIS length: " << longestIncreasingSubsequence(arr) << endl;
    // Output: 4 (2, 3, 7, 18)

    return 0;
}
```

**Time Complexity:** O(n²)  
**Space Complexity:** O(n)

---

### 6. Edit Distance ⭐⭐⭐⭐

**Problem:** Minimum operations (insert, delete, replace) to convert string1 to string2.

```python
def editDistance(s1, s2):
    m, n = len(s1), len(s2)

    dp = [[0] * (n+1) for _ in range(m+1)]

    # Base cases
    for i in range(m+1):
        dp[i][0] = i  # Delete all

    for j in range(n+1):
        dp[0][j] = j  # Insert all

    for i in range(1, m+1):
        for j in range(1, n+1):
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
print("Edit distance:", editDistance(s1, s2))  # Output: 3
```

**Time Complexity:** O(m×n)  
**Space Complexity:** O(m×n)

---

### 7. Subset Sum ⭐⭐⭐⭐⭐

**Problem:** Is there a subset with given sum?

```cpp
bool isSubsetSum(vector<int>& arr, int sum) {
    int n = arr.size();
    vector<vector<bool>> dp(n+1, vector<bool>(sum+1, false));

    // Base case: sum 0 is always possible (empty subset)
    for (int i = 0; i <= n; i++) {
        dp[i][0] = true;
    }

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= sum; j++) {
            if (arr[i-1] <= j) {
                // Include or exclude
                dp[i][j] = dp[i-1][j] || dp[i-1][j - arr[i-1]];
            } else {
                // Exclude
                dp[i][j] = dp[i-1][j];
            }
        }
    }

    return dp[n][sum];
}
```

**Time Complexity:** O(n×sum)  
**Space Complexity:** O(n×sum)

---

## TCS NQT Problems

### Problem 1: Count Ways to Reach Score ⭐⭐⭐⭐⭐

**Problem:** Count ways to reach score n (you can score 3, 5, or 10 at a time).

```cpp
int countWays(int n) {
    vector<int> dp(n+1, 0);
    dp[0] = 1;  // Base case

    for (int i = 3; i <= n; i++) {
        dp[i] += dp[i-3];
    }

    for (int i = 5; i <= n; i++) {
        dp[i] += dp[i-5];
    }

    for (int i = 10; i <= n; i++) {
        dp[i] += dp[i-10];
    }

    return dp[n];
}
```

---

### Problem 2: Maximum Sum Non-Adjacent ⭐⭐⭐⭐⭐

**Problem:** Find maximum sum of non-adjacent elements.

```python
def maxSumNonAdjacent(arr):
    n = len(arr)
    if n == 0: return 0
    if n == 1: return arr[0]

    incl = arr[0]  # Include first
    excl = 0       # Exclude first

    for i in range(1, n):
        new_excl = max(incl, excl)
        incl = excl + arr[i]
        excl = new_excl

    return max(incl, excl)

arr = [5, 1, 3, 8, 6]
print(maxSumNonAdjacent(arr))  # Output: 17 (5+3+9 or 5+8+6)
```

---

### Problem 3: Minimum Jumps to Reach End ⭐⭐⭐⭐

```cpp
int minJumps(vector<int>& arr) {
    int n = arr.size();
    if (n <= 1) return 0;
    if (arr[0] == 0) return -1;

    vector<int> dp(n, INT_MAX);
    dp[0] = 0;

    for (int i = 0; i < n; i++) {
        for (int j = 1; j <= arr[i] && i+j < n; j++) {
            if (dp[i] != INT_MAX) {
                dp[i+j] = min(dp[i+j], dp[i] + 1);
            }
        }
    }

    return dp[n-1] == INT_MAX ? -1 : dp[n-1];
}
```

---

## Pattern Recognition

### 1D DP Patterns

```
dp[i] depends on dp[i-1], dp[i-2], etc.
Examples: Fibonacci, Climbing Stairs, House Robber
```

### 2D DP Patterns

```
dp[i][j] depends on dp[i-1][j], dp[i][j-1], dp[i-1][j-1]
Examples: LCS, Edit Distance, Grid Problems
```

### Knapsack Patterns

```
Include/Exclude decision
Examples: 0/1 Knapsack, Subset Sum, Partition Problem
```

---

## 💡 TCS NQT Tips

1. **Identify overlapping subproblems** - key to using DP
2. **Define state clearly** - what does dp[i] represent?
3. **Write recurrence relation** - mathematical formula
4. **Base cases** - initialize properly
5. **Optimize space** - reduce dimensions if possible
6. **Practice patterns:** 1D DP, 2D DP, Knapsack
7. **Common in TCS NQT:** Fibonacci variants, Climbing Stairs, Coin Change, LCS

---

## Advanced DP Concepts

### 1. State Space Optimization

```cpp
// Standard 2D approach: O(m*n)
int maxPathSum2D(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<int>> dp(m, vector<int>(n));

    dp[0][0] = grid[0][0];
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (i == 0 && j == 0) continue;
            dp[i][j] = grid[i][j] + min(
                (i > 0) ? dp[i-1][j] : INT_MAX,
                (j > 0) ? dp[i][j-1] : INT_MAX
            );
        }
    }
    return dp[m-1][n-1];
}

// Space-optimized: O(n)
int maxPathSum1D(vector<vector<int>>& grid) {
    int n = grid[0].size();
    vector<int> dp(n);

    for (int i = 0; i < grid.size(); i++) {
        dp[0] += grid[i][0];
        for (int j = 1; j < n; j++) {
            dp[j] = grid[i][j] + min(dp[j], dp[j-1]);
        }
    }
    return dp[n-1];
}
```

### 2. Breaking Down Complex DP Problems

```cpp
// Multi-dimensional DP: knapsack with weight and count constraints
int knapsack3D(vector<int>& weights, vector<int>& values, int W, int K) {
    vector<vector<vector<int>>> dp(weights.size() + 1,
        vector<vector<int>>(W + 1, vector<int>(K + 1, 0)));

    for (int i = 1; i <= weights.size(); i++) {
        for (int w = 1; w <= W; w++) {
            for (int k = 1; k <= K; k++) {
                dp[i][w][k] = dp[i-1][w][k];  // Don't take

                if (w >= weights[i-1]) {
                    dp[i][w][k] = max(dp[i][w][k],
                        values[i-1] + dp[i-1][w-weights[i-1]][k-1]);
                }
            }
        }
    }
    return dp[weights.size()][W][K];
}
```

### 3. Transition Optimization Patterns

```cpp
// Pattern 1: Simple transition O(1)
dp[i] = max(dp[i-1], arr[i]);

// Pattern 2: Segment transition O(k)
for (int j = 0; j < k; j++) {
    dp[i] = max(dp[i], dp[i-j]);
}

// Pattern 3: Convex hull trick (for large ranges)
// Used when transition has monotonic property
// Reduces O(n²) to O(n log n)
```

### 4. Heavy Light Decomposition in DP

```cpp
// Handling range updates/queries efficiently
class SegmentTree {
public:
    void update(int node, int start, int end, int idx, int val) {
        if (start == end) {
            dp[node] = val;
            return;
        }
        int mid = (start + end) / 2;
        if (idx <= mid) {
            update(2*node, start, mid, idx, val);
        } else {
            update(2*node+1, mid+1, end, idx, val);
        }
        dp[node] = max(dp[2*node], dp[2*node+1]);
    }
};
```

---

## 20 Practice Problems with Solutions

### **Level 1: Basic (Problems 1-5)**

#### Problem 1: Jump Game ⭐⭐⭐⭐⭐

```cpp
bool canJump(vector<int>& nums) {
    int maxReach = 0;

    for (int i = 0; i < nums.size(); i++) {
        if (i > maxReach) return false;  // Can't reach this position
        maxReach = max(maxReach, i + nums[i]);
    }

    return true;
}

// Time: O(n), Space: O(1)
// Greedy alternative to DP
```

---

#### Problem 2: Climbing Stairs Variants ⭐⭐⭐⭐⭐

```cpp
// Classic: 1 or 2 steps
int climbStairs(int n) {
    if (n <= 2) return n;

    vector<int> dp(n + 1);
    dp[1] = 1;
    dp[2] = 2;

    for (int i = 3; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2];
    }
    return dp[n];
}

// With 1, 2, or 3 steps
int climbStairs123(int n) {
    vector<int> dp(n + 1);
    dp[0] = 1;
    dp[1] = 1;
    if (n >= 2) dp[2] = 2;

    for (int i = 3; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2] + dp[i-3];
    }
    return dp[n];
}

// Time: O(n), Space: O(1) with optimization
```

---

#### Problem 3: House Robber ⭐⭐⭐⭐⭐

```cpp
int rob(vector<int>& nums) {
    if (nums.empty()) return 0;
    if (nums.size() == 1) return nums[0];

    vector<int> dp(nums.size());
    dp[0] = nums[0];
    dp[1] = max(nums[0], nums[1]);

    for (int i = 2; i < nums.size(); i++) {
        dp[i] = max(dp[i-1], nums[i] + dp[i-2]);
    }

    return dp[nums.size() - 1];
}

// Time: O(n), Space: O(n) → O(1) with optimization
```

---

#### Problem 4: Best Time to Buy and Sell Stock ⭐⭐⭐⭐⭐

```cpp
int maxProfit(vector<int>& prices) {
    if (prices.empty()) return 0;

    int minPrice = prices[0];
    int maxProfit = 0;

    for (int i = 1; i < prices.size(); i++) {
        maxProfit = max(maxProfit, prices[i] - minPrice);
        minPrice = min(minPrice, prices[i]);
    }

    return maxProfit;
}

// Time: O(n), Space: O(1)
// Greedy variant of DP
```

---

#### Problem 5: Longest Increasing Subsequence ⭐⭐⭐⭐⭐

```cpp
int lengthOfLIS(vector<int>& nums) {
    if (nums.empty()) return 0;

    vector<int> dp(nums.size(), 1);

    for (int i = 1; i < nums.size(); i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
    }

    return *max_element(dp.begin(), dp.end());
}

// Time: O(n²), Space: O(n)
// Can optimize to O(n log n) with binary search
```

---

### **Level 2: Intermediate (Problems 6-13)**

#### Problem 6: Coin Change ⭐⭐⭐⭐⭐

```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;

    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i && dp[i - coin] != INT_MAX) {
                dp[i] = min(dp[i], dp[i - coin] + 1);
            }
        }
    }

    return dp[amount] == INT_MAX ? -1 : dp[amount];
}

// Time: O(amount * n), Space: O(amount)
```

---

#### Problem 7: Unique Paths ⭐⭐⭐⭐⭐

```cpp
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 1));

    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i-1][j] + dp[i][j-1];
        }
    }

    return dp[m-1][n-1];
}

// Time: O(m*n), Space: O(m*n) → O(n) optimized
```

---

#### Problem 8: Longest Common Subsequence ⭐⭐⭐⭐⭐

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.length(), n = text2.length();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i-1] == text2[j-1]) {
                dp[i][j] = dp[i-1][j-1] + 1;
            } else {
                dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
            }
        }
    }

    return dp[m][n];
}

// Time: O(m*n), Space: O(m*n)
```

---

#### Problem 9: Edit Distance ⭐⭐⭐⭐⭐

```cpp
int minDistance(string word1, string word2) {
    int m = word1.length(), n = word2.length();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));

    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i-1] == word2[j-1]) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = 1 + min({dp[i-1][j], dp[i][j-1], dp[i-1][j-1]});
            }
        }
    }

    return dp[m][n];
}

// Time: O(m*n), Space: O(m*n)
```

---

#### Problem 10: 0/1 Knapsack ⭐⭐⭐⭐⭐

```cpp
int knapsack(vector<int>& weights, vector<int>& values, int W) {
    int n = weights.size();
    vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));

    for (int i = 1; i <= n; i++) {
        for (int w = 1; w <= W; w++) {
            if (weights[i-1] <= w) {
                dp[i][w] = max(dp[i-1][w],
                    values[i-1] + dp[i-1][w - weights[i-1]]);
            } else {
                dp[i][w] = dp[i-1][w];
            }
        }
    }

    return dp[n][W];
}

// Time: O(n*W), Space: O(n*W) → O(W) optimized
```

---

#### Problem 11: Word Break ⭐⭐⭐⭐⭐

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    vector<bool> dp(s.length() + 1, false);
    dp[0] = true;

    for (int i = 1; i <= s.length(); i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && dict.count(s.substr(j, i - j))) {
                dp[i] = true;
                break;
            }
        }
    }

    return dp[s.length()];
}

// Time: O(n² * m), Space: O(n)
```

---

#### Problem 12: Triangle Minimum Path ⭐⭐⭐⭐⭐

```cpp
int minimumTotal(vector<vector<int>>& triangle) {
    vector<int> dp = triangle.back();

    for (int i = triangle.size() - 2; i >= 0; i--) {
        for (int j = 0; j < triangle[i].size(); j++) {
            dp[j] = triangle[i][j] + min(dp[j], dp[j+1]);
        }
    }

    return dp[0];
}

// Time: O(n²), Space: O(n)
```

---

#### Problem 13: Partition Equal Subset Sum ⭐⭐⭐⭐⭐

```cpp
bool canPartition(vector<int>& nums) {
    int total = 0;
    for (int num : nums) total += num;

    if (total % 2) return false;

    int target = total / 2;
    vector<bool> dp(target + 1, false);
    dp[0] = true;

    for (int num : nums) {
        for (int i = target; i >= num; i--) {
            dp[i] = dp[i] || dp[i - num];
        }
    }

    return dp[target];
}

// Time: O(n * target), Space: O(target)
```

---

### **Level 3: Advanced (Problems 14-20)**

#### Problem 14: Distinct Subsequences ⭐⭐⭐⭐⭐

```cpp
int numDistinct(string s, string t) {
    int m = s.length(), n = t.length();
    vector<vector<long long>> dp(m + 1, vector<long long>(n + 1, 0));

    for (int i = 0; i <= m; i++) dp[i][0] = 1;

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            dp[i][j] = dp[i-1][j];
            if (s[i-1] == t[j-1]) {
                dp[i][j] += dp[i-1][j-1];
            }
        }
    }

    return dp[m][n];
}

// Time: O(m*n), Space: O(m*n)
```

---

#### Problem 15: Regular Expression Matching ⭐⭐⭐⭐⭐

```cpp
bool isMatch(string s, string p) {
    int m = s.length(), n = p.length();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;

    for (int j = 2; j <= n; j++) {
        if (p[j-1] == '*') {
            dp[0][j] = dp[0][j-2];
        }
    }

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (p[j-1] == '*') {
                dp[i][j] = dp[i][j-2] || (dp[i-1][j] && (p[j-2] == '.' || p[j-2] == s[i-1]));
            } else if (p[j-1] == '.' || p[j-1] == s[i-1]) {
                dp[i][j] = dp[i-1][j-1];
            }
        }
    }

    return dp[m][n];
}

// Time: O(m*n), Space: O(m*n)
```

---

#### Problem 16: Maximal Rectangle ⭐⭐⭐⭐⭐

```cpp
int maximalRectangle(vector<vector<char>>& matrix) {
    if (matrix.empty()) return 0;

    int m = matrix.size(), n = matrix[0].size();
    vector<int> heights(n, 0);
    int maxArea = 0;

    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            heights[j] = (matrix[i][j] == '1') ? heights[j] + 1 : 0;
        }
        maxArea = max(maxArea, largestRectangleArea(heights));
    }

    return maxArea;
}

// Time: O(m*n), Space: O(n)
```

---

#### Problem 17: Cherry Pickup ⭐⭐⭐⭐⭐

```cpp
int cherryPickup(vector<vector<int>>& grid) {
    int n = grid.size();
    vector<vector<int>> dp(n, vector<int>(n, -1));

    function<int(int, int)> solve = [&](int r, int c) -> int {
        if (r >= n || c >= n || grid[r][c] == -1) return INT_MIN;
        if (r == n - 1 && c == n - 1) return grid[r][c];

        if (dp[r][c] != -1) return dp[r][c];

        int result = grid[r][c] +
            max(solve(r+1, c), solve(r, c+1));

        return dp[r][c] = result;
    };

    return max(0, solve(0, 0));
}

// Time: O(n²), Space: O(n²)
```

---

#### Problem 18: Russian Doll Envelopes ⭐⭐⭐⭐⭐

```cpp
int maxEnvelopes(vector<vector<int>>& envelopes) {
    sort(envelopes.begin(), envelopes.end(), [](auto& a, auto& b) {
        if (a[0] != b[0]) return a[0] < b[0];
        return a[1] > b[1];  // Sort height in decreasing order
    });

    vector<int> dp;
    for (auto& e : envelopes) {
        auto it = lower_bound(dp.begin(), dp.end(), e[1]);
        if (it == dp.end()) {
            dp.push_back(e[1]);
        } else {
            *it = e[1];
        }
    }

    return dp.size();
}

// Time: O(n log n), Space: O(n)
```

---

#### Problem 19: Maximum Sum of Subarray with Constraint ⭐⭐⭐⭐⭐

```cpp
int maxSumSubarray(vector<int>& nums, int k) {
    // Maximum sum of subarray where adjacent elements are k apart
    vector<int> dp(nums.size());
    dp[0] = nums[0];

    for (int i = 1; i < nums.size(); i++) {
        dp[i] = nums[i];

        if (i >= k) {
            dp[i] = max(dp[i], nums[i] + dp[i - k]);
        }
    }

    return *max_element(dp.begin(), dp.end());
}

// Time: O(n), Space: O(n)
```

---

#### Problem 20: Paint House II ⭐⭐⭐⭐⭐

```cpp
int paintHouseII(vector<vector<int>>& costs) {
    if (costs.empty()) return 0;

    int n = costs.size();
    int k = costs[0].size();
    vector<vector<int>> dp(n, vector<int>(k));

    for (int j = 0; j < k; j++) {
        dp[0][j] = costs[0][j];
    }

    for (int i = 1; i < n; i++) {
        for (int j = 0; j < k; j++) {
            dp[i][j] = costs[i][j] + INT_MAX;
            for (int p = 0; p < k; p++) {
                if (p != j) {
                    dp[i][j] = min(dp[i][j], dp[i-1][p]);
                }
            }
        }
    }

    return *min_element(dp[n-1].begin(), dp[n-1].end());
}

// Time: O(n*k²), Space: O(n*k)
```

---

## Common Mistakes

1. ❌ Wrong base case initialization
2. ❌ Incorrect state transition
3. ❌ Array index out of bounds
4. ❌ Not checking if dp value is computed
5. ❌ Using recursion without memoization

---

## Comparison: Memoization vs Tabulation

| Feature     | Memoization         | Tabulation     |
| ----------- | ------------------- | -------------- |
| Approach    | Top-Down            | Bottom-Up      |
| Code style  | Recursive           | Iterative      |
| Space       | O(n) + recursion    | O(n)           |
| Overflow    | Stack overflow risk | No risk        |
| Computation | Only needed states  | All states     |
| Intuitive   | More natural        | Less intuitive |

---

## Time Complexity Patterns

```
Fibonacci: O(2ⁿ) → O(n) with DP
Knapsack: O(2ⁿ) → O(n×W) with DP
LCS: O(2^(m+n)) → O(m×n) with DP
```

**DP reduces exponential to polynomial!** 🚀

---

**Master DP for TCS NQT success!** 💎
