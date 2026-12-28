# Chapter 15 — Type and Memory Safety

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-29

> **Learning Objectives:**
> 1. Distinguish undefined behavior from implementation-defined, unspecified, and erroneous behavior, and classify the examples from earlier chapters into these kinds
> 2. Represent results that may be absent or may fail as types with `std::optional` and `std::expected`, and check and extract them
> 3. Hold one of a fixed set of types with `std::variant` and `std::visit`, and let the compiler find a forgotten case
> 4. Find and fix dangling views by reasoning about the lifetime of the source that a `std::string_view` or `std::span` refers to
> 5. Explain which errors bounds checking, standard library hardening modes, sanitizers, and static analysis find and where each falls short, and choose among them for a situation

---

## Table of Contents

- [1. Undefined Behavior](#1-undefined-behavior)
  - [1.1 Kinds of Behavior the Standard Defines](#11-kinds-of-behavior-the-standard-defines)
  - [1.2 Optimization That Assumes No Undefined Behavior](#12-optimization-that-assumes-no-undefined-behavior)
  - [1.3 Undefined Behavior Seen in Earlier Chapters](#13-undefined-behavior-seen-in-earlier-chapters)
- [2. Results That May Be Absent or May Fail](#2-results-that-may-be-absent-or-may-fail)
  - [2.1 Limits of Special Return Values](#21-limits-of-special-return-values)
  - [2.2 Ways to Access a `std::optional`](#22-ways-to-access-a-stdoptional)
  - [2.3 `std::expected`](#23-stdexpected)
  - [2.4 Chaining Steps That May Fail](#24-chaining-steps-that-may-fail)
  - [2.5 Comparing Ways to Report Failure](#25-comparing-ways-to-report-failure)
- [3. `std::variant` for One of a Fixed Set of Types](#3-stdvariant-for-one-of-a-fixed-set-of-types)
  - [3.1 The Danger of `union`](#31-the-danger-of-union)
  - [3.2 `std::variant` and `std::visit`](#32-stdvariant-and-stdvisit)
  - [3.3 Checked Access and Detecting a Forgotten Case](#33-checked-access-and-detecting-a-forgotten-case)
  - [3.4 Comparison with Virtual Functions](#34-comparison-with-virtual-functions)
- [4. Lifetimes of Non-Owning Views](#4-lifetimes-of-non-owning-views)
  - [4.1 `std::string_view`](#41-stdstring_view)
  - [4.2 `std::span`](#42-stdspan)
  - [4.3 Two Cases of Dangling Views](#43-two-cases-of-dangling-views)
  - [4.4 Rules for Using Views Safely](#44-rules-for-using-views-safely)
- [5. Bounds Checking and Standard Library Hardening](#5-bounds-checking-and-standard-library-hardening)
  - [5.1 `at()` and `operator[]`](#51-at-and-operator)
  - [5.2 Standard Library Hardening Modes](#52-standard-library-hardening-modes)
- [6. Tools That Find Errors](#6-tools-that-find-errors)
  - [6.1 Compiler Warnings](#61-compiler-warnings)
  - [6.2 AddressSanitizer](#62-addresssanitizer)
  - [6.3 UndefinedBehaviorSanitizer](#63-undefinedbehaviorsanitizer)
  - [6.4 Static Analysis](#64-static-analysis)
  - [6.5 Choosing Tools and Their Limits](#65-choosing-tools-and-their-limits)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Undefined Behavior

### 1.1 Kinds of Behavior the Standard Defines

Sections 2.1 and 2.3 of Chapter 4 called deleting freed memory again, or returning memory obtained with `new[]` through `delete`, undefined behavior. The C++ standard divides program behavior into several kinds according to how much of it the standard pins down [1]. This distinction explains why "it ran fine on my computer" is no evidence that a program is correct.

> **Definition:** An **ill-formed program** has syntax errors or semantic errors that can be diagnosed at compile time, and a conforming compiler must issue a diagnostic (usually a compile error).

> **Definition:** **Implementation-defined behavior** may differ between implementations (compiler, standard library, execution environment), but each implementation must document what it does.

> **Definition:** **Unspecified behavior** produces one of several results the standard allows, and the implementation need not document which one.

> **Definition:** **Erroneous behavior** is a category added in C++26: it arises from incorrect code, its result is an erroneous value, and the implementation is recommended to diagnose it and may stop execution at that point.

> **Definition:** **Undefined behavior (UB)** is the case where the standard places no restriction on the program's behavior; the compiler need not diagnose it, and the translated program need not do anything meaningful.

| Kind | What the standard says | Examples |
|:-----|:-----|:-----|
| Ill-formed | The compiler must diagnose it | Using an undeclared name, brace initialization with a narrowing conversion (Chapter 14, Section 9.3) |
| Implementation-defined | The implementation fixes the behavior and documents it | The type of `std::size_t`, the number of bits in a byte, the text of `bad_alloc::what()` |
| Unspecified | One of the allowed results, not necessarily documented | The evaluation order of `a()` and `b()` in `f(a(), b())`, whether identical string literals share an address |
| Erroneous (C++26) | The result is an erroneous value and a diagnostic is recommended | Reading the value of an uninitialized local variable |
| Undefined | No restriction at all | Out-of-bounds array access, signed integer overflow, null pointer dereference, data races |

*Table 1. Kinds of behavior the standard defines, with examples*

There is also **ill-formed, no diagnostic required**. It covers errors that cannot be diagnosed in general, such as violating the one-definition rule (ODR) across translation units, and running such a program has undefined behavior [1]. The structure in Section 4.5 of Chapter 1, where each translation unit is compiled separately, is what keeps the compiler from seeing these errors.

Reading an uninitialized local variable was undefined behavior through C++23, and the `int y;` example in Section 4.6 of Chapter 1 is such a case. C++26 turned it into erroneous behavior [1], a change that removes this category of vulnerabilities just by recompiling as C++26 [2]. Erroneous behavior is still incorrect code, though, so initialize variables where you declare them.

### 1.2 Optimization That Assumes No Undefined Behavior

Undefined behavior does not mean "a strange value comes out" but "no result is guaranteed." Because correct C++ programs contain no undefined behavior, a compiler with optimization enabled may transform code on the assumption that undefined behavior never happens [1]. The following function asks whether adding 1 to `x` makes it larger than `x`.

```cpp
#include <climits>
#include <iostream>

bool will_grow(int x) {
    return x + 1 > x;           // signed overflow when x == INT_MAX
}

int main() {
    std::cout << will_grow(5) << ' ' << will_grow(INT_MAX) << '\n';
}
```

| Build | `will_grow(5)` | `will_grow(INT_MAX)` |
|:-----|:-----|:-----|
| Apple clang 21, `-O0` | 1 | 0 |
| GCC 16, `-O0` | 1 | 1 |
| Apple clang 21, `-O2` | 1 | 1 |
| GCC 16, `-O2` | 1 | 1 |

*Table 2. Output of the same source by compiler and optimization option*

- Apple clang at `-O0` performs the addition as written. On two's complement hardware `INT_MAX + 1` becomes `INT_MIN`, so the comparison is false and it prints 0.
- With optimization on, both compilers replace `x + 1 > x` with "always true." Because they may assume that signed addition never overflows, the expression is always true, like the mathematical inequality. GCC performs this simplification even at `-O0`.
- As a result, the same source produces different values depending on the compiler and options. Neither is a compiler bug; the fault lies in the source, which wrote an expression that can overflow. This is a common reason why a program that passed its tests in a debug build behaves differently in an optimized build.

To fix it, compare before overflow can happen. Adding 1 makes `x` larger exactly when `x` is not the maximum, so writing `return x < INT_MAX;` removes the addition altogether. Arithmetic on unsigned integers (`unsigned`) is defined modulo 2ⁿ, so it wraps back to 0 past the maximum and is not undefined behavior.

> **[Computer Architecture]** In the two's complement representation covered in Computer Architecture, a 32-bit adder turns `0x7FFFFFFF + 1` into `0x80000000`, that is, -2147483648. The hardware wraps the value this way, but the C++ standard makes signed integer overflow undefined behavior, so the compiler does not assume this wrapping and may transform the expression as above.

### 1.3 Undefined Behavior Seen in Earlier Chapters

Many mistakes from the earlier chapters fall into this category. Table 3 collects them and shows which section of this chapter covers a way to prevent or find each one.

| Mistake | Example | Covered in | Prevention or detection |
|:-----|:-----|:-----|:-----|
| Using freed memory | `*p` after `delete p;` | Chapter 4, Section 4.2 | Smart pointers (Chapter 4, Section 6), Section 6.2 |
| Misusing `delete` | Double `delete`, mixing `new[]` with `delete` | Chapter 4, Section 4.4 | Smart pointers, Section 6.2 |
| Returning a reference to a local variable | `int& f() { int x; return x; }` | Chapter 5, Section 5.1 | Sections 6.1 and 6.2 |
| Out-of-range element access | `v[3]` on a `v` with three elements | Chapter 10, Section 4.2 | Section 5 |
| Using an invalidated iterator | Accessing through an old iterator after `insert` | Chapter 10, Section 11.1 | Sections 4.2 and 6.2 |
| `delete` through a non-virtual destructor | Deleting a derived object through `Base*` | Chapter 9, Section 3.1 | Virtual destructor, Section 6.1 |
| Division by zero | `x / 0` | Chapter 1, Section 4.2 | Section 6.3 |
| Dereferencing an empty `optional` | `*o` on an `o` with no value | Chapter 10, Section 8.5 | Sections 2.2 and 5.2 |
| Signed integer overflow | `INT_MAX + 1` | Section 1.2 | Section 6.3 |

*Table 3. Undefined behavior from earlier chapters and how this chapter addresses it*

These mistakes split into two groups. The first can be prevented by types: if a type shows that a value may be absent (Section 2) or fixes which types can be held (Section 3), the compiler rejects the wrong access or only checked accesses remain. The second concerns lifetimes and ranges, which types alone struggle to prevent, so they are kept in check by lifetime rules (Section 4) and found with run-time checks (Section 5) and tools (Section 6).

---

<br>

## 2. Results That May Be Absent or May Fail

### 2.1 Limits of Special Return Values

The `findIndex` in Section 8.5 of Chapter 10 returned `std::optional<int>` instead of a special value such as `-1` when it found nothing. Reporting failure through a special value has three weaknesses.

- The compiler says nothing if the caller forgets to check. Using `-1` directly as an index becomes an out-of-range access.
- The special value can collide with a normal result. The C standard library's `atoi` returns 0 for a string it cannot convert, so `atoi("0")` and `atoi("abc")` cannot be told apart by the return value. If the result does not fit in `int`, the behavior is undefined [3].
- There is no room for the reason for failure. Telling an empty string, a non-number, and an out-of-range value apart needs another channel such as a global variable or an output parameter.

Section 5.5 of Chapter 13 compared exceptions, return values and `optional`, stream state, `assert`, and `exit` as ways to report failure. This section covers two tools that make the return-value approach type-safe: `std::optional` and `std::expected`.

### 2.2 Ways to Access a `std::optional`

A `std::optional<T>` either holds one value of `T` or is empty (C++17) [4]. There are four ways to get the value out, and they differ in what happens when it is empty.

| Access | With a value | When empty |
|:-----|:-----|:-----|
| `o.has_value()`, `if (o)` | `true` | `false` |
| `o.value()` | Reference to the value | `std::bad_optional_access` exception |
| `o.value_or(d)` | Copy of the value | `d` |
| `*o`, `o->m` | Reference to the value, the member | Undefined behavior through C++23; a contract violation in C++26 if the implementation is hardened |

*Table 4. Ways to access a `std::optional` and the result when it is empty*

`*o` is an unchecked access, so use it only right after confirming with `if (o)`. If you have not checked, use `value()` or `value_or()` [5]. In a C++26 hardened implementation (Section 5.2), `*o` on an empty `optional` is handled as a contract violation instead of undefined behavior [5].

```cpp
std::optional<int> idx = findIndex(v, 99);    // from Chapter 10
if (idx)
    std::cout << v[*idx] << '\n';             // checked just above
int i = idx.value_or(-1);                      // explicit default
```

### 2.3 `std::expected`

An `optional` only reports that there is no value; it cannot carry a reason. C++23's `std::expected<T, E>` holds a value of `T` on success and an error value of `E` on failure [6]. The following function converts a string to `int` and distinguishes three reasons for failure.

```cpp
#include <charconv>
#include <expected>
#include <iostream>
#include <string_view>

enum class ParseError { empty, not_a_number, out_of_range };

std::expected<int, ParseError> parse_int(std::string_view s) {
    if (s.empty())
        return std::unexpected(ParseError::empty);
    int value = 0;
    const char* last = s.data() + s.size();
    auto [ptr, ec] = std::from_chars(s.data(), last, value);
    if (ec == std::errc::result_out_of_range)
        return std::unexpected(ParseError::out_of_range);
    if (ec != std::errc{} || ptr != last)
        return std::unexpected(ParseError::not_a_number);
    return value;                       // success: holds an int
}

const char* to_text(ParseError e) {
    switch (e) {
    case ParseError::empty:        return "empty";
    case ParseError::not_a_number: return "not a number";
    case ParseError::out_of_range: return "out of range";
    }
    return "?";
}

int main() {
    const char* inputs[] = {"42", "-7", "", "12ab", "9999999999"};
    for (std::string_view s : inputs) {
        auto r = parse_int(s);
        if (r)
            std::cout << '"' << s << "\" -> " << *r << '\n';
        else
            std::cout << '"' << s << "\" -> error: "
                      << to_text(r.error()) << '\n';
    }
    std::cout << parse_int("x").value_or(0) << '\n';
}
```

```text
"42" -> 42
"-7" -> -7
"" -> error: empty
"12ab" -> error: not a number
"9999999999" -> error: out of range
0
```

- Returning a `T`, as in `return value;`, produces a successful `expected`; returning `std::unexpected(e)` produces an `expected` holding an error. The `std::unexpected` wrapper tells success and failure apart even when `T` and `E` are the same type.
- `std::from_chars` (C++17) is locale-independent, does not allocate, and does not throw. When reading an integer it does not skip leading whitespace and does not accept a `+` sign. If it reads no digits, `ec` becomes `errc::invalid_argument`; if the value is out of range, `errc::result_out_of_range`; in both cases `value` is left unchanged [7].
- `"12ab"` is read up to `12` and `ptr` points at `a`, so `ptr != last` rejects it. Unlike `stoi("12x")` in Section 4.2 of Chapter 13, which returns 12 and stops, this checks that the whole string is a number.
- Call `r.error()` only when it holds an error. `value()` throws `std::bad_expected_access` if it holds an error, and `*r` on an error is undefined behavior [6]. The access rules are the same as for `optional` in Table 4.

> **Definition:** **`std::expected<T, E>`** is a C++23 class template that always holds exactly one of an expected value of `T` or an unexpected error value of `E`, never neither.

### 2.4 Chaining Steps That May Fail

When several steps that may fail follow one another, writing `if (!r)` after each step makes the code long. C++23 added chaining operations to `optional` and `expected` [6]. `and_then(f)` calls the next step `f`, which returns an `expected`, only on success; `transform(f)` applies `f` to the value only on success; a failure passes through both unchanged. The following example chains an age range check after the `parse_int` of Section 2.3.

```cpp
std::expected<int, ParseError> check_age(int n) {
    if (n < 0 || n > 150)
        return std::unexpected(ParseError::out_of_range);
    return n;
}

int main() {
    for (std::string_view s : {"20", "200", "abc"}) {
        auto r = parse_int(s)
                     .and_then(check_age)
                     .transform([](int n) { return n + 1; });
        if (r)
            std::cout << s << ": next year " << *r << '\n';
        else
            std::cout << s << ": error "
                      << static_cast<int>(r.error()) << '\n';
    }
}
```

```text
20: next year 21
200: error 2
abc: error 1
```

`"200"` passes `parse_int` but becomes `out_of_range` (enumerator value 2) in `check_age`, while `"abc"` becomes `not_a_number` (1) at the first step and skips the other two. There are also `transform_error`, which changes the error, and `or_else`, which is called only on failure [6].

### 2.5 Comparing Ways to Report Failure

| Method | Reason for failure | If the check is forgotten | Good fit |
|:-----|:-----|:-----|:-----|
| Special return value (`-1`, `nullptr`) | Cannot carry it | The wrong value is used as is | Interfaces shared with C |
| `std::optional<T>` | Cannot carry it | `value()` throws, `*o` is undefined behavior | Results where absence is normal, such as a search |
| `std::expected<T, E>` | Carried in `E` | `value()` throws, `*r` is undefined behavior | Frequent failures that need a reason, such as input validation |
| Exception (Chapter 13) | Carried in the exception object | `terminate` if not caught | Constructor failures, rare failures that must cross several call levels |

*Table 5. Comparison of ways to report failure*

> **Key Point:** If a failure is a normal outcome the caller is expected to handle, show it in the return type (`optional`, `expected`); if it is rare and cannot be handled on the spot, use an exception. Either way, use the unchecked accesses (`*o`, `*r`) only right after a check.

---

<br>

## 3. `std::variant` for One of a Fixed Set of Types

### 3.1 The Danger of `union`

The `union` inherited from C lets several members share the same memory, with only one member active at a time. Reading a member other than the one most recently written is undefined behavior. Many compilers allow it as a non-standard extension, but standard C++ does not guarantee it [8].

```cpp
union Number {
    int i;
    float f;
};

Number n;
n.f = 1.5f;            // f is now the active member
int bits = n.i;        // reads the inactive member: undefined
```

A `union` does not remember which member is active, so the programmer must keep a separate tag variable and always update it correctly. If a member has a constructor and destructor, like `std::string`, construction and destruction must also be called by hand. The standard library's `std::variant` can replace many uses of unions and union-like classes [8].

### 3.2 `std::variant` and `std::visit`

A `std::variant<T1, T2, ...>` (C++17) holds a value of exactly one of the listed types and records which type it currently holds. The held value is nested inside the `variant` object, and a `variant` does not allocate additional dynamic memory [9].

```cpp
#include <iostream>
#include <numbers>
#include <variant>
#include <vector>

struct Circle { double r; };
struct Rect   { double w, h; };
using Shape = std::variant<Circle, Rect>;

template <class... Fs>
struct overloaded : Fs... { using Fs::operator()...; };

double area(const Shape& s) {
    return std::visit(overloaded{
        [](const Circle& c) { return std::numbers::pi * c.r * c.r; },
        [](const Rect& r)   { return r.w * r.h; },
    }, s);
}

int main() {
    std::vector<Shape> shapes = {Circle{1.0}, Rect{2.0, 3.0}};
    for (const Shape& s : shapes)
        std::cout << s.index() << ' ' << area(s) << '\n';

    Shape s = Rect{4.0, 5.0};
    if (const Rect* p = std::get_if<Rect>(&s))
        std::cout << "rect " << p->w << 'x' << p->h << '\n';
    try {
        std::cout << std::get<Circle>(s).r;   // s holds a Rect
    } catch (const std::bad_variant_access&) {
        std::cout << "bad_variant_access\n";
    }
}
```

```text
0 3.14159
1 6
rect 4x5
bad_variant_access
```

- `s.index()` returns the position (from 0) of the type currently held: 0 for `Circle`, 1 for `Rect`.
- `std::visit(f, s)` calls the `operator()` of `f` that matches the type held by `s`. `overloaded` is a short template that inherits from several lambdas and gathers their `operator()`s into overloads of one class (multiple inheritance from Chapter 8, function objects from Section 8.1 of Chapter 14). This form needs C++20; C++17 requires one more line, a deduction guide.
- The constant `std::numbers::pi` is in the C++20 header `<numbers>`.

### 3.3 Checked Access and Detecting a Forgotten Case

| Access | Holding that type | Holding another type |
|:-----|:-----|:-----|
| `std::holds_alternative<T>(v)` | `true` | `false` |
| `std::get<T>(v)` | Reference to the value | `std::bad_variant_access` exception |
| `std::get_if<T>(&v)` | Pointer to the value | `nullptr` |
| `std::visit(f, v)` | Calls the `f` matching the held type | (not applicable) |

*Table 6. Ways to access a `std::variant`*

Accessing a `variant` offers no way to read another member unchecked, as a `union` does. Moreover, if the visitor passed to `visit` cannot handle some type, compilation fails. Deleting the lambda that handles `Rect` from `area` in Section 3.2 makes Apple clang reject the code as follows.

```text
error: static assertion failed due to requirement 'is_invocable_v<overloaded<(lambda at missing.cpp:15:9)>, const Rect &>': `std::visit` requires the visitor to be exhaustive.
```

If a new shape `Triangle` is added to `Shape`, every `visit` call that does not handle it becomes a compile error, so the compiler points out every place that needs fixing.

### 3.4 Comparison with Virtual Functions

The same problem can be solved as in Chapter 9, with a `Shape` base class and a virtual function `area()`. The two approaches are opposite in what they make easy to change.

| Criterion | Virtual functions (Chapter 9) | `std::variant` |
|:-----|:-----|:-----|
| Set of types | Open. Add derived classes without changing existing code | Closed. List every type in the declaration |
| Adding an operation | Add a virtual function to the base class and change every derived class | Write one new visitor function |
| Detecting a forgotten case | A class that does not override a pure virtual function cannot be instantiated (Chapter 9, Section 4.1) | Compile error if the visitor misses even one type |
| Storing objects | Usually handled through pointers and dynamic allocation | Stored by value, no dynamic allocation |

*Table 7. Comparison of virtual functions and `std::variant`*

> **Key Point:** When the set of types is fixed and operations keep growing, `variant` fits; when types keep growing and the operations are fixed, virtual functions fit. Either way, the type, not the programmer's memory, records "what is held now."

---

<br>

## 4. Lifetimes of Non-Owning Views

### 4.1 `std::string_view`

Passing a string literal to a `const std::string&` parameter creates a temporary `std::string` and copies the characters. C++17's `std::string_view` is an object holding only the start address and length of a character array, and it accepts a `std::string`, a string literal, or a `char` array in the same way without copying [10].

> **Definition:** A **view** is an object that refers to contiguous elements owned by another object without copying them, and it does not extend their lifetime.

Because a view does not own its elements, the programmer is responsible for making sure the view does not outlive the array it refers to [10]. The danger of views is the dangling pointer problem of Section 4.2 of Chapter 4, arising without any pointer syntax.

```cpp
std::string_view first_word(std::string_view s) {
    return s.substr(0, s.find(' '));    // a view into s's characters
}
```

`first_word` returns a new view of part of the view it received. Unlike `std::string`'s `substr`, this `substr` copies no characters, so it is fast, but the return value is usable only while the original string is alive.

### 4.2 `std::span`

C++20's `std::span<T>` is a view of contiguous elements of `T`, and it accepts arrays, `std::vector`, and `std::array` in the same way [11]. Taking a `span<const int>` only reads the elements.

```cpp
int sum(std::span<const int> xs) {
    int total = 0;
    for (int x : xs)
        total += x;
    return total;
}

int a[] = {1, 2, 3};
std::vector<int> v = {4, 5};
sum(a);                         // 6, from a built-in array
sum(v);                         // 9, from a vector
```

- There are static extents that put the element count in the type (`span<int, 3>`) and dynamic extents fixed at run time (`span<int>`) [11].
- `span` replaces the C style `f(int* p, int n)` that passes a pointer and a length separately, removing the mistake of passing a wrong length.
- The elements a `span` refers to are invalidated under the same conditions as iterators of the source container. Just as `vector`'s `insert` invalidated iterators in Section 11.1 of Chapter 10, a reallocation also invalidates a `span` created before it [11].

### 4.3 Two Cases of Dangling Views

The following program causes a dangling `string_view` when run without arguments and a dangling `span` when run with one argument.

```cpp
#include <iostream>
#include <span>
#include <string>
#include <string_view>
#include <vector>

std::string_view first_word(std::string_view s) {
    return s.substr(0, s.find(' '));    // a view into s's characters
}

std::string make_title() {
    return "Object-Oriented Programming in Modern C++";
}

int main(int argc, char**) {
    if (argc == 1) {
        // Case 1: a view of a temporary string
        std::string_view w = first_word(make_title());
        std::cout << w << '\n';
    } else {
        // Case 2: a span kept across push_back
        std::vector<int> v = {1, 2, 3};
        std::span<int> s = v;
        v.push_back(4);                  // may move the elements
        std::cout << s[0] << '\n';
    }
}
```

- **Case 1:** The temporary `std::string` returned by `make_title()` is destroyed at the end of the expression on line 18. `w` refers to that string's characters, so line 19 reads freed memory. This string is long enough to keep its characters on the heap, so the read is of freed heap memory.
- **Case 2:** If the capacity of `v` is 3, `push_back(4)` allocates a larger array, moves the elements, and frees the old array. `s` still refers to the old array, so `s[0]` on line 25 reads freed memory.

Compiled with Apple clang 21 at `-O0` and run without a sanitizer, case 1 printed unreadable characters and exited normally. Because this is undefined behavior, it could just as well print the right value by chance. Run under the AddressSanitizer of Section 6.2, both cases stop with `heap-use-after-free`. The report for case 1 is as follows (addresses shortened).

```text
==86780==ERROR: AddressSanitizer: heap-use-after-free on address 0x...
READ of size 15 at 0x... thread T0
    #8 0x... in main dangling.cpp:19
freed by thread T0 here:
    #7 0x... in main dangling.cpp:18
previously allocated by thread T0 here:
    #9 0x... in make_title() dangling.cpp:12
```

The report gives where the memory was read (line 19), freed (line 18), and allocated (line 12). The 15 bytes read are the length of `"Object-Oriented"`. Neither Apple clang 21 nor GCC 16 warned about these two cases, even with `-Wall -Wextra`.

### 4.4 Rules for Using Views Safely

```cpp
std::string title = make_title();        // owner lives on
std::string_view w = first_word(title);  // view of a live string

v.push_back(4);
std::span<int> s = v;       // made after the last change to v
```

- **Use views for parameters.** The caller's arguments stay alive while the function runs, so replacing a read-only `const std::string&` parameter with `std::string_view`, and `const std::vector<T>&` with `std::span<const T>`, is the safest use.
- **When returning or storing a view, reason about the source's lifetime.** A function that returns a view should state, in a comment or its name, whose lifetime the result is tied to, and it should not be called with a temporary. A string an object must hold for a long time should be owned as a `std::string`.
- **Recreate a view after changing its source.** After `push_back`, `insert`, or `resize`, which may reallocate, discard any `span`, iterator, or pointer created before (Chapter 10, Section 11.1).
- **Do not change a `std::string` after storing a `string_view` of it.** If the string grows, reallocation invalidates the view.

> **Caution:** Initializing a view with a temporary `std::string`, as in `std::string_view sv = std::string("temp");`, leaves it dangling the moment the statement ends. Apple clang 21 gives a `-Wdangling-gsl` warning in such an obvious case, but it gave none once the view passed through a function, as in Section 4.3 (Section 6.1).

---

<br>

## 5. Bounds Checking and Standard Library Hardening

### 5.1 `at()` and `operator[]`

As seen in Section 4.2 of Chapter 10, `vector`'s `v[i]` does not check the range, while `v.at(i)` throws `std::out_of_range` when the index is out of range. `span` had only `operator[]` in C++20; `at()` was added in C++26 [11].

```cpp
#include <iostream>
#include <stdexcept>
#include <vector>

int main() {
    std::vector<int> v = {10, 20, 30};
    try {
        std::cout << v.at(3) << '\n';   // checked: throws
    } catch (const std::out_of_range&) {
        std::cout << "out_of_range\n";
    }
    std::cout << v[3] << '\n';          // unchecked: undefined
}
```

Compiled with Apple clang 21 without extra options and run, it printed `out_of_range` followed by `0`, the value that happened to be in memory past the array, and exited normally. The fault in `v[3]` does not show in the output.

### 5.2 Standard Library Hardening Modes

You can turn on range checks for `operator[]` without changing every access to `at()`. Standard library implementations provide ways to enable precondition checks through macros set at compile time.

> **Definition:** A **hardened implementation** is a standard library implementation that checks the preconditions of library functions (an index in range, a non-empty `optional`, and so on) at run time and stops the program when one is violated, instead of proceeding into undefined behavior.

libc++, LLVM's standard library, selects one of four modes with the `_LIBCPP_HARDENING_MODE` macro [12].

| Mode | Checks | On failure | Use |
|:-----|:-----|:-----|:-----|
| `NONE` | None | (not applicable) | Default value in the libc++ documentation |
| `FAST` | Low-cost, security-critical checks (such as range checks on element access) | Traps immediately | Production programs |
| `EXTENSIVE` | `FAST` plus checks for undefined behavior | Traps immediately | Production programs |
| `DEBUG` | Every check, including heuristic ones | Prints a message and terminates | Development and testing (not for production) |

*Table 8. libc++ hardening modes*

A mode is selected like `-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_FAST`. The default in the libc++ documentation is `NONE`, but whoever distributes the compiler may choose a different default [12]. Compiling the program of Section 5.1 in `DEBUG` mode and running it gives the following (path shortened).

```text
out_of_range
.../__vector/vector.h:414: libc++ Hardening assertion __n < size() failed: vector[] index out of bounds
```

In `FAST` mode the program stopped with a trap and no message, and the shell showed exit status 133 (signal 5, `SIGTRAP`). GCC's standard library libstdc++ enables precondition checks, such as checks on string indexing and null checks on smart pointer dereferences, with the `_GLIBCXX_ASSERTIONS` macro [13]. Compiling the same program with GCC 16 and `-D_GLIBCXX_ASSERTIONS` prints `Assertion '__n < this->size()' failed.` and aborts. According to the libstdc++ documentation, the macro is defined by default when compiling without optimization and undefined when optimizing [13], and indeed GCC 16 checked even a program compiled with no options and did not check at `-O2`.

C++26 standardized such checks. The hardened standard library guarantees cross-platform bounds safety for many commonly used bounded operations on standard types such as `vector`, `span`, and `string` [2]. As with `*o` on an `optional` in Table 4, violating a precondition in a hardened implementation is a contract violation [5].

> **Caution:** Hardening modes are checks inside the standard library. They do not check `a[3]` on a built-in array, raw pointer arithmetic, or access to freed memory, so find those mistakes with the AddressSanitizer of Section 6.2.

---

<br>

## 6. Tools That Find Errors

### 6.1 Compiler Warnings

The cheapest tool is the warning options of Section 4.6 of Chapter 1. Apple clang warns about obvious dangling like the one in the caution box of Section 4.4.

```cpp
#include <string>
#include <string_view>

std::string make_title() {
    return "Object-Oriented Programming in Modern C++";
}

std::string_view local_view() {
    std::string s = make_title();
    return s;                           // view of a local variable
}

int main() {
    std::string_view w = make_title();  // view of a temporary
    return static_cast<int>(w.size() + local_view().size());
}
```

```text
warn.cpp:10:12: warning: address of stack memory associated with local variable 's' returned [-Wreturn-stack-address]
warn.cpp:14:26: warning: object backing the pointer will be destroyed at the end of the full-expression [-Wdangling-gsl]
```

Compiling the same file with GCC 16 and `-Wall -Wextra` gave no warnings. Neither compiler warned, even with `-Wall -Wextra`, about code that deletes an object of a class with a non-virtual destructor through a base class pointer, as in Section 3.1 of Chapter 9. Only when the base class has at least one virtual function do Apple clang (`-Wdelete-non-abstract-non-virtual-dtor`) and GCC (`-Wdelete-non-virtual-dtor`) warn under `-Wall`. Which mistakes get warnings differs by compiler, version, and the shape of the code, so the absence of warnings is no evidence that there are no errors. Turning on warnings is only the start; errors that warnings miss are found with the tools below.

### 6.2 AddressSanitizer

> **Definition:** A **sanitizer** is a tool in which the compiler inserts checking code into the program so that, at the moment a particular kind of error happens during execution, its location and cause are reported.

AddressSanitizer (ASan), used in Section 4.4 of Chapter 4 and Section 5.5 of Chapter 5, is a sanitizer that finds memory errors. According to the Clang documentation it finds the following errors and typically slows a program down by about 2x [14].

- Out-of-bounds accesses to heap, stack, and globals
- Use of freed memory (use-after-free)
- Use of a returned function's local variables (use-after-return) and of locals past their scope (use-after-scope)
- Double free and invalid free
- Memory leaks (experimental)

```text
$ clang++ -std=c++20 -g -O1 -fno-omit-frame-pointer \
      -fsanitize=address dangling.cpp -o dangling
$ ./dangling
```

`-fsanitize=address` turns ASan on. `-O1` or higher gives reasonable performance and `-fno-omit-frame-pointer` gives better stack traces [14], and `-g` puts source file names and line numbers in the report. Leak detection is on by default on Linux and is enabled on macOS with `ASAN_OPTIONS=detect_leaks=1` [14]. Other checks, like the `alloc_dealloc_mismatch=1` of Section 4.4 of Chapter 4, are also controlled through `ASAN_OPTIONS`.

### 6.3 UndefinedBehaviorSanitizer

UndefinedBehaviorSanitizer (UBSan) is a fast sanitizer that finds undefined behavior and is enabled with `-fsanitize=undefined` [15]. This group includes checks such as signed integer overflow, null pointers, alignment, shifts, array bounds (`bounds`), reaching the end of a value-returning function (`return`), unreachable code (`unreachable`), and overflow in floating-point to integer conversion. Running the program of Section 1.2 under UBSan gives the following.

```text
$ clang++ -std=c++20 -O2 -fsanitize=undefined overflow.cpp -o overflow
$ ./overflow
overflow.cpp:5:14: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior overflow.cpp:5:14
1 0
```

- A report begins with `runtime error:` and gives the file, line, and column. Line 5, column 14 is `x + 1`.
- For most checks UBSan reports and continues execution, which is why the last line of output still appears. With `-fno-sanitize-recover=...` it terminates the program after the report [15].
- Unsigned integer overflow (`unsigned-integer-overflow`) is not in this group. It is not undefined behavior, but because it is often unintended it can be enabled separately [15].

ASan and UBSan can be enabled together with `-fsanitize=address,undefined`, and builds that run tests often use both (Chapter 16, Section 4.6).

### 6.4 Static Analysis

Sanitizers find errors only on the paths that run. Static analysis examines the source without running the program.

> **Definition:** **Static analysis** finds places likely to be errors by analyzing source code or an intermediate representation without running the program.

The Clang Static Analyzer is a source code analysis tool that finds bugs in C, C++, and Objective-C programs; based on symbolic execution, it distinguishes paths and analyzes across function boundaries [16]. The following function reads freed memory only when `early` is true.

```cpp
int read_after_free(bool early) {
    int* p = new int(7);
    if (early)
        delete p;
    int value = *p;                     // freed when early is true
    if (!early)
        delete p;
    return value;
}
```

```text
$ clang++ -std=c++20 -Wall -Wextra -c analyze.cpp
$ clang++ -std=c++20 --analyze analyze.cpp
analyze.cpp:5:17: warning: Use of memory after it is freed [cplusplus.NewDelete]
```

`-Wall -Wextra` gave no warning at all, but the analyzer followed the path where `early` is true and found the use after free on line 5. If the tests call only `read_after_free(false)`, ASan does not see this error either. clang-tidy is a Clang-based linter that provides groups of checks such as `bugprone-`, which finds error-prone code patterns, `cppcoreguidelines-`, which checks rules from the C++ Core Guidelines, `modernize-`, which encourages newer language idioms, and `clang-analyzer-`, which runs the Clang Static Analyzer checks [17]. Because clang-tidy needs the compile options of each file, it reads the `compile_commands.json` of Section 3.5 of Chapter 16 [17].

### 6.5 Choosing Tools and Their Limits

| Tool | Errors found | When | Cost |
|:-----|:-----|:-----|:-----|
| Compiler warnings | Obvious mistakes | At compile time | Almost none |
| Static analysis | Including errors on paths not executed | At compile time | Analysis time, false alarms |
| Hardening modes | Standard library precondition violations | At run time | Small (`FAST`) |
| AddressSanitizer | Out-of-bounds access, use after free, double free, leaks | At run time | Typically 2x slower |
| UndefinedBehaviorSanitizer | Overflow, null, shifts, and other undefined behavior | At run time | Small |
| ThreadSanitizer | Data races | At run time | Typically 5-15x slower |

*Table 9. Comparison of tools that find errors*

ThreadSanitizer (TSan) finds data races, where several threads access the same memory without synchronization, and is enabled with `-fsanitize=thread`. It typically slows a program down 5-15x and uses 5-10x more memory [18]. Apple clang 21 refuses to compile when `-fsanitize=address` and `-fsanitize=thread` are given together, so TSan is built and run separately.

These tools share common limits.

- **Run-time tools see only the paths that run.** ASan, UBSan, TSan, and hardening modes report only errors that occur in that run. No report only means the error did not show up for the inputs tested. The tools are useful only when tests exercise boundary values and error paths (Chapter 16, Section 4.5).
- **Static analysis can be wrong.** It sometimes reports errors on paths that never happen, and it misses errors outside its analysis.
- **No tool replaces design.** Types that make wrong code hard to write, like the smart pointers of Section 6 of Chapter 4 and the `optional`, `expected`, and `variant` of this chapter, come first; tools are a net that catches the mistakes left over.

> **Key Point:** Prevent with types the mistakes that types can prevent (Sections 2-3), keep lifetimes right by rules (Section 4), and find the remaining mistakes with warnings, static analysis, hardening modes, and tests run under sanitizers (Sections 5-6).

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| If a program with undefined behavior gives the intended result at `-O0`, it gives the same result at `-O2`. | **F.** Optimization transforms code on the assumption that there is no undefined behavior, so `will_grow(INT_MAX)` in Section 1.2 gave 0 or 1 depending on the options. |
| Unsigned integer addition that exceeds the maximum is undefined behavior. | **F.** Unsigned arithmetic is defined modulo 2ⁿ, which is also why it is not in UBSan's `undefined` group (Sections 1.2 and 6.3). |
| Calling `value()` on a `std::expected<int, E>` that holds an error is undefined behavior. | **F.** `value()` throws `std::bad_expected_access`; the undefined behavior is the unchecked `*r` (Section 2.3). |
| `std::get<T>(v)` returns `nullptr` if `v` does not hold a `T`. | **F.** `std::get` throws `std::bad_variant_access`; returning `nullptr` is what `std::get_if` does (Section 3.3). |
| If the visitor of `std::visit` does not handle one of the `variant`'s types, compilation fails. | **T.** The visitor must be callable for every type, so the compiler rejects it if any type is missing (Section 3.3). |
| A `std::string_view` copies the string it refers to, so it remains usable after the source disappears. | **F.** A view holds only a start address and a length and does not own the elements, so using it longer than the source leaves it dangling (Section 4.1). |
| A `span` created before a `push_back` on a `vector` is always still valid afterward. | **F.** If reallocation happens, the elements move to a new array and a `span` referring to the old array becomes invalid (Sections 4.2 and 4.3). |
| If tests run under AddressSanitizer report no error, the program has no memory errors. | **F.** Sanitizers report only errors on the paths that run, so they miss a path such as `read_after_free(true)` in Section 6.4 if the tests never take it (Section 6.5). |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Kinds of behavior | The standard distinguishes ill-formed (diagnosis required), implementation-defined (documented), unspecified (one of the allowed results), erroneous (C++26, diagnosis recommended), and undefined (no restriction). |
| Undefined behavior and optimization | Compilers assume there is no undefined behavior, so the same source can give different results depending on compiler and optimization options. |
| Erroneous behavior | From C++26, reading an uninitialized local variable is not undefined behavior but erroneous behavior for which a diagnosis is recommended. |
| Limits of special return values | The compiler says nothing if the check is forgotten, the value can collide with normal values, and it cannot carry the reason for failure. |
| `std::optional` | Puts the presence or absence of a value in the type; `value()` throws, `value_or()` gives a default, and `*o` is used only after a check. |
| `std::expected` | Holds either the expected value or an error value to return the reason for failure, and an error is created with `std::unexpected`. |
| `std::from_chars` | Accepts no whitespace or `+`, throws nothing, and reports failure and the read position through `ec` and `ptr`. |
| Chaining operations | `and_then` and `transform` run the next step only on success and pass a failure through unchanged. |
| The danger of `union` | It does not record the active member, and reading a member other than the one most recently written is undefined behavior. |
| `std::variant` | Holds one of a fixed set of types, records which one it holds, and does no dynamic allocation. |
| `std::visit` | Calls the function matching the held type and fails to compile if some type is not handled. |
| Virtual functions and `variant` | When types grow, virtual functions need fewer changes; when operations grow, `variant` does. |
| Views | `string_view` and `span` do not own their elements, so they dangle if they outlive the source. |
| Rules for views | Use them for parameters, reason about the source's lifetime when returning or storing them, and recreate them after changing the source. |
| Bounds checking | `at()` checks the range and throws, while `operator[]` does not check. |
| Hardening modes | libc++'s `_LIBCPP_HARDENING_MODE` and libstdc++'s `_GLIBCXX_ASSERTIONS` check standard library preconditions at run time, and C++26 standardized this as hardened implementations. |
| Sanitizers | ASan reports memory errors, UBSan undefined behavior, and TSan data races, all at run time. |
| Static analysis | The Clang Static Analyzer and clang-tidy also find errors on paths not executed, but can raise false alarms. |
| Limits of tools | Run-time tools see only the paths that run, so tests must exercise boundary values and error paths. |

---

<br>

## Self-Check Questions

1. **Kinds of behavior:** Classify each of the following by the kinds in Table 1. (a) The value of `sizeof(long)`, (b) which of `g` and `h` is called first in `f(g(), h())`, (c) `int a[3]; a[3] = 1;`, (d) the second statement of `int x; int y = x;` in C++26, (e) `int m = INT_MIN; m - 1`, (f) `unsigned u = 0; u - 1`

   <details>
   <summary>Answer</summary>

   (a) is implementation-defined: the implementation fixes and documents the sizes of integer types. (b) is unspecified: the standard does not fix the evaluation order of function arguments. (c) is an out-of-bounds access, so it is undefined behavior. (d) is erroneous behavior in C++26. (e) is signed integer overflow, so it is undefined behavior. (f) is unsigned arithmetic, so it is defined, and the result is `UINT_MAX`.

   </details>

2. **Optimization and overflow:** The following function was written to check whether `x` is the maximum value of `int`. Explain what result it may give with optimization enabled, and fix it.

   ```cpp
   bool is_max(int x) { return x + 1 < x; }
   ```

   <details>
   <summary>Answer</summary>

   The compiler may assume that signed addition does not overflow, so it may replace `x + 1 < x` with "always false." Then `is_max(INT_MAX)` also returns `false`. Write `return x == INT_MAX;` without the addition.

   </details>

3. **Results of `parse_int`:** What does the `parse_int` of Section 2.3 return for `"007"`, `"-0"`, `"1e3"`, `"-2147483649"`, and `"+5"`?

   <details>
   <summary>Answer</summary>

   `"007"` accepts the leading zeros and gives 7, and `"-0"` gives 0. `"1e3"` is read only up to `1` and `ptr` points at `e`, so it is `not_a_number`. `"-2147483649"` is below the minimum of `int`, so it is `out_of_range`. `"+5"` is `not_a_number` because `from_chars` does not accept a `+` sign and reads no digits.

   </details>

4. **Accessing an `optional`:** For `std::optional<int> o;` (empty), state what happens with `o.value()`, `o.value_or(5)`, and `*o`.

   <details>
   <summary>Answer</summary>

   `o.value()` throws `std::bad_optional_access`. `o.value_or(5)` returns 5. `*o` is undefined behavior through C++23 and, in C++26, is handled as a contract violation if the implementation is hardened. In an implementation that is not hardened it is still undefined behavior.

   </details>

5. **Accessing a `variant`:** Given `std::variant<int, std::string> v = std::string("hi");`, give the results of `v.index()`, `std::get_if<int>(&v)`, and `std::get<int>(v)`.

   <details>
   <summary>Answer</summary>

   `v` holds the second type, `std::string`, so `v.index()` is 1. `std::get_if<int>(&v)` returns `nullptr` because it does not hold an `int`. `std::get<int>(v)` throws `std::bad_variant_access`.

   </details>

6. **A view stored as a member:** What does `lg.log("started");` print in the following code? Explain the problem and fix it.

   ```cpp
   class Logger {
   public:
       explicit Logger(std::string_view name) : name_(name) {}
       void log(std::string_view msg) const {
           std::cout << name_ << ": " << msg << '\n';
       }
   private:
       std::string_view name_;
   };

   Logger make_logger() {
       std::string name = "network-connection-manager";
       return Logger(name);
   }

   Logger lg = make_logger();
   lg.log("started");
   ```

   <details>
   <summary>Answer</summary>

   `name_` refers to the characters of `make_logger`'s local variable `name`, which is destroyed when `make_logger` ends. So `log` reads freed memory, which is undefined behavior, and the output is not guaranteed. Run under AddressSanitizer, a `heap-use-after-free` is reported in `Logger::log`. Since the object must hold the name for a long time, change the member to `std::string name_;` so that it owns the string. The constructor parameter can stay `std::string_view`.

   </details>

7. **A returned `span`:** Explain the problem with the following function and fix it.

   ```cpp
   std::span<const int> first_two(std::vector<int> v) {
       return std::span<const int>(v).first(2);
   }
   ```

   <details>
   <summary>Answer</summary>

   `v` is a by-value parameter, the function's own copy of the caller's `vector`, and it is destroyed at the latest when the calling expression ends. The returned `span` refers to the elements of the destroyed copy, so a caller that uses it reads freed memory. Changing the parameter to `const std::vector<int>& v` or `std::span<const int> v` makes the returned `span` refer to the caller's `vector`, so it can be used while that `vector` is alive and unchanged.

   </details>

8. **Choosing a tool:** For each situation, choose the tool to use first. (a) You suspect two threads increment the same counter without a lock. (b) You want to check whether an `int` running sum in a loop overflows. (c) You want to find whether there is a use after free on an error-handling path that the tests never take. (d) You want to check `vector` index ranges at low cost in a production program.

   <details>
   <summary>Answer</summary>

   (a) is a data race, so ThreadSanitizer. (b) is signed integer overflow, so UndefinedBehaviorSanitizer. (c) is a path that never runs, so sanitizers cannot find it; use static analysis such as the Clang Static Analyzer. (d) calls for a standard library hardening mode such as libc++'s `FAST` mode or libstdc++'s `_GLIBCXX_ASSERTIONS`.

   </details>

---

<br>

## References

1. cppreference.com, "Undefined behavior." https://en.cppreference.com/w/cpp/language/ub.html
2. H. Sutter, "C++26 is done! Trip report: March 2026 ISO C++ standards meeting (London Croydon, UK)," herbsutter.com, Mar. 29, 2026. https://herbsutter.com/2026/03/29/c26-is-done-trip-report-march-2026-iso-c-standards-meeting-london-croydon-uk/
3. cppreference.com, "std::atoi, std::atol, std::atoll." https://en.cppreference.com/w/cpp/string/byte/atoi.html
4. cppreference.com, "std::optional." https://en.cppreference.com/w/cpp/utility/optional.html
5. cppreference.com, "std::optional\<T\>::operator->, std::optional\<T\>::operator*." https://en.cppreference.com/w/cpp/utility/optional/operator*.html
6. cppreference.com, "std::expected." https://en.cppreference.com/w/cpp/utility/expected.html
7. cppreference.com, "std::from_chars." https://en.cppreference.com/w/cpp/utility/from_chars.html
8. cppreference.com, "Union declaration." https://en.cppreference.com/w/cpp/language/union.html
9. cppreference.com, "std::variant." https://en.cppreference.com/w/cpp/utility/variant.html
10. cppreference.com, "std::basic_string_view." https://en.cppreference.com/w/cpp/string/basic_string_view.html
11. cppreference.com, "std::span." https://en.cppreference.com/w/cpp/container/span.html
12. LLVM Project, "Hardening Modes," *libc++ documentation*. https://libcxx.llvm.org/Hardening.html
13. GNU Project, "Macros," *The GNU C++ Library Manual*. https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_macros.html
14. LLVM Project, "AddressSanitizer," *Clang documentation*. https://clang.llvm.org/docs/AddressSanitizer.html
15. LLVM Project, "UndefinedBehaviorSanitizer," *Clang documentation*. https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html
16. LLVM Project, "Clang Static Analyzer," *Clang documentation*. https://clang.llvm.org/docs/ClangStaticAnalyzer.html
17. LLVM Project, "Clang-Tidy," *Extra Clang Tools documentation*. https://clang.llvm.org/extra/clang-tidy/
18. LLVM Project, "ThreadSanitizer," *Clang documentation*. https://clang.llvm.org/docs/ThreadSanitizer.html
