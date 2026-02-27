# 📘 Python Programming - Complete Basics Guide

## Table of Contents

1. [Introduction](#introduction)
2. [Setup & First Program](#setup--first-program)
3. [Data Types & Variables](#data-types--variables)
4. [Input/Output](#inputoutput)
5. [Operators](#operators)
6. [Control Structures](#control-structures)
7. [Functions](#functions)
8. [Lists & Tuples](#lists--tuples)
9. [Strings](#strings)
10. [Practice Problems](#practice-problems)

---

## Introduction

**Python** is a high-level, interpreted, dynamically-typed programming language known for its simplicity and readability.

### Why Learn Python?

- ✅ Easy to learn and read
- ✅ Minimal syntax (no semicolons, braces)
- ✅ Rich standard library
- ✅ Quick prototyping
- ✅ Increasingly popular in TCS NQT

### Real-world Analogy

Python is like **natural language programming**. If C is a manual car and Java is a semi-automatic, Python is like a self-driving car - handles complexity for you, lets you focus on logic.

---

## Setup & First Program

### First Program: Hello World

```python
# Single line - that's it!
print("Hello, World!")
```

**Execution:**

```bash
python hello.py
```

**Output:**

```
Hello, World!
```

**Key Features:**

- No `main()` function required
- No semicolons
- No explicit types
- Indentation-based (no curly braces)

---

## Data Types & Variables

### Built-in Data Types

| Type    | Example                | Description                |
| ------- | ---------------------- | -------------------------- |
| `int`   | `x = 10`               | Integer numbers            |
| `float` | `x = 3.14`             | Floating point numbers     |
| `str`   | `x = "Hello"`          | Text/strings               |
| `bool`  | `x = True`             | Boolean (True/False)       |
| `list`  | `x = [1, 2, 3]`        | Mutable ordered sequence   |
| `tuple` | `x = (1, 2, 3)`        | Immutable ordered sequence |
| `dict`  | `x = {"key": "value"}` | Key-value pairs            |
| `set`   | `x = {1, 2, 3}`        | Unordered unique elements  |

### Variable Declaration

```python
# No type declaration needed - dynamic typing
age = 25
salary = 50000.50
name = "Alice"
is_passed = True

# Multiple assignments
a, b, c = 5, 10, 15

# Same value to multiple variables
x = y = z = 0

# Print variables
print("Age:", age)
print("Name:", name)
print("Is Passed:", is_passed)

# Type checking
print("Type of age:", type(age))        # <class 'int'>
print("Type of name:", type(name))      # <class 'str'>

# Type conversion
num_str = "123"
num = int(num_str)  # String to int
print("Converted:", num, type(num))

price = 99.99
price_int = int(price)  # Float to int (truncates)
print("Truncated:", price_int)
```

**Output:**

```
Age: 25
Name: Alice
Is Passed: True
Type of age: <class 'int'>
Type of name: <class 'str'>
Converted: 123 <class 'int'>
Truncated: 99
```

### Constants

```python
# Python doesn't have true constants, but convention uses UPPERCASE
MAX_SIZE = 100
PI = 3.14159
E = 2.71828

print("Constants:", MAX_SIZE, PI, E)
```

---

## Input/Output

### Output: print()

```python
# Basic print
print("Hello, World!")

# Multiple values
name = "Alice"
age = 25
print("Name:", name, "Age:", age)

# Formatted output - f-strings (Python 3.6+)
print(f"Name: {name}, Age: {age}")

# format() method
print("Name: {}, Age: {}".format(name, age))

# Print without newline
print("Same line", end=" ")
print("continued")

# Print with custom separator
print(1, 2, 3, 4, 5, sep="-")  # Output: 1-2-3-4-5

# Formatted numbers
price = 99.99
print(f"Price: {price:.2f}")  # 2 decimal places
```

**Output:**

```
Hello, World!
Name: Alice Age: 25
Name: Alice, Age: 25
Name: Alice, Age: 25
Same line continued
1-2-3-4-5
Price: 99.99
```

### Input: input()

```python
# String input
name = input("Enter your name: ")
print(f"Hello, {name}!")

# Integer input
age = int(input("Enter age: "))  # Convert to int
print(f"Age: {age}, Type: {type(age)}")

# Float input
height = float(input("Enter height: "))
print(f"Height: {height:.2f}")

# Multiple inputs in one line
a, b = map(int, input("Enter two numbers: ").split())
print(f"a = {a}, b = {b}")

# Input validation
try:
    num = int(input("Enter a number: "))
    print(f"You entered: {num}")
except ValueError:
    print("Invalid input! Not a number.")
```

---

## Operators

### All Operators

```python
# Arithmetic
a, b = 10, 3
print(f"a + b = {a + b}")   # 13
print(f"a - b = {a - b}")   # 7
print(f"a * b = {a * b}")   # 30
print(f"a / b = {a / b}")   # 3.333... (float division)
print(f"a // b = {a // b}") # 3 (floor division)
print(f"a % b = {a % b}")   # 1 (modulus)
print(f"a ** b = {a ** b}") # 1000 (exponentiation)

# Relational
print(f"a == b: {a == b}")  # False
print(f"a != b: {a != b}")  # True
print(f"a > b: {a > b}")    # True
print(f"a < b: {a < b}")    # False
print(f"a >= b: {a >= b}")  # True
print(f"a <= b: {a <= b}")  # False

# Logical
x, y = True, False
print(f"x and y: {x and y}")  # False
print(f"x or y: {x or y}")    # True
print(f"not x: {not x}")      # False

# Membership operators
my_list = [1, 2, 3, 4, 5]
print(f"3 in my_list: {3 in my_list}")      # True
print(f"6 not in my_list: {6 not in my_list}")  # True

# Identity operators
a = [1, 2, 3]
b = a
c = [1, 2, 3]
print(f"a is b: {a is b}")      # True (same object)
print(f"a is c: {a is c}")      # False (different objects)
print(f"a == c: {a == c}")      # True (same content)
```

---

## Control Structures

### 1. If-Elif-Else

```python
# Simple if
marks = 75
if marks >= 40:
    print("Pass")

# if-else
if marks >= 40:
    print("Pass")
else:
    print("Fail")

# if-elif-else ladder
if marks >= 90:
    print("Grade: A+")
elif marks >= 80:
    print("Grade: A")
elif marks >= 70:
    print("Grade: B")
elif marks >= 60:
    print("Grade: C")
elif marks >= 40:
    print("Grade: D")
else:
    print("Grade: F (Fail)")

# Ternary operator (conditional expression)
result = "Pass" if marks >= 40 else "Fail"
print(f"Result: {result}")

# Multiple conditions
age = 20
if age >= 18 and age < 60:
    print("Adult")

# Nested if
if marks >= 40:
    if marks >= 90:
        print("Pass with Distinction")
    else:
        print("Pass")
```

**Note:** Python uses **indentation** (4 spaces) instead of braces {}

### 2. Match-Case (Python 3.10+)

```python
# Similar to switch-case
day = 3

match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case 4:
        print("Thursday")
    case 5:
        print("Friday")
    case 6 | 7:  # OR condition
        print("Weekend")
    case _:  # Default
        print("Invalid day")
```

### 3. Loops

#### For Loop

```python
# Range-based loop
print("Numbers 1-10:")
for i in range(1, 11):
    print(i, end=" ")
print()

# Iterating over list
fruits = ["apple", "banana", "cherry"]
print("\nFruits:")
for fruit in fruits:
    print(fruit)

# Enumerate - get index and value
print("\nWith index:")
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# Nested loops - pattern
n = 5
print("\nPattern:")
for i in range(1, n + 1):
    for j in range(i):
        print("*", end=" ")
    print()

# Range with step
print("\nEven numbers 0-10:")
for i in range(0, 11, 2):
    print(i, end=" ")
print()
```

**Output:**

```
Numbers 1-10:
1 2 3 4 5 6 7 8 9 10

Fruits:
apple
banana
cherry

With index:
0: apple
1: banana
2: cherry

Pattern:
*
* *
* * *
* * * *
* * * * *

Even numbers 0-10:
0 2 4 6 8 10
```

#### While Loop

```python
# Basic while loop
i = 1
print("While loop:")
while i <= 5:
    print(i, end=" ")
    i += 1
print()

# Input validation
while True:
    num = int(input("Enter a positive number: "))
    if num > 0:
        break
    print("Invalid! Try again.")
print(f"You entered: {num}")

# While with else (executes if loop completes normally)
count = 0
while count < 3:
    print(f"Count: {count}")
    count += 1
else:
    print("Loop completed normally")
```

#### Break & Continue

```python
# Break
print("Break example:")
for i in range(1, 11):
    if i == 6:
        break
    print(i, end=" ")
print()

# Continue
print("\nContinue example (odd numbers):")
for i in range(1, 11):
    if i % 2 == 0:
        continue
    print(i, end=" ")
print()

# Pass (placeholder)
for i in range(5):
    pass  # Do nothing - placeholder for future code
```

---

## Functions

### Basic Functions

```python
# Simple function
def greet():
    print("Hello, World!")

greet()

# Function with parameters
def greet_name(name):
    print(f"Hello, {name}!")

greet_name("Alice")

# Function with return value
def add(a, b):
    return a + b

result = add(5, 3)
print(f"5 + 3 = {result}")

# Function with default parameters
def power(base, exponent=2):
    return base ** exponent

print(f"2^2 = {power(2)}")      # Uses default exponent=2
print(f"2^3 = {power(2, 3)}")   # Override default

# Multiple return values (tuple unpacking)
def get_min_max(numbers):
    return min(numbers), max(numbers)

minimum, maximum = get_min_max([1, 5, 3, 9, 2])
print(f"Min: {minimum}, Max: {maximum}")

# Variable number of arguments
def sum_all(*args):
    return sum(args)

print(f"Sum: {sum_all(1, 2, 3, 4, 5)}")

# Keyword arguments
def person_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

person_info(name="Alice", age=25, city="Mumbai")
```

### Lambda Functions (Anonymous)

```python
# Lambda function
square = lambda x: x ** 2
print(f"Square of 5: {square(5)}")

# Lambda with multiple arguments
add = lambda a, b: a + b
print(f"5 + 3 = {add(5, 3)}")

# Lambda with map
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, numbers))
print(f"Squared: {squared}")

# Lambda with filter
even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
print(f"Even numbers: {even_numbers}")
```

### Recursion

```python
# Factorial
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(f"Factorial of 5: {factorial(5)}")

# Fibonacci
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print("Fibonacci series:")
for i in range(10):
    print(fibonacci(i), end=" ")
print()
```

---

## Lists & Tuples

### Lists (Mutable)

```python
# Create list
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]

# Access elements
print(f"First fruit: {fruits[0]}")
print(f"Last fruit: {fruits[-1]}")  # Negative indexing

# Slicing
print(f"First 2 fruits: {fruits[0:2]}")  # [start:end)
print(f"From index 1: {fruits[1:]}")
print(f"Last 2: {fruits[-2:]}")

# Modify elements
fruits[1] = "blueberry"
print(f"Modified: {fruits}")

# List operations
fruits.append("orange")      # Add to end
print(f"After append: {fruits}")

fruits.insert(1, "mango")    # Insert at index
print(f"After insert: {fruits}")

fruits.remove("cherry")      # Remove by value
print(f"After remove: {fruits}")

popped = fruits.pop()        # Remove and return last
print(f"Popped: {popped}, List: {fruits}")

# List methods
numbers = [3, 1, 4, 1, 5, 9, 2]
print(f"Length: {len(numbers)}")
print(f"Max: {max(numbers)}")
print(f"Min: {min(numbers)}")
print(f"Sum: {sum(numbers)}")
print(f"Count of 1: {numbers.count(1)}")
print(f"Index of 4: {numbers.index(4)}")

# Sort
numbers.sort()
print(f"Sorted: {numbers}")

numbers.reverse()
print(f"Reversed: {numbers}")

# List comprehension (powerful feature!)
squares = [x ** 2 for x in range(1, 6)]
print(f"Squares: {squares}")

even_numbers = [x for x in range(10) if x % 2 == 0]
print(f"Even numbers: {even_numbers}")
```

### Tuples (Immutable)

```python
# Create tuple
coordinates = (10, 20)
rgb = (255, 0, 128)

# Access elements
print(f"X: {coordinates[0]}, Y: {coordinates[1]}")

# Tuple unpacking
x, y = coordinates
print(f"Unpacked - X: {x}, Y: {y}")

# Tuple with one element (needs comma)
single = (42,)  # Without comma, it's just an int

# Cannot modify tuple
# coordinates[0] = 15  # TypeError!

# But can create new tuple
new_coordinates = coordinates + (30,)
print(f"New coordinates: {new_coordinates}")
```

---

## Strings

### String Operations

```python
# String creation
text = "Hello, World!"
name = 'Alice'  # Single or double quotes
multiline = """This is
a multiline
string"""

# String indexing and slicing
print(f"First char: {text[0]}")
print(f"Last char: {text[-1]}")
print(f"First 5: {text[0:5]}")
print(f"Reverse: {text[::-1]}")

# String methods
print(f"Length: {len(text)}")
print(f"Uppercase: {text.upper()}")
print(f"Lowercase: {text.lower()}")
print(f"Title case: {text.title()}")

# Find and replace
print(f"Find 'World': {text.find('World')}")
print(f"Replace: {text.replace('World', 'Python')}")

# Split and join
words = text.split(", ")
print(f"Split: {words}")

joined = " ".join(words)
print(f"Joined: {joined}")

# String checking
print(f"Starts with 'Hello': {text.startswith('Hello')}")
print(f"Ends with '!': {text.endswith('!')}")
print(f"Is alphabetic: {'hello'.isalpha()}")
print(f"Is digit: {'123'.isdigit()}")

# Strip whitespace
spaced = "  hello  "
print(f"Stripped: '{spaced.strip()}'")

# String formatting
name = "Alice"
age = 25
# f-strings (recommended)
print(f"My name is {name} and I am {age} years old")
# format()
print("My name is {} and I am {} years old".format(name, age))
# % operator (old style)
print("My name is %s and I am %d years old" % (name, age))
```

### String Problems

```python
# Check palindrome
def is_palindrome(s):
    return s == s[::-1]

print(f"'racecar' is palindrome: {is_palindrome('racecar')}")

# Reverse string
def reverse_string(s):
    return s[::-1]

print(f"Reversed 'hello': {reverse_string('hello')}")

# Count vowels
def count_vowels(s):
    vowels = "aeiouAEIOU"
    return sum(1 for char in s if char in vowels)

print(f"Vowels in 'programming': {count_vowels('programming')}")

# Remove duplicates
def remove_duplicates(s):
    seen = []
    for char in s:
        if char not in seen:
            seen.append(char)
    return ''.join(seen)

print(f"Remove duplicates from 'hello': {remove_duplicates('hello')}")

# Check anagram
def is_anagram(s1, s2):
    return sorted(s1.lower()) == sorted(s2.lower())

print(f"'listen' and 'silent' are anagrams: {is_anagram('listen', 'silent')}")
```

---

## Practice Problems

### Problem 1: Prime Number

```python
def is_prime(n):
    """Check if number is prime"""
    if n <= 1:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False

    # Check odd divisors up to sqrt(n)
    i = 3
    while i * i <= n:
        if n % i == 0:
            return False
        i += 2

    return True

# Test
num = 29
print(f"{num} is prime: {is_prime(num)}")

# Print all primes up to 50
print("Primes up to 50:")
primes = [i for i in range(2, 51) if is_prime(i)]
print(primes)
```

**Time Complexity:** O(√n)  
**Space Complexity:** O(1)

### Problem 2: Fibonacci Series

```python
# Iterative approach
def fibonacci_iterative(n):
    """Generate first n Fibonacci numbers"""
    if n <= 0:
        return []
    elif n == 1:
        return [0]

    fib = [0, 1]
    for i in range(2, n):
        fib.append(fib[-1] + fib[-2])

    return fib

# Recursive approach
def fibonacci_recursive(n):
    """Return nth Fibonacci number"""
    if n <= 1:
        return n
    return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2)

# Test
n = 10
print(f"Fibonacci (Iterative): {fibonacci_iterative(n)}")

print(f"Fibonacci (Recursive): ", end="")
for i in range(n):
    print(fibonacci_recursive(i), end=" ")
print()
```

**Time Complexity:**

- Iterative: O(n)
- Recursive: O(2ⁿ)

### Problem 3: Find Second Largest

```python
def find_second_largest(arr):
    """Find second largest element in array"""
    if len(arr) < 2:
        return None

    first = second = float('-inf')

    for num in arr:
        if num > first:
            second = first
            first = num
        elif num > second and num != first:
            second = num

    return second if second != float('-inf') else None

# Test
arr = [12, 35, 1, 10, 34, 1]
print(f"Array: {arr}")
print(f"Second largest: {find_second_largest(arr)}")
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### Problem 4: Reverse a Number

```python
def reverse_number(num):
    """Reverse digits of a number"""
    reversed_num = 0

    while num > 0:
        digit = num % 10
        reversed_num = reversed_num * 10 + digit
        num //= 10

    return reversed_num

# Alternative: Using string
def reverse_number_str(num):
    return int(str(num)[::-1])

# Test
num = 12345
print(f"Original: {num}")
print(f"Reversed (method 1): {reverse_number(num)}")
print(f"Reversed (method 2): {reverse_number_str(num)}")
```

### Problem 5: Pattern Printing

```python
def print_triangle(n):
    """Print right triangle pattern"""
    for i in range(1, n + 1):
        print("* " * i)

def print_pyramid(n):
    """Print pyramid pattern"""
    for i in range(1, n + 1):
        # Print spaces
        print(" " * (n - i), end="")
        # Print stars
        print("* " * i)

def print_number_pattern(n):
    """Print number pattern"""
    for i in range(1, n + 1):
        for j in range(1, i + 1):
            print(j, end=" ")
        print()

# Test
print("Triangle:")
print_triangle(5)

print("\nPyramid:")
print_pyramid(5)

print("\nNumber pattern:")
print_number_pattern(5)
```

---

## Common Mistakes & Tips

### Mistakes to Avoid:

1. **Indentation errors:**

```python
❌ if x > 0:
print("Positive")  # IndentationError!

✅ if x > 0:
    print("Positive")  # Correct
```

2. **List modification while iterating:**

```python
❌ for item in my_list:
    my_list.remove(item)  # Dangerous!

✅ my_list = [item for item in my_list if condition]  # Use list comprehension
```

3. **Mutable default arguments:**

```python
❌ def append_to(element, lst=[]):  # Shared across calls!
    lst.append(element)
    return lst

✅ def append_to(element, lst=None):  # Correct
    if lst is None:
        lst = []
    lst.append(element)
    return lst
```

4. **Integer division in Python 2:**

```python
# Python 2
❌ result = 5 / 2  # Returns 2

# Python 3 (correct)
✅ result = 5 / 2   # Returns 2.5
✅ result = 5 // 2  # Returns 2 (floor division)
```

### Pro Tips:

1. **Use list comprehensions** - More Pythonic and faster
2. **Learn built-in functions** - `map`, `filter`, `zip`, `enumerate`
3. **Use f-strings** for formatting (Python 3.6+)
4. **Understand mutable vs immutable** types
5. **Use `in` for membership** testing
6. **Leverage multiple assignment** - `a, b = b, a` (swap)
7. **Use `_` for unused variables** - `for _ in range(10):`
8. **Know string methods** - Very useful for TCS NQT
9. **Practice with built-in data structures** (list, dict, set)
10. **Use `help()` and `dir()`** to explore objects

### Pythonic Code:

```python
# Instead of:
squared = []
for x in range(10):
    squared.append(x ** 2)

# Write:
squared = [x ** 2 for x in range(10)]

# Instead of:
if len(my_list) > 0:
    ...

# Write:
if my_list:  # Empty list is False
    ...

# Swap variables
a, b = b, a  # Pythonic way!
```

---

## Interview Tips for TCS NQT

### Python Advantages:

- ✅ Quick to write - less syntax
- ✅ No type declarations
- ✅ Rich built-in functions
- ✅ Powerful string operations
- ✅ List comprehensions save time
- ✅ Easy to debug

### Must Know:

- Input/output (`input()`, `print()`)
- Lists and list methods
- String operations
- Loops (for, while)
- Functions
- List comprehensions (basic)
- Built-in functions (`len`, `max`, `min`, `sum`, `sorted`)

### Quick Reference:

```python
# List operations
arr.append(x)       # Add to end
arr.insert(i, x)    # Insert at index
arr.remove(x)       # Remove by value
arr.pop()           # Remove last
len(arr)            # Length
max(arr), min(arr)  # Max, min
sum(arr)            # Sum
sorted(arr)         # Sorted copy
arr.sort()          # Sort in-place
arr.reverse()       # Reverse in-place

# String operations
len(s)              # Length
s.upper(), s.lower()  # Case conversion
s.split()           # Split into list
s.replace(old, new) # Replace
s.find(sub)         # Find substring
s.strip()           # Remove whitespace
```

### Time Savers:

```python
# Multiple inputs
a, b = map(int, input().split())

# Quick sorting
arr = sorted(arr)

# Quick reverse
arr = arr[::-1]

# List comprehension
squares = [x**2 for x in range(10)]

# Filter even numbers
evens = [x for x in arr if x % 2 == 0]
```

---

**Python's simplicity makes it great for TCS NQT - focus on logic, not syntax!** 🚀
