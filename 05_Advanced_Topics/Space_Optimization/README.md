# 📉 Space Optimization - Complete Guide

## Overview

**Space Optimization** reduces memory usage while maintaining correctness.

**Key Idea:** Trade time for space or eliminate unnecessary data structures.

---

## 📚 Space Optimization Techniques

### 1. Variable Reduction

**Before:** Store everything

```cpp
vector<int> dp(n);
for (int i = 0; i < n; i++) {
    dp[i] = arr[i] + dp[i-1];
}
// Space: O(n)
```

**After:** Keep only necessary variables

```cpp
int sum = 0;
for (int i = 0; i < n; i++) {
    sum += arr[i];
}
// Space: O(1)
```

---

### 2. Sliding Window Pattern

**Store only window elements.**

```cpp
// Two pointers approach
int maxSum = 0;
int windowSum = 0;

// Build initial window
for (int i = 0; i < k; i++) {
    windowSum += arr[i];
}

maxSum = windowSum;

// Slide window
for (int i = k; i < n; i++) {
    windowSum = windowSum - arr[i - k] + arr[i];
    maxSum = max(maxSum, windowSum);
}

// Space: O(1) for window, O(1) for result
```

---

### 3. In-Place Array Modification

**Modify array without extra space.**

```cpp
// Reverse array in-place
void reverse(vector<int>& arr) {
    int left = 0, right = arr.size() - 1;

    while (left < right) {
        swap(arr[left], arr[right]);
        left++;
        right--;
    }
}
// Space: O(1)
```

---

### 4. Use Hash for Quick Lookup

**Instead of nested loops.**

```cpp
// Brute force: O(n²) time
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        if (arr[i] + arr[j] == target) {
            return true;
        }
    }
}

// Optimized: O(n) time, O(n) space
unordered_set<int> seen;
for (int x : arr) {
    if (seen.count(target - x)) {
        return true;
    }
    seen.insert(x);
}
```

---

## DP Space Optimization

### 1D DP from 2D DP

**Fibonacci example:**

```cpp
// Original: O(n) space
vector<int> dp(n);
dp[0] = 0;
dp[1] = 1;

for (int i = 2; i < n; i++) {
    dp[i] = dp[i-1] + dp[i-2];
}

// Optimized: O(1) space
int prev = 0, curr = 1;

for (int i = 2; i < n; i++) {
    int next = prev + curr;
    prev = curr;
    curr = next;
}
```

### Matrix DP Optimization

```cpp
// Problem: Minimum path sum in grid

// Original: O(m*n) space
vector<vector<int>> dp(m, vector<int>(n));
for (int i = 0; i < m; i++) {
    for (int j = 0; j < n; j++) {
        dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1]);
    }
}

// Optimized: O(n) space (1D array)
vector<int> dp(n);
for (int i = 0; i < m; i++) {
    for (int j = 0; j < n; j++) {
        dp[j] = grid[i][j] + min(dp[j], dp[j-1]);
    }
}

// Ultra-optimized: O(1) space (modify grid)
for (int i = 0; i < m; i++) {
    for (int j = 0; j < n; j++) {
        if (i > 0) grid[i][j] += grid[i-1][j];
        if (j > 0) grid[i][j] = min(grid[i][j] + grid[i][j-1]);
    }
}
```

---

## Problems

### 1. House Robber ⭐⭐⭐⭐⭐

**Problem:** Rob houses without robbing adjacent ones.

```cpp
// Brute force: O(n) space
vector<int> dp(n);
dp[0] = nums[0];
dp[1] = max(nums[0], nums[1]);

for (int i = 2; i < n; i++) {
    dp[i] = max(nums[i] + dp[i-2], dp[i-1]);
}

return dp[n-1];

// Optimized: O(1) space
int prev1 = 0, prev2 = 0;

for (int num : nums) {
    int curr = max(num + prev1, prev2);
    prev1 = prev2;
    prev2 = curr;
}

return prev2;
```

**Time:** O(n) | **Space:** O(1)

---

### 2. Best Time to Buy Stock ⭐⭐⭐⭐⭐

**Problem:** Maximum profit with two transactions.

```cpp
// Brute force: O(n) space
vector<int> leftProfit(n), rightProfit(n);

// Calculate max profit if sell on day i
leftProfit[0] = 0;
int minPrice = prices[0];
for (int i = 1; i < n; i++) {
    minPrice = min(minPrice, prices[i]);
    leftProfit[i] = max(leftProfit[i-1], prices[i] - minPrice);
}

// Calculate max profit if buy on day i
rightProfit[n-1] = 0;
int maxPrice = prices[n-1];
for (int i = n-2; i >= 0; i--) {
    maxPrice = max(maxPrice, prices[i]);
    rightProfit[i] = max(rightProfit[i+1], maxPrice - prices[i]);
}

int maxProfitValue = 0;
for (int i = 0; i < n; i++) {
    maxProfitValue = max(maxProfitValue, leftProfit[i] + rightProfit[i]);
}

return maxProfitValue;

// Optimized: Can be reduced to O(1) with careful tracking
```

---

### 3. Climbing Stairs ⭐⭐⭐⭐⭐

```python
def climbStairs(n):
    # O(1) space
    prev, curr = 1, 1

    for i in range(2, n + 1):
        prev, curr = curr, prev + curr

    return curr
```

---

### 4. Coin Change ⭐⭐⭐⭐⭐

```cpp
int coinChange(vector<int>& coins, int amount) {
    // O(amount) space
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
```

---

### 5. Unique Paths ⭐⭐⭐⭐

```cpp
// Original: O(m*n) space
vector<vector<int>> dp(m, vector<int>(n, 1));

for (int i = 1; i < m; i++) {
    for (int j = 1; j < n; j++) {
        dp[i][j] = dp[i-1][j] + dp[i][j-1];
    }
}

return dp[m-1][n-1];

// Optimized: O(n) space
vector<int> dp(n, 1);

for (int i = 1; i < m; i++) {
    for (int j = 1; j < n; j++) {
        dp[j] += dp[j-1];
    }
}

return dp[n-1];

// Ultra-optimized: O(1) space (modify grid)
for (int i = 1; i < m; i++) {
    for (int j = 1; j < n; j++) {
        grid[i][j] += grid[i-1][j] + grid[i][j-1];
    }
}

return grid[m-1][n-1];
```

---

### 6. Range Sum Query ⭐⭐⭐⭐⭐

```cpp
class NumArray {
    vector<int> prefix;

public:
    NumArray(vector<int>& nums) {
        prefix.resize(nums.size() + 1);
        prefix[0] = 0;

        for (int i = 0; i < nums.size(); i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }

    int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
};

// Space: O(n) for prefix array
// Query time: O(1)
```

---

## Techniques Summary

| Technique             | Use Case                   | Result            |
| --------------------- | -------------------------- | ----------------- |
| Variable reduction    | Store only necessary state | O(n) → O(1)       |
| Sliding window        | Process fixed-size windows | O(kn) → O(n)      |
| In-place modification | Modify input array         | O(n) → O(1)       |
| DP space optimization | Use previous row only      | O(mn) → O(n)      |
| Prefix sums           | Range queries              | O(n) → O(1) query |
| Hash table            | Lookup optimization        | O(n²) → O(n)      |

---

## Rolling Array Pattern

**For DP where current depends on previous.**

```cpp
// Original: O(n) space
vector<vector<int>> dp(n, vector<int>(m));

// Optimized: O(m) space
vector<int> curr(m), prev(m);

for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {
        curr[j] = prev[j] + ...;
    }
    swap(prev, curr);
}
```

---

## 💡 TCS NQT Tips

1. **Always ask:** "Can I optimize space?"
2. **DP space optimization** - master this pattern
3. **Sliding window** - reduces O(n²) to O(n)
4. **In-place modifications** - watch for side effects
5. **Trade-offs** - sometimes increased time is acceptable
6. **Practice problems:** House Robber, Climbing Stairs, Stock Trading
7. **Interview tip:** Show both solutions, then optimize

---

## Space Optimization Checklist

- [ ] Can I use variables instead of arrays?
- [ ] Can I use sliding window?
- [ ] Can I modify input in-place?
- [ ] Can I optimize DP space?
- [ ] Do I need all historical data?
- [ ] Can I use compression?
- [ ] Is the trade-off worth it?

---

**Master space optimization for interview success!** 📉
