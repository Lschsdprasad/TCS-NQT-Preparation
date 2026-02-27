# 🔤 Strings - Complete Guide

## Overview

Strings are one of the **most frequently asked topics** in TCS NQT. This guide covers all essential string operations, algorithms, and problem-solving patterns.

---

## 📚 Table of Contents

1. [String Basics](#string-basics)
2. [Common String Operations](#common-string-operations)
3. [String Algorithms](#string-algorithms)
4. [Pattern Matching](#pattern-matching)
5. [TCS NQT Problems](#tcs-nqt-problems)
6. [Practice Questions](#practice-questions)

---

## String Basics

### What is a String?

A **string** is a sequence of characters.

### Declaration and Initialization

**C++:**

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    // Different ways to declare
    string s1 = "Hello";
    string s2("World");
    string s3(5, 'A');  // "AAAAA"

    cout << s1 << " " << s2 << " " << s3 << endl;

    return 0;
}
```

**Java:**

```java
public class Main {
    public static void main(String[] args) {
        String s1 = "Hello";
        String s2 = new String("World");

        System.out.println(s1 + " " + s2);
    }
}
```

**Python:**

```python
s1 = "Hello"
s2 = 'World'
s3 = """Multiline
String"""

print(s1, s2)
```

---

## Common String Operations

### 1. Length ⭐⭐⭐⭐⭐

**C++:**

```cpp
string s = "Hello";
int len = s.length();  // or s.size()
cout << "Length: " << len << endl;
```

**Java:**

```java
String s = "Hello";
int len = s.length();
System.out.println("Length: " + len);
```

**Python:**

```python
s = "Hello"
length = len(s)
print(f"Length: {length}")
```

---

### 2. Access Characters ⭐⭐⭐⭐⭐

**C++:**

```cpp
string s = "Hello";
cout << s[0] << endl;     // 'H'
cout << s.at(1) << endl;  // 'e'

// Modify
s[0] = 'h';  // "hello"
```

**Java:**

```java
String s = "Hello";
char ch = s.charAt(0);  // 'H'

// Strings are immutable in Java
// Cannot modify: s.charAt(0) = 'h';  // ERROR
```

**Python:**

```python
s = "Hello"
print(s[0])   # 'H'
print(s[-1])  # 'o' (last character)

# Strings are immutable in Python
# s[0] = 'h'  # ERROR
```

---

### 3. Concatenation ⭐⭐⭐⭐⭐

**C++:**

```cpp
string s1 = "Hello";
string s2 = "World";
string s3 = s1 + " " + s2;  // "Hello World"
```

**Java:**

```java
String s1 = "Hello";
String s2 = "World";
String s3 = s1 + " " + s2;  // "Hello World"
```

**Python:**

```python
s1 = "Hello"
s2 = "World"
s3 = s1 + " " + s2  # "Hello World"
```

---

### 4. Substring ⭐⭐⭐⭐⭐

**C++:**

```cpp
string s = "Hello World";
string sub = s.substr(0, 5);  // "Hello" (start, length)
```

**Java:**

```java
String s = "Hello World";
String sub = s.substring(0, 5);  // "Hello" (start, end-exclusive)
```

**Python:**

```python
s = "Hello World"
sub = s[0:5]  # "Hello" (start:end-exclusive)
sub2 = s[:5]  # "Hello" (from beginning)
sub3 = s[6:]  # "World" (to end)
```

---

### 5. Comparison ⭐⭐⭐⭐

**C++:**

```cpp
string s1 = "Hello";
string s2 = "World";

if (s1 == s2) {  // Lexicographical comparison
    cout << "Equal" << endl;
}

// Using compare()
int result = s1.compare(s2);
// result < 0: s1 < s2
// result == 0: s1 == s2
// result > 0: s1 > s2
```

**Java:**

```java
String s1 = "Hello";
String s2 = "Hello";

if (s1.equals(s2)) {  // Content comparison
    System.out.println("Equal");
}

if (s1 == s2) {  // Reference comparison
    System.out.println("Same object");
}

int result = s1.compareTo(s2);  // Lexicographical
```

**Python:**

```python
s1 = "Hello"
s2 = "Hello"

if s1 == s2:  # Content comparison
    print("Equal")

if s1 < s2:  # Lexicographical
    print("s1 is less than s2")
```

---

### 6. Search ⭐⭐⭐⭐

**C++:**

```cpp
string s = "Hello World";

// Find substring
size_t pos = s.find("World");  // 6
if (pos != string::npos) {
    cout << "Found at: " << pos << endl;
}

// Find character
pos = s.find('o');  // 4 (first occurrence)
```

**Java:**

```java
String s = "Hello World";

// Find substring
int pos = s.indexOf("World");  // 6
if (pos != -1) {
    System.out.println("Found at: " + pos);
}

// Contains
boolean contains = s.contains("World");  // true
```

**Python:**

```python
s = "Hello World"

# Find substring
pos = s.find("World")  # 6 (returns -1 if not found)

# Check if contains
if "World" in s:
    print("Contains 'World'")
```

---

### 7. Split ⭐⭐⭐⭐

**C++ (using stringstream):**

```cpp
#include <sstream>
#include <vector>

string s = "apple banana orange";
stringstream ss(s);
string word;
vector<string> words;

while (ss >> word) {
    words.push_back(word);
}
```

**Java:**

```java
String s = "apple,banana,orange";
String[] arr = s.split(",");  // Split by comma

for (String fruit : arr) {
    System.out.println(fruit);
}
```

**Python:**

```python
s = "apple banana orange"
words = s.split()  # Split by whitespace

s2 = "apple,banana,orange"
fruits = s2.split(",")  # Split by comma
```

---

## String Algorithms

### 1. Reverse a String ⭐⭐⭐⭐⭐

**Problem:** Reverse the given string.

**Input:** `"Hello"`  
**Output:** `"olleH"`

**Solution (C++):**

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

string reverseString(string s) {
    reverse(s.begin(), s.end());
    return s;
}

// Manual approach
string reverseManual(string s) {
    int left = 0, right = s.length() - 1;

    while (left < right) {
        swap(s[left], s[right]);
        left++;
        right--;
    }

    return s;
}

int main() {
    string s = "Hello";
    cout << reverseString(s) << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 2. Check Palindrome ⭐⭐⭐⭐⭐

**Problem:** Check if string is palindrome.

**Input:** `"racecar"`  
**Output:** `True`

**Solution (Python):**

```python
def isPalindrome(s):
    left, right = 0, len(s) - 1

    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1

    return True

# Alternative (Pythonic)
def isPalindromePythonic(s):
    return s == s[::-1]

s = "racecar"
print(isPalindrome(s))  # True
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 3. Anagram Check ⭐⭐⭐⭐⭐

**Problem:** Check if two strings are anagrams.

**Input:** `"listen"`, `"silent"`  
**Output:** `True`

**Solution (C++):**

```cpp
#include <iostream>
#include <algorithm>
using namespace std;

bool areAnagrams(string s1, string s2) {
    if (s1.length() != s2.length()) {
        return false;
    }

    // Sort both strings
    sort(s1.begin(), s1.end());
    sort(s2.begin(), s2.end());

    return s1 == s2;
}

// Frequency count approach (O(n) without sorting)
bool areAnagramsCount(string s1, string s2) {
    if (s1.length() != s2.length()) {
        return false;
    }

    int count[256] = {0};

    for (int i = 0; i < s1.length(); i++) {
        count[s1[i]]++;
        count[s2[i]]--;
    }

    for (int i = 0; i < 256; i++) {
        if (count[i] != 0) {
            return false;
        }
    }

    return true;
}

int main() {
    string s1 = "listen";
    string s2 = "silent";

    cout << (areAnagrams(s1, s2) ? "Anagrams" : "Not Anagrams") << endl;

    return 0;
}
```

**Time Complexity:** O(n log n) with sorting, O(n) with counting  
**Space Complexity:** O(1)

---

### 4. Count Vowels and Consonants ⭐⭐⭐⭐

**Solution (Java):**

```java
public class CountChars {
    static void countVowelsConsonants(String s) {
        s = s.toLowerCase();
        int vowels = 0, consonants = 0;

        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);

            if (ch >= 'a' && ch <= 'z') {
                if (ch == 'a' || ch == 'e' || ch == 'i' ||
                    ch == 'o' || ch == 'u') {
                    vowels++;
                } else {
                    consonants++;
                }
            }
        }

        System.out.println("Vowels: " + vowels);
        System.out.println("Consonants: " + consonants);
    }

    public static void main(String[] args) {
        countVowelsConsonants("Hello World");
    }
}
```

---

### 5. Remove Duplicates ⭐⭐⭐⭐

**Problem:** Remove duplicate characters.

**Input:** `"programming"`  
**Output:** `"progamin"`

**Solution (Python):**

```python
def removeDuplicates(s):
    seen = set()
    result = []

    for char in s:
        if char not in seen:
            seen.add(char)
            result.append(char)

    return ''.join(result)

# Using dictionary to maintain order (Python 3.7+)
def removeDuplicatesDict(s):
    return ''.join(dict.fromkeys(s))

s = "programming"
print(removeDuplicates(s))  # "progamin"
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

### 6. First Non-Repeating Character ⭐⭐⭐⭐

**Problem:** Find first character that appears only once.

**Input:** `"leetcode"`  
**Output:** `'l'`

**Solution (C++):**

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

char firstNonRepeating(string s) {
    unordered_map<char, int> freq;

    // Count frequencies
    for (char c : s) {
        freq[c]++;
    }

    // Find first with frequency 1
    for (char c : s) {
        if (freq[c] == 1) {
            return c;
        }
    }

    return '_';  // No non-repeating character
}

int main() {
    string s = "leetcode";
    char result = firstNonRepeating(s);

    if (result != '_') {
        cout << "First non-repeating: " << result << endl;
    } else {
        cout << "No non-repeating character" << endl;
    }

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(k) where k = unique characters

---

### 7. Longest Substring Without Repeating Characters ⭐⭐⭐⭐

**Problem:** Find length of longest substring without repeating characters.

**Input:** `"abcabcbb"`  
**Output:** `3` ("abc")

**Solution (Java):**

```java
import java.util.HashSet;

public class LongestSubstring {
    static int lengthOfLongestSubstring(String s) {
        HashSet<Character> set = new HashSet<>();
        int left = 0, maxLen = 0;

        for (int right = 0; right < s.length(); right++) {
            // Remove characters until no duplicate
            while (set.contains(s.charAt(right))) {
                set.remove(s.charAt(left));
                left++;
            }

            set.add(s.charAt(right));
            maxLen = Math.max(maxLen, right - left + 1);
        }

        return maxLen;
    }

    public static void main(String[] args) {
        String s = "abcabcbb";
        System.out.println("Length: " + lengthOfLongestSubstring(s));
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(min(n, m)) where m = charset size

**Technique:** Sliding Window

---

## Pattern Matching

### 1. Naive Pattern Matching ⭐⭐⭐⭐

**Problem:** Find if pattern exists in text.

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

bool naiveSearch(string text, string pattern) {
    int n = text.length();
    int m = pattern.length();

    for (int i = 0; i <= n - m; i++) {
        int j;

        // Check if pattern matches at position i
        for (j = 0; j < m; j++) {
            if (text[i + j] != pattern[j]) {
                break;
            }
        }

        if (j == m) {  // Pattern found
            cout << "Pattern found at index " << i << endl;
            return true;
        }
    }

    return false;
}

int main() {
    string text = "AABAACAADAABAABA";
    string pattern = "AABA";

    naiveSearch(text, pattern);

    return 0;
}
```

**Time Complexity:** O(n × m)  
**Space Complexity:** O(1)

---

### 2. KMP Algorithm (Advanced) ⭐⭐⭐

**Concept:** Avoid redundant comparisons using prefix table.

**Solution (Python):**

```python
def computeLPS(pattern):
    """Compute Longest Prefix Suffix array"""
    m = len(pattern)
    lps = [0] * m
    length = 0
    i = 1

    while i < m:
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        else:
            if length != 0:
                length = lps[length - 1]
            else:
                lps[i] = 0
                i += 1

    return lps

def KMPSearch(text, pattern):
    n = len(text)
    m = len(pattern)

    lps = computeLPS(pattern)

    i = 0  # Index for text
    j = 0  # Index for pattern

    while i < n:
        if pattern[j] == text[i]:
            i += 1
            j += 1

        if j == m:
            print(f"Pattern found at index {i - j}")
            j = lps[j - 1]
        elif i < n and pattern[j] != text[i]:
            if j != 0:
                j = lps[j - 1]
            else:
                i += 1

text = "AABAACAADAABAABA"
pattern = "AABA"
KMPSearch(text, pattern)
```

**Time Complexity:** O(n + m)  
**Space Complexity:** O(m)

---

## TCS NQT Problems

### Problem 1: Reverse Words in String ⭐⭐⭐⭐⭐

**Input:** `"Hello World"`  
**Output:** `"World Hello"`

**Solution (C++):**

```cpp
#include <iostream>
#include <sstream>
#include <vector>
#include <algorithm>
using namespace std;

string reverseWords(string s) {
    vector<string> words;
    stringstream ss(s);
    string word;

    // Extract words
    while (ss >> word) {
        words.push_back(word);
    }

    // Reverse vector
    reverse(words.begin(), words.end());

    // Join words
    string result = "";
    for (int i = 0; i < words.size(); i++) {
        result += words[i];
        if (i != words.size() - 1) {
            result += " ";
        }
    }

    return result;
}

int main() {
    string s = "Hello World from TCS";
    cout << reverseWords(s) << endl;

    return 0;
}
```

---

### Problem 2: Check Rotation ⭐⭐⭐⭐

**Problem:** Check if s2 is rotation of s1.

**Input:** `s1 = "abcde"`, `s2 = "cdeab"`  
**Output:** `True`

**Solution (Python):**

```python
def isRotation(s1, s2):
    if len(s1) != len(s2):
        return False

    # Concatenate s1 with itself
    temp = s1 + s1

    # Check if s2 is substring of temp
    return s2 in temp

s1 = "abcde"
s2 = "cdeab"
print(isRotation(s1, s2))  # True
```

**Trick:** If s2 is rotation of s1, then s2 will be substring of s1+s1.

---

## Advanced String Concepts

### 1. Rolling Hash

Use polynomial hash for substring compare and repeated substring problems.

### 2. Prefix Function / LPS

KMP preprocessing helps linear-time pattern matching.

### 3. Palindrome Expansion and DP

Center-expansion is practical; DP is useful when counting/partitioning.

### 4. Trie + String Queries

Useful for prefix dictionary, autocomplete, and word-break optimizations.

---

## 20 Practice Problems with Solution Direction

### **Level 1: Basic (1-5)**

1. **Valid Palindrome** — two pointers after normalization; O(n), O(1)
2. **Reverse String** — in-place swap; O(n), O(1)
3. **Implement `strStr()`** — naive/KMP; O(nm) or O(n+m)
4. **Anagram Check** — frequency count; O(n), O(1)
5. **First Unique Character** — count + first scan; O(n), O(1)

### **Level 2: Intermediate (6-13)**

6. **Longest Substring Without Repeating** — sliding window; O(n), O(charset)
7. **Longest Palindromic Substring** — center expand; O(n²), O(1)
8. **Group Anagrams** — sorted key or char-count key; O(nk log k)
9. **Minimum Window Substring** — formed/required map; O(n), O(charset)
10. **String Compression** — two pointers write-run; O(n), O(1)
11. **Decode String** — stack for nested repeat; O(n), O(n)
12. **Partition Labels** — last occurrence ranges; O(n), O(1)
13. **Check Inclusion (Permutation in String)** — fixed window freq; O(n), O(1)

### **Level 3: Advanced (14-20)**

14. **KMP Pattern Matching** — LPS + linear scan; O(n+m), O(m)
15. **Z-Algorithm Matching** — pattern + separator + text; O(n+m), O(n+m)
16. **Rabin-Karp** — rolling hash with collision check; average O(n+m)
17. **Palindrome Partitioning II** — DP min cuts; O(n²), O(n²)
18. **Word Break I/II** — DP + trie/backtracking; O(n²) typical
19. **Edit Distance** — classic 2D DP; O(nm), O(nm)
20. **Longest Common Subsequence** — DP; O(nm), O(nm)

For interviews, explain immutability costs in Java/Python and prefer builders/lists where needed.

---

## 💡 TCS NQT Tips

1. Master two-pointer and sliding-window templates for strings.
2. Use frequency arrays for lowercase-only constraints.
3. Mention `O(n²)` vs `O(n)` trade-offs clearly.
4. Check edge cases: empty, unicode/space, repeated chars.
5. For pattern match questions, discuss KMP once even if coding naive.

---

## Time Complexity Cheat Sheet

| Operation        | Complexity            |
| ---------------- | --------------------- |
| Access character | O(1)                  |
| Concatenation    | O(n)                  |
| Substring        | O(m) where m = length |
| Comparison       | O(n)                  |
| Search (naive)   | O(n × m)              |
| Search (KMP)     | O(n + m)              |
| Reverse          | O(n)                  |
| Sort             | O(n log n)            |

---

**Master strings for TCS NQT success!** 🚀
