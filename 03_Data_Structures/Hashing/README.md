# #️⃣ Hashing - Complete Guide

## Overview

**Hashing** is a technique to store and retrieve data in **O(1)** average time using a hash function.

**Key Components:**

- **Hash Function:** Converts key to index
- **Hash Table:** Array to store data
- **Collision:** Two keys map to same index

---

## 📚 Hash Function

### Properties of Good Hash Function:

1. **Deterministic:** Same key → same hash
2. **Uniform distribution:** Minimizes collisions
3. **Fast to compute:** O(1)
4. **Minimize clustering:** Spread keys evenly

### Common Hash Functions:

```cpp
// Division method
int hash(int key, int tableSize) {
    return key % tableSize;
}

// Multiplication method
int hashMultiply(int key, int tableSize) {
    double A = 0.6180339887;  // (sqrt(5) - 1) / 2
    double fractional = key * A - floor(key * A);
    return floor(tableSize * fractional);
}

// String hashing
int hashString(string str, int tableSize) {
    int hash = 0;
    for (char c : str) {
        hash = (hash * 31 + c) % tableSize;
    }
    return hash;
}
```

---

## Collision Handling

### 1. Chaining (Separate Chaining) ⭐⭐⭐⭐⭐

**Each index stores a linked list**

```cpp
#include <iostream>
#include <vector>
#include <list>
using namespace std;

class HashMapChaining {
private:
    int buckets;
    vector<list<pair<int, int>>> table;

    int hash(int key) {
        return key % buckets;
    }

public:
    HashMapChaining(int size) : buckets(size) {
        table.resize(buckets);
    }

    void insert(int key, int value) {
        int index = hash(key);

        // Update if key exists
        for (auto& pair : table[index]) {
            if (pair.first == key) {
                pair.second = value;
                return;
            }
        }

        // Insert new key
        table[index].push_back({key, value});
    }

    int search(int key) {
        int index = hash(key);

        for (auto& pair : table[index]) {
            if (pair.first == key) {
                return pair.second;
            }
        }

        return -1;  // Not found
    }

    void remove(int key) {
        int index = hash(key);

        table[index].remove_if([key](pair<int, int>& p) {
            return p.first == key;
        });
    }

    void display() {
        for (int i = 0; i < buckets; i++) {
            cout << i << ": ";
            for (auto& pair : table[i]) {
                cout << "[" << pair.first << ":" << pair.second << "] -> ";
            }
            cout << "NULL" << endl;
        }
    }
};

int main() {
    HashMapChaining map(7);

    map.insert(10, 100);
    map.insert(20, 200);
    map.insert(15, 150);
    map.insert(7, 70);

    map.display();

    cout << "Search 15: " << map.search(15) << endl;

    return 0;
}
```

**Advantages:**

- Simple implementation
- No clustering
- Deletion easy

**Disadvantages:**

- Extra space for pointers
- Cache performance

**Time Complexity:**

- Average: O(1)
- Worst: O(n) - all in one chain

---

### 2. Open Addressing ⭐⭐⭐⭐⭐

**Find another slot if collision occurs**

#### Linear Probing

```cpp
class HashMapLinearProbing {
private:
    int capacity;
    vector<int> keys;
    vector<int> values;
    vector<bool> occupied;

    int hash(int key) {
        return key % capacity;
    }

public:
    HashMapLinearProbing(int size) : capacity(size) {
        keys.resize(capacity);
        values.resize(capacity);
        occupied.resize(capacity, false);
    }

    void insert(int key, int value) {
        int index = hash(key);
        int originalIndex = index;

        while (occupied[index]) {
            if (keys[index] == key) {
                values[index] = value;  // Update
                return;
            }

            index = (index + 1) % capacity;  // Linear probing

            if (index == originalIndex) {
                cout << "Table full!" << endl;
                return;
            }
        }

        keys[index] = key;
        values[index] = value;
        occupied[index] = true;
    }

    int search(int key) {
        int index = hash(key);
        int originalIndex = index;

        while (occupied[index]) {
            if (keys[index] == key) {
                return values[index];
            }

            index = (index + 1) % capacity;

            if (index == originalIndex) {
                break;
            }
        }

        return -1;  // Not found
    }

    void display() {
        for (int i = 0; i < capacity; i++) {
            if (occupied[i]) {
                cout << i << ": [" << keys[i] << ":" << values[i] << "]" << endl;
            } else {
                cout << i << ": EMPTY" << endl;
            }
        }
    }
};
```

**Probe sequence:** h(k), h(k)+1, h(k)+2, ...

**Problem:** Primary clustering

---

#### Quadratic Probing

```cpp
int index = (hash(key) + i*i) % capacity;
```

**Probe sequence:** h(k), h(k)+1², h(k)+2², ...

**Advantage:** Reduces primary clustering

---

#### Double Hashing

```cpp
int index = (hash1(key) + i * hash2(key)) % capacity;
```

**Uses two hash functions**

**Advantage:** Minimizes clustering

---

## Hash Map vs Hash Set

### Hash Map (unordered_map)

```cpp
#include <unordered_map>

unordered_map<int, string> map;

map[1] = "One";
map[2] = "Two";

cout << map[1] << endl;  // "One"

if (map.find(3) != map.end()) {
    cout << "Found" << endl;
}

map.erase(1);
```

### Hash Set (unordered_set)

```cpp
#include <unordered_set>

unordered_set<int> set;

set.insert(10);
set.insert(20);
set.insert(10);  // Duplicate ignored

if (set.count(10)) {
    cout << "10 exists" << endl;
}

set.erase(10);
```

---

## Classic Problems

### 1. Two Sum ⭐⭐⭐⭐⭐

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> map;

    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];

        if (map.find(complement) != map.end()) {
            return {map[complement], i};
        }

        map[nums[i]] = i;
    }

    return {};
}
```

**Time:** O(n), **Space:** O(n)

---

### 2. First Non-Repeating Character ⭐⭐⭐⭐⭐

```python
def firstUniqChar(s):
    freq = {}

    # Count frequencies
    for char in s:
        freq[char] = freq.get(char, 0) + 1

    # Find first with count 1
    for i, char in enumerate(s):
        if freq[char] == 1:
            return i

    return -1
```

---

### 3. Group Anagrams ⭐⭐⭐⭐⭐

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> map;

    for (string& str : strs) {
        string key = str;
        sort(key.begin(), key.end());
        map[key].push_back(str);
    }

    vector<vector<string>> result;

    for (auto& pair : map) {
        result.push_back(pair.second);
    }

    return result;
}
```

---

### 4. Longest Substring Without Repeating ⭐⭐⭐⭐⭐

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> map = new HashMap<>();
    int maxLen = 0;
    int left = 0;

    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);

        if (map.containsKey(c)) {
            left = Math.max(left, map.get(c) + 1);
        }

        map.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }

    return maxLen;
}
```

---

### 5. Contains Duplicate ⭐⭐⭐⭐⭐

```cpp
bool containsDuplicate(vector<int>& nums) {
    unordered_set<int> seen;

    for (int num : nums) {
        if (seen.count(num)) {
            return true;
        }
        seen.insert(num);
    }

    return false;
}
```

---

### 6. Valid Anagram ⭐⭐⭐⭐⭐

```python
def isAnagram(s, t):
    if len(s) != len(t):
        return False

    count = {}

    for char in s:
        count[char] = count.get(char, 0) + 1

    for char in t:
        if char not in count:
            return False
        count[char] -= 1
        if count[char] < 0:
            return False

    return True
```

---

### 7. Top K Frequent Elements ⭐⭐⭐⭐⭐

```cpp
vector<int> topKFrequent(vector<int>& nums, int k) {
    unordered_map<int, int> freq;

    for (int num : nums) {
        freq[num]++;
    }

    // Use bucket sort
    vector<vector<int>> bucket(nums.size() + 1);

    for (auto& pair : freq) {
        bucket[pair.second].push_back(pair.first);
    }

    vector<int> result;

    for (int i = bucket.size() - 1; i >= 0 && result.size() < k; i--) {
        result.insert(result.end(), bucket[i].begin(), bucket[i].end());
    }

    return result;
}
```

---

### 8. Subarray Sum Equals K ⭐⭐⭐⭐⭐

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> prefixSum;
    prefixSum[0] = 1;

    int sum = 0, count = 0;

    for (int num : nums) {
        sum += num;

        if (prefixSum.find(sum - k) != prefixSum.end()) {
            count += prefixSum[sum - k];
        }

        prefixSum[sum]++;
    }

    return count;
}
```

---

## TCS NQT Problems

### Problem 1: Frequency of Elements ⭐⭐⭐⭐⭐

```cpp
void frequencyCount(vector<int>& arr) {
    unordered_map<int, int> freq;

    for (int num : arr) {
        freq[num]++;
    }

    for (auto& pair : freq) {
        cout << pair.first << " -> " << pair.second << endl;
    }
}
```

---

### Problem 2: Find Duplicate in Array ⭐⭐⭐⭐⭐

```python
def findDuplicates(nums):
    seen = set()
    duplicates = []

    for num in nums:
        if num in seen:
            duplicates.append(num)
        else:
            seen.add(num)

    return duplicates
```

---

### Problem 3: Longest Consecutive Sequence ⭐⭐⭐⭐⭐

```cpp
int longestConsecutive(vector<int>& nums) {
    unordered_set<int> numSet(nums.begin(), nums.end());
    int maxLen = 0;

    for (int num : nums) {
        // Check if start of sequence
        if (numSet.find(num - 1) == numSet.end()) {
            int currentNum = num;
            int currentLen = 1;

            while (numSet.find(currentNum + 1) != numSet.end()) {
                currentNum++;
                currentLen++;
            }

            maxLen = max(maxLen, currentLen);
        }
    }

    return maxLen;
}
```

---

## Load Factor

```
Load Factor (α) = Number of elements / Table size

α < 0.5  → Good performance
α > 0.75 → Consider rehashing
```

### Rehashing

```cpp
void rehash() {
    int oldCapacity = capacity;
    capacity *= 2;

    vector<int> oldKeys = keys;
    vector<int> oldValues = values;
    vector<bool> oldOccupied = occupied;

    // Clear and resize
    keys.clear();
    values.clear();
    occupied.clear();
    keys.resize(capacity);
    values.resize(capacity);
    occupied.resize(capacity, false);

    // Reinsert all elements
    for (int i = 0; i < oldCapacity; i++) {
        if (oldOccupied[i]) {
            insert(oldKeys[i], oldValues[i]);
        }
    }
}
```

## Advanced Hashing Concepts

### 1. Cuckoo Hashing

```cpp
class CuckooHash {
private:
    static const int size = 11;
    int table1[size], table2[size];

    int hash1(int x) { return x % size; }
    int hash2(int x) { return (x / size) % size; }

public:
    CuckooHash() {
        fill(table1, table1+size, -1);
        fill(table2, table2+size, -1);
    }

    void insert(int x) {
        int idx1 = hash1(x);

        if (table1[idx1] == -1) {
            table1[idx1] = x;
            return;
        }

        int temp = table1[idx1];
        table1[idx1] = x;
        x = temp;

        int idx2 = hash2(x);
        if (table2[idx2] == -1) {
            table2[idx2] = x;
            return;
        }

        temp = table2[idx2];
        table2[idx2] = x;
        // Note: Real implementation needs cycle detection
    }

    bool search(int x) {
        return table1[hash1(x)] == x || table2[hash2(x)] == x;
    }
};
```

### 2. Double Hashing (Quadratic Probing)

```cpp
class DoubleHashTable {
private:
    vector<int> table;
    int capacity;

    int hash1(int x) { return x % capacity; }
    int hash2(int x) { return 1 + (x % (capacity - 1)); }

public:
    DoubleHashTable(int size) : capacity(size) {
        table.resize(size, -1);
    }

    void insert(int x) {
        int idx = hash1(x);
        int step = hash2(x);
        int count = 0;

        while (table[idx] != -1 && count < capacity) {
            idx = (idx + step) % capacity;
            count++;
        }

        if (count < capacity) {
            table[idx] = x;
        }
    }

    bool search(int x) {
        int idx = hash1(x);
        int step = hash2(x);
        int count = 0;

        while (table[idx] != -1 && count < capacity) {
            if (table[idx] == x) return true;
            idx = (idx + step) % capacity;
            count++;
        }

        return false;
    }
};
```

### 3. Bloom Filter (Probabilistic)

```cpp
class BloomFilter {
private:
    vector<bool> bits;
    int size;
    vector<int> seeds = {7, 11, 13, 17, 19};

    int hash(string str, int seed) {
        int h = 0;
        for (char c : str) {
            h = (h * seed + c) % size;
        }
        return h;
    }

public:
    BloomFilter(int sz) : size(sz) {
        bits.resize(size, false);
    }

    void add(string str) {
        for (int seed : seeds) {
            int idx = hash(str, seed);
            bits[idx] = true;
        }
    }

    bool mightContain(string str) {
        for (int seed : seeds) {
            int idx = hash(str, seed);
            if (!bits[idx]) return false;
        }
        return true;  // Might exist
    }
};
```

### 4. Power of Hash Tables

```cpp
// Perfect hashing for known static set
class PerfectHash {
private:
    vector<vector<pair<int,int>>> table;
    vector<int> primes;

public:
    PerfectHash(vector<int>& keys) {
        table.resize(keys.size());

        // Two-level hashing
        unordered_map<int, vector<int>> chains;
        for (int k : keys) {
            chains[k % keys.size()].push_back(k);
        }

        for (auto& [idx, chain] : chains) {
            int secondTableSize = chain.size() * chain.size();
            vector<pair<int,int>> secondTable(secondTableSize);

            // Collision-free secondary table
            for (int k : chain) {
                int pos = (k * 2 + idx) % secondTableSize;
                secondTable[pos] = {k, idx};
            }

            // Store secondary hash function parameters
        }
    }

    bool search(int x) {
        // Two-level lookup
        return false;
    }
};
```

---

## 20 Practice Problems with Solutions

### **Level 1: Basic (Problems 1-5)**

#### Problem 1: Two Sum ⭐⭐⭐⭐

```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> m;

    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];

        if (m.find(complement) != m.end()) {
            return {m[complement], i};
        }

        m[nums[i]] = i;
    }

    return {};
}

// Time: O(n), Space: O(n)
```

---

#### Problem 2: Valid Anagram ⭐⭐⭐⭐

```cpp
bool isAnagram(string s, string t) {
    if (s.length() != t.length()) return false;

    unordered_map<char, int> m;

    for (char c : s) {
        m[c]++;
    }

    for (char c : t) {
        if (m.find(c) == m.end() || m[c] == 0) {
            return false;
        }
        m[c]--;
    }

    return true;
}

// Time: O(n), Space: O(1) - max 26 chars
```

---

#### Problem 3: Contains Duplicate ⭐⭐⭐⭐

```cpp
bool containsDuplicate(vector<int>& nums) {
    unordered_set<int> seen;

    for (int num : nums) {
        if (seen.count(num)) {
            return true;
        }
        seen.insert(num);
    }

    return false;
}

// Time: O(n), Space: O(n)
```

---

#### Problem 4: Happy Number ⭐⭐⭐⭐

```cpp
bool isHappy(int n) {
    unordered_set<int> seen;

    while (n != 1 && seen.find(n) == seen.end()) {
        seen.insert(n);

        int sum = 0;
        while (n > 0) {
            int digit = n % 10;
            sum += digit * digit;
            n /= 10;
        }

        n = sum;
    }

    return n == 1;
}

// Time: O(log n), Space: O(1)
```

---

#### Problem 5: Majority Element ⭐⭐⭐⭐

```cpp
int majorityElement(vector<int>& nums) {
    unordered_map<int, int> m;
    int n = nums.size();

    for (int num : nums) {
        m[num]++;
        if (m[num] > n/2) {
            return num;
        }
    }

    return -1;
}

// Time: O(n), Space: O(n)
```

---

### **Level 2: Intermediate (Problems 6-13)**

#### Problem 6: Group Anagrams ⭐⭐⭐⭐⭐

```cpp
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, vector<string>> m;

    for (string s : strs) {
        string sorted_s = s;
        sort(sorted_s.begin(), sorted_s.end());

        m[sorted_s].push_back(s);
    }

    vector<vector<string>> result;
    for (auto& p : m) {
        result.push_back(p.second);
    }

    return result;
}

// Time: O(n * k log k), Space: O(n*k)
```

---

#### Problem 7: Longest Substring Without Repeating ⭐⭐⭐⭐⭐

```cpp
int lengthOfLongestSubstring(string s) {
    unordered_map<char, int> m;
    int maxLen = 0, left = 0;

    for (int right = 0; right < s.length(); right++) {
        if (m.count(s[right]) && m[s[right]] >= left) {
            left = m[s[right]] + 1;
        }

        m[s[right]] = right;
        maxLen = max(maxLen, right - left + 1);
    }

    return maxLen;
}

// Time: O(n), Space: O(min(n, 26))
```

---

#### Problem 8: Isomorphic Strings ⭐⭐⭐⭐

```cpp
bool isIsomorphic(string s, string t) {
    if (s.length() != t.length()) return false;

    unordered_map<char, char> m1, m2;

    for (int i = 0; i < s.length(); i++) {
        char c1 = s[i], c2 = t[i];

        if (m1.count(c1)) {
            if (m1[c1] != c2) return false;
        } else {
            m1[c1] = c2;
        }

        if (m2.count(c2)) {
            if (m2[c2] != c1) return false;
        } else {
            m2[c2] = c1;
        }
    }

    return true;
}

// Time: O(n), Space: O(1) - max 256 chars
```

---

#### Problem 9: Word Pattern ⭐⭐⭐⭐

```cpp
bool wordPattern(string pattern, string s) {
    vector<string> words;
    stringstream ss(s);
    string word;

    while (ss >> word) {
        words.push_back(word);
    }

    if (pattern.length() != words.size()) return false;

    unordered_map<char, string> m1;
    unordered_map<string, char> m2;

    for (int i = 0; i < pattern.length(); i++) {
        char c = pattern[i];

        if (m1.count(c)) {
            if (m1[c] != words[i]) return false;
        } else {
            m1[c] = words[i];
        }

        if (m2.count(words[i])) {
            if (m2[words[i]] != c) return false;
        } else {
            m2[words[i]] = c;
        }
    }

    return true;
}

// Time: O(n), Space: O(n)
```

---

#### Problem 10: First Unique Character ⭐⭐⭐⭐

```cpp
int firstUniqChar(string s) {
    unordered_map<char, int> m;

    for (char c : s) {
        m[c]++;
    }

    for (int i = 0; i < s.length(); i++) {
        if (m[s[i]] == 1) {
            return i;
        }
    }

    return -1;
}

// Time: O(n), Space: O(1)
```

---

#### Problem 11: Ransom Note ⭐⭐⭐⭐

```cpp
bool canConstruct(string ransomNote, string magazine) {
    unordered_map<char, int> m;

    for (char c : magazine) {
        m[c]++;
    }

    for (char c : ransomNote) {
        if (m[c] == 0) return false;
        m[c]--;
    }

    return true;
}

// Time: O(n), Space: O(1)
```

---

#### Problem 12: Intersection of Two Arrays ⭐⭐⭐⭐

```cpp
vector<int> intersection(vector<int>& nums1, vector<int>& nums2) {
    unordered_set<int> set1(nums1.begin(), nums1.end());
    vector<int> result;

    for (int num : nums2) {
        if (set1.count(num)) {
            result.push_back(num);
            set1.erase(num);
        }
    }

    return result;
}

// Time: O(m+n), Space: O(min(m,n))
```

---

#### Problem 13: Happy Number Detector ⭐⭐⭐⭐⭐

```cpp
bool isHappy(int n) {
    auto sumOfSquares = [](int x) {
        int sum = 0;
        while (x > 0) {
            int digit = x % 10;
            sum += digit * digit;
            x /= 10;
        }
        return sum;
    };

    unordered_set<int> seen;
    while (n != 1 && !seen.count(n)) {
        seen.insert(n);
        n = sumOfSquares(n);
    }

    return n == 1;
}

// Time: O(log n), Space: O(1)
```

---

### **Level 3: Advanced (Problems 14-20)**

#### Problem 14: LRU Cache ⭐⭐⭐⭐⭐

```cpp
class LRUCache {
private:
    unordered_map<int, pair<int,list<int>::iterator>> m;
    list<int> lru;  // Most recent at back
    int capacity;

public:
    LRUCache(int cap) : capacity(cap) {}

    int get(int key) {
        if (!m.count(key)) return -1;

        lru.erase(m[key].second);
        lru.push_back(key);
        m[key].second = prev(lru.end());

        return m[key].first;
    }

    void put(int key, int value) {
        if (m.count(key)) {
            lru.erase(m[key].second);
        } else if (m.size() == capacity) {
            int evict = lru.front();
            lru.pop_front();
            m.erase(evict);
        }

        lru.push_back(key);
        m[key] = {value, prev(lru.end())};
    }
};

// Time: O(1) for get/put, Space: O(capacity)
```

---

#### Problem 15: SubArray Sum Equals K ⭐⭐⭐⭐⭐

```cpp
int subarraySum(vector<int>& nums, int k) {
    unordered_map<int, int> prefixSum;
    prefixSum[0] = 1;

    int count = 0, sum = 0;

    for (int num : nums) {
        sum += num;

        if (prefixSum.count(sum - k)) {
            count += prefixSum[sum - k];
        }

        prefixSum[sum]++;
    }

    return count;
}

// Time: O(n), Space: O(n)
```

---

#### Problem 16: Copy List with Random Pointer ⭐⭐⭐⭐⭐

```cpp
struct Node {
    int val;
    Node* next;
    Node* random;
    Node(int _val) : val(_val), next(NULL), random(NULL) {}
};

Node* copyRandomList(Node* head) {
    if (!head) return NULL;

    unordered_map<Node*, Node*> oldToNew;
    Node* curr = head;

    while (curr) {
        oldToNew[curr] = new Node(curr->val);
        curr = curr->next;
    }

    curr = head;
    while (curr) {
        if (curr->next) {
            oldToNew[curr]->next = oldToNew[curr->next];
        }
        if (curr->random) {
            oldToNew[curr]->random = oldToNew[curr->random];
        }
        curr = curr->next;
    }

    return oldToNew[head];
}

// Time: O(n), Space: O(n)
```

---

#### Problem 17: Most Common Words ⭐⭐⭐⭐

```cpp
vector<string> topKFrequent(vector<string>& words, int k) {
    unordered_map<string, int> freq;

    for (string& word : words) {
        freq[word]++;
    }

    priority_queue<pair<int,string>> pq;

    for (auto& p : freq) {
        pq.push({p.second, p.first});
    }

    vector<string> result;
    while (result.size() < k) {
        result.push_back(pq.top().second);
        pq.pop();
    }

    return result;
}

// Time: O(n log k), Space: O(n)
```

---

#### Problem 18: Minimum Index Sum of Two Lists ⭐⭐⭐⭐

```cpp
vector<string> findRestaunt(vector<string>& list1, vector<string>& list2) {
    unordered_map<string, int> m1;

    for (int i = 0; i < list1.size(); i++) {
        m1[list1[i]] = i;
    }

    int minSum = INT_MAX;
    vector<string> result;

    for (int i = 0; i < list2.size(); i++) {
        if (m1.count(list2[i])) {
            int sum = i + m1[list2[i]];

            if (sum < minSum) {
                minSum = sum;
                result.clear();
                result.push_back(list2[i]);
            } else if (sum == minSum) {
                result.push_back(list2[i]);
            }
        }
    }

    return result;
}

// Time: O(m+n), Space: O(m)
```

---

#### Problem 19: All Occurrences of Anagrams ⭐⭐⭐⭐⭐

```cpp
vector<int> findAnagrams(string s, string p) {
    if (p.length() > s.length()) return {};

    unordered_map<char, int> pFreq, sFreq;

    for (char c : p) {
        pFreq[c]++;
    }

    vector<int> result;
    int needed = pFreq.size(), formed = 0;

    for (int right = 0; right < s.length(); right++) {
        char c = s[right];
        sFreq[c]++;

        if (pFreq.count(c) && sFreq[c] == pFreq[c]) {
            formed++;
        }

        int left = right - p.length() + 1;
        if (left >= 0) {
            if (pFreq.count(s[left]) && sFreq[s[left]] == pFreq[s[left]]) {
                formed--;
            }
            sFreq[s[left]]--;
        }

        if (formed == needed) {
            result.push_back(left + 1);
        }
    }

    return result;
}

// Time: O(n), Space: O(1)
```

---

#### Problem 20: Encode & Decode TinyURL ⭐⭐⭐⭐⭐

```cpp
class Solution {
private:
    unordered_map<string, string> urlMap;
    unordered_map<string, string> codeMap;
    string chars = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    int counter = 0;

    string generateCode() {
        string code;
        int num = counter++;

        while (num > 0) {
            code = chars[num % 62] + code;
            num /= 62;
        }

        return code.empty() ? "0" : code;
    }

public:
    string encode(string longUrl) {
        if (codeMap.count(longUrl)) {
            return "http://tinyurl.com/" + codeMap[longUrl];
        }

        string code = generateCode();
        urlMap[code] = longUrl;
        codeMap[longUrl] = code;

        return "http://tinyurl.com/" + code;
    }

    string decode(string shortUrl) {
        int pos = shortUrl.rfind('/');
        string code = shortUrl.substr(pos + 1);

        return urlMap[code];
    }
};

// Time: O(1) for encode/decode, Space: O(n)
```

---

## Chaining vs Open Addressing

| Feature        | Chaining           | Open Addressing |
| -------------- | ------------------ | --------------- |
| Implementation | Linked lists       | Array only      |
| Memory         | Extra for pointers | Contiguous      |
| Cache          | Poor               | Better          |
| Load factor    | Can exceed 1       | Must be < 1     |
| Deletion       | Easy               | Complex         |

---

## 💡 TCS NQT Tips

1. **Hash map** for frequency counting
2. **Hash set** for checking existence
3. **O(1)** average for insert/search/delete
4. **Collisions** are inevitable
5. **Load factor** affects performance
6. **Practice problems:** Two sum, anagrams, frequency
7. **STL:** Use `unordered_map` and `unordered_set`

---

## Common Hash Functions

```cpp
// Integer
hash(x) = x % table_size

// String
hash(s) = Σ(s[i] * 31^i) % table_size

// Polynomial rolling hash
hash = (hash * base + c) % mod
```

---

## STL Hash Containers

| Container            | Ordered | Duplicates | Time     |
| -------------------- | ------- | ---------- | -------- |
| `unordered_map`      | No      | No         | O(1) avg |
| `unordered_set`      | No      | No         | O(1) avg |
| `unordered_multimap` | No      | Yes        | O(1) avg |
| `unordered_multiset` | No      | Yes        | O(1) avg |

---

## Complexity Summary

| Operation | Average | Worst |
| --------- | ------- | ----- |
| Insert    | O(1)    | O(n)  |
| Search    | O(1)    | O(n)  |
| Delete    | O(1)    | O(n)  |
| Space     | O(n)    | O(n)  |

**Worst case:** All keys hash to same index

---

## Applications

1. **Caching** - LRU cache
2. **Database indexing** - Fast lookups
3. **Symbol tables** - Compilers
4. **Spell checkers** - Dictionary
5. **Routers** - IP address lookup
6. **Cryptography** - Password hashing
7. **Deduplication** - Find duplicates

---

**Master hashing for O(1) operations!** #️⃣
