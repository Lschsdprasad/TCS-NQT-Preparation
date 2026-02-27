# 📘 C Programming - Complete Basics Guide

## Table of Contents

1. [Introduction](#introduction)
2. [Setup & First Program](#setup--first-program)
3. [Data Types & Variables](#data-types--variables)
4. [Input/Output](#inputoutput)
5. [Operators](#operators)
6. [Control Structures](#control-structures)
7. [Functions](#functions)
8. [Arrays](#arrays)
9. [Strings](#strings)
10. [Practice Problems](#practice-problems)

---

## Introduction

**C** is a general-purpose, procedural programming language. It's the foundation for many modern programming languages.

### Why Learn C?

- ✅ Foundation for C++, Java, and many others
- ✅ System programming (OS, Embedded systems)
- ✅ Performance-critical applications
- ✅ Understanding memory management
- ✅ Frequently asked in TCS NQT

### Real-world Analogy

Think of C as **learning to drive a manual transmission car**. It gives you complete control but requires understanding of internals. Higher-level languages are like automatic cars - easier but less control.

---

## Setup & First Program

### Compilation Process

```
Source Code (.c) → Preprocessor → Compiler → Assembler → Linker → Executable (.exe)
```

### First Program: Hello World

```c
#include <stdio.h>  // Preprocessor directive - includes standard I/O library

int main() {        // Main function - program starts here
    printf("Hello, World!\n");  // Print to console
    return 0;       // Return success status to OS
}
```

**Compilation & Execution:**

```bash
gcc hello.c -o hello    # Compile
./hello                 # Execute (Linux/Mac)
hello.exe              # Execute (Windows)
```

**Output:**

```
Hello, World!
```

---

## Data Types & Variables

### Primitive Data Types

| Data Type       | Size (bytes) | Range                           | Format Specifier |
| --------------- | ------------ | ------------------------------- | ---------------- |
| `char`          | 1            | -128 to 127                     | `%c`             |
| `unsigned char` | 1            | 0 to 255                        | `%c`             |
| `int`           | 4            | -2,147,483,648 to 2,147,483,647 | `%d`             |
| `unsigned int`  | 4            | 0 to 4,294,967,295              | `%u`             |
| `short`         | 2            | -32,768 to 32,767               | `%hd`            |
| `long`          | 4/8          | Large range                     | `%ld`            |
| `float`         | 4            | 6-7 decimal digits              | `%f`             |
| `double`        | 8            | 15-16 decimal digits            | `%lf`            |

### Variable Declaration & Initialization

```c
#include <stdio.h>

int main() {
    // Declaration
    int age;
    float salary;
    char grade;

    // Initialization
    age = 25;
    salary = 50000.50;
    grade = 'A';

    // Declaration + Initialization
    int count = 10;
    double pi = 3.14159;
    char letter = 'X';

    // Constants
    const int MAX_SIZE = 100;  // Cannot be changed

    printf("Age: %d\n", age);
    printf("Salary: %.2f\n", salary);
    printf("Grade: %c\n", grade);

    return 0;
}
```

**Output:**

```
Age: 25
Salary: 50000.50
Grade: A
```

**Time Complexity:** O(1) - Variable operations are constant time  
**Space Complexity:** O(1) - Fixed memory allocation

---

## Input/Output

### Output: printf()

```c
#include <stdio.h>

int main() {
    int num = 42;
    float price = 99.99;
    char ch = 'Z';

    // Basic output
    printf("Number: %d\n", num);
    printf("Price: %f\n", price);
    printf("Price: %.2f\n", price);  // 2 decimal places
    printf("Character: %c\n", ch);

    // Multiple values
    printf("Values: %d, %.2f, %c\n", num, price, ch);

    // Width specification
    printf("Number: %5d\n", num);    // Right-aligned, width 5
    printf("Number: %-5d\n", num);   // Left-aligned, width 5

    return 0;
}
```

### Input: scanf()

```c
#include <stdio.h>

int main() {
    int age;
    float height;
    char initial;

    printf("Enter age: ");
    scanf("%d", &age);      // & is address-of operator

    printf("Enter height: ");
    scanf("%f", &height);

    printf("Enter initial: ");
    scanf(" %c", &initial); // Space before %c to consume newline

    printf("\nYou entered:\n");
    printf("Age: %d\n", age);
    printf("Height: %.2f\n", height);
    printf("Initial: %c\n", initial);

    return 0;
}
```

**Common Mistake:**

```c
❌ scanf("%d", age);      // Wrong - missing &
✅ scanf("%d", &age);     // Correct - need address
```

---

## Operators

### 1. Arithmetic Operators

```c
#include <stdio.h>

int main() {
    int a = 10, b = 3;

    printf("Addition: %d + %d = %d\n", a, b, a + b);       // 13
    printf("Subtraction: %d - %d = %d\n", a, b, a - b);    // 7
    printf("Multiplication: %d * %d = %d\n", a, b, a * b); // 30
    printf("Division: %d / %d = %d\n", a, b, a / b);       // 3 (integer)
    printf("Modulus: %d %% %d = %d\n", a, b, a % b);       // 1

    // Float division
    printf("Float Division: %.2f\n", (float)a / b);        // 3.33

    return 0;
}
```

### 2. Relational Operators

```c
#include <stdio.h>

int main() {
    int x = 5, y = 10;

    printf("%d == %d: %d\n", x, y, x == y);  // 0 (false)
    printf("%d != %d: %d\n", x, y, x != y);  // 1 (true)
    printf("%d < %d: %d\n", x, y, x < y);    // 1 (true)
    printf("%d > %d: %d\n", x, y, x > y);    // 0 (false)
    printf("%d <= %d: %d\n", x, y, x <= y);  // 1 (true)
    printf("%d >= %d: %d\n", x, y, x >= y);  // 0 (false)

    return 0;
}
```

### 3. Logical Operators

```c
#include <stdio.h>

int main() {
    int a = 1, b = 0;  // 1 = true, 0 = false

    printf("AND: %d && %d = %d\n", a, b, a && b);  // 0
    printf("OR: %d || %d = %d\n", a, b, a || b);   // 1
    printf("NOT: !%d = %d\n", a, !a);               // 0

    return 0;
}
```

### 4. Increment/Decrement

```c
#include <stdio.h>

int main() {
    int x = 5;

    printf("Original: %d\n", x);      // 5
    printf("Post-increment: %d\n", x++);  // 5 (then x becomes 6)
    printf("After: %d\n", x);         // 6

    printf("Pre-increment: %d\n", ++x);   // 7 (x becomes 7 first)
    printf("After: %d\n", x);         // 7

    printf("Post-decrement: %d\n", x--);  // 7 (then x becomes 6)
    printf("After: %d\n", x);         // 6

    return 0;
}
```

**Key Difference:**

- `x++` → Use current value, then increment
- `++x` → Increment first, then use value

---

## Control Structures

### 1. If-Else Statement

```c
#include <stdio.h>

int main() {
    int marks;

    printf("Enter marks: ");
    scanf("%d", &marks);

    // Simple if
    if (marks >= 40) {
        printf("Pass\n");
    }

    // if-else
    if (marks >= 40) {
        printf("Pass\n");
    } else {
        printf("Fail\n");
    }

    // else-if ladder
    if (marks >= 90) {
        printf("Grade: A+\n");
    } else if (marks >= 80) {
        printf("Grade: A\n");
    } else if (marks >= 70) {
        printf("Grade: B\n");
    } else if (marks >= 60) {
        printf("Grade: C\n");
    } else if (marks >= 40) {
        printf("Grade: D\n");
    } else {
        printf("Grade: F (Fail)\n");
    }

    // Ternary operator
    char* result = (marks >= 40) ? "Pass" : "Fail";
    printf("Result: %s\n", result);

    return 0;
}
```

**Time Complexity:** O(1) - All conditions checked in constant time

### 2. Switch-Case Statement

```c
#include <stdio.h>

int main() {
    int day;

    printf("Enter day number (1-7): ");
    scanf("%d", &day);

    switch(day) {
        case 1:
            printf("Monday\n");
            break;
        case 2:
            printf("Tuesday\n");
            break;
        case 3:
            printf("Wednesday\n");
            break;
        case 4:
            printf("Thursday\n");
            break;
        case 5:
            printf("Friday\n");
            break;
        case 6:
            printf("Saturday\n");
            break;
        case 7:
            printf("Sunday\n");
            break;
        default:
            printf("Invalid day\n");
    }

    return 0;
}
```

**Important:** Always use `break` to prevent fall-through!

### 3. Loops

#### For Loop

```c
#include <stdio.h>

int main() {
    // Print 1 to 10
    for (int i = 1; i <= 10; i++) {
        printf("%d ", i);
    }
    printf("\n");

    // Sum of first N numbers
    int n = 10, sum = 0;
    for (int i = 1; i <= n; i++) {
        sum += i;
    }
    printf("Sum of 1 to %d: %d\n", n, sum);

    return 0;
}
```

**Time Complexity:** O(n) where n is loop iterations

#### While Loop

```c
#include <stdio.h>

int main() {
    int i = 1;

    // Print 1 to 5
    while (i <= 5) {
        printf("%d ", i);
        i++;
    }
    printf("\n");

    // Factorial
    int n = 5, fact = 1;
    i = 1;
    while (i <= n) {
        fact *= i;
        i++;
    }
    printf("Factorial of %d: %d\n", n, fact);

    return 0;
}
```

#### Do-While Loop

```c
#include <stdio.h>

int main() {
    int num;

    // Input validation - executes at least once
    do {
        printf("Enter a positive number: ");
        scanf("%d", &num);

        if (num <= 0) {
            printf("Invalid! Try again.\n");
        }
    } while (num <= 0);

    printf("You entered: %d\n", num);

    return 0;
}
```

**Key Difference:** `do-while` executes at least once, even if condition is false initially.

#### Nested Loops (Pattern Printing)

```c
#include <stdio.h>

int main() {
    int n = 5;

    // Right triangle pattern
    printf("Pattern 1:\n");
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    // Square pattern
    printf("\nPattern 2:\n");
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            printf("* ");
        }
        printf("\n");
    }

    // Number pattern
    printf("\nPattern 3:\n");
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d ", j);
        }
        printf("\n");
    }

    return 0;
}
```

**Output:**

```
Pattern 1:
*
* *
* * *
* * * *
* * * * *

Pattern 2:
* * * * *
* * * * *
* * * * *
* * * * *
* * * * *

Pattern 3:
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

**Time Complexity:** O(n²) for nested loops

#### Break and Continue

```c
#include <stdio.h>

int main() {
    // Break: Exit loop immediately
    printf("Break example:\n");
    for (int i = 1; i <= 10; i++) {
        if (i == 6) {
            break;  // Stop at 6
        }
        printf("%d ", i);
    }
    printf("\n");

    // Continue: Skip current iteration
    printf("\nContinue example:\n");
    for (int i = 1; i <= 10; i++) {
        if (i % 2 == 0) {
            continue;  // Skip even numbers
        }
        printf("%d ", i);
    }
    printf("\n");

    return 0;
}
```

**Output:**

```
Break example:
1 2 3 4 5

Continue example:
1 3 5 7 9
```

---

## Functions

### Function Basics

```c
#include <stdio.h>

// Function declaration (prototype)
int add(int a, int b);
void greet(char name[]);
int factorial(int n);

int main() {
    int result = add(5, 3);
    printf("5 + 3 = %d\n", result);

    greet("Alice");

    int fact = factorial(5);
    printf("Factorial of 5 = %d\n", fact);

    return 0;
}

// Function definition
int add(int a, int b) {
    return a + b;
}

void greet(char name[]) {
    printf("Hello, %s!\n", name);
}

int factorial(int n) {
    int result = 1;
    for (int i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}
```

**Output:**

```
5 + 3 = 8
Hello, Alice!
Factorial of 5 = 120
```

### Recursion

```c
#include <stdio.h>

// Recursive factorial
int factorialRecursive(int n) {
    // Base case
    if (n == 0 || n == 1) {
        return 1;
    }
    // Recursive case
    return n * factorialRecursive(n - 1);
}

// Fibonacci using recursion
int fibonacci(int n) {
    if (n <= 1) {
        return n;
    }
    return fibonacci(n - 1) + fibonacci(n - 2);
}

int main() {
    printf("Factorial of 5: %d\n", factorialRecursive(5));

    printf("Fibonacci series (first 10):\n");
    for (int i = 0; i < 10; i++) {
        printf("%d ", fibonacci(i));
    }
    printf("\n");

    return 0;
}
```

**Output:**

```
Factorial of 5: 120
Fibonacci series (first 10):
0 1 1 2 3 5 8 13 21 34
```

**Time Complexity:**

- Factorial: O(n)
- Fibonacci (naive): O(2ⁿ) - Exponential!

**Space Complexity:** O(n) due to recursion call stack

---

## Arrays

### 1D Arrays

```c
#include <stdio.h>

int main() {
    // Array declaration and initialization
    int arr[5] = {10, 20, 30, 40, 50};

    // Access elements
    printf("First element: %d\n", arr[0]);
    printf("Last element: %d\n", arr[4]);

    // Traversal
    printf("All elements: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");

    // Sum of array elements
    int sum = 0;
    for (int i = 0; i < 5; i++) {
        sum += arr[i];
    }
    printf("Sum: %d\n", sum);

    // Find maximum
    int max = arr[0];
    for (int i = 1; i < 5; i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    printf("Maximum: %d\n", max);

    return 0;
}
```

**Time Complexity:** O(n) for traversal  
**Space Complexity:** O(n) for array storage

### Array Input

```c
#include <stdio.h>

int main() {
    int n;
    printf("Enter array size: ");
    scanf("%d", &n);

    int arr[n];

    printf("Enter %d elements:\n", n);
    for (int i = 0; i < n; i++) {
        scanf("%d", &arr[i]);
    }

    printf("You entered: ");
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");

    return 0;
}
```

---

## Strings

### String Basics

```c
#include <stdio.h>
#include <string.h>  // For string functions

int main() {
    // String declaration
    char name[50] = "Alice";
    char greeting[] = "Hello";

    // String input
    char input[100];
    printf("Enter your name: ");
    scanf("%s", input);  // Reads until space
    printf("Hello, %s!\n", input);

    // Read line with spaces
    printf("Enter full name: ");
    scanf(" %[^\n]", input);  // Read until newline
    printf("Full name: %s\n", input);

    // String length
    printf("Length of '%s': %lu\n", name, strlen(name));

    // String copy
    char copy[50];
    strcpy(copy, name);
    printf("Copy: %s\n", copy);

    // String concatenation
    char str1[50] = "Hello";
    char str2[] = " World";
    strcat(str1, str2);
    printf("Concatenated: %s\n", str1);

    // String comparison
    if (strcmp(str1, str2) == 0) {
        printf("Strings are equal\n");
    } else {
        printf("Strings are not equal\n");
    }

    return 0;
}
```

### Character Array vs String

```c
#include <stdio.h>

int main() {
    // String (null-terminated)
    char str[] = "Hello";  // Actually {'H','e','l','l','o','\0'}
    printf("String: %s\n", str);
    printf("Length: %lu\n", strlen(str));  // 5

    // Character array
    char chars[] = {'H', 'e', 'l', 'l', 'o'};  // No '\0'
    // printf("%s", chars);  // Unsafe! No null terminator

    // Character by character access
    for (int i = 0; i < 5; i++) {
        printf("%c", str[i]);
    }
    printf("\n");

    return 0;
}
```

**Important:** Strings in C are null-terminated character arrays. Always ensure '\0' at end!

---

## Practice Problems

### Problem 1: Check Prime Number

```c
#include <stdio.h>

int isPrime(int n) {
    if (n <= 1) return 0;  // Not prime
    if (n == 2) return 1;  // 2 is prime
    if (n % 2 == 0) return 0;  // Even numbers not prime

    // Check odd divisors up to sqrt(n)
    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) {
            return 0;  // Found divisor, not prime
        }
    }
    return 1;  // Prime
}

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);

    if (isPrime(num)) {
        printf("%d is prime\n", num);
    } else {
        printf("%d is not prime\n", num);
    }

    return 0;
}
```

**Time Complexity:** O(√n)  
**Space Complexity:** O(1)

### Problem 2: Reverse Number

```c
#include <stdio.h>

int reverseNumber(int num) {
    int reversed = 0;

    while (num > 0) {
        int digit = num % 10;  // Extract last digit
        reversed = reversed * 10 + digit;  // Append to reversed
        num /= 10;  // Remove last digit
    }

    return reversed;
}

int main() {
    int num = 12345;
    printf("Original: %d\n", num);
    printf("Reversed: %d\n", reverseNumber(num));

    return 0;
}
```

**Output:**

```
Original: 12345
Reversed: 54321
```

**Time Complexity:** O(d) where d is number of digits  
**Space Complexity:** O(1)

### Problem 3: Palindrome Check

```c
#include <stdio.h>

int isPalindrome(int num) {
    int original = num;
    int reversed = 0;

    while (num > 0) {
        reversed = reversed * 10 + (num % 10);
        num /= 10;
    }

    return original == reversed;
}

int main() {
    int num = 12321;

    if (isPalindrome(num)) {
        printf("%d is a palindrome\n", num);
    } else {
        printf("%d is not a palindrome\n", num);
    }

    return 0;
}
```

### Problem 4: Find Second Largest in Array

```c
#include <stdio.h>
#include <limits.h>

int findSecondLargest(int arr[], int n) {
    if (n < 2) return -1;  // Not possible

    int first = INT_MIN, second = INT_MIN;

    for (int i = 0; i < n; i++) {
        if (arr[i] > first) {
            second = first;
            first = arr[i];
        } else if (arr[i] > second && arr[i] != first) {
            second = arr[i];
        }
    }

    return (second == INT_MIN) ? -1 : second;
}

int main() {
    int arr[] = {12, 35, 1, 10, 34, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    int secondLargest = findSecondLargest(arr, n);

    if (secondLargest != -1) {
        printf("Second largest: %d\n", secondLargest);
    } else {
        printf("No second largest element\n");
    }

    return 0;
}
```

**Output:**

```
Second largest: 34
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## Common Mistakes & Tips

### Mistakes to Avoid:

1. **Array bounds:**

```c
❌ int arr[5]; arr[5] = 10;  // Out of bounds! Valid: 0-4
✅ int arr[5]; arr[4] = 10;  // Correct
```

2. **Uninitialized variables:**

```c
❌ int sum; sum += 5;  // Undefined behavior
✅ int sum = 0; sum += 5;  // Always initialize
```

3. **Integer overflow:**

```c
❌ int fact = 1; for(i=1; i<=20; i++) fact *= i;  // Overflow!
✅ long long fact = 1; for(i=1; i<=20; i++) fact *= i;  // Use long long
```

4. **Missing & in scanf:**

```c
❌ scanf("%d", num);  // Wrong
✅ scanf("%d", &num);  // Correct
```

### Pro Tips:

1. **Always check array bounds**
2. **Initialize variables before use**
3. **Use meaningful variable names**
4. **Comment complex logic**
5. **Test with edge cases** (0, negative, large values)
6. **Understand integer division** (5/2 = 2, not 2.5)
7. **Know operator precedence**
8. **Practice typing code** (no autocomplete in exams!)

---

## Interview Tips for TCS NQT

### Most Common Topics:

1. **Pattern Printing** - Master all variations
2. **Prime Numbers** - Multiple approaches
3. **Array Operations** - Search, min/max, sum
4. **Factorial & Fibonacci** - Both iterative and recursive
5. **Number Reversal** - Digit manipulation
6. **Palindrome Check** - Numbers and strings

### Time Management:

- Read both problems first (2-3 minutes)
- Choose easier problem first
- Write pseudocode/approach (2-3 minutes)
- Code + test (remaining time)
- Always test with sample inputs

### Code Quality:

- Use meaningful variable names
- Add comments for complex logic
- Handle edge cases
- Proper indentation
- No syntax errors!

---

**Practice these concepts thoroughly. C forms the foundation for all programming!** 🚀
