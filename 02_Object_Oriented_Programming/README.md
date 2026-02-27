# 📚 Object-Oriented Programming (OOP)

## Overview

Object-Oriented Programming is a programming paradigm based on the concept of "objects" which contain data (attributes) and code (methods). OOP is fundamental for modern software development and frequently tested in TCS NQT.

---

## 🎯 Four Pillars of OOP

### 1. **Encapsulation** 🔒

- Bundling data and methods together
- Data hiding (private members)
- Access control through access modifiers

### 2. **Inheritance** 🧬

- Acquiring properties from parent class
- Code reusability
- "IS-A" relationship

### 3. **Polymorphism** 🎭

- Same interface, different implementations
- Method overloading (compile-time)
- Method overriding (runtime)

### 4. **Abstraction** 🎨

- Hiding complex implementation
- Showing only essential features
- Abstract classes and interfaces

---

## 📊 Key OOP Concepts

### Basic Concepts:

1. **Class** - Blueprint/template for objects
2. **Object** - Instance of a class
3. **Constructor** - Special method to initialize objects
4. **Destructor** - Cleanup method (C++)
5. **this/self** - Reference to current object
6. **static** - Class-level members
7. **Access Modifiers** - public, private, protected

### Advanced Concepts:

1. **Abstract Classes** - Cannot be instantiated
2. **Interfaces** - Contract for classes
3. **Multiple Inheritance** - Inherit from multiple classes
4. **Method Overloading** - Same name, different parameters
5. **Method Overriding** - Redefine parent method
6. **Virtual Functions** - Enable runtime polymorphism
7. **Friend Functions** - Access private members (C++)

---

## 🗂️ Language-Specific Content

Each language folder contains:

- ✅ Complete OOP concepts with examples
- ✅ All four pillars explained
- ✅ Real-world analogies
- ✅ Code implementations
- ✅ Best practices
- ✅ Common interview questions

### Navigate to:

- **[C++ OOP](C++/)** - Classes, inheritance, polymorphism
- **[Java OOP](Java/)** - Pure OOP language
- **[Python OOP](Python/)** - Pythonic OOP approach

**Note:** C doesn't support OOP directly (procedural language)

---

## 🎓 Real-World Analogies

### Class vs Object

- **Class** = Cookie Cutter (template)
- **Object** = Actual Cookie (instance)

### Encapsulation

- Like a **capsule** - internal components hidden
- Like a **car** - user doesn't need to know engine internals

### Inheritance

- Like **family traits** - children inherit from parents
- Like **vehicle hierarchy** - Car IS-A Vehicle

### Polymorphism

- Like a **person** - student at college, son at home
- Like **buttons** - power button means different things on different devices

### Abstraction

- Like a **TV remote** - complex internals, simple interface
- Like **ATM** - don't know internal banking system

---

## 📝 Quick Comparison

| Feature                  | C++                        | Java                                | Python                     |
| ------------------------ | -------------------------- | ----------------------------------- | -------------------------- |
| **OOP Support**          | Yes                        | Yes (Pure)                          | Yes                        |
| **Multiple Inheritance** | Yes                        | No (via interfaces)                 | Yes                        |
| **Access Modifiers**     | public, private, protected | public, private, protected, default | No strict (convention: \_) |
| **Constructor Name**     | Same as class              | Same as class                       | `__init__`                 |
| **Destructor**           | `~ClassName()`             | `finalize()`                        | `__del__`                  |
| **Abstract Classes**     | Yes                        | Yes                                 | Yes (ABC module)           |
| **Interfaces**           | No (abstract classes)      | Yes                                 | No (abstract classes)      |
| **Operator Overloading** | Yes                        | Limited                             | Yes                        |

---

## 🎯 TCS NQT Focus Areas

### High Priority:

1. **Class and Objects** ⭐⭐⭐⭐⭐
   - Creating classes
   - Creating objects
   - Accessing members

2. **Encapsulation** ⭐⭐⭐⭐⭐
   - Data hiding
   - Getters and setters
   - Access modifiers

3. **Inheritance** ⭐⭐⭐⭐⭐
   - Single inheritance
   - Types of inheritance
   - super/base class access

4. **Polymorphism** ⭐⭐⭐⭐
   - Method overloading
   - Method overriding
   - Runtime vs compile-time

### Medium Priority:

1. **Constructors** ⭐⭐⭐⭐
2. **Abstraction** ⭐⭐⭐
3. **Static members** ⭐⭐⭐
4. **Interfaces** ⭐⭐⭐

### Low Priority:

1. Virtual functions (C++)
2. Friend functions (C++)
3. Multiple inheritance complexities

---

## 💡 Common Interview Questions

### Conceptual:

1. What is OOP?
2. Explain the four pillars of OOP
3. Difference between class and object
4. What is encapsulation?
5. What is inheritance? Types?
6. What is polymorphism?
7. Difference between overloading and overriding
8. What is abstraction?
9. What is an interface?
10. What is a constructor?

### Code-Based:

1. Create a class with private members and public methods
2. Implement inheritance (parent-child relationship)
3. Demonstrate method overloading
4. Demonstrate method overriding
5. Create abstract class
6. Implement interface
7. Use static members

---

## 📊 Complexity Analysis

### Time Complexity:

- Object creation: O(1)
- Method call: O(1)
- Accessing member: O(1)

### Space Complexity:

- Each object: O(n) where n = number of instance variables
- Static members: O(1) (shared across all objects)

---

## 🚨 Common Mistakes

### 1. Confusing Class with Object

```
❌ Class is the instance
✅ Object is the instance of class
```

### 2. Not Using Encapsulation

```
❌ Making all data public
✅ Making data private, providing public methods
```

### 3. Forgetting super/base Constructor

```
❌ Not calling parent constructor in child
✅ Properly calling parent constructor
```

### 4. Overriding vs Overloading Confusion

```
Overloading = Same name, different parameters (compile-time)
Overriding = Same signature in child class (runtime)
```

---

## 💼 Best Practices

1. **Use encapsulation** - Keep data private
2. **Follow single responsibility** - One class, one purpose
3. **Prefer composition over inheritance** when appropriate
4. **Use meaningful class names** - PascalCase convention
5. **Document your classes** - Comments for complex logic
6. **Keep classes cohesive** - Related functionality together
7. **Avoid deep inheritance hierarchies** - Max 3-4 levels
8. **Use interfaces** for contracts (Java)
9. **Initialize all members** in constructor
10. **Follow SOLID principles** for good design

---

## 🎓 Learning Path

```
Class & Objects → Encapsulation → Constructors →
Inheritance → Polymorphism → Abstraction →
Interfaces → Advanced Topics
```

### Recommended Order:

1. **Week 1**: Class, Object, Constructor
2. **Week 2**: Encapsulation, Access Modifiers
3. **Week 3**: Inheritance (all types)
4. **Week 4**: Polymorphism (overloading, overriding)
5. **Week 5**: Abstraction, Interfaces
6. **Week 6**: Practice problems

---

## 📚 Practice Problems

Each language folder contains:

1. Create Student class with attributes
2. Implement Bank Account with encapsulation
3. Create Shape hierarchy with inheritance
4. Demonstrate method overloading
5. Demonstrate method overriding
6. Create abstract class
7. Implement interface
8. Use static members
9. Create complex hierarchies
10. Real-world scenarios

---

## 🎯 Tips for TCS NQT

### Must Know:

- **Definition of OOP and its pillars**
- **Class and object creation**
- **Access modifiers**
- **Basic inheritance**
- **Method overloading vs overriding**
- **Constructor usage**

### Likely Questions:

1. "Create a class with private data and public methods"
2. "Implement inheritance between two classes"
3. "Show method overriding example"
4. "Explain polymorphism with code"

### Quick Prep:

- Memorize four pillars with examples
- Practice creating simple class hierarchies
- Understand when to use each concept
- Know syntax in your chosen language

---

## 📖 Additional Resources

- Each language folder has detailed README
- Complete code examples provided
- Real-world analogies for each concept
- Practice problems with solutions
- Interview preparation questions

---

**Master OOP concepts - they're fundamental to modern programming and frequently tested!** 🚀
