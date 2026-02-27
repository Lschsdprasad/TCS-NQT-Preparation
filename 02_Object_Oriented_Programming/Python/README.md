# 🐍 Object-Oriented Programming in Python

## Overview

This guide covers **complete OOP concepts in Python** with practical examples, focusing on TCS NQT requirements.

---

## 📚 Table of Contents

1. [Classes and Objects](#classes-and-objects)
2. [Encapsulation](#encapsulation)
3. [Inheritance](#inheritance)
4. [Polymorphism](#polymorphism)
5. [Abstraction](#abstraction)
6. [Special Methods](#special-methods)
7. [Practice Problems](#practice-problems)

---

## Classes and Objects

### What is a Class?

A **class** is a blueprint for creating objects.

### What is an Object?

An **object** is an instance of a class.

### Basic Example

```python
# Class definition
class Student:
    # Constructor (initializer)
    def __init__(self, name, roll_no, marks):
        self.name = name        # Instance variable
        self.roll_no = roll_no
        self.marks = marks

    # Method
    def display(self):
        print(f"Name: {self.name}")
        print(f"Roll No: {self.roll_no}")
        print(f"Marks: {self.marks}")

# Creating objects
s1 = Student("John", 101, 85.5)
s2 = Student("Alice", 102, 92.0)

# Calling methods
s1.display()
print()
s2.display()
```

**Output:**

```
Name: John
Roll No: 101
Marks: 85.5

Name: Alice
Roll No: 102
Marks: 92.0
```

---

### `__init__` Method (Constructor)

Special method called when object is created.

```python
class Rectangle:
    # Constructor
    def __init__(self, length, width):
        self.length = length
        self.width = width
        print(f"Rectangle created: {length} x {width}")

    def area(self):
        return self.length * self.width

    def perimeter(self):
        return 2 * (self.length + self.width)

# Create object
rect = Rectangle(10, 5)
print(f"Area: {rect.area()}")
print(f"Perimeter: {rect.perimeter()}")
```

**Output:**

```
Rectangle created: 10 x 5
Area: 50
Perimeter: 30
```

---

### Class Variables vs Instance Variables

```python
class Student:
    # Class variable (shared by all instances)
    school_name = "ABC High School"

    def __init__(self, name, roll_no):
        # Instance variables (unique to each object)
        self.name = name
        self.roll_no = roll_no

    def display(self):
        print(f"Student: {self.name}, Roll: {self.roll_no}")
        print(f"School: {Student.school_name}")

s1 = Student("John", 101)
s2 = Student("Alice", 102)

s1.display()
print()
s2.display()

# Modify class variable
Student.school_name = "XYZ School"
print("\n--- After school name change ---")
s1.display()
```

**Output:**

```
Student: John, Roll: 101
School: ABC High School

Student: Alice, Roll: 102
School: ABC High School

--- After school name change ---
Student: John, Roll: 101
School: XYZ School
```

---

## 1. Encapsulation 🔒

**Definition:** Bundling data and methods together, restricting direct access to some components.

### Access Modifiers in Python:

- **Public:** No underscore (e.g., `name`)
- **Protected:** Single underscore (e.g., `_name`) - Convention only
- **Private:** Double underscore (e.g., `__name`) - Name mangling

### Example: Bank Account

```python
class BankAccount:
    def __init__(self, account_number, holder_name, initial_balance):
        self.__account_number = account_number    # Private
        self.__holder_name = holder_name          # Private
        self.__balance = initial_balance          # Private

    # Getter methods
    def get_account_number(self):
        return self.__account_number

    def get_holder_name(self):
        return self.__holder_name

    def get_balance(self):
        return self.__balance

    # Deposit money
    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            print(f"Deposited: ${amount}")
            print(f"New Balance: ${self.__balance}")
        else:
            print("Invalid deposit amount!")

    # Withdraw money
    def withdraw(self, amount):
        if amount > 0 and amount <= self.__balance:
            self.__balance -= amount
            print(f"Withdrawn: ${amount}")
            print(f"Remaining Balance: ${self.__balance}")
        else:
            print("Insufficient balance or invalid amount!")

    # Display account details
    def display_info(self):
        print("\n--- Account Details ---")
        print(f"Account Number: {self.__account_number}")
        print(f"Holder Name: {self.__holder_name}")
        print(f"Balance: ${self.__balance}")

# Usage
account = BankAccount("123456789", "John Doe", 1000.0)

account.display_info()

account.deposit(500)
account.withdraw(300)
account.withdraw(2000)  # Should fail

# Cannot access private variables directly
# print(account.__balance)  # AttributeError
```

**Output:**

```
--- Account Details ---
Account Number: 123456789
Holder Name: John Doe
Balance: $1000.0
Deposited: $500
New Balance: $1500.0
Withdrawn: $300
Remaining Balance: $1200.0
Insufficient balance or invalid amount!
```

---

### Property Decorators (@property)

Pythonic way to use getters and setters.

```python
class Employee:
    def __init__(self, name, salary):
        self._name = name
        self._salary = salary

    # Getter for salary
    @property
    def salary(self):
        return self._salary

    # Setter for salary
    @salary.setter
    def salary(self, value):
        if value < 0:
            print("Salary cannot be negative!")
        else:
            self._salary = value

    @property
    def annual_salary(self):
        return self._salary * 12

emp = Employee("John", 5000)

# Use like attribute (getter)
print(f"Monthly Salary: ${emp.salary}")
print(f"Annual Salary: ${emp.annual_salary}")

# Use like attribute (setter)
emp.salary = 6000
print(f"New Monthly Salary: ${emp.salary}")

emp.salary = -1000  # Validation
```

---

## 2. Inheritance 🏗️

**Definition:** Creating new class from existing class.

### Types of Inheritance:

1. **Single Inheritance**
2. **Multiple Inheritance**
3. **Multilevel Inheritance**
4. **Hierarchical Inheritance**

---

### A. Single Inheritance

```python
# Base class (Parent)
class Animal:
    def __init__(self, name):
        self.name = name

    def eat(self):
        print(f"{self.name} is eating.")

    def sleep(self):
        print(f"{self.name} is sleeping.")

# Derived class (Child)
class Dog(Animal):
    def bark(self):
        print(f"{self.name} is barking: Woof Woof!")

# Usage
dog = Dog("Buddy")
dog.eat()     # Inherited from Animal
dog.sleep()   # Inherited from Animal
dog.bark()    # Own method
```

**Output:**

```
Buddy is eating.
Buddy is sleeping.
Buddy is barking: Woof Woof!
```

---

### B. Multiple Inheritance

Python supports multiple inheritance (unlike Java).

```python
class Father:
    def skills(self):
        print("Programming, Gardening")

class Mother:
    def skills(self):
        print("Cooking, Art")

# Child inherits from both
class Child(Father, Mother):
    def skills(self):
        print("Child's skills:")
        super().skills()  # Calls Father's method (MRO - Method Resolution Order)
        print("Plus: Gaming")

child = Child()
child.skills()

# Check Method Resolution Order
print("\nMRO:", Child.__mro__)
```

**Output:**

```
Child's skills:
Programming, Gardening
Plus: Gaming

MRO: (<class '__main__.Child'>, <class '__main__.Father'>, <class '__main__.Mother'>, <class 'object'>)
```

---

### C. Multilevel Inheritance

```python
# Level 1
class Vehicle:
    def __init__(self, brand):
        self.brand = brand

    def start(self):
        print(f"{self.brand} vehicle is starting.")

# Level 2
class Car(Vehicle):
    def __init__(self, brand, num_doors):
        super().__init__(brand)  # Call parent constructor
        self.num_doors = num_doors

    def drive(self):
        print(f"{self.brand} car is driving.")

# Level 3
class ElectricCar(Car):
    def __init__(self, brand, num_doors, battery_capacity):
        super().__init__(brand, num_doors)
        self.battery_capacity = battery_capacity

    def charge(self):
        print(f"{self.brand} electric car is charging. Battery: {self.battery_capacity} kWh")

# Usage
tesla = ElectricCar("Tesla", 4, 100)
tesla.start()   # From Vehicle
tesla.drive()   # From Car
tesla.charge()  # From ElectricCar
```

**Output:**

```
Tesla vehicle is starting.
Tesla car is driving.
Tesla electric car is charging. Battery: 100 kWh
```

---

### D. Hierarchical Inheritance

```python
# Base class
class Shape:
    def __init__(self, color):
        self.color = color

    def display(self):
        print(f"This is a {self.color} shape.")

# Derived class 1
class Circle(Shape):
    def __init__(self, color, radius):
        super().__init__(color)
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2

# Derived class 2
class Rectangle(Shape):
    def __init__(self, color, length, width):
        super().__init__(color)
        self.length = length
        self.width = width

    def area(self):
        return self.length * self.width

# Usage
circle = Circle("Red", 5.0)
circle.display()
print(f"Circle Area: {circle.area()}")

print()

rect = Rectangle("Blue", 10.0, 5.0)
rect.display()
print(f"Rectangle Area: {rect.area()}")
```

---

## 3. Polymorphism 🎭

**Definition:** Same interface, different implementations.

### Types:

1. **Method Overloading** (Python doesn't support traditional overloading)
2. **Method Overriding**
3. **Operator Overloading**

---

### A. Method Overriding (Runtime Polymorphism)

```python
# Parent class
class Animal:
    def make_sound(self):
        print("Animal makes a sound")

    def eat(self):
        print("Animal is eating")

# Child class 1
class Dog(Animal):
    def make_sound(self):  # Override parent method
        print("Dog barks: Woof Woof!")

# Child class 2
class Cat(Animal):
    def make_sound(self):  # Override parent method
        print("Cat meows: Meow Meow!")

# Usage - Polymorphism in action
animals = [Dog(), Cat(), Animal()]

for animal in animals:
    animal.make_sound()
```

**Output:**

```
Dog barks: Woof Woof!
Cat meows: Meow Meow!
Animal makes a sound
```

---

### B. Simulating Method Overloading

Python doesn't support traditional overloading. Use default arguments or `*args`.

```python
class Calculator:
    # Using default arguments
    def add(self, a, b=0, c=0):
        return a + b + c

    # Using *args for variable arguments
    def multiply(self, *args):
        result = 1
        for num in args:
            result *= num
        return result

calc = Calculator()

print("2 + 3 =", calc.add(2, 3))
print("1 + 2 + 3 =", calc.add(1, 2, 3))
print("5 =", calc.add(5))

print("\n2 * 3 =", calc.multiply(2, 3))
print("2 * 3 * 4 =", calc.multiply(2, 3, 4))
print("2 * 3 * 4 * 5 =", calc.multiply(2, 3, 4, 5))
```

---

### C. Operator Overloading

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    # Overload + operator
    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)

    # Overload - operator
    def __sub__(self, other):
        return Point(self.x - other.x, self.y - other.y)

    # Overload == operator
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

    # String representation
    def __str__(self):
        return f"Point({self.x}, {self.y})"

    # Representation
    def __repr__(self):
        return f"Point({self.x}, {self.y})"

# Usage
p1 = Point(2, 3)
p2 = Point(4, 5)

p3 = p1 + p2  # Uses __add__
p4 = p2 - p1  # Uses __sub__

print(f"p1 = {p1}")
print(f"p2 = {p2}")
print(f"p1 + p2 = {p3}")
print(f"p2 - p1 = {p4}")
print(f"p1 == p2: {p1 == p2}")
print(f"p1 == Point(2, 3): {p1 == Point(2, 3)}")
```

**Output:**

```
p1 = Point(2, 3)
p2 = Point(4, 5)
p1 + p2 = Point(6, 8)
p2 - p1 = Point(2, 2)
p1 == p2: False
p1 == Point(2, 3): True
```

---

## 4. Abstraction 🎨

**Definition:** Hiding implementation details, showing only essential features.

### Using Abstract Base Classes (ABC)

```python
from abc import ABC, abstractmethod

# Abstract class
class Shape(ABC):
    def __init__(self, color):
        self.color = color

    # Abstract methods (must be implemented by child classes)
    @abstractmethod
    def area(self):
        pass

    @abstractmethod
    def perimeter(self):
        pass

    # Concrete method
    def display_color(self):
        print(f"Color: {self.color}")

# Concrete class
class Circle(Shape):
    def __init__(self, color, radius):
        super().__init__(color)
        self.radius = radius

    # Implement abstract methods
    def area(self):
        return 3.14159 * self.radius ** 2

    def perimeter(self):
        return 2 * 3.14159 * self.radius

class Rectangle(Shape):
    def __init__(self, color, length, width):
        super().__init__(color)
        self.length = length
        self.width = width

    def area(self):
        return self.length * self.width

    def perimeter(self):
        return 2 * (self.length + self.width)

# Usage
# Cannot create object of abstract class
# shape = Shape("Red")  # TypeError

circle = Circle("Red", 5.0)
circle.display_color()
print(f"Circle Area: {circle.area():.2f}")
print(f"Circle Perimeter: {circle.perimeter():.2f}")

print()

rect = Rectangle("Blue", 10.0, 5.0)
rect.display_color()
print(f"Rectangle Area: {rect.area():.2f}")
print(f"Rectangle Perimeter: {rect.perimeter():.2f}")
```

**Output:**

```
Color: Red
Circle Area: 78.54
Circle Perimeter: 31.42

Color: Blue
Rectangle Area: 50.00
Rectangle Perimeter: 30.00
```

---

## Special Methods (Magic Methods)

Python has special methods that start and end with double underscores.

### Common Magic Methods:

```python
class Book:
    def __init__(self, title, author, pages):
        self.title = title
        self.author = author
        self.pages = pages

    # String representation (for print)
    def __str__(self):
        return f"'{self.title}' by {self.author}"

    # Representation (for debugging)
    def __repr__(self):
        return f"Book('{self.title}', '{self.author}', {self.pages})"

    # Length
    def __len__(self):
        return self.pages

    # Comparison operators
    def __lt__(self, other):  # Less than
        return self.pages < other.pages

    def __eq__(self, other):  # Equal to
        return self.title == other.title and self.author == other.author

# Usage
book1 = Book("Python Programming", "John Doe", 500)
book2 = Book("Data Structures", "Jane Smith", 350)

print(book1)  # Uses __str__
print(repr(book1))  # Uses __repr__
print(f"Pages: {len(book1)}")  # Uses __len__

print(f"book2 < book1: {book2 < book1}")  # Uses __lt__
print(f"book1 == book2: {book1 == book2}")  # Uses __eq__
```

---

## Practice Problems

### Problem 1: Employee Management System ⭐⭐⭐⭐⭐

```python
from abc import ABC, abstractmethod

class Employee(ABC):
    def __init__(self, name, emp_id, base_salary):
        self.name = name
        self.emp_id = emp_id
        self.base_salary = base_salary

    @abstractmethod
    def calculate_salary(self):
        pass

    def display_info(self):
        print(f"ID: {self.emp_id}, Name: {self.name}")
        print(f"Total Salary: ${self.calculate_salary()}")

class Manager(Employee):
    def __init__(self, name, emp_id, base_salary, bonus):
        super().__init__(name, emp_id, base_salary)
        self.bonus = bonus

    def calculate_salary(self):
        return self.base_salary + self.bonus

class Developer(Employee):
    def __init__(self, name, emp_id, base_salary, project_bonus, completed_projects):
        super().__init__(name, emp_id, base_salary)
        self.project_bonus = project_bonus
        self.completed_projects = completed_projects

    def calculate_salary(self):
        return self.base_salary + (self.project_bonus * self.completed_projects)

# Usage
manager = Manager("Alice", 101, 50000, 10000)
developer = Developer("Bob", 102, 40000, 2000, 5)

print("--- Manager ---")
manager.display_info()

print("\n--- Developer ---")
developer.display_info()
```

---

### Problem 2: Library System ⭐⭐⭐⭐

```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author
        self.__available = True  # Private

    def borrow_book(self):
        if self.__available:
            self.__available = False
            print(f"Book borrowed: {self.title}")
        else:
            print(f"Book not available: {self.title}")

    def return_book(self):
        self.__available = True
        print(f"Book returned: {self.title}")

    def is_available(self):
        return self.__available

    def display_info(self):
        status = "Yes" if self.__available else "No"
        print(f"Title: {self.title}, Author: {self.author}, Available: {status}")

# Usage
book1 = Book("Python Programming", "James Gosling")
book2 = Book("Data Structures", "Robert Sedgewick")

book1.display_info()
book1.borrow_book()
book1.display_info()
book1.borrow_book()  # Try to borrow again
book1.return_book()
book1.display_info()
```

---

## 💡 TCS NQT Tips

1. **Know All 4 Pillars:** Encapsulation, Inheritance, Polymorphism, Abstraction
2. **Magic Methods:** Understand `__init__`, `__str__`, `__repr__`
3. **super():** For calling parent class methods
4. **@property:** Pythonic getters and setters
5. **ABC Module:** For abstract classes
6. **Multiple Inheritance:** Python supports it (use MRO)
7. **Private Variables:** Use double underscore (`__variable`)

---

## 🎯 Common Interview Questions

**Q1: Difference between `__str__` and `__repr__`?**  
**A:**

- `__str__`: Human-readable string (for users)
- `__repr__`: Unambiguous representation (for developers)

**Q2: What is `self` in Python?**  
**A:** Reference to the current instance of the class (like `this` in Java/C++).

**Q3: Can we have private variables in Python?**  
**A:** Name mangling with `__variable` makes it harder to access, but not truly private.

**Q4: What is multiple inheritance?**  
**A:** A class inheriting from multiple parent classes. Python supports it.

**Q5: What is Method Resolution Order (MRO)?**  
**A:** Order in which Python searches for methods in inheritance hierarchy. Use `ClassName.__mro__` to see it.

---

## Comparison: Python vs Java/C++ OOP

| Feature              | Python           | Java/C++                              |
| -------------------- | ---------------- | ------------------------------------- |
| Access Modifiers     | Convention-based | Keywords (private, public, protected) |
| Multiple Inheritance | Supported        | Not in Java, supported in C++         |
| Constructor          | `__init__`       | Same as class name                    |
| Abstract Classes     | ABC module       | `abstract` keyword                    |
| Method Overloading   | Not traditional  | Supported                             |
| Properties           | `@property`      | Getter/Setter methods                 |

---

**Master Python OOP for TCS NQT success!** 🚀
