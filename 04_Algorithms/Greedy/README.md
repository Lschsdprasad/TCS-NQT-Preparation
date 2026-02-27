# 💚 Greedy - Complete Guide

## Overview

**Greedy Algorithm** makes **locally optimal choices** at each step, hoping to find global optimum.

**Key Idea:** Choose best option now, don't reconsider.

---

## 📚 When to Use?

✅ **Use greedy when:**

- Problem has **greedy choice property** (local choice = global optimum)
- Optimal substructure exists
- Problem asks for maximum/minimum total value
- Keywords: "minimum cost", "maximum profit"

---

## Greedy vs Dynamic Programming

| Feature     | Greedy             | DP                   |
| ----------- | ------------------ | -------------------- |
| Choice      | Global perspective | Local perspective    |
| Reconsider  | No                 | Yes                  |
| Correctness | Sometimes          | Always (if DP works) |
| Time        | O(n log n) usually | O(n²) often          |
| Space       | O(1) usually       | O(n) usually         |

---

## Problems

### 1. Activity Selection ⭐⭐⭐⭐⭐

**Problem:** Select maximum activities that don't overlap.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Activity {
    int start, end;
};

int maxActivities(vector<Activity>& activities) {
    // Sort by end time
    sort(activities.begin(), activities.end(),
         [](const Activity& a, const Activity& b) {
             return a.end < b.end;
         });

    int count = 1;
    int lastEnd = activities[0].end;

    for (int i = 1; i < activities.size(); i++) {
        if (activities[i].start > lastEnd) {
            count++;
            lastEnd = activities[i].end;
        }
    }

    return count;
}

int main() {
    vector<Activity> activities = {
        {1, 3}, {2, 5}, {5, 7}, {6, 8}, {8, 9}
    };

    cout << "Max activities: " << maxActivities(activities) << endl;
    // Output: 3 (activities 0, 2, 4)

    return 0;
}
```

**Time Complexity:** O(n log n)  
**Space Complexity:** O(1)

---

### 2. Huffman Coding ⭐⭐⭐⭐⭐

**Problem:** Build optimal prefix-free code.

```cpp
#include <queue>
#include <map>
using namespace std;

struct Node {
    char data;
    int freq;
    Node *left, *right;

    Node(char d, int f) : data(d), freq(f), left(nullptr), right(nullptr) {}
};

struct Compare {
    bool operator()(Node* a, Node* b) {
        return a->freq > b->freq;
    }
};

void buildCodes(Node* root, string code, map<char, string>& codes) {
    if (root == nullptr) return;

    if (root->data != '$') {  // Leaf node
        codes[root->data] = code;
    }

    buildCodes(root->left, code + "0", codes);
    buildCodes(root->right, code + "1", codes);
}

map<char, string> huffmanCoding(string data) {
    map<char, int> freq;
    for (char c : data) {
        freq[c]++;
    }

    priority_queue<Node*, vector<Node*>, Compare> pq;

    for (auto& p : freq) {
        pq.push(new Node(p.first, p.second));
    }

    while (pq.size() > 1) {
        Node* left = pq.top(); pq.pop();
        Node* right = pq.top(); pq.pop();

        Node* parent = new Node('$', left->freq + right->freq);
        parent->left = left;
        parent->right = right;

        pq.push(parent);
    }

    map<char, string> codes;
    buildCodes(pq.top(), "", codes);

    return codes;
}
```

---

### 3. Fractional Knapsack ⭐⭐⭐⭐⭐

**Problem:** Maximize value with capacity W (fractions allowed).

```python
def fractionalKnapsack(items, capacity):
    # Sort by value/weight ratio
    items.sort(key=lambda x: x[1]/x[0], reverse=True)

    totalValue = 0

    for weight, value in items:
        if capacity == 0:
            break

        # Take minimum of weight or remaining capacity
        take = min(weight, capacity)
        totalValue += take * (value / weight)
        capacity -= take

    return totalValue

items = [(10, 100), (20, 200), (30, 300)]  # (weight, value)
print(fractionalKnapsack(items, 50))
```

**Time Complexity:** O(n log n)  
**Space Complexity:** O(1)

---

### 4. Coin Change (Minimum Coins) ⭐⭐⭐⭐⭐

**Problem:** Minimum coins for amount (with specific denominations).

```cpp
int minCoins(vector<int>& coins, int amount) {
    // Sort in descending order
    sort(coins.begin(), coins.end(), greater<int>());

    int count = 0;

    for (int coin : coins) {
        count += amount / coin;
        amount %= coin;
    }

    return (amount == 0) ? count : -1;
}

int main() {
    vector<int> coins = {25, 10, 5, 1};
    cout << minCoins(coins, 41) << endl;  // Output: 4 (25+10+5+1)

    return 0;
}
```

**Note:** Greedy works for standard coins (1, 5, 10, 25) but not always for arbitrary denominations.

---

### 5. Meeting Rooms ⭐⭐⭐⭐

```java
public int minMeetingRooms(int[][] intervals) {
    if (intervals.length == 0) return 0;

    int[] starts = new int[intervals.length];
    int[] ends = new int[intervals.length];

    for (int i = 0; i < intervals.length; i++) {
        starts[i] = intervals[i][0];
        ends[i] = intervals[i][1];
    }

    Arrays.sort(starts);
    Arrays.sort(ends);

    int rooms = 0;
    int endPtr = 0;

    for (int start : starts) {
        if (start < ends[endPtr]) {
            rooms++;
        } else {
            endPtr++;
        }
    }

    return rooms;
}
```

---

### 6. Jump Game II ⭐⭐⭐⭐⭐

**Problem:** Minimum jumps to reach last index.

```cpp
int jump(vector<int>& nums) {
    int jumps = 0;
    int currentEnd = 0;
    int farthest = 0;

    for (int i = 0; i < nums.size() - 1; i++) {
        farthest = max(farthest, i + nums[i]);

        if (i == currentEnd) {
            jumps++;
            currentEnd = farthest;
        }
    }

    return jumps;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 7. Gas Station ⭐⭐⭐⭐⭐

**Problem:** Starting station to complete circuit.

```python
def canCompleteCircuit(gas, cost):
    total = 0
    current = 0
    start = 0

    for i in range(len(gas)):
        total += gas[i] - cost[i]
        current += gas[i] - cost[i]

        if current < 0:
            start = i + 1
            current = 0

    return start if total >= 0 else -1
```

---

### 8. Interval Scheduling Maximization ⭐⭐⭐⭐

```cpp
int maxEvents(vector<vector<int>>& events) {
    // Sort by end day
    sort(events.begin(), events.end(),
         [](const vector<int>& a, const vector<int>& b) {
             return a[1] < b[1];
         });

    set<int> attended;

    for (auto& event : events) {
        // Attend on last day if possible
        for (int day = event[1]; day >= event[0]; day--) {
            if (attended.find(day) == attended.end()) {
                attended.insert(day);
                break;
            }
        }
    }

    return attended.size();
}
```

---

## TCS NQT Problems

### Problem 1: Largest Number ⭐⭐⭐⭐⭐

**Problem:** Arrange numbers to form largest number.

```cpp
string largestNumber(vector<int>& nums) {
    vector<string> strs;
    for (int num : nums) {
        strs.push_back(to_string(num));
    }

    // Custom comparator
    sort(strs.begin(), strs.end(),
         [](const string& a, const string& b) {
             return a + b > b + a;
         });

    if (strs[0] == "0") return "0";

    string result;
    for (const string& s : strs) {
        result += s;
    }

    return result;
}
```

---

### Problem 2: Assign Cookies ⭐⭐⭐⭐

```python
def findContentChildren(g, s):
    g.sort()
    s.sort()

    childIdx = 0

    for cookie in s:
        if childIdx < len(g) and cookie >= g[childIdx]:
            childIdx += 1

    return childIdx
```

---

## Greedy Choice Property

**Greedy works when:**

```
1. Greedy choice property: Local choice leads to global optimum
2. Optimal substructure: Optimal solution contains optimal subsolutions
```

**Test:** If you can show these properties, greedy is safe.

---

## 💡 TCS NQT Tips

1. **Sorting is key** - most greedy first step
2. **Prove correctness** - show greedy choice is optimal
3. **Think locally** - optimize immediate choice
4. **Counter-examples** - if greedy fails, try DP
5. **Common patterns:** Selection, scheduling, partitioning
6. **Practice problems:** Activity selection, coin change, jump game
7. **When stuck:** Try DP alternative

---

## Greedy Algorithms Summary

| Problem             | Strategy                            | Time       |
| ------------------- | ----------------------------------- | ---------- |
| Activity Selection  | Sort by end, select non-overlapping | O(n log n) |
| Huffman             | Build tree with min frequencies     | O(n log n) |
| Fractional Knapsack | Sort by value/weight ratio          | O(n log n) |
| Job Sequencing      | Sort by profit                      | O(n log n) |
| Kruskal's MST       | Add min edges without cycle         | O(E log E) |

---

## When Greedy Fails

```
1. 0/1 Knapsack - need DP
2. Arbitrary coins - need DP
3. General shortest path - need Dijkstra full
4. Problems with dependencies - need DP
```

---

**Master greedy for optimization problems!** 💚
