# 🎯 Queue - Complete Guide

## Overview

A **Queue** is a linear data structure that follows **FIFO** (First In First Out) principle. The element inserted first is removed first.

**Real-world analogy:** Queue of people waiting in line.

---

## 📚 Table of Contents

1. [Queue Introduction](#queue-introduction)
2. [Implementation](#implementation)
3. [Types of Queues](#types-of-queues)
4. [Applications](#applications)
5. [TCS NQT Problems](#tcs-nqt-problems)

---

## Queue Introduction

### Basic Operations:

1. **enqueue()** - Add element to rear
2. **dequeue()** - Remove element from front
3. **front()** - View front element
4. **rear()** - View rear element
5. **isEmpty()** - Check if queue is empty
6. **size()** - Get number of elements

### Characteristics:

- **FIFO:** First In First Out
- **Time Complexity:** O(1) for all basic operations
- **Space Complexity:** O(n)

---

## Implementation

### 1. Using Array (C++)

```cpp
#include <iostream>
#define MAX 1000
using namespace std;

class Queue {
private:
    int front, rear, size;
    int arr[MAX];

public:
    Queue() {
        front = 0;
        rear = -1;
        size = 0;
    }

    // Enqueue (add to rear)
    bool enqueue(int x) {
        if (size >= MAX) {
            cout << "Queue Overflow" << endl;
            return false;
        }

        rear = (rear + 1) % MAX;  // Circular
        arr[rear] = x;
        size++;
        return true;
    }

    // Dequeue (remove from front)
    int dequeue() {
        if (isEmpty()) {
            cout << "Queue Underflow" << endl;
            return -1;
        }

        int x = arr[front];
        front = (front + 1) % MAX;  // Circular
        size--;
        return x;
    }

    // Get front element
    int getFront() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return -1;
        }
        return arr[front];
    }

    // Get rear element
    int getRear() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return -1;
        }
        return arr[rear];
    }

    // Check if empty
    bool isEmpty() {
        return (size == 0);
    }

    // Get size
    int getSize() {
        return size;
    }

    // Display queue
    void display() {
        if (isEmpty()) {
            cout << "Queue is empty" << endl;
            return;
        }

        cout << "Queue: ";
        int i = front;
        for (int count = 0; count < size; count++) {
            cout << arr[i] << " ";
            i = (i + 1) % MAX;
        }
        cout << endl;
    }
};

int main() {
    Queue q;

    q.enqueue(10);
    q.enqueue(20);
    q.enqueue(30);

    q.display();  // 10 20 30

    cout << "Front: " << q.getFront() << endl;
    cout << "Dequeued: " << q.dequeue() << endl;

    q.display();  // 20 30

    return 0;
}
```

---

### 2. Using STL Queue (C++)

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {
    queue<int> q;

    // Enqueue elements
    q.push(10);
    q.push(20);
    q.push(30);

    cout << "Size: " << q.size() << endl;
    cout << "Front: " << q.front() << endl;
    cout << "Back: " << q.back() << endl;

    // Dequeue element
    q.pop();
    cout << "After dequeue, front: " << q.front() << endl;

    // Check if empty
    if (!q.empty()) {
        cout << "Queue is not empty" << endl;
    }

    return 0;
}
```

---

### 3. Using LinkedList (Java)

```java
import java.util.LinkedList;
import java.util.Queue;

public class QueueExample {
    public static void main(String[] args) {
        Queue<Integer> queue = new LinkedList<>();

        // Enqueue elements
        queue.offer(10);
        queue.offer(20);
        queue.offer(30);

        System.out.println("Queue: " + queue);
        System.out.println("Front: " + queue.peek());

        // Dequeue element
        System.out.println("Dequeued: " + queue.poll());
        System.out.println("After dequeue: " + queue);

        // Check empty
        System.out.println("Is empty: " + queue.isEmpty());
    }
}
```

---

### 4. Using collections.deque (Python)

```python
from collections import deque

class Queue:
    def __init__(self):
        self.items = deque()

    def enqueue(self, item):
        self.items.append(item)

    def dequeue(self):
        if not self.is_empty():
            return self.items.popleft()
        return None

    def front(self):
        if not self.is_empty():
            return self.items[0]
        return None

    def is_empty(self):
        return len(self.items) == 0

    def size(self):
        return len(self.items)

    def display(self):
        print("Queue:", list(self.items))

# Usage
queue = Queue()

queue.enqueue(10)
queue.enqueue(20)
queue.enqueue(30)

queue.display()  # [10, 20, 30]

print("Front:", queue.front())  # 10
print("Dequeued:", queue.dequeue())  # 10

queue.display()  # [20, 30]
```

---

## Types of Queues

### 1. Circular Queue ⭐⭐⭐⭐

**Concept:** Last position connects to first position.

**Advantage:** Better space utilization.

```cpp
class CircularQueue {
private:
    int *arr;
    int front, rear, size, capacity;

public:
    CircularQueue(int cap) {
        capacity = cap;
        arr = new int[capacity];
        front = -1;
        rear = -1;
        size = 0;
    }

    bool enqueue(int x) {
        if (size == capacity) {
            return false;  // Queue full
        }

        if (front == -1) {
            front = 0;
        }

        rear = (rear + 1) % capacity;
        arr[rear] = x;
        size++;
        return true;
    }

    int dequeue() {
        if (size == 0) {
            return -1;  // Queue empty
        }

        int x = arr[front];
        if (size == 1) {
            front = rear = -1;
        } else {
            front = (front + 1) % capacity;
        }
        size--;
        return x;
    }
};
```

---

### 2. Priority Queue ⭐⭐⭐⭐⭐

**Concept:** Elements have priorities. Higher priority elements dequeued first.

**C++ STL:**

```cpp
#include <queue>
using namespace std;

int main() {
    // Max heap (default)
    priority_queue<int> pq;

    pq.push(30);
    pq.push(10);
    pq.push(50);
    pq.push(20);

    // Elements come out in descending order
    while (!pq.empty()) {
        cout << pq.top() << " ";  // 50 30 20 10
        pq.pop();
    }

    return 0;
}
```

**Min Heap:**

```cpp
// Min heap
priority_queue<int, vector<int>, greater<int>> minPq;

minPq.push(30);
minPq.push(10);
minPq.push(50);
minPq.push(20);

while (!minPq.empty()) {
    cout << minPq.top() << " ";  // 10 20 30 50
    minPq.pop();
}
```

---

### 3. Deque (Double-Ended Queue) ⭐⭐⭐⭐

**Concept:** Insertion and deletion at both ends.

```cpp
#include <deque>
using namespace std;

int main() {
    deque<int> dq;

    // Insert at front
    dq.push_front(10);
    dq.push_front(20);

    // Insert at back
    dq.push_back(30);
    dq.push_back(40);

    // Deque: 20 10 30 40

    // Remove from front
    dq.pop_front();  // Remove 20

    // Remove from back
    dq.pop_back();   // Remove 40

    // Remaining: 10 30

    return 0;
}
```

---

## Applications

### 1. Level Order Traversal (BFS) ⭐⭐⭐⭐⭐

**Problem:** Print binary tree level by level.

```cpp
#include <iostream>
#include <queue>
using namespace std;

struct Node {
    int data;
    Node *left, *right;

    Node(int val) {
        data = val;
        left = right = nullptr;
    }
};

void levelOrder(Node* root) {
    if (root == nullptr) return;

    queue<Node*> q;
    q.push(root);

    while (!q.empty()) {
        Node* node = q.front();
        q.pop();

        cout << node->data << " ";

        if (node->left)
            q.push(node->left);

        if (node->right)
            q.push(node->right);
    }
}

int main() {
    Node* root = new Node(1);
    root->left = new Node(2);
    root->right = new Node(3);
    root->left->left = new Node(4);
    root->left->right = new Node(5);

    cout << "Level Order: ";
    levelOrder(root);  // 1 2 3 4 5

    return 0;
}
```

---

### 2. Sliding Window Maximum ⭐⭐⭐⭐

**Problem:** Find maximum in each window of size k.

**Input:** `arr = [1, 3, -1, -3, 5, 3, 6, 7], k = 3`  
**Output:** `[3, 3, 5, 5, 6, 7]`

```python
from collections import deque

def maxSlidingWindow(arr, k):
    dq = deque()
    result = []

    for i in range(len(arr)):
        # Remove elements outside window
        while dq and dq[0] <= i - k:
            dq.popleft()

        # Remove smaller elements
        while dq and arr[dq[-1]] < arr[i]:
            dq.pop()

        dq.append(i)

        # Add to result after first window
        if i >= k - 1:
            result.append(arr[dq[0]])

    return result

arr = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
print(maxSlidingWindow(arr, k))
```

**Time Complexity:** O(n)  
**Space Complexity:** O(k)

---

## TCS NQT Problems

### Problem 1: Implement Stack using Queues ⭐⭐⭐⭐

```cpp
#include <queue>
using namespace std;

class StackUsingQueue {
private:
    queue<int> q1, q2;

public:
    void push(int x) {
        // Push to q2
        q2.push(x);

        // Move all from q1 to q2
        while (!q1.empty()) {
            q2.push(q1.front());
            q1.pop();
        }

        // Swap q1 and q2
        swap(q1, q2);
    }

    int pop() {
        if (q1.empty()) return -1;

        int x = q1.front();
        q1.pop();
        return x;
    }

    int top() {
        if (q1.empty()) return -1;
        return q1.front();
    }

    bool empty() {
        return q1.empty();
    }
};
```

---

### Problem 2: Reverse a Queue ⭐⭐⭐⭐

```python
from collections import deque

def reverseQueue(queue):
    stack = []

    # Transfer to stack
    while queue:
        stack.append(queue.popleft())

    # Transfer back to queue
    while stack:
        queue.append(stack.pop())

queue = deque([1, 2, 3, 4, 5])
print("Original:", list(queue))

reverseQueue(queue)
print("Reversed:", list(queue))
```

---

## Advanced Queue Concepts

### 1. Monotonic Queue

Maintains decreasing/increasing order for sliding-window max/min in amortized O(1).

### 2. Circular Buffer Design

Use modular arithmetic to avoid shifts for fixed-capacity queues.

### 3. Priority and Multi-Level Queues

Used in scheduling, shortest paths (Dijkstra), and event simulation.

### 4. Deque as Hybrid Primitive

Enables both queue and stack semantics and supports many greedy patterns.

---

## 20 Practice Problems with Solution Direction

### **Level 1: Basic (1-5)**

1. Implement Queue using Array (Circular) — O(1) ops
2. Implement Queue using Stacks — amortized O(1)
3. Implement Stack using Queues — O(n) push or O(n) pop variant
4. Number of Recent Calls — sliding timestamp queue; O(1) amortized
5. First Unique Character Stream (basic queue+freq variant)

### **Level 2: Intermediate (6-13)**

6. Binary Tree Level Order Traversal — BFS queue; O(n), O(w)
7. Rotting Oranges — multi-source BFS; O(mn), O(mn)
8. Open the Lock — shortest path BFS on states; O(states)
9. Number of Islands (BFS version) — O(mn), O(mn)
10. Sliding Window Maximum — deque monotonic; O(n), O(k)
11. Dota2 Senate — two queues with indices; O(n)
12. Jump Game VI — deque DP optimization; O(n)
13. Task Scheduler (queue + heap perspective)

### **Level 3: Advanced (14-20)**

14. Shortest Path in Binary Matrix — 8-direction BFS; O(n²)
15. 01 Matrix — multi-source BFS distances; O(mn)
16. Bus Routes — stop-to-route BFS graph compression; O(V+E)
17. Design Circular Deque — full API with wrap-around; O(1)
18. Constrained Subsequence Sum — deque over DP; O(n)
19. Minimum Cost to Reach Destination (0-1 BFS variant)
20. Alien Dictionary Validation via Topological Queue

---

## 💡 TCS NQT Tips

1. **Know FIFO principle** thoroughly
2. **Circular Queue:** Understand how to implement
3. **Priority Queue:** Know STL/library usage
4. **Queue vs Stack:** Understand differences
5. **BFS:** Queue is used for level order traversal
6. **Deque:** Can work from both ends
7. **Applications:** Job scheduling, BFS, buffers

---

## Comparison: Stack vs Queue

| Feature   | Stack          | Queue           |
| --------- | -------------- | --------------- |
| Principle | LIFO           | FIFO            |
| Insert    | push (top)     | enqueue (rear)  |
| Delete    | pop (top)      | dequeue (front) |
| Example   | Undo operation | Print queue     |
| Traversal | DFS            | BFS             |

---

**Master queues for TCS NQT success!** 🚀
