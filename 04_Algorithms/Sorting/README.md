# 🔄 Sorting Algorithms - Complete Guide

## Overview

Sorting is the process of arranging data in a particular order (ascending or descending). Sorting algorithms are **heavily tested** in TCS NQT and interviews.

**Interview Focus Areas:**

- Time & space complexity analysis
- Stable vs unstable sorting
- In-place sorting requirements
- Partition strategies and pivot selection
- Handling duplicates efficiently
- Optimizations for nearly-sorted data

---

## 📚 Table of Contents

1. [Why Sorting?](#why-sorting)
2. [Comparison-Based Sorting](#comparison-based-sorting)
3. [Non-Comparison Sorting](#non-comparison-sorting)
4. [Algorithm Comparison](#algorithm-comparison)
5. [Advanced Concepts](#advanced-concepts)
6. [Edge Cases & Optimizations](#edge-cases--optimizations)
7. [20 Practice Problems](#20-practice-problems)
8. [TCS NQT Problems](#tcs-nqt-problems)

---

## Why Sorting?

### Applications:

- 🔍 Faster searching (Binary Search needs sorted array)
- 📊 Data analysis and statistics
- 🗂️ Database operations
- 🎯 Finding duplicates/unique elements
- 📈 Finding kth largest/smallest
- 🔗 Merge operations

---

## Comparison-Based Sorting

### 1. Bubble Sort

**Concept:** Repeatedly swap adjacent elements if they're in wrong order.

**Real-World Analogy:** Like bubbles rising to surface - heaviest elements "sink" to bottom.

```cpp
void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;

        // Last i elements are already sorted
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                // Swap
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                swapped = true;
            }
        }

        // If no swap, array is sorted
        if (!swapped) break;
    }
}
```

**Dry Run Example:**

```
Array: [5, 2, 8, 1, 9]

Pass 1: [2, 5, 1, 8, 9] - 9 bubbles to end
Pass 2: [2, 1, 5, 8, 9] - 8 in position
Pass 3: [1, 2, 5, 8, 9] - 5 in position
Pass 4: [1, 2, 5, 8, 9] - 2 in position
```

**Time Complexity:**

- Best Case: O(n) - Already sorted
- Average Case: O(n²)
- Worst Case: O(n²) - Reverse sorted

**Space Complexity:** O(1)

**When to use:**

- Small arrays (n < 10)
- Nearly sorted arrays
- Teaching purposes (simple to understand)

---

### 2. Selection Sort

**Concept:** Find minimum element and place it at beginning, repeat for remaining array.

**Real-World Analogy:** Like picking shortest person from a line and placing them first.

```cpp
void selectionSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        // Find minimum element in unsorted part
        int minIndex = i;

        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }

        // Swap minimum with first unsorted element
        if (minIndex != i) {
            int temp = arr[i];
            arr[i] = arr[minIndex];
            arr[minIndex] = temp;
        }
    }
}
```

**Dry Run Example:**

```
Array: [64, 25, 12, 22, 11]

Pass 1: [11, 25, 12, 22, 64] - 11 selected
Pass 2: [11, 12, 25, 22, 64] - 12 selected
Pass 3: [11, 12, 22, 25, 64] - 22 selected
Pass 4: [11, 12, 22, 25, 64] - 25 selected
```

**Time Complexity:**

- Best Case: O(n²)
- Average Case: O(n²)
- Worst Case: O(n²)

**Space Complexity:** O(1)

**When to use:**

- Small arrays
- When memory writes are costly (minimum swaps)

---

### 3. Insertion Sort

**Concept:** Build sorted array one element at a time by inserting each element into its correct position.

**Real-World Analogy:** Like sorting playing cards in your hand.

```cpp
void insertionSort(int arr[], int n) {
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;

        // Move elements greater than key one position ahead
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }

        // Insert key at correct position
        arr[j + 1] = key;
    }
}
```

**Dry Run Example:**

```
Array: [12, 11, 13, 5, 6]

i=1: [11, 12, 13, 5, 6] - Insert 11
i=2: [11, 12, 13, 5, 6] - 13 already in place
i=3: [5, 11, 12, 13, 6] - Insert 5
i=4: [5, 6, 11, 12, 13] - Insert 6
```

**Time Complexity:**

- Best Case: O(n) - Already sorted
- Average Case: O(n²)
- Worst Case: O(n²)

**Space Complexity:** O(1)

**When to use:**

- Small arrays (n < 30)
- Nearly sorted arrays
- Online sorting (elements arrive one by one)

---

### 4. Merge Sort

**Concept:** Divide array into halves, recursively sort, then merge sorted halves.

**Real-World Analogy:** Like organizing a messy deck of cards by splitting into smaller piles, sorting each, then merging.

```cpp
void merge(int arr[], int left, int mid, int right) {
    int n1 = mid - left + 1;
    int n2 = right - mid;

    // Create temp arrays
    int L[n1], R[n2];

    // Copy data
    for (int i = 0; i < n1; i++)
        L[i] = arr[left + i];
    for (int j = 0; j < n2; j++)
        R[j] = arr[mid + 1 + j];

    // Merge back
    int i = 0, j = 0, k = left;

    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) {
            arr[k++] = L[i++];
        } else {
            arr[k++] = R[j++];
        }
    }

    // Copy remaining elements
    while (i < n1) arr[k++] = L[i++];
    while (j < n2) arr[k++] = R[j++];
}

void mergeSort(int arr[], int left, int right) {
    if (left < right) {
        int mid = left + (right - left) / 2;

        // Sort first and second halves
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);

        // Merge sorted halves
        merge(arr, left, mid, right);
    }
}
```

**Visualization:**

```
[38, 27, 43, 3, 9, 82, 10]

Divide:
[38, 27, 43, 3] [9, 82, 10]
[38, 27] [43, 3] [9, 82] [10]
[38] [27] [43] [3] [9] [82] [10]

Merge:
[27, 38] [3, 43] [9, 82] [10]
[3, 27, 38, 43] [9, 10, 82]
[3, 9, 10, 27, 38, 43, 82]
```

**Time Complexity:**

- Best Case: O(n log n)
- Average Case: O(n log n)
- Worst Case: O(n log n)

**Space Complexity:** O(n) - Needs extra space

**When to use:**

- Large datasets
- When stable sort needed
- Linked lists (no random access penalty)
- External sorting

---

### 5. Quick Sort

**Concept:** Pick a pivot, partition array so elements < pivot are left, > pivot are right, recursively sort partitions.

**Real-World Analogy:** Like organizing books by picking a reference book and placing shorter books left, taller books right.

```cpp
int partition(int arr[], int low, int high) {
    int pivot = arr[high];  // Choose last element as pivot
    int i = low - 1;  // Index of smaller element

    for (int j = low; j < high; j++) {
        // If current element <= pivot
        if (arr[j] <= pivot) {
            i++;
            // Swap
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
        }
    }

    // Place pivot in correct position
    int temp = arr[i + 1];
    arr[i + 1] = arr[high];
    arr[high] = temp;

    return i + 1;
}

void quickSort(int arr[], int low, int high) {
    if (low < high) {
        // Partition index
        int pi = partition(arr, low, high);

        // Recursively sort elements before and after partition
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}
```

**Visualization:**

```
Array: [10, 7, 8, 9, 1, 5]
Pivot: 5

After partition: [1, 5, 8, 9, 7, 10]
                    ^
                  pivot

Recursively sort: [1] and [8, 9, 7, 10]
```

**Time Complexity:**

- Best Case: O(n log n)
- Average Case: O(n log n)
- Worst Case: O(n²) - When pivot is always min/max

**Space Complexity:** O(log n) - Recursion stack

**When to use:**

- General-purpose sorting
- In-place sorting needed
- Average case performance important

**Optimization:** Use randomized pivot to avoid worst case.

---

### 6. Heap Sort

**Concept:** Build max heap, extract maximum repeatedly.

```cpp
void heapify(int arr[], int n, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;

    // If left child > root
    if (left < n && arr[left] > arr[largest])
        largest = left;

    // If right child > largest
    if (right < n && arr[right] > arr[largest])
        largest = right;

    // If largest is not root
    if (largest != i) {
        swap(arr[i], arr[largest]);

        // Recursively heapify affected sub-tree
        heapify(arr, n, largest);
    }
}

void heapSort(int arr[], int n) {
    // Build max heap
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i);

    // Extract elements from heap one by one
    for (int i = n - 1; i > 0; i--) {
        // Move current root to end
        swap(arr[0], arr[i]);

        // Heapify reduced heap
        heapify(arr, i, 0);
    }
}
```

**Time Complexity:**

- Best Case: O(n log n)
- Average Case: O(n log n)
- Worst Case: O(n log n)

**Space Complexity:** O(1)

**When to use:**

- Guaranteed O(n log n)
- In-place sorting needed
- Memory constrained

---

## Non-Comparison Sorting

### Counting Sort

**Concept:** Count frequency of each element, reconstruct sorted array.

**Works only for:** Small range of integers

```cpp
void countingSort(int arr[], int n) {
    // Find maximum element
    int maxElement = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] > maxElement)
            maxElement = arr[i];
    }

    // Create count array
    int count[maxElement + 1] = {0};

    // Store count of each element
    for (int i = 0; i < n; i++) {
        count[arr[i]]++;
    }

    // Reconstruct array
    int index = 0;
    for (int i = 0; i <= maxElement; i++) {
        while (count[i] > 0) {
            arr[index++] = i;
            count[i]--;
        }
    }
}
```

**Example:**

```
Array: [4, 2, 2, 8, 3, 3, 1]
Count: [0, 1, 2, 2, 1, 0, 0, 0, 1]
        0  1  2  3  4  5  6  7  8

Sorted: [1, 2, 2, 3, 3, 4, 8]
```

**Time Complexity:** O(n + k) where k = range
**Space Complexity:** O(k)

**When to use:**

- Small range of integers
- Need O(n) sorting

---

## Algorithm Comparison

### Comparison Table

| Algorithm          | Best       | Average    | Worst      | Space    | Stable | In-Place |
| ------------------ | ---------- | ---------- | ---------- | -------- | ------ | -------- |
| **Bubble Sort**    | O(n)       | O(n²)      | O(n²)      | O(1)     | Yes    | Yes      |
| **Selection Sort** | O(n²)      | O(n²)      | O(n²)      | O(1)     | No     | Yes      |
| **Insertion Sort** | O(n)       | O(n²)      | O(n²)      | O(1)     | Yes    | Yes      |
| **Merge Sort**     | O(n log n) | O(n log n) | O(n log n) | O(n)     | Yes    | No       |
| **Quick Sort**     | O(n log n) | O(n log n) | O(n²)      | O(log n) | No     | Yes      |
| **Heap Sort**      | O(n log n) | O(n log n) | O(n log n) | O(1)     | No     | Yes      |
| **Counting Sort**  | O(n+k)     | O(n+k)     | O(n+k)     | O(k)     | Yes    | No       |

### When to Use Which?

```
Small array (n < 10): Insertion Sort
Nearly sorted: Insertion Sort / Bubble Sort
General purpose: Quick Sort / Merge Sort
Guaranteed O(n log n): Merge Sort / Heap Sort
Stable sort needed: Merge Sort / Bubble Sort
In-place + O(n log n): Heap Sort
Small integer range: Counting Sort
```

---

## TCS NQT Problems

### Problem 1: Sort Array of 0s, 1s, and 2s

**Dutch National Flag Algorithm**

```cpp
void sort012(int arr[], int n) {
    int low = 0, mid = 0, high = n - 1;

    while (mid <= high) {
        if (arr[mid] == 0) {
            swap(arr[low], arr[mid]);
            low++;
            mid++;
        } else if (arr[mid] == 1) {
            mid++;
        } else {  // arr[mid] == 2
            swap(arr[mid], arr[high]);
            high--;
        }
    }
}
```

**Example:**

```
Input:  [2, 0, 2, 1, 1, 0]
Output: [0, 0, 1, 1, 2, 2]
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### Problem 2: Sort by Frequency

**Problem:** Sort elements by frequency, if frequencies same then by value.

```cpp
#include <algorithm>
#include <map>

bool compare(pair<int, int> a, pair<int, int> b) {
    if (a.second != b.second)
        return a.second > b.second;  // More frequent first
    return a.first < b.first;  // Smaller value first if tie
}

void sortByFrequency(int arr[], int n) {
    map<int, int> freq;

    // Count frequencies
    for (int i = 0; i < n; i++) {
        freq[arr[i]]++;
    }

    // Create vector of pairs
    vector<pair<int, int>> vec(freq.begin(), freq.end());

    // Sort by frequency
    sort(vec.begin(), vec.end(), compare);

    // Reconstruct array
    int index = 0;
    for (auto p : vec) {
        for (int i = 0; i < p.second; i++) {
            arr[index++] = p.first;
        }
    }
}
```

### Problem 3: Minimum Swaps to Sort

```cpp
int minSwapsToSort(int arr[], int n) {
    pair<int, int> arrPos[n];

    // Store value with index
    for (int i = 0; i < n; i++) {
        arrPos[i].first = arr[i];
        arrPos[i].second = i;
    }

    // Sort by value
    sort(arrPos, arrPos + n);

    // Count swaps using cycle detection
    int swaps = 0;
    vector<bool> visited(n, false);

    for (int i = 0; i < n; i++) {
        if (visited[i] || arrPos[i].second == i)
            continue;

        // Count cycle size
        int cycleSize = 0;
        int j = i;

        while (!visited[j]) {
            visited[j] = true;
            j = arrPos[j].second;
            cycleSize++;
        }

        swaps += (cycleSize - 1);
    }

    return swaps;
}
```

### Problem 4: Kth Largest Element

**Using Quick Select (based on Quick Sort)**

```cpp
int partition(int arr[], int low, int high) {
    int pivot = arr[high];
    int i = low - 1;

    for (int j = low; j < high; j++) {
        if (arr[j] > pivot) {  // For kth largest (descending)
            i++;
            swap(arr[i], arr[j]);
        }
    }
    swap(arr[i + 1], arr[high]);
    return i + 1;
}

int kthLargest(int arr[], int low, int high, int k) {
    if (k > 0 && k <= high - low + 1) {
        int pi = partition(arr, low, high);

        // If position is same as k
        if (pi - low == k - 1)
            return arr[pi];

        // If position is more, search left
        if (pi - low > k - 1)
            return kthLargest(arr, low, pi - 1, k);

        // Else search right
        return kthLargest(arr, pi + 1, high, k - pi + low - 1);
    }

    return INT_MAX;
}
```

**Time Complexity:**

- Average: O(n)
- Worst: O(n²)

---

## Common Mistakes

### 1. Off-by-One Errors

```cpp
❌ for (int i = 0; i <= n; i++)  // Goes beyond array
✅ for (int i = 0; i < n; i++)
```

### 2. Not Handling Empty Array

```cpp
❌ int max = arr[0];  // Crash if n=0
✅ if (n == 0) return;
```

### 3. Incorrect Pivot Choice in Quick Sort

```cpp
❌ Always choosing first/last element (worst case for sorted array)
✅ Use random pivot or median-of-three
```

### 4. Forgetting Stable Sort Requirement

```cpp
If order of equal elements matters, use stable sort (Merge Sort, not Quick Sort)
```

---

## Advanced Concepts

### 1. Stable vs Unstable Sorting

**Stable:** Preserves relative order of equal elements

- Merge Sort: ✅ Stable
- Quick Sort: ❌ Not stable
- Bubble Sort: ✅ Stable
- Selection Sort: ❌ Not stable
- Insertion Sort: ✅ Stable
- Heap Sort: ❌ Not stable

**Example:**

```
Original: [(1,a), (1,b), (2,c)]
Stable Sort: [(1,a), (1,b), (2,c)] - keeps a before b
Unstable Sort: [(1,b), (1,a), (2,c)] - b might come before a
```

### 2. Partitioning Strategies

**Heap's Partition:** Used in Quick Sort

```cpp
int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;

    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            swap(arr[++i], arr[j]);
        }
    }
    swap(arr[++i], arr[high]);
    return i;
}
```

**Lomuto's Partition:** Alternative approach

```cpp
int lomotoPartition(vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low;

    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            swap(arr[i++], arr[j]);
        }
    }
    swap(arr[i], arr[high]);
    return i;
}
```

### 3. 3-Way Partitioning (for duplicates)

```cpp
void threeWayPartition(vector<int>& arr, int low, int high, int pivot) {
    int i = low, j = 0, k = high;

    while (j <= k) {
        if (arr[j] < pivot) {
            swap(arr[i++], arr[j++]);
        }
        else if (arr[j] > pivot) {
            swap(arr[j], arr[k--]);
        }
        else {
            j++;
        }
    }
}
```

### 4. External Sorting (for large files)

When data doesn't fit in memory:

1. Divide into chunks that fit in RAM
2. Sort each chunk
3. Merge sorted chunks using min-heap

**Time:** O(n log n)  
**Space:** O(chunk_size)

### 5. Radix Sort Deep Dive

```cpp
// Counting sort for digit d
void countSortByDigit(vector<int>& arr, int exp) {
    int n = arr.size();
    vector<int> output(n);
    vector<int> count(10, 0);

    for (int i = 0; i < n; i++) {
        count[(arr[i] / exp) % 10]++;
    }

    for (int i = 1; i < 10; i++) {
        count[i] += count[i - 1];
    }

    for (int i = n - 1; i >= 0; i--) {
        output[count[(arr[i] / exp) % 10] - 1] = arr[i];
        count[(arr[i] / exp) % 10]--;
    }

    for (int i = 0; i < n; i++) {
        arr[i] = output[i];
    }
}

void radixSort(vector<int>& arr) {
    int max = *max_element(arr.begin(), arr.end());

    for (int exp = 1; max / exp > 0; exp *= 10) {
        countSortByDigit(arr, exp);
    }
}
```

---

## Edge Cases & Optimizations

### Edge Cases to Handle

**1. Empty or Single Element Array**

```cpp
if (arr.size() <= 1) return;
```

**2. Already Sorted Array**

```cpp
// Optimization: detect early with flag in bubble sort
if (!swapped) break;
```

**3. Reverse Sorted Array (worst case for quicksort)**

```cpp
// Solution: Use random pivot or median-of-three
int randomPivot = low + rand() % (high - low + 1);
swap(arr[high], arr[randomPivot]);
```

**4. All Duplicates**

```cpp
// All elements same - O(n) with 3-way partition
// Merge sort still O(n log n)
```

**5. Nearly Sorted Array**

```cpp
// Insertion sort is optimal: O(n)
// Tim Sort handles this efficiently
```

### Optimization Techniques

**1. Hybrid Sorting (Tim Sort)**

```cpp
// Merge insertion sort for small arrays
// Switch to merge sort for larger arrays
if (size < THRESHOLD) {
    insertionSort(arr, left, right);
} else {
    mergeSort(arr, left, right);
}
```

**2. In-Place Merge (reduces space)**

```cpp
void inPlaceMerge(vector<int>& arr, int left, int mid, int right) {
    // Merge without extra space - complex but valuable
    int i = left, j = mid + 1;

    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) {
            i++;
        } else {
            rotate(arr.begin() + i, arr.begin() + j, arr.begin() + j + 1);
            i++;
            mid++;
            j++;
        }
    }
}
```

**3. Adaptive Sorting (detects pattern)**

```cpp
// Natural merge sort - exploits existing sorted runs
void mergeSortAdaptive(vector<int>& arr) {
    // Find natural runs, merge efficiently
}
```

---

## 20 Practice Problems

### **Level 1: Basic (Problems 1-5)**

#### Problem 1: Sort Array of 0s, 1s, 2s (Dutch Flag) ⭐⭐⭐⭐⭐

```cpp
void sortColors(vector<int>& nums) {
    int low = 0, mid = 0, high = nums.size() - 1;

    while (mid <= high) {
        if (nums[mid] == 0) {
            swap(nums[low++], nums[mid++]);
        }
        else if (nums[mid] == 1) {
            mid++;
        }
        else {
            swap(nums[mid], nums[high--]);
        }
    }
}

// Time: O(n), Space: O(1)
```

**Edge Cases:** All 0s, All 2s, Single element, Empty array

---

#### Problem 2: Merge Two Sorted Arrays ⭐⭐⭐⭐⭐

```cpp
void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
    int i = m - 1, j = n - 1, k = m + n - 1;

    // Merge from back to avoid overwriting
    while (i >= 0 && j >= 0) {
        if (nums1[i] > nums2[j]) {
            nums1[k--] = nums1[i--];
        } else {
            nums1[k--] = nums2[j--];
        }
    }

    // If nums2 has remaining, copy (nums1 already complete)
    while (j >= 0) {
        nums1[k--] = nums2[j--];
    }
}

// Time: O(m+n), Space: O(1)
```

**Advanced Insight:** Merge from back to avoid conflicts in-place

---

#### Problem 3: First Missing Positive ⭐⭐⭐⭐⭐

```cpp
int firstMissingPositive(vector<int>& nums) {
    int n = nums.size();

    // Place each number in its correct position
    for (int i = 0; i < n; i++) {
        while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            swap(nums[i], nums[nums[i] - 1]);
        }
    }

    // Find first position where nums[i] != i+1
    for (int i = 0; i < n; i++) {
        if (nums[i] != i + 1) {
            return i + 1;
        }
    }

    return n + 1;
}

// Time: O(n), Space: O(1)
```

**Key Insight:** Use array indices as hash table

---

#### Problem 4: Wiggle Sort ⭐⭐⭐⭐

```cpp
void wiggleSort(vector<int>& nums) {
    for (int i = 0; i < nums.size() - 1; i++) {
        if (i % 2 == 0 && nums[i] > nums[i + 1]) {
            swap(nums[i], nums[i + 1]);
        }
        else if (i % 2 == 1 && nums[i] < nums[i + 1]) {
            swap(nums[i], nums[i + 1]);
        }
    }
}

// Time: O(n), Space: O(1)
// Result: nums[0] < nums[1] > nums[2] < nums[3] ...
```

---

#### Problem 5: Maximum Product of Three Numbers ⭐⭐⭐⭐

```cpp
int maximumProduct(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    int n = nums.size();

    // Either last 3 or first 2 + last 1 (negatives * negative = positive)
    return max({nums[n-1] * nums[n-2] * nums[n-3],
                nums[0] * nums[1] * nums[n-1]});
}

// Time: O(n log n), Space: O(1)
```

**Advanced:** Can solve in O(n) with linear traversal for min/max tracking

---

### **Level 2: Intermediate (Problems 6-13)**

#### Problem 6: Kth Largest Element ⭐⭐⭐⭐⭐

```cpp
// Approach 1: Min Heap
int findKthLargest(vector<int>& nums, int k) {
    priority_queue<int, vector<int>, greater<int>> minHeap;

    for (int num : nums) {
        minHeap.push(num);
        if (minHeap.size() > k) {
            minHeap.pop();
        }
    }

    return minHeap.top();
}
// Time: O(n log k), Space: O(k)

// Approach 2: Quick Select (average O(n))
int findKthLargestQuickSelect(vector<int>& nums, int k) {
    return quickSelect(nums, 0, nums.size() - 1, nums.size() - k);
}

int quickSelect(vector<int>& nums, int low, int high, int k) {
    if (low == high) return nums[low];

    int pivot = partition(nums, low, high);

    if (pivot == k) return nums[k];
    else if (pivot < k) return quickSelect(nums, pivot + 1, high, k);
    else return quickSelect(nums, low, pivot - 1, k);
}
```

**Interview Insight:** Quick Select is O(n) average, avoid heap for large datasets

---

#### Problem 7: Largest Number ⭐⭐⭐⭐⭐

```cpp
string largestNumber(vector<int>& nums) {
    vector<string> strs;
    for (int num : nums) {
        strs.push_back(to_string(num));
    }

    // Custom comparator: a+b > b+a
    sort(strs.begin(), strs.end(), [](const string& a, const string& b) {
        return a + b > b + a;
    });

    if (strs[0] == "0") return "0";

    string result;
    for (const string& s : strs) {
        result += s;
    }

    return result;
}

// Time: O(n log n), Space: O(n)
```

**Edge Case:** All zeros should return "0", not "000..."

---

#### Problem 8: Count Inversions ⭐⭐⭐⭐⭐

```cpp
int countInversions(vector<int>& nums) {
    return mergeCountInversions(nums, 0, nums.size() - 1);
}

int mergeCountInversions(vector<int>& nums, int left, int mid, int right) {
    vector<int> temp(right - left + 1);
    int i = left, j = mid + 1, k = 0, inv = 0;

    while (i <= mid && j <= right) {
        if (nums[i] <= nums[j]) {
            temp[k++] = nums[i++];
        } else {
            temp[k++] = nums[j++];
            inv += (mid - i + 1);  // All remaining left elements form inversions
        }
    }

    while (i <= mid) temp[k++] = nums[i++];
    while (j <= right) temp[k++] = nums[j++];

    copy(temp.begin(), temp.end(), nums.begin() + left);
    return inv;
}

// Time: O(n log n), Space: O(n)
```

---

#### Problem 9: Relative Sort Array ⭐⭐⭐⭐

```cpp
vector<int> relativeSortArray(vector<int>& arr1, vector<int>& arr2) {
    // Create count map
    map<int, int> count;
    vector<int> remaining;

    for (int x : arr1) {
        count[x]++;
    }

    vector<int> result;

    // Add elements in arr2 order
    for (int x : arr2) {
        for (int i = 0; i < count[x]; i++) {
            result.push_back(x);
        }
        count.erase(x);
    }

    // Add remaining sorted
    for (auto& p : count) {
        for (int i = 0; i < p.second; i++) {
            result.push_back(p.first);
        }
    }

    return result;
}

// Time: O(n log n), Space: O(n)
```

---

#### Problem 10: Sort Characters by Frequency ⭐⭐⭐⭐⭐

```cpp
string frequencySort(string s) {
    unordered_map<char, int> freq;
    for (char c : s) {
        freq[c]++;
    }

    // Use bucket sort
    vector<string> buckets(s.size() + 1);
    for (auto& p : freq) {
        buckets[p.second] += p.first;
    }

    string result;
    for (int i = s.size(); i > 0; i--) {
        for (char c : buckets[i]) {
            for (int j = 0; j < i; j++) {
                result += c;
            }
        }
    }

    return result;
}

// Time: O(n), Space: O(n)
```

---

#### Problem 11: H-Index ⭐⭐⭐⭐

```cpp
int hIndex(vector<int>& citations) {
    int n = citations.size();

    // Bucket sort for range [0, n]
    vector<int> buckets(n + 1, 0);

    for (int c : citations) {
        buckets[min(c, n)]++;
    }

    int sum = 0;
    for (int i = n; i >= 0; i--) {
        sum += buckets[i];
        if (sum >= i) {
            return i;
        }
    }

    return 0;
}

// Time: O(n), Space: O(n)
```

---

#### Problem 12: Pancake Sorting ⭐⭐⭐⭐⭐

```cpp
void pancakeSort(vector<int>& arr) {
    for (int i = arr.size() - 1; i > 0; i--) {
        int maxIdx = max_element(arr.begin(), arr.begin() + i + 1) - arr.begin();

        if (maxIdx != i) {
            // Flip to bring max to front
            reverse(arr.begin(), arr.begin() + maxIdx + 1);
            // Flip to bring to position i
            reverse(arr.begin(), arr.begin() + i + 1);
        }
    }
}

// Time: O(n²), Space: O(1)
```

---

#### Problem 13: Sort Matrix ⭐⭐⭐⭐⭐

```cpp
vector<vector<int>> sortMatrix(vector<vector<int>>& matrix) {
    vector<int> flat;

    for (auto& row : matrix) {
        for (int x : row) {
            flat.push_back(x);
        }
    }

    sort(flat.begin(), flat.end());

    int idx = 0;
    for (auto& row : matrix) {
        for (int& x : row) {
            x = flat[idx++];
        }
    }

    return matrix;
}

// Time: O(m*n*log(m*n)), Space: O(m*n)
```

---

### **Level 3: Advanced (Problems 14-20)**

#### Problem 14: Median of Two Sorted Arrays ⭐⭐⭐⭐⭐

```cpp
double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
    if (nums1.size() > nums2.size()) {
        return findMedianSortedArrays(nums2, nums1);
    }

    int m = nums1.size(), n = nums2.size();
    int low = 0, high = m;

    while (low <= high) {
        int cut1 = (low + high) / 2;
        int cut2 = (m + n + 1) / 2 - cut1;

        int left1 = (cut1 == 0) ? INT_MIN : nums1[cut1 - 1];
        int right1 = (cut1 == m) ? INT_MAX : nums1[cut1];
        int left2 = (cut2 == 0) ? INT_MIN : nums2[cut2 - 1];
        int right2 = (cut2 == n) ? INT_MAX : nums2[cut2];

        if (left1 <= right2 && left2 <= right1) {
            if ((m + n) % 2 == 0) {
                return (max(left1, left2) + min(right1, right2)) / 2.0;
            } else {
                return max(left1, left2);
            }
        }
        else if (left1 > right2) {
            high = cut1 - 1;
        }
        else {
            low = cut1 + 1;
        }
    }

    return -1.0;
}

// Time: O(log(min(m,n))), Space: O(1)
```

**Interview Insight:** Binary search on partition point, not on values

---

#### Problem 15: Wiggle Sort II ⭐⭐⭐⭐⭐

```cpp
void wiggleSortII(vector<int>& nums) {
    sort(nums.begin(), nums.end());

    vector<int> temp = nums;
    int n = nums.size();

    // Fill odd indices with larger half (reversed)
    for (int i = 1, j = n - 1; i < n; i += 2) {
        nums[i] = temp[j--];
    }

    // Fill even indices with smaller half (reversed)
    for (int i = 0, j = (n - 1) / 2; i < n; i += 2) {
        nums[i] = temp[j--];
    }
}

// Time: O(n log n), Space: O(n)
```

**Advanced:** Can achieve O(n) with 3-way partition + indexing trick

---

#### Problem 16: Sort by Custom Comparator ⭐⭐⭐⭐⭐

```cpp
struct Meeting {
    int start, end;
    int order;
};

vector<int> sortByCustom(vector<vector<int>>& intervals) {
    vector<pair<int, int>> events;

    for (int i = 0; i < intervals.size(); i++) {
        events.push_back({intervals[i][0], 1});  // start
        events.push_back({intervals[i][1], -1}); // end
    }

    sort(events.begin(), events.end(), [](auto& a, auto& b) {
        if (a.first != b.first) return a.first < b.first;
        return a.second > b.second;  // process starts before ends
    });

    vector<int> result;
    int count = 0;

    for (auto& event : events) {
        count += event.second;
        if (count == 0) {
            result.push_back(event.first);
        }
    }

    return result;
}
```

---

#### Problem 17: Merge K Sorted Lists ⭐⭐⭐⭐⭐

```cpp
struct ListNode {
    int val;
    ListNode* next;
};

ListNode* mergeKLists(vector<ListNode*>& lists) {
    if (lists.empty()) return nullptr;

    priority_queue<pair<int, ListNode*>, vector<pair<int, ListNode*>>, greater<pair<int, ListNode*>>> pq;

    // Add first node of each list
    for (ListNode* list : lists) {
        if (list) {
            pq.push({list->val, list});
        }
    }

    ListNode* dummy = new ListNode{0, nullptr};
    ListNode* current = dummy;

    while (!pq.empty()) {
        auto [val, node] = pq.top();
        pq.pop();

        current->next = node;
        current = current->next;

        if (node->next) {
            pq.push({node->next->val, node->next});
        }
    }

    return dummy->next;
}

// Time: O(n*k*log(k)), Space: O(k)
```

**Key Insight:** Use min-heap for efficient merge

---

#### Problem 18: Top K Frequent Elements ⭐⭐⭐⭐⭐

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;
    for (int num : nums) {
        freq[num]++;
    }

    // Min heap of size k
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

    for (auto& p : freq) {
        pq.push({p.second, p.first});
        if (pq.size() > k) {
            pq.pop();
        }
    }

    vector<int> result;
    while (!pq.empty()) {
        result.push_back(pq.top().second);
        pq.pop();
    }

    return result;
}

// Time: O(n log k), Space: O(n)
```

**Alternative** O(n) average using bucket sort after counting frequencies

---

#### Problem 19: Sort by Distance from Origin ⭐⭐⭐⭐

```cpp
vector<vector<int>> sortByDistance(vector<vector<int>>& points) {
    sort(points.begin(), points.end(), [](auto& a, auto& b) {
        int distA = a[0] * a[0] + a[1] * a[1];
        int distB = b[0] * b[0] + b[1] * b[1];

        if (distA == distB) {
            if (a[0] == b[0]) return a[1] < b[1];
            return a[0] < b[0];
        }
        return distA < distB;
    });

    return points;
}

// Time: O(n log n), Space: O(1)
```

---

#### Problem 20: Custom Sort String ⭐⭐⭐⭐

```cpp
string customSortString(string order, string s) {
    // Map character to its order
    int rank[26];
    for (int i = 0; i < order.size(); i++) {
        rank[order[i] - 'a'] = i;
    }

    sort(s.begin(), s.end(), [&](char a, char b) {
        return rank[a - 'a'] < rank[b - 'a'];
    });

    return s;
}

// Time: O(n log n), Space: O(1)
```

---

### Must Know for TCS NQT:

1. ✅ Bubble Sort (concept + code)
2. ✅ Selection Sort (concept + code)
3. ✅ Insertion Sort (concept + code)
4. ✅ Merge Sort (concept, may not need full code)
5. ✅ Quick Sort (concept, may not need full code)
6. ✅ Time/Space complexity of each
7. ✅ When to use which algorithm

### Quick Prep:

- Memorize complexity table
- Practice writing Bubble/Selection/Insertion sort
- Understand Merge Sort divide-conquer approach
- Know sorting 0,1,2 problem

---

**Master sorting - it's fundamental to algorithmic thinking!** 🚀
