# 👉👈 Two Pointer - Complete Guide

## Overview

**Two Pointer** is a technique using **two pointers** to iterate through data structure efficiently.

**Key Idea:** Move two pointers based on conditions to reduce time complexity from O(n²) to O(n).

---

## 📚 When to Use?

✅ **Use two pointers when:**

- Array is sorted
- Finding pairs with target sum
- Removing duplicates
- Reversing elements
- Merging sorted arrays
- Finding palindromes

---

## Types of Two Pointer

### 1. Opposite Direction ⭐⭐⭐⭐⭐

Pointers start at **opposite ends**, move toward center.

**Template:**

```cpp
int left = 0, right = n - 1;

while (left < right) {
    if (condition) {
        // Process and move both
        left++;
        right--;
    } else if (some_condition) {
        left++;
    } else {
        right--;
    }
}
```

**Use cases:** Pair sum, palindrome, reverse

---

### 2. Same Direction ⭐⭐⭐⭐⭐

Both pointers start at **same end**, move in same direction.

**Template:**

```cpp
int slow = 0, fast = 0;

while (fast < n) {
    if (condition) {
        // Process
        slow++;
    }
    fast++;
}
```

**Use cases:** Remove duplicates, partition array

---

### 3. Fast & Slow Pointer ⭐⭐⭐⭐⭐

One pointer moves **faster** than the other.

**Template:**

```cpp
int slow = 0, fast = 0;

while (fast != end) {
    fast = movefast(fast);
    slow = moveSlow(slow);

    if (fast == slow) {
        // Cycle detected
    }
}
```

**Use cases:** Cycle detection, middle of list

---

## Problems

### 1. Two Sum (Sorted Array) ⭐⭐⭐⭐⭐

**Problem:** Find two numbers that add up to target.

**Brute Force:** O(n²)

```cpp
for (int i = 0; i < n; i++) {
    for (int j = i+1; j < n; j++) {
        if (arr[i] + arr[j] == target) {
            return {i, j};
        }
    }
}
```

**Two Pointer:** O(n) ✅

```cpp
#include <iostream>
#include <vector>
using namespace std;

vector<int> twoSum(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;

    while (left < right) {
        int sum = arr[left] + arr[right];

        if (sum == target) {
            return {left, right};
        } else if (sum < target) {
            left++;  // Need larger sum
        } else {
            right--;  // Need smaller sum
        }
    }

    return {-1, -1};
}

int main() {
    vector<int> arr = {2, 7, 11, 15};
    int target = 9;

    vector<int> result = twoSum(arr, target);
    cout << "Indices: " << result[0] << ", " << result[1] << endl;
    // Output: 0, 1

    return 0;
}
```

**Dry Run (target=9, arr=[2,7,11,15]):**

```
left=0(2), right=3(15) → sum=17 > 9 → right--
left=0(2), right=2(11) → sum=13 > 9 → right--
left=0(2), right=1(7) → sum=9 = 9 ✅
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 2. Remove Duplicates from Sorted Array ⭐⭐⭐⭐⭐

**Problem:** Remove duplicates in-place, return new length.

```cpp
int removeDuplicates(vector<int>& arr) {
    if (arr.empty()) return 0;

    int slow = 0;  // Position for unique elements

    for (int fast = 1; fast < arr.size(); fast++) {
        if (arr[fast] != arr[slow]) {
            slow++;
            arr[slow] = arr[fast];
        }
    }

    return slow + 1;
}

int main() {
    vector<int> arr = {1, 1, 2, 2, 2, 3, 4, 4};

    int len = removeDuplicates(arr);

    cout << "New length: " << len << endl;
    cout << "Array: ";
    for (int i = 0; i < len; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;
    // Output: 1 2 3 4

    return 0;
}
```

**Dry Run:**

```
[1,1,2,2,2,3,4,4]
slow=0(1), fast=1(1) → same, skip
slow=0(1), fast=2(2) → different, slow++, arr[1]=2
slow=1(2), fast=3(2) → same, skip
slow=1(2), fast=4(2) → same, skip
slow=1(2), fast=5(3) → different, slow++, arr[2]=3
...
Result: [1,2,3,4,...]
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 3. Container With Most Water ⭐⭐⭐⭐⭐

**Problem:** Find two lines that form container with maximum water.

```python
def maxArea(height):
    left = 0
    right = len(height) - 1
    maxWater = 0

    while left < right:
        # Calculate area
        width = right - left
        h = min(height[left], height[right])
        area = width * h

        maxWater = max(maxWater, area)

        # Move pointer of shorter line
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1

    return maxWater

height = [1, 8, 6, 2, 5, 4, 8, 3, 7]
print("Max water:", maxArea(height))  # Output: 49
```

**Logic:** Move the pointer with smaller height (bottleneck).

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 4. Three Sum ⭐⭐⭐⭐⭐

**Problem:** Find all unique triplets that sum to zero.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

vector<vector<int>> threeSum(vector<int>& nums) {
    vector<vector<int>> result;
    sort(nums.begin(), nums.end());

    for (int i = 0; i < nums.size(); i++) {
        // Skip duplicates
        if (i > 0 && nums[i] == nums[i-1]) continue;

        // Two sum on remaining array
        int left = i + 1;
        int right = nums.size() - 1;
        int target = -nums[i];

        while (left < right) {
            int sum = nums[left] + nums[right];

            if (sum == target) {
                result.push_back({nums[i], nums[left], nums[right]});

                // Skip duplicates
                while (left < right && nums[left] == nums[left+1]) left++;
                while (left < right && nums[right] == nums[right-1]) right--;

                left++;
                right--;
            } else if (sum < target) {
                left++;
            } else {
                right--;
            }
        }
    }

    return result;
}

int main() {
    vector<int> nums = {-1, 0, 1, 2, -1, -4};

    vector<vector<int>> result = threeSum(nums);

    cout << "Triplets:" << endl;
    for (auto& triplet : result) {
        cout << "[" << triplet[0] << "," << triplet[1] << "," << triplet[2] << "]" << endl;
    }
    // Output: [-1,-1,2], [-1,0,1]

    return 0;
}
```

**Time Complexity:** O(n²)  
**Space Complexity:** O(1) excluding output

---

### 5. Valid Palindrome ⭐⭐⭐⭐⭐

```python
def isPalindrome(s):
    # Filter alphanumeric and convert to lowercase
    filtered = ''.join(c.lower() for c in s if c.isalnum())

    left = 0
    right = len(filtered) - 1

    while left < right:
        if filtered[left] != filtered[right]:
            return False
        left += 1
        right -= 1

    return True

s = "A man, a plan, a canal: Panama"
print(isPalindrome(s))  # True
```

---

### 6. Move Zeros to End ⭐⭐⭐⭐⭐

**Problem:** Move all zeros to end, maintain order of non-zeros.

```cpp
void moveZeros(vector<int>& arr) {
    int slow = 0;  // Position for non-zero

    for (int fast = 0; fast < arr.size(); fast++) {
        if (arr[fast] != 0) {
            swap(arr[slow], arr[fast]);
            slow++;
        }
    }
}

int main() {
    vector<int> arr = {0, 1, 0, 3, 12};

    moveZeros(arr);

    for (int x : arr) {
        cout << x << " ";
    }
    cout << endl;
    // Output: 1 3 12 0 0

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 7. Sort Colors (Dutch National Flag) ⭐⭐⭐⭐⭐

**Problem:** Sort array with 0s, 1s, and 2s.

```java
public class SortColors {
    static void sortColors(int[] nums) {
        int low = 0, mid = 0, high = nums.length - 1;

        while (mid <= high) {
            if (nums[mid] == 0) {
                // Swap with low
                int temp = nums[low];
                nums[low] = nums[mid];
                nums[mid] = temp;
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                mid++;
            } else {
                // Swap with high
                int temp = nums[high];
                nums[high] = nums[mid];
                nums[mid] = temp;
                high--;
            }
        }
    }

    public static void main(String[] args) {
        int[] nums = {2, 0, 2, 1, 1, 0};

        sortColors(nums);

        for (int x : nums) {
            System.out.print(x + " ");
        }
        // Output: 0 0 1 1 2 2
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## Fast & Slow Pointer Problems

### 1. Linked List Cycle Detection ⭐⭐⭐⭐⭐

```cpp
bool hasCycle(ListNode* head) {
    if (!head) return false;

    ListNode* slow = head;
    ListNode* fast = head;

    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast) {
            return true;  // Cycle detected
        }
    }

    return false;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 2. Middle of Linked List ⭐⭐⭐⭐⭐

```python
def findMiddle(head):
    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow  # Middle node
```

---

## TCS NQT Problems

### Problem 1: Pair with Given Difference ⭐⭐⭐⭐⭐

**Problem:** Find pair with difference K.

```cpp
bool findPairWithDiff(vector<int>& arr, int k) {
    sort(arr.begin(), arr.end());

    int i = 0, j = 1;

    while (j < arr.size()) {
        int diff = arr[j] - arr[i];

        if (diff == k) {
            return true;
        } else if (diff < k) {
            j++;
        } else {
            i++;
            if (i == j) j++;
        }
    }

    return false;
}
```

---

### Problem 2: Reverse Array ⭐⭐⭐⭐⭐

```python
def reverseArray(arr):
    left = 0
    right = len(arr) - 1

    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1

arr = [1, 2, 3, 4, 5]
reverseArray(arr)
print(arr)  # [5, 4, 3, 2, 1]
```

---

### Problem 3: Trapping Rain Water ⭐⭐⭐⭐⭐

```cpp
int trap(vector<int>& height) {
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

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## Advanced Two Pointer Concepts

### 1. Opposite Pointers + Sorted Invariant

Sort once, then move pointers based on comparison with target.

### 2. Fast-Slow Runner Pattern

Use speed difference for cycle detection and middle node discovery.

### 3. Partitioning In-Place

Maintain boundaries for valid zones (Dutch flag / quickselect partition).

### 4. Dedup-Aware Traversal

For 3Sum/4Sum classes, skip equal elements at each pointer transition.

---

## 20 Practice Problems with Solution Ideas

### **Level 1: Basic (1-5)**

1. **Two Sum II (Sorted Array)** — opposite pointers; O(n), O(1)
2. **Valid Palindrome** — alnum filter + inward pointers; O(n), O(1)
3. **Remove Duplicates from Sorted Array** — write index; O(n), O(1)
4. **Move Zeroes** — stable compaction with slow pointer; O(n), O(1)
5. **Reverse String** — swap from both ends; O(n), O(1)

### **Level 2: Intermediate (6-13)**

6. **Container With Most Water** — choose side with smaller height; O(n), O(1)
7. **3Sum** — fix one index + two-pointer inner scan; O(n²), O(1) extra
8. **3Sum Closest** — update best diff while scanning; O(n²), O(1)
9. **Sort Colors** — low/mid/high partition; O(n), O(1)
10. **Squares of a Sorted Array** — fill from back by abs compare; O(n), O(n)
11. **Boats to Save People** — pair lightest/heaviest greedily; O(n log n), O(1)
12. **Partition Labels (variant scan)** — window with furthest last index; O(n), O(1)
13. **Backspace String Compare** — reverse pointers + skip counters; O(n), O(1)

### **Level 3: Advanced (14-20)**

14. **Trapping Rain Water** — two boundary maxima pointers; O(n), O(1)
15. **4Sum** — nested fix + two pointers with dedup; O(n³), O(1)
16. **Find the Duplicate Number** — Floyd cycle on value graph; O(n), O(1)
17. **Linked List Cycle II** — meeting point then reset one pointer; O(n), O(1)
18. **Shortest Unsorted Continuous Subarray** — dual directional pointer bounds; O(n), O(1)
19. **Smallest Difference Pair from Two Arrays** — sorted dual-pointer walk; O(n log n + m log m), O(1)
20. **Minimum Window Subsequence (two scan passes)** — forward match + backward tighten; O(nm), O(1)

---

## Pattern Identification

| Problem Type      | Pointer Type   | Movement         |
| ----------------- | -------------- | ---------------- |
| Pair sum          | Opposite       | Toward center    |
| Remove duplicates | Same direction | Fast ahead       |
| Palindrome        | Opposite       | Toward center    |
| Cycle detection   | Fast & Slow    | Different speeds |
| Partition         | Same direction | Conditional move |

---

## 💡 TCS NQT Tips

1. Opposite pointer usually needs sorted input.
2. Write pointer marks next valid slot in in-place edits.
3. Dedup rules are essential in 3Sum/4Sum.
4. Fast/slow is the default for linked-list cycle tasks.
5. Always handle tiny arrays (`n < 2`) first.

---

## Complexity Comparison

| Approach        | Time Complexity     | Space Complexity |
| --------------- | ------------------- | ---------------- |
| Brute Force     | O(n²)               | O(1)             |
| Two Pointer     | O(n)                | O(1)             |
| **Improvement** | **n times faster!** | Same             |

---

**Master two pointers for efficient array problems!** 👉👈
