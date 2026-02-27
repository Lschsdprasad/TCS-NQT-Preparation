# ⚠️ Exception Handling - Complete Guide

## Overview

**Exception Handling** manages errors and abnormal conditions gracefully.

**Key Idea:** Detect errors early, handle appropriately, continue execution.

---

## C++ Exception Handling

### Basic Try-Catch

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

int main() {
    try {
        if (age < 0) {
            throw invalid_argument("Age cannot be negative");
        }
    }
    catch (invalid_argument& e) {
        cout << "Error: " << e.what() << endl;
    }
    catch (exception& e) {
        cout << "Generic error: " << e.what() << endl;
    }

    return 0;
}
```

### Try-Catch-Finally

```cpp
int main() {
    try {
        // Code that might throw
        risky_operation();
    }
    catch (exception& e) {
        cout << "Caught: " << e.what() << endl;
    }
    // No finally in C++, use RAII instead
}
```

### Standard Exceptions

```cpp
#include <stdexcept>

// Hierarchy of standard exceptions
try {
    int arr[5];
    cout << arr.at(10);  // Throws out_of_range

    int x = stoi("abc");  // Throws invalid_argument

    dynamic_cast<Derived&>(base_obj);  // Throws bad_cast
}
catch (out_of_range& e) {
    cout << "Out of range" << endl;
}
catch (invalid_argument& e) {
    cout << "Invalid argument" << endl;
}
catch (bad_cast& e) {
    cout << "Bad cast" << endl;
}
catch (exception& e) {
    cout << "Generic exception" << endl;
}
```

---

## Custom Exceptions

### Creating Custom Exception

```cpp
class MyException : public exception {
private:
    string message;

public:
    MyException(const string& msg) : message(msg) {}

    virtual const char* what() const noexcept override {
        return message.c_str();
    }
};

// Usage
try {
    if (value < 0) {
        throw MyException("Value must be positive");
    }
}
catch (MyException& e) {
    cout << "Custom error: " << e.what() << endl;
}
```

### Exception Hierarchy

```cpp
class AppException : public exception {};

class ValidationException : public AppException {
public:
    const char* what() const noexcept {
        return "Validation failed";
    }
};

class FileException : public AppException {
public:
    const char* what() const noexcept {
        return "File operation failed";
    }
};

try {
    if (!valid) throw ValidationException();
    if (!file) throw FileException();
}
catch (ValidationException& e) {
    // Handle validation
}
catch (FileException& e) {
    // Handle file error
}
catch (AppException& e) {
    // Catch all app exceptions
}
```

---

## Exception Safety Guarantees

### 1. No-Throw Guarantee

```cpp
void swap(MyClass& other) noexcept {
    // Guaranteed not to throw
    int temp = value;
    value = other.value;
    other.value = temp;
}
```

### 2. Strong Guarantee

```cpp
void transfer(Account& from, Account& to, int amount) {
    if (amount > from.balance) {
        throw insufficient_funds();  // No state change
    }

    from.withdraw(amount);
    to.deposit(amount);  // If this fails, withdraw is undone
}
```

### 3. Basic Guarantee

```cpp
void update(vector<int>& data) {
    for (int& x : data) {
        if (x < 0) throw invalid_value();
        x *= 2;  // Some items updated before error
    }
}
```

---

## Best Practices

### 1. RAII (Resource Acquisition Is Initialization)

```cpp
class File {
    FILE* fp;

public:
    File(const string& name) {
        fp = fopen(name.c_str(), "r");
        if (!fp) throw file_open_error();
    }

    ~File() {
        if (fp) fclose(fp);  // Always cleanup
    }
};

void process() {
    try {
        File f("data.txt");
        // Use file
    }
    catch (file_open_error& e) {
        cout << "Cannot open file" << endl;
    }
    // File automatically closed
}
```

### 2. Specific Exception Handling

```cpp
// ❌ Avoid catching all
try {
    process();
}
catch (...) {  // Catches everything
    cout << "Error" << endl;
}

// ✅ Catch specific exceptions
try {
    process();
}
catch (ValueError& e) {
    cout << "Value error: " << e.what() << endl;
}
catch (FileError& e) {
    cout << "File error: " << e.what() << endl;
}
```

### 3. Exception Propagation

```cpp
void lowLevel() {
    if (error) throw my_exception("details");
}

void midLevel() {
    try {
        lowLevel();
    }
    catch (my_exception& e) {
        // Log or wrap
        throw my_exception(string("Mid level: ") + e.what());
    }
}

void highLevel() {
    try {
        midLevel();
    }
    catch (my_exception& e) {
        // Handle at top level
        cout << e.what() << endl;
    }
}
```

---

## Java Exception Handling

### Try-Catch-Finally

```java
public class FileProcessor {
    public void readFile() {
        FileReader fr = null;
        try {
            fr = new FileReader("data.txt");
            // Read file
        }
        catch (FileNotFoundException e) {
            System.out.println("File not found: " + e.getMessage());
        }
        catch (IOException e) {
            System.out.println("IO error: " + e.getMessage());
        }
        finally {
            // Always executed
            if (fr != null) {
                try {
                    fr.close();
                }
                catch (IOException e) {
                    System.out.println("Close error");
                }
            }
        }
    }
}
```

### Try-With-Resources (Java 7+)

```java
public void readFile() {
    try (FileReader fr = new FileReader("data.txt")) {
        // Read file
    }
    catch (IOException e) {
        System.out.println("Error: " + e.getMessage());
    }
    // FileReader automatically closed
}
```

### Custom Exception

```java
public class InsufficientFundsException extends Exception {
    public InsufficientFundsException(String message) {
        super(message);
    }
}

public class BankAccount {
    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException("Insufficient balance");
        }
        balance -= amount;
    }
}
```

### Checked vs Unchecked

```java
// Checked exception - must be caught or declared
public void readFile() throws IOException {
    FileReader fr = new FileReader("data.txt");
}

// Unchecked exception - no declaration needed
public void divide(int a, int b) {
    return a / b;  // May throw ArithmeticException
}
```

---

## Python Exception Handling

### Basic Try-Except

```python
try:
    value = int("abc")  # Throws ValueError
    arr = [1, 2, 3]
    print(arr[10])      # Throws IndexError
except ValueError as e:
    print(f"Value error: {e}")
except IndexError as e:
    print(f"Index error: {e}")
except Exception as e:
    print(f"Generic error: {e}")
else:
    print("No exception occurred")
finally:
    print("Cleanup code")
```

### Custom Exception

```python
class InsufficientFundsException(Exception):
    def __init__(self, message):
        self.message = message
        super().__init__(self.message)

class BankAccount:
    def __init__(self, balance):
        self.balance = balance

    def withdraw(self, amount):
        if amount > self.balance:
            raise InsufficientFundsException("Insufficient funds")
        self.balance -= amount

try:
    acc = BankAccount(100)
    acc.withdraw(150)
except InsufficientFundsException as e:
    print(f"Error: {e.message}")
```

### Context Managers

```python
class FileHandler:
    def __init__(self, filename):
        self.filename = filename
        self.file = None

    def __enter__(self):
        self.file = open(self.filename, 'r')
        return self.file

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            self.file.close()
        return False  # Don't suppress exception

# Usage
with FileHandler("data.txt") as f:
    data = f.read()
# File automatically closed
```

---

## Exception Handling Patterns

### Pattern 1: Wrap and Re-throw

```cpp
try {
    lowLevelOperation();
}
catch (const exception& e) {
    throw custom_exception(string("Operation failed: ") + e.what());
}
```

### Pattern 2: Fallback

```cpp
try {
    primary_strategy();
}
catch (const exception&) {
    cout << "Primary failed, using fallback" << endl;
    fallback_strategy();
}
```

### Pattern 3: Resource Cleanup

```cpp
try {
    acquire_resource();
    use_resource();
}
catch (...) {
    release_resource();
    throw;
}
```

---

## Problems

### Problem 1: File Processing ⭐⭐⭐⭐

```cpp
void processFile(const string& filename) {
    ifstream file;

    try {
        file.open(filename);
        if (!file.is_open()) {
            throw runtime_error("Cannot open file");
        }

        string line;
        while (getline(file, line)) {
            if (line.empty()) {
                throw invalid_argument("Empty line found");
            }
            // Process line
        }
    }
    catch (const runtime_error& e) {
        cerr << "File error: " << e.what() << endl;
    }
    catch (const invalid_argument& e) {
        cerr << "Input error: " << e.what() << endl;
    }
    catch (const exception& e) {
        cerr << "Unexpected error: " << e.what() << endl;
    }

    if (file.is_open()) {
        file.close();
    }
}
```

---

## 💡 TCS NQT Tips

1. **Use specific exceptions** - Don't catch `Exception` everywhere
2. **RAII pattern** - Resources cleaned up automatically
3. **Exception safety** - Know your guarantees
4. **No empty catch blocks** - Always log or handle
5. **Hierarchy matters** - Base exceptions catch subclasses
6. **noexcept** - Mark functions that don't throw
7. **Practice problems:** Bank transfers, file processing, validation
8. **Common errors:** Memory leaks, resource leaks, partial state

---

## Standard Exception Hierarchy (C++)

```
exception
├── logic_error
│   ├── invalid_argument
│   ├── out_of_range
│   └── length_error
├── runtime_error
│   ├── range_error
│   └── overflow_error
└── bad_alloc
```

---

**Master exception handling for robust applications!** ⚠️
