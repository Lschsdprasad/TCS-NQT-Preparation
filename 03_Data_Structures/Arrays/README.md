# 🔢 Arrays - Complete Guide

## Overview

Arrays are the most fundamental data structure - a collection of elements stored in contiguous memory locations. Arrays are **heavily tested** in TCS NQT and form the basis for many problems.

---

## 📚 Table of Contents

1. [Array Basics](#array-basics)
2. [Common Operations](#common-operations)
3. [Important Algorithms](#important-algorithms)
4. [Problem-Solving Patterns](#problem-solving-patterns)
5. [TCS NQT Practice Problems](#tcs-nqt-practice-problems)

---

## Array Basics

### What is an Array?

- Fixed-size, contiguous memory allocation
- Same data type elements
- **Zero-indexed** (first element at index 0)
- **Random access** - O(1) time to access any element

### Real-World Analogy

Think of an array as a **row of mailboxes** - numbered sequentially, same size, can quickly access any mailbox by its number.

### Declaration and Initialization

**C/C++:**

```cpp
int arr[5];  // Declaration
int arr[5] = {1, 2, 3, 4, 5};  // Initialization
int arr[] = {1, 2, 3};  // Size auto-calculated

// 2D Array
int matrix[3][3] = {{1,2,3}, {4,5,6}, {7,8,9}};
```

**Java:**

```java
int[] arr = new int[5];  // Declaration
int[] arr = {1, 2, 3, 4, 5};  // Initialization

// 2D Array
int[][] matrix = {{1,2,3}, {4,5,6}, {7,8,9}};
```

**Python:**

```python
arr = [1, 2, 3, 4, 5]  // List (dynamic array)
arr = list(range(5))  // [0, 1, 2, 3, 4]

// 2D Array (list of lists)
matrix = [[1,2,3], [4,5,6], [7,8,9]]
```

---

## Common Operations

### 1. Traversal

```cpp
// C++
void traverse(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### 2. Insertion

```cpp
// Insert at end
void insertEnd(int arr[], int& n, int element) {
    arr[n] = element;
    n++;
}

// Insert at specific position
void insertAt(int arr[], int& n, int pos, int element) {
    // Shift elements right
    for (int i = n; i > pos; i--) {
        arr[i] = arr[i-1];
    }
    arr[pos] = element;
    n++;
}
```

**Time Complexity:**

- At end: O(1)
- At beginning/middle: O(n) - due to shifting

### 3. Deletion

```cpp
// Delete from position
void deleteAt(int arr[], int& n, int pos) {
    // Shift elements left
    for (int i = pos; i < n-1; i++) {
        arr[i] = arr[i+1];
    }
    n--;
}
```

**Time Complexity:** O(n) - due to shifting

### 4. Searching

```cpp
// Linear Search
int linearSearch(int arr[], int n, int key) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == key) {
            return i;  // Found at index i
        }
    }
    return -1;  // Not found
}

// Binary Search (array must be sorted)
int binarySearch(int arr[], int n, int key) {
    int left = 0, right = n - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (arr[mid] == key) {
            return mid;
        } else if (arr[mid] < key) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return -1;
}
```

**Time Complexity:**

- Linear Search: O(n)
- Binary Search: O(log n)

---

## Important Algorithms

### 1. Find Maximum and Minimum

```cpp
void findMinMax(int arr[], int n) {
    if (n == 0) return;

    int minVal = arr[0];
    int maxVal = arr[0];

    for (int i = 1; i < n; i++) {
        if (arr[i] < minVal) {
            minVal = arr[i];
        }
        if (arr[i] > maxVal) {
            maxVal = arr[i];
        }
    }

    cout << "Minimum: " << minVal << endl;
    cout << "Maximum: " << maxVal << endl;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### 2. Reverse an Array

```cpp
void reverseArray(int arr[], int n) {
    int left = 0, right = n - 1;

    while (left < right) {
        // Swap
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;

        left++;
        right--;
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### 3. Rotate Array

```cpp
// Rotate array left by d positions
void rotateLeft(int arr[], int n, int d) {
    d = d % n;  // Handle d > n

    // Reverse first d elements
    reverse(arr, arr + d);

    // Reverse remaining elements
    reverse(arr + d, arr + n);

    // Reverse entire array
    reverse(arr, arr + n);
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### 4. Find Second Largest

```cpp
int findSecondLargest(int arr[], int n) {
    if (n < 2) return -1;

    int first = INT_MIN, second = INT_MIN;

    for (int i = 0; i < n; i++) {
        if (arr[i] > first) {
            second = first;
            first = arr[i];
        } else if (arr[i] > second && arr[i] != first) {
            second = arr[i];
        }
    }

    return (second == INT_MIN) ? -1 : second;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### 5. Remove Duplicates (Sorted Array)

```cpp
int removeDuplicates(int arr[], int n) {
    if (n == 0 || n == 1) return n;

    int j = 0;  // Index for unique elements

    for (int i = 0; i < n - 1; i++) {
        if (arr[i] != arr[i + 1]) {
            arr[j++] = arr[i];
        }
    }
    arr[j++] = arr[n - 1];  // Last element

    return j;  // New size
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### 6. Kadane's Algorithm (Maximum Subarray Sum)

```cpp
int maxSubarraySum(int arr[], int n) {
    int maxSoFar = arr[0];
    int maxEndingHere = arr[0];

    for (int i = 1; i < n; i++) {
        maxEndingHere = max(arr[i], maxEndingHere + arr[i]);
        maxSoFar = max(maxSoFar, maxEndingHere);
    }

    return maxSoFar;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Example:**

```
arr = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Maximum subarray sum = 6 (subarray: [4, -1, 2, 1])
```

---

## Problem-Solving Patterns

### Pattern 1: Two Pointer Technique

**Use when:** Finding pairs, reversing, partitioning

```cpp
// Find pair with given sum in sorted array
bool findPairWithSum(int arr[], int n, int target) {
    int left = 0, right = n - 1;

    while (left < right) {
        int sum = arr[left] + arr[right];

        if (sum == target) {
            return true;
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }
    return false;
}
```

**Time Complexity:** O(n)

### Pattern 2: Sliding Window

**Use when:** Subarray/substring problems

```cpp
// Maximum sum of k consecutive elements
int maxSumKElements(int arr[], int n, int k) {
    if (n < k) return -1;

    // Compute sum of first window
    int maxSum = 0;
    for (int i = 0; i < k; i++) {
        maxSum += arr[i];
    }

    int windowSum = maxSum;

    // Slide window
    for (int i = k; i < n; i++) {
        windowSum += arr[i] - arr[i - k];
        maxSum = max(maxSum, windowSum);
    }

    return maxSum;
}
```

**Time Complexity:** O(n)

### Pattern 3: Prefix Sum

**Use when:** Range sum queries

```cpp
// Precompute prefix sums
void computePrefixSum(int arr[], int prefix[], int n) {
    prefix[0] = arr[0];
    for (int i = 1; i < n; i++) {
        prefix[i] = prefix[i-1] + arr[i];
    }
}

// Get sum of elements from index l to r
int rangeSum(int prefix[], int l, int r) {
    if (l == 0) return prefix[r];
    return prefix[r] - prefix[l-1];
}
```

**Time Complexity:**

- Precomputation: O(n)
- Query: O(1)

---

## TCS NQT Practice Problems

### Problem 1: Find Missing Number

**Problem:** Array contains n-1 numbers from 1 to n. Find missing number.

```cpp
int findMissing(int arr[], int n) {
    // Method 1: Sum formula
    int totalSum = n * (n + 1) / 2;
    int arrSum = 0;

    for (int i = 0; i < n - 1; i++) {
        arrSum += arr[i];
    }

    return totalSum - arrSum;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### Problem 2: Move Zeros to End

**Problem:** Move all zeros to end while maintaining order of non-zero elements.

```cpp
void moveZerosToEnd(int arr[], int n) {
    int j = 0;  // Index for non-zero elements

    // Move all non-zero elements to front
    for (int i = 0; i < n; i++) {
        if (arr[i] != 0) {
            arr[j++] = arr[i];
        }
    }

    // Fill remaining with zeros
    while (j < n) {
        arr[j++] = 0;
    }
}
```

**Example:**

```
Input:  [1, 0, 2, 0, 3, 0, 4]
Output: [1, 2, 3, 4, 0, 0, 0]
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### Problem 3: Find Leaders in Array

**Problem:** Element is leader if it's greater than all elements to its right.

```cpp
void printLeaders(int arr[], int n) {
    int maxFromRight = arr[n-1];
    cout << maxFromRight << " ";  // Rightmost is always leader

    for (int i = n-2; i >= 0; i--) {
        if (arr[i] > maxFromRight) {
            cout << arr[i] << " ";
            maxFromRight = arr[i];
        }
    }
}
```

**Example:**

```
Input:  [16, 17, 4, 3, 5, 2]
Output: 17 5 2
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### Problem 4: Rearrange Positive and Negative

**Problem:** Rearrange array so positive and negative numbers alternate.

```cpp
void rearrange(int arr[], int n) {
    int positive = 0, negative = 1;

    while (positive < n && negative < n) {
        // Find misplaced positive
        while (positive < n && arr[positive] >= 0) {
            positive += 2;
        }

        // Find misplaced negative
        while (negative < n && arr[negative] < 0) {
            negative += 2;
        }

        // Swap if both found
        if (positive < n && negative < n) {
            swap(arr[positive], arr[negative]);
        }
    }
}
```

### Problem 5: Find Equilibrium Index

**Problem:** Index where sum of left elements equals sum of right elements.

```cpp
int findEquilibriumIndex(int arr[], int n) {
    int totalSum = 0;
    for (int i = 0; i < n; i++) {
        totalSum += arr[i];
    }

    int leftSum = 0;
    for (int i = 0; i < n; i++) {
        // Right sum = total - leftSum - current element
        int rightSum = totalSum - leftSum - arr[i];

        if (leftSum == rightSum) {
            return i;
        }

        leftSum += arr[i];
    }

    return -1;  // No equilibrium index
}
```

**Example:**

```
Input:  [1, 7, 3, 6, 5, 6]
Output: 3 (index 3, arr[3] = 6)
Left sum: 1+7+3 = 11, Right sum: 5+6 = 11
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### Problem 6: Stock Buy-Sell Problem

**Problem:** Find maximum profit from buying and selling once.

```cpp
int maxProfit(int prices[], int n) {
    if (n < 2) return 0;

    int minPrice = prices[0];
    int maxProfit = 0;

    for (int i = 1; i < n; i++) {
        // Update minimum price
        minPrice = min(minPrice, prices[i]);

        // Calculate profit if sold today
        int profit = prices[i] - minPrice;

        // Update maximum profit
        maxProfit = max(maxProfit, profit);
    }

    return maxProfit;
}
```

**Example:**

```
Input:  [7, 1, 5, 3, 6, 4]
Output: 5 (buy at 1, sell at 6)
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## Advanced Array Concepts

### 1. Prefix/Suffix Precomputation

Use prefix/suffix arrays to answer range or product queries quickly.

### 2. Difference Array

Efficient range updates in O(1) per update, then rebuild once.

### 3. Monotonic Stack + Array Indexing

Used for next greater/smaller element and histogram-area style problems.

### 4. Kadane + Variants

Maximum/minimum subarray, circular maximum subarray.

---

## 20 Practice Problems with Solution Direction

### **Level 1: Basic (1-5)**

1. **Second Largest Element** — track max/second max in one pass; O(n), O(1)
2. **Move Zeroes** — stable write index; O(n), O(1)
3. **Rotate Array by K** — triple reverse; O(n), O(1)
4. **Missing Number (0..n)** — XOR/sum trick; O(n), O(1)
5. **Remove Duplicates from Sorted Array** — two pointers; O(n), O(1)

### **Level 2: Intermediate (6-13)**

6. **Maximum Subarray Sum** — Kadane; O(n), O(1)
7. **Best Time to Buy and Sell Stock** — min-so-far tracking; O(n), O(1)
8. **Product of Array Except Self** — prefix/suffix products; O(n), O(1)
9. **Majority Element** — Boyer-Moore voting; O(n), O(1)
10. **Find All Duplicates in Array** — index marking/cyclic idea; O(n), O(1)
11. **Merge Intervals** — sort + merge sweep; O(n log n), O(n)
12. **Set Matrix Zeroes** — first row/col markers; O(mn), O(1)
13. **Subarray Sum Equals K** — prefix map; O(n), O(n)

### **Level 3: Advanced (14-20)**

14. **Trapping Rain Water** — two pointers or prefix max; O(n), O(1)
15. **Maximum Product Subarray** — track max/min ending; O(n), O(1)
16. **First Missing Positive** — index placement; O(n), O(1)
17. **Count Inversions** — merge sort counting; O(n log n), O(n)
18. **Median of Two Sorted Arrays** — partition binary search; O(log(min(m,n))), O(1)
19. **Maximum Sum Circular Subarray** — Kadane + total sum; O(n), O(1)
20. **Candy Distribution** — two directional passes; O(n), O(n)

For each problem, verify edge cases: empty array, all same values, negatives, overflow in sums/products.

---

## Common Mistakes to Avoid

1. Off-by-one index errors in loops and ranges.
2. Not handling `n = 0` and `n = 1` separately.
3. Overflow in sum/product with `int`.
4. Modifying structure while iterating without invariant.

---

## Interview Tips for TCS NQT

1. Start with brute force quickly, then optimize pattern.
2. Mention why two-pointer/prefix/hash works.
3. Always state time + space complexity.
4. Dry run one sample to prove correctness.

---

## Complexity Chart

| Operation           | Time     | Space |
| ------------------- | -------- | ----- |
| Access              | O(1)     | -     |
| Search (unsorted)   | O(n)     | O(1)  |
| Search (sorted)     | O(log n) | O(1)  |
| Insert at end       | O(1)     | O(1)  |
| Insert at beginning | O(n)     | O(1)  |
| Delete              | O(n)     | O(1)  |
| Traversal           | O(n)     | O(1)  |

---

**Master arrays - they're the foundation for all data structures!** 🚀
