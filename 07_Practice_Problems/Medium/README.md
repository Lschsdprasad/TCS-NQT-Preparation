# 🔥 TCS NQT Practice Problems - Medium Level

## Overview

This section contains **medium-level problems** that test your understanding of algorithms and data structures. These are commonly asked in TCS NQT.

---

## 📝 Problem Categories

1. **Arrays Advanced** (8 problems)
2. **Strings Advanced** (6 problems)
3. **Searching & Sorting** (5 problems)
4. **Recursion** (4 problems)
5. **Dynamic Programming Basics** (3 problems)

**Total: 26 Medium Problems**

---

## Arrays Advanced

### Problem 1: Maximum Subarray Sum (Kadane's Algorithm) ⭐⭐⭐⭐⭐

**Problem Statement:** Find the contiguous subarray with maximum sum.

**Input:** `[-2, 1, -3, 4, -1, 2, 1, -5, 4]`  
**Output:** `6` (subarray [4, -1, 2, 1])

**Solution (C++):**

```cpp
#include <iostream>
#include <climits>
using namespace std;

int maxSubarraySum(int arr[], int n) {
    int maxSoFar = INT_MIN;
    int maxEndingHere = 0;

    for (int i = 0; i < n; i++) {
        maxEndingHere += arr[i];

        if (maxSoFar < maxEndingHere) {
            maxSoFar = maxEndingHere;
        }

        if (maxEndingHere < 0) {
            maxEndingHere = 0;
        }
    }

    return maxSoFar;
}

int main() {
    int arr[] = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    int n = sizeof(arr) / sizeof(arr[0]);

    cout << "Maximum Sum: " << maxSubarraySum(arr, n) << endl;

    return 0;
}
```

**Dry Run:**

```
Array: [-2, 1, -3, 4, -1, 2, 1, -5, 4]

i=0: maxEndingHere = -2, maxSoFar = -2, reset to 0
i=1: maxEndingHere = 1, maxSoFar = 1
i=2: maxEndingHere = -2, maxSoFar = 1, reset to 0
i=3: maxEndingHere = 4, maxSoFar = 4
i=4: maxEndingHere = 3, maxSoFar = 4
i=5: maxEndingHere = 5, maxSoFar = 5
i=6: maxEndingHere = 6, maxSoFar = 6
i=7: maxEndingHere = 1, maxSoFar = 6
i=8: maxEndingHere = 5, maxSoFar = 6

Result: 6
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**TCS NQT Variant:** Print the subarray as well.

---

### Problem 2: Stock Buy and Sell (Single Transaction) ⭐⭐⭐⭐⭐

**Problem Statement:** Find maximum profit with one buy-sell transaction.

**Input:** `[7, 1, 5, 3, 6, 4]`  
**Output:** `5` (Buy at 1, sell at 6)

**Solution (Python):**

```python
def maxProfit(prices):
    if len(prices) < 2:
        return 0

    min_price = prices[0]
    max_profit = 0

    for price in prices:
        # Update minimum price seen so far
        min_price = min(min_price, price)

        # Calculate profit if selling at current price
        profit = price - min_price

        # Update maximum profit
        max_profit = max(max_profit, profit)

    return max_profit

prices = [7, 1, 5, 3, 6, 4]
print(f"Max Profit: {maxProfit(prices)}")
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Logic:** Track minimum price seen so far, calculate profit at each point.

---

### Problem 3: Rotate Array by K Positions ⭐⭐⭐⭐

**Problem Statement:** Rotate array to right by k positions.

**Input:** `[1, 2, 3, 4, 5, 6, 7], k = 3`  
**Output:** `[5, 6, 7, 1, 2, 3, 4]`

**Solution (C++):**

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

void rotateArray(int arr[], int n, int k) {
    k = k % n;  // Handle k > n

    // Reverse entire array
    reverse(arr, arr + n);

    // Reverse first k elements
    reverse(arr, arr + k);

    // Reverse remaining n-k elements
    reverse(arr + k, arr + n);
}

int main() {
    int arr[] = {1, 2, 3, 4, 5, 6, 7};
    int n = sizeof(arr) / sizeof(arr[0]);
    int k = 3;

    rotateArray(arr, n, k);

    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";

    return 0;
}
```

**Approach:**

1. Reverse entire array: `[7, 6, 5, 4, 3, 2, 1]`
2. Reverse first k: `[5, 6, 7, 4, 3, 2, 1]`
3. Reverse rest: `[5, 6, 7, 1, 2, 3, 4]`

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 4: Find Duplicate Number ⭐⭐⭐⭐

**Problem Statement:** Array contains n+1 integers where each is between 1 and n. Find the duplicate.

**Input:** `[1, 3, 4, 2, 2]`  
**Output:** `2`

**Solution (Java):**

```java
public class FindDuplicate {
    // Floyd's Cycle Detection (Tortoise and Hare)
    static int findDuplicate(int[] nums) {
        int slow = nums[0];
        int fast = nums[0];

        // Find intersection point
        do {
            slow = nums[slow];
            fast = nums[nums[fast]];
        } while (slow != fast);

        // Find entrance to cycle (duplicate)
        slow = nums[0];
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }

        return slow;
    }

    public static void main(String[] args) {
        int[] nums = {1, 3, 4, 2, 2};
        System.out.println("Duplicate: " + findDuplicate(nums));
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Alternative Approach:** Use sorting O(n log n) or hash set O(n) space.

---

### Problem 5: Merge Two Sorted Arrays ⭐⭐⭐⭐⭐

**Problem Statement:** Merge two sorted arrays into one sorted array.

**Input:** `arr1 = [1, 3, 5, 7]`, `arr2 = [2, 4, 6, 8]`  
**Output:** `[1, 2, 3, 4, 5, 6, 7, 8]`

**Solution (C++):**

```cpp
#include <iostream>
#include <vector>
using namespace std;

vector<int> mergeSortedArrays(int arr1[], int n1, int arr2[], int n2) {
    vector<int> result;
    int i = 0, j = 0;

    while (i < n1 && j < n2) {
        if (arr1[i] <= arr2[j]) {
            result.push_back(arr1[i]);
            i++;
        } else {
            result.push_back(arr2[j]);
            j++;
        }
    }

    // Add remaining elements
    while (i < n1) {
        result.push_back(arr1[i]);
        i++;
    }

    while (j < n2) {
        result.push_back(arr2[j]);
        j++;
    }

    return result;
}

int main() {
    int arr1[] = {1, 3, 5, 7};
    int arr2[] = {2, 4, 6, 8};
    int n1 = 4, n2 = 4;

    vector<int> result = mergeSortedArrays(arr1, n1, arr2, n2);

    for (int num : result)
        cout << num << " ";

    return 0;
}
```

**Time Complexity:** O(n1 + n2)  
**Space Complexity:** O(n1 + n2)

---

### Problem 6: Leaders in Array ⭐⭐⭐⭐

**Problem Statement:** Element is a leader if all elements to its right are smaller.

**Input:** `[16, 17, 4, 3, 5, 2]`  
**Output:** `[17, 5, 2]`

**Solution (Python):**

```python
def findLeaders(arr):
    n = len(arr)
    leaders = []
    max_from_right = arr[-1]

    leaders.append(max_from_right)

    # Traverse from right to left
    for i in range(n - 2, -1, -1):
        if arr[i] > max_from_right:
            leaders.append(arr[i])
            max_from_right = arr[i]

    # Reverse to get correct order
    leaders.reverse()

    return leaders

arr = [16, 17, 4, 3, 5, 2]
print("Leaders:", findLeaders(arr))
```

**Time Complexity:** O(n)  
**Space Complexity:** O(k) where k = number of leaders

---

### Problem 7: Subarray with Given Sum ⭐⭐⭐⭐

**Problem Statement:** Find if subarray exists with given sum (positive numbers).

**Input:** `arr = [1, 4, 20, 3, 10, 5], sum = 33`  
**Output:** `Yes` (subarray [20, 3, 10])

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

bool subarraySum(int arr[], int n, int target) {
    int currentSum = arr[0];
    int start = 0;

    for (int i = 1; i <= n; i++) {
        // Remove elements from start while currentSum > target
        while (currentSum > target && start < i - 1) {
            currentSum -= arr[start];
            start++;
        }

        if (currentSum == target) {
            cout << "Subarray found from index " << start << " to " << i - 1 << endl;
            return true;
        }

        if (i < n) {
            currentSum += arr[i];
        }
    }

    return false;
}

int main() {
    int arr[] = {1, 4, 20, 3, 10, 5};
    int n = sizeof(arr) / sizeof(arr[0]);
    int sum = 33;

    if (!subarraySum(arr, n, sum)) {
        cout << "No subarray found" << endl;
    }

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Technique:** Sliding Window

---

### Problem 8: Equilibrium Index ⭐⭐⭐⭐

**Problem Statement:** Find index where sum of left elements equals sum of right elements.

**Input:** `[-7, 1, 5, 2, -4, 3, 0]`  
**Output:** `3` (index 3: leftSum = -1, rightSum = -1)

**Solution (Java):**

```java
public class EquilibriumIndex {
    static int findEquilibrium(int[] arr) {
        int n = arr.length;
        int totalSum = 0;

        // Calculate total sum
        for (int num : arr) {
            totalSum += num;
        }

        int leftSum = 0;

        for (int i = 0; i < n; i++) {
            // Right sum = totalSum - leftSum - current element
            int rightSum = totalSum - leftSum - arr[i];

            if (leftSum == rightSum) {
                return i;
            }

            leftSum += arr[i];
        }

        return -1;  // No equilibrium index
    }

    public static void main(String[] args) {
        int[] arr = {-7, 1, 5, 2, -4, 3, 0};
        int index = findEquilibrium(arr);

        if (index != -1) {
            System.out.println("Equilibrium Index: " + index);
        } else {
            System.out.println("No equilibrium index");
        }
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## Strings Advanced

### Problem 9: Check Anagrams ⭐⭐⭐⭐⭐

**Problem Statement:** Check if two strings are anagrams.

**Input:** `"listen"`, `"silent"`  
**Output:** `Yes`

**Solution (C++):**

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

bool areAnagrams(string str1, string str2) {
    // Different lengths cannot be anagrams
    if (str1.length() != str2.length()) {
        return false;
    }

    // Sort both strings
    sort(str1.begin(), str1.end());
    sort(str2.begin(), str2.end());

    // Compare sorted strings
    return str1 == str2;
}

// Alternative: Using frequency count
bool areAnagramsCount(string str1, string str2) {
    if (str1.length() != str2.length()) {
        return false;
    }

    int count[256] = {0};

    for (int i = 0; i < str1.length(); i++) {
        count[str1[i]]++;
        count[str2[i]]--;
    }

    for (int i = 0; i < 256; i++) {
        if (count[i] != 0) {
            return false;
        }
    }

    return true;
}

int main() {
    string str1 = "listen";
    string str2 = "silent";

    cout << (areAnagrams(str1, str2) ? "Yes" : "No") << endl;

    return 0;
}
```

**Time Complexity:** O(n log n) with sort, O(n) with count  
**Space Complexity:** O(1)

---

### Problem 10: Longest Substring Without Repeating Characters ⭐⭐⭐⭐

**Problem Statement:** Find length of longest substring without repeating characters.

**Input:** `"abcabcbb"`  
**Output:** `3` ("abc")

**Solution (Python):**

```python
def longestUniqueSubstring(s):
    char_set = set()
    left = 0
    max_length = 0

    for right in range(len(s)):
        # Remove characters from left until no duplicate
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1

        char_set.add(s[right])
        max_length = max(max_length, right - left + 1)

    return max_length

s = "abcabcbb"
print(f"Length: {longestUniqueSubstring(s)}")
```

**Time Complexity:** O(n)  
**Space Complexity:** O(min(n, m)) where m = charset size

**Technique:** Sliding Window with Hash Set

---

### Problem 11: First Non-Repeating Character ⭐⭐⭐⭐

**Problem Statement:** Find first character that appears only once.

**Input:** `"leetcode"`  
**Output:** `'l'`

**Solution (Java):**

```java
import java.util.HashMap;

public class FirstNonRepeating {
    static char firstNonRepeating(String str) {
        HashMap<Character, Integer> freq = new HashMap<>();

        // Count frequencies
        for (char c : str.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }

        // Find first with frequency 1
        for (char c : str.toCharArray()) {
            if (freq.get(c) == 1) {
                return c;
            }
        }

        return '_';  // No non-repeating character
    }

    public static void main(String[] args) {
        String str = "leetcode";
        System.out.println("First non-repeating: " + firstNonRepeating(str));
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(k) where k = unique characters

---

### Problem 12: Remove Duplicates from String ⭐⭐⭐

**Problem Statement:** Remove all duplicate characters from string.

**Input:** `"programming"`  
**Output:** `"progamin"` (or any order of unique chars)

**Solution (C++):**

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

string removeDuplicates(string str) {
    unordered_set<char> seen;
    string result = "";

    for (char c : str) {
        if (seen.find(c) == seen.end()) {
            result += c;
            seen.insert(c);
        }
    }

    return result;
}

int main() {
    string str = "programming";
    cout << removeDuplicates(str) << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(k)

---

## Searching & Sorting

### Problem 13: Binary Search ⭐⭐⭐⭐⭐

**Problem Statement:** Search for element in sorted array.

**Input:** `arr = [2, 3, 4, 10, 40], target = 10`  
**Output:** `3` (index)

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

int binarySearch(int arr[], int n, int target) {
    int left = 0, right = n - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;

        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return -1;  // Not found
}

int main() {
    int arr[] = {2, 3, 4, 10, 40};
    int n = sizeof(arr) / sizeof(arr[0]);
    int target = 10;

    int result = binarySearch(arr, n, target);

    if (result != -1)
        cout << "Found at index: " << result << endl;
    else
        cout << "Not found" << endl;

    return 0;
}
```

**Time Complexity:** O(log n)  
**Space Complexity:** O(1)

---

### Problem 14: Find Peak Element ⭐⭐⭐⭐

**Problem Statement:** Element is peak if greater than neighbors.

**Input:** `[1, 3, 20, 4, 1, 0]`  
**Output:** `20` (index 2)

**Solution (Python):**

```python
def findPeak(arr):
    n = len(arr)

    # Single element
    if n == 1:
        return 0

    # Check first element
    if arr[0] >= arr[1]:
        return 0

    # Check last element
    if arr[n-1] >= arr[n-2]:
        return n - 1

    # Check middle elements
    for i in range(1, n - 1):
        if arr[i] >= arr[i-1] and arr[i] >= arr[i+1]:
            return i

    return -1

arr = [1, 3, 20, 4, 1, 0]
peak_index = findPeak(arr)
print(f"Peak element at index {peak_index}: {arr[peak_index]}")
```

**Time Complexity:** O(n), can be optimized to O(log n) with binary search  
**Space Complexity:** O(1)

---

## Recursion Problems

### Problem 15: Power Function ⭐⭐⭐⭐

**Problem Statement:** Calculate x^n.

**Input:** `x = 2, n = 10`  
**Output:** `1024`

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

// Efficient: O(log n)
long long power(long long x, int n) {
    if (n == 0) return 1;

    long long half = power(x, n / 2);

    if (n % 2 == 0) {
        return half * half;
    } else {
        return x * half * half;
    }
}

int main() {
    cout << power(2, 10) << endl;  // 1024
    cout << power(3, 5) << endl;   // 243

    return 0;
}
```

**Time Complexity:** O(log n)  
**Space Complexity:** O(log n) recursive stack

---

## 🎯 Practice Strategy

### Daily Routine:

- **Morning:** 2 array problems
- **Afternoon:** 1 string + 1 sorting problem
- **Evening:** 1 recursion problem

### Weekly Goal:

- Week 1-2: Arrays Advanced (Problems 1-8)
- Week 3: Strings Advanced (Problems 9-12)
- Week 4: Searching, Sorting, Recursion (Problems 13-15)

---

## 💡 TCS NQT Success Tips

1. **Pattern Recognition:** Identify problem type quickly
2. **Optimal Solutions:** Always think O(n) or O(n log n)
3. **Edge Cases:** Empty arrays, single elements, all same
4. **Code Cleanliness:** Proper naming, comments
5. **Test Thoroughly:** Multiple test cases before submission

---

**Keep practicing - consistency is key!** 🚀
