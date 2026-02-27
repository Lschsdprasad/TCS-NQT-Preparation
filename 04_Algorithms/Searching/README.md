# 🔍 Searching Algorithms - Complete Guide

## Overview

Searching algorithms are used to find an element in a collection. Mastering these is **essential for TCS NQT**.

---

## 📚 Table of Contents

1. [Linear Search](#linear-search)
2. [Binary Search](#binary-search)
3. [Binary Search Variants](#binary-search-variants)
4. [TCS NQT Problems](#tcs-nqt-problems)

---

## 1. Linear Search ⭐⭐⭐⭐⭐

### Concept

Check each element sequentially until found.

### Algorithm

```
1. Start from first element
2. Compare each element with target
3. If found, return index
4. If not found, return -1
```

### Implementation (C++)

```cpp
#include <iostream>
using namespace std;

int linearSearch(int arr[], int n, int target) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == target) {
            return i;  // Found at index i
        }
    }
    return -1;  // Not found
}

int main() {
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 22;

    int result = linearSearch(arr, n, target);

    if (result != -1)
        cout << "Element found at index: " << result << endl;
    else
        cout << "Element not found" << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**When to use:** Unsorted arrays, small datasets

---

## 2. Binary Search ⭐⭐⭐⭐⭐

###Concept

Divide and conquer on **sorted array**. Compare with middle element.

### Prerequisites

- Array must be **sorted**

### Algorithm

```
1. Set left = 0, right = n-1
2. While left <= right:
   a. mid = left + (right - left) / 2
   b. If arr[mid] == target, return mid
   c. If arr[mid] < target, search right half (left = mid + 1)
   d. If arr[mid] > target, search left half (right = mid - 1)
3. Return -1 (not found)
```

### Implementation (C++)

```cpp
#include <iostream>
using namespace std;

int binarySearch(int arr[], int n, int target) {
    int left = 0, right = n - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;  // Avoid overflow

        if (arr[mid] == target) {
            return mid;  // Found
        }
        else if (arr[mid] < target) {
            left = mid + 1;  // Search right half
        }
        else {
            right = mid - 1;  // Search left half
        }
    }

    return -1;  // Not found
}

int main() {
    int arr[] = {2, 3, 4, 10, 40, 50, 60};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 10;

    int result = binarySearch(arr, n, target);

    if (result != -1)
        cout << "Element found at index: " << result << endl;
    else
        cout << "Element not found" << endl;

    return 0;
}
```

**Dry Run:**

```
Array: [2, 3, 4, 10, 40, 50, 60], target = 10

Step 1: left=0, right=6, mid=3, arr[3]=10 ✓ FOUND!
```

**Time Complexity:** O(log n)  
**Space Complexity:** O(1)

---

### Recursive Binary Search

```cpp
int binarySearchRecursive(int arr[], int left, int right, int target) {
    if (left > right) {
        return -1;  // Base case: not found
    }

    int mid = left + (right - left) / 2;

    if (arr[mid] == target) {
        return mid;
    }
    else if (arr[mid] < target) {
        return binarySearchRecursive(arr, mid + 1, right, target);
    }
    else {
        return binarySearchRecursive(arr, left, mid - 1, target);
    }
}
```

**Time Complexity:** O(log n)  
**Space Complexity:** O(log n) - recursion stack

---

### Python Implementation

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1

arr = [2, 3, 4, 10, 40, 50, 60]
target = 10
result = binary_search(arr, target)

if result != -1:
    print(f"Element found at index: {result}")
else:
    print("Element not found")
```

---

### Java Implementation

```java
public class BinarySearch {
    static int binarySearch(int[] arr, int target) {
        int left = 0, right = arr.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (arr[mid] == target) {
                return mid;
            }
            else if (arr[mid] < target) {
                left = mid + 1;
            }
            else {
                right = mid - 1;
            }
        }

        return -1;
    }

    public static void main(String[] args) {
        int[] arr = {2, 3, 4, 10, 40, 50, 60};
        int target = 10;

        int result = binarySearch(arr, target);

        if (result != -1)
            System.out.println("Element found at index: " + result);
        else
            System.out.println("Element not found");
    }
}
```

---

## 3. Binary Search Variants

### A. First Occurrence ⭐⭐⭐⭐

**Problem:** Find first occurrence in sorted array with duplicates.

**Input:** `[1, 2, 2, 2, 3, 4, 5], target = 2`  
**Output:** `1`

```cpp
int firstOccurrence(int arr[], int n, int target) {
    int left = 0, right = n - 1;
    int result = -1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            result = mid;
            right = mid - 1;  // Continue searching in left half
        }
        else if (arr[mid] < target) {
            left = mid + 1;
        }
        else {
            right = mid - 1;
        }
    }

    return result;
}
```

---

### B. Last Occurrence ⭐⭐⭐⭐

**Problem:** Find last occurrence.

**Input:** `[1, 2, 2, 2, 3, 4, 5], target = 2`  
**Output:** `3`

```cpp
int lastOccurrence(int arr[], int n, int target) {
    int left = 0, right = n - 1;
    int result = -1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            result = mid;
            left = mid + 1;  // Continue searching in right half
        }
        else if (arr[mid] < target) {
            left = mid + 1;
        }
        else {
            right = mid - 1;
        }
    }

    return result;
}
```

---

### C. Count Occurrences ⭐⭐⭐⭐

**Problem:** Count occurrences of element.

**Input:** `[1, 2, 2, 2, 3, 4, 5], target = 2`  
**Output:** `3`

```cpp
int countOccurrences(int arr[], int n, int target) {
    int first = firstOccurrence(arr, n, target);

    if (first == -1) {
        return 0;  // Element not found
    }

    int last = lastOccurrence(arr, n, target);

    return last - first + 1;
}
```

**Time Complexity:** O(log n)

---

### D. Search in Rotated Sorted Array ⭐⭐⭐⭐⭐

**Problem:** Array rotated at pivot. Find target.

**Input:** `[4, 5, 6, 7, 0, 1, 2], target = 0`  
**Output:** `4`

```cpp
int searchRotated(int arr[], int n, int target) {
    int left = 0, right = n - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            return mid;
        }

        // Check which half is sorted
        if (arr[left] <= arr[mid]) {
            // Left half is sorted
            if (target >= arr[left] && target < arr[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {
            // Right half is sorted
            if (target > arr[mid] && target <= arr[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }

    return -1;
}
```

**Time Complexity:** O(log n)

---

### E. Peak Element ⭐⭐⭐⭐

**Problem:** Find peak element (greater than neighbors).

**Input:** `[1, 3, 20, 4, 1, 0]`  
**Output:** `20` (index 2)

```python
def findPeak(arr):
    left, right = 0, len(arr) - 1

    while left < right:
        mid = (left + right) // 2

        if arr[mid] > arr[mid + 1]:
            # Peak is on left side (including mid)
            right = mid
        else:
            # Peak is on right side
            left = mid + 1

    return left

arr = [1, 3, 20, 4, 1, 0]
peak_index = findPeak(arr)
print(f"Peak element at index {peak_index}: {arr[peak_index]}")
```

**Time Complexity:** O(log n)

---

### F. Square Root (Binary Search on Answer) ⭐⭐⭐⭐

**Problem:** Find floor of square root.

**Input:** `x = 28`  
**Output:** `5` (since 5² = 25 < 28 < 36 = 6²)

```cpp
int sqrt(int x) {
    if (x == 0 || x == 1) {
        return x;
    }

    int left = 1, right = x;
    int result = 0;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (mid <= x / mid) {  // Avoid overflow (mid * mid <= x)
            result = mid;
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return result;
}
```

**Time Complexity:** O(log n)

---

## TCS NQT Problems

### Problem 1: Find Element in Infinite Array ⭐⭐⭐⭐

**Problem:** Find element in sorted infinite array.

**Approach:**

1. Find range where element exists (exponential search)
2. Apply binary search in that range

```cpp
int binarySearch(int arr[], int left, int right, int target);

int searchInfinite(int arr[], int target) {
    // Find range
    int left = 0, right = 1;

    while (arr[right] < target) {
        left = right;
        right = right * 2;
    }

    // Binary search in range [left, right]
    return binarySearch(arr, left, right, target);
}
```

**Time Complexity:** O(log p) where p = position of target

---

### Problem 2: Search in 2D Matrix ⭐⭐⭐⭐

**Problem:** Search in row-wise and column-wise sorted matrix.

**Input:**

```
1  3  5
7  9  11
13 15 17
```

**Target:** `9`  
**Output:** `Found`

```cpp
bool searchMatrix(int matrix[][3], int rows, int cols, int target) {
    int row = 0, col = cols - 1;  // Start from top-right

    while (row < rows && col >= 0) {
        if (matrix[row][col] == target) {
            return true;
        }
        else if (matrix[row][col] > target) {
            col--;  // Move left
        }
        else {
            row++;  // Move down
        }
    }

    return false;
}
```

**Time Complexity:** O(m + n)

---

## Comparison: Linear vs Binary Search

| Feature          | Linear Search  | Binary Search                      |
| ---------------- | -------------- | ---------------------------------- |
| Requirement      | Any array      | Sorted array                       |
| Time Complexity  | O(n)           | O(log n)                           |
| Space Complexity | O(1)           | O(1) iterative, O(log n) recursive |
| Best for         | Small/unsorted | Large sorted                       |
| Implementation   | Simple         | Moderate                           |

---

## Advanced Concepts & Edge Cases

### 1. Binary Search Boundary Cases

```cpp
// Edge Case 1: Array with duplicates
int firstOccurrence(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;
    int result = -1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target) {
            result = mid;
            right = mid - 1;  // Continue searching left
        }
        else if (nums[mid] < target) {
            left = mid + 1;
        }
        else {
            right = mid - 1;
        }
    }

    return result;
}

// Edge Case 2: Floating point binary search
double sqrtBinary(double x, double epsilon = 1e-9) {
    double left = 0, right = max(1.0, x);

    while (right - left > epsilon) {
        double mid = (left + right) / 2;
        if (mid * mid < x) {
            left = mid;
        } else {
            right = mid;
        }
    }

    return left;
}
```

### 2. Two Pointer Search

```cpp
// Valid Two Sum
bool twoSum(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;

    while (left < right) {
        int sum = nums[left] + nums[right];

        if (sum == target) return true;
        else if (sum < target) left++;
        else right--;
    }

    return false;
}
```

### 3. Binary Search on Answer

```cpp
// Find minimum capacity to ship all packages within days
int shipWithinDays(vector<int>& weights, int days) {
    int left = *max_element(weights.begin(), weights.end());
    int right = accumulate(weights.begin(), weights.end(), 0);

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (canShipInDays(weights, mid, days)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }

    return left;
}

bool canShipInDays(vector<int>& weights, int capacity, int days) {
    int daysNeeded = 1;
    int currentLoad = 0;

    for (int w : weights) {
        if (currentLoad + w <= capacity) {
            currentLoad += w;
        } else {
            daysNeeded++;
            currentLoad = w;
        }
    }

    return daysNeeded <= days;
}
```

### 4. Rotated Array Search

```cpp
// Find target in rotated sorted array with duplicates
int searchRotatedWithDups(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target) return mid;

        // Handle duplicates by shrinking
        if (nums[left] == nums[mid] && nums[mid] == nums[right]) {
            left++;
            right--;
            continue;
        }

        // Check which half is sorted
        if (nums[left] <= nums[mid]) {
            // Left half is sorted
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {
            // Right half is sorted
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }

    return -1;
}
```

---

## 20 Practice Problems with Solutions

### **Level 1: Basic (Problems 1-5)**

#### Problem 1: Search Insert Position ⭐⭐⭐⭐

```cpp
int searchInsert(vector<int>& nums, int target) {
    int left = 0, right = nums.size();

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return left;
}

// Time: O(log n), Space: O(1)
// Returns index where target is, or where it should be inserted
```

---

#### Problem 2: Guess Number Higher or Lower ⭐⭐⭐⭐

```cpp
int guessNumber(int n) {
    int left = 1, right = n;

    while (left <= right) {
        int mid = left + (right - left) / 2;
        int result = guess(mid);

        if (result == 0) return mid;
        else if (result < 0) right = mid - 1;
        else left = mid + 1;
    }

    return -1;
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 3: Peak Index in Mountain Array ⭐⭐⭐⭐

```cpp
int peakIndexInMountainArray(vector<int>& arr) {
    int left = 0, right = arr.size() - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (arr[mid] > arr[mid + 1]) {
            right = mid;  // Peak is on left side including mid
        } else {
            left = mid + 1;  // Peak is on right side
        }
    }

    return left;
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 4: Valid Perfect Square ⭐⭐⭐⭐

```cpp
bool isPerfectSquare(int num) {
    if (num == 1) return true;

    long long left = 1, right = num;

    while (left <= right) {
        long long mid = left + (right - left) / 2;
        long long square = mid * mid;

        if (square == num) return true;
        else if (square < num) left = mid + 1;
        else right = mid - 1;
    }

    return false;
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 5: Find Smallest Letter Greater Than Target ⭐⭐⭐⭐

```cpp
char nextGreatestLetter(vector<char>& letters, char target) {
    int left = 0, right = letters.size();

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (letters[mid] <= target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }

    return letters[left % letters.size()];
}

// Time: O(log n), Space: O(1)
```

---

### **Level 2: Intermediate (Problems 6-13)**

#### Problem 6: First Bad Version ⭐⭐⭐⭐⭐

```cpp
int firstBadVersion(int n) {
    int left = 1, right = n;

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (isBadVersion(mid)) {
            right = mid;  // Might be first, continue left
        } else {
            left = mid + 1;  // Definitely not first
        }
    }

    return left;
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 7: Find K Closest Elements ⭐⭐⭐⭐⭐

```cpp
vector<int> findClosestElements(vector<int>& arr, int k, int x) {
    int left = 0, right = arr.size() - k;

    while (left < right) {
        int mid = left + (right - left) / 2;

        // Compare distances of leftmost and rightmost in window
        if (x - arr[mid] > arr[mid + k] - x) {
            left = mid + 1;  // Window should move right
        } else {
            right = mid;  // Window should stay or move left
        }
    }

    return vector<int>(arr.begin() + left, arr.begin() + left + k);
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 8: Search in Rotated Sorted Array ⭐⭐⭐⭐⭐

```cpp
int search(vector<int>& nums, int target) {
    int left = 0, right = nums.size() - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] == target) return mid;

        if (nums[left] <= nums[mid]) {
            // Left half is sorted
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {
            // Right half is sorted
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }

    return -1;
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 9: Find Minimum in Rotated Sorted Array ⭐⭐⭐⭐⭐

```cpp
int findMin(vector<int>& nums) {
    int left = 0, right = nums.size() - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (nums[mid] > nums[right]) {
            left = mid + 1;  // Min is on right
        } else {
            right = mid;  // Min is on left including mid
        }
    }

    return nums[left];
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 10: Single Element in Sorted Array ⭐⭐⭐⭐⭐

```cpp
int singleNonDuplicate(vector<int>& nums) {
    int left = 0, right = nums.size() - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;

        // Ensure mid is at even index
        if (mid % 2 == 1) mid--;

        // Check if pair exists
        if (nums[mid] == nums[mid + 1]) {
            left = mid + 2;  // Single is on right
        } else {
            right = mid;  // Single is on left
        }
    }

    return nums[left];
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 11: Intersection of Two Arrays ⭐⭐⭐⭐

```cpp
vector<int> intersect(vector<int>& nums1, vector<int>& nums2) {
    if (nums1.size() > nums2.size()) {
        return intersect(nums2, nums1);
    }

    sort(nums2.begin(), nums2.end());
    vector<int> result;

    for (int num : nums1) {
        int idx = lower_bound(nums2.begin(), nums2.end(), num) - nums2.begin();

        if (idx < nums2.size() && nums2[idx] == num) {
            result.push_back(num);
            nums2.erase(nums2.begin() + idx);
        }
    }

    return result;
}

// Time: O(m log n), Space: O(1)
```

---

#### Problem 12: Random Pick with Weight ⭐⭐⭐⭐⭐

```cpp
class Solution {
private:
    vector<int> prefixSum;
    int totalSum;

public:
    Solution(vector<int>& w) {
        prefixSum.resize(w.size());
        totalSum = 0;

        for (int i = 0; i < w.size(); i++) {
            totalSum += w[i];
            prefixSum[i] = totalSum;
        }
    }

    int pickIndex() {
        int rand = (int)(((double)random() / RAND_MAX) * totalSum) + 1;

        return lower_bound(prefixSum.begin(), prefixSum.end(), rand) - prefixSum.begin();
    }
};

// Time: O(n + log n), Space: O(n)
```

---

#### Problem 13: Two Sum II (sorted array) ⭐⭐⭐⭐⭐

```cpp
vector<int> twoSum(vector<int>& numbers, int target) {
    int left = 0, right = numbers.size() - 1;

    while (left < right) {
        int sum = numbers[left] + numbers[right];

        if (sum == target) {
            return {left + 1, right + 1};
        }
        else if (sum < target) {
            left++;
        }
        else {
            right--;
        }
    }

    return {};
}

// Time: O(n), Space: O(1)
```

---

### **Level 3: Advanced (Problems 14-20)**

#### Problem 14: Capacity To Ship Packages Within D Days ⭐⭐⭐⭐⭐

```cpp
int shipWithinDays(vector<int>& weights, int days) {
    int left = *max_element(weights.begin(), weights.end());
    int right = accumulate(weights.begin(), weights.end(), 0);

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (canShip(weights, mid, days)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }

    return left;
}

bool canShip(vector<int>& weights, int capacity, int days) {
    int daysNeeded = 1;
    int currentLoad = 0;

    for (int w : weights) {
        if (currentLoad + w <= capacity) {
            currentLoad += w;
        } else {
            daysNeeded++;
            currentLoad = w;
        }
    }

    return daysNeeded <= days;
}

// Time: O(n log(sum)), Space: O(1)
```

---

#### Problem 15: Find the Smallest Divisor Given a Threshold ⭐⭐⭐⭐⭐

```cpp
int smallestDivisor(vector<int>& nums, int threshold) {
    int left = 1, right = *max_element(nums.begin(), nums.end());

    while (left < right) {
        int mid = left + (right - left) / 2;

        long long sum = 0;
        for (int num : nums) {
            sum += (num + mid - 1) / mid;  // Ceiling division
        }

        if (sum <= threshold) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }

    return left;
}

// Time: O(n log m), Space: O(1)
```

---

#### Problem 16: Binary Search on 2D Matrix ⭐⭐⭐⭐⭐

```cpp
bool searchMatrix(vector<vector<int>>& matrix, int target) {
    if (matrix.empty()) return false;

    int m = matrix.size(), n = matrix[0].size();
    int left = 0, right = m * n - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;
        int row = mid / n;
        int col = mid % n;
        int midValue = matrix[row][col];

        if (midValue == target) return true;
        else if (midValue < target) left = mid + 1;
        else right = mid - 1;
    }

    return false;
}

// Time: O(log(m*n)), Space: O(1)
```

---

#### Problem 17: Find H-Index II (sorted array) ⭐⭐⭐⭐⭐

```cpp
int hIndex(vector<int>& citations) {
    int n = citations.size();
    int left = 0, right = n - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;
        int h = n - mid;  // h-index for this position

        if (citations[mid] == h) {
            return h;
        }
        else if (citations[mid] < h) {
            left = mid + 1;
        }
        else {
            right = mid - 1;
        }
    }

    return n - left;
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 18: Split Array Largest Sum ⭐⭐⭐⭐⭐

```cpp
int splitArray(vector<int>& nums, int m) {
    int left = *max_element(nums.begin(), nums.end());
    int right = accumulate(nums.begin(), nums.end(), 0);

    while (left < right) {
        int mid = left + (right - left) / 2;

        if (canSplit(nums, mid, m)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }

    return left;
}

bool canSplit(vector<int>& nums, int maxSum, int m) {
    int subarrays = 1;
    int currentSum = 0;

    for (int num : nums) {
        if (currentSum + num <= maxSum) {
            currentSum += num;
        } else {
            subarrays++;
            currentSum = num;
        }
    }

    return subarrays <= m;
}

// Time: O(n log(sum)), Space: O(1)
```

---

#### Problem 19: Koko Eating Bananas ⭐⭐⭐⭐⭐

```cpp
int minEatingSpeed(vector<int>& piles, int h) {
    int left = 1, right = *max_element(piles.begin(), piles.end());

    while (left < right) {
        int mid = left + (right - left) / 2;

        long long hours = 0;
        for (int pile : piles) {
            hours += (pile + mid - 1) / mid;
        }

        if (hours <= h) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }

    return left;
}

// Time: O(n log m), Space: O(1)
```

---

#### Problem 20: Online Median Finder ⭐⭐⭐⭐⭐

```cpp
class MedianFinder {
private:
    priority_queue<int> maxHeap;  // for smaller half
    priority_queue<int, vector<int>, greater<int>> minHeap;  // for larger half

public:
    void addNum(int num) {
        maxHeap.push(num);

        // Balance heaps
        if (maxHeap.top() > minHeap.top()) {
            minHeap.push(maxHeap.top());
            maxHeap.pop();
        }

        // Maintain size property
        if (minHeap.size() > maxHeap.size()) {
            maxHeap.push(minHeap.top());
            minHeap.pop();
        }
    }

    double findMedian() {
        if (maxHeap.size() > minHeap.size()) {
            return maxHeap.top();
        }
        return (maxHeap.top() + minHeap.top()) / 2.0;
    }
};

// Time: O(log n), Space: O(n)
```

---

1. **Binary Search:** Must know by heart
2. **Sorted Array:** Binary search only works on sorted data
3. **Variants:** Practice first/last occurrence
4. **Mid Calculation:** Use `left + (right - left) / 2` to avoid overflow
5. **Edge Cases:** Single element, not found, duplicates
6. **Rotated Array:** Common in interviews
7. **2D Search:** Know staircase algorithm

---

## Quick Decision Guide

```
Is array sorted?
│
├─ Yes → Use Binary Search O(log n)
│
└─ No → Use Linear Search O(n)
      or Sort first then Binary Search O(n log n + log n)
```

---

**Master searching for TCS NQT success!** 🚀
