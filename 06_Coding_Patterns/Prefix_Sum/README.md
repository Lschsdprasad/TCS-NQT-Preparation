# ➕ Prefix Sum - Complete Guide

## Overview

**Prefix Sum** is a technique to precompute cumulative sums for **fast range queries**.

**Key Idea:** Answer range sum queries in **O(1)** after O(n) preprocessing.

---

## 📚 When to Use?

✅ **Use prefix sum when:**

- Multiple range sum queries
- Subarray sum problems
- Finding subarrays with given sum
- 2D matrix range queries
- Keywords: "sum of range", "subarray sum"

---

## Basic Concept

### Without Prefix Sum: O(n) per query ❌

```cpp
int rangeSum(vector<int>& arr, int left, int right) {
    int sum = 0;
    for (int i = left; i <= right; i++) {
        sum += arr[i];
    }
    return sum;
}
// For Q queries: O(Q × n)
```

### With Prefix Sum: O(1) per query ✅

```cpp
// Build prefix sum: O(n)
vector<int> prefix(n+1, 0);
for (int i = 0; i < n; i++) {
    prefix[i+1] = prefix[i] + arr[i];
}

// Query: O(1)
int rangeSum(int left, int right) {
    return prefix[right+1] - prefix[left];
}
// For Q queries: O(n + Q)
```

---

## Formula

```
prefix[i] = arr[0] + arr[1] + ... + arr[i-1]

sum(left, right) = prefix[right+1] - prefix[left]
```

**Example:**

```
arr    = [3, 1, 4, 1, 5]
prefix = [0, 3, 4, 8, 9, 14]

sum(1, 3) = prefix[4] - prefix[1] = 9 - 3 = 6
           = arr[1] + arr[2] + arr[3] = 1 + 4 + 1 = 6 ✅
```

---

## Problems

### 1. Range Sum Query (Immutable) ⭐⭐⭐⭐⭐

**Problem:** Multiple queries for sum of range [left, right].

```cpp
#include <iostream>
#include <vector>
using namespace std;

class RangeSumQuery {
private:
    vector<int> prefix;

public:
    RangeSumQuery(vector<int>& nums) {
        int n = nums.size();
        prefix.resize(n + 1, 0);

        // Build prefix sum
        for (int i = 0; i < n; i++) {
            prefix[i+1] = prefix[i] + nums[i];
        }
    }

    int sumRange(int left, int right) {
        return prefix[right+1] - prefix[left];
    }
};

int main() {
    vector<int> nums = {-2, 0, 3, -5, 2, -1};
    RangeSumQuery rsq(nums);

    cout << rsq.sumRange(0, 2) << endl;  // 1
    cout << rsq.sumRange(2, 5) << endl;  // -1
    cout << rsq.sumRange(0, 5) << endl;  // -3

    return 0;
}
```

**Time Complexity:**

- Preprocessing: O(n)
- Query: O(1)

**Space Complexity:** O(n)

---

### 2. Subarray Sum Equals K ⭐⭐⭐⭐⭐

**Problem:** Count subarrays with sum K.

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
using namespace std;

int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> prefixCount;
    prefixCount[0] = 1;  // Empty subarray

    int prefixSum = 0;
    int count = 0;

    for (int num : nums) {
        prefixSum += num;

        // Check if (prefixSum - k) exists
        if (prefixCount.find(prefixSum - k) != prefixCount.end()) {
            count += prefixCount[prefixSum - k];
        }

        prefixCount[prefixSum]++;
    }

    return count;
}

int main() {
    vector<int> nums = {1, 1, 1};
    int k = 2;

    cout << "Count: " << subarraySum(nums, k) << endl;
    // Output: 2 ([1,1] at index 0-1 and 1-2)

    return 0;
}
```

**Logic:** If `prefix[j] - prefix[i] = k`, then `prefix[i] = prefix[j] - k`

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

### 3. Product of Array Except Self ⭐⭐⭐⭐⭐

**Problem:** Calculate product of all elements except current.

```python
def productExceptSelf(nums):
    n = len(nums)
    result = [1] * n

    # Left products
    left = 1
    for i in range(n):
        result[i] = left
        left *= nums[i]

    # Right products
    right = 1
    for i in range(n-1, -1, -1):
        result[i] *= right
        right *= nums[i]

    return result

nums = [1, 2, 3, 4]
print(productExceptSelf(nums))  # [24, 12, 8, 6]
```

**Dry Run (nums=[1,2,3,4]):**

```
Left pass:  [1, 1, 2, 6]
Right pass: [24, 12, 8, 6]
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1) excluding output

---

### 4. Contiguous Array ⭐⭐⭐⭐⭐

**Problem:** Longest subarray with equal 0s and 1s.

```cpp
int findMaxLength(vector<int>& nums) {
    unordered_map<int, int> map;
    map[0] = -1;  // Base case

    int maxLen = 0;
    int count = 0;  // +1 for 1, -1 for 0

    for (int i = 0; i < nums.size(); i++) {
        count += (nums[i] == 1) ? 1 : -1;

        if (map.find(count) != map.end()) {
            maxLen = max(maxLen, i - map[count]);
        } else {
            map[count] = i;
        }
    }

    return maxLen;
}
```

**Logic:** Treat 0 as -1. Equal 0s and 1s means sum = 0.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

### 5. 2D Prefix Sum (Range Sum Query 2D) ⭐⭐⭐⭐⭐

**Problem:** Sum of rectangle in matrix.

```java
public class RangeSum2D {
    private int[][] prefix;

    public RangeSum2D(int[][] matrix) {
        if (matrix.length == 0) return;

        int m = matrix.length;
        int n = matrix[0].length;
        prefix = new int[m+1][n+1];

        // Build 2D prefix sum
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                prefix[i][j] = matrix[i-1][j-1]
                             + prefix[i-1][j]
                             + prefix[i][j-1]
                             - prefix[i-1][j-1];
            }
        }
    }

    public int sumRegion(int r1, int c1, int r2, int c2) {
        return prefix[r2+1][c2+1]
             - prefix[r1][c2+1]
             - prefix[r2+1][c1]
             + prefix[r1][c1];
    }

    public static void main(String[] args) {
        int[][] matrix = {
            {3, 0, 1, 4, 2},
            {5, 6, 3, 2, 1},
            {1, 2, 0, 1, 5}
        };

        RangeSum2D obj = new RangeSum2D(matrix);
        System.out.println(obj.sumRegion(1, 1, 2, 3));  // 8
    }
}
```

**Formula:**

```
sum(r1,c1,r2,c2) = prefix[r2+1][c2+1]
                 - prefix[r1][c2+1]
                 - prefix[r2+1][c1]
                 + prefix[r1][c1]
```

**Time Complexity:** O(1) per query  
**Space Complexity:** O(m×n)

---

### 6. Running Sum of 1D Array ⭐⭐⭐⭐⭐

```python
def runningSum(nums):
    result = []
    total = 0

    for num in nums:
        total += num
        result.append(total)

    return result

nums = [1, 2, 3, 4]
print(runningSum(nums))  # [1, 3, 6, 10]
```

---

## TCS NQT Problems

### Problem 1: Equilibrium Index ⭐⭐⭐⭐⭐

**Problem:** Find index where left sum equals right sum.

```cpp
int equilibriumIndex(vector<int>& arr) {
    int totalSum = 0;
    for (int x : arr) {
        totalSum += x;
    }

    int leftSum = 0;

    for (int i = 0; i < arr.size(); i++) {
        int rightSum = totalSum - leftSum - arr[i];

        if (leftSum == rightSum) {
            return i;
        }

        leftSum += arr[i];
    }

    return -1;
}

int main() {
    vector<int> arr = {-7, 1, 5, 2, -4, 3, 0};
    cout << "Equilibrium at: " << equilibriumIndex(arr) << endl;
    // Output: 3 (left=-1, right=-1)

    return 0;
}
```

---

### Problem 2: Max Sum Rectangle in 2D Matrix ⭐⭐⭐⭐

**Problem:** Find rectangle with maximum sum.

```python
def maxSumRectangle(matrix):
    m, n = len(matrix), len(matrix[0])
    maxSum = float('-inf')

    for left in range(n):
        temp = [0] * m

        for right in range(left, n):
            # Add column to temp
            for i in range(m):
                temp[i] += matrix[i][right]

            # Kadane's algorithm on temp
            currentMax = maxSubarraySum(temp)
            maxSum = max(maxSum, currentMax)

    return maxSum

def maxSubarraySum(arr):
    maxSoFar = float('-inf')
    maxEndingHere = 0

    for x in arr:
        maxEndingHere = max(x, maxEndingHere + x)
        maxSoFar = max(maxSoFar, maxEndingHere)

    return maxSoFar

matrix = [
    [1, 2, -1, -4, -20],
    [-8, -3, 4, 2, 1],
    [3, 8, 10, 1, 3]
]
print(maxSumRectangle(matrix))  # 29
```

---

## Kadane's Algorithm (Related)

**Problem:** Maximum subarray sum.

```cpp
int maxSubarraySum(vector<int>& arr) {
    int maxSoFar = INT_MIN;
    int maxEndingHere = 0;

    for (int x : arr) {
        maxEndingHere = max(x, maxEndingHere + x);
        maxSoFar = max(maxSoFar, maxEndingHere);
    }

    return maxSoFar;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## Advanced Prefix Sum Concepts

### 1. Prefix Frequency Hashing

Use hash maps over prefix values for count-based subarray queries.

### 2. Difference Array + Prefix Rebuild

Efficient for many range updates, then one reconstruction pass.

### 3. 2D Prefix with Inclusion-Exclusion

Rectangle sum in O(1) after O(mn) preprocessing.

### 4. Modular Prefix Reasoning

If two prefixes have same remainder mod `k`, subarray between them is divisible by `k`.

---

## 20 Practice Problems with Solution Ideas

### **Level 1: Basic (1-5)**

1. **Range Sum Query - Immutable** — prefix array; O(1) query
2. **Find Pivot Index** — total sum + running left sum; O(n), O(1)
3. **Running Sum of 1D Array** — in-place prefix; O(n), O(1)
4. **Left and Right Sum Differences** — left prefix + total subtraction; O(n), O(1)
5. **Find the Highest Altitude** — prefix max tracking; O(n), O(1)

### **Level 2: Intermediate (6-13)**

6. **Subarray Sum Equals K** — prefix frequency map; O(n), O(n)
7. **Continuous Subarray Sum** — remainder index map; O(n), O(min(n,k))
8. **Contiguous Array (equal 0 and 1)** — map over transformed prefix; O(n), O(n)
9. **Number of Subarrays Divisible by K** — remainder counts; O(n), O(k)
10. **Binary Subarrays With Sum** — prefix counts or atMost transform; O(n), O(n)
11. **Path Sum III (tree prefix)** — DFS + prefix map; O(n), O(h)
12. **Product of Array Except Self** — left/right prefix products; O(n), O(1) extra
13. **Corporate Flight Bookings** — difference array + prefix restore; O(n+m), O(n)

### **Level 3: Advanced (14-20)**

14. **Max Sum of Rectangle No Larger Than K** — 2D compression + ordered prefix set; O(min(m,n)^2 \* max(m,n) log n)
15. **Count of Range Sum** — prefix + merge-sort counting / BIT; O(n log n)
16. **Shortest Subarray with Sum at Least K** — prefix + monotonic deque; O(n)
17. **Car Pooling** — difference array on timeline; O(n + range)
18. **Maximum Size Subarray Sum Equals K** — first index for prefix; O(n), O(n)
19. **Make Sum Divisible by P** — prefix mod map for shortest removal; O(n), O(p)
20. **2D Range Sum Query Mutable (Fenwick/Segment)** — extension beyond static prefix; O(log n log m)

---

## 💡 TCS NQT Tips

1. Keep `prefix[0] = 0` mental model for cleaner formulas.
2. For counting subarrays, store **frequency**, not just existence.
3. For longest length problems, store **first occurrence** index.
4. Be careful with negative values and modulo normalization.
5. Choose prefix + hashmap when brute force is O(n²).

---

## Common Patterns

### Pattern 1: Count Subarrays

```
prefix[j] - prefix[i] = target  =>  need previous prefix of (current - target)
```

### Pattern 2: Range Queries

```
Build once in O(n), answer each query in O(1)
```

### Pattern 3: 2D Matrix

```
Use inclusion-exclusion on 2D prefix corners
```

---

## Complexity Comparison

| Approach       | Time (Q queries) | Space     |
| -------------- | ---------------- | --------- |
| Brute Force    | O(Q × n)         | O(1)      |
| Prefix Sum     | O(n + Q)         | O(n)      |
| **For Q >> n** | **Much faster!** | Trade-off |

---

**Master prefix sum for fast range queries!** ➕
