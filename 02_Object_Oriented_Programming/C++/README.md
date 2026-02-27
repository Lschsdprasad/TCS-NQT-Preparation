# 📘 C++ Object-Oriented Programming - Complete Guide

## Table of Contents

1. [Class and Objects](#class-and-objects)
2. [Encapsulation](#encapsulation)
3. [Inheritance](#inheritance)
4. [Polymorphism](#polymorphism)
5. [Abstraction](#abstraction)
6. [Advanced OOP Concepts](#advanced-oop-concepts)
7. [Practice Problems](#practice-problems)

---

## Class and Objects

### Basic Class Definition

```cpp
#include <iostream>
#include <string>
using namespace std;

// Class definition
class Student {
    // Private members (data hiding)
private:
    int rollNo;
    string name;
    float marks;

// Public members (interface)
public:
    // Constructor
    Student(int r, string n, float m) {
        rollNo = r;
        name = n;
        marks = m;
    }

    // Default constructor
    Student() {
        rollNo = 0;
        name = "";
        marks = 0.0;
    }

    // Member functions
    void display() {
        cout << "Roll No: " << rollNo << endl;
        cout << "Name: " << name << endl;
        cout << "Marks: " << marks << endl;
    }

    // Getter methods
    int getRollNo() { return rollNo; }
    string getName() { return name; }
    float getMarks() { return marks; }

    // Setter methods
    void setMarks(float m) {
        if (m >= 0 && m <= 100) {
            marks = m;
        }
    }
};

int main() {
    // Creating objects
    Student s1(101, "Alice", 85.5);
    Student s2(102, "Bob", 90.0);

    // Accessing public members
    s1.display();
    cout << endl;
    s2.display();

    // Using setter
    s1.setMarks(95.0);
    cout << "\nAfter updating marks:" << endl;
    s1.display();

    return 0;
}
```

**Output:**

```
Roll No: 101
Name: Alice
Marks: 85.5

Roll No: 102
Name: Bob
Marks: 90

After updating marks:
Roll No: 101
Name: Alice
Marks: 95
```

**Time Complexity:** O(1) for all operations  
**Space Complexity:** O(1) per object

---

## Encapsulation

### Data Hiding Example

```cpp
#include <iostream>
#include <string>
using namespace std;

class BankAccount {
private:
    int accountNumber;
    string holderName;
    double balance;

public:
    // Constructor
    BankAccount(int accNum, string name, double initialBalance) {
        accountNumber = accNum;
        holderName = name;
        balance = initialBalance;
    }

    // Deposit money
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            cout << "Deposited: " << amount << endl;
            cout << "New Balance: " << balance << endl;
        } else {
            cout << "Invalid amount!" << endl;
        }
    }

    // Withdraw money
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            cout << "Withdrawn: " << amount << endl;
            cout << "Remaining Balance: " << balance << endl;
        } else {
            cout << "Insufficient balance or invalid amount!" << endl;
        }
    }

    // Check balance
    double getBalance() {
        return balance;
    }

    // Display account details
    void displayInfo() {
        cout << "Account Number: " << accountNumber << endl;
        cout << "Holder Name: " << holderName << endl;
        cout << "Balance: " << balance << endl;
    }
};

int main() {
    BankAccount account(12345, "Alice", 1000.0);

    account.displayInfo();
    cout << endl;

    account.deposit(500.0);
    cout << endl;

    account.withdraw(300.0);
    cout << endl;

    account.displayInfo();

    return 0;
}
```

**Key Points:**

- Data members are **private**
- Access only through **public methods**
- **Validation** in methods ensures data integrity
- **Encapsulation** prevents unauthorized access

---

## Inheritance

### Single Inheritance

```cpp
#include <iostream>
#include <string>
using namespace std;

// Base class (Parent)
class Person {
protected:  // Accessible in derived class
    string name;
    int age;

public:
    Person(string n, int a) : name(n), age(a) {}

    void displayPerson() {
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
    }
};

// Derived class (Child)
class Student : public Person {
private:
    int rollNo;
    float marks;

public:
    Student(string n, int a, int roll, float m)
        : Person(n, a) {  // Call parent constructor
        rollNo = roll;
        marks = m;
    }

    void displayStudent() {
        displayPerson();  // Call parent method
        cout << "Roll No: " << rollNo << endl;
        cout << "Marks: " << marks << endl;
    }
};

int main() {
    Student s1("Alice", 20, 101, 85.5);

    cout << "Student Details:" << endl;
    s1.displayStudent();

    return 0;
}
```

### Types of Inheritance

```cpp
#include <iostream>
using namespace std;

// 1. Single Inheritance (shown above)

// 2. Multilevel Inheritance
class GrandParent {
public:
    void showGrandParent() {
        cout << "GrandParent class" << endl;
    }
};

class Parent : public GrandParent {
public:
    void showParent() {
        cout << "Parent class" << endl;
    }
};

class Child : public Parent {
public:
    void showChild() {
        cout << "Child class" << endl;
    }
};

// 3. Multiple Inheritance
class Father {
public:
    void displayFather() {
        cout << "Father's traits" << endl;
    }
};

class Mother {
public:
    void displayMother() {
        cout << "Mother's traits" << endl;
    }
};

class Son : public Father, public Mother {
public:
    void displaySon() {
        cout << "Son's traits" << endl;
    }
};

// 4. Hierarchical Inheritance
class Vehicle {
public:
    void start() {
        cout << "Vehicle started" << endl;
    }
};

class Car : public Vehicle {
public:
    void drive() {
        cout << "Car driving" << endl;
    }
};

class Bike : public Vehicle {
public:
    void ride() {
        cout << "Bike riding" << endl;
    }
};

int main() {
    // Multilevel
    cout << "Multilevel Inheritance:" << endl;
    Child c;
    c.showGrandParent();
    c.showParent();
    c.showChild();

    // Multiple
    cout << "\nMultiple Inheritance:" << endl;
    Son son;
    son.displayFather();
    son.displayMother();
    son.displaySon();

    // Hierarchical
    cout << "\nHierarchical Inheritance:" << endl;
    Car car;
    car.start();
    car.drive();

    Bike bike;
    bike.start();
    bike.ride();

    return 0;
}
```

**Access Specifiers in Inheritance:**

| Base Class    | public    | protected | private |
| ------------- | --------- | --------- | ------- |
| **public**    | public    | protected | private |
| **protected** | protected | protected | private |
| **private**   | private   | private   | private |

---

## Polymorphism

### 1. Compile-Time Polymorphism (Method Overloading)

```cpp
#include <iostream>
using namespace std;

class Calculator {
public:
    // Overloaded add methods
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Overloaded display methods
    void display(int x) {
        cout << "Integer: " << x << endl;
    }

    void display(double x) {
        cout << "Double: " << x << endl;
    }

    void display(string x) {
        cout << "String: " << x << endl;
    }
};

int main() {
    Calculator calc;

    cout << "add(5, 3) = " << calc.add(5, 3) << endl;
    cout << "add(5.5, 3.2) = " << calc.add(5.5, 3.2) << endl;
    cout << "add(5, 3, 2) = " << calc.add(5, 3, 2) << endl;

    cout << endl;
    calc.display(10);
    calc.display(3.14);
    calc.display("Hello");

    return 0;
}
```

### 2. Runtime Polymorphism (Method Overriding + Virtual Functions)

```cpp
#include <iostream>
#include <string>
using namespace std;

// Base class
class Animal {
public:
    // Virtual function for runtime polymorphism
    virtual void makeSound() {
        cout << "Animal makes a sound" << endl;
    }

    virtual void move() {
        cout << "Animal moves" << endl;
    }

    // Virtual destructor (important!)
    virtual ~Animal() {
        cout << "Animal destructor" << endl;
    }
};

// Derived class 1
class Dog : public Animal {
public:
    // Override base class method
    void makeSound() override {
        cout << "Dog barks: Woof! Woof!" << endl;
    }

    void move() override {
        cout << "Dog runs on four legs" << endl;
    }

    ~Dog() {
        cout << "Dog destructor" << endl;
    }
};

// Derived class 2
class Cat : public Animal {
public:
    void makeSound() override {
        cout << "Cat meows: Meow! Meow!" << endl;
    }

    void move() override {
        cout << "Cat walks silently" << endl;
    }

    ~Cat() {
        cout << "Cat destructor" << endl;
    }
};

int main() {
    // Base class pointer to derived class objects
    Animal* animal1 = new Dog();
    Animal* animal2 = new Cat();

    // Runtime polymorphism in action
    cout << "Animal 1:" << endl;
    animal1->makeSound();  // Calls Dog's makeSound()
    animal1->move();

    cout << "\nAnimal 2:" << endl;
    animal2->makeSound();  // Calls Cat's makeSound()
    animal2->move();

    // Cleanup
    cout << "\nCleanup:" << endl;
    delete animal1;
    cout << endl;
    delete animal2;

    return 0;
}
```

**Output:**

```
Animal 1:
Dog barks: Woof! Woof!
Dog runs on four legs

Animal 2:
Cat meows: Meow! Meow!
Cat walks silently

Cleanup:
Dog destructor
Animal destructor

Cat destructor
Animal destructor
```

**Key Points:**

- Use `virtual` keyword for runtime polymorphism
- Use `override` keyword (C++11) for clarity
- Always use virtual destructor in base class
- Base class pointer can point to derived class objects

---

## Abstraction

### Pure Virtual Functions and Abstract Classes

```cpp
#include <iostream>
#include <string>
using namespace std;

// Abstract class (has pure virtual function)
class Shape {
protected:
    string name;

public:
    Shape(string n) : name(n) {}

    // Pure virtual functions (= 0 makes it abstract)
    virtual double area() = 0;
    virtual double perimeter() = 0;

    // Concrete method
    void display() {
        cout << "Shape: " << name << endl;
        cout << "Area: " << area() << endl;
        cout << "Perimeter: " << perimeter() << endl;
    }

    virtual ~Shape() {}
};

// Concrete class - implements abstract methods
class Circle : public Shape {
private:
    double radius;

public:
    Circle(double r) : Shape("Circle"), radius(r) {}

    double area() override {
        return 3.14159 * radius * radius;
    }

    double perimeter() override {
        return 2 * 3.14159 * radius;
    }
};

class Rectangle : public Shape {
private:
    double length, width;

public:
    Rectangle(double l, double w) : Shape("Rectangle"), length(l), width(w) {}

    double area() override {
        return length * width;
    }

    double perimeter() override {
        return 2 * (length + width);
    }
};

int main() {
    // Cannot create object of abstract class
    // Shape s;  // Error!

    // Can create pointers
    Shape* shape1 = new Circle(5.0);
    Shape* shape2 = new Rectangle(4.0, 6.0);

    cout << "Shape 1:" << endl;
    shape1->display();

    cout << "\nShape 2:" << endl;
    shape2->display();

    delete shape1;
    delete shape2;

    return 0;
}
```

**Output:**

```
Shape 1:
Shape: Circle
Area: 78.5397
Perimeter: 31.4159

Shape 2:
Shape: Rectangle
Area: 24
Perimeter: 20
```

---

## Advanced OOP Concepts

### 1. Static Members

```cpp
#include <iostream>
using namespace std;

class Counter {
private:
    static int count;  // Static variable (shared by all objects)
    int id;

public:
    Counter() {
        id = ++count;
    }

    void display() {
        cout << "Object ID: " << id << ", Total Count: " << count << endl;
    }

    // Static function (can only access static members)
    static int getCount() {
        return count;
    }
};

// Initialize static variable
int Counter::count = 0;

int main() {
    Counter c1, c2, c3;

    c1.display();
    c2.display();
    c3.display();

    cout << "Total objects created: " << Counter::getCount() << endl;

    return 0;
}
```

### 2. Friend Functions

```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double width;

public:
    Box(double w) : width(w) {}

    // Friend function declaration
    friend void printWidth(Box box);
    friend class Printer;  // Friend class
};

// Friend function definition (can access private members)
void printWidth(Box box) {
    cout << "Width of box: " << box.width << endl;
}

// Friend class
class Printer {
public:
    void print(Box box) {
        cout << "Printing box width: " << box.width << endl;
    }
};

int main() {
    Box box(10.5);

    // Friend function can access private members
    printWidth(box);

    Printer printer;
    printer.print(box);

    return 0;
}
```

### 3. Operator Overloading

```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    double real, imag;

public:
    Complex(double r = 0, double i = 0) : real(r), imag(i) {}

    // Overload + operator
    Complex operator + (const Complex& c) {
        return Complex(real + c.real, imag + c.imag);
    }

    // Overload << operator (friend function)
    friend ostream& operator << (ostream& out, const Complex& c);
};

ostream& operator << (ostream& out, const Complex& c) {
    out << c.real << " + " << c.imag << "i";
    return out;
}

int main() {
    Complex c1(3.0, 4.0);
    Complex c2(1.5, 2.5);

    Complex c3 = c1 + c2;  // Uses overloaded +

    cout << "c1 = " << c1 << endl;
    cout << "c2 = " << c2 << endl;
    cout << "c3 = c1 + c2 = " << c3 << endl;

    return 0;
}
```

### 4. Copy Constructor and Assignment Operator

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class String {
private:
    char* str;
    int length;

public:
    // Constructor
    String(const char* s) {
        length = strlen(s);
        str = new char[length + 1];
        strcpy(str, s);
    }

    // Copy constructor (deep copy)
    String(const String& source) {
        length = source.length;
        str = new char[length + 1];
        strcpy(str, source.str);
        cout << "Copy constructor called" << endl;
    }

    // Assignment operator (deep copy)
    String& operator=(const String& source) {
        if (this != &source) {  // Self-assignment check
            delete[] str;
            length = source.length;
            str = new char[length + 1];
            strcpy(str, source.str);
            cout << "Assignment operator called" << endl;
        }
        return *this;
    }

    // Destructor
    ~String() {
        delete[] str;
    }

    void display() {
        cout << "String: " << str << endl;
    }
};

int main() {
    String s1("Hello");
    s1.display();

    String s2 = s1;  // Copy constructor
    s2.display();

    String s3("World");
    s3 = s1;  // Assignment operator
    s3.display();

    return 0;
}
```

---

## Practice Problems

### Problem 1: Employee Management System

```cpp
#include <iostream>
#include <string>
using namespace std;

class Employee {
private:
    int id;
    string name;
    double salary;

public:
    Employee(int i, string n, double s) : id(i), name(n), salary(s) {}

    virtual void display() {
        cout << "ID: " << id << ", Name: " << name << ", Salary: " << salary << endl;
    }

    virtual double calculateBonus() = 0;  // Pure virtual

    virtual ~Employee() {}
};

class Manager : public Employee {
private:
    string department;

public:
    Manager(int i, string n, double s, string dept)
        : Employee(i, n, s), department(dept) {}

    void display() override {
        Employee::display();
        cout << "Department: " << department << endl;
    }

    double calculateBonus() override {
        return 0.20;  // 20% bonus
    }
};

class Developer : public Employee {
private:
    string technology;

public:
    Developer(int i, string n, double s, string tech)
        : Employee(i, n, s), technology(tech) {}

    void display() override {
        Employee::display();
        cout << "Technology: " << technology << endl;
    }

    double calculateBonus() override {
        return 0.15;  // 15% bonus
    }
};

int main() {
    Employee* emp1 = new Manager(101, "Alice", 100000, "IT");
    Employee* emp2 = new Developer(102, "Bob", 80000, "C++");

    cout << "Manager Details:" << endl;
    emp1->display();
    cout << "Bonus Percentage: " << emp1->calculateBonus() * 100 << "%" << endl;

    cout << "\nDeveloper Details:" << endl;
    emp2->display();
    cout << "Bonus Percentage: " << emp2->calculateBonus() * 100 << "%" << endl;

    delete emp1;
    delete emp2;

    return 0;
}
```

### Problem 2: Library System

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class Book {
private:
    int bookId;
    string title;
    string author;
    bool isIssued;

public:
    Book(int id, string t, string a)
        : bookId(id), title(t), author(a), isIssued(false) {}

    int getId() { return bookId; }
    string getTitle() { return title; }
    bool getIssuedStatus() { return isIssued; }

    void issueBook() {
        if (!isIssued) {
            isIssued = true;
            cout << "Book issued: " << title << endl;
        } else {
            cout << "Book already issued!" << endl;
        }
    }

    void returnBook() {
        if (isIssued) {
            isIssued = false;
            cout << "Book returned: " << title << endl;
        } else {
            cout << "Book was not issued!" << endl;
        }
    }

    void display() {
        cout << "ID: " << bookId << ", Title: " << title
             << ", Author: " << author
             << ", Status: " << (isIssued ? "Issued" : "Available") << endl;
    }
};

class Library {
private:
    vector<Book> books;

public:
    void addBook(Book book) {
        books.push_back(book);
        cout << "Book added to library" << endl;
    }

    void displayAllBooks() {
        cout << "\nLibrary Books:" << endl;
        for (auto& book : books) {
            book.display();
        }
    }

    void issueBook(int bookId) {
        for (auto& book : books) {
            if (book.getId() == bookId) {
                book.issueBook();
                return;
            }
        }
        cout << "Book not found!" << endl;
    }

    void returnBook(int bookId) {
        for (auto& book : books) {
            if (book.getId() == bookId) {
                book.returnBook();
                return;
            }
        }
        cout << "Book not found!" << endl;
    }
};

int main() {
    Library library;

    library.addBook(Book(101, "C++ Programming", "Bjarne Stroustrup"));
    library.addBook(Book(102, "Clean Code", "Robert Martin"));
    library.addBook(Book(103, "Algorithms", "Cormen"));

    library.displayAllBooks();

    cout << "\nIssuing book 101:" << endl;
    library.issueBook(101);

    library.displayAllBooks();

    cout << "\nReturning book 101:" << endl;
    library.returnBook(101);

    library.displayAllBooks();

    return 0;
}
```

---

## Common Interview Questions

### 1. What is OOP?

Object-Oriented Programming is a paradigm based on objects that contain data (attributes) and code (methods). It focuses on four main principles: Encapsulation, Inheritance, Polymorphism, and Abstraction.

### 2. What is the difference between class and object?

- **Class**: Blueprint or template (e.g., Car design)
- **Object**: Instance of a class (e.g., Actual car)

### 3. What are access specifiers?

- **public**: Accessible everywhere
- **private**: Accessible only within class
- **protected**: Accessible in class and derived classes

### 4. What is constructor?

Special member function called when object is created. Same name as class, no return type.

### 5. What is virtual function?

Function in base class that can be overridden in derived class. Enables runtime polymorphism.

---

**Master C++ OOP to write robust, maintainable, and reusable code!** 🚀
