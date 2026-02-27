# 🔢 Bit Manipulation - Complete Guide

## Overview

**Bit Manipulation** is performing operations on individual bits of binary representations.

**Key Idea:** Use bitwise operations for fast, efficient solutions.

---

## 📚 Bitwise Operators

### 1. AND (&)

```
1 & 1 = 1
1 & 0 = 0
0 & 0 = 0

Use: Check if bit is set, clear specific bits
```

### 2. OR (|)

```
1 | 1 = 1
1 | 0 = 1
0 | 0 = 0

Use: Set specific bits
```

### 3. XOR (^)

```
1 ^ 1 = 0
1 ^ 0 = 1
0 ^ 0 = 0

Use: Toggle bits, find unpaired elements
```

### 4. NOT (~)

```
~1 = 0, ~0 = 1

Use: Flip all bits
```

### 5. Left Shift (<<)

```
5 << 1 = 10  (0101 → 1010)
Equivalent to multiplying by 2

Use: Multiply by powers of 2
```

### 6. Right Shift (>>)

```
5 >> 1 = 2   (0101 → 0010)
Equivalent to dividing by 2

Use: Divide by powers of 2
```

---

## Bit Manipulation Tricks

### Check if bit is set

```cpp
bool isBitSet(int n, int pos) {
    return (n & (1 << pos)) != 0;
}
```

### Set bit at position

```cpp
int setBit(int n, int pos) {
    return n | (1 << pos);
}
```

### Clear bit at position

```cpp
int clearBit(int n, int pos) {
    return n & ~(1 << pos);
}
```

### Toggle bit at position

```cpp
int toggleBit(int n, int pos) {
    return n ^ (1 << pos);
}
```

### Count set bits

```cpp
int countSetBits(int n) {
    int count = 0;
    while (n) {
        count += n & 1;
        n >>= 1;
    }
    return count;
}

// Using Brian Kernighan's algorithm - O(popcount)
int countSetBitsOptimized(int n) {
    int count = 0;
    while (n) {
        n &= (n - 1);  // Clear rightmost set bit
        count++;
    }
    return count;
}
```

### Check if power of 2

```cpp
bool isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

### Get rightmost set bit

```cpp
int getRightmostBit(int n) {
    return n & -n;
}
```

---

## Problems

### 1. Single Number ⭐⭐⭐⭐⭐

**Problem:** Find element appearing once, others appear twice.

```cpp
int singleNumber(vector<int>& nums) {
    int result = 0;

    // XOR with all numbers
    for (int num : nums) {
        result ^= num;
    }

    return result;
}
```

**Why:** `a ^ a = 0`, `a ^ 0 = a`

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 2. Single Number III ⭐⭐⭐⭐⭐

**Problem:** Two numbers appear once, others twice.

```cpp
vector<int> singleNumberIII(vector<int>& nums) {
    int xorAll = 0;

    for (int num : nums) {
        xorAll ^= num;
    }

    // Get rightmost set bit (where numbers differ)
    int rightmostBit = xorAll & -xorAll;

    int num1 = 0, num2 = 0;

    // Partition into two groups
    for (int num : nums) {
        if (num & rightmostBit) {
            num1 ^= num;
        } else {
            num2 ^= num;
        }
    }

    return {num1, num2};
}
```

---

### 3. Power of Two ⭐⭐⭐⭐⭐

```cpp
bool isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}
```

---

### 4. Counting Bits ⭐⭐⭐⭐⭐

**Problem:** Count set bits in all numbers 0 to n.

```cpp
vector<int> countBits(int n) {
    vector<int> result(n + 1);

    for (int i = 0; i <= n; i++) {
        result[i] = result[i >> 1] + (i & 1);
    }

    return result;
}

// Output for n=5: [0,1,1,2,1,2]
```

**Logic:** `popcount(i) = popcount(i >> 1) + (i & 1)`

---

### 5. Missing Number ⭐⭐⭐⭐⭐

**Problem:** Find missing number in array 0 to n.

```python
def missingNumber(nums):
    result = len(nums)  # n

    for i, num in enumerate(nums):
        result ^= i ^ num

    return result
```

---

### 6. Reverse Bits ⭐⭐⭐⭐⭐

```cpp
uint32_t reverseBits(uint32_t n) {
    uint32_t result = 0;

    for (int i = 0; i < 32; i++) {
        result = (result << 1) | (n & 1);
        n >>= 1;
    }

    return result;
}
```

---

### 7. Maximum Product of Word Lengths ⭐⭐⭐⭐

**Problem:** Max product of lengths of non-overlapping words.

```cpp
int maxProduct(vector<string>& words) {
    int n = words.size();
    vector<int> mask(n);

    // Create bitmask for each word
    for (int i = 0; i < n; i++) {
        for (char c : words[i]) {
            mask[i] |= 1 << (c - 'a');
        }
    }

    int maxProd = 0;

    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if ((mask[i] & mask[j]) == 0) {
                maxProd = max(maxProd, (int)(words[i].length() * words[j].length()));
            }
        }
    }

    return maxProd;
}
```

---

### 8. Hamming Distance ⭐⭐⭐⭐

**Problem:** Count differing bits between two numbers.

```java
public int hammingDistance(int x, int y) {
    int xor = x ^ y;
    int dist = 0;

    while (xor != 0) {
        dist += xor & 1;
        xor >>= 1;
    }

    return dist;
}
```

---

### 9. Number of 1 Bits ⭐⭐⭐⭐⭐

```cpp
int hammingWeight(uint32_t n) {
    int count = 0;

    while (n) {
        count += n & 1;
        n >>= 1;
    }

    return count;
}

// Optimized: Brian Kernighan's Algorithm
int hammingWeightOptimized(uint32_t n) {
    int count = 0;

    while (n) {
        n &= (n - 1);
        count++;
    }

    return count;
}
```

---

### 10. Majority Element ⭐⭐⭐⭐

```cpp
int majorityElement(vector<int>& nums) {
    int result = 0;

    // Check each bit position (0-30)
    for (int i = 0; i < 32; i++) {
        int count = 0;

        for (int num : nums) {
            if (num & (1 << i)) {
                count++;
            }
        }

        if (count > nums.size() / 2) {
            result |= (1 << i);
        }
    }

    return result;
}
```

---

## TCS NQT Problems

### Problem 1: Swap Two Numbers ⭐⭐⭐⭐⭐

```cpp
int a = 5, b = 10;

// Without temp variable using XOR
a = a ^ b;
b = a ^ b;
a = a ^ b;

// a = 10, b = 5
```

---

### Problem 2: Find Duplicate ⭐⭐⭐⭐

```cpp
int findDuplicate(vector<int>& nums) {
    int result = 0;

    for (int num : nums) {
        result ^= num;
    }

    for (int i = 1; i < nums.size(); i++) {
        result ^= i;
    }

    return result;
}
```

---

### Problem 3: Check if number is Palindrome (Binary) ⭐⭐⭐⭐

```python
def isBinaryPalindrome(n):
    binary = bin(n)[2:]  # Remove '0b' prefix
    return binary == binary[::-1]
```

---

## Bit Manipulation Patterns

| Problem             | Technique               |
| ------------------- | ----------------------- |
| Find unique element | XOR all elements        |
| Check power of 2    | `n & (n-1) == 0`        |
| Check bit set       | `n & (1 << pos)`        |
| Count set bits      | Brian Kernighan or loop |
| Swap without temp   | XOR swaps               |
| Multiple by 2       | Left shift by 1         |
| Divide by 2         | Right shift by 1        |

---

## 💡 TCS NQT Tips

1. **XOR properties:** `a ^ a = 0`, `a ^ 0 = a`
2. **AND with (n-1)** - clears rightmost set bit
3. **Left shift** - multiply by 2
4. **Right shift** - divide by 2
5. **Brian Kernighan** - count bits efficiently
6. **Practice problems:** Single number, power of 2, bit counting
7. **Common mistakes:** Off-by-one, overflow, signed/unsigned confusion

---

## Bit Manipulation Complexity

| Operation        | Time               |
| ---------------- | ------------------ |
| Check bit        | O(1)               |
| Set/Toggle bit   | O(1)               |
| Count bits       | O(log n)           |
| Bit manipulation | O(1) per operation |

---

## Applications

1. **Flags & permissions** - Set/clear permissions
2. **Game development** - Efficient state storage
3. **Optimization** - Space-efficient data
4. **Networking** - IP addresses, masks
5. **Compression** - Store multiple booleans
6. **Cryptography** - XOR encryption basics
7. **Compiler optimizations** - Bit-level optimizations

---

**Master bit manipulation for efficient solutions!** 🔢
