# 🔄 Multithreading - Complete Guide

## Overview

**Multithreading** allows running multiple tasks concurrently within one process.

**Key Idea:** Multiple threads of execution for parallel/concurrent work.

---

## Processes vs Threads

| Feature        | Process    | Thread               |
| -------------- | ---------- | -------------------- |
| Memory         | Own memory | Shared memory        |
| Creation       | Heavy      | Lightweight          |
| Context switch | Slow       | Fast                 |
| Communication  | IPC needed | Direct shared memory |
| Safety         | Isolated   | Need synchronization |

---

## C++ Multithreading

### 1. Creating Threads

```cpp
#include <thread>
#include <iostream>
using namespace std;

void task() {
    cout << "Running in thread" << endl;
}

int main() {
    // Create and start thread
    thread t(task);

    // Wait for thread to finish
    t.join();

    cout << "Main finished" << endl;

    return 0;
}
```

### 2. Thread with Arguments

```cpp
void greet(string name, int times) {
    for (int i = 0; i < times; i++) {
        cout << "Hello, " << name << endl;
    }
}

int main() {
    thread t(greet, "Alice", 3);
    t.join();

    return 0;
}
```

### 3. Lambda Functions

```cpp
int main() {
    int count = 5;

    thread t([count]() {
        cout << "Count: " << count << endl;
    });

    t.join();

    return 0;
}
```

---

## Synchronization Primitives

### Mutex (Mutual Exclusion)

```cpp
#include <mutex>

mutex mtx;
int shared_var = 0;

void increment() {
    mtx.lock();
    shared_var++;
    mtx.unlock();
}

// Or use RAII:
void incrementSafe() {
    lock_guard<mutex> guard(mtx);
    shared_var++;
}
```

### Lock Guard

```cpp
#include <mutex>
#include <thread>

mutex mtx;
int counter = 0;

void safeIncrement() {
    lock_guard<mutex> lock(mtx);
    counter++;  // Automatic unlock when lock goes out of scope
}

int main() {
    thread t1(safeIncrement);
    thread t2(safeIncrement);

    t1.join();
    t2.join();

    cout << "Counter: " << counter << endl;  // Always 2

    return 0;
}
```

### Unique Lock

```cpp
unique_lock<mutex> lock(mtx);
lock.lock();
// ... do work
lock.unlock();

// Or use it for conditional variables
lock.unlock();              // Manual control
lock.lock();
```

---

## Race Conditions

### Example: Race Condition

```cpp
// PROBLEM!
int count = 0;

void increment() {
    for (int i = 0; i < 1000000; i++) {
        count++;  // Not atomic!
    }
}

int main() {
    thread t1(increment);
    thread t2(increment);

    t1.join();
    t2.join();

    cout << count << endl;  // May not be 2000000!

    return 0;
}
```

### Solution: Mutex Protection

```cpp
mutex mtx;
int count = 0;

void increment() {
    for (int i = 0; i < 1000000; i++) {
        lock_guard<mutex> lock(mtx);
        count++;  // Protected
    }
}

int main() {
    thread t1(increment);
    thread t2(increment);

    t1.join();
    t2.join();

    cout << count << endl;  // Always 2000000

    return 0;
}
```

---

## Atomic Operations

```cpp
#include <atomic>

atomic<int> count(0);

void increment() {
    for (int i = 0; i < 1000000; i++) {
        count++;  // Thread-safe, no mutex needed
    }
}

int main() {
    thread t1(increment);
    thread t2(increment);

    t1.join();
    t2.join();

    cout << count << endl;  // Always 2000000

    return 0;
}
```

---

## Condition Variables

```cpp
#include <condition_variable>

mutex mtx;
condition_variable cv;
bool ready = false;

void producer() {
    // Produce data
    {
        lock_guard<mutex> lock(mtx);
        ready = true;
    }
    cv.notify_one();  // Wake up waiting thread
}

void consumer() {
    unique_lock<mutex> lock(mtx);
    cv.wait(lock, []() { return ready; });  // Wait for signal

    cout << "Data ready" << endl;
}

int main() {
    thread p(producer);
    thread c(consumer);

    p.join();
    c.join();

    return 0;
}
```

---

## Java Multithreading

### 1. Creating Threads

```java
// Method 1: Extend Thread
class MyThread extends Thread {
    public void run() {
        System.out.println("Thread running");
    }
}

MyThread t = new MyThread();
t.start();

// Method 2: Implement Runnable (preferred)
class MyRunnable implements Runnable {
    public void run() {
        System.out.println("Thread running");
    }
}

Thread t = new Thread(new MyRunnable());
t.start();

// Or lambda (Java 8+)
Thread t = new Thread(() -> {
    System.out.println("Thread running");
});
t.start();
```

### 2. Synchronization

```java
class Counter {
    private int count = 0;

    // Synchronized method
    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}

// Or synchronized block
synchronized(object) {
    // Critical section
    count++;
}
```

### 3. volatile Keyword

```java
class Data {
    private volatile boolean flag = false;  // Always read from main memory

    void setFlag() {
        flag = true;
    }

    boolean isSet() {
        return flag;
    }
}
```

---

## Python Multithreading

```python
import threading

def task(name, times):
    for i in range(times):
        print(f"{name}: {i}")

# Create threads
t1 = threading.Thread(target=task, args=("Thread-1", 3))
t2 = threading.Thread(target=task, args=("Thread-2", 3))

# Start threads
t1.start()
t2.start()

# Wait for completion
t1.join()
t2.join()

print("Done")
```

### Lock in Python

```python
import threading

lock = threading.Lock()
counter = 0

def increment():
    global counter
    for _ in range(100000):
        with lock:  # Acquire lock
            counter += 1
        # Lock released automatically

t1 = threading.Thread(target=increment)
t2 = threading.Thread(target=increment)

t1.start()
t2.start()

t1.join()
t2.join()

print(counter)  # 200000
```

---

## Deadlock

### Deadlock Example

```cpp
// DEADLOCK!
mutex m1, m2;

void task1() {
    lock_guard<mutex> lock1(m1);
    sleep(1);           // Allow task2 to lock m2
    lock_guard<mutex> lock2(m2);  // Wait for m2
}

void task2() {
    lock_guard<mutex> lock2(m2);
    sleep(1);           // Allow task1 to lock m1
    lock_guard<mutex> lock1(m1);  // Wait for m1
}
```

### Prevention Strategies

1. **Lock ordering** - Always lock in same order
2. **Timeouts** - Set time limits
3. **Reduce lock scope**
4. **Detection and recovery**

---

## Thread Pool

```cpp
#include <queue>
#include <thread>
#include <condition_variable>

class ThreadPool {
    vector<thread> workers;
    queue<function<void()>> tasks;
    mutex mtx;
    condition_variable cv;
    bool stop = false;

public:
    ThreadPool(int numThreads) {
        for (int i = 0; i < numThreads; i++) {
            workers.emplace_back([this]() {
                while (true) {
                    unique_lock<mutex> lock(mtx);
                    cv.wait(lock, [this]() { return !tasks.empty() || stop; });

                    if (stop && tasks.empty()) return;

                    auto task = tasks.front();
                    tasks.pop();

                    lock.unlock();
                    task();
                }
            });
        }
    }

    void enqueue(function<void()> task) {
        {
            unique_lock<mutex> lock(mtx);
            if (stop) throw runtime_error("ThreadPool stopped");
            tasks.push(task);
        }
        cv.notify_one();
    }

    ~ThreadPool() {
        {
            unique_lock<mutex> lock(mtx);
            stop = true;
        }
        cv.notify_all();
        for (auto& t : workers) t.join();
    }
};
```

---

## Problems

### Problem 1: Producer-Consumer ⭐⭐⭐⭐⭐

```cpp
#include <queue>
#include <condition_variable>
#include <thread>

queue<int> buffer;
mutex mtx;
condition_variable notEmpty, notFull;
const int MAX_SIZE = 10;

void producer() {
    for (int i = 0; i < 20; i++) {
        unique_lock<mutex> lock(mtx);
        notFull.wait(lock, []() { return buffer.size() < MAX_SIZE; });

        buffer.push(i);
        cout << "Produced: " << i << endl;

        notEmpty.notify_one();
    }
}

void consumer() {
    for (int i = 0; i < 20; i++) {
        unique_lock<mutex> lock(mtx);
        notEmpty.wait(lock, []() { return !buffer.empty(); });

        int val = buffer.front();
        buffer.pop();
        cout << "Consumed: " << val << endl;

        notFull.notify_one();
    }
}

int main() {
    thread p(producer);
    thread c(consumer);

    p.join();
    c.join();

    return 0;
}
```

---

## 💡 TCS NQT Tips

1. **Avoid shared state** - Communicate between threads instead
2. **Always protect** shared resources with mutex/atomic
3. **Use lock_guard** - RAII prevents accidental unlocking
4. **Know deadlock causes** - Circular wait, hold and wait
5. **Thread safety** - Test with stress tests
6. **Race condition** - Use synchronization primitives
7. **Practice problems:** Producer-consumer, reader-writer lock
8. **Common patterns:** Thread pool, work queue, monitor pattern

---

## Common Issues

| Issue          | Cause              | Solution                  |
| -------------- | ------------------ | ------------------------- |
| Race condition | No synchronization | Use mutex, atomic         |
| Deadlock       | Circular lock wait | Order locks, use timeouts |
| Starvation     | Unfair access      | Fair lock design          |
| Busy waiting   | Thread polling     | Use condition variables   |

---

**Master multithreading for concurrent programming!** 🔄
