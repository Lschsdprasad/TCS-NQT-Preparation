# 🪟 Sliding Window - Complete Guide

## Overview

**Sliding Window** is a technique to solve array/string problems by maintaining a **window** that slides through the data.

**Key Idea:** Instead of recalculating for each position, **adjust previous calculation**.

---

## 📚 When to Use?

✅ **Use sliding window when:**

- Contiguous subarray/substring problems
- Finding maximum/minimum in subarrays
- Finding longest/shortest sequence with conditions
- Keywords: "subarray", "substring", "consecutive"

---

## Types of Sliding Window

### 1. Fixed Size Window ⭐⭐⭐⭐⭐

Window size is constant.

**Template:**

```cpp
int result = 0;
for (int i = 0; i < k; i++) {
    // Add first k elements
}

for (int i = k; i < n; i++) {
    // Remove element going out
    // Add new element coming in
    // Update result
}
```

---

### 2. Variable Size Window ⭐⭐⭐⭐⭐

Window size changes based on condition.

**Template:**

```cpp
int left = 0, right = 0;
while (right < n) {
    // Expand window
    add(arr[right]);

    // Shrink window if invalid
    while (invalid condition) {
        remove(arr[left]);
        left++;
    }

    // Update result
    result = max(result, right - left + 1);
    right++;
}
```

---

## Problems

### 1. Maximum Sum of Subarray (Fixed Size K) ⭐⭐⭐⭐⭐

**Problem:** Find maximum sum of k consecutive elements.

**Brute Force:** O(n×k)

```cpp
int maxSum = INT_MIN;
for (int i = 0; i <= n-k; i++) {
    int sum = 0;
    for (int j = i; j < i+k; j++) {
        sum += arr[j];
    }
    maxSum = max(maxSum, sum);
}
```

**Sliding Window:** O(n) ✅

```cpp
int maxSumSubarray(vector<int>& arr, int k) {
    int n = arr.size();

    // Calculate sum of first window
    int windowSum = 0;
    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }

    int maxSum = windowSum;

    // Slide the window
    for (int i = k; i < n; i++) {
        windowSum += arr[i] - arr[i-k];  // Add new, remove old
        maxSum = max(maxSum, windowSum);
    }

    return maxSum;
}

int main() {
    vector<int> arr = {1, 4, 2, 10, 23, 3, 1, 0, 20};
    int k = 4;

    cout << "Max sum: " << maxSumSubarray(arr, k) << endl;
    // Output: 39 (10+23+3+1)

    return 0;
}
```

**Dry Run (k=3, arr=[1,4,2,10]):**

```
Window: [1,4,2] → sum=7, max=7
Window: [4,2,10] → sum=7-1+10=16, max=16
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 2. Longest Substring Without Repeating Characters ⭐⭐⭐⭐⭐

**Problem:** Find length of longest substring with unique characters.

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int longestUniqueSubstring(string s) {
    unordered_set<char> window;
    int left = 0, maxLen = 0;

    for (int right = 0; right < s.length(); right++) {
        // Shrink window if duplicate found
        while (window.count(s[right])) {
            window.erase(s[left]);
            left++;
        }

        // Add current character
        window.insert(s[right]);

        // Update max length
        maxLen = max(maxLen, right - left + 1);
    }

    return maxLen;
}

int main() {
    string s = "abcabcbb";
    cout << "Longest unique substring: " << longestUniqueSubstring(s) << endl;
    // Output: 3 ("abc")

    return 0;
}
```

**Dry Run (s="abcabcbb"):**

```
a → window={a}, len=1
ab → window={a,b}, len=2
abc → window={a,b,c}, len=3
abca → duplicate 'a', remove 'a', window={b,c,a}, len=3
abcab → duplicate 'b', remove 'b', window={c,a,b}, len=3
...
```

**Time Complexity:** O(n)  
**Space Complexity:** O(min(n, alphabet size))

---

### 3. Minimum Window Substring ⭐⭐⭐⭐⭐

**Problem:** Find smallest substring containing all characters of pattern.

```python
from collections import Counter

def minWindowSubstring(s, t):
    if not s or not t:
        return ""

    target = Counter(t)
    required = len(target)
    formed = 0

    window = {}
    left = 0
    minLen = float('inf')
    minLeft = 0

    for right in range(len(s)):
        char = s[right]
        window[char] = window.get(char, 0) + 1

        # Check if this character satisfies requirement
        if char in target and window[char] == target[char]:
            formed += 1

        # Shrink window
        while formed == required and left <= right:
            # Update minimum window
            if right - left + 1 < minLen:
                minLen = right - left + 1
                minLeft = left

            # Remove left character
            leftChar = s[left]
            window[leftChar] -= 1
            if leftChar in target and window[leftChar] < target[leftChar]:
                formed -= 1

            left += 1

    return "" if minLen == float('inf') else s[minLeft:minLeft + minLen]

s = "ADOBECODEBANC"
t = "ABC"
print("Minimum window:", minWindowSubstring(s, t))
# Output: "BANC"
```

**Time Complexity:** O(|s| + |t|)  
**Space Complexity:** O(|s| + |t|)

---

### 4. Longest Subarray with Sum K ⭐⭐⭐⭐⭐

**Problem:** Find longest subarray with sum exactly K.

```cpp
int longestSubarrayWithSumK(vector<int>& arr, int k) {
    int n = arr.size();
    int left = 0, sum = 0, maxLen = 0;

    for (int right = 0; right < n; right++) {
        sum += arr[right];

        // Shrink window if sum exceeds k
        while (sum > k && left <= right) {
            sum -= arr[left];
            left++;
        }

        // Update max length if sum equals k
        if (sum == k) {
            maxLen = max(maxLen, right - left + 1);
        }
    }

    return maxLen;
}
```

**Note:** This works for **positive numbers only**.

---

### 5. Maximum of All Subarrays of Size K ⭐⭐⭐⭐⭐

**Problem:** Find maximum element in all subarrays of size K.

**Using Deque (Double-ended Queue):**

```cpp
#include <iostream>
#include <deque>
#include <vector>
using namespace std;

vector<int> maxSlidingWindow(vector<int>& arr, int k) {
    deque<int> dq;  // Stores indices
    vector<int> result;

    for (int i = 0; i < arr.size(); i++) {
        // Remove out of window elements
        if (!dq.empty() && dq.front() == i - k) {
            dq.pop_front();
        }

        // Remove smaller elements (not useful)
        while (!dq.empty() && arr[dq.back()] < arr[i]) {
            dq.pop_back();
        }

        // Add current element
        dq.push_back(i);

        // Add to result if window is complete
        if (i >= k - 1) {
            result.push_back(arr[dq.front()]);
        }
    }

    return result;
}

int main() {
    vector<int> arr = {1, 3, -1, -3, 5, 3, 6, 7};
    int k = 3;

    vector<int> result = maxSlidingWindow(arr, k);

    cout << "Maximum in each window: ";
    for (int x : result) {
        cout << x << " ";
    }
    cout << endl;
    // Output: 3 3 5 5 6 7

    return 0;
}
```

**Dry Run (k=3, arr=[1,3,-1,-3,5]):**

```
[1,3,-1] → deque=[1(3)], max=3
[3,-1,-3] → deque=[1(3)], max=3
[-1,-3,5] → deque=[4(5)], max=5
```

**Time Complexity:** O(n)  
**Space Complexity:** O(k)

---

### 6. Count Subarrays with Product < K ⭐⭐⭐⭐

```python
def numSubarrayProductLessThanK(nums, k):
    if k <= 1:
        return 0

    product = 1
    left = 0
    count = 0

    for right in range(len(nums)):
        product *= nums[right]

        # Shrink window
        while product >= k:
            product //= nums[left]
            left += 1

        # All subarrays ending at right
        count += right - left + 1

    return count

nums = [10, 5, 2, 6]
k = 100
print(numSubarrayProductLessThanK(nums, k))  # Output: 8
```

---

## TCS NQT Problems

### Problem 1: First Negative in Every Window ⭐⭐⭐⭐⭐

```cpp
vector<int> firstNegativeInWindow(vector<int>& arr, int k) {
    deque<int> dq;
    vector<int> result;

    for (int i = 0; i < arr.size(); i++) {
        // Add negative numbers
        if (arr[i] < 0) {
            dq.push_back(i);
        }

        // Remove out of window
        if (!dq.empty() && dq.front() <= i - k) {
            dq.pop_front();
        }

        // Add to result
        if (i >= k - 1) {
            if (!dq.empty()) {
                result.push_back(arr[dq.front()]);
            } else {
                result.push_back(0);
            }
        }
    }

    return result;
}
```

---

### Problem 2: Anagrams in String ⭐⭐⭐⭐

**Problem:** Find all starting indices of anagrams of pattern in text.

```java
import java.util.*;

public class FindAnagrams {
    static List<Integer> findAnagrams(String s, String p) {
        List<Integer> result = new ArrayList<>();

        if (s.length() < p.length()) return result;

        int[] pCount = new int[26];
        int[] sCount = new int[26];

        // Count pattern
        for (char c : p.toCharArray()) {
            pCount[c - 'a']++;
        }

        // First window
        for (int i = 0; i < p.length(); i++) {
            sCount[s.charAt(i) - 'a']++;
        }

        if (Arrays.equals(pCount, sCount)) {
            result.add(0);
        }

        // Slide window
        for (int i = p.length(); i < s.length(); i++) {
            sCount[s.charAt(i) - 'a']++;
            sCount[s.charAt(i - p.length()) - 'a']--;

            if (Arrays.equals(pCount, sCount)) {
                result.add(i - p.length() + 1);
            }
        }

        return result;
    }

    public static void main(String[] args) {
        String s = "cbaebabacd";
        String p = "abc";

        System.out.println(findAnagrams(s, p));  // [0, 6]
    }
}
```

---

## Complexity Comparison

| Approach        | Time Complexity     | Space Complexity |
| --------------- | ------------------- | ---------------- |
| Brute Force     | O(n×k) or O(n²)     | O(1)             |
| Sliding Window  | O(n)                | O(1) or O(k)     |
| **Improvement** | **k times faster!** | Minimal          |

---

## Advanced Sliding Window Concepts

### 1. Monotonic Deque Window

Use deque indices in decreasing/increasing order for max/min per window in O(n).

### 2. At-Most K Transformation

Convert exact constraints into:

```
exactly(K) = atMost(K) - atMost(K-1)
```

### 3. Multi-Constraint Windows

Track multiple counters (frequency + budget + distinct count) and shrink until all constraints are valid.

### 4. Weighted Window

Use rolling updates for cost-based windows: maintain running weighted sum instead of recomputing each window.

---

## 20 Practice Problems with Solution Ideas

### **Level 1: Basic (1-5)**

1. **Maximum Sum Subarray of Size K**
   - Solution: Fixed window, add right and remove left.
   - Complexity: O(n), O(1)
2. **First Negative Integer in Every Window**
   - Solution: Queue/deque of negative indices.
   - Complexity: O(n), O(k)
3. **Count Occurrences of Anagrams**
   - Solution: Frequency arrays for pattern/window, compare while sliding.
   - Complexity: O(n), O(1)
4. **Average of Subarrays of Size K**
   - Solution: Running sum over fixed window.
   - Complexity: O(n), O(1)
5. **Maximum Number of Vowels in Substring of Length K**
   - Solution: Fixed window count of vowels.
   - Complexity: O(n), O(1)

### **Level 2: Intermediate (6-13)**

6. **Longest Substring Without Repeating Characters**
   - Solution: Variable window + last seen index map.
   - Complexity: O(n), O(min(n, charset))
7. **Longest Repeating Character Replacement**
   - Solution: Keep max frequency in window, shrink when replacements exceed k.
   - Complexity: O(n), O(1)
8. **Minimum Size Subarray Sum**
   - Solution: Expand to meet target, shrink to minimize length.
   - Complexity: O(n), O(1)
9. **Fruits Into Baskets**
   - Solution: Longest window with at most 2 distinct values.
   - Complexity: O(n), O(1)
10. **Longest Subarray of 1s After Deleting One Element**
    - Solution: At most one zero in window.
    - Complexity: O(n), O(1)
11. **Permutation in String**
    - Solution: Fixed-length frequency compare of s1 size.
    - Complexity: O(n), O(1)
12. **Minimum Window Substring**
    - Solution: Required/formed counts + greedy shrinking.
    - Complexity: O(n), O(charset)
13. **Max Consecutive Ones III**
    - Solution: Window with at most k zeros.
    - Complexity: O(n), O(1)

### **Level 3: Advanced (14-20)**

14. **Substring with Concatenation of All Words**
    - Solution: Multiple offset windows, hashmap counts per chunk.
    - Complexity: O(n \* wordLen), O(m)
15. **Sliding Window Maximum**
    - Solution: Monotonic deque of indices.
    - Complexity: O(n), O(k)
16. **Count Number of Nice Subarrays**
    - Solution: exactly(k odd) = atMost(k) - atMost(k-1).
    - Complexity: O(n), O(1)
17. **Subarrays with K Distinct Integers**
    - Solution: exactly(k) via two atMost calls.
    - Complexity: O(n), O(k)
18. **Shortest Subarray with Sum at Least K**
    - Solution: Prefix sums + monotonic deque.
    - Complexity: O(n), O(n)
19. **Minimum Swaps to Group All 1s Together II**
    - Solution: Circular window on duplicated array or mod index.
    - Complexity: O(n), O(1)
20. **Number of Substrings Containing All Three Characters**
    - Solution: Expand right, shrink until valid, add contributions.
    - Complexity: O(n), O(1)

---

## 💡 TCS NQT Tips

1. Convert many problems to **at most K** form.
2. For min/max in window, prefer **monotonic deque**.
3. For counts of substrings, use contribution math while shrinking.
4. Track invariants carefully: validity condition drives left pointer.
5. Validate edge cases: empty input, k=0, duplicates, all same values.

---

## Common Patterns

### Pattern 1: Fixed Window Size

```
Initialize window → slide by remove left/add right → update answer
```

### Pattern 2: Variable Window (Maximize)

```
Expand right → shrink while invalid → update max length
```

### Pattern 3: Variable Window (Minimize)

```
Expand right until valid → shrink to minimal valid → update answer
```

---

**Master sliding window for O(n) solutions!** 🪟
