# 📖 Basics - Programming Fundamentals

## Overview

This section covers the fundamental programming concepts that form the foundation for all programming languages. Master these concepts before moving to advanced topics.

## 🎯 Topics Covered

### 1. **Input/Output Operations**

- Reading user input
- Displaying output
- Formatted output

### 2. **Data Types & Variables**

- Primitive data types (int, float, char, bool)
- Type conversion and casting
- Constants and literals

### 3. **Operators**

- Arithmetic operators (+, -, \*, /, %)
- Relational operators (==, !=, <, >, <=, >=)
- Logical operators (&&, ||, !)
- Assignment operators (=, +=, -=, etc.)
- Increment/Decrement (++, --)
- Bitwise operators (&, |, ^, ~, <<, >>)

### 4. **Control Structures**

- **Conditional Statements**
  - if statement
  - if-else statement
  - else-if ladder
  - switch-case statement
  - Ternary operator

- **Loops**
  - for loop
  - while loop
  - do-while loop
  - Nested loops
  - Break and Continue

### 5. **Functions/Methods**

- Function declaration and definition
- Function parameters and return types
- Function overloading
- Recursion basics

### 6. **Arrays (Basics)**

- 1D array declaration
- Array initialization
- Array traversal
- Basic operations

### 7. **Strings (Basics)**

- String declaration
- String input/output
- Basic string operations

---

## 📂 Language-Specific Content

Each language folder contains:

- ✅ Complete syntax guide
- ✅ Working code examples
- ✅ Practice problems
- ✅ Common mistakes to avoid
- ✅ TCS NQT specific patterns

### Navigate to:

- **[C Programming](C/)** - Procedural programming fundamentals
- **[C++ Programming](C++/)** - C with classes and STL basics
- **[Java Programming](Java/)** - Object-oriented approach
- **[Python Programming](Python/)** - High-level scripting

---

## 🎓 Learning Path

```
Input/Output → Data Types → Operators → Control Flow → Functions → Arrays/Strings
```

### Recommended Order:

1. Start with **Input/Output** operations
2. Understand **Data Types** thoroughly
3. Practice with **Operators** (especially arithmetic and logical)
4. Master **Control Structures** (if-else, loops)
5. Learn **Functions** for code reusability
6. Practice **Arrays** and **Strings** extensively

---

## ⏱️ Time Complexity Basics

Learn to analyze your code:

| Operation         | Complexity | Example              |
| ----------------- | ---------- | -------------------- |
| Simple arithmetic | O(1)       | `a + b`              |
| Single loop       | O(n)       | `for(i=0; i<n; i++)` |
| Nested loops      | O(n²)      | Two nested loops     |
| Linear search     | O(n)       | Search in array      |

---

## 🎯 TCS NQT Focus Areas

### High Priority Basic Topics:

1. **Pattern Printing** ⭐⭐⭐⭐⭐
   - Star patterns
   - Number patterns
   - Character patterns

2. **Loop Problems** ⭐⭐⭐⭐⭐
   - Sum of series
   - Factorial
   - Fibonacci
   - Prime numbers

3. **Conditional Logic** ⭐⭐⭐⭐
   - Even/Odd
   - Leap year
   - Largest of numbers
   - Grade calculation

4. **Basic Math** ⭐⭐⭐⭐
   - Arithmetic operations
   - Number reversal
   - Digit sum
   - Power calculation

---

## 📝 Practice Problems (Basics)

### Easy Level:

1. Print "Hello, World!"
2. Add two numbers
3. Check if number is even or odd
4. Find largest of three numbers
5. Print first N natural numbers
6. Calculate factorial
7. Check if number is prime
8. Print Fibonacci series
9. Reverse a number
10. Sum of digits

### Solutions Available:

Each language folder contains complete solutions with:

- Multiple approaches
- Detailed explanations
- Time/Space complexity
- Edge case handling

---

## 🚨 Common Mistakes for Beginners

### 1. **Array Index Out of Bounds**

```
❌ Wrong: for(i=0; i<=n; i++)  // Goes beyond array
✅ Right: for(i=0; i<n; i++)   // Correct boundary
```

### 2. **Integer Division**

```
❌ Wrong: 5/2 = 2              // Integer division
✅ Right: 5.0/2.0 = 2.5        // Float division
```

### 3. **Uninitialized Variables**

```
❌ Wrong: int sum; sum = sum + 5;  // undefined behavior
✅ Right: int sum = 0; sum = sum + 5;  // Always initialize
```

### 4. **Infinite Loops**

```
❌ Wrong: while(1) { ... }     // No break condition
✅ Right: while(i < n) { ... i++; }  // Proper termination
```

### 5. **Missing Break in Switch**

```
❌ Wrong: case 1: printf("One");  // Falls through
✅ Right: case 1: printf("One"); break;  // Proper break
```

---

## 💡 Pro Tips for TCS NQT

1. **Practice typing code** - Speed is important in online tests
2. **Memorize syntax** - No IDE autocomplete in exams
3. **Test with edge cases** - Always check boundary values
4. **Use meaningful names** - Makes code readable
5. **Comment your logic** - Shows clear thinking
6. **Dry run your code** - Walk through with examples
7. **Know input constraints** - Affects your approach

---

## 📚 Additional Resources

- Each language folder has a comprehensive README
- Code examples are compilation-ready
- Practice problems have multiple solutions
- Complexity analysis included

---

**Start with your preferred language and practice consistently!**

Good luck! 🚀
