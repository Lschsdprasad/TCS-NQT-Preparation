# 📘 Java Programming - Complete Basics Guide

## Table of Contents

1. [Introduction](#introduction)
2. [Setup & First Program](#setup--first-program)
3. [Data Types & Variables](#data-types--variables)
4. [Input/Output](#inputoutput)
5. [Operators](#operators)
6. [Control Structures](#control-structures)
7. [Methods](#methods)
8. [Arrays & ArrayList](#arrays--arraylist)
9. [Strings](#strings)
10. [Practice Problems](#practice-problems)

---

## Introduction

**Java** is a high-level, object-oriented, platform-independent programming language. "Write Once, Run Anywhere" (WORA).

### Why Learn Java?

- ✅ Platform independent (JVM)
- ✅ Object-Oriented
- ✅ Rich API and libraries
- ✅ Enterprise applications
- ✅ Very common in TCS NQT

### Real-world Analogy

Java is like a **universal translator device**. Write code once, and it runs on Windows, Mac, Linux, Android - anywhere with a JVM (Java Virtual Machine).

---

## Setup & First Program

### Structure of Java Program

```java
// Class definition (file name must match class name)
public class HelloWorld {
    // Main method - entry point
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

**Compilation & Execution:**

```bash
javac HelloWorld.java    # Compile (creates HelloWorld.class)
java HelloWorld          # Execute
```

**Output:**

```
Hello, World!
```

**Key Components:**

- `class` - Container for code
- `public` - Access modifier
- `static` - Class-level method
- `void` - Returns nothing
- `main(String[] args)` - Entry point
- `System.out.println()` - Print with newline

---

## Data Types & Variables

### Primitive Data Types

| Data Type | Size (bytes) | Range                 | Default  | Example                |
| --------- | ------------ | --------------------- | -------- | ---------------------- |
| `byte`    | 1            | -128 to 127           | 0        | `byte b = 10;`         |
| `short`   | 2            | -32,768 to 32,767     | 0        | `short s = 1000;`      |
| `int`     | 4            | -2³¹ to 2³¹-1         | 0        | `int num = 100;`       |
| `long`    | 8            | -2⁶³ to 2⁶³-1         | 0L       | `long l = 10000L;`     |
| `float`   | 4            | ~7 decimal digits     | 0.0f     | `float f = 3.14f;`     |
| `double`  | 8            | ~15 decimal digits    | 0.0d     | `double d = 3.14;`     |
| `char`    | 2            | 0 to 65,535 (Unicode) | '\u0000' | `char ch = 'A';`       |
| `boolean` | ~1           | true/false            | false    | `boolean flag = true;` |

### Variable Declaration

```java
public class Variables {
    public static void main(String[] args) {
        // Declaration
        int age;
        double salary;
        char grade;
        boolean isPassed;

        // Initialization
        age = 25;
        salary = 50000.50;
        grade = 'A';
        isPassed = true;

        // Declaration + Initialization
        int count = 10;
        double pi = 3.14159;
        String name = "Alice";  // String is a class, not primitive

        // Multiple variables
        int a = 5, b = 10, c = 15;

        // Constants (final keyword)
        final int MAX_SIZE = 100;
        final double E = 2.71828;

        // Print values
        System.out.println("Age: " + age);
        System.out.println("Name: " + name);
        System.out.println("Is Passed: " + isPassed);
    }
}
```

**Output:**

```
Age: 25
Name: Alice
Is Passed: true
```

### Type Conversion

```java
public class TypeConversion {
    public static void main(String[] args) {
        // Implicit conversion (widening)
        int intNum = 100;
        double doubleNum = intNum;  // Automatic
        System.out.println("Double: " + doubleNum);  // 100.0

        // Explicit conversion (narrowing/casting)
        double d = 9.78;
        int i = (int) d;  // Manual cast
        System.out.println("Int: " + i);  // 9 (truncated)

        // String to int
        String str = "123";
        int num = Integer.parseInt(str);
        System.out.println("Parsed: " + num);

        // Int to String
        int value = 456;
        String strValue = String.valueOf(value);
        System.out.println("String: " + strValue);
    }
}
```

---

## Input/Output

### Output: System.out

```java
public class Output {
    public static void main(String[] args) {
        int num = 42;
        double price = 99.99;
        char ch = 'Z';
        String name = "Alice";

        // println - with newline
        System.out.println("Number: " + num);
        System.out.println("Price: " + price);

        // print - without newline
        System.out.print("Character: ");
        System.out.print(ch);
        System.out.println();  // Just newline

        // printf - formatted output
        System.out.printf("Name: %s, Age: %d, Price: %.2f\n", name, num, price);

        // Multiple concatenation
        System.out.println("Values: " + num + ", " + price + ", " + ch);
    }
}
```

**Output:**

```
Number: 42
Price: 99.99
Character: Z
Name: Alice, Age: 42, Price: 99.99
Values: 42, 99.99, Z
```

### Input: Scanner Class

```java
import java.util.Scanner;  // Import Scanner

public class Input {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Integer input
        System.out.print("Enter age: ");
        int age = scanner.nextInt();

        // Double input
        System.out.print("Enter height: ");
        double height = scanner.nextDouble();

        // Character input
        System.out.print("Enter initial: ");
        char initial = scanner.next().charAt(0);

        // String input (single word)
        System.out.print("Enter name: ");
        String name = scanner.next();

        // String input (full line)
        scanner.nextLine();  // Consume newline
        System.out.print("Enter full name: ");
        String fullName = scanner.nextLine();

        // Display
        System.out.println("\nYou entered:");
        System.out.println("Age: " + age);
        System.out.println("Height: " + height);
        System.out.println("Initial: " + initial);
        System.out.println("Name: " + name);
        System.out.println("Full name: " + fullName);

        scanner.close();  // Good practice
    }
}
```

**Scanner Methods:**

- `nextInt()` - Read integer
- `nextDouble()` - Read double
- `nextFloat()` - Read float
- `next()` - Read string (until space)
- `nextLine()` - Read full line
- `nextBoolean()` - Read boolean

---

## Operators

### All Operators

```java
public class Operators {
    public static void main(String[] args) {
        int a = 10, b = 3;

        // Arithmetic
        System.out.println("a + b = " + (a + b));  // 13
        System.out.println("a - b = " + (a - b));  // 7
        System.out.println("a * b = " + (a * b));  // 30
        System.out.println("a / b = " + (a / b));  // 3 (int division)
        System.out.println("a % b = " + (a % b));  // 1
        System.out.println("a / (double)b = " + (a / (double)b));  // 3.333

        // Relational
        System.out.println("a == b: " + (a == b));  // false
        System.out.println("a != b: " + (a != b));  // true
        System.out.println("a > b: " + (a > b));    // true
        System.out.println("a < b: " + (a < b));    // false

        // Logical
        boolean x = true, y = false;
        System.out.println("x && y: " + (x && y));  // false
        System.out.println("x || y: " + (x || y));  // true
        System.out.println("!x: " + (!x));          // false

        // Increment/Decrement
        int num = 5;
        System.out.println("num++: " + (num++));  // 5 (post-increment)
        System.out.println("num: " + num);        // 6
        System.out.println("++num: " + (++num));  // 7 (pre-increment)

        // Ternary
        int max = (a > b) ? a : b;
        System.out.println("Maximum: " + max);
    }
}
```

---

## Control Structures

### 1. If-Else

```java
public class IfElse {
    public static void main(String[] args) {
        int marks = 75;

        // Simple if
        if (marks >= 40) {
            System.out.println("Pass");
        }

        // if-else
        if (marks >= 40) {
            System.out.println("Pass");
        } else {
            System.out.println("Fail");
        }

        // if-else ladder
        if (marks >= 90) {
            System.out.println("Grade: A+");
        } else if (marks >= 80) {
            System.out.println("Grade: A");
        } else if (marks >= 70) {
            System.out.println("Grade: B");
        } else if (marks >= 60) {
            System.out.println("Grade: C");
        } else if (marks >= 40) {
            System.out.println("Grade: D");
        } else {
            System.out.println("Grade: F (Fail)");
        }

        // Ternary operator
        String result = (marks >= 40) ? "Pass" : "Fail";
        System.out.println("Result: " + result);
    }
}
```

### 2. Switch-Case

```java
public class SwitchCase {
    public static void main(String[] args) {
        int day = 3;

        switch(day) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            case 4:
                System.out.println("Thursday");
                break;
            case 5:
                System.out.println("Friday");
                break;
            case 6:
                System.out.println("Saturday");
                break;
            case 7:
                System.out.println("Sunday");
                break;
            default:
                System.out.println("Invalid day");
        }

        // Switch with char
        char grade = 'B';
        switch(grade) {
            case 'A':
                System.out.println("Excellent");
                break;
            case 'B':
                System.out.println("Good");
                break;
            case 'C':
                System.out.println("Average");
                break;
            default:
                System.out.println("Invalid grade");
        }
    }
}
```

### 3. Loops

#### For Loop

```java
public class ForLoop {
    public static void main(String[] args) {
        // Traditional for loop
        System.out.print("Numbers 1-10: ");
        for (int i = 1; i <= 10; i++) {
            System.out.print(i + " ");
        }
        System.out.println();

        // Enhanced for loop (for-each)
        int[] arr = {10, 20, 30, 40, 50};
        System.out.print("Array: ");
        for (int element : arr) {
            System.out.print(element + " ");
        }
        System.out.println();

        // Nested loops - pattern
        int n = 5;
        System.out.println("Pattern:");
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= i; j++) {
                System.out.print("* ");
            }
            System.out.println();
        }
    }
}
```

#### While & Do-While

```java
import java.util.Scanner;

public class WhileLoop {
    public static void main(String[] args) {
        // While loop
        int i = 1;
        System.out.print("While loop: ");
        while (i <= 5) {
            System.out.print(i + " ");
            i++;
        }
        System.out.println();

        // Do-while loop
        Scanner scanner = new Scanner(System.in);
        int num;
        do {
            System.out.print("Enter a positive number: ");
            num = scanner.nextInt();
            if (num <= 0) {
                System.out.println("Invalid! Try again.");
            }
        } while (num <= 0);

        System.out.println("You entered: " + num);
        scanner.close();
    }
}
```

#### Break & Continue

```java
public class BreakContinue {
    public static void main(String[] args) {
        // Break
        System.out.print("Break example: ");
        for (int i = 1; i <= 10; i++) {
            if (i == 6) {
                break;  // Exit loop
            }
            System.out.print(i + " ");
        }
        System.out.println();

        // Continue
        System.out.print("Continue example: ");
        for (int i = 1; i <= 10; i++) {
            if (i % 2 == 0) {
                continue;  // Skip even numbers
            }
            System.out.print(i + " ");
        }
        System.out.println();
    }
}
```

---

## Methods

### Basic Methods

```java
public class Methods {
    // Method to add two numbers
    public static int add(int a, int b) {
        return a + b;
    }

    // Method with no return (void)
    public static void greet(String name) {
        System.out.println("Hello, " + name + "!");
    }

    // Method to calculate factorial
    public static int factorial(int n) {
        int result = 1;
        for (int i = 1; i <= n; i++) {
            result *= i;
        }
        return result;
    }

    // Check if prime
    public static boolean isPrime(int n) {
        if (n <= 1) return false;
        if (n == 2) return true;
        if (n % 2 == 0) return false;

        for (int i = 3; i * i <= n; i += 2) {
            if (n % i == 0) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println("5 + 3 = " + add(5, 3));

        greet("Alice");

        System.out.println("Factorial of 5 = " + factorial(5));

        System.out.println("Is 7 prime? " + isPrime(7));
    }
}
```

### Method Overloading

```java
public class MethodOverloading {
    // Same method name, different parameters
    public static int add(int a, int b) {
        return a + b;
    }

    public static double add(double a, double b) {
        return a + b;
    }

    public static int add(int a, int b, int c) {
        return a + b + c;
    }

    public static void main(String[] args) {
        System.out.println("add(5, 3) = " + add(5, 3));
        System.out.println("add(5.5, 3.2) = " + add(5.5, 3.2));
        System.out.println("add(5, 3, 2) = " + add(5, 3, 2));
    }
}
```

### Recursion

```java
public class Recursion {
    // Recursive factorial
    public static int factorial(int n) {
        if (n <= 1) return 1;
        return n * factorial(n - 1);
    }

    // Recursive Fibonacci
    public static int fibonacci(int n) {
        if (n <= 1) return n;
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    public static void main(String[] args) {
        System.out.println("Factorial of 5: " + factorial(5));

        System.out.print("Fibonacci series (first 10): ");
        for (int i = 0; i < 10; i++) {
            System.out.print(fibonacci(i) + " ");
        }
        System.out.println();
    }
}
```

---

## Arrays & ArrayList

### Traditional Arrays

```java
public class Arrays {
    public static void main(String[] args) {
        // Array declaration and initialization
        int[] arr = {10, 20, 30, 40, 50};

        // Alternative syntax
        int arr2[] = new int[5];  // Empty array, size 5

        // Assign values
        arr2[0] = 1;
        arr2[1] = 2;

        // Access elements
        System.out.println("First element: " + arr[0]);
        System.out.println("Array length: " + arr.length);

        // Traversal
        System.out.print("All elements: ");
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();

        // Enhanced for loop
        System.out.print("Using for-each: ");
        for (int element : arr) {
            System.out.print(element + " ");
        }
        System.out.println();

        // 2D Array
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        System.out.println("Matrix:");
        for (int i = 0; i < matrix.length; i++) {
            for (int j = 0; j < matrix[i].length; j++) {
                System.out.print(matrix[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```

### ArrayList (Dynamic Array)

```java
import java.util.ArrayList;
import java.util.Collections;

public class ArrayListExample {
    public static void main(String[] args) {
        // Create ArrayList
        ArrayList<Integer> list = new ArrayList<>();

        // Add elements
        list.add(10);
        list.add(20);
        list.add(30);
        list.add(40);

        System.out.println("ArrayList: " + list);

        // Access elements
        System.out.println("First element: " + list.get(0));
        System.out.println("Size: " + list.size());

        // Modify element
        list.set(1, 25);  // Change 20 to 25
        System.out.println("After modification: " + list);

        // Remove element
        list.remove(2);  // Remove element at index 2
        System.out.println("After removal: " + list);

        // Check if contains
        System.out.println("Contains 10? " + list.contains(10));

        // Sort ArrayList
        Collections.sort(list);
        System.out.println("After sorting: " + list);

        // Reverse ArrayList
        Collections.reverse(list);
        System.out.println("After reversing: " + list);

        // Iterate
        System.out.print("Using for-each: ");
        for (int num : list) {
            System.out.print(num + " ");
        }
        System.out.println();

        // Clear ArrayList
        list.clear();
        System.out.println("After clear, size: " + list.size());
    }
}
```

---

## Strings

### String Class

```java
public class StringExample {
    public static void main(String[] args) {
        // String creation
        String str1 = "Hello";
        String str2 = "World";
        String str3 = new String("Java");

        // String length
        System.out.println("Length of '" + str1 + "': " + str1.length());

        // Concatenation
        String combined = str1 + " " + str2;
        System.out.println("Combined: " + combined);

        // Using concat method
        String result = str1.concat(" Everyone");
        System.out.println("Concat: " + result);

        // Character at index
        System.out.println("Character at index 1: " + str1.charAt(1));

        // Substring
        String sub = combined.substring(0, 5);  // From 0 to 4
        System.out.println("Substring: " + sub);

        // Index of
        int index = combined.indexOf("World");
        System.out.println("'World' found at: " + index);

        // Replace
        String replaced = combined.replace("World", "Java");
        System.out.println("Replaced: " + replaced);

        // Uppercase/Lowercase
        System.out.println("Uppercase: " + str1.toUpperCase());
        System.out.println("Lowercase: " + str1.toLowerCase());

        // Compare
        System.out.println("str1 equals str2? " + str1.equals(str2));
        System.out.println("Compare: " + str1.compareTo(str2));

        // Trim whitespace
        String space = "  Hello  ";
        System.out.println("Trimmed: '" + space.trim() + "'");

        // Check empty
        System.out.println("Is empty? " + str1.isEmpty());

        // Contains
        System.out.println("Contains 'ell'? " + str1.contains("ell"));

        // Starts with / Ends with
        System.out.println("Starts with 'He'? " + str1.startsWith("He"));
        System.out.println("Ends with 'lo'? " + str1.endsWith("lo"));

        // Split
        String sentence = "Java is awesome";
        String[] words = sentence.split(" ");
        System.out.print("Words: ");
        for (String word : words) {
            System.out.print(word + " ");
        }
        System.out.println();
    }
}
```

### Common String Problems

```java
public class StringProblems {
    // Check palindrome
    public static boolean isPalindrome(String str) {
        int left = 0, right = str.length() - 1;
        while (left < right) {
            if (str.charAt(left) != str.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }

    // Reverse string
    public static String reverse(String str) {
        StringBuilder reversed = new StringBuilder(str);
        return reversed.reverse().toString();
    }

    // Count vowels
    public static int countVowels(String str) {
        int count = 0;
        str = str.toLowerCase();
        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u') {
                count++;
            }
        }
        return count;
    }

    public static void main(String[] args) {
        String word = "racecar";
        System.out.println(word + " is palindrome? " + isPalindrome(word));

        System.out.println("Reversed: " + reverse("hello"));

        System.out.println("Vowels in 'programming': " + countVowels("programming"));
    }
}
```

---

## Practice Problems

### Problem 1: Prime Number

```java
public class PrimeNumber {
    public static boolean isPrime(int n) {
        if (n <= 1) return false;
        if (n == 2) return true;
        if (n % 2 == 0) return false;

        for (int i = 3; i * i <= n; i += 2) {
            if (n % i == 0) return false;
        }
        return true;
    }

    public static void main(String[] args) {
        int num = 29;
        System.out.println(num + " is prime? " + isPrime(num));

        // Print all primes up to 50
        System.out.print("Primes up to 50: ");
        for (int i = 2; i <= 50; i++) {
            if (isPrime(i)) {
                System.out.print(i + " ");
            }
        }
        System.out.println();
    }
}
```

**Time Complexity:** O(√n)  
**Space Complexity:** O(1)

### Problem 2: Find Second Largest in Array

```java
public class SecondLargest {
    public static int findSecondLargest(int[] arr) {
        if (arr.length < 2) return -1;

        int first = Integer.MIN_VALUE;
        int second = Integer.MIN_VALUE;

        for (int num : arr) {
            if (num > first) {
                second = first;
                first = num;
            } else if (num > second && num != first) {
                second = num;
            }
        }

        return (second == Integer.MIN_VALUE) ? -1 : second;
    }

    public static void main(String[] args) {
        int[] arr = {12, 35, 1, 10, 34, 1};

        System.out.print("Array: ");
        for (int num : arr) {
            System.out.print(num + " ");
        }
        System.out.println();

        int secondLargest = findSecondLargest(arr);
        if (secondLargest != -1) {
            System.out.println("Second largest: " + secondLargest);
        } else {
            System.out.println("No second largest element");
        }
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### Problem 3: Fibonacci Series

```java
public class Fibonacci {
    // Iterative approach
    public static void fibonacciIterative(int n) {
        int first = 0, second = 1;
        System.out.print("Fibonacci (Iterative): ");

        for (int i = 0; i < n; i++) {
            System.out.print(first + " ");
            int next = first + second;
            first = second;
            second = next;
        }
        System.out.println();
    }

    // Recursive approach
    public static int fibonacciRecursive(int n) {
        if (n <= 1) return n;
        return fibonacciRecursive(n - 1) + fibonacciRecursive(n - 2);
    }

    public static void main(String[] args) {
        int n = 10;

        fibonacciIterative(n);

        System.out.print("Fibonacci (Recursive): ");
        for (int i = 0; i < n; i++) {
            System.out.print(fibonacciRecursive(i) + " ");
        }
        System.out.println();
    }
}
```

**Time Complexity:**

- Iterative: O(n)
- Recursive: O(2ⁿ)

---

## Common Mistakes & Tips

### Mistakes to Avoid:

1. **Array IndexOutOfBounds:**

```java
❌ int[] arr = new int[5]; arr[5] = 10;  // Error!
✅ int[] arr = new int[5]; arr[4] = 10;  // Correct (0-4)
```

2. **String comparison:**

```java
❌ if (str1 == str2)  // Compares references, not content!
✅ if (str1.equals(str2))  // Correct
```

3. **Integer overflow:**

```java
❌ int result = 1000000 * 1000000;  // Overflow!
✅ long result = 1000000L * 1000000L;  // Use long
```

4. **Scanner issues:**

```java
❌ int n = scanner.nextInt(); String s = scanner.nextLine();  // Skips input
✅ int n = scanner.nextInt(); scanner.nextLine(); String s = scanner.nextLine();
```

### Pro Tips:

1. **Always use .equals() for String comparison**
2. **Close Scanner after use**
3. **Use ArrayList over arrays** for dynamic size
4. **StringBuilder for string concatenation** in loops
5. **Learn Collections class** (sort, reverse, etc.)
6. **Understand difference:** String vs StringBuilder vs StringBuffer
7. **Practice exception handling** (try-catch)
8. **Know primitive wrapper classes** (Integer, Double, etc.)

---

## Interview Tips for TCS NQT

### Java Advantages:

- Object-oriented approach
- Rich built-in methods
- ArrayList for dynamic arrays
- String class with many methods
- Collections framework

### Must Know:

- Input/Output (Scanner, System.out)
- Loops and conditionals
- Methods
- Arrays and ArrayList
- String operations
- Basic OOP concepts (for basics round)

### Quick Reference:

```java
// Array length
arr.length

// String length
str.length()

// ArrayList size
list.size()

// Array sort
Arrays.sort(arr);

// ArrayList sort
Collections.sort(list);
```

---

**Master Java basics for TCS NQT success!** 🚀
