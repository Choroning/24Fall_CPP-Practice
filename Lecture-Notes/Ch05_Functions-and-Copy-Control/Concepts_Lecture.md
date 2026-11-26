# Chapter 5 — Functions and Copy Control

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-11-27
>
> 명품 C++ Programming, 황기태, Ch 5

> **Learning Objectives:**
> 1. Explain the differences among call by value, call by address, and call by reference
> 2. Explain the copying that happens when an object is passed to a function, assigned, or returned
> 3. Declare reference variables and use reference parameters and reference returns
> 4. Distinguish shallow copy from deep copy and write a deep copy constructor
> 5. Explain when the copy constructor is called implicitly
> 6. Distinguish the cases that call the copy assignment operator from those that call the copy constructor, and write a resource-owning class following the rule of three

---

## Table of Contents

- [1. Call by Value, Reference, and Pointer](#1-call-by-value-reference-and-pointer)
  - [1.1 Call by Value](#11-call-by-value)
  - [1.2 Call by Address (Pointer)](#12-call-by-address-pointer)
  - [1.3 Call by Reference](#13-call-by-reference)
  - [1.4 From C to C++: Pointers vs References](#14-from-c-to-c-pointers-vs-references)
  - [1.5 Motivation and Guidelines for References](#15-motivation-and-guidelines-for-references)
  - [1.6 Full Swap Example: All Three Methods](#16-full-swap-example-all-three-methods)
  - [1.7 Comparison Table](#17-comparison-table)
- [2. Passing, Assigning, and Returning Objects](#2-passing-assigning-and-returning-objects)
  - [2.1 Passing an Object by Value](#21-passing-an-object-by-value)
  - [2.2 Passing an Object by Address and by Reference](#22-passing-an-object-by-address-and-by-reference)
  - [2.3 Object Assignment](#23-object-assignment)
  - [2.4 Returning an Object](#24-returning-an-object)
- [3. Reference Variables](#3-reference-variables)
  - [3.1 Declaration](#31-declaration)
  - [3.2 Reference as Parameter](#32-reference-as-parameter)
  - [3.3 Reference Return](#33-reference-return)
  - [3.4 Full Reference Return Example](#34-full-reference-return-example)
  - [3.5 Const References and Temporary Objects](#35-const-references-and-temporary-objects)
  - [3.6 Choosing How to Pass Parameters](#36-choosing-how-to-pass-parameters)
- [4. Copy Constructor](#4-copy-constructor)
  - [4.1 Concept](#41-concept)
  - [4.2 Default Copy Constructor](#42-default-copy-constructor)
  - [4.3 Shallow Copy Problem](#43-shallow-copy-problem)
  - [4.4 Shallow vs Deep Copy: Memory Visualization](#44-shallow-vs-deep-copy-memory-visualization)
  - [4.5 Deep Copy](#45-deep-copy)
  - [4.6 Full Deep Copy Example: Person Class](#46-full-deep-copy-example-person-class)
  - [4.7 When the Copy Constructor Is Called Implicitly](#47-when-the-copy-constructor-is-called-implicitly)
  - [4.8 Copy Assignment Operator](#48-copy-assignment-operator)
  - [4.9 Rule of Three](#49-rule-of-three)
- [5. Common Mistakes](#5-common-mistakes)
  - [5.1 Returning Reference to Local Variable](#51-returning-reference-to-local-variable)
  - [5.2 Forgetting Deep Copy with Pointer Members](#52-forgetting-deep-copy-with-pointer-members)
  - [5.3 Copy Constructor Parameter Must Be a Reference](#53-copy-constructor-parameter-must-be-a-reference)
  - [5.4 Reference Declaration vs Address-of Operator](#54-reference-declaration-vs-address-of-operator)
  - [5.5 Assignment Operator Without a Self-Assignment Check](#55-assignment-operator-without-a-self-assignment-check)
  - [5.6 Writing Only the Copy Constructor and Forgetting the Assignment Operator](#56-writing-only-the-copy-constructor-and-forgetting-the-assignment-operator)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Call by Value, Reference, and Pointer

### 1.1 Call by Value

The function receives a **copy** of the argument. When the function is called, the parameter is created on the stack and the value passed by the caller is copied into it. Modifying the parameter inside the function does **not** affect the original variable. This mechanism is the same as in C.

```cpp wide-ok
#include <iostream>
using namespace std;

void addOne(int x) {
    x = x + 1;   // modifies local copy only
    cout << "Inside: x = " << x << endl;
}

int main() {
    int a = 10;
    addOne(a);
    cout << "Outside: a = " << a << endl;   // a is still 10
    return 0;
}
```

```text wide-ok
Output:
Inside: x = 11
Outside: a = 10
```

```mermaid
flowchart TD
    M["main<br>a = 10<br>(original unchanged)"] -->|"copy"| F["addOne<br>x = 10 → 11<br>(local copy modified)"]
```

*Figure 1. Call by value modifying only the copy*

### 1.2 Call by Address (Pointer)

The function receives a **pointer** to the original variable. The parameter has a pointer type, the caller must pass an address explicitly with `&` (for an array, the array name is already the address), and the function can modify the original by dereferencing with `*`. This mechanism is the same as in C.

```cpp
#include <iostream>
using namespace std;

void addOne(int *p) {
    *p = *p + 1;   // modifies original via pointer
}

int main() {
    int a = 10;
    addOne(&a);     // pass address of a
    cout << "a = " << a << endl;   // a is now 11
    return 0;
}
```

```mermaid
flowchart TD
    M["main<br>a = 10 → 11<br>(original modified)"] -->|"#amp;a (address)"| F["addOne<br>p = #amp;a<br>*p = 10 → 11"]
```

*Figure 2. Call by address modifying the original through a pointer*

### 1.3 Call by Reference

**C++ only.** The function receives a **reference** `&` to the original variable. The reference is an alias that refers to the exact same memory location. No `*` or `&` is needed at the call site, making the syntax cleaner than pointers.

```cpp
#include <iostream>
using namespace std;

void addOne(int &x) {   // x is a reference to the original
    x = x + 1;          // modifies original directly
}

int main() {
    int a = 10;
    addOne(a);           // no & needed at call site
    cout << "a = " << a << endl;   // a is now 11
    return 0;
}
```

```mermaid
flowchart TD
    M["main<br>a = 10 → 11<br>(original modified)"] -->|"reference (alias)"| F["addOne<br>x ≡ a (x is a, same memory)<br>x = 10 → 11"]
```

*Figure 3. Call by reference modifying the original through an alias*

**Swap written with a reference and with a pointer:**

```cpp
// Reference version (C++ style): cleaner
void swapRef(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}

// Pointer version (C style): works but verbose
void swapPtr(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int x = 10, y = 20;
    swapRef(x, y);     // clean call
    swapPtr(&x, &y);   // must pass addresses
    return 0;
}
```

### 1.4 From C to C++: Pointers vs References

In C, to modify the caller's variable, you **had to** use pointers. There was no alternative. C++ introduces **references** as a cleaner way to achieve the same goal.

**The same swap function in C (pointers) and C++ (references), side by side:**

```cpp
/* ===== C version (pointers) ===== */       /* ===== C++ version (references) ===== */

#include <stdio.h>                            #include <iostream>
                                              using namespace std;

void swap(int *a, int *b) {                   void swap(int &a, int &b) {
    int temp = *a;    // dereference           int temp = a;     // direct access
    *a = *b;          // dereference           a = b;            // direct access
    *b = temp;        // dereference           b = temp;         // direct access
}                                             }

int main() {                                  int main() {
    int x = 10, y = 20;                          int x = 10, y = 20;
    swap(&x, &y);    // pass addresses            swap(x, y);      // just pass variables
    printf("%d %d\n", x, y);                      cout << x << " " << y << endl;
    return 0;                                     return 0;
}                                             }
```

**Key differences:**

| Aspect | C (Pointer) | C++ (Reference) |
|:-------|:-----------|:----------------|
| Parameter declaration | `int *a` | `int &a` |
| Call syntax | `swap(&x, &y)` | `swap(x, y)` |
| Access inside function | `*a`, `*b` (must dereference) | `a`, `b` (direct, like normal variables) |
| Risk of NULL | Yes (`swap(NULL, &y)` compiles) | No (reference must bind to valid object) |
| Readability | `*` symbols cluttered everywhere | Clean, looks like call-by-value |

*Table 1. The C pointer version and the C++ reference version of the same swap function*

> **Key Point:** If you are coming from C, think of references as automatically dereferenced pointers that can never be NULL. They are the C++ way of expressing the intent to modify the original.

### 1.5 Motivation and Guidelines for References

**Reasons C++ added references alongside pointers**

References are **safer** and **simpler** than pointers.

| Property | Pointer | Reference |
|:---------|:--------|:----------|
| NULL/nullptr allowed | Yes, must check before use | **No**, must be initialized with a valid object (it can still dangle if the object is destroyed) |
| Reassignment to point elsewhere | Yes, accidental rebinding possible | **No**, binding is permanent |
| `*` required to access value | Yes, easy to forget, causing bugs | **No**, used like a normal variable |
| Arithmetic allowed | Yes (`p++`, `p+3`), powerful but error-prone | **No**, prevents accidental memory wandering |
| Uninitialized state allowed | Yes (`int *p;` is a wild pointer) | **No**, must be initialized at declaration |

*Table 2. Properties of pointers and references*

**Recommended choice by situation:**

| Use case | Recommendation |
|:---------|:---------------|
| Modify caller's variable | **Reference** (cleaner, safer) |
| Pass large objects (read-only) | **const reference** (`const MyClass &obj`) |
| Optional parameter (might be absent) | **Pointer** (can pass `nullptr` to mean none) |
| Need to reassign to different object | **Pointer** (references cannot rebind) |
| Array traversal or pointer arithmetic | **Pointer** (references have no arithmetic) |
| Ownership transfer / dynamic memory | **Pointer** (or smart pointer in modern C++) |
| Default choice for most cases | **Reference** |

*Table 3. Choosing between pointers and references by situation*

### 1.6 Full Swap Example: All Three Methods

The following is a complete, runnable program comparing all three parameter-passing methods.

```cpp wide-ok
#include <iostream>
using namespace std;

// Method 1: Call by Value, does NOT swap the originals
void swapByValue(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
    cout << "  Inside swapByValue: a=" << a << ", b=" << b << endl;
}

// Method 2: Call by Pointer, swaps via dereferencing
void swapByPointer(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
    cout << "  Inside swapByPointer: *a=" << *a << ", *b=" << *b << endl;
}

// Method 3: Call by Reference, swaps directly
void swapByReference(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
    cout << "  Inside swapByReference: a=" << a << ", b=" << b << endl;
}

int main() {
    int x, y;

    // Test 1: Call by Value
    x = 10; y = 20;
    cout << "Before swapByValue:     x=" << x << ", y=" << y << endl;
    swapByValue(x, y);
    cout << "After swapByValue:      x=" << x << ", y=" << y << endl;
    cout << endl;

    // Test 2: Call by Pointer
    x = 10; y = 20;
    cout << "Before swapByPointer:   x=" << x << ", y=" << y << endl;
    swapByPointer(&x, &y);
    cout << "After swapByPointer:    x=" << x << ", y=" << y << endl;
    cout << endl;

    // Test 3: Call by Reference
    x = 10; y = 20;
    cout << "Before swapByReference: x=" << x << ", y=" << y << endl;
    swapByReference(x, y);
    cout << "After swapByReference:  x=" << x << ", y=" << y << endl;

    return 0;
}
```

```text wide-ok
Output:
Before swapByValue:     x=10, y=20
  Inside swapByValue: a=20, b=10
After swapByValue:      x=10, y=20        ← NOT swapped! (copy was modified)

Before swapByPointer:   x=10, y=20
  Inside swapByPointer: *a=20, *b=10
After swapByPointer:    x=20, y=10        ← Swapped via pointer

Before swapByReference: x=10, y=20
  Inside swapByReference: a=20, b=10
After swapByReference:  x=20, y=10        ← Swapped via reference (cleanest)
```

### 1.7 Comparison Table

| Feature | Call by Value | Call by Address (Pointer) | Call by Reference |
|:--------|:-------------|:--------------------------|:------------------|
| **Parameter declaration** | `void f(int x)` | `void f(int *p)` | `void f(int &x)` |
| **Call syntax** | `f(a)` | `f(&a)` | `f(a)` |
| **Original modifiable** | No | Yes (via `*p`) | Yes (directly) |
| **NULL allowed** | N/A | Yes (`nullptr`) | No (must refer to valid object) |
| **Access syntax** | `x` | `*p` | `x` |
| **Language** | C and C++ | C and C++ | **C++ only** |
| **Best use case** | Read-only, small types | Optional parameter (nullable), arrays | Modify original, large objects |

*Table 4. Comparison of the three argument-passing methods*

---

<br>

## 2. Passing, Assigning, and Returning Objects

### 2.1 Passing an Object by Value

When the parameter is an object passed by value, the caller writes only the object name. When the function is called, space for the parameter object is allocated on the stack and the contents of the argument object are copied into it as they are.

The ordinary constructors of the parameter object (`Circle()`, `Circle(int)`) are not executed at this point, because the state of the argument object at the moment of the call must be passed to the parameter object unchanged. When the function ends, however, the parameter object is destroyed and its destructor is executed. The constructor and destructor of the parameter object thus run asymmetrically.

```cpp wide-ok
#include <iostream>
using namespace std;

class Circle {
    int radius;
public:
    Circle();
    Circle(int r);
    ~Circle();
    double getArea() { return 3.14 * radius * radius; }
    int getRadius() { return radius; }
    void setRadius(int radius) { this->radius = radius; }
};

Circle::Circle() {
    radius = 1;
    cout << "생성자 실행 radius = " << radius << endl;
}

Circle::Circle(int radius) {
    this->radius = radius;
    cout << "생성자 실행 radius = " << radius << endl;
}

Circle::~Circle() {
    cout << "소멸자 실행 radius = " << radius << endl;
}

void increase(Circle c) {      // call by value: c is a copy of waffle
    int r = c.getRadius();
    c.setRadius(r + 1);        // only the copy becomes 31
}

int main() {
    Circle waffle(30);
    increase(waffle);
    cout << waffle.getRadius() << endl;
}
```

```text wide-ok
Output:
생성자 실행 radius = 30
소멸자 실행 radius = 31
30
소멸자 실행 radius = 30
```

The first line ("생성자 실행" means "constructor executed") is the construction of `waffle`, the second ("소멸자 실행" means "destructor executed") is the destruction of the parameter `c` when `increase()` ends, and the last is the destruction of `waffle` when `main()` ends. Only the copy `c` had its radius changed to 31, so the radius of `waffle` stays 30.

```text
 main() stack                increase() stack
┌──────────────┐            ┌──────────────────┐
│ waffle       │    copy    │ c                │
│ radius = 30  ├───────────►│ radius = 30 → 31 │
└──────────────┘            └──────────────────┘
 waffle: constructor Circle(30) runs, destructor runs at the end of main()
 c: no ordinary constructor runs, destructor runs at the end of increase()
```

*Figure 4. Construction and destruction of the parameter object when an object is passed by value*

> **Note:** The parameter object is actually created by the **copy constructor** (Section 4.1). This `Circle` has no copy constructor, so the default copy constructor generated by the compiler copies the members without printing anything. That is why no constructor message appears in the output.

### 2.2 Passing an Object by Address and by Reference

With call by address, only the address of the object is passed, and the parameter is declared as a pointer to the object. No parameter object is created, so neither the constructor nor the destructor runs, and changes made through the pointer inside the function are reflected in the original object. With call by reference, the parameter is only an alias of the original object and no new object is created either, so it has the same properties.

```cpp wide-ok
#include <iostream>
using namespace std;

class Circle {
    int radius;
public:
    Circle(int r) { radius = r; cout << "생성자 실행 radius = " << radius << endl; }
    ~Circle() { cout << "소멸자 실행 radius = " << radius << endl; }
    int getRadius() { return radius; }
    void setRadius(int radius) { this->radius = radius; }
};

void increaseByPointer(Circle *p) {   // call by address
    p->setRadius(p->getRadius() + 1);
}

void increaseCircle(Circle &c) {      // call by reference
    c.setRadius(c.getRadius() + 1);
}

int main() {
    Circle waffle(30);
    increaseByPointer(&waffle);
    increaseCircle(waffle);
    cout << waffle.getRadius() << endl;
}
```

```text wide-ok
Output:
생성자 실행 radius = 30
32
소멸자 실행 radius = 32
```

Both functions modify `waffle` itself, so the radius goes from 30 to 32, and the constructor and destructor messages appear only once each, for `waffle`.

| Passing method | Parameter | New object created | Constructor runs | Destructor runs | Original modified |
|:----|:----|:----|:----|:----|:----|
| Call by value | `Circle c` | Yes (a copy of the argument) | Ordinary constructor does not run (copy constructor runs) | Runs when the function ends | No |
| Call by address | `Circle *p` | No | Does not run | Does not run | Yes (access with `p->`) |
| Call by reference | `Circle &c` | No | Does not run | Does not run | Yes (access with `c.`) |

*Table 5. Construction and destruction of the parameter object by passing method*

### 2.3 Object Assignment

Objects of the same class type can be assigned to each other with `=`; this is called **object assignment**. Assignment copies all data members of the right-hand object into the left-hand object. The textbook describes this as a bitwise copy; precisely, the default assignment operator generated by the compiler copies member by member, and when all members are of primitive types the result is the same as a bitwise copy.

The two objects only have the same contents at that moment and keep their own independent storage. Changing one after the assignment therefore does not change the other.

```cpp
Circle c1(5);
Circle c2(30);
c1 = c2;            // the members of c2 are copied into c1. The radius of c1 becomes 30
c2.setRadius(10);   // only c2 changes; c1 stays 30
cout << c1.getArea() << " " << c2.getArea() << endl;   // 2826 314
```

> **Caution:** When an object with a pointer member is assigned, the default assignment operator also copies only the pointer value, so the shallow copy problem of Section 4.3 occurs in the same way. In addition, the memory the left-hand object pointed to before is never freed and leaks. A class that needs deep copy therefore defines its own assignment operator along with the copy constructor (the Rule of Three in Section 4.5).

### 2.4 Returning an Object

A function can return an object by value. A copy of the object in the return statement is passed to the caller, and in `c = getCircle();` that copy is assigned to `c`.

```cpp
#include <iostream>
using namespace std;

class Circle {
    int radius;
public:
    Circle() { radius = 1; }
    Circle(int radius) { this->radius = radius; }
    void setRadius(int radius) { this->radius = radius; }
    double getArea() { return 3.14 * radius * radius; }
};

Circle getCircle() {
    Circle tmp(30);
    return tmp;            // return the tmp object
}

int main() {
    Circle c;              // initialized with radius = 1
    cout << c.getArea() << endl;
    c = getCircle();       // the returned object is assigned to c. The radius of c becomes 30
    cout << c.getArea() << endl;
}
```

```text
Output:
3.14
2826
```

Running the same `main()` with the `Circle` class of Section 2.1, whose constructors and destructor print messages (Apple clang, C++17), gives the following output.

```text wide-ok
Output:
생성자 실행 radius = 1
3.14
생성자 실행 radius = 30
소멸자 실행 radius = 30
2826
소멸자 실행 radius = 30
```

The third line is the construction of `tmp` inside `getCircle()`, the fourth is the destruction of the returned object after it has been assigned to `c`, and the last is the destruction of `c` when `main()` ends. The compiler may construct `tmp` directly in the place of the return value and omit the copy (Section 4.7); with copy elision turned off, `tmp` and its copy are destroyed separately and one more destructor message appears.

---

<br>

## 3. Reference Variables

### 3.1 Declaration

A reference variable is an **alias** for an existing variable. Declaring a reference creates only a name; no new memory is allocated, and the reference shares the same memory address as the original it is initialized with.

**Syntax:**

```cpp
int original = 10;
int &ref = original;   // ref is an alias for original
```

**Rules:**

| Rule | Explanation |
|:-----|:-----------|
| Must be initialized at declaration | `int &ref;` alone is an error |
| Cannot be reassigned | Once bound, `ref` always refers to `original` |
| Same memory address | `&ref == &original` is `true` |
| Any change through `ref` changes `original` | They are the same variable |

*Table 6. Rules for reference variables*

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int &ref = a;

    cout << "a = " << a << ", ref = " << ref << endl;       // 10, 10
    cout << "&a = " << &a << ", &ref = " << &ref << endl;   // same address

    ref = 20;
    cout << "a = " << a << endl;   // 20 (a changed through ref)

    a = 30;
    cout << "ref = " << ref << endl;   // 30 (ref reflects a's change)

    return 0;
}
```

> **Caution:** A reference cannot be reassigned. The `=` operator on a reference **copies the value**, not the binding.

```cpp
int a = 10, b = 50;
int &ref = a;   // ref is bound to a
ref = b;        // this does NOT rebind ref to b; it copies b's value into a
// a is now 50, ref still refers to a
```

**Pointer to a reference:** Applying `&` to a reference variable yields the address of the original variable. The following example shows that incrementing through the reference, assigning a value to it, and modifying through a pointer are all reflected in the original `n`.

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "i" << '\t' << "n" << '\t' << "refn" << endl;
    int i = 1;
    int n = 2;
    int &refn = n;     // refn is an alias of n (no new storage is created)
    n = 4;
    refn++;            // refn = 5, n = 5
    cout << i << '\t' << n << '\t' << refn << endl;

    refn = i;          // refn = 1, n = 1 (value assignment, not rebinding)
    refn++;            // refn = 2, n = 2
    cout << i << '\t' << n << '\t' << refn << endl;

    int *p = &refn;    // p holds the address of n
    *p = 20;           // refn = 20, n = 20
    cout << i << '\t' << n << '\t' << refn << endl;
}
```

```text
Output:
i	n	refn
1	5	5
1	2	2
1	20	20
```

**Reference to an object:** A reference variable can also be declared for an object. A reference is not a pointer, so its members are accessed with the dot (`.`) operator; writing `refc->setRadius(30);` is an error.

```cpp
Circle circle;
Circle &refc = circle;     // refc is an alias of the circle object
refc.setRadius(10);        // access members with the dot (.)
cout << refc.getArea() << " " << circle.getArea() << endl;   // 314 314
```

### 3.2 Reference as Parameter

The most common use of references. A parameter declared with a reference type is a **reference parameter**; only a name is created, and it becomes an alias that shares the storage of the caller's argument. Any operation on a reference parameter is therefore an operation on the argument variable.

```cpp
#include <iostream>
using namespace std;

void swap(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 10, y = 20;
    swap(x, y);
    cout << "x = " << x << ", y = " << y << endl;   // x = 20, y = 10
    return 0;
}
```

> **Key Point:** Reference parameters allow a function to modify the caller's variables without pointer syntax. This is the preferred C++ idiom for **output parameters**.

**Returning a result through a reference parameter:** The following `average()` returns 0 on an error and the average otherwise.

```cpp
int average(int a[], int size) {
    if (size <= 0) return 0;     // error
    int sum = 0;
    for (int i = 0; i < size; i++) sum += a[i];
    return sum / size;
}
```

If this function returns 0, the caller cannot tell whether the average is 0 or an error occurred. Returning the average through a reference parameter and using the return value only to report success solves the problem.

```cpp wide-ok
#include <iostream>
using namespace std;

bool average(int a[], int size, int &avg) {
    if (size <= 0)
        return false;          // failure: avg is left unchanged
    int sum = 0;
    for (int i = 0; i < size; i++)
        sum += a[i];
    avg = sum / size;          // return the average through a reference parameter
    return true;               // success
}

int main() {
    int x[] = {0, 1, 2, 3, 4, 5};
    int avg;
    if (average(x, 6, avg)) cout << "평균은 " << avg << endl;
    else cout << "매개 변수 오류" << endl;

    if (average(x, -2, avg)) cout << "평균은 " << avg << endl;
    else cout << "매개 변수 오류" << endl;
}
```

```text wide-ok
Output:
평균은 2
매개 변수 오류
```

The integer division of the sum 15 by 6 gives 2, so the first call returns the average 2 ("평균은 2" means "the average is 2"); the second call has a negative size and returns `false` ("매개 변수 오류" means "parameter error").

**Taking an object as a reference parameter:** `readRadius()`, which sets the radius read from the keyboard into a `Circle` object, must take the object by reference so that the caller's object changes.

```cpp wide-ok
#include <iostream>
using namespace std;

class Circle {
    int radius;
public:
    Circle() { radius = 1; }
    Circle(int radius) { this->radius = radius; }
    void setRadius(int radius) { this->radius = radius; }
    double getArea() { return 3.14 * radius * radius; }
};

void readRadius(Circle &c) {
    int r;
    cout << "정수 값으로 반지름을 입력하세요>>";
    cin >> r;                  // read the radius value
    c.setRadius(r);            // set the radius of the object c (= donut)
}

int main() {
    Circle donut;
    readRadius(donut);
    cout << "donut의 면적 = " << donut.getArea() << endl;
}
```

```text wide-ok
Output (input 3):
정수 값으로 반지름을 입력하세요>>3
donut의 면적 = 28.26
```

### 3.3 Reference Return

A C function can return only values, such as a value of a primitive or structure type or a pointer value. A C++ function can also return a **reference** to a variable, which returns a reference to existing storage rather than the variable's value. The return value is an **lvalue**, so it can appear on the left side of an assignment.

```cpp
#include <iostream>
using namespace std;

char c = 'a';

char get() {              // return the character value
    return c;
}

char& find() {            // return a reference to c
    return c;
}

int main() {
    char a = get();       // a = 'a'
    // get() = 'b';       // compile error: cannot assign to a returned value
    char b = find();      // b = 'a' (the value the reference refers to is copied)
    char &ref = find();   // ref is a reference to c
    ref = 'M';            // c = 'M'
    find() = 'b';         // store 'b' in the space returned by find(), c = 'b'
    cout << a << ' ' << b << ' ' << c << endl;   // a a b
}
```

The result of `get()`, which returns a value, is a temporary value, so `get() = 'b';` is a compile error. `find()`, on the other hand, returns the storage `c` itself, so assigning to its result changes `c`. The next example returns a reference to an array element.

```cpp
#include <iostream>
using namespace std;

char& charAt(char str[], int index) {
    return str[index];   // returns reference to the element
}

int main() {
    char name[] = "Mike";
    cout << name << endl;          // Mike

    charAt(name, 0) = 'L';        // assign to return value!
    cout << name << endl;          // Like

    char &ref = charAt(name, 2);
    ref = 'n';
    cout << name << endl;          // Line

    return 0;
}
```

> **Caution:** Never return a reference to a **local variable**. The local variable is destroyed when the function returns, leaving a **dangling reference**.

```cpp
int& bad() {
    int local = 10;
    return local;      // DANGER: local is destroyed after return
}

int main() {
    int &ref = bad();  // ref is a dangling reference: undefined behavior
    return 0;
}
```

### 3.4 Full Reference Return Example

A complete, runnable program demonstrating reference return. The function returns a reference to an array element, and the caller modifies the original array through the returned reference.

```cpp wide-ok
#include <iostream>
using namespace std;

int scores[] = {90, 85, 78, 92, 88};  // global array of 5 scores

// Returns a reference to the element at the given index
int& getScore(int index) {
    return scores[index];
}

void printScores() {
    cout << "Scores: ";
    for (int i = 0; i < 5; i++) {
        cout << scores[i];
        if (i < 4) cout << ", ";
    }
    cout << endl;
}

int main() {
    printScores();                 // Scores: 90, 85, 78, 92, 88

    // Use return value as lvalue: modify array through returned reference
    getScore(1) = 100;            // scores[1] changes from 85 to 100
    printScores();                 // Scores: 90, 100, 78, 92, 88

    // Store the returned reference in a reference variable
    int &ref = getScore(3);       // ref is an alias for scores[3]
    cout << "ref = " << ref << endl;   // ref = 92

    ref = 50;                     // modifying ref modifies scores[3]
    printScores();                 // Scores: 90, 100, 78, 50, 88

    // Use with increment operator
    getScore(0) += 5;             // scores[0] changes from 90 to 95
    printScores();                 // Scores: 95, 100, 78, 50, 88

    return 0;
}
```

```text wide-ok
Output:
Scores: 90, 85, 78, 92, 88
Scores: 90, 100, 78, 92, 88
ref = 92
Scores: 90, 100, 78, 50, 88
Scores: 95, 100, 78, 50, 88
```

> **Note:** **Usefulness.** Reference return lets you build clean APIs like `array[i] = value;`. The `operator[]` of `std::vector` and `std::string` works the same way, returning a reference to the element.

### 3.5 Const References and Temporary Objects

Putting `const` before a reference parameter prevents the function from changing the original through that reference. References with and without `const` also differ in what they can refer to.

> **Definition:** A **reference to const** is a reference declared as `const T &r = x;` through which the referenced object can be read but not modified. It can be bound not only to variables but also to unnamed temporary values such as literals and the results of expressions.

A non-const reference `T &` binds only to objects that have a name and can appear on the left of an assignment, that is, to variables (lvalues). If a non-const reference were bound to a temporary value that disappears at the end of the statement, such as the literal `10` or the result of the expression `a + b`, any change the function made to that temporary would be invisible to the caller, so C++ does not allow it. A const reference makes no modification and carries no such risk, so it can also bind to temporaries. When necessary, the compiler creates a temporary object and binds the reference to it.

```cpp
#include <iostream>
#include <string>
using namespace std;

void show(const string &s) { cout << "[" << s << "]" << endl; }   // const reference
void append(string &s) { s += "!"; }                             // non-const reference

int main() {
    string word = "hello";
    show(word);          // variable: bound directly
    show("literal");     // string literal: a temporary string object is created and bound
    show(word + "?");    // the result of an expression (a temporary) is bound as well
    append(word);        // only a variable can be passed
    // append("literal"); // compile error: a temporary cannot bind to a non-const reference
    show(word);

    const int &r = 10;   // the temporary int holding the literal lives as long as r
    cout << r + 1 << endl;
    return 0;
}
```

```text
[hello]
[literal]
[hello?]
[hello!]
11
```

- In `show("literal")`, `"literal"` is not a `string` but an array of type `const char[8]`. The compiler creates a temporary `string` object with a `string` constructor and binds `s` to that object. The temporary is destroyed at the end of the statement that contains the call to `show()`.
- Uncommenting `append("literal");` makes Apple clang report the error "no matching function for call to 'append'" with the explanation "no known conversion from 'const char[8]' to 'string &'". A temporary `string` could be created, but that temporary cannot be bound to a non-const reference.
- When a local const reference is bound directly to a temporary value, as in `const int &r = 10;`, the lifetime of the temporary is extended to the lifetime of the reference. Reading `r` in the next statement is therefore safe. This lifetime extension applies only when the reference is initialized directly with the temporary, not to a reference returned by a function (Section 5.1).

The reason the copy constructor parameter is written as `const ClassName &` (Section 5.3) also comes from this rule. Without `const`, a new object could not be copy-constructed from a temporary object.

### 3.6 Choosing How to Pass Parameters

Combining the three passing methods of Sections 1 and 2 with the const reference gives four ways to declare a function parameter. There are two criteria for the choice: whether the function must change the caller's original, and whether copying the argument is expensive.

| Declaration | Modifies the original | Copy cost | Accepts temporaries | Typical use |
|:----|:----|:----|:----|:----|
| `void f(T x)` | No | Copies the whole argument | Yes | Small built-in types such as `int`, `double`, and `char` |
| `void f(const T &x)` | No | None | Yes | Large objects such as `string` or class objects that are only read |
| `void f(T &x)` | Yes | None | No | Changing the caller's variable or returning results other than the return value |
| `void f(T *x)` | Yes | None (only the address is copied) | No | When the target may be absent, so `nullptr` must be allowed |

*Table 7. Comparison of parameter passing methods*

Applied to the `Circle` of Section 2.1, these criteria give the following. A function that only prints the radius is declared as `void print(const Circle &c)`, which avoids the copy and guarantees that the original does not change. A function that must change the original, such as `increase()` that enlarges the radius, is declared as `void increase(Circle &c)`. Declared as `void increase(Circle c)`, as in Section 2.1, it changes only the copy and leaves the radius of the original unchanged.

Call by value is not always bad. If the function must make and modify a copy of the argument anyway, it is simpler to take the parameter by value and modify that copy directly. For a type whose size is about that of a pointer or smaller, such as a single `int`, passing by reference does not reduce the copy cost.

---

<br>

## 4. Copy Constructor

### 4.1 Concept

A **copy constructor** is a special constructor that creates a new object as a copy of an existing object. It has one reference parameter of its own class type and can be overloaded alongside ordinary constructors. It is called in three situations.

| Situation | Example |
|:----------|:--------|
| Initialization with another object | `MyClass b = a;` or `MyClass b(a);` |
| Passing an object by value | `void f(MyClass obj);` called as `f(a);` |
| Returning an object by value | `MyClass f() { MyClass obj; return obj; }` |

*Table 8. The three situations in which the copy constructor is called*

**Prototype:**

```cpp
ClassName(const ClassName &other);
```

- The parameter must be a **reference** to its own class, and it is usually a `const` reference because the source is not modified. Writing it without `const`, as the textbook does with `Circle(Circle &c)`, is also a copy constructor. A by-value form `ClassName(ClassName other)` would have to call itself to copy the argument, causing infinite recursion, so C++ rejects such a declaration with a compile error (Section 5.3).

```cpp wide-ok
#include <iostream>
using namespace std;

class Circle {
    int radius;
public:
    Circle(int r) : radius(r) {}
    Circle(const Circle &other) : radius(other.radius) {
        cout << "Copy constructor called" << endl;
    }
    void show() { cout << "Radius: " << radius << endl; }
};

int main() {
    Circle a(10);
    Circle b(a);       // Copy constructor called
    Circle c = a;      // Copy constructor called (same as Circle c(a))
    b.show();          // Radius: 10
    c.show();          // Radius: 10
    return 0;
}
```

> **Note:** The textbook states that a class can declare only one copy constructor. Standard C++ allows copy constructors that differ in the `const` qualification of the parameter, such as `X(X&)` and `X(const X&)`, to coexist, but a class usually has only the `const` reference version.

### 4.2 Default Copy Constructor

If you do not define a copy constructor, the compiler generates one automatically. The **default copy constructor** performs a **member-by-member copy**, that is, a **shallow copy**.

```cpp
class Point {
    int x, y;
public:
    Point(int x, int y) : x(x), y(y) {}
    // No copy constructor defined: compiler provides one
    void show() { cout << "(" << x << ", " << y << ")" << endl; }
};

int main() {
    Point a(3, 4);
    Point b = a;   // default copy constructor: b.x = a.x, b.y = a.y
    b.show();      // (3, 4)
    return 0;
}
```

The default copy constructor inserted by the compiler does the same work as the following code, copying each member of the source object into the copy (`this`) as is. If there is a pointer member, the pointer value (the address) is copied as is too.

```cpp
Point(const Point &p) {   // same behavior as the default copy constructor the compiler inserts
    this->x = p.x;
    this->y = p.y;
}
```

> **Key Point:** For classes with only primitive-type members, the default copy constructor works correctly. The problem arises when a class has **pointer members**.

### 4.3 Shallow Copy Problem

When a class contains a **pointer member**, the default copy constructor copies the **pointer value** (the address), not the data it points to. Both objects end up pointing to the **same memory**.

```cpp
class Book {
    char *title;
    int price;
public:
    Book(const char *t, int p) {
        title = new char[strlen(t) + 1];
        strcpy(title, t);
        price = p;
    }
    ~Book() {
        delete[] title;   // free dynamic memory
    }
};
```

```text
Shallow Copy (default copy constructor):

Book cpp("C++", 10000);     Book java = cpp;

  cpp                         java
┌─────────────┐               ┌─────────────┐
│ title ──────┼──────┐        │ title ──────┼──────┐
│ price=10000 │      │        │ price=10000 │      │
└─────────────┘      │        └─────────────┘      │
                     ▼                             ▼
                ┌──────────┐  <────────────── SAME memory!
                │  "C++"   │
                └──────────┘

When java is destroyed → delete[] title → memory freed
When cpp  is destroyed → delete[] title → DOUBLE FREE! (crash)
```

*Figure 5. Two Book objects pointing to the same string memory after a shallow copy*

**Problems with shallow copy:**

| Problem | Description |
|:--------|:-----------|
| Shared memory | Both objects modify the same data, causing unintended side effects |
| Double free | Both destructors try to `delete[]` the same memory, causing a crash |
| Dangling pointer | After one object is destroyed, the other has a pointer to freed memory |

*Table 9. Problems with shallow copy*

The textbook's `Person` example shows the same problem. If a `Person` class with a `char *name` member has no copy constructor and is copied with `Person daughter(father);`, then `daughter.changeName("Grace")` changes the name in the shared memory, so the name of `father` also becomes Grace. When the program ends, the objects are destroyed in reverse order of construction, `daughter` then `father`, and the destructor of `father` calls `delete[]` again on memory that has already been freed, so the program terminates abnormally.

### 4.4 Shallow vs Deep Copy: Memory Visualization

The following ASCII diagrams trace the entire lifecycle of copying an object with a pointer member.

**Step 1: before copy, the original object exists**

```text
  STACK                            HEAP
┌─────────────────┐
│  original       │
│ ┌─────────────┐ │         ┌─────────────────┐
│ │ name ───────┼─┼────────>│     "Alice"     │
│ │ age = 25    │ │         │    (6 bytes)    │
│ └─────────────┘ │         └─────────────────┘
└─────────────────┘             addr: 0x1000
```

*Figure 6. Stack and heap layout of the original object before copying*

**Step 2a: after a SHALLOW copy (default copy constructor), DANGER**

```text
  STACK                            HEAP
┌─────────────────┐
│  original       │
│ ┌─────────────┐ │         ┌─────────────────┐
│ │ name ───────┼─┼────┐    │     "Alice"     │
│ │ age = 25    │ │    ├───>│    (6 bytes)    │  ← SHARED! Both point here!
│ └─────────────┘ │    │    └─────────────────┘
└─────────────────┘    │        addr: 0x1000
                       │
┌─────────────────┐    │
│  copy           │    │
│ ┌─────────────┐ │    │
│ │ name ───────┼─┼────┘
│ │ age = 25    │ │
│ └─────────────┘ │
└─────────────────┘

Problem 1: copy.name[0] = 'B';  →  original also becomes "Blice"!
Problem 2: ~copy() does delete[] 0x1000
           ~original() does delete[] 0x1000 again  →  CRASH (double free)
```

*Figure 7. Two objects sharing heap memory after a shallow copy*

**Step 2b: after a DEEP copy (custom copy constructor), SAFE**

```text
  STACK                            HEAP
┌─────────────────┐
│  original       │
│ ┌─────────────┐ │         ┌─────────────────┐
│ │ name ───────┼─┼────────>│     "Alice"     │
│ │ age = 25    │ │         │    (6 bytes)    │
│ └─────────────┘ │         └─────────────────┘
└─────────────────┘             addr: 0x1000

┌─────────────────┐
│  copy           │
│ ┌─────────────┐ │         ┌─────────────────┐
│ │ name ───────┼─┼────────>│     "Alice"     │  ← SEPARATE allocation
│ │ age = 25    │ │         │    (6 bytes)    │
│ └─────────────┘ │         └─────────────────┘
└─────────────────┘             addr: 0x2000

copy.name[0] = 'B';  →  copy is "Blice", original is still "Alice"
~copy() does delete[] 0x2000     ← safe
~original() does delete[] 0x1000 ← safe, different memory
```

*Figure 8. Two objects with their own heap memory after a deep copy*

### 4.5 Deep Copy

To fix the shallow copy problem, write a **custom copy constructor** that **allocates new memory** of the same size as the source's and **copies the contents** of the source. The result is a complete copy in which the copy and the original share no memory, called a **deep copy**.

```cpp wide-ok
#include <iostream>
#include <cstring>
using namespace std;

class Book {
    char *title;
    int price;
public:
    Book(const char *t, int p) {
        title = new char[strlen(t) + 1];
        strcpy(title, t);
        price = p;
    }

    // Deep copy constructor
    Book(const Book &other) {
        title = new char[strlen(other.title) + 1];   // allocate NEW memory
        strcpy(title, other.title);                   // copy CONTENTS
        price = other.price;
    }

    ~Book() {
        delete[] title;
    }

    void show() {
        cout << title << " " << price << "won" << endl;
    }
};

int main() {
    Book cpp("C++ Guide", 10000);
    Book java = cpp;   // deep copy constructor called
    cpp.show();        // C++ Guide 10000won
    java.show();       // C++ Guide 10000won: independent copy
    return 0;          // both destructors run safely
}
```

```text
Deep Copy (custom copy constructor):

Book cpp("C++", 10000);     Book java = cpp;

  cpp                         java
┌─────────────┐               ┌─────────────┐
│ title ──────┼──┐            │ title ──────┼──┐
│ price=10000 │  │            │ price=10000 │  │
└─────────────┘  │            └─────────────┘  │
                 ▼                             ▼
            ┌──────────┐                  ┌──────────┐
            │  "C++"   │                  │  "C++"   │  ← SEPARATE memory
            └──────────┘                  └──────────┘

Each destructor frees its own memory: no conflict.
```

*Figure 9. Two Book objects with their own string memory after a deep copy*

> **Note:** **Rule of thumb.** If your class allocates dynamic memory (uses `new`), you **must** implement:
> 1. A **copy constructor** (deep copy)
> 2. A **destructor** (to `delete` the memory)
> 3. An **assignment operator** (for the same reason as the copy constructor, Section 2.3)
>
> This is known as the **Rule of Three**.

### 4.6 Full Deep Copy Example: Person Class

A complete, runnable program with a `Person` class that has a dynamically allocated `name` (`char*`). It demonstrates what goes wrong with shallow copy and how deep copy fixes it, with output traces.

```cpp wide-ok
#include <iostream>
#include <cstring>
using namespace std;

class Person {
    char *name;
    int age;
public:
    // Constructor
    Person(const char *n, int a) {
        name = new char[strlen(n) + 1];
        strcpy(name, n);
        age = a;
        cout << "  [Constructor] Created: " << name << " (age " << age << ")" << endl;
        cout << "    name allocated at: " << (void*)name << endl;
    }

    // Deep copy constructor
    Person(const Person &other) {
        name = new char[strlen(other.name) + 1];  // allocate NEW memory
        strcpy(name, other.name);                   // copy CONTENTS
        age = other.age;
        cout << "  [Copy Constructor] Copied: " << name << " (age " << age << ")" << endl;
        cout << "    original name at: " << (void*)other.name << endl;
        cout << "    new copy name at: " << (void*)name << endl;
    }

    // Destructor
    ~Person() {
        cout << "  [Destructor] Deleting: " << name
             << " at " << (void*)name << endl;
        delete[] name;
    }

    // Modify name to verify independence
    void setName(const char *n) {
        delete[] name;
        name = new char[strlen(n) + 1];
        strcpy(name, n);
    }

    void show() const {
        cout << "  " << name << " (age " << age << ")" << endl;
    }
};

int main() {
    cout << "=== Creating alice ===" << endl;
    Person alice("Alice", 25);

    cout << endl << "=== Creating bob as copy of alice ===" << endl;
    Person bob = alice;   // Deep copy constructor called

    cout << endl << "=== After copy ===" << endl;
    alice.show();         // Alice (age 25)
    bob.show();           // Alice (age 25)

    cout << endl << "=== Modifying bob's name to Bob ===" << endl;
    bob.setName("Bob");
    alice.show();         // Alice (age 25): unchanged! (deep copy worked)
    bob.show();           // Bob (age 25)

    cout << endl << "=== Destructors will run ===" << endl;
    return 0;
}
```

```text wide-ok
Output:
=== Creating alice ===
  [Constructor] Created: Alice (age 25)
    name allocated at: 0x1000          (address will vary)

=== Creating bob as copy of alice ===
  [Copy Constructor] Copied: Alice (age 25)
    original name at: 0x1000
    new copy name at: 0x2000           ← DIFFERENT address (deep copy!)

=== After copy ===
  Alice (age 25)
  Alice (age 25)

=== Modifying bob's name to Bob ===
  Alice (age 25)                       ← alice is NOT affected
  Bob (age 25)

=== Destructors will run ===
  [Destructor] Deleting: Bob at 0x2080     ← bob's own memory
  [Destructor] Deleting: Alice at 0x1000   ← alice's own memory (no crash!)
```

Destructors run in reverse order of construction, so `bob` is destroyed first and `alice` last. In the sample output, the address of `bob`'s name changes from 0x2000 to 0x2080 because `setName()` frees the old name and allocates a new one. If the allocator hands back the block it has just freed, the address may stay the same.

> **Note:** **Shallow copy experiment.** If you remove (comment out) the deep copy constructor and run again, the default shallow copy is used. Modifying `bob`'s name then frees the shared memory and corrupts `alice` too, and the program crashes on destruction due to double free.

### 4.7 When the Copy Constructor Is Called Implicitly

Even without being called explicitly in the code, the copy constructor is called automatically by the compiler in the three cases of Table 8. The following example contains all three cases.

```cpp wide-ok
#include <iostream>
#include <cstring>
using namespace std;

class Person {
    char *name;
    int id;
public:
    Person(int id, const char *name) {
        this->id = id;
        this->name = new char[strlen(name) + 1];
        strcpy(this->name, name);
    }
    Person(const Person &person) {          // deep-copy constructor
        id = person.id;
        name = new char[strlen(person.name) + 1];
        strcpy(name, person.name);
        cout << "복사 생성자 실행. 원본 객체의 이름 " << name << endl;
    }
    ~Person() { delete[] name; }
    void changeName(const char *name) {
        if (strlen(name) > strlen(this->name)) return;
        strcpy(this->name, name);
    }
};

void f(Person person) {        // (2) call by value: person is copy-constructed
    person.changeName("dummy");
}

Person g() {
    Person mother(2, "Jane");
    return mother;             // (3) return: a copy of mother may be created
}

int main() {
    Person father(1, "Kitae");
    Person son = father;       // (1) initialization from an object: son is copy-constructed
    f(father);
    g();
}
```

```text wide-ok
Output (Apple clang, C++17):
복사 생성자 실행. 원본 객체의 이름 Kitae
복사 생성자 실행. 원본 객체의 이름 Kitae
```

The first line ("copy constructor executed; name of the source object Kitae") is the initialization of `son`, and the second is the construction of the parameter `person` in `f(father)`. In `return mother;` of `g()` a return object is conceptually copy-constructed as well, but that line is missing from the output above.

> **Note:** **Copy elision.** The compiler may construct the local object being returned directly in the caller's return-value slot and omit the copy constructor call. Elision when returning a named local object (NRVO) is permitted but optional, so it depends on the compiler and options; since C++17, elision is guaranteed when returning a temporary, as in `return Person(2, "Jane");`. Compiling the example above with the `-fno-elide-constructors` option adds the line "복사 생성자 실행. 원본 객체의 이름 Jane" to the output. A copy constructor should therefore have no side effects other than copying the object.

### 4.8 Copy Assignment Operator

The object assignment `c1 = c2;` of Section 2.3 is in fact an expression that calls a member function. The function called when another object of the same class is assigned to an object that already exists is the copy assignment operator.

> **Definition:** The **copy assignment operator** is the member function `ClassName& operator=(const ClassName&)` that is called when another object of the same class is assigned to an object that has already been created. If a class does not declare this function, the compiler generates a default copy assignment operator that assigns the members one by one.

The copy constructor and the copy assignment operator both bring over the contents of another object, but they are called at different times. The criterion is not whether the statement contains an `=` sign but whether the left object is created by that statement.

| Statement | Function called | Basis of the judgment |
|:----|:----|:----|
| `Book b = a;` | Copy constructor | `b` is created by this statement |
| `Book b(a);` | Copy constructor | Another notation for the same initialization |
| `b = a;` (`b` already exists) | Copy assignment operator | `b` already exists and only its contents change |
| `f(a);` (`void f(Book x)`) | Copy constructor | The parameter `x` is newly created |

*Table 10. Statements that call the copy constructor and the copy assignment operator*

The default copy assignment operator copies member by member, as the default copy constructor does. For the `Book` of Section 4.3 it does the same work as `this->title = other.title; this->price = other.price;`. When there is a pointer member, this behavior adds a third problem to the two problems of shallow copy (shared memory and double free). Because it overwrites the address of the memory that the left object pointed to before the assignment, no pointer to that memory remains, and there is no longer any way to release it.

```text
Before the assignment                 After java = cpp; (default copy assignment)

 cpp   title ──▶ "C++"                 cpp   title ──▶ "C++" ◀── title  java
 java  title ──▶ "Java"                               "Java"   ← no pointer left (leak)
```

*Figure 10. Result of the default copy assignment operator assigning a pointer member*

A copy assignment operator that performs a deep copy adds two things to the work of the copy constructor. It must release the memory the left object already holds, and it must handle separately the case in which the left and right operands are the same object.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class Book {
    char *title;
    int price;
public:
    Book(const char *t, int p) {
        title = new char[strlen(t) + 1];
        strcpy(title, t);
        price = p;
    }
    Book(const Book &other) {                       // deep copy constructor
        title = new char[strlen(other.title) + 1];
        strcpy(title, other.title);
        price = other.price;
    }
    Book &operator=(const Book &other) {            // deep copy assignment operator
        if (this == &other)                         // (1) do nothing on self-assignment
            return *this;
        char *fresh = new char[strlen(other.title) + 1];   // (2) allocate new memory
        strcpy(fresh, other.title);                 // (3) copy the contents
        delete[] title;                             // (4) release the old memory
        title = fresh;                              // (5) switch to the new memory
        price = other.price;
        return *this;                               // (6) return a reference to the left object
    }
    ~Book() { delete[] title; }
    void setTitle(const char *t) {
        char *fresh = new char[strlen(t) + 1];
        strcpy(fresh, t);
        delete[] title;
        title = fresh;
    }
    void show() const { cout << title << " " << price << endl; }
};

int main() {
    Book cpp("C++", 10000), java("Java", 12000), py("Python", 9000);
    java = cpp;               // java.operator=(cpp)
    java.setTitle("Java 2");  // only java changes
    cpp.show();
    java.show();
    py = java = cpp;          // py.operator=(java.operator=(cpp))
    py.show();
    Book &same = py;          // another name for py
    py = same;                // self-assignment: py stays the same
    py.show();
    return 0;
}
```

```text
C++ 10000
Java 2 10000
C++ 10000
C++ 10000
```

Each step of `operator=` does the following.

- **(1) Self-assignment check:** `this` is the address of the left object and `&other` is the address of the right object. If the two addresses are equal, the operation is a self-assignment, and the function returns at once. Self-assignment arises less often from an explicit `py = py;` than through another name, as in `py = same;` after `Book &same = py;`, or in `a[i] = a[j];` when `i` and `j` are equal.
- **(2), (3) Securing new memory:** New memory as long as the string of the right object is allocated, and the contents are copied. At this point the original memory of the left object is still intact.
- **(4), (5) Replacement:** After the new memory has been secured, the old memory is released and the pointer is switched. If the release came first, a failed allocation would leave the object pointing to memory that had already been released. Handling the exception that reports an allocation failure is covered in Chapter 13.
- **(6) Reference return:** Because the return type is `Book&`, the result of the assignment expression is the left object itself. The assignment operator associates from right to left, so `py = java = cpp;` becomes `py.operator=(java.operator=(cpp))`, and the reference to `java` returned by the inner call becomes the argument of the outer call.

| Statement executed | `cpp` | `java` | `py` |
|:----|:----|:----|:----|
| Object creation | "C++" 10000 | "Java" 12000 | "Python" 9000 |
| `java = cpp;` | "C++" 10000 | "C++" 10000 (separate memory) | "Python" 9000 |
| `java.setTitle("Java 2");` | "C++" 10000 | "Java 2" 10000 | "Python" 9000 |
| `py = java = cpp;` | "C++" 10000 | "C++" 10000 | "C++" 10000 |
| `py = same;` | "C++" 10000 | "C++" 10000 | "C++" 10000 (unchanged) |

*Table 11. Values held by each object during the assignments of Book objects*

`cpp` remains "C++" even after `java.setTitle("Java 2")` because the assignment operator copied the string into new memory. The general rules for writing operator functions and other forms of the assignment operator are covered in Chapter 7.

### 4.9 Rule of Three

Stated precisely, the rule of thumb of Section 4.5 is as follows. If a class requires a user-defined destructor, a user-defined copy constructor, or a user-defined copy assignment operator, it almost certainly requires all three [1]. This is called the **rule of three**.

The three functions are needed together because they all deal with the same resource. When an object owns a resource, such as the heap memory a pointer member points to, the destructor releases the resource, the copy constructor creates one more resource for the new object, and the copy assignment operator replaces the resource the object already holds with the contents of another object. If the default version handled the resource wrongly and one of the three had to be written by hand, the default versions of the other two handle the same resource in the same wrong way.

| Member function | Default behavior | Problem with a pointer member | What to write by hand |
|:----|:----|:----|:----|
| Destructor | Does not release the memory the pointer points to | Memory leak | Release with `delete[]` |
| Copy constructor | Copies the pointer value | Shared memory, double free | Allocate new memory and copy the contents |
| Copy assignment operator | Assigns the pointer value | Leak of the old memory, shared memory, double free | Self-assignment check, allocation and copy of new memory, release of the old memory |

*Table 12. The three member functions of the rule of three*

The following `MyString` writes all three functions and prints a message whenever each function runs, showing which function each statement calls.

```cpp wide-ok
#include <iostream>
#include <cstring>
using namespace std;

class MyString {
    char *s;
public:
    MyString(const char *str = "") {                   // constructor
        s = new char[strlen(str) + 1];
        strcpy(s, str);
        cout << "  constructor(" << s << ")" << endl;
    }
    MyString(const MyString &other) {                  // copy constructor
        s = new char[strlen(other.s) + 1];
        strcpy(s, other.s);
        cout << "  copy constructor(" << s << ")" << endl;
    }
    MyString &operator=(const MyString &other) {       // copy assignment operator
        cout << "  assignment(" << s << " <- " << other.s << ")" << endl;
        if (this != &other) {
            char *fresh = new char[strlen(other.s) + 1];
            strcpy(fresh, other.s);
            delete[] s;
            s = fresh;
        }
        return *this;
    }
    ~MyString() {                                      // destructor
        cout << "  destructor(" << s << ")" << endl;
        delete[] s;
    }
};

void byValue(MyString) { }            // call by value
void byRef(const MyString &) { }      // call by reference

int main() {
    cout << "[1] MyString a(\"apple\");" << endl;
    MyString a("apple");
    cout << "[2] MyString b = a;" << endl;
    MyString b = a;
    cout << "[3] MyString c; c = a;" << endl;
    MyString c;
    c = a;
    cout << "[4] byValue(a);" << endl;
    byValue(a);
    cout << "[5] byRef(a);" << endl;
    byRef(a);
    cout << "[6] b = \"kiwi\";" << endl;
    b = "kiwi";
    cout << "[7] end of main" << endl;
    return 0;
}
```

```text wide-ok
[1] MyString a("apple");
  constructor(apple)
[2] MyString b = a;
  copy constructor(apple)
[3] MyString c; c = a;
  constructor()
  assignment( <- apple)
[4] byValue(a);
  copy constructor(apple)
  destructor(apple)
[5] byRef(a);
[6] b = "kiwi";
  constructor(kiwi)
  assignment(apple <- kiwi)
  destructor(kiwi)
[7] end of main
  destructor(apple)
  destructor(kiwi)
  destructor(apple)
```

Read step by step, the output says the following.

1. `a` is created by the constructor that takes a `const char*`.
2. `b` is created by this statement, so the copy constructor is called.
3. `c` is first created with the default argument `""`, and in the next statement `c = a;` it is assigned to as an existing object, so the copy assignment operator is called. The `( <- apple)` in the output shows that `c` held an empty string before the assignment.
4. Because this is a call by value, the parameter object is created by the copy constructor and destroyed when the function ends.
5. Because this is a call by reference, no new object is created and no message is printed.
6. The right operand is a string literal, not a `MyString`, so the compiler creates a temporary object with the constructor that takes a `const char*` and assigns that temporary to `b`. The temporary is destroyed at the end of the statement, so `destructor(kiwi)` appears right after the assignment. In this way, a constructor that can be called with one parameter is used to convert a value of another type into an object of the class.
7. The local objects are destroyed in the reverse order of creation, `c`, `b`, `a`. `c` holds "apple", `b` holds "kiwi" from [6], and `a` holds "apple".

Creation messages (constructor and copy constructor) and destruction messages are each printed 5 times. This means that all five objects created (`a`, `b`, `c`, the parameter object, and the temporary object) were destroyed exactly once each, and when testing a resource-owning class, checking that these two counts are equal helps to find leaks and double frees.

> **Note:** **Forbidding copies and the rule of five.** Since C++11, a class whose resource must not be copied can declare the two functions as deleted functions, as in `MyString(const MyString&) = delete;` and `MyString& operator=(const MyString&) = delete;`, which turns any code that tries to copy into a compile error [1]. C++11 added the move constructor and the move assignment operator, and because a user-declared destructor or copy function prevents the implicit generation of the move functions, the rule of five arose: a class that needs moves must declare all five functions [1]. Move semantics are covered in Chapter 14.

---

<br>

## 5. Common Mistakes

### 5.1 Returning Reference to Local Variable

When a function returns a reference to a local variable, the variable is destroyed at the end of the function. The caller receives a **dangling reference**, and accessing it is **undefined behavior**.

```cpp
// BUG: dangling reference
int& createValue() {
    int x = 42;
    return x;       // x is destroyed here!
}

int main() {
    int &ref = createValue();
    cout << ref << endl;   // Undefined behavior! May print 42, garbage, or crash.
    return 0;
}
```

**Fix:** Return by value, or return a reference to something that outlives the function (class member, global, static, heap-allocated data).

```cpp
// OK: return reference to static variable
int& createValue() {
    static int x = 42;   // static: lives for the entire program
    return x;
}

// OK: return by value (for simple types, this is fine)
int createValueByVal() {
    int x = 42;
    return x;   // returns a COPY: safe
}
```

### 5.2 Forgetting Deep Copy with Pointer Members

If your class has pointer members and you do not implement a copy constructor, the compiler's default shallow copy leads to a double free on destruction. This is undefined behavior and usually shows up as a crash.

```cpp
class Buffer {
    int *data;
    int size;
public:
    Buffer(int s) : size(s) {
        data = new int[size];
    }
    ~Buffer() {
        delete[] data;   // both objects will try to delete the same memory!
    }
    // BUG: no copy constructor defined → default shallow copy
};

int main() {
    Buffer a(10);
    Buffer b = a;    // shallow copy: b.data == a.data (same pointer!)
    return 0;        // ~b() deletes data, then ~a() deletes SAME data → CRASH
}
```

**Rule:** If your class uses `new` in the constructor and `delete` in the destructor, you **must** write a copy constructor (and assignment operator). This is the Rule of Three.

### 5.3 Copy Constructor Parameter Must Be a Reference

The copy constructor must take its parameter by **reference**, usually a **const reference**. Taking it by value causes the following problem.

```cpp
class Bad {
    int x;
public:
    Bad(int v) : x(v) {}

    // WRONG: parameter by value
    Bad(Bad other) {     // ← To call this, compiler needs to copy 'other'...
        x = other.x;     //    which calls this copy constructor again...
    }                     //    which needs to copy again... → INFINITE RECURSION
};
```

Allowing such a declaration would make every call copy endlessly, so the compiler rejects `Bad(Bad other)` with an error (Apple clang reports "copy constructor must pass its first argument by reference"). Take the parameter by reference instead:

```cpp
Bad(const Bad &other) {   // const reference: no copy needed to call this
    x = other.x;
}
```

**The reasons for adding `const`** are twofold.
1. It promises not to modify the source object (which makes sense, since you are copying *from* it).
2. It allows copying from `const` objects and temporaries.

`Bad(Bad &other)` without `const` is also a valid copy constructor, but then it cannot copy from `const` objects or temporaries.

### 5.4 Reference Declaration vs Address-of Operator

The `&` symbol has **two different meanings** depending on context. This confuses many beginners.

```cpp
int a = 10;

// Context 1: DECLARATION, & means "reference to"
int &ref = a;      // ref is a reference (alias) for a

// Context 2: EXPRESSION, & means "address of"
int *ptr = &a;     // ptr stores the address of a
```

**How to tell them apart:**

| Context | Syntax | Meaning | Example |
|:--------|:-------|:--------|:--------|
| In a type declaration | `Type &name = ...;` | Reference (alias) | `int &ref = a;` |
| In a parameter list | `void f(Type &param)` | Reference parameter | `void swap(int &a, int &b)` |
| In an expression | `&variable` | Address-of operator | `int *p = &a;` |
| In an expression | `*pointer` | Dereference operator | `cout << *p;` |

*Table 13. Meanings of the `&` and `*` symbols by context*

**Quick rule:** If `&` appears **next to a type name** (in a declaration), it declares a reference. If it appears **before a variable name** (in an expression), it is the address-of operator.

```cpp
int a = 10;
int &ref = a;       // reference declaration: ref IS a
int *ptr = &a;      // address-of: ptr HOLDS a's address

// They look similar but are fundamentally different:
ref = 20;           // changes a to 20 (ref is an alias)
*ptr = 30;          // changes a to 30 (ptr is dereferenced)
cout << &ref;       // prints a's address (address-of the alias = address of a)
cout << ptr;        // prints a's address (ptr holds the address)
```

### 5.5 Assignment Operator Without a Self-Assignment Check

The following assignment operator releases the old memory first and then copies the contents of the right object. It works correctly when the left and right operands are different objects, but when they are the same object, `delete[] title;` also releases the memory that `other.title` points to, so `strlen(other.title)` on the next line reads released memory.

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class Book {
    char *title;
public:
    Book(const char *t) { title = new char[strlen(t) + 1]; strcpy(title, t); }
    ~Book() { delete[] title; }
    Book &operator=(const Book &other) {   // wrong implementation without a self-assignment check
        delete[] title;                    // if other is this object, other.title is released too
        title = new char[strlen(other.title) + 1];   // reads released memory
        strcpy(title, other.title);
        return *this;
    }
    void show() const { cout << title << endl; }
};

int main() {
    Book b("C++");
    Book &same = b;
    b = same;
    b.show();
}
```

Reading released memory is undefined behavior, so an ordinary run may print "C++" by chance or print a garbled string. Compiling and running with the memory error detector AddressSanitizer turned on (`-fsanitize=address`) reveals the kind of error on the first line.

```text
==64263==ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000930 ...
READ of size 2 at 0x602000000930 thread T0
```

**Fix:** As in Section 4.8, filter out self-assignment first with `if (this == &other) return *this;`, and release the old memory only after allocating and copying the new memory. Securing the new memory first makes self-assignment safe even without the check, but the two methods are usually used together to avoid a useless allocation and copy for the same object.

### 5.6 Writing Only the Copy Constructor and Forgetting the Assignment Operator

Even when the copy constructor and the destructor are written correctly, `b = a;` calls the default copy assignment operator if no assignment operator is written. As in Figure 10, the original memory of `b` leaks, the two objects share the same memory, and the same memory is released twice when the two objects are destroyed. Testing only initialization (`Book b = a;`) does not reveal the problem, so a resource-owning class must be tested for both initialization and assignment (the `MyString` of Section 4.9).

---

<br>

## Summary

| Concept | Key Summary |
|:--------|:-------------|
| Call by value | The function receives a copy of the argument, so the original does not change; this is the same as in C. |
| Call by address (pointer) | The caller passes an address with `&`, and the function receives a pointer and modifies the original via `*`; this is the same as in C. |
| Call by reference | Available only in C++, the function receives a reference `&` and the parameter becomes an alias for the original, giving cleaner syntax than pointers. |
| C to C++ transition | In C, pointers were the only way to modify the caller's variable, and C++ references are the cleaner alternative. |
| Motivation for references | References cannot be NULL, cannot rebind, and need no `*` syntax, so use references by default and pointers only when a nullptr or reassignment is needed. |
| Passing an object by value | The parameter object is created by copying the argument, so no ordinary constructor runs, but the destructor runs when the function ends. |
| Passing an object by address or reference | No new object is created, so neither the constructor nor the destructor runs, and changes inside the function are reflected in the original object. |
| Object assignment | `c1 = c2;` copies the members between objects of the same class, and the two objects keep independent storage after the assignment. |
| Returning an object | A copy of the object returned by value is passed to the caller, and the compiler may omit this copy. |
| Reference variable | `int &ref = a;` creates an alias that shares the same address without new storage; it must be initialized and cannot rebind. |
| Reference parameter | `void f(int &x)` is the most common use; it modifies the caller's variable without pointer syntax or returns results besides the return value. |
| Reference return | Returning a reference, as in `char& at(int i)`, makes the return value an lvalue that can be assigned to; never return a reference to a local variable. |
| Copy constructor | It has the form `ClassName(const ClassName &other)` and is called on initialization from an object, pass-by-value, and return-by-value. |
| Default copy constructor | The compiler-generated copy constructor does a member-by-member shallow copy and works correctly when all members are primitive. |
| Shallow copy problem | Pointer members end up sharing the same memory, causing double-free crashes and dangling pointers. |
| Deep copy | A custom copy constructor allocates new memory and copies the contents, and it is required when a class uses `new`. |
| Rule of Three | If you need a custom destructor, copy constructor, or assignment operator, you likely need all three. |
| Implicit copy construction | The copy constructor is called automatically on initialization from an object, pass-by-value, and return-by-value, and copy elision may occur on return. |
| Dangling reference | A local variable is destroyed when the function returns, so never return a reference to it. |
| Copy constructor parameter | The parameter must be a reference, usually `const &`; a by-value declaration would need infinite recursion and is a compile error, and `const` allows copying from const objects. |
| `&` dual meaning | In declarations it means reference, in expressions it means address-of, and the context determines the meaning. |
| Initialization vs assignment | If the left object is created by the statement, the copy constructor is called; if an existing object is assigned to, the copy assignment operator is called. |
| Copy assignment operator | It is declared as `ClassName& operator=(const ClassName&)`, and a deep-copy version checks for self-assignment, allocates and copies new memory, releases the old memory, and returns `*this`, in that order. |
| Problem of the default copy assignment | It assigns only the pointer value, so the old memory of the left object leaks and shared memory and double frees result. |
| Testing a resource-owning class | Check that the numbers of creation and destruction messages are equal and that both initialization and assignment are correct. |
| Const reference | `const T &` is a reference that cannot modify its target; it binds not only to variables but also to temporaries such as literals and the results of expressions, while a non-const reference does not bind to temporaries. |
| Choosing how to pass parameters | Small built-in types are taken by value, large objects that are only read by const reference, objects that must be changed by reference, and possibly absent targets by pointer. |

---

<br>

## Self-Check Questions

1. **Passing an object by value:** With the `Circle` of Section 2.1 (constructors and destructor print messages, no copy constructor), running `Circle waffle(30); increase(waffle);` prints how many constructor messages and how many destructor messages by the end of `main()`? Why?

   <details>
   <summary>Answer</summary>

   One constructor message (`waffle`) and two destructor messages (`c` with radius 31 when `increase()` ends, and `waffle` with radius 30 when `main()` ends). The parameter `c` is created not by an ordinary constructor but by the default copy constructor generated by the compiler, which prints nothing.

   </details>

2. **References and assignment:** After the following code runs, what are the values of `a`, `b`, and `ref`?

   ```cpp
   int a = 10, b = 50;
   int &ref = a;
   ref = b;
   b = 70;
   ```

   <details>
   <summary>Answer</summary>

   `a` is 50, `b` is 70, and `ref` is 50. `ref = b;` does not rebind `ref` to `b`; it assigns the value 50 of `b` to `a`. Changing `b` afterwards has no effect because `ref` is still an alias for `a`.

   </details>

3. **Which statements call the copy constructor:** `Person` defines a copy constructor, and `void f(Person p);` and `void g(Person &p);` exist. Choose all statements that call the copy constructor. (a) `Person b = a;` (b) `c = a;` for an already constructed `Person c` (c) `f(a);` (d) `g(a);`

   <details>
   <summary>Answer</summary>

   (a) and (c). (a) initializes an object from another object, and (c) creates the parameter object through call by value. (b) assigns to an object that already exists, so the assignment operator is called, and (d) uses a reference parameter, so no new object is created.

   </details>

4. **Copy constructor parameter:** Why does a copy constructor declared as `Book(Book other);` not compile? Write two correct declarations.

   <details>
   <summary>Answer</summary>

   Creating the by-value parameter `other` requires calling the copy constructor of `Book`, and that call requires copying the parameter again, which is infinite recursion, so C++ does not allow the declaration. The correct declarations are `Book(const Book &other);` (the usual form) and `Book(Book &other);` (the textbook's form, which cannot copy `const` objects or temporaries).

   </details>

5. **Shallow copy:** A `Book` class allocates `title = new char[...]` in its constructor and calls `delete[] title;` in its destructor but has no copy constructor. What happens at the end of `main()` after `Book a("C++", 10000); Book b = a;`? How do you fix it?

   <details>
   <summary>Answer</summary>

   The default copy constructor copies only the `title` pointer value, so `a.title` and `b.title` point to the same memory. When `main()` ends, `b` and then `a` are destroyed and the same memory is passed to `delete[]` twice, which is undefined behavior (usually a crash). Fix it by writing a deep copy constructor that allocates new memory and copies the string, and, following the Rule of Three, an assignment operator as well.

   </details>

6. **Telling copy construction from assignment:** When the following code is run with the `MyString` of Section 4.9, how many times are the constructor, the copy constructor, the copy assignment operator, and the destructor called?

   ```cpp
   MyString x("one");
   MyString y = x;
   MyString z("two");
   z = y;
   y = z;
   ```

   <details>
   <summary>Answer</summary>

   The constructor is called 2 times (`x`, `z`), the copy constructor 1 time (`y`), the copy assignment operator 2 times (`z = y;`, `y = z;`), and the destructor 3 times (`z`, `y`, `x`). `MyString y = x;` creates `y` in that statement, so it is copy construction, not assignment, while `z = y;` and `y = z;` assign to existing objects. Assignment creates no new object, so the number of destructor calls equals the number of objects, 3.

   </details>

7. **Self-assignment:** If `if (this == &other) return *this;` is deleted from the `operator=` of Section 4.8 and the order of the remaining steps ((2)-(6)) is kept, what is the result of `py = same;` (where `same` is a reference to `py`)? Compare it with the wrong implementation of Section 5.5.

   <details>
   <summary>Answer</summary>

   It works correctly. New memory is allocated and the contents of `other.title` are copied before `delete[] title;` runs, so at the moment of copying `other.title` (that is, the object's own `title`) has not been released yet. After the release, `title` points to the new memory, so the result is the same as before the self-assignment. The implementation of Section 5.5 releases first, so it reads already released memory when it copies. Without the check, however, an extra allocation and copy are done for the same contents, so the check is usually kept as well.

   </details>

8. **Rule of three:** An `IntArray` class allocates an array with `data = new int[n];` in its constructor and defines only the destructor `~IntArray() { delete[] data; }`. List all the problems that arise when `main()` ends after `IntArray a(3); IntArray b(5); b = a;` is executed.

   <details>
   <summary>Answer</summary>

   Three problems arise. First, the default copy assignment operator assigns the address in `a.data` to `b.data`, so the pointer to the five-element array that `b` allocated at first is lost and that array leaks. Second, the two objects share one three-element array, so changing an element through one changes it for the other. Third, when `main()` ends, `b` and then `a` are destroyed, and the same array is released twice with `delete[]`, which is undefined behavior. Because the destructor had to be written by hand, the rule of three says that the copy constructor and the copy assignment operator must also be written to perform deep copies.

   </details>

9. **Binding of const references:** Given `void f(string &s);` and `void g(const string &s);`, which of `f("abc");`, `g("abc");`, and `string t = "x"; f(t + "y");` compile? Explain why.

   <details>
   <summary>Answer</summary>

   Only `g("abc");` compiles. Both `"abc"` and `t + "y"` produce temporary `string` objects that disappear at the end of the statement. A temporary binds to a const reference but not to a non-const reference, so `f("abc");` and `f(t + "y");` are compile errors.

   </details>

---

<br>

## References

1. cppreference.com, "The rule of three/five/zero," *cppreference.com*. https://en.cppreference.com/w/cpp/language/rule_of_three
