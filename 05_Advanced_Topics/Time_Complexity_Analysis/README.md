# ⏱️ Time Complexity Analysis - Complete Guide

## Overview

**Time Complexity** measures how runtime grows with input size.

**Goal:** Choose algorithms and data structures with optimal complexity.

---

## Big O Notation

### Complexity Classes (from best to worst)

```
O(1)       - Constant
O(log n)   - Logarithmic
O(n)       - Linear
O(n log n) - Linearithmic
O(n²)      - Quadratic
O(n³)      - Cubic
O(2ⁿ)      - Exponential
O(n!)      - Factorial
```

---

## Big O Analysis Rules

### 1. Constant factors are ignored

```cpp
O(2n) = O(n)
O(100n) = O(n)
```

### 2. Smaller terms are ignored

```cpp
O(n² + n) = O(n²)
O(n + log n) = O(n)
```

### 3. Sequential operations add

```cpp
void example(vector<int>& arr) {
    // O(n)
    for (int x : arr) cout << x;

    // O(n)
    for (int x : arr) cout << x;
}
// Total: O(n) + O(n) = O(n)
```

### 4. Nested loops multiply

```cpp
// O(n²)
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        // O(1) operation
    }
}
```

### 5. Different inputs use different variables

```cpp
// O(n * m), not O(n²)
for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {
        // O(1) operation
    }
}
```

---

## Big O vs Big Omega vs Big Theta

| Notation | Meaning                    | Example |
| -------- | -------------------------- | ------- |
| **O(n)** | Upper bound (worst case)   | ≤ cn    |
| **Ω(n)** | Lower bound (best case)    | ≥ cn    |
| **Θ(n)** | Tight bound (average case) | = cn    |

---

## Space Complexity

**Also measured in Big O notation.**

```cpp
// O(1) - constant space
void swap(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}

// O(n) - linear space
vector<int> createArray(int n) {
    vector<int> arr(n);  // n integers
    return arr;
}

// O(n log n) - space for recursion tree
void recursiveFunction(vector<int>& arr, int left, int right) {
    if (left < right) {
        int mid = (left + right) / 2;
        recursiveFunction(arr, left, mid);      // O(log n) depth
        recursiveFunction(arr, mid + 1, right); // O(log n) depth
    }
}
```

---

## Analyzing Algorithms

### Linear Search

```cpp
int linearSearch(vector<int>& arr, int target) {
    for (int i = 0; i < arr.size(); i++) {  // O(n)
        if (arr[i] == target) return i;
    }
    return -1;
}
// Time: O(n)
// Space: O(1)
```

### Binary Search

```cpp
int binarySearch(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;

    while (left <= right) {  // O(log n) iterations
        int mid = (left + right) / 2;

        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }

    return -1;
}
// Time: O(log n)
// Space: O(1)
```

### Bubble Sort

```cpp
void bubbleSort(vector<int>& arr) {
    int n = arr.size();

    for (int i = 0; i < n; i++) {           // O(n)
        for (int j = 0; j < n - i - 1; j++) { // O(n)
            if (arr[j] > arr[j + 1]) {
                swap(arr[j], arr[j + 1]);
            }
        }
    }
}
// Time: O(n²)
// Best case: O(n) [already sorted with optimization]
// Space: O(1)
```

### Merge Sort

```cpp
void mergeSort(vector<int>& arr, int left, int right) {
    if (left < right) {
        int mid = (left + right) / 2;

        mergeSort(arr, left, mid);       // T(n/2)
        mergeSort(arr, mid + 1, right);  // T(n/2)
        merge(arr, left, mid, right);    // O(n)
    }
}
// Time: O(n log n)
// Space: O(n)
```

---

## Recurrence Relations

### Master Theorem

For: **T(n) = aT(n/b) + O(n^d)**

Where:

- **a** = number of subproblems
- **b** = factor of input reduction
- **d** = complexity of combining

#### Solution:

1. If **a > b^d** → **O(n^(log_b a))**
2. If **a = b^d** → **O(n^d log n)**
3. If **a < b^d** → **O(n^d)**

### Example 1: Merge Sort

```
T(n) = 2T(n/2) + O(n)
a=2, b=2, d=1

Since 2 = 2¹, use case 2:
T(n) = O(n log n)
```

### Example 2: Binary Search

```
T(n) = 1T(n/2) + O(1)
a=1, b=2, d=0

Since 1 < 2⁰, use case 3:
T(n) = O(1)... No! a=1 means T(n) = O(log n)
```

### Example 3: Quicksort (Average)

```
T(n) = 2T(n/2) + O(n)
a=2, b=2, d=1

Since 2 = 2¹, use case 2:
T(n) = O(n log n)
```

---

## Substitution Method

**Guess solution and prove by induction.**

Example: **T(n) = 2T(n/2) + n**

1. **Guess:** T(n) = O(n log n)
2. **Base case:** T(1) = O(1) ✓
3. **Inductive step:**
   ```
   T(n) = 2T(n/2) + n
        ≤ 2 * c(n/2) log(n/2) + n
        = cn log(n/2) + n
        = cn(log n - 1) + n
        = cn log n - cn + n
        ≤ cn log n (if c ≥ 1)
   ```
4. **Conclusion:** T(n) = O(n log n) ✓

---

## Amortized Analysis

**Average cost per operation over time.**

### Example: Dynamic Array Resizing

```cpp
void append(int value) {
    if (size == capacity) {
        capacity *= 2;
        resize();  // O(n)
    }
    arr[size++] = value;  // O(1)
}
```

**Analysis:**

- Single resize: O(n)
- But resizes happen at n, 2n, 4n, ... positions
- Total cost for n insertions: n + n/2 + n/4 + ... = 2n = O(n)
- **Amortized cost per insertion: O(1)**

### Accounting Method

```
Charge each insert: 3 units
  1 for insertion
  2 stored for future resize

When resizing: use stored units
Result: Amortized O(1)
```

---

## Recursion Tree Method

**Visualize recursive calls.**

### Example: T(n) = 2T(n/2) + n

```
           n                       n
        /     \
    n/2         n/2              n
    /   \       /   \
  n/4   n/4   n/4   n/4         n
  ...                          n

Total levels: log n
Cost per level: n
Total: n * log n = O(n log n)
```

---

## Practical Complexity Estimates

For input size **n = 10⁶**:

| Complexity | Operations | Time       |
| ---------- | ---------- | ---------- |
| O(1)       | 1          | < 1 ms     |
| O(log n)   | ~20        | < 1 ms     |
| O(n)       | 10⁶        | 1 ms       |
| O(n log n) | ~2×10⁷     | 20 ms      |
| O(n²)      | 10¹²       | 1000 s     |
| O(2ⁿ)      | 2×10⁶      | Impossible |

---

## Algorithm Complexity Chart

| Algorithm     | Best       | Average    | Worst      | Space    |
| ------------- | ---------- | ---------- | ---------- | -------- |
| Binary Search | O(1)       | O(log n)   | O(log n)   | O(1)     |
| Linear Search | O(1)       | O(n)       | O(n)       | O(1)     |
| Bubble Sort   | O(n)       | O(n²)      | O(n²)      | O(1)     |
| Quick Sort    | O(n log n) | O(n log n) | O(n²)      | O(log n) |
| Merge Sort    | O(n log n) | O(n log n) | O(n log n) | O(n)     |
| Hash Insert   | O(1)       | O(1)       | O(n)       | O(n)     |
| BFS           | O(V+E)     | O(V+E)     | O(V+E)     | O(V)     |
| DFS           | O(V+E)     | O(V+E)     | O(V+E)     | O(V)     |

---

## 💡 TCS NQT Tips

1. **Always analyze both time and space**
2. **Think about worst case by default**
3. **O(n²) may timeout for n > 10⁴**
4. **O(n log n) comfortable for n < 10⁷**
5. **O(log n) is extremely fast**
6. **Recurrence relations matter for recursive algorithms**
7. **Know master theorem patterns**
8. **Practice analyzing unfamiliar code**

---

## Common Analyses

```cpp
// O(n)
for (int i = 0; i < n; i++) { }

// O(n²)
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++) { }

// O(n log n)
for (int i = 0; i < n; i++)
    for (int j = 1; j < n; j *= 2) { }

// O(log n)
while (n > 0) { n /= 2; }

// O(n)
while (n > 0) { n--; }
```

---

**Master time complexity to optimize algorithms!** ⏱️
