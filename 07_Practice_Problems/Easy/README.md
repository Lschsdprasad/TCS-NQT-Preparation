# 🎯 TCS NQT Practice Problems - Easy Level

## Overview

This section contains **carefully curated easy-level problems** that are frequently asked in TCS NQT. Practice these systematically to build confidence.

---

## 📝 Problem Categories

1. **Basic Math** (10 problems)
2. **Arrays** (10 problems)
3. **Strings** (8 problems)
4. **Patterns** (7 problems)
5. **Number Theory** (5 problems)

**Total: 40 Easy Problems**

---

## Basic Math Problems

### Problem 1: Check Prime Number ⭐⭐⭐⭐⭐

**Problem Statement:** Check if a number is prime.

**Input:** `n = 29`  
**Output:** `Prime`

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

bool isPrime(int n) {
    if (n <= 1) return false;
    if (n == 2) return true;
    if (n % 2 == 0) return false;

    for (int i = 3; i * i <= n; i += 2) {
        if (n % i == 0) return false;
    }
    return true;
}

int main() {
    int n;
    cin >> n;

    if (isPrime(n))
        cout << "Prime" << endl;
    else
        cout << "Not Prime" << endl;

    return 0;
}
```

**Time Complexity:** O(√n)  
**Space Complexity:** O(1)

**Edge Cases:**

- n = 1 → Not Prime
- n = 2 → Prime
- Negative numbers → Not Prime

---

### Problem 2: Factorial of a Number ⭐⭐⭐⭐⭐

**Problem Statement:** Calculate factorial of n.

**Input:** `n = 5`  
**Output:** `120`

**Solution (Python):**

```python
def factorial(n):
    if n < 0:
        return -1  # Invalid
    if n == 0 or n == 1:
        return 1

    result = 1
    for i in range(2, n + 1):
        result *= i

    return result

n = int(input())
print(factorial(n))
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Note:** For large n, use `long long` in C++ or Python (handles big integers automatically).

---

### Problem 3: Fibonacci Series ⭐⭐⭐⭐⭐

**Problem Statement:** Print first n Fibonacci numbers.

**Input:** `n = 10`  
**Output:** `0 1 1 2 3 5 8 13 21 34`

**Solution (Java):**

```java
import java.util.Scanner;

public class Fibonacci {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        int first = 0, second = 1;

        for (int i = 0; i < n; i++) {
            System.out.print(first + " ");
            int next = first + second;
            first = second;
            second = next;
        }
        System.out.println();
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 4: Reverse a Number ⭐⭐⭐⭐⭐

**Problem Statement:** Reverse the digits of a number.

**Input:** `12345`  
**Output:** `54321`

**Solution (C):**

```c
#include <stdio.h>

int reverseNumber(int num) {
    int reversed = 0;

    while (num > 0) {
        int digit = num % 10;
        reversed = reversed * 10 + digit;
        num /= 10;
    }

    return reversed;
}

int main() {
    int num;
    scanf("%d", &num);

    printf("%d\n", reverseNumber(num));

    return 0;
}
```

**Time Complexity:** O(d) where d = number of digits  
**Space Complexity:** O(1)

---

### Problem 5: Check Palindrome Number ⭐⭐⭐⭐

**Problem Statement:** Check if a number is palindrome.

**Input:** `12321`  
**Output:** `Yes`

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

bool isPalindrome(int num) {
    int original = num;
    int reversed = 0;

    while (num > 0) {
        reversed = reversed * 10 + (num % 10);
        num /= 10;
    }

    return original == reversed;
}

int main() {
    int num;
    cin >> num;

    cout << (isPalindrome(num) ? "Yes" : "No") << endl;

    return 0;
}
```

**Time Complexity:** O(d)  
**Space Complexity:** O(1)

---

### Problem 6: Sum of Digits ⭐⭐⭐⭐

**Problem Statement:** Find sum of digits of a number.

**Input:** `12345`  
**Output:** `15` (1+2+3+4+5)

**Solution (Python):**

```python
def sumOfDigits(n):
    total = 0
    while n > 0:
        total += n % 10
        n //= 10
    return total

n = int(input())
print(sumOfDigits(n))
```

**Time Complexity:** O(d)  
**Space Complexity:** O(1)

---

### Problem 7: GCD (Greatest Common Divisor) ⭐⭐⭐⭐

**Problem Statement:** Find GCD of two numbers.

**Input:** `a = 48, b = 18`  
**Output:** `6`

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

// Euclidean Algorithm
int gcd(int a, int b) {
    if (b == 0)
        return a;
    return gcd(b, a % b);
}

// Iterative version
int gcdIterative(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

int main() {
    int a, b;
    cin >> a >> b;

    cout << "GCD: " << gcd(a, b) << endl;

    return 0;
}
```

**Time Complexity:** O(log(min(a, b)))  
**Space Complexity:** O(1) iterative, O(log n) recursive

---

### Problem 8: LCM (Least Common Multiple) ⭐⭐⭐

**Problem Statement:** Find LCM of two numbers.

**Input:** `a = 4, b = 6`  
**Output:** `12`

**Formula:** `LCM(a, b) = (a * b) / GCD(a, b)`

**Solution (Java):**

```java
public class LCM {
    static int gcd(int a, int b) {
        if (b == 0) return a;
        return gcd(b, a % b);
    }

    static int lcm(int a, int b) {
        return (a * b) / gcd(a, b);
    }

    public static void main(String[] args) {
        int a = 4, b = 6;
        System.out.println("LCM: " + lcm(a, b));
    }
}
```

**Time Complexity:** O(log(min(a, b)))

---

### Problem 9: Armstrong Number ⭐⭐⭐⭐

**Problem Statement:** Check if number is Armstrong (sum of cubes of digits equals number).

**Input:** `153`  
**Output:** `Yes` (1³ + 5³ + 3³ = 1 + 125 + 27 = 153)

**Solution (C++):**

```cpp
#include <iostream>
#include <cmath>
using namespace std;

bool isArmstrong(int num) {
    int original = num;
    int sum = 0;

    // Count digits
    int digits = 0;
    int temp = num;
    while (temp > 0) {
        digits++;
        temp /= 10;
    }

    // Calculate sum of powers
    temp = num;
    while (temp > 0) {
        int digit = temp % 10;
        sum += pow(digit, digits);
        temp /= 10;
    }

    return sum == original;
}

int main() {
    int num;
    cin >> num;

    cout << (isArmstrong(num) ? "Yes" : "No") << endl;

    return 0;
}
```

**Time Complexity:** O(d)

---

### Problem 10: Perfect Number ⭐⭐⭐

**Problem Statement:** Check if sum of divisors (excluding number itself) equals the number.

**Input:** `28`  
**Output:** `Yes` (1 + 2 + 4 + 7 + 14 = 28)

**Solution (Python):**

```python
def isPerfect(n):
    if n <= 1:
        return False

    divisor_sum = 1  # 1 is always a divisor

    i = 2
    while i * i <= n:
        if n % i == 0:
            divisor_sum += i
            if i != n // i:
                divisor_sum += n // i
        i += 1

    return divisor_sum == n

n = int(input())
print("Yes" if isPerfect(n) else "No")
```

**Time Complexity:** O(√n)

---

## Array Problems

### Problem 11: Find Maximum and Minimum ⭐⭐⭐⭐⭐

**Problem Statement:** Find maximum and minimum in array.

**Input:** `[3, 5, 1, 9, 2]`  
**Output:** `Max: 9, Min: 1`

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

void findMinMax(int arr[], int n) {
    if (n == 0) return;

    int minVal = arr[0];
    int maxVal = arr[0];

    for (int i = 1; i < n; i++) {
        if (arr[i] < minVal) minVal = arr[i];
        if (arr[i] > maxVal) maxVal = arr[i];
    }

    cout << "Max: " << maxVal << ", Min: " << minVal << endl;
}

int main() {
    int n;
    cin >> n;
    int arr[n];

    for (int i = 0; i < n; i++)
        cin >> arr[i];

    findMinMax(arr, n);

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 12: Reverse an Array ⭐⭐⭐⭐⭐

**Problem Statement:** Reverse array in-place.

**Input:** `[1, 2, 3, 4, 5]`  
**Output:** `[5, 4, 3, 2, 1]`

**Solution (Java):**

```java
public class ReverseArray {
    static void reverse(int[] arr) {
        int left = 0, right = arr.length - 1;

        while (left < right) {
            // Swap
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;

            left++;
            right--;
        }
    }

    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5};

        reverse(arr);

        for (int num : arr)
            System.out.print(num + " ");
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 13: Second Largest Element ⭐⭐⭐⭐⭐

**Problem Statement:** Find second largest element.

**Input:** `[12, 35, 1, 10, 34, 1]`  
**Output:** `34`

**Solution (C++):**

```cpp
#include <iostream>
#include <climits>
using namespace std;

int findSecondLargest(int arr[], int n) {
    if (n < 2) return -1;

    int first = INT_MIN, second = INT_MIN;

    for (int i = 0; i < n; i++) {
        if (arr[i] > first) {
            second = first;
            first = arr[i];
        } else if (arr[i] > second && arr[i] != first) {
            second = arr[i];
        }
    }

    return (second == INT_MIN) ? -1 : second;
}

int main() {
    int arr[] = {12, 35, 1, 10, 34, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    int result = findSecondLargest(arr, n);

    if (result != -1)
        cout << "Second Largest: " << result << endl;
    else
        cout << "No second largest element" << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 14: Move Zeros to End ⭐⭐⭐⭐

**Problem Statement:** Move all zeros to end while maintaining order.

**Input:** `[1, 0, 2, 0, 3, 0, 4]`  
**Output:** `[1, 2, 3, 4, 0, 0, 0]`

**Solution (Python):**

```python
def moveZerosToEnd(arr):
    n = len(arr)
    j = 0  # Position for non-zero elements

    # Move all non-zero elements to front
    for i in range(n):
        if arr[i] != 0:
            arr[j] = arr[i]
            j += 1

    # Fill remaining with zeros
    while j < n:
        arr[j] = 0
        j += 1

arr = [1, 0, 2, 0, 3, 0, 4]
moveZerosToEnd(arr)
print(arr)
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 15: Sum of Array Elements ⭐⭐⭐⭐⭐

**Problem Statement:** Find sum of all array elements.

**Input:** `[1, 2, 3, 4, 5]`  
**Output:** `15`

**Solution (C):**

```c
#include <stdio.h>

int arraySum(int arr[], int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += arr[i];
    }
    return sum;
}

int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);

    printf("Sum: %d\n", arraySum(arr, n));

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## String Problems

### Problem 16: Reverse a String ⭐⭐⭐⭐⭐

**Problem Statement:** Reverse a string.

**Input:** `"hello"`  
**Output:** `"olleh"`

**Solution (C++):**

```cpp
#include <iostream>
#include <string>
#include <algorithm>
using namespace std;

string reverseString(string str) {
    reverse(str.begin(), str.end());
    return str;
}

// Without STL
string reverseStringManual(string str) {
    int left = 0, right = str.length() - 1;

    while (left < right) {
        swap(str[left], str[right]);
        left++;
        right--;
    }

    return str;
}

int main() {
    string str;
    cin >> str;

    cout << reverseString(str) << endl;

    return 0;
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 17: Palindrome String ⭐⭐⭐⭐⭐

**Problem Statement:** Check if string is palindrome.

**Input:** `"racecar"`  
**Output:** `Yes`

**Solution (Java):**

```java
public class PalindromeString {
    static boolean isPalindrome(String str) {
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

    public static void main(String[] args) {
        String str = "racecar";

        System.out.println(isPalindrome(str) ? "Yes" : "No");
    }
}
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

### Problem 18: Count Vowels⭐⭐⭐⭐

**Problem Statement:** Count vowels in a string.

**Input:** `"hello world"`  
**Output:** `3` (e, o, o)

**Solution (Python):**

```python
def countVowels(s):
    vowels = "aeiouAEIOU"
    count = 0

    for char in s:
        if char in vowels:
            count += 1

    return count

s = input()
print(countVowels(s))
```

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

---

## Pattern Printing

### Problem 19: Right Triangle Star Pattern ⭐⭐⭐⭐⭐

**Problem Statement:**

```
*
**
***
****
*****
```

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

void printPattern(int n) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            cout << "*";
        }
        cout << endl;
    }
}

int main() {
    int n;
    cin >> n;
    printPattern(n);
    return 0;
}
```

**Time Complexity:** O(n²)

---

### Problem 20: Pyramid Pattern ⭐⭐⭐⭐

**Problem Statement:**

```
    *
   ***
  *****
 *******
*********
```

**Solution (C++):**

```cpp
#include <iostream>
using namespace std;

void printPyramid(int n) {
    for (int i = 1; i <= n; i++) {
        // Print spaces
        for (int j = 1; j <= n - i; j++) {
            cout << " ";
        }

        // Print stars
        for (int j = 1; j <= 2 * i - 1; j++) {
            cout << "*";
        }

        cout << endl;
    }
}

int main() {
    int n;
    cin >> n;
    printPyramid(n);
    return 0;
}
```

**Time Complexity:** O(n²)

---

## 🎯 Practice Strategy

### Week 1:

- [ ] Solve all Basic Math problems (1-10)
- [ ] Practice until you can write code without reference

### Week 2:

- [ ] Solve all Array problems (11-15)
- [ ] Focus on two-pointer technique

### Week 3:

- [ ] Solve all String problems (16-18)
- [ ] Master string manipulation

### Week 4:

- [ ] Solve all Pattern problems (19-20)
- [ ] Practice nested loops logic

---

## 💡 Tips for TCS NQT

1. **Time Management:** 10-15 minutes per problem
2. **Test Code:** Always test with sample inputs
3. **Handle Edge Cases:** Empty arrays, n=0, negative numbers
4. **Code Quality:** Proper variable names, comments
5. **Complexity:** Prefer O(n) over O(n²) when possible

---

**Practice consistently to build speed and accuracy!** 🚀
