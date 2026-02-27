# 📘 C++ Programming - Complete Basics Guide

## Table of Contents

1. [Introduction](#introduction)
2. [Setup & First Program](#setup--first-program)
3. [Input/Output (cin/cout)](#inputoutput-cincout)
4. [Data Types & Variables](#data-types--variables)
5. [Operators](#operators)
6. [Control Structures](#control-structures)
7. [Functions](#functions)
8. [Arrays & Vectors](#arrays--vectors)
9. [Strings](#strings)
10. [Practice Problems](#practice-problems)

---

## Introduction

**C++** is a powerful, object-oriented programming language that extends C with classes, STL, and more features.

### Why Learn C++?

- ✅ High performance (games, systems)
- ✅ Object-Oriented Programming
- ✅ STL (Standard Template Library)
- ✅ Competitive programming favorite
- ✅ Heavily used in TCS NQT

### Real-world Analogy

If C is a **manual car**, C++ is a **sports car with both manual and automatic options**. You get C's power plus modern features like automatic memory management (smart pointers), containers (vectors, maps), and OOP.

---

## Setup & First Program

### First Program: Hello World

```cpp
#include <iostream>  // For input/output
using namespace std; // Use standard namespace

int main() {
    cout << "Hello, World!" << endl;  // Output
    return 0;
}
```

**Compilation & Execution:**

```bash
g++ hello.cpp -o hello    # Compile
./hello                   # Execute (Linux/Mac)
hello.exe                 # Execute (Windows)
```

**Output:**

```
Hello, World!
```

**Key Differences from C:**

- `#include <iostream>` instead of `<stdio.h>`
- `cout` instead of `printf`
- `cin` instead of `scanf`
- `using namespace std;` for convenience

---

## Input/Output (cin/cout)

### Output: cout

```cpp
#include <iostream>
#include <iomanip>  // For formatting
using namespace std;

int main() {
    int num = 42;
    float price = 99.99;
    char ch = 'Z';
    string name = "Alice";

    // Basic output
    cout << "Number: " << num << endl;
    cout << "Price: " << price << endl;
    cout << "Character: " << ch << endl;
    cout << "Name: " << name << endl;

    // Formatting decimals
    cout << fixed << setprecision(2);
    cout << "Formatted price: " << price << endl;

    // Multiple values in one line
    cout << "Values: " << num << ", " << price << ", " << ch << endl;

    // Without newline
    cout << "Same line ";
    cout << "continued" << endl;

    return 0;
}
```

**Output:**

```
Number: 42
Price: 99.99
Character: Z
Name: Alice
Formatted price: 99.99
Values: 42, 99.99, Z
Same line continued
```

### Input: cin

```cpp
#include <iostream>
using namespace std;

int main() {
    int age;
    float height;
    char initial;
    string name;

    cout << "Enter age: ";
    cin >> age;

    cout << "Enter height: ";
    cin >> height;

    cout << "Enter initial: ";
    cin >> initial;

    cout << "Enter name (no spaces): ";
    cin >> name;

    cout << "\nYou entered:" << endl;
    cout << "Age: " << age << endl;
    cout << "Height: " << height << endl;
    cout << "Initial: " << initial << endl;
    cout << "Name: " << name << endl;

    // Reading line with spaces
    cin.ignore();  // Clear newline from buffer
    cout << "\nEnter full name: ";
    getline(cin, name);
    cout << "Full name: " << name << endl;

    return 0;
}
```

**Advantages over scanf:**

- No format specifiers needed
- No & operator required
- Type-safe
- Easier to chain: `cin >> a >> b >> c;`

---

## Data Types & Variables

### Primitive Data Types

| Data Type      | Size (bytes) | Range             | Example                     |
| -------------- | ------------ | ----------------- | --------------------------- |
| `bool`         | 1            | true/false        | `bool flag = true;`         |
| `char`         | 1            | -128 to 127       | `char ch = 'A';`            |
| `int`          | 4            | -2³¹ to 2³¹-1     | `int num = 100;`            |
| `unsigned int` | 4            | 0 to 2³²-1        | `unsigned int count = 500;` |
| `short`        | 2            | -32,768 to 32,767 | `short s = 1000;`           |
| `long`         | 4/8          | Large range       | `long l = 100000L;`         |
| `long long`    | 8            | -2⁶³ to 2⁶³-1     | `long long ll = 1e18;`      |
| `float`        | 4            | 6-7 digits        | `float f = 3.14f;`          |
| `double`       | 8            | 15-16 digits      | `double d = 3.14159;`       |

### Variable Declaration & Initialization

```cpp
#include <iostream>
using namespace std;

int main() {
    // Declaration
    int age;
    float salary;
    char grade;
    bool isPassed;

    // Initialization
    age = 25;
    salary = 50000.50;
    grade = 'A';
    isPassed = true;

    // Declaration + Initialization
    int count = 10;
    double pi = 3.14159;
    string name = "Alice";

    // Multiple declarations
    int a = 5, b = 10, c = 15;

    // Constants
    const int MAX_SIZE = 100;
    const double E = 2.71828;

    // Auto keyword (C++11) - type inference
    auto x = 10;        // int
    auto y = 3.14;      // double
    auto str = "Hello"; // const char*

    cout << "Age: " << age << endl;
    cout << "Name: " << name << endl;
    cout << "Is Passed: " << isPassed << endl;

    return 0;
}
```

**Time Complexity:** O(1)  
**Space Complexity:** O(1)

---

## Operators

### All Operators (Similar to C)

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10, b = 3;

    // Arithmetic
    cout << "a + b = " << (a + b) << endl;  // 13
    cout << "a - b = " << (a - b) << endl;  // 7
    cout << "a * b = " << (a * b) << endl;  // 30
    cout << "a / b = " << (a / b) << endl;  // 3
    cout << "a % b = " << (a % b) << endl;  // 1

    // Relational
    cout << "a == b: " << (a == b) << endl;  // 0 (false)
    cout << "a != b: " << (a != b) << endl;  // 1 (true)
    cout << "a > b: " << (a > b) << endl;    // 1 (true)

    // Logical
    cout << "a && b: " << (a && b) << endl;  // 1 (true)
    cout << "a || b: " << (a || b) << endl;  // 1 (true)
    cout << "!a: " << (!a) << endl;          // 0 (false)

    // Bitwise
    cout << "a & b: " << (a & b) << endl;    // AND
    cout << "a | b: " << (a | b) << endl;    // OR
    cout << "a ^ b: " << (a ^ b) << endl;    // XOR
    cout << "~a: " << (~a) << endl;          // NOT
    cout << "a << 1: " << (a << 1) << endl;  // Left shift (20)
    cout << "a >> 1: " << (a >> 1) << endl;  // Right shift (5)

    return 0;
}
```

---

## Control Structures

### 1. If-Else

```cpp
#include <iostream>
using namespace std;

int main() {
    int marks;
    cout << "Enter marks: ";
    cin >> marks;

    // if-else ladder
    if (marks >= 90) {
        cout << "Grade: A+" << endl;
    } else if (marks >= 80) {
        cout << "Grade: A" << endl;
    } else if (marks >= 70) {
        cout << "Grade: B" << endl;
    } else if (marks >= 60) {
        cout << "Grade: C" << endl;
    } else if (marks >= 40) {
        cout << "Grade: D" << endl;
    } else {
        cout << "Grade: F (Fail)" << endl;
    }

    // Ternary operator
    string result = (marks >= 40) ? "Pass" : "Fail";
    cout << "Result: " << result << endl;

    return 0;
}
```

### 2. Switch-Case

```cpp
#include <iostream>
using namespace std;

int main() {
    char operation;
    int a = 10, b = 5;

    cout << "Enter operation (+, -, *, /): ";
    cin >> operation;

    switch(operation) {
        case '+':
            cout << a << " + " << b << " = " << (a + b) << endl;
            break;
        case '-':
            cout << a << " - " << b << " = " << (a - b) << endl;
            break;
        case '*':
            cout << a << " * " << b << " = " << (a * b) << endl;
            break;
        case '/':
            if (b != 0) {
                cout << a << " / " << b << " = " << (a / b) << endl;
            } else {
                cout << "Division by zero!" << endl;
            }
            break;
        default:
            cout << "Invalid operation!" << endl;
    }

    return 0;
}
```

### 3. Loops

#### For Loop

```cpp
#include <iostream>
using namespace std;

int main() {
    // Traditional for loop
    for (int i = 1; i <= 10; i++) {
        cout << i << " ";
    }
    cout << endl;

    // Range-based for loop (C++11) - with array
    int arr[] = {10, 20, 30, 40, 50};
    cout << "Array elements: ";
    for (int element : arr) {
        cout << element << " ";
    }
    cout << endl;

    // Nested loops - pattern
    int n = 5;
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            cout << "* ";
        }
        cout << endl;
    }

    return 0;
}
```

**Output:**

```
1 2 3 4 5 6 7 8 9 10
Array elements: 10 20 30 40 50
*
* *
* * *
* * * *
* * * * *
```

#### While & Do-While

```cpp
#include <iostream>
using namespace std;

int main() {
    // While loop
    int i = 1;
    cout << "While loop: ";
    while (i <= 5) {
        cout << i << " ";
        i++;
    }
    cout << endl;

    // Do-while loop
    int num;
    do {
        cout << "Enter a positive number: ";
        cin >> num;
        if (num <= 0) {
            cout << "Invalid! Try again." << endl;
        }
    } while (num <= 0);

    cout << "You entered: " << num << endl;

    return 0;
}
```

---

## Functions

### Basic Functions

```cpp
#include <iostream>
using namespace std;

// Function prototypes
int add(int a, int b);
void greet(string name);
int factorial(int n);
bool isPrime(int n);

int main() {
    cout << "5 + 3 = " << add(5, 3) << endl;

    greet("Alice");

    cout << "Factorial of 5 = " << factorial(5) << endl;

    cout << "Is 7 prime? " << (isPrime(7) ? "Yes" : "No") << endl;

    return 0;
}

// Function definitions
int add(int a, int b) {
    return a + b;
}

void greet(string name) {
    cout << "Hello, " << name << "!" << endl;
}

int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

bool isPrime(int n) {
    if (n <= 1) return false;
    if (n == 2) return true;
    if (n % 2 == 0) return false;

    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) return false;
    }
    return true;
}
```

### Function Overloading

```cpp
#include <iostream>
using namespace std;

// Same function name, different parameters
int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}

int add(int a, int b, int c) {
    return a + b + c;
}

int main() {
    cout << "add(5, 3) = " << add(5, 3) << endl;           // Calls int version
    cout << "add(5.5, 3.2) = " << add(5.5, 3.2) << endl;   // Calls double version
    cout << "add(5, 3, 2) = " << add(5, 3, 2) << endl;     // Calls 3-param version

    return 0;
}
```

**Output:**

```
add(5, 3) = 8
add(5.5, 3.2) = 8.7
add(5, 3, 2) = 10
```

### Pass by Reference

```cpp
#include <iostream>
using namespace std;

// Pass by value - doesn't modify original
void incrementByValue(int x) {
    x++;
    cout << "Inside function: " << x << endl;
}

// Pass by reference - modifies original
void incrementByReference(int &x) {
    x++;
    cout << "Inside function: " << x << endl;
}

int main() {
    int num = 10;

    cout << "Original: " << num << endl;
    incrementByValue(num);
    cout << "After pass by value: " << num << endl;

    incrementByReference(num);
    cout << "After pass by reference: " << num << endl;

    return 0;
}
```

**Output:**

```
Original: 10
Inside function: 11
After pass by value: 10
Inside function: 11
After pass by reference: 11
```

---

## Arrays & Vectors

### Traditional Arrays

```cpp
#include <iostream>
using namespace std;

int main() {
    // Array declaration and initialization
    int arr[5] = {10, 20, 30, 40, 50};

    // Access elements
    cout << "First element: " << arr[0] << endl;
    cout << "Last element: " << arr[4] << endl;

    // Traversal
    cout << "All elements: ";
    for (int i = 0; i < 5; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;

    // Range-based for loop
    cout << "Using range-based loop: ";
    for (int element : arr) {
        cout << element << " ";
    }
    cout << endl;

    // 2D Array
    int matrix[3][3] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    cout << "Matrix:" << endl;
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            cout << matrix[i][j] << " ";
        }
        cout << endl;
    }

    return 0;
}
```

### Vectors (Dynamic Arrays)

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    // Vector declaration
    vector<int> vec;

    // Add elements
    vec.push_back(10);
    vec.push_back(20);
    vec.push_back(30);

    // Access elements
    cout << "First element: " << vec[0] << endl;
    cout << "Size: " << vec.size() << endl;

    // Initialization with values
    vector<int> numbers = {1, 2, 3, 4, 5};

    // Traversal
    cout << "Vector elements: ";
    for (int i = 0; i < numbers.size(); i++) {
        cout << numbers[i] << " ";
    }
    cout << endl;

    // Range-based loop
    cout << "Using range-based loop: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;

    // Vector operations
    numbers.pop_back();  // Remove last element
    cout << "After pop_back: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;

    // Insert at position
    numbers.insert(numbers.begin() + 2, 99);  // Insert 99 at index 2
    cout << "After insert: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;

    // Clear vector
    numbers.clear();
    cout << "Size after clear: " << numbers.size() << endl;

    return 0;
}
```

**Advantages of Vectors:**

- ✅ Dynamic size
- ✅ Built-in functions (push_back, pop_back, size, etc.)
- ✅ Bounds checking with .at()
- ✅ Easy to pass to functions

**Time Complexity:**

- Access: O(1)
- push_back: O(1) amortized
- pop_back: O(1)
- insert: O(n)

---

## Strings

### C++ String Class

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    // String declaration
    string str1 = "Hello";
    string str2 = "World";

    // String input
    string name;
    cout << "Enter name: ";
    cin >> name;  // Reads until space
    cout << "Hello, " << name << endl;

    // Read line with spaces
    cin.ignore();  // Clear newline
    cout << "Enter full name: ";
    getline(cin, name);
    cout << "Full name: " << name << endl;

    // String operations
    cout << "\nString Operations:" << endl;

    // Length
    cout << "Length of '" << str1 << "': " << str1.length() << endl;

    // Concatenation
    string combined = str1 + " " + str2;
    cout << "Combined: " << combined << endl;

    // Append
    str1.append(" Everyone");
    cout << "After append: " << str1 << endl;

    // Substring
    string sub = combined.substr(0, 5);  // From index 0, length 5
    cout << "Substring: " << sub << endl;

    // Find
    size_t pos = combined.find("World");
    cout << "'World' found at position: " << pos << endl;

    // Replace
    string text = "Hello World";
    text.replace(6, 5, "C++");  // Replace 5 chars from position 6
    cout << "After replace: " << text << endl;

    // Character access
    cout << "First char: " << combined[0] << endl;

    // Compare
    if (str1 == str2) {
        cout << "Strings are equal" << endl;
    } else {
        cout << "Strings are not equal" << endl;
    }

    // Convert to uppercase
    string upper = "hello";
    for (char &c : upper) {
        c = toupper(c);
    }
    cout << "Uppercase: " << upper << endl;

    return 0;
}
```

### String Common Operations

```cpp
#include <iostream>
#include <string>
#include <algorithm>  // For reverse, sort
using namespace std;

int main() {
    string str = "programming";

    // Reverse
    string rev = str;
    reverse(rev.begin(), rev.end());
    cout << "Reversed: " << rev << endl;

    // Sort
    string sorted = str;
    sort(sorted.begin(), sorted.end());
    cout << "Sorted: " << sorted << endl;

    // Check palindrome
    string word = "racecar";
    string reversed = word;
    reverse(reversed.begin(), reversed.end());

    if (word == reversed) {
        cout << word << " is a palindrome" << endl;
    }

    // Count vowels
    int vowelCount = 0;
    for (char c : str) {
        c = tolower(c);
        if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u') {
            vowelCount++;
        }
    }
    cout << "Vowels in '" << str << "': " << vowelCount << endl;

    return 0;
}
```

---

## Practice Problems

### Problem 1: Prime Number Check

```cpp
#include <iostream>
using namespace std;

bool isPrime(int n) {
    if (n <= 1) return false;
    if (n == 2) return true;
    if (n % 2 == 0) return false;

    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) return false;
    }
    return true;
}

int main() {
    int num;
    cout << "Enter a number: ";
    cin >> num;

    if (isPrime(num)) {
        cout << num << " is prime" << endl;
    } else {
        cout << num << " is not prime" << endl;
    }

    // Print all primes up to n
    cout << "Primes up to " << num << ": ";
    for (int i = 2; i <= num; i++) {
        if (isPrime(i)) {
            cout << i << " ";
        }
    }
    cout << endl;

    return 0;
}
```

**Time Complexity:** O(√n) per number  
**Space Complexity:** O(1)

### Problem 2: Fibonacci Series

```cpp
#include <iostream>
#include <vector>
using namespace std;

// Iterative approach
vector<int> fibonacciIterative(int n) {
    vector<int> fib;
    if (n >= 1) fib.push_back(0);
    if (n >= 2) fib.push_back(1);

    for (int i = 2; i < n; i++) {
        fib.push_back(fib[i-1] + fib[i-2]);
    }

    return fib;
}

// Recursive approach
int fibRecursive(int n) {
    if (n <= 1) return n;
    return fibRecursive(n-1) + fibRecursive(n-2);
}

int main() {
    int n = 10;

    // Iterative
    cout << "Fibonacci (Iterative): ";
    vector<int> fib = fibonacciIterative(n);
    for (int num : fib) {
        cout << num << " ";
    }
    cout << endl;

    // Recursive
    cout << "Fibonacci (Recursive): ";
    for (int i = 0; i < n; i++) {
        cout << fibRecursive(i) << " ";
    }
    cout << endl;

    return 0;
}
```

**Time Complexity:**

- Iterative: O(n)
- Recursive: O(2ⁿ) - Very slow!

**Space Complexity:**

- Iterative: O(n) for vector
- Recursive: O(n) for call stack

### Problem 3: Array Rotation

```cpp
#include <iostream>
#include <vector>
using namespace std;

// Rotate array left by d positions
vector<int> rotateLeft(vector<int> arr, int d) {
    int n = arr.size();
    d = d % n;  // Handle d > n

    vector<int> rotated;

    // Add elements from d to end
    for (int i = d; i < n; i++) {
        rotated.push_back(arr[i]);
    }

    // Add elements from start to d
    for (int i = 0; i < d; i++) {
        rotated.push_back(arr[i]);
    }

    return rotated;
}

int main() {
    vector<int> arr = {1, 2, 3, 4, 5};
    int d = 2;

    cout << "Original array: ";
    for (int num : arr) {
        cout << num << " ";
    }
    cout << endl;

    vector<int> rotated = rotateLeft(arr, d);

    cout << "After rotating left by " << d << ": ";
    for (int num : rotated) {
        cout << num << " ";
    }
    cout << endl;

    return 0;
}
```

**Output:**

```
Original array: 1 2 3 4 5
After rotating left by 2: 3 4 5 1 2
```

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

### Problem 4: Palindrome String

```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

bool isPalindrome(string str) {
    string reversed = str;
    reverse(reversed.begin(), reversed.end());
    return str == reversed;
}

// Without creating new string (Two Pointer)
bool isPalindromeTwoPointer(string str) {
    int left = 0;
    int right = str.length() - 1;

    while (left < right) {
        if (str[left] != str[right]) {
            return false;
        }
        left++;
        right--;
    }

    return true;
}

int main() {
    string str;
    cout << "Enter a string: ";
    cin >> str;

    if (isPalindrome(str)) {
        cout << str << " is a palindrome" << endl;
    } else {
        cout << str << " is not a palindrome" << endl;
    }

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1) for two-pointer, O(n) for reverse method

---

## Common Mistakes & Tips

### Mistakes to Avoid:

1. **Vector out of bounds:**

```cpp
❌ vector<int> v; v[0] = 10;  // Error! Vector is empty
✅ vector<int> v; v.push_back(10);  // Correct
```

2. **String input with spaces:**

```cpp
❌ cin >> name;  // Reads only until space
✅ getline(cin, name);  // Reads full line
```

3. **Forgetting namespace:**

```cpp
❌ cout << "Hello";  // Error if no 'using namespace std;'
✅ std::cout << "Hello";  // Always works
```

4. **Integer overflow:**

```cpp
❌ int fact = 1; for(int i=1; i<=20; i++) fact *= i;
✅ long long fact = 1; for(int i=1; i<=20; i++) fact *= i;
```

### Pro Tips:

1. **Use vectors instead of arrays** for dynamic size
2. **Use string class** instead of char arrays
3. **Use range-based for loops** when index not needed
4. **Use auto keyword** for complex types
5. **Prefer references** for passing large objects
6. **Use const** for values that don't change
7. **Learn STL basics** (vector, string, algorithm)
8. **Practice fast I/O** for competitive programming

### Fast I/O for Competitive Programming:

```cpp
#include <iostream>
using namespace std;

int main() {
    ios_base::sync_with_stdio(false);  // Disable sync with C
    cin.tie(NULL);  // Untie cin from cout

    // Your code here - I/O will be faster

    return 0;
}
```

---

## Interview Tips for TCS NQT

### C++ Advantages for TCS NQT:

1. **STL** - vectors, sorting, etc. save time
2. **String class** - easier manipulation
3. **Fast I/O** - important for time limits
4. **Function overloading** - cleaner code

### Must Know:

- Input/output (cin/cout)
- Loops and conditionals
- Functions
- Vectors (basics)
- String operations
- Basic STL algorithms (sort, reverse)

### Time Savers:

```cpp
// Quick array initialization
vector<int> arr(n, 0);  // n elements, all 0

// Quick sorting
sort(arr.begin(), arr.end());

// Quick reverse
reverse(str.begin(), str.end());

// Quick min/max
int maximum = *max_element(arr.begin(), arr.end());
int minimum = *min_element(arr.begin(), arr.end());
```

---

**Master C++ basics and leverage STL for faster coding!** 🚀
