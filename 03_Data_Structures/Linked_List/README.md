# 🔗 Linked List - Complete Guide

## Overview

**Linked List** is a linear data structure where elements (nodes) are connected using pointers.

**Key Idea:** Dynamic size, efficient insertion/deletion at beginning.

---

## 📚 Types of Linked Lists

1. **Singly Linked List** - One pointer (next)
2. **Doubly Linked List** - Two pointers (next, prev)
3. **Circular Linked List** - Last node points to first

---

## Structure

### Node Structure

```cpp
struct Node {
    int data;
    Node* next;

    Node(int val) : data(val), next(nullptr) {}
};
```

---

## Singly Linked List

### Basic Operations ⭐⭐⭐⭐⭐

```cpp
#include <iostream>
using namespace std;

class LinkedList {
private:
    Node* head;

public:
    LinkedList() : head(nullptr) {}

    // Insert at beginning - O(1)
    void insertAtBeginning(int data) {
        Node* newNode = new Node(data);
        newNode->next = head;
        head = newNode;
    }

    // Insert at end - O(n)
    void insertAtEnd(int data) {
        Node* newNode = new Node(data);

        if (head == nullptr) {
            head = newNode;
            return;
        }

        Node* temp = head;
        while (temp->next != nullptr) {
            temp = temp->next;
        }
        temp->next = newNode;
    }

    // Insert at position - O(n)
    void insertAtPosition(int data, int pos) {
        if (pos == 0) {
            insertAtBeginning(data);
            return;
        }

        Node* newNode = new Node(data);
        Node* temp = head;

        for (int i = 0; i < pos - 1 && temp != nullptr; i++) {
            temp = temp->next;
        }

        if (temp == nullptr) return;

        newNode->next = temp->next;
        temp->next = newNode;
    }

    // Delete from beginning - O(1)
    void deleteFromBeginning() {
        if (head == nullptr) return;

        Node* temp = head;
        head = head->next;
        delete temp;
    }

    // Delete from end - O(n)
    void deleteFromEnd() {
        if (head == nullptr) return;

        if (head->next == nullptr) {
            delete head;
            head = nullptr;
            return;
        }

        Node* temp = head;
        while (temp->next->next != nullptr) {
            temp = temp->next;
        }

        delete temp->next;
        temp->next = nullptr;
    }

    // Search - O(n)
    bool search(int key) {
        Node* temp = head;

        while (temp != nullptr) {
            if (temp->data == key) {
                return true;
            }
            temp = temp->next;
        }

        return false;
    }

    // Display - O(n)
    void display() {
        Node* temp = head;

        while (temp != nullptr) {
            cout << temp->data << " -> ";
            temp = temp->next;
        }
        cout << "NULL" << endl;
    }
};

int main() {
    LinkedList list;

    list.insertAtEnd(10);
    list.insertAtEnd(20);
    list.insertAtEnd(30);
    list.insertAtBeginning(5);

    list.display();  // 5 -> 10 -> 20 -> 30 -> NULL

    return 0;
}
```

---

## Classic Problems

### 1. Reverse a Linked List ⭐⭐⭐⭐⭐

**Iterative Approach:**

```cpp
Node* reverseIterative(Node* head) {
    Node* prev = nullptr;
    Node* curr = head;
    Node* next = nullptr;

    while (curr != nullptr) {
        next = curr->next;  // Save next
        curr->next = prev;  // Reverse link
        prev = curr;        // Move prev
        curr = next;        // Move curr
    }

    return prev;
}
```

**Recursive Approach:**

```cpp
Node* reverseRecursive(Node* head) {
    // Base case
    if (head == nullptr || head->next == nullptr) {
        return head;
    }

    // Reverse rest of list
    Node* newHead = reverseRecursive(head->next);

    // Fix links
    head->next->next = head;
    head->next = nullptr;

    return newHead;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1) iterative, O(n) recursive

---

### 2. Detect Cycle (Floyd's Algorithm) ⭐⭐⭐⭐⭐

```cpp
bool hasCycle(Node* head) {
    if (head == nullptr) return false;

    Node* slow = head;
    Node* fast = head;

    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;

        if (slow == fast) {
            return true;
        }
    }

    return false;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### 3. Find Middle Element ⭐⭐⭐⭐⭐

```python
def findMiddle(head):
    if not head:
        return None

    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    return slow  # Middle node

# For even length, returns second middle
```

---

### 4. Remove Nth Node From End ⭐⭐⭐⭐⭐

```cpp
Node* removeNthFromEnd(Node* head, int n) {
    Node* dummy = new Node(0);
    dummy->next = head;

    Node* first = dummy;
    Node* second = dummy;

    // Move first n+1 steps ahead
    for (int i = 0; i <= n; i++) {
        first = first->next;
    }

    // Move both until first reaches end
    while (first != nullptr) {
        first = first->next;
        second = second->next;
    }

    // Delete nth node
    Node* toDelete = second->next;
    second->next = second->next->next;
    delete toDelete;

    return dummy->next;
}
```

---

### 5. Merge Two Sorted Lists ⭐⭐⭐⭐⭐

```cpp
Node* mergeTwoLists(Node* l1, Node* l2) {
    Node* dummy = new Node(0);
    Node* current = dummy;

    while (l1 != nullptr && l2 != nullptr) {
        if (l1->data <= l2->data) {
            current->next = l1;
            l1 = l1->next;
        } else {
            current->next = l2;
            l2 = l2->next;
        }
        current = current->next;
    }

    // Attach remaining
    if (l1 != nullptr) {
        current->next = l1;
    } else {
        current->next = l2;
    }

    return dummy->next;
}
```

---

### 6. Check Palindrome ⭐⭐⭐⭐⭐

```cpp
bool isPalindrome(Node* head) {
    if (!head || !head->next) return true;

    // Find middle
    Node* slow = head;
    Node* fast = head;

    while (fast->next && fast->next->next) {
        slow = slow->next;
        fast = fast->next->next;
    }

    // Reverse second half
    Node* secondHalf = reverseIterative(slow->next);

    // Compare
    Node* first = head;
    Node* second = secondHalf;

    while (second != nullptr) {
        if (first->data != second->data) {
            return false;
        }
        first = first->next;
        second = second->next;
    }

    return true;
}
```

---

### 7. Intersection of Two Lists ⭐⭐⭐⭐

```java
public Node getIntersectionNode(Node headA, Node headB) {
    if (headA == null || headB == null) return null;

    Node a = headA;
    Node b = headB;

    // Loop until they meet or both become null
    while (a != b) {
        a = (a == null) ? headB : a.next;
        b = (b == null) ? headA : b.next;
    }

    return a;
}
```

---

## Doubly Linked List

### Structure

```cpp
struct DNode {
    int data;
    DNode* prev;
    DNode* next;

    DNode(int val) : data(val), prev(nullptr), next(nullptr) {}
};
```

### Operations

```cpp
class DoublyLinkedList {
private:
    DNode* head;

public:
    DoublyLinkedList() : head(nullptr) {}

    void insertAtBeginning(int data) {
        DNode* newNode = new DNode(data);

        if (head != nullptr) {
            head->prev = newNode;
        }

        newNode->next = head;
        head = newNode;
    }

    void deleteNode(DNode* node) {
        if (node == nullptr) return;

        if (node->prev != nullptr) {
            node->prev->next = node->next;
        } else {
            head = node->next;
        }

        if (node->next != nullptr) {
            node->next->prev = node->prev;
        }

        delete node;
    }
};
```

---

## Circular Linked List

```cpp
class CircularLinkedList {
private:
    Node* last;  // Points to last node

public:
    CircularLinkedList() : last(nullptr) {}

    void insertAtEnd(int data) {
        Node* newNode = new Node(data);

        if (last == nullptr) {
            last = newNode;
            last->next = last;
        } else {
            newNode->next = last->next;
            last->next = newNode;
            last = newNode;
        }
    }

    void display() {
        if (last == nullptr) return;

        Node* temp = last->next;

        do {
            cout << temp->data << " -> ";
            temp = temp->next;
        } while (temp != last->next);

        cout << "(circular)" << endl;
    }
};
```

---

## TCS NQT Problems

### Problem 1: Remove Duplicates from Sorted List ⭐⭐⭐⭐⭐

```cpp
Node* deleteDuplicates(Node* head) {
    Node* current = head;

    while (current != nullptr && current->next != nullptr) {
        if (current->data == current->next->data) {
            Node* temp = current->next;
            current->next = current->next->next;
            delete temp;
        } else {
            current = current->next;
        }
    }

    return head;
}
```

---

### Problem 2: Add Two Numbers (Linked Lists) ⭐⭐⭐⭐⭐

```python
def addTwoNumbers(l1, l2):
    dummy = Node(0)
    current = dummy
    carry = 0

    while l1 or l2 or carry:
        val1 = l1.data if l1 else 0
        val2 = l2.data if l2 else 0

        total = val1 + val2 + carry
        carry = total // 10

        current.next = Node(total % 10)
        current = current.next

        if l1: l1 = l1.next
        if l2: l2 = l2.next

    return dummy.next
```

---

### Problem 3: Rotate List ⭐⭐⭐⭐

```cpp
Node* rotateRight(Node* head, int k) {
    if (!head || k == 0) return head;

    // Find length
    Node* temp = head;
    int length = 1;

    while (temp->next != nullptr) {
        temp = temp->next;
        length++;
    }

    // Make circular
    temp->next = head;

    // Find new tail
    k = k % length;
    int stepsToNewTail = length - k;

    Node* newTail = head;
    for (int i = 1; i < stepsToNewTail; i++) {
        newTail = newTail->next;
    }

    Node* newHead = newTail->next;
    newTail->next = nullptr;

    return newHead;
}
```

---

## Array vs Linked List

| Feature             | Array      | Linked List           |
| ------------------- | ---------- | --------------------- |
| Access              | O(1)       | O(n)                  |
| Insert at beginning | O(n)       | O(1)                  |
| Insert at end       | O(1)       | O(n)                  |
| Delete              | O(n)       | O(1) if pointer known |
| Memory              | Contiguous | Scattered             |
| Size                | Fixed      | Dynamic               |
| Extra space         | No         | Yes (pointers)        |

---

## Advanced Linked List Concepts

### 1. In-Place Rewiring Invariants

Track `prev/curr/next` contracts and never lose the remaining chain.

### 2. Sentinel (Dummy) Node Strategy

Use a dummy head for delete/insert/partition problems to unify head and middle handling.

### 3. Fast-Slow Pointer Proofs

Cycle detection, middle split, and intersection questions rely on pointer speed invariants.

### 4. Multi-List Merge and Heap Optimization

For merging k sorted lists, min-heap beats pairwise merge at scale.

---

## 20 Practice Problems with Solution Direction

### **Level 1: Basic (1-5)**

1. Reverse Linked List — iterative pointer rewiring; O(n), O(1)
2. Middle of Linked List — fast/slow pointers; O(n), O(1)
3. Remove Linked List Elements — dummy + scan; O(n), O(1)
4. Delete Node in Linked List — copy-next trick; O(1)
5. Palindrome Linked List (stack/reverse half) — O(n), O(1)/O(n)

### **Level 2: Intermediate (6-13)**

6. Linked List Cycle — Floyd detection; O(n), O(1)
7. Linked List Cycle II — entry point with reset pointer; O(n), O(1)
8. Merge Two Sorted Lists — iterative merge; O(n+m), O(1)
9. Remove Nth Node from End — two-pointer gap; O(n), O(1)
10. Intersection of Two Linked Lists — pointer switching; O(n+m), O(1)
11. Odd Even Linked List — index-based relinking; O(n), O(1)
12. Add Two Numbers — carry propagation; O(max(n,m)), O(1)
13. Rotate List — circular link + break point; O(n), O(1)

### **Level 3: Advanced (14-20)**

14. Reverse Nodes in k-Group — segment reverse with boundaries; O(n), O(1)
15. Copy List with Random Pointer — hashmap or interleaving nodes; O(n), O(n)/O(1)
16. Flatten Multilevel Doubly Linked List — DFS stack/splicing; O(n), O(h)
17. Sort List — merge sort on list; O(n log n), O(log n)
18. Merge K Sorted Lists — min-heap; O(n log k), O(k)
19. LRU Cache (DLL + HashMap) — O(1) get/put
20. Reorder List — middle + reverse second half + weave; O(n), O(1)

---

## 💡 TCS NQT Tips

1. **Dummy node** simplifies edge cases
2. **Two pointers** (fast & slow) for cycle/middle
3. **Draw diagrams** for pointer manipulation
4. **Check null** before accessing next
5. **Count nodes** when needed
6. **Practice problems:** Reverse, cycle detection, merge
7. **Common mistakes:** Not updating head, memory leaks

---

## Common Patterns

### Pattern 1: Two Pointers

```
Fast & slow for middle, cycle detection
```

### Pattern 2: Dummy Node

```
Simplifies insertion, deletion at head
```

### Pattern 3: Reverse

```
prev, curr, next pointers
```

---

## Complexity Summary

| Operation      | Singly LL | Doubly LL | Array |
| -------------- | --------- | --------- | ----- |
| Access         | O(n)      | O(n)      | O(1)  |
| Insert at head | O(1)      | O(1)      | O(n)  |
| Insert at end  | O(n)      | O(1)\*    | O(1)  |
| Delete         | O(n)      | O(1)\*\*  | O(n)  |

\*With tail pointer  
\*\*If node pointer given

---

**Master linked lists for dynamic data structures!** 🔗
