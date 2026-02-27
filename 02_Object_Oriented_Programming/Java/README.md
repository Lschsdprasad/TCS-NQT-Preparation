# ☕ Object-Oriented Programming in Java

## Overview

This guide covers **complete OOP concepts in Java** with practical examples, focusing on TCS NQT requirements.

---

## 📚 Table of Contents

1. [Classes and Objects](#classes-and-objects)
2. [Encapsulation](#encapsulation)
3. [Inheritance](#inheritance)
4. [Polymorphism](#polymorphism)
5. [Abstraction](#abstraction)
6. [Interfaces](#interfaces)
7. [Practice Problems](#practice-problems)

---

## Classes and Objects

### What is a Class?

A **class** is a blueprint/template for creating objects.

### What is an Object?

An **object** is an instance of a class with actual values.

### Basic Example

```java
// Class definition
class Student {
    // Data members (attributes)
    String name;
    int rollNo;
    double marks;

    // Member function (method)
    void display() {
        System.out.println("Name: " + name);
        System.out.println("Roll No: " + rollNo);
        System.out.println("Marks: " + marks);
    }
}

public class Main {
    public static void main(String[] args) {
        // Creating object
        Student s1 = new Student();

        // Setting values
        s1.name = "John";
        s1.rollNo = 101;
        s1.marks = 85.5;

        // Calling method
        s1.display();
    }
}
```

**Output:**

```
Name: John
Roll No: 101
Marks: 85.5
```

---

### Constructors

Special method called when object is created.

#### Types of Constructors:

1. **Default Constructor** - No parameters
2. **Parameterized Constructor** - With parameters
3. **Copy Constructor** - Creates object from another object

```java
class Student {
    String name;
    int rollNo;
    double marks;

    // Default Constructor
    Student() {
        name = "Unknown";
        rollNo = 0;
        marks = 0.0;
    }

    // Parameterized Constructor
    Student(String n, int r, double m) {
        name = n;
        rollNo = r;
        marks = m;
    }

    // Copy Constructor
    Student(Student other) {
        name = other.name;
        rollNo = other.rollNo;
        marks = other.marks;
    }

    void display() {
        System.out.println("Name: " + name + ", Roll: " + rollNo + ", Marks: " + marks);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student();                      // Default
        Student s2 = new Student("Alice", 102, 92.5);    // Parameterized
        Student s3 = new Student(s2);                     // Copy

        s1.display();
        s2.display();
        s3.display();
    }
}
```

**Output:**

```
Name: Unknown, Roll: 0, Marks: 0.0
Name: Alice, Roll: 102, Marks: 92.5
Name: Alice, Roll: 102, Marks: 92.5
```

---

## 1. Encapsulation 🔒

**Definition:** Bundling data and methods together, hiding internal details.

**Access Modifiers:**

- `private` - Accessible only within class
- `public` - Accessible everywhere
- `protected` - Accessible in same package and subclasses
- `default` - Accessible in same package

### Example: Bank Account

```java
class BankAccount {
    // Private data members (hidden from outside)
    private String accountNumber;
    private String holderName;
    private double balance;

    // Constructor
    public BankAccount(String accNo, String name, double initialBalance) {
        this.accountNumber = accNo;
        this.holderName = name;
        this.balance = initialBalance;
    }

    // Public getter methods
    public String getAccountNumber() {
        return accountNumber;
    }

    public String getHolderName() {
        return holderName;
    }

    public double getBalance() {
        return balance;
    }

    // Public method to deposit money
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: $" + amount);
            System.out.println("New Balance: $" + balance);
        } else {
            System.out.println("Invalid deposit amount!");
        }
    }

    // Public method to withdraw money
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrawn: $" + amount);
            System.out.println("Remaining Balance: $" + balance);
        } else {
            System.out.println("Insufficient balance or invalid amount!");
        }
    }

    // Display account details
    public void displayInfo() {
        System.out.println("\n--- Account Details ---");
        System.out.println("Account Number: " + accountNumber);
        System.out.println("Holder Name: " + holderName);
        System.out.println("Balance: $" + balance);
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("123456789", "John Doe", 1000.0);

        account.displayInfo();

        account.deposit(500);
        account.withdraw(300);
        account.withdraw(2000);  // Should fail

        // Cannot access balance directly
        // account.balance = 10000;  // ERROR: balance is private
    }
}
```

**Output:**

```
--- Account Details ---
Account Number: 123456789
Holder Name: John Doe
Balance: $1000.0
Deposited: $500.0
New Balance: $1500.0
Withdrawn: $300.0
Remaining Balance: $1200.0
Insufficient balance or invalid amount!
```

---

## 2. Inheritance 🏗️

**Definition:** Creating new class from existing class.

### Types of Inheritance in Java:

1. **Single Inheritance**
2. **Multilevel Inheritance**
3. **Hierarchical Inheritance**
4. **Multiple Inheritance** (through interfaces only)

_Note: Java doesn't support multiple inheritance with classes to avoid diamond problem._

---

### A. Single Inheritance

```java
// Base class (Parent)
class Animal {
    String name;

    void eat() {
        System.out.println(name + " is eating.");
    }

    void sleep() {
        System.out.println(name + " is sleeping.");
    }
}

// Derived class (Child)
class Dog extends Animal {
    void bark() {
        System.out.println(name + " is barking: Woof Woof!");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.name = "Buddy";

        dog.eat();    // Inherited from Animal
        dog.sleep();  // Inherited from Animal
        dog.bark();   // Own method
    }
}
```

**Output:**

```
Buddy is eating.
Buddy is sleeping.
Buddy is barking: Woof Woof!
```

---

### B. Multilevel Inheritance

```java
// Level 1
class Vehicle {
    String brand;

    void start() {
        System.out.println(brand + " vehicle is starting.");
    }
}

// Level 2
class Car extends Vehicle {
    int numberOfDoors;

    void drive() {
        System.out.println(brand + " car is driving.");
    }
}

// Level 3
class ElectricCar extends Car {
    int batteryCapacity;

    void charge() {
        System.out.println(brand + " electric car is charging. Battery: " + batteryCapacity + " kWh");
    }
}

public class Main {
    public static void main(String[] args) {
        ElectricCar tesla = new ElectricCar();
        tesla.brand = "Tesla";
        tesla.numberOfDoors = 4;
        tesla.batteryCapacity = 100;

        tesla.start();   // From Vehicle
        tesla.drive();   // From Car
        tesla.charge();  // From ElectricCar
    }
}
```

---

### C. Hierarchical Inheritance

```java
// Base class
class Shape {
    String color;

    void display() {
        System.out.println("This is a " + color + " shape.");
    }
}

// Derived class 1
class Circle extends Shape {
    double radius;

    double area() {
        return Math.PI * radius * radius;
    }
}

// Derived class 2
class Rectangle extends Shape {
    double length, width;

    double area() {
        return length * width;
    }
}

public class Main {
    public static void main(String[] args) {
        Circle circle = new Circle();
        circle.color = "Red";
        circle.radius = 5.0;
        circle.display();
        System.out.println("Circle Area: " + circle.area());

        Rectangle rect = new Rectangle();
        rect.color = "Blue";
        rect.length = 10.0;
        rect.width = 5.0;
        rect.display();
        System.out.println("Rectangle Area: " + rect.area());
    }
}
```

---

### Constructor Chaining with `super()`

```java
class Parent {
    String name;

    Parent(String name) {
        this.name = name;
        System.out.println("Parent constructor: " + name);
    }
}

class Child extends Parent {
    int age;

    Child(String name, int age) {
        super(name);  // Call parent constructor
        this.age = age;
        System.out.println("Child constructor: " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Child child = new Child("John", 10);
    }
}
```

**Output:**

```
Parent constructor: John
Child constructor: 10
```

---

## 3. Polymorphism 🎭

**Definition:** Same name, different behaviors.

### Types:

1. **Compile-time Polymorphism** (Method Overloading)
2. **Runtime Polymorphism** (Method Overriding)

---

### A. Method Overloading (Compile-time)

Same method name, different parameters.

```java
class Calculator {
    // Method with 2 int parameters
    int add(int a, int b) {
        return a + b;
    }

    // Method with 3 int parameters
    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Method with double parameters
    double add(double a, double b) {
        return a + b;
    }

    // Method with string parameters
    String add(String a, String b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();

        System.out.println("2 + 3 = " + calc.add(2, 3));
        System.out.println("1 + 2 + 3 = " + calc.add(1, 2, 3));
        System.out.println("2.5 + 3.7 = " + calc.add(2.5, 3.7));
        System.out.println("Hello + World = " + calc.add("Hello", "World"));
    }
}
```

**Output:**

```
2 + 3 = 5
1 + 2 + 3 = 6
2.5 + 3.7 = 6.2
Hello + World = HelloWorld
```

---

### B. Method Overriding (Runtime)

Child class overrides parent class method.

```java
// Parent class
class Animal {
    void makeSound() {
        System.out.println("Animal makes a sound");
    }

    void eat() {
        System.out.println("Animal is eating");
    }
}

// Child class 1
class Dog extends Animal {
    @Override  // Annotation (optional but recommended)
    void makeSound() {
        System.out.println("Dog barks: Woof Woof!");
    }
}

// Child class 2
class Cat extends Animal {
    @Override
    void makeSound() {
        System.out.println("Cat meows: Meow Meow!");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal animal;

        animal = new Dog();
        animal.makeSound();  // Dog's version
        animal.eat();        // Parent's version

        animal = new Cat();
        animal.makeSound();  // Cat's version
        animal.eat();        // Parent's version
    }
}
```

**Output:**

```
Dog barks: Woof Woof!
Animal is eating
Cat meows: Meow Meow!
Animal is eating
```

---

### Using `super` keyword

```java
class Parent {
    void display() {
        System.out.println("Parent's display method");
    }
}

class Child extends Parent {
    @Override
    void display() {
        super.display();  // Call parent's method
        System.out.println("Child's display method");
    }
}

public class Main {
    public static void main(String[] args) {
        Child child = new Child();
        child.display();
    }
}
```

**Output:**

```
Parent's display method
Child's display method
```

---

## 4. Abstraction 🎨

**Definition:** Hiding implementation details, showing only essential features.

### Two ways to achieve abstraction:

1. **Abstract Classes**
2. **Interfaces**

---

### A. Abstract Classes

```java
// Abstract class
abstract class Shape {
    String color;

    // Abstract method (no implementation)
    abstract double area();

    // Abstract method
    abstract double perimeter();

    // Concrete method (with implementation)
    void displayColor() {
        System.out.println("Color: " + color);
    }
}

// Concrete class
class Circle extends Shape {
    double radius;

    Circle(double r, String c) {
        radius = r;
        color = c;
    }

    // Must implement abstract methods
    @Override
    double area() {
        return Math.PI * radius * radius;
    }

    @Override
    double perimeter() {
        return 2 * Math.PI * radius;
    }
}

class Rectangle extends Shape {
    double length, width;

    Rectangle(double l, double w, String c) {
        length = l;
        width = w;
        color = c;
    }

    @Override
    double area() {
        return length * width;
    }

    @Override
    double perimeter() {
        return 2 * (length + width);
    }
}

public class Main {
    public static void main(String[] args) {
        // Cannot create object of abstract class
        // Shape shape = new Shape();  // ERROR

        Shape circle = new Circle(5.0, "Red");
        circle.displayColor();
        System.out.println("Circle Area: " + circle.area());
        System.out.println("Circle Perimeter: " + circle.perimeter());

        System.out.println();

        Shape rect = new Rectangle(10.0, 5.0, "Blue");
        rect.displayColor();
        System.out.println("Rectangle Area: " + rect.area());
        System.out.println("Rectangle Perimeter: " + rect.perimeter());
    }
}
```

**Output:**

```
Color: Red
Circle Area: 78.53981633974483
Circle Perimeter: 31.41592653589793

Color: Blue
Rectangle Area: 50.0
Rectangle Perimeter: 30.0
```

---

## 5. Interfaces 📋

**Definition:** Pure abstraction - only method declarations (before Java 8).

**Key Points:**

- All methods are `public abstract` by default
- All variables are `public static final` by default
- A class can implement multiple interfaces
- Java 8+: Can have default and static methods

```java
// Interface
interface Drawable {
    void draw();  // public abstract by default
}

interface Colorable {
    void setColor(String color);
}

// Class implementing interfaces
class Circle implements Drawable, Colorable {
    double radius;
    String color;

    Circle(double r) {
        radius = r;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a circle with radius: " + radius);
    }

    @Override
    public void setColor(String c) {
        color = c;
        System.out.println("Circle color set to: " + color);
    }
}

class Rectangle implements Drawable, Colorable {
    double length, width;
    String color;

    Rectangle(double l, double w) {
        length = l;
        width = w;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a rectangle: " + length + " x " + width);
    }

    @Override
    public void setColor(String c) {
        color = c;
        System.out.println("Rectangle color set to: " + color);
    }
}

public class Main {
    public static void main(String[] args) {
        Circle circle = new Circle(5.0);
        circle.draw();
        circle.setColor("Red");

        System.out.println();

        Rectangle rect = new Rectangle(10.0, 5.0);
        rect.draw();
        rect.setColor("Blue");
    }
}
```

---

### Interface with Default Methods (Java 8+)

```java
interface Vehicle {
    // Abstract method
    void start();

    // Default method (has implementation)
    default void stop() {
        System.out.println("Vehicle is stopping...");
    }

    // Static method
    static void service() {
        System.out.println("Vehicle needs regular service");
    }
}

class Car implements Vehicle {
    @Override
    public void start() {
        System.out.println("Car is starting...");
    }

    // Can override default method (optional)
    @Override
    public void stop() {
        System.out.println("Car is stopping with brakes...");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();
        car.start();
        car.stop();

        Vehicle.service();  // Call static method
    }
}
```

---

## Abstract Class vs Interface

| Feature              | Abstract Class                 | Interface                              |
| -------------------- | ------------------------------ | -------------------------------------- |
| Methods              | Can have abstract and concrete | Only abstract (before Java 8)          |
| Variables            | Any type of variables          | Only constants (`public static final`) |
| Multiple Inheritance | No                             | Yes (a class can implement multiple)   |
| Constructor          | Can have constructors          | Cannot have constructors               |
| Access Modifiers     | Any access modifier            | Only public                            |
| When to use          | When classes share code        | When classes share behavior            |

---

## Practice Problems

### Problem 1: Employee Management System ⭐⭐⭐⭐⭐

**Problem:** Create a system with:

- Base class `Employee`
- Derived classes `Manager` and `Developer`
- Calculate salary with different bonuses

**Solution:**

```java
abstract class Employee {
    protected String name;
    protected int id;
    protected double baseSalary;

    Employee(String name, int id, double baseSalary) {
        this.name = name;
        this.id = id;
        this.baseSalary = baseSalary;
    }

    // Abstract method
    abstract double calculateSalary();

    void displayInfo() {
        System.out.println("ID: " + id + ", Name: " + name);
        System.out.println("Total Salary: $" + calculateSalary());
    }
}

class Manager extends Employee {
    private double bonus;

    Manager(String name, int id, double baseSalary, double bonus) {
        super(name, id, baseSalary);
        this.bonus = bonus;
    }

    @Override
    double calculateSalary() {
        return baseSalary + bonus;
    }
}

class Developer extends Employee {
    private double projectBonus;
    private int completedProjects;

    Developer(String name, int id, double baseSalary, double projectBonus, int projects) {
        super(name, id, baseSalary);
        this.projectBonus = projectBonus;
        this.completedProjects = projects;
    }

    @Override
    double calculateSalary() {
        return baseSalary + (projectBonus * completedProjects);
    }
}

public class Main {
    public static void main(String[] args) {
        Employee manager = new Manager("Alice", 101, 50000, 10000);
        Employee developer = new Developer("Bob", 102, 40000, 2000, 5);

        System.out.println("--- Manager ---");
        manager.displayInfo();

        System.out.println("\n--- Developer ---");
        developer.displayInfo();
    }
}
```

---

### Problem 2: Library System ⭐⭐⭐⭐

**Problem:** Create library system with books and members.

```java
interface Borrowable {
    void borrowItem();
    void returnItem();
    boolean isAvailable();
}

class Book implements Borrowable {
    private String title;
    private String author;
    private boolean available;

    Book(String title, String author) {
        this.title = title;
        this.author = author;
        this.available = true;
    }

    @Override
    public void borrowItem() {
        if (available) {
            available = false;
            System.out.println("Book borrowed: " + title);
        } else {
            System.out.println("Book not available: " + title);
        }
    }

    @Override
    public void returnItem() {
        available = true;
        System.out.println("Book returned: " + title);
    }

    @Override
    public boolean isAvailable() {
        return available;
    }

    void displayInfo() {
        System.out.println("Title: " + title + ", Author: " + author +
                         ", Available: " + (available ? "Yes" : "No"));
    }
}

public class Main {
    public static void main(String[] args) {
        Book book1 = new Book("Java Programming", "James Gosling");
        Book book2 = new Book("Data Structures", "Robert Sedgewick");

        book1.displayInfo();
        book1.borrowItem();
        book1.displayInfo();
        book1.borrowItem();  // Try to borrow again
        book1.returnItem();
        book1.displayInfo();
    }
}
```

---

## 💡 TCS NQT Tips

1. **Know All 4 Pillars:** Encapsulation, Inheritance, Polymorphism, Abstraction
2. **Constructor Chaining:** Understand `super()` keyword
3. **Method Overloading vs Overriding:** Common confusion point
4. **Abstract Class vs Interface:** Know the differences
5. **Access Modifiers:** private, public, protected, default
6. **`this` vs `super`:** When to use each
7. **Multiple Inheritance:** Only through interfaces in Java

---

## 🎯 Common Interview Questions

**Q1: Can we override static methods?**  
**A:** No, static methods belong to class, not object. They are hidden, not overridden.

**Q2: Can abstract class have constructors?**  
**A:** Yes, abstract classes can have constructors.

**Q3: Can interface have constructors?**  
**A:** No, interfaces cannot have constructors.

**Q4: What is the use of `final` keyword?**  
**A:**

- `final` variable: Cannot be changed (constant)
- `final` method: Cannot be overridden
- `final` class: Cannot be inherited

**Q5: Difference between method overloading and overriding?**  
**A:**

- **Overloading:** Same method name, different parameters (compile-time)
- **Overriding:** Same method signature in parent and child (runtime)

---

**Master these concepts for TCS NQT success!** 🚀
