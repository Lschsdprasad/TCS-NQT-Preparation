# 📚 Stack - Complete Guide

## Overview

A **Stack** is a linear data structure that follows **LIFO** (Last In First Out) principle. The element inserted last is removed first.

**Real-world analogy:** Stack of plates - you add/remove from the top.

---

## 📚 Table of Contents

1. [Stack Introduction](#stack-introduction)
2. [Implementation](#implementation)
3. [Operations](#operations)
4. [Applications](#applications)
5. [TCS NQT Problems](#tcs-nqt-problems)

---

## Stack Introduction

### Basic Operations:

1. **push()** - Add element to top
2. **pop()** - Remove element from top
3. **peek()/top()** - View top element without removing
4. **isEmpty()** - Check if stack is empty
5. **size()** - Get number of elements

### Characteristics:

- **LIFO:** Last In First Out
- **Time Complexity:** O(1) for all basic operations
- **Space Complexity:** O(n) where n = number of elements

---

## Implementation

### 1. Using Array (C++)

```cpp
#include <iostream>
#define MAX 1000
using namespace std;

class Stack {
private:
    int top;
    int arr[MAX];

public:
    Stack() {
        top = -1;
    }

    // Push element
    bool push(int x) {
        if (top >= MAX - 1) {
            cout << "Stack Overflow" << endl;
            return false;
        }

        arr[++top] = x;
        return true;
    }

    // Pop element
    int pop() {
        if (top < 0) {
            cout << "Stack Underflow" << endl;
            return -1;
        }

        return arr[top--];
    }

    // Peek top element
    int peek() {
        if (top < 0) {
            cout << "Stack is empty" << endl;
            return -1;
        }

        return arr[top];
    }

    // Check if empty
    bool isEmpty() {
        return (top < 0);
    }

    // Get size
    int size() {
        return top + 1;
    }

    // Display stack
    void display() {
        if (isEmpty()) {
            cout << "Stack is empty" << endl;
            return;
        }

        cout << "Stack elements: ";
        for (int i = top; i >= 0; i--) {
            cout << arr[i] << " ";
        }
        cout << endl;
    }
};

int main() {
    Stack s;

    s.push(10);
    s.push(20);
    s.push(30);

    s.display();  // 30 20 10

    cout << "Top element: " << s.peek() << endl;  // 30
    cout << "Popped: " << s.pop() << endl;  // 30

    s.display();  // 20 10

    return 0;
}
```

---

### 2. Using STL Stack (C++)

```cpp
#include <iostream>
#include <stack>
using namespace std;

int main() {
    stack<int> s;

    // Push elements
    s.push(10);
    s.push(20);
    s.push(30);

    cout << "Size: " << s.size() << endl;
    cout << "Top: " << s.top() << endl;

    // Pop element
    s.pop();
    cout << "After pop, top: " << s.top() << endl;

    // Check if empty
    if (!s.empty()) {
        cout << "Stack is not empty" << endl;
    }

    return 0;
}
```

---

### 3. Using ArrayList (Java)

```java
import java.util.Stack;

public class StackExample {
    public static void main(String[] args) {
        Stack<Integer> stack = new Stack<>();

        // Push elements
        stack.push(10);
        stack.push(20);
        stack.push(30);

        System.out.println("Stack: " + stack);
        System.out.println("Top element: " + stack.peek());

        // Pop element
        System.out.println("Popped: " + stack.pop());
        System.out.println("After pop: " + stack);

        // Search (returns position from top, 1-indexed)
        int pos = stack.search(10);
        System.out.println("Position of 10: " + pos);

        // Check empty
        System.out.println("Is empty: " + stack.isEmpty());
    }
}
```

---

### 4. Using List (Python)

```python
class Stack:
    def __init__(self):
        self.items = []

    def push(self, item):
        self.items.append(item)

    def pop(self):
        if not self.is_empty():
            return self.items.pop()
        return None

    def peek(self):
        if not self.is_empty():
            return self.items[-1]
        return None

    def is_empty(self):
        return len(self.items) == 0

    def size(self):
        return len(self.items)

    def display(self):
        print("Stack:", self.items[::-1])

# Usage
stack = Stack()

stack.push(10)
stack.push(20)
stack.push(30)

stack.display()  # [30, 20, 10]

print("Top:", stack.peek())  # 30
print("Popped:", stack.pop())  # 30

stack.display()  # [20, 10]
```

---

## Operations

### Complexity Analysis:

| Operation | Time Complexity | Space Complexity |
| --------- | --------------- | ---------------- |
| push()    | O(1)            | O(1)             |
| pop()     | O(1)            | O(1)             |
| peek()    | O(1)            | O(1)             |
| isEmpty() | O(1)            | O(1)             |
| size()    | O(1)            | O(1)             |

---

## Applications

### 1. Balanced Parentheses ⭐⭐⭐⭐⭐

**Problem:** Check if parentheses are balanced.

**Input:** `"({[]})"`  
**Output:** `Balanced`

**Input:** `"({[})"`  
**Output:** `Not Balanced`

**Solution (C++):**

```cpp
#include <iostream>
#include <stack>
using namespace std;

bool isBalanced(string s) {
    stack<char> st;

    for (char ch : s) {
        // Push opening brackets
        if (ch == '(' || ch == '{' || ch == '[') {
            st.push(ch);
        }
        // Check closing brackets
        else if (ch == ')' || ch == '}' || ch == ']') {
            if (st.empty()) {
                return false;
            }

            char top = st.top();
            st.pop();

            if ((ch == ')' && top != '(') ||
                (ch == '}' && top != '{') ||
                (ch == ']' && top != '[')) {
                return false;
            }
        }
    }

    return st.empty();
}

int main() {
    string s1 = "({[]})";
    string s2 = "({[}";

    cout << s1 << ": " << (isBalanced(s1) ? "Balanced" : "Not Balanced") << endl;
    cout << s2 << ": " << (isBalanced(s2) ? "Balanced" : "Not Balanced") << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

### 2. Infix to Postfix Conversion ⭐⭐⭐⭐

**Problem:** Convert infix expression to postfix.

**Input:** `"a+b*c"`  
**Output:** `"abc*+"`

**Solution (C++):**

```cpp
#include <iostream>
#include <stack>
using namespace std;

int precedence(char op) {
    if (op == '+' || op == '-')
        return 1;
    if (op == '*' || op == '/')
        return 2;
    if (op == '^')
        return 3;
    return 0;
}

string infixToPostfix(string infix) {
    stack<char> st;
    string postfix = "";

    for (char ch : infix) {
        // Operand
        if ((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z')) {
            postfix += ch;
        }
        // Opening bracket
        else if (ch == '(') {
            st.push(ch);
        }
        // Closing bracket
        else if (ch == ')') {
            while (!st.empty() && st.top() != '(') {
                postfix += st.top();
                st.pop();
            }
            if (!st.empty()) st.pop();  // Remove '('
        }
        // Operator
        else {
            while (!st.empty() && precedence(st.top()) >= precedence(ch)) {
                postfix += st.top();
                st.pop();
            }
            st.push(ch);
        }
    }

    // Pop remaining operators
    while (!st.empty()) {
        postfix += st.top();
        st.pop();
    }

    return postfix;
}

int main() {
    string infix = "a+b*c";
    cout << "Infix: " << infix << endl;
    cout << "Postfix: " << infixToPostfix(infix) << endl;

    return 0;
}
```

**Dry Run:**

```
Infix: a + b * c

Char | Stack | Postfix
-----|-------|--------
  a  |       | a
  +  | +     | a
  b  | +     | ab
  *  | + *   | ab
  c  | + *   | abc
END  |       | abc*+
```

---

### 3. Next Greater Element ⭐⭐⭐⭐

**Problem:** For each element, find next greater element.

**Input:** `[4, 5, 2, 10, 8]`  
**Output:** `[5, 10, 10, -1, -1]`

**Solution (Python):**

```python
def nextGreaterElement(arr):
    n = len(arr)
    result = [-1] * n
    stack = []

    # Traverse from right to left
    for i in range(n - 1, -1, -1):
        # Pop elements smaller than current
        while stack and stack[-1] <= arr[i]:
            stack.pop()

        # If stack not empty, top is next greater
        if stack:
            result[i] = stack[-1]

        # Push current element
        stack.append(arr[i])

    return result

arr = [4, 5, 2, 10, 8]
print("Array:", arr)
print("Next Greater:", nextGreaterElement(arr))
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

---

## Advanced Stack Concepts

### 1. Monotonic Stack

Maintain increasing/decreasing stack for next greater/smaller and histogram-area problems.

### 2. Expression Parsing & Evaluation

Use stacks for infix-postfix conversion, postfix evaluation, and parenthesis validation.

### 3. Stack + DP Hybrids

Problems like largest rectangle or stock span combine stack state with dynamic transitions.

### 4. Persistent / Min Stack Design

Track extra metadata (minimum, frequency) per push for O(1) query features.

---

## 20 Practice Problems with Solution Direction

### **Level 1: Basic (1-5)**

1. Valid Parentheses — opening/closing match stack; O(n), O(n)
2. Implement Stack using Queues — operation trade-off; O(n) worst
3. Min Stack — auxiliary min tracking; O(1) all ops
4. Baseball Game — push/pop arithmetic commands; O(n)
5. Remove All Adjacent Duplicates in String — char stack; O(n)

### **Level 2: Intermediate (6-13)**

6. Next Greater Element I — monotonic decreasing stack; O(n)
7. Daily Temperatures — next warmer day index stack; O(n)
8. Stock Span Problem — span with index stack; O(n)
9. Evaluate Reverse Polish Notation — operand stack; O(n)
10. Decode String — number+string stacks; O(n)
11. Simplify Path — directory stack normalization; O(n)
12. Asteroid Collision — simulation via stack; O(n)
13. Remove K Digits — greedy monotonic stack; O(n)

### **Level 3: Advanced (14-20)**

14. Largest Rectangle in Histogram — monotonic stack boundaries; O(n)
15. Maximal Rectangle — per-row histogram lift; O(mn)
16. Trapping Rain Water (stack variant) — basin computation; O(n)
17. Basic Calculator II — operator precedence via stack; O(n)
18. Sum of Subarray Minimums — monotonic contribution counting; O(n)
19. Online Stock Span (design) — compressed stack pairs; O(1) amortized
20. Car Fleet II / collision-time style monotonic stack; O(n)

---

## 💡 TCS NQT Tips

1. Decide early: simple stack or monotonic stack.
2. Store indices when distance/span is needed.
3. For expression tasks, separate operand and operator logic.
4. State invariant after every push/pop in interviews.
5. Test edge cases: empty input, all increasing/decreasing, duplicates.

---

## Complexity Comparison

| Approach        | Typical Time | Space |
| --------------- | ------------ | ----- |
| Brute Force     | O(n²)        | O(1)  |
| Stack-Based     | O(n)         | O(n)  |
| Monotonic Stack | O(n)         | O(n)  |

---

**Master stacks for parsing and linear-time optimizations!** 📚
