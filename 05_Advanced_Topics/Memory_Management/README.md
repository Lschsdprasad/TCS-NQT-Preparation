# 💾 Memory Management - Complete Guide

## Overview

**Memory Management** deals with allocating, using, and freeing memory.

**Key Idea:** Proper memory handling prevents leaks and crashes.

---

## Memory Layout

```
Stack (grows down)          Heap (grows up)
│                           │
├─ Local variables          ├─ Dynamic allocation
├─ Function parameters      ├─ malloc/new
├─ Return addresses         ├─ Objects
└─ LIFO structure           └─ Manual ownership
```

---

## Pointers

### Pointer Basics

```cpp
int x = 10;
int* ptr = &x;      // Address of x

cout << ptr;        // Memory address: 0x7fff...
cout << *ptr;       // Value: 10
cout << &ptr;       // Address of pointer itself
```

### Pointer Operations

```cpp
int arr[5] = {1, 2, 3, 4, 5};
int* p = arr;

p++;                // Move to next element
cout << *p;         // 2

p += 2;             // Move 2 positions
cout << *p;         // 4

cout << p[3];       // Same as *(p+3)
```

---

## Dynamic Allocation

### malloc/free (C style)

```cpp
#include <cstdlib>

int* ptr = (int*)malloc(sizeof(int) * 10);  // Allocate 10 integers
if (ptr == NULL) {
    cout << "Allocation failed" << endl;
    return;
}

ptr[0] = 10;
ptr[1] = 20;

free(ptr);          // Deallocate memory
ptr = NULL;         // Good practice - avoid dangling pointer
```

### new/delete (C++ style)

```cpp
// Single object
int* ptr = new int;
*ptr = 10;
delete ptr;
ptr = nullptr;

// Array
int* arr = new int[10];
arr[0] = 10;
delete[] arr;       // Note: delete[] for arrays
arr = nullptr;

// With initialization
int* p = new int(5);     // Initialize to 5
string* s = new string("hello");
delete p;
delete s;
```

---

## Smart Pointers

**Automatic memory management (RAII pattern).**

### unique_ptr

```cpp
#include <memory>

// Exclusive ownership
unique_ptr<int> ptr1(new int(10));
cout << *ptr1;  // 10

// Move ownership
unique_ptr<int> ptr2 = move(ptr1);
// ptr1 is now nullptr

// ptr2 automatically freed when it goes out of scope

// Make unique (preferred)
auto ptr3 = make_unique<int>(20);
```

### shared_ptr

```cpp
// Shared ownership - reference counting
shared_ptr<int> ptr1 = make_shared<int>(10);
shared_ptr<int> ptr2 = ptr1;    // Reference count = 2

cout << ptr1.use_count();       // 2

ptr1.reset();                   // Reference count = 1
// Memory freed when all pointers gone
```

### Comparison

| Feature      | unique_ptr   | shared_ptr      |
| ------------ | ------------ | --------------- |
| Ownership    | Exclusive    | Shared          |
| Ref counting | No           | Yes             |
| Overhead     | Low          | Medium          |
| Use case     | Single owner | Multiple owners |

---

## Memory Leaks

### Example 1: Unreachable Pointer

```cpp
// LEAK!
void leak1() {
    int* ptr = new int(10);
    ptr = new int(20);      // Original memory lost
    delete ptr;
}

// Fixed:
void noLeak1() {
    int* ptr = new int(10);
    delete ptr;
    ptr = new int(20);
    delete ptr;
}

// Or better:
void noLeak1Better() {
    auto ptr = make_unique<int>(10);
    // Automatically freed
}
```

### Example 2: Early Return

```cpp
// LEAK!
void leak2() {
    int* ptr = new int(10);
    if (ptr == nullptr) return;  // Memory leaked!
    delete ptr;
}

// Fixed:
void noLeak2() {
    auto ptr = make_unique<int>(10);  // Auto cleanup
    if (ptr == nullptr) return;        // Safe now
}
```

### Example 3: Exception

```cpp
// LEAK!
void leak3() {
    int* ptr = new int(10);
    risky_function();        // Throws exception
    delete ptr;              // Never reached
}

// Fixed:
void noLeak3() {
    auto ptr = make_unique<int>(10);  // Cleaned up even on exception
    risky_function();
}
```

---

## Memory Problems

### Stack Overflow

```cpp
// CRASH!
void infiniteRecursion() {
    int large_array[10000];
    infiniteRecursion();  // Stack exhausted
}

// Solution: Use heap
void noStackOverflow() {
    auto arr = make_unique<int[]>(10000);
    // Handle recursion more carefully
}
```

### Buffer Overflow

```cpp
// CRASH or VULNERABILITY!
char buffer[10];
strcpy(buffer, "This is a very long string");  // Writes past buffer

// Fixed:
char buffer[10];
strncpy(buffer, "hello", 9);
buffer[9] = '\0';

// Or use string
string buffer = "hello";  // Safe
```

### Dangling Pointer

```cpp
// BUG!
int* getDanglingPointer() {
    int x = 10;
    return &x;              // Returns address of local variable!
}

void oops() {
    int* ptr = getDanglingPointer();
    cout << *ptr;           // Undefined behavior
}

// Fixed:
unique_ptr<int> getSafePointer() {
    return make_unique<int>(10);  // Safe allocation
}
```

---

## Garbage Collection

### Python (Automatic)

```python
# Python uses reference counting
class Node:
    def __init__(self, value):
        self.value = value
        self.next = None

node1 = Node(10)
node2 = Node(20)
node1.next = node2

# When node1 and node2 go out of scope,
# Python's garbage collector frees memory automatically
```

### Java (Automatic)

```java
// Java manages memory automatically
class Node {
    int value;
    Node next;

    Node(int value) {
        this.value = value;
    }
}

Node node1 = new Node(10);
Node node2 = new Node(20);

// When no references exist, garbage collector frees memory
```

### C++ (Manual or Smart Pointers)

```cpp
// Manual (error-prone)
int* ptr = new int(10);
delete ptr;

// Smart pointers (recommended)
auto ptr = make_unique<int>(10);  // Auto freed
```

---

## Best Practices

### 1. Use Smart Pointers

```cpp
// ❌ Avoid raw pointers for ownership
int* ptr = new int(10);
delete ptr;

// ✅ Use smart pointers
auto ptr = make_unique<int>(10);
```

### 2. RAII Pattern

```cpp
// Resource Acquisition Is Initialization
class File {
    FILE* file;

public:
    File(const string& name) {
        file = fopen(name.c_str(), "r");
    }

    ~File() {
        if (file) fclose(file);
    }
};

void readFile() {
    File f("data.txt");     // Acquired
    // Use f
}                           // Released automatically
```

### 3. Const Correctness

```cpp
const int* ptr1;          // Pointer to const int
int* const ptr2;          // Const pointer to int
const int* const ptr3;    // Const pointer to const int
```

### 4. Reference instead of Pointer

```cpp
// When you always need valid object, use reference
void process(const vector<int>& arr) {  // Reference
    // arr always valid, can't be nullptr
}
```

---

## Problems

### 1. Find Memory Leak ⭐⭐⭐⭐

```cpp
// Which is the leak?
class LinkedList {
    struct Node {
        int data;
        Node* next;
    };

    Node* head;

public:
    ~LinkedList() {
        // LEAK! No cleanup!
    }
};

// Fixed:
~LinkedList() {
    while (head) {
        Node* temp = head;
        head = head->next;
        delete temp;
    }
}

// Better:
void deleteList() {
    while (head) {
        Node* temp = head;
        head = head->next;
        delete temp;
    }
}
```

---

## TCS NQT Tips

1. **Always pair new with delete**
2. **Use smart pointers** - simpler, safer
3. **Delete pointers to arrays** with `delete[]`
4. **Set to nullptr** after deletion
5. **Avoid dangling pointers** - don't return local addresses
6. **Stack allocation** when size known and small
7. **Heap allocation** for large or dynamic data
8. **RAII pattern** - acquire in constructor, release in destructor

---

## Memory Debugging Tools

### Valgrind (Linux)

```bash
valgrind --leak-check=full ./program
```

### AddressSanitizer (All platforms)

```bash
g++ -fsanitize=address -g program.cpp
./a.out
```

---

## Comparison: Stack vs Heap

| Feature      | Stack            | Heap         |
| ------------ | ---------------- | ------------ |
| Allocation   | Automatic        | Manual (C++) |
| Deallocation | Automatic        | Manual (C++) |
| Size         | Limited (few MB) | Large        |
| Speed        | Very fast        | Slower       |
| Contiguous   | Yes              | Fragmented   |
| Thread-safe  | Yes              | No           |
| Use for      | Local variables  | Dynamic data |

---

**Master memory management for robust C++ code!** 💾
