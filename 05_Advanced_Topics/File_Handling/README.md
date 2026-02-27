# 📁 File Handling - Complete Guide

## Overview

**File Handling** involves reading, writing, and managing files.

**Key Idea:** Efficient I/O operations with proper resource management.

---

## File Modes

| Mode | Description                    |
| ---- | ------------------------------ |
| `r`  | Read - file must exist         |
| `w`  | Write - creates/truncates file |
| `a`  | Append - adds to end           |
| `r+` | Read & Write                   |
| `w+` | Read & Write - truncates       |
| `a+` | Read & Append                  |
| `rb` | Binary read                    |
| `wb` | Binary write                   |

---

## C++ File Handling

### 1. Write to File

```cpp
#include <fstream>
#include <iostream>
using namespace std;

int main() {
    ofstream outfile("output.txt");

    if (!outfile.is_open()) {
        cerr << "Cannot open file" << endl;
        return 1;
    }

    outfile << "Hello, World!" << endl;
    outfile << "Line 2" << endl;
    outfile << 42 << endl;

    outfile.close();

    return 0;
}
```

### 2. Read from File

```cpp
#include <fstream>
#include <string>
using namespace std;

int main() {
    ifstream infile("output.txt");

    if (!infile.is_open()) {
        cerr << "Cannot open file" << endl;
        return 1;
    }

    string line;
    while (getline(infile, line)) {
        cout << line << endl;
    }

    infile.close();

    return 0;
}
```

### 3. Read Line by Line

```cpp
ifstream infile("data.txt");
string line;

while (getline(infile, line)) {
    // Process line
    cout << line << endl;
}

infile.close();
```

### 4. Read Word by Word

```cpp
ifstream infile("data.txt");
string word;

while (infile >> word) {
    cout << word << endl;
}

infile.close();
```

### 5. Read Character by Character

```cpp
ifstream infile("data.txt");
char ch;

while (infile.get(ch)) {
    cout << ch;
}

infile.close();
```

### 6. Read Binary File

```cpp
#include <fstream>

int main() {
    ifstream infile("data.bin", ios::binary);

    if (!infile.is_open()) {
        cerr << "Error" << endl;
        return 1;
    }

    // Get file size
    infile.seekg(0, ios::end);
    int size = infile.tellg();
    infile.seekg(0, ios::beg);

    // Read binary data
    char* buffer = new char[size];
    infile.read(buffer, size);

    infile.close();
    delete[] buffer;

    return 0;
}
```

### 7. Random Access (Seek)

```cpp
#include <fstream>

int main() {
    fstream file("data.txt", ios::in | ios::out);

    // Go to 5th byte from beginning
    file.seekg(5, ios::beg);

    // Go to 5th byte from end
    file.seekg(-5, ios::end);

    // Get current position
    int pos = file.tellg();

    // Read from position
    string word;
    file >> word;

    // Seek and write
    file.seekp(0, ios::beg);
    file << "New content";

    file.close();

    return 0;
}
```

---

## Java File Handling

### 1. Write to File

```java
import java.io.*;

public class FileWriter {
    public static void main(String[] args) {
        try {
            FileWriter fw = new FileWriter("output.txt");
            fw.write("Hello, World!\n");
            fw.write("Line 2\n");
            fw.close();
        }
        catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

### 2. Read from File

```java
import java.io.*;
import java.nio.file.*;

public class FileReader {
    public static void main(String[] args) {
        try {
            BufferedReader br = new BufferedReader(new java.io.FileReader("output.txt"));
            String line;
            while ((line = br.readLine()) != null) {
                System.out.println(line);
            }
            br.close();
        }
        catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

### 3. Using Scanner

```java
import java.io.*;
import java.util.*;

public class ScannerExample {
    public static void main(String[] args) {
        try {
            Scanner scanner = new Scanner(new File("data.txt"));

            while (scanner.hasNextLine()) {
                String line = scanner.nextLine();
                System.out.println(line);
            }

            scanner.close();
        }
        catch (FileNotFoundException e) {
            System.out.println("File not found");
        }
    }
}
```

### 4. Files API (Java NIO)

```java
import java.nio.file.*;

public class NIOExample {
    public static void main(String[] args) {
        try {
            // Read all lines
            List<String> lines = Files.readAllLines(Paths.get("data.txt"));

            for (String line : lines) {
                System.out.println(line);
            }

            // Write lines
            String content = "Hello World\nLine 2";
            Files.write(Paths.get("output.txt"), content.getBytes());
        }
        catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

---

## Python File Handling

### 1. Write to File

```python
# Simple write
with open("output.txt", "w") as f:
    f.write("Hello, World!\n")
    f.write("Line 2\n")

# Append
with open("output.txt", "a") as f:
    f.write("Line 3\n")

# Write multiple lines
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]
with open("output.txt", "w") as f:
    f.writelines(lines)
```

### 2. Read from File

```python
# Read entire file
with open("output.txt", "r") as f:
    content = f.read()
    print(content)

# Read line by line
with open("output.txt", "r") as f:
    for line in f:
        print(line.strip())

# Read all lines as list
with open("output.txt", "r") as f:
    lines = f.readlines()
    print(lines)
```

### 3. CSV Handling

```python
import csv

# Write CSV
with open("data.csv", "w", newline='') as f:
    writer = csv.writer(f)
    writer.writerow(["Name", "Age", "City"])
    writer.writerow(["Alice", 25, "NYC"])
    writer.writerow(["Bob", 30, "LA"])

# Read CSV
with open("data.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)
```

### 4. JSON Handling

```python
import json

# Write JSON
data = {
    "name": "Alice",
    "age": 25,
    "city": "NYC"
}

with open("data.json", "w") as f:
    json.dump(data, f, indent=4)

# Read JSON
with open("data.json", "r") as f:
    data = json.load(f)
    print(data["name"])
```

---

## File Operations

### Check if File Exists

```cpp
// C++
#include <filesystem>
#include <fstream>

if (filesystem::exists("file.txt")) {
    cout << "File exists" << endl;
}
```

```java
// Java
import java.io.File;

File file = new File("file.txt");
if (file.exists()) {
    System.out.println("File exists");
}
```

```python
# Python
import os

if os.path.exists("file.txt"):
    print("File exists")
```

### Delete File

```cpp
// C++
#include <filesystem>

filesystem::remove("file.txt");
```

```java
// Java
File file = new File("file.txt");
file.delete();
```

```python
# Python
import os

os.remove("file.txt")
```

### Get File Size

```cpp
// C++
#include <filesystem>

long size = filesystem::file_size("file.txt");
```

```java
// Java
File file = new File("file.txt");
long size = file.length();
```

```python
# Python
import os

size = os.path.getsize("file.txt")
```

---

## Serialization

### C++ Serialization

```cpp
#include <fstream>

struct Person {
    string name;
    int age;
    double salary;
};

// Save to file
void serialize(const Person& p) {
    ofstream file("person.dat", ios::binary);

    // Write name (length first)
    int len = p.name.length();
    file.write((char*)&len, sizeof(len));
    file.write(p.name.c_str(), len);

    // Write age and salary
    file.write((char*)&p.age, sizeof(p.age));
    file.write((char*)&p.salary, sizeof(p.salary));

    file.close();
}

// Load from file
void deserialize(Person& p) {
    ifstream file("person.dat", ios::binary);

    int len;
    file.read((char*)&len, sizeof(len));

    char* buffer = new char[len + 1];
    file.read(buffer, len);
    buffer[len] = '\0';
    p.name = buffer;
    delete[] buffer;

    file.read((char*)&p.age, sizeof(p.age));
    file.read((char*)&p.salary, sizeof(p.salary));

    file.close();
}
```

### Java Serialization

```java
import java.io.*;

public class Person implements Serializable {
    public String name;
    public int age;
    public double salary;
}

// Save
Person p = new Person();
p.name = "Alice";
p.age = 25;

ObjectOutputStream oos = new ObjectOutputStream(
    new FileOutputStream("person.dat")
);
oos.writeObject(p);
oos.close();

// Load
ObjectInputStream ois = new ObjectInputStream(
    new FileInputStream("person.dat")
);
Person p2 = (Person) ois.readObject();
ois.close();
```

---

## Problems

### Problem 1: Count Lines/Words in File ⭐⭐⭐⭐

```cpp
void analyzeFile(const string& filename) {
    ifstream file(filename);

    if (!file.is_open()) {
        cerr << "Cannot open file" << endl;
        return;
    }

    int lines = 0, words = 0, chars = 0;
    string line, word;

    while (getline(file, line)) {
        lines++;
        chars += line.length();

        istringstream iss(line);
        while (iss >> word) {
            words++;
        }
    }

    cout << "Lines: " << lines << endl;
    cout << "Words: " << words << endl;
    cout << "Chars: " << chars << endl;

    file.close();
}
```

---

### Problem 2: Copy File ⭐⭐⭐⭐

```cpp
void copyFile(const string& src, const string& dst) {
    ifstream input(src, ios::binary);
    ofstream output(dst, ios::binary);

    if (!input.is_open() || !output.is_open()) {
        cerr << "Error opening files" << endl;
        return;
    }

    output << input.rdbuf();

    input.close();
    output.close();
}
```

---

### Problem 3: Merge Files ⭐⭐⭐⭐⭐

```cpp
void mergeFiles(const vector<string>& files, const string& output) {
    ofstream outfile(output);

    for (const string& file : files) {
        ifstream infile(file);

        if (!infile.is_open()) {
            cerr << "Cannot open " << file << endl;
            continue;
        }

        string line;
        while (getline(infile, line)) {
            outfile << line << endl;
        }

        infile.close();
    }

    outfile.close();
}
```

---

## Best Practices

1. **Always close files** - Use RAII/context managers
2. **Check for errors** - Test file open/close
3. **Use buffering** - For better performance
4. **Handle exceptions** - Try-catch for I/O
5. **Choose right mode** - Text vs binary
6. **Use appropriate encoding** - UTF-8 for text
7. **Flush when needed** - For critical data
8. **Path handling** - Use filesystem library

---

## 💡 TCS NQT Tips

1. **File operations are slow** - Optimize I/O
2. **Buffer reads/writes** - Use vectors
3. **Close properly** - Resource leaks matter
4. **Binary format** - More efficient than text
5. **CSV/JSON** - Common file formats
6. **Serialization** - Save/load objects
7. **Practice problems:** Copy, merge, analyze files
8. **Common errors:** File not found, permission denied

---

**Master file handling for data-intensive applications!** 📁
