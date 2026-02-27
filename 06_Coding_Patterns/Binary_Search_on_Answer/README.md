# 🔍 Binary Search on Answer - Complete Guide

## Overview

**Binary Search on Answer** is a technique where we **binary search on the answer space** instead of the array.

**Key Idea:** If answer lies in range [low, high], use binary search on possible answers.

---

## 📚 When to Use?

✅ **Use binary search on answer when:**

- Problem asks for maximum/minimum value
- Answer space is monotonic (sorted)
- Can verify if answer is valid in O(n) or O(n log n)
- Keywords: "minimum of maximum", "maximum of minimum"

---

## Template

```cpp
bool isPossible(int mid, /* parameters */) {
    // Check if 'mid' is a valid answer
    // Return true if valid, false otherwise
}

int binarySearchOnAnswer(int low, int high, /* parameters */) {
    int result = -1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (isPossible(mid, /* parameters */)) {
            result = mid;  // Valid answer

            // Search for better answer
            // For minimum: high = mid - 1
            // For maximum: low = mid + 1
        } else {
            // Adjust search space
        }
    }

    return result;
}
```

---

## Problems

### 1. Square Root (Integer) ⭐⭐⭐⭐⭐

**Problem:** Find floor of square root.

```cpp
#include <iostream>
using namespace std;

int sqrtFloor(int x) {
    if (x == 0 || x == 1) return x;

    int low = 1, high = x;
    int result = 0;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        // Check if mid*mid <= x
        if (mid <= x / mid) {  // Avoid overflow
            result = mid;
            low = mid + 1;  // Search for larger
        } else {
            high = mid - 1;
        }
    }

    return result;
}

int main() {
    int x = 17;
    cout << "sqrt(" << x << ") = " << sqrtFloor(x) << endl;
    // Output: 4

    return 0;
}
```

**Time Complexity:** O(log n)  
**Space Complexity:** O(1)

---

### 2. Allocate Minimum Pages ⭐⭐⭐⭐⭐

**Problem:** Allocate books to students such that maximum pages allocated is minimized.

**Constraints:**

- Each student gets at least one book
- Books are contiguous

```cpp
bool isPossible(vector<int>& books, int students, int maxPages) {
    int studentCount = 1;
    int currentPages = 0;

    for (int pages : books) {
        if (pages > maxPages) return false;

        if (currentPages + pages > maxPages) {
            studentCount++;
            currentPages = pages;

            if (studentCount > students) {
                return false;
            }
        } else {
            currentPages += pages;
        }
    }

    return true;
}

int allocateBooks(vector<int>& books, int students) {
    if (books.size() < students) return -1;

    int low = *max_element(books.begin(), books.end());
    int high = accumulate(books.begin(), books.end(), 0);
    int result = -1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (isPossible(books, students, mid)) {
            result = mid;
            high = mid - 1;  // Try to minimize
        } else {
            low = mid + 1;
        }
    }

    return result;
}

int main() {
    vector<int> books = {12, 34, 67, 90};
    int students = 2;

    cout << "Minimum of maximum pages: " << allocateBooks(books, students) << endl;
    // Output: 113 (12+34+67 and 90)

    return 0;
}
```

**Time Complexity:** O(n × log(sum))  
**Space Complexity:** O(1)

---

### 3. Aggressive Cows ⭐⭐⭐⭐⭐

**Problem:** Place cows in stalls to maximize minimum distance.

```python
def canPlace(stalls, cows, minDist):
    count = 1  # Place first cow
    lastPos = stalls[0]

    for i in range(1, len(stalls)):
        if stalls[i] - lastPos >= minDist:
            count += 1
            lastPos = stalls[i]

            if count >= cows:
                return True

    return False

def aggressiveCows(stalls, cows):
    stalls.sort()

    low = 1
    high = stalls[-1] - stalls[0]
    result = 0

    while low <= high:
        mid = (low + high) // 2

        if canPlace(stalls, cows, mid):
            result = mid
            low = mid + 1  # Try to maximize
        else:
            high = mid - 1

    return result

stalls = [1, 2, 4, 8, 9]
cows = 3
print("Max minimum distance:", aggressiveCows(stalls, cows))
# Output: 3 (place at 1, 4, 8)
```

**Time Complexity:** O(n log n + n × log(max-min))  
**Space Complexity:** O(1)

---

### 4. Koko Eating Bananas ⭐⭐⭐⭐⭐

**Problem:** Minimum eating speed to finish all bananas in h hours.

```cpp
bool canEatAll(vector<int>& piles, int h, int k) {
    int hoursNeeded = 0;

    for (int pile : piles) {
        hoursNeeded += (pile + k - 1) / k;  // Ceiling division

        if (hoursNeeded > h) {
            return false;
        }
    }

    return true;
}

int minEatingSpeed(vector<int>& piles, int h) {
    int low = 1;
    int high = *max_element(piles.begin(), piles.end());
    int result = high;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (canEatAll(piles, h, mid)) {
            result = mid;
            high = mid - 1;  // Try to minimize
        } else {
            low = mid + 1;
        }
    }

    return result;
}

int main() {
    vector<int> piles = {3, 6, 7, 11};
    int h = 8;

    cout << "Minimum speed: " << minEatingSpeed(piles, h) << endl;
    // Output: 4

    return 0;
}
```

**Time Complexity:** O(n × log(max))  
**Space Complexity:** O(1)

---

### 5. Minimum Days to Make Bouquets ⭐⭐⭐⭐

```java
public class MinDaysBouquets {
    static boolean canMake(int[] bloomDay, int day, int m, int k) {
        int bouquets = 0;
        int flowers = 0;

        for (int bloom : bloomDay) {
            if (bloom <= day) {
                flowers++;
                if (flowers == k) {
                    bouquets++;
                    flowers = 0;
                }
            } else {
                flowers = 0;
            }
        }

        return bouquets >= m;
    }

    static int minDays(int[] bloomDay, int m, int k) {
        if (m * k > bloomDay.length) return -1;

        int low = Integer.MAX_VALUE;
        int high = Integer.MIN_VALUE;

        for (int day : bloomDay) {
            low = Math.min(low, day);
            high = Math.max(high, day);
        }

        int result = -1;

        while (low <= high) {
            int mid = low + (high - low) / 2;

            if (canMake(bloomDay, mid, m, k)) {
                result = mid;
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }

        return result;
    }

    public static void main(String[] args) {
        int[] bloomDay = {1, 10, 3, 10, 2};
        int m = 3, k = 1;

        System.out.println("Minimum days: " + minDays(bloomDay, m, k));
        // Output: 3
    }
}
```

---

### 6. Capacity To Ship Packages ⭐⭐⭐⭐⭐

**Problem:** Minimum ship capacity to ship all packages in D days.

```python
def canShip(weights, days, capacity):
    daysNeeded = 1
    currentWeight = 0

    for weight in weights:
        if weight > capacity:
            return False

        if currentWeight + weight > capacity:
            daysNeeded += 1
            currentWeight = weight

            if daysNeeded > days:
                return False
        else:
            currentWeight += weight

    return True

def shipWithinDays(weights, days):
    low = max(weights)
    high = sum(weights)
    result = high

    while low <= high:
        mid = (low + high) // 2

        if canShip(weights, days, mid):
            result = mid
            high = mid - 1
        else:
            low = mid + 1

    return result

weights = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
days = 5
print("Minimum capacity:", shipWithinDays(weights, days))
# Output: 15
```

---

## TCS NQT Problems

### Problem 1: Find Median of Two Sorted Arrays ⭐⭐⭐⭐⭐

```cpp
double findMedian(vector<int>& nums1, vector<int>& nums2) {
    if (nums1.size() > nums2.size()) {
        return findMedian(nums2, nums1);
    }

    int m = nums1.size();
    int n = nums2.size();
    int low = 0, high = m;

    while (low <= high) {
        int partition1 = (low + high) / 2;
        int partition2 = (m + n + 1) / 2 - partition1;

        int maxLeft1 = (partition1 == 0) ? INT_MIN : nums1[partition1-1];
        int minRight1 = (partition1 == m) ? INT_MAX : nums1[partition1];

        int maxLeft2 = (partition2 == 0) ? INT_MIN : nums2[partition2-1];
        int minRight2 = (partition2 == n) ? INT_MAX : nums2[partition2];

        if (maxLeft1 <= minRight2 && maxLeft2 <= minRight1) {
            if ((m + n) % 2 == 0) {
                return (max(maxLeft1, maxLeft2) + min(minRight1, minRight2)) / 2.0;
            } else {
                return max(maxLeft1, maxLeft2);
            }
        } else if (maxLeft1 > minRight2) {
            high = partition1 - 1;
        } else {
            low = partition1 + 1;
        }
    }

    return 0.0;
}
```

---

### Problem 2: Split Array Largest Sum ⭐⭐⭐⭐⭐

```cpp
bool canSplit(vector<int>& nums, int m, int maxSum) {
    int splits = 1;
    int currentSum = 0;

    for (int num : nums) {
        if (currentSum + num > maxSum) {
            splits++;
            currentSum = num;

            if (splits > m) {
                return false;
            }
        } else {
            currentSum += num;
        }
    }

    return true;
}

int splitArray(vector<int>& nums, int m) {
    int low = *max_element(nums.begin(), nums.end());
    int high = accumulate(nums.begin(), nums.end(), 0);
    int result = high;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (canSplit(nums, m, mid)) {
            result = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return result;
}
```

---

## Advanced Binary Search on Answer Concepts

### 1. Monotonic Predicate Design

Define a boolean `feasible(x)` that flips exactly once over the search space.

### 2. Lower Bound vs Upper Bound Search

- Minimize answer → first `true`
- Maximize answer → last `true`

### 3. Integer vs Real-Valued Answers

For floating answers, run fixed iterations or until epsilon threshold.

### 4. Search Space Tightening

Set `low/high` from mathematical bounds to reduce iterations and bugs.

---

## 20 Practice Problems with Solution Ideas

### **Level 1: Basic (1-5)**

1. **Sqrt(x)** — largest `mid` with `mid*mid <= x`; O(log x)
2. **Nth Root of M (integer)** — check `mid^n`; O(log M \* log n)
3. **Koko Eating Bananas** — feasible if total hours <= h; O(n log maxPile)
4. **Minimum Days to Make m Bouquets** — feasible if enough adjacent blooms; O(n log maxDay)
5. **Smallest Divisor Given Threshold** — sum ceil division <= threshold; O(n log maxVal)

### **Level 2: Intermediate (6-13)**

6. **Capacity To Ship Packages Within D Days** — greedy day simulation; O(n log sum)
7. **Split Array Largest Sum** — minimize largest partition sum; O(n log sum)
8. **Allocate Minimum Pages** — contiguous partition feasibility; O(n log sum)
9. **Painter's Partition Problem** — same partition model as pages; O(n log sum)
10. **Aggressive Cows** — maximize minimum distance; O(n log range)
11. **Magnetic Force Between Two Balls** — same placement feasibility; O(n log range)
12. **Find the Median in Row-wise Sorted Matrix** — count <= mid per row; O(r log c log range)
13. **Minimize Max Distance to Gas Station** — floating answer with precision; O(n log range/eps)

### **Level 3: Advanced (14-20)**

14. **Maximum Running Time of N Computers** — feasible total capped power >= n\*t; O(m log sum)
15. **Minimum Time to Complete Trips** — cumulative trips in given time >= totalTrips; O(n log maxTime)
16. **Kth Smallest Pair Distance** — count pairs <= mid with two pointers; O(n log range)
17. **Find K-th Smallest Prime Fraction** — binary on fraction value + counting; O(n log precision)
18. **Minimize the Maximum of Two Arrays (constraints)** — feasibility using lcm/gcd counts; O(log range)
19. **Maximum Candies Allocated to K Children** — sum floor(candy/mid) >= k; O(n log max)
20. **Minimum Number of Days to Eat N Oranges (hybrid DP + bound intuition)** — interview extension of monotonic thinking.

---

## Pattern Recognition

| Problem Type    | Minimize or Maximize | Answer Range  |
| --------------- | -------------------- | ------------- |
| Allocate pages  | Minimize maximum     | [max, sum]    |
| Aggressive cows | Maximize minimum     | [1, max-min]  |
| Eating speed    | Minimize speed       | [1, max pile] |
| Ship capacity   | Minimize capacity    | [max, sum]    |

---

## 💡 TCS NQT Tips

1. Build predicate first; binary search is secondary.
2. Confirm monotonic direction with 2-3 sample mids.
3. Use overflow-safe mid: `low + (high - low) / 2`.
4. For minimize problems, keep moving left on feasible.
5. Validate boundaries (`low`, `high`) with edge cases.

---

## Template Strategy

```
1. Define search range [low, high]
2. Implement feasible(mid)
3. If feasible(mid), store answer and shrink toward better side
4. Else move to infeasible side
5. Return best recorded answer
```

---

## Complexity

**Time Complexity:** O(check_cost × log(answer_range))  
**Space Complexity:** O(1) or O(auxiliary structure)

---

**Master binary search on answer for optimization problems!** 🔍
