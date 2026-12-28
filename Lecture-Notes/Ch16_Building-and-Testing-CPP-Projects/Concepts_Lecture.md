# Chapter 16 — Building and Testing C++ Projects

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-29

> **Learning Objectives:**
> 1. Explain the problems of building a multi-file project by typing commands directly, and state what a build system does instead
> 2. Define library and executable targets with CMake and explain how usage requirements propagate according to `PUBLIC` and `PRIVATE`
> 3. Specify build types, compiler-specific options, sanitizer builds, and external libraries in CMake, and configure and build in a build directory outside the source tree
> 4. Write unit tests for functions and classes with GoogleTest, run them with CTest, and read the failure reports
> 5. Choose test cases that include boundary values and error paths, and use tests run under sanitizers to find errors the tests alone miss

---

## Table of Contents

- [1. Why a Build System Is Needed](#1-why-a-build-system-is-needed)
  - [1.1 Limits of Building by Hand](#11-limits-of-building-by-hand)
  - [1.2 Build Systems and CMake](#12-build-systems-and-cmake)
- [2. Defining a Project with CMake](#2-defining-a-project-with-cmake)
  - [2.1 Structure of the Example Project](#21-structure-of-the-example-project)
  - [2.2 `CMakeLists.txt` and Targets](#22-cmakeliststxt-and-targets)
  - [2.3 Usage Requirements, `PUBLIC`, and `PRIVATE`](#23-usage-requirements-public-and-private)
  - [2.4 Configuring and Building](#24-configuring-and-building)
  - [2.5 Incremental Builds](#25-incremental-builds)
- [3. Build Settings](#3-build-settings)
  - [3.1 Build Types](#31-build-types)
  - [3.2 Compiler-Specific Options](#32-compiler-specific-options)
  - [3.3 Project Options and Sanitizer Builds](#33-project-options-and-sanitizer-builds)
  - [3.4 Fetching External Libraries](#34-fetching-external-libraries)
  - [3.5 `compile_commands.json`](#35-compile_commandsjson)
- [4. Unit Testing](#4-unit-testing)
  - [4.1 Unit Tests and Regression Tests](#41-unit-tests-and-regression-tests)
  - [4.2 Tests Without a Framework and CTest](#42-tests-without-a-framework-and-ctest)
  - [4.3 GoogleTest Basics](#43-googletest-basics)
  - [4.4 Running Tests and Reading Failure Reports](#44-running-tests-and-reading-failure-reports)
  - [4.5 Choosing Test Cases](#45-choosing-test-cases)
  - [4.6 Tests Under Sanitizers](#46-tests-under-sanitizers)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Why a Build System Is Needed

### 1.1 Limits of Building by Hand

Section 4.4 of Chapter 1 compiled source files one by one into object files with `-c` and then linked them. Building the example project of Section 2.1 the same way takes the following commands.

```text
$ c++ -std=c++23 -Wall -Wextra -Iinclude -c src/parse.cpp -o parse.o
$ c++ -std=c++23 -Wall -Wextra -Iinclude -c src/bounded_stack.cpp \
      -o bounded_stack.o
$ c++ -std=c++23 -Iinclude -c app/main.cpp -o main.o
$ c++ main.o parse.o bounded_stack.o -o sum
```

With three files you can remember these commands, but once there are dozens of files the following problems appear.

- **What to recompile:** Changing one header requires recompiling every source file that includes it (translation units, Chapter 1, Section 4.5). Tracking by hand which source includes which header is error-prone, and missing one mixes in object files compiled against old declarations. Recompiling everything every time, on the other hand, wastes time.
- **Consistent options:** The standard version, warnings, optimization, and include paths must be the same in every command. The third command above lacks the warning options, and such differences are easy to miss.
- **Different environments:** Building the same project with MSVC on Windows, Clang on macOS, and GCC on Linux starts with different option names.
- **External libraries:** Downloading and building a library such as a test framework, and matching its include paths and link options, is extra work.

### 1.2 Build Systems and CMake

> **Definition:** A **buildsystem** describes how to build a project's executables and libraries from its source code; a build tool reads it and runs the necessary compile and link commands.

Build tools such as Make and Ninja read rules of the form "this file is made from those files by this command" and rebuild only the files that depend on changed inputs. CMake does not have you write such rule files directly; from a `CMakeLists.txt` that describes the project, it generates a buildsystem suited to each user's environment [1]. The part responsible for this is called a generator, and a generator writes the input files for a native build system such as Makefiles, Ninja, Visual Studio, or Xcode [2]. Which generators are available depends on the platform, and `cmake --help` lists them [2].

```mermaid
flowchart LR
    CL["CMakeLists.txt"] --> CM["cmake (configure, generate)"]
    CM --> NB["build.ninja"]
    NB --> NJ["ninja"]
    NJ --> CC["c++ -c ... (compile)"]
    NJ --> LD["c++ ... -o sum (link)"]
```

*Figure 1. Building with a buildsystem generated by CMake*

A CMake-based buildsystem is organized as a set of high-level logical targets [3].

> **Definition:** A **target** is the unit of a CMake buildsystem; it corresponds to one executable or library and carries the sources and options that build it and its dependencies on other targets.

---

<br>

## 2. Defining a Project with CMake

### 2.1 Structure of the Example Project

The example in this chapter bundles the `parse_int` of Section 2.3 of Chapter 15 and a fixed-capacity stack class `BoundedStack` into a library, and builds a program `sum` that adds only the numbers among the words on standard input.

```text
numparse/
├── CMakeLists.txt
├── include/
│   └── numparse/
│       ├── bounded_stack.h
│       └── parse.h
├── src/
│   ├── bounded_stack.cpp
│   └── parse.cpp
├── app/
│   └── main.cpp
└── tests/
    ├── bounded_stack_test.cpp
    ├── parse_test.cpp
    └── stack_smoke_test.cpp
```

*Figure 2. Directory structure of the example project*

- Headers go in `include/numparse/` and are included with the library name, as in `#include "numparse/parse.h"`. The names do not clash even if another library also has a `parse.h`.
- `src/` holds the library's implementation, `app/` the program that uses the library, and `tests/` the tests of Section 4.
- `#pragma once`, as seen in Section 7 of Chapter 3, prevents a header from being included twice in one translation unit.

`parse.h` puts the declarations of Section 2.3 of Chapter 15 into the namespace `numparse`, and `parse.cpp` is the definition of `parse_int` from the same section.

```cpp
#pragma once
#include <expected>
#include <string_view>

namespace numparse {

enum class ParseError { empty, not_a_number, out_of_range };

std::expected<int, ParseError> parse_int(std::string_view s);

}  // namespace numparse
```

`BoundedStack` throws the standard exceptions of Chapter 13 when pushing beyond capacity or popping from an empty stack.

```cpp
#pragma once
#include <cstddef>
#include <vector>

namespace numparse {

class BoundedStack {
public:
    explicit BoundedStack(std::size_t capacity);
    void push(int value);         // throws std::length_error if full
    int pop();                    // throws std::out_of_range if empty
    std::size_t size() const { return data_.size(); }
    bool empty() const { return data_.empty(); }
private:
    std::size_t capacity_;
    std::vector<int> data_;
};

}  // namespace numparse
```

```cpp
#include "numparse/bounded_stack.h"

#include <stdexcept>

namespace numparse {

BoundedStack::BoundedStack(std::size_t capacity)
    : capacity_(capacity) {
    data_.reserve(capacity);
}

void BoundedStack::push(int value) {
    if (data_.size() == capacity_)
        throw std::length_error("stack is full");
    data_.push_back(value);
}

int BoundedStack::pop() {
    if (data_.empty())
        throw std::out_of_range("stack is empty");
    int top = data_.back();
    data_.pop_back();
    return top;
}

}  // namespace numparse
```

`app/main.cpp` reads words, pushes the numbers onto the stack, and reports non-numbers on standard error and skips them.

```cpp
#include <iostream>
#include <string>

#include "numparse/bounded_stack.h"
#include "numparse/parse.h"

int main() {
    numparse::BoundedStack stack(100);
    std::string word;
    while (std::cin >> word) {
        auto n = numparse::parse_int(word);
        if (n)
            stack.push(*n);
        else
            std::cerr << "skip: " << word << '\n';
    }
    int sum = 0;
    while (!stack.empty())
        sum += stack.pop();
    std::cout << "sum = " << sum << '\n';
}
```

### 2.2 `CMakeLists.txt` and Targets

Put the following `CMakeLists.txt` in the top directory of the project.

```cmake
cmake_minimum_required(VERSION 3.14)
project(numparse LANGUAGES CXX)

add_library(numparse src/parse.cpp src/bounded_stack.cpp)
target_include_directories(numparse PUBLIC include)
target_compile_features(numparse PUBLIC cxx_std_23)
target_compile_options(numparse PRIVATE -Wall -Wextra)

add_executable(sum app/main.cpp)
target_link_libraries(sum PRIVATE numparse)
```

| Command | What it does |
|:-----|:-----|
| `cmake_minimum_required(VERSION 3.14)` | States the lowest CMake version this file requires (Section 3.4) |
| `project(numparse LANGUAGES CXX)` | Sets the project name and language and finds the C++ compiler |
| `add_library(numparse ...)` | Makes a library target `numparse` from two sources; by default a static library (`libnumparse.a`) |
| `target_include_directories(numparse PUBLIC include)` | Adds `include` to the include path when compiling `numparse` and when compiling targets that use `numparse` |
| `target_compile_features(numparse PUBLIC cxx_std_23)` | Requires C++23; CMake adds any needed compiler flag automatically [4] |
| `target_compile_options(numparse PRIVATE -Wall -Wextra)` | Gives the warning options only when compiling `numparse` itself |
| `add_executable(sum app/main.cpp)` | Makes an executable target `sum` |
| `target_link_libraries(sum PRIVATE numparse)` | Links `sum` with `numparse` and gives it `numparse`'s usage requirements [5] |

*Table 1. Commands used in the example `CMakeLists.txt`*

Executables and libraries are defined with `add_executable()` and `add_library()`, and dependencies between targets are expressed with `target_link_libraries()` [3]. On the command line we listed files and options as in Section 1.1; here we write only the relationship "`sum` uses `numparse`," and CMake produces the actual commands.

> **[Systems Programming]** A static library, covered in Systems Programming, is an archive file (`.a`, or `.lib` on Windows) that bundles several object files. The linker copies into the executable only the object files in the static library that define symbols the program references, so `sum` does not need `libnumparse.a` at run time.

### 2.3 Usage Requirements, `PUBLIC`, and `PRIVATE`

A target that uses `numparse` must be able to find `numparse`'s headers, and because those headers use `std::expected`, it must be compiled as C++23. CMake records such conditions as the library's usage requirements and passes them on to the targets that use the library.

> **Definition:** **Usage requirements** are conditions, such as include paths, compile options, definitions, and libraries to link, that another target must follow when it is compiled and linked against (uses) a given target.

The scope keywords of the `target_` commands decide this propagation [3].

| Keyword | When building the target itself | When building targets that use it | Use in the example |
|:-----|:-----|:-----|:-----|
| `PRIVATE` | Applied | Not applied | Warning options, `sum` linking `numparse` |
| `PUBLIC` | Applied | Applied | The `include` path, the C++23 requirement |
| `INTERFACE` | Not applied | Applied | Include path of a header-only library |

*Table 2. Scope keywords and propagation of usage requirements*

Usage requirements propagate transitively along dependencies [3]. Because usage requirements of library targets linked with `target_link_libraries` are propagated [5], `sum` receives `-Iinclude` and the C++23 flag even though it only states that it links `numparse`. The `PRIVATE` warning options, on the other hand, are not added to `sum`'s `main.cpp` (Section 3.5 confirms this with the actual commands).

Choosing the wrong scope lets the library itself build but causes errors in the code that uses it.

- Changing to `target_include_directories(numparse PRIVATE include)` still builds `numparse`, but compiling `main.cpp` fails with `fatal error: 'numparse/bounded_stack.h' file not found`.
- Changing to `target_compile_features(numparse PRIVATE cxx_std_23)` compiles `main.cpp` with the compiler's default version, and `parse.h` fails with `error: no template named 'expected' in namespace 'std'`.

> **Key Point:** Put what a library's headers expose (include paths, the standard version and other libraries the headers use) under `PUBLIC`, and what only the library's implementation needs (warning options, libraries used only in `.cpp` files) under `PRIVATE`.

### 2.4 Configuring and Building

Building with CMake takes two steps. First `cmake -S <source> -B <build>` configures and generates the buildsystem; then `cmake --build <build>` runs the generated buildsystem [1].

```text
$ cmake -S . -B build -G Ninja
-- The CXX compiler identification is AppleClang 21.0.0.21000503
...
-- Configuring done (0.2s)
-- Generating done (0.0s)
-- Build files have been written to: ~/numparse/build
$ cmake --build build
[1/5] Building CXX object CMakeFiles/numparse.dir/src/parse.cpp.o
[2/5] Building CXX object CMakeFiles/numparse.dir/src/bounded_stack.cpp.o
[3/5] Linking CXX static library libnumparse.a
[4/5] Building CXX object CMakeFiles/sum.dir/app/main.cpp.o
[5/5] Linking CXX executable sum
$ echo "3 x 4 12ab 5" | ./build/sum
skip: x
skip: 12ab
sum = 12
```

- `-S` is the top directory of the project, and `-B` is the build directory, created if it does not exist. `-G` selects a generator [1]. If `-G` is omitted, CMake uses the generator named by the `CMAKE_GENERATOR` environment variable, or a built-in default if that variable is not set.
- `cmake --build` builds with the same command regardless of the generator. Ninja shows `[number/total]` for each build command and runs independent compilations in parallel processes.
- The library's two object files are built first and bundled into `libnumparse.a`, and `sum` is linked after that. This order follows from the dependencies in Section 2.2.

> **Definition:** An **out-of-source build** puts build results such as object files and executables only in a build directory separate from the source directory, keeping the source tree pristine [1].

A build directory can be deleted at any time and recreated with `cmake -S . -B build`, so it is not put under version control (add `build/` to `.gitignore`). Builds with different settings, as in Sections 3.1 and 3.3, can each have their own directory.

### 2.5 Incremental Builds

> **Definition:** An **incremental build** rebuilds only the inputs changed since the last build and the results that depend on them.

The buildsystem CMake generates records which headers each source includes, so nobody has to track "what to recompile" from Section 1.1 by hand. The following shows rebuilding after using `touch`, which only updates a file's modification time, to make it look edited.

```text
$ cmake --build build
ninja: no work to do.
$ touch include/numparse/parse.h
$ cmake --build build
[1/4] Building CXX object CMakeFiles/numparse.dir/src/parse.cpp.o
[2/4] Linking CXX static library libnumparse.a
[3/4] Building CXX object CMakeFiles/sum.dir/app/main.cpp.o
[4/4] Linking CXX executable sum
$ touch src/bounded_stack.cpp
$ cmake --build build
[1/3] Building CXX object CMakeFiles/numparse.dir/src/bounded_stack.cpp.o
[2/3] Linking CXX static library libnumparse.a
[3/3] Linking CXX executable sum
```

- If nothing changed, nothing is done.
- Changing `parse.h` recompiles only `parse.cpp` and `main.cpp`, which include it. `bounded_stack.cpp` does not include `parse.h`, so it is left alone.
- Changing `bounded_stack.cpp` recompiles only that file. No header changed, so `main.cpp` need not be recompiled; the library is re-archived and `sum` is relinked.

---

<br>

## 3. Build Settings

### 3.1 Build Types

With generators that keep a single configuration per build directory, such as the Ninja and Makefile generators, `CMAKE_BUILD_TYPE` selects the build type. The standard values are `Debug`, `Release`, `RelWithDebInfo`, and `MinSizeRel` [6]. The flags each type adds are set per compiler; the values CMake 4.5 sets for Apple clang 21 are as follows.

| Build type | Flags | Use |
|:-----|:-----|:-----|
| `Debug` | `-g` | Development, stepping through lines in a debugger |
| `Release` | `-O3 -DNDEBUG` | Distribution |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | Examining an optimized program in a debugger or profiler |
| `MinSizeRel` | `-Os -DNDEBUG` | Making the executable smaller |

*Table 3. Build types and their flags for Apple clang 21*

```text
$ cmake -S . -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release
$ cmake --build build-release
```

`-D` creates or updates a CMake cache entry [1]. If no build type is given, a toolchain-specific default is used, which is often an empty string [6]; Apple clang then compiles without optimization or debug information. The `-DNDEBUG` of the `Release` family removes the `assert` of Section 1.3 of Chapter 13, and Section 4.2 shows how this affects tests. With generators that keep several configurations in one build directory, choose the configuration at build time with `cmake --build build --config Release` instead of `CMAKE_BUILD_TYPE` [1].

### 3.2 Compiler-Specific Options

`-Wall -Wextra` are GCC and Clang options; MSVC sets its warning level as in `/W4`. A project built with several compilers checks the compiler and picks options accordingly.

```cmake
if(MSVC)
  target_compile_options(numparse PRIVATE /W4)
else()
  target_compile_options(numparse PRIVATE -Wall -Wextra)
endif()
```

CMake also uses the version with compiler extensions on (`-std=gnu++23`) by default. That is because a target's `CXX_EXTENSIONS` property is `ON` by default; to get `-std=c++23`, which uses only standard features, set this property or its initializing variable `CMAKE_CXX_EXTENSIONS` to `OFF` [7].

### 3.3 Project Options and Sanitizer Builds

The sanitizers of Section 6 of Chapter 15 need `-fsanitize=` options at both compile and link time. Giving the project an option that can be switched on and off lets the same sources produce a normal build and a sanitizer build separately.

```cmake
option(NUMPARSE_SANITIZE "Build with ASan and UBSan" OFF)
if(NUMPARSE_SANITIZE)
  add_compile_options(-fsanitize=address,undefined -g)
  add_link_options(-fsanitize=address,undefined)
endif()
```

```text
$ cmake -S . -B build-asan -G Ninja -DNUMPARSE_SANITIZE=ON
$ cmake --build build-asan
```

- `option()` provides a boolean option the user can select, and it is `OFF` if no initial value is given [8]. The command-line `-DNUMPARSE_SANITIZE=ON` changes its value.
- `add_compile_options` adds options used when compiling targets in the current directory and below [9]. Sanitizers are safer when every target in the project (including the GoogleTest fetched in Section 3.4) is built with the same options, so the directory-level command is used here. Options needed by a single target go through `target_compile_options`, which the CMake documentation also recommends for new code [9].
- Place this block before the commands that define targets. In a check with CMake 4.5.1, targets created before `add_compile_options` did not receive its options.
- Separating the normal build (`build`) and the sanitizer build (`build-asan`) into different directories keeps the two builds from overwriting each other's object files.

### 3.4 Fetching External Libraries

GoogleTest, the test framework of Section 4.3, is a library from outside this project. CMake's FetchContent module populates external content at configure time and makes it available to the project's build [10].

```cmake
include(FetchContent)
FetchContent_Declare(
  googletest
  GIT_REPOSITORY https://github.com/google/googletest.git
  GIT_TAG        063de7e9578f82b369302001269680b4b1553359 # v1.18.0
)
FetchContent_MakeAvailable(googletest)
```

- `FetchContent_Declare` records how to populate the content, and `FetchContent_MakeAvailable` makes sure the content is available to the project by the time the command returns [10]. `FetchContent_MakeAvailable` was added in CMake 3.14 [10], which is why Section 2.2 has `cmake_minimum_required(VERSION 3.14)`. Fetched this way, GoogleTest creates targets such as `GTest::gtest_main`.
- `GIT_TAG` holds the commit hash that the GoogleTest v1.18.0 tag points to. When fetching from a repository you do not control, a commit hash is safer than a branch or tag name and also helps confirm that the downloaded content is what you expected [10]. A tag can later be moved to point to a different commit.
- GoogleTest requires C++17 or later [11]. When building with MSVC on Windows, add `set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)` before `FetchContent_MakeAvailable`, as the GoogleTest guide does [11].
- Because the download happens at configure time, the first configuration needs a network connection and time. In this example the first configuration took about 5 to 20 seconds depending on the network, and the fetched sources are under `build/_deps/`.

### 3.5 `compile_commands.json`

clang-tidy from Section 6.4 of Chapter 15 and editors' code analysis need the actual compile options of each file. With `CMAKE_EXPORT_COMPILE_COMMANDS` on, CMake writes `compile_commands.json`, containing the exact compiler calls for all translation units, into the build directory. This works only with the Makefile and Ninja generators and is ignored by the others [12].

```text
$ cmake -S . -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

The following is part of the file generated for the project of Section 2.2: the first entry, for `parse.cpp`, and the beginning of the third entry, for `main.cpp`. The `bounded_stack.cpp` entry between them is omitted (paths shortened).

```text
[
{
  "directory": ".../numparse/build",
  "command": "/usr/bin/c++ -I.../numparse/include -std=gnu++23 -arch arm64 -Wall -Wextra -o CMakeFiles/numparse.dir/src/parse.cpp.o -c .../numparse/src/parse.cpp",
  "file": ".../numparse/src/parse.cpp",
  "output": ".../numparse/build/CMakeFiles/numparse.dir/src/parse.cpp.o"
},
{
  "directory": ".../numparse/build",
  "command": "/usr/bin/c++ -I.../numparse/include -std=gnu++23 -arch arm64 -o CMakeFiles/sum.dir/app/main.cpp.o -c .../numparse/app/main.cpp",
```

Comparing the two commands shows Section 2.3 directly. The `PUBLIC` `-I.../include` and `-std=gnu++23` appear for both `numparse`'s `parse.cpp` and `sum`'s `main.cpp`, while the `PRIVATE` `-Wall -Wextra` appears only for `parse.cpp`.

---

<br>

## 4. Unit Testing

### 4.1 Unit Tests and Regression Tests

> **Definition:** A **unit test** runs one small unit of a program, such as a function or a class, in isolation and automatically checks that it produces the expected result for given inputs.

> **Definition:** A **regression test** reruns existing tests after a code change to confirm that previously correct behavior is unchanged and that a bug once fixed has not come back.

Running `sum` by hand and checking the result by eye is testing too, but the same check must be repeated after every change and nothing records what was checked. Tests written as code redo the same checks in seconds on every build. When fixing a bug, first write a test that reproduces it, watch the test fail, and then fix the code so that it passes. That test stays behind as a regression test that keeps the same bug from returning.

> **[Software Engineering]** In the testing levels covered in Software Engineering, unit testing is the first level, checking the smallest units in isolation; above it come integration testing, which checks several units together, and system testing, which checks the whole system. All tests in this chapter are unit tests.

### 4.2 Tests Without a Framework and CTest

The simplest test is a `main` function that checks results with `assert`. CTest runs each registered test program and counts an exit code of 0 as a pass and anything else as a failure [13].

```cpp
#include <cassert>

#include "numparse/bounded_stack.h"

int main() {
    numparse::BoundedStack s(2);
    s.push(1);
    s.push(2);
    assert(s.pop() == 2);
    assert(s.pop() == 1);
    assert(s.empty());
}
```

```cmake
enable_testing()
add_executable(stack_smoke_test tests/stack_smoke_test.cpp)
target_link_libraries(stack_smoke_test PRIVATE numparse)
add_test(NAME stack_smoke COMMAND stack_smoke_test)
```

- CMake generates tests only if `enable_testing()` has been called [13].
- When the `COMMAND` of `add_test` names a target created with `add_executable`, it is replaced by the location of the built executable [13].
- `ctest` is CMake's test driver program [14]. Specify the build directory in which to look for tests, as in `ctest --test-dir build`.

```text
$ cmake --build build
$ ctest --test-dir build
Test project ~/numparse/build
    Start 1: stack_smoke
1/1 Test #1: stack_smoke ......................   Passed    0.24 sec

100% tests passed out of 1
```

This approach has two weaknesses. First, when an `assert` fails the program ends on the spot, so later checks do not run, and it does not report what value came out. Second, in the `Release` build of Section 3.1, `-DNDEBUG` removes the `assert`s. Introducing a bug where `pop()` returns the popped value plus 1 and testing with both build types gives different results.

```text
$ cmake -S . -B build-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
$ cmake --build build-debug
$ ctest --test-dir build-debug --output-on-failure
...
Assertion failed: (s.pop() == 2), function main, file stack_smoke_test.cpp, line 9.
...
0% tests passed, 1 tests failed out of 1
$ cmake -S . -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release
$ cmake --build build-release
$ ctest --test-dir build-release
...
1/1 Test #1: stack_smoke ......................   Passed    0.23 sec

100% tests passed out of 1
```

In `Release`, the whole statement `assert(s.pop() == 2)` disappears and `pop()` is never even called, so a test that checks nothing passes.

> **Caution:** If an expression with side effects (a call that changes an object, like `s.pop()`) is written inside an `assert`, the side effect also disappears under `NDEBUG`. Write tests with a test framework's assertions, which check regardless of `NDEBUG`.

### 4.3 GoogleTest Basics

A test framework registers tests, keeps checking after a failure, and reports the failing values. In GoogleTest, one test is defined with the macro `TEST(TestSuiteName, TestName)` [15]. Both names must be valid C++ identifiers and should not contain underscores (`_`) [15].

Checks are made with assertion macros. When an `EXPECT_*` fails, it records a nonfatal failure and the function continues; when an `ASSERT_*` fails, it records a fatal failure and aborts the current function [15][16].

| Assertion | What it checks |
|:-----|:-----|
| `EXPECT_EQ(a, b)` | `a == b` |
| `EXPECT_NE(a, b)` | `a != b` |
| `EXPECT_TRUE(c)`, `EXPECT_FALSE(c)` | The condition is true, false |
| `EXPECT_DOUBLE_EQ(a, b)` | Two `double`s are equal within 4 ULPs |
| `EXPECT_THROW(s, E)` | Statement `s` throws an exception of type `E` |
| `EXPECT_NO_THROW(s)` | Statement `s` throws no exception |

*Table 4. Frequently used GoogleTest assertions (`ASSERT_` forms also exist)*

A message streamed with `<<` after an assertion is printed along with a failure [16]. The following are the tests for `parse_int`.

```cpp
#include <climits>
#include <optional>
#include <ostream>
#include <string_view>

#include <gtest/gtest.h>

#include "numparse/parse.h"

namespace numparse {
// Lets GoogleTest print a ParseError by name in failure messages.
void PrintTo(ParseError e, std::ostream* os) {
    const char* names[] = {"empty", "not_a_number", "out_of_range"};
    *os << names[static_cast<int>(e)];
}
}  // namespace numparse

using numparse::parse_int;
using numparse::ParseError;

// The error of a failed parse, or nullopt if the parse succeeded.
std::optional<ParseError> error_of(std::string_view s) {
    auto r = parse_int(s);
    if (r)
        return std::nullopt;
    return r.error();
}

TEST(ParseIntTest, ReadsOrdinaryNumbers) {
    EXPECT_EQ(parse_int("42"), 42);
    EXPECT_EQ(parse_int("-7"), -7);
    EXPECT_EQ(parse_int("0"), 0);
}

TEST(ParseIntTest, ReadsTheLimitsOfInt) {
    EXPECT_EQ(parse_int("2147483647"), INT_MAX);
    EXPECT_EQ(parse_int("-2147483648"), INT_MIN);
}

TEST(ParseIntTest, RejectsValuesOutsideInt) {
    EXPECT_EQ(error_of("2147483648"), ParseError::out_of_range);
    EXPECT_EQ(error_of("-2147483649"), ParseError::out_of_range);
}

TEST(ParseIntTest, RejectsMalformedText) {
    EXPECT_EQ(error_of(""), ParseError::empty);
    EXPECT_EQ(error_of("12ab"), ParseError::not_a_number);
    EXPECT_EQ(error_of(" 5"), ParseError::not_a_number);
    EXPECT_EQ(error_of("+5"), ParseError::not_a_number);
}
```

- `EXPECT_EQ(parse_int("42"), 42)` uses C++23's comparison of an `expected` with a value. They are equal only when it succeeded and holds 42.
- Failures are checked through `error_of` rather than by calling `parse_int("12ab").error()` directly. If a bug made the parse succeed, calling `error()` on a successful `expected` would make the test itself undefined behavior (Chapter 15, Section 2.3). `error_of` turns a success into `nullopt` so that the comparison fails.
- GoogleTest prints the raw bytes of values of types it does not know how to print. Defining `PrintTo` in the same namespace as the type makes failure messages show the text that function produces [17].

> **Definition:** A **test fixture** is a class that sets up a common starting state for several tests; GoogleTest creates a new fixture object for each test defined with `TEST_F`.

Use a fixture when two or more tests operate on similar data. Each test gets a fresh object, so state changed by one test does not affect another [15]. The following are the tests for `BoundedStack`.

```cpp
#include <stdexcept>

#include <gtest/gtest.h>

#include "numparse/bounded_stack.h"

using numparse::BoundedStack;

class FullStackTest : public testing::Test {
protected:
    FullStackTest() : stack(3) {        // runs before each test
        stack.push(1);
        stack.push(2);
        stack.push(3);
    }
    BoundedStack stack;
};

TEST_F(FullStackTest, PopsInReverseOrder) {
    EXPECT_EQ(stack.pop(), 3);
    EXPECT_EQ(stack.pop(), 2);
    EXPECT_EQ(stack.pop(), 1);
    EXPECT_TRUE(stack.empty());
}

TEST_F(FullStackTest, RejectsPushWhenFull) {
    EXPECT_THROW(stack.push(4), std::length_error);
    EXPECT_EQ(stack.size(), 3u);
}

TEST(BoundedStackTest, RejectsPopWhenEmpty) {
    BoundedStack stack(2);
    EXPECT_THROW(stack.pop(), std::out_of_range);
}
```

Even though `PopsInReverseOrder` empties the stack, `RejectsPushWhenFull` starts from a new fixture and gets a full stack. Tests should be independent and repeatable [15].

The test program is added to `CMakeLists.txt` as follows.

```cmake
add_executable(numparse_tests
  tests/parse_test.cpp tests/bounded_stack_test.cpp)
target_link_libraries(numparse_tests
  PRIVATE numparse GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(numparse_tests)
```

- `GTest::gtest_main` provides, along with GoogleTest, a `main` function that runs all tests, so the test files do not define `main`.
- `gtest_discover_tests` runs the built test program with `--gtest_list_tests` to get the list of tests and registers each one as a CTest test. Because the list is obtained at build time, adding or removing tests does not require reconfiguring CMake [18].

The complete `CMakeLists.txt`, assembled from the pieces so far, is as follows.

```cmake
cmake_minimum_required(VERSION 3.14)
project(numparse LANGUAGES CXX)

option(NUMPARSE_SANITIZE "Build with ASan and UBSan" OFF)
if(NUMPARSE_SANITIZE)
  add_compile_options(-fsanitize=address,undefined -g)
  add_link_options(-fsanitize=address,undefined)
endif()

add_library(numparse src/parse.cpp src/bounded_stack.cpp)
target_include_directories(numparse PUBLIC include)
target_compile_features(numparse PUBLIC cxx_std_23)
if(MSVC)
  target_compile_options(numparse PRIVATE /W4)
else()
  target_compile_options(numparse PRIVATE -Wall -Wextra)
endif()

add_executable(sum app/main.cpp)
target_link_libraries(sum PRIVATE numparse)

include(FetchContent)
FetchContent_Declare(
  googletest
  GIT_REPOSITORY https://github.com/google/googletest.git
  GIT_TAG        063de7e9578f82b369302001269680b4b1553359 # v1.18.0
)
FetchContent_MakeAvailable(googletest)

enable_testing()
add_executable(stack_smoke_test tests/stack_smoke_test.cpp)
target_link_libraries(stack_smoke_test PRIVATE numparse)
add_test(NAME stack_smoke COMMAND stack_smoke_test)

add_executable(numparse_tests
  tests/parse_test.cpp tests/bounded_stack_test.cpp)
target_link_libraries(numparse_tests
  PRIVATE numparse GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(numparse_tests)
```

### 4.4 Running Tests and Reading Failure Reports

```text
$ cmake -S . -B build -G Ninja
$ cmake --build build
$ ctest --test-dir build
Test project ~/numparse/build
    Start 1: ParseIntTest.ReadsOrdinaryNumbers
1/8 Test #1: ParseIntTest.ReadsOrdinaryNumbers ......   Passed    0.00 sec
    Start 2: ParseIntTest.ReadsTheLimitsOfInt
2/8 Test #2: ParseIntTest.ReadsTheLimitsOfInt .......   Passed    0.00 sec
    Start 3: ParseIntTest.RejectsValuesOutsideInt
3/8 Test #3: ParseIntTest.RejectsValuesOutsideInt ...   Passed    0.00 sec
    Start 4: ParseIntTest.RejectsMalformedText
4/8 Test #4: ParseIntTest.RejectsMalformedText ......   Passed    0.00 sec
    Start 5: FullStackTest.PopsInReverseOrder
5/8 Test #5: FullStackTest.PopsInReverseOrder .......   Passed    0.00 sec
    Start 6: FullStackTest.RejectsPushWhenFull
6/8 Test #6: FullStackTest.RejectsPushWhenFull ......   Passed    0.00 sec
    Start 7: BoundedStackTest.RejectsPopWhenEmpty
7/8 Test #7: BoundedStackTest.RejectsPopWhenEmpty ...   Passed    0.00 sec
    Start 8: stack_smoke
8/8 Test #8: stack_smoke ............................   Passed    0.08 sec

100% tests passed out of 8
```

The seven tests registered by `gtest_discover_tests` appear as `Suite.Name`, and the test registered with `add_test` appears under its own name. Now introduce a bug that removes the `ptr != last` check from `parse_int` and run with `--output-on-failure`, which outputs what a failing test printed [14].

```text
$ ctest --test-dir build --output-on-failure
...
4/8 Test #4: ParseIntTest.RejectsMalformedText ......***Failed    0.00 sec
...
[ RUN      ] ParseIntTest.RejectsMalformedText
~/numparse/tests/parse_test.cpp:47: Failure
Expected equality of these values:
  error_of("12ab")
    Which is: (nullopt)
  ParseError::not_a_number
    Which is: not_a_number

[  FAILED  ] ParseIntTest.RejectsMalformedText (0 ms)
...
88% tests passed, 1 tests failed out of 8

The following tests FAILED:
	  4 - ParseIntTest.RejectsMalformedText (Failed)
```

- The report shows the file and line of the failing assertion (line 47), the two expressions compared, and the value of each. `error_of("12ab")` is `nullopt`, meaning the parse succeeded, which identifies a bug that accepts `"12ab"` as a number.
- The checks for `" 5"` and `"+5"` in the same test passed. `from_chars` fails on the first character of those inputs, so they are rejected even without the `ptr` check. Because `EXPECT_EQ` keeps running the following assertions after a failure, a single run shows which inputs fail and which pass.
- `ctest -R <regex>` runs only the tests whose names match the regular expression [14]. `ctest --test-dir build -R Stack` runs the three `FullStackTest` and `BoundedStackTest` tests and not `stack_smoke`, which differs in case.

### 4.5 Choosing Test Cases

A passing test only means the expected results came out for the inputs tested, so the choice of inputs decides how much a test is worth. Divide the inputs into groups that seem to be handled the same way, and pick a representative value from each group plus values at the boundaries between groups.

> **Definition:** A **boundary value** is an input at a point where the handling changes, such as either end of an input range and the values just inside and outside it; mistakes in comparison operators and loop counts show up most readily there.

| Group | Inputs chosen | Test |
|:-----|:-----|:-----|
| Ordinary numbers | `"42"`, `"-7"`, `"0"` | `ReadsOrdinaryNumbers` |
| Ends of the `int` range | `"2147483647"`, `"-2147483648"` | `ReadsTheLimitsOfInt` |
| Just outside the range | `"2147483648"`, `"-2147483649"` | `RejectsValuesOutsideInt` |
| Empty input | `""` | `RejectsMalformedText` |
| Non-numeric characters | `"12ab"`, `" 5"`, `"+5"` | `RejectsMalformedText` |

*Table 5. Input groups of `parse_int` and the inputs chosen*

For `BoundedStack`, the empty and full states are the boundaries. Pushing onto a full stack and popping from an empty one are error paths that throw exceptions; ordinary use rarely takes them, so tests must take them on purpose. As seen in Section 6.5 of Chapter 15, sanitizers and hardening modes also find errors only on the paths the tests take, so tests that go through boundary values and error paths decide how effective those tools are.

> **Key Point:** For each unit, check a representative value, both sides of each boundary, empty input, invalid input, and paths that throw exceptions. When you find a bug, add that input as a regression test.

### 4.6 Tests Under Sanitizers

Undefined behavior can hide while the tests pass. The following is a wrong edit of `pop()`: it removes the element first, then reads the vacated slot and returns it.

```cpp
int BoundedStack::pop() {
    if (data_.empty())
        throw std::out_of_range("stack is empty");
    data_.pop_back();
    return data_.data()[data_.size()];  // the removed element
}
```

Reading an element destroyed by `pop_back()` is undefined behavior, but that memory is still within the capacity the `vector` reserved and the value is still there, so a normal build gives the right value. As a result, all tests in the normal build pass.

```text
$ cmake --build build && ctest --test-dir build
...
100% tests passed out of 8
```

Running the same tests in the sanitizer build of Section 3.3 gives a different result (call stack shortened).

```text
$ cmake -S . -B build-asan -G Ninja -DNUMPARSE_SANITIZE=ON
$ cmake --build build-asan
$ ctest --test-dir build-asan --output-on-failure -R PopsInReverse
...
1/1 Test #5: FullStackTest.PopsInReverseOrder ...Subprocess aborted***Exception:   0.10 sec
[ RUN      ] FullStackTest.PopsInReverseOrder
==12933==ERROR: AddressSanitizer: container-overflow on address 0x...
READ of size 4 at 0x... thread T0
    #0 0x... in numparse::BoundedStack::pop() bounded_stack.cpp:22
    #1 0x... in FullStackTest_PopsInReverseOrder_Test::TestBody() bounded_stack_test.cpp:20
...
0x... is located 8 bytes inside of 12-byte region [0x...,0x...)
allocated by thread T0 here:
    #9 0x... in numparse::BoundedStack::BoundedStack(unsigned long) bounded_stack.cpp:9
```

- ASan reports a read at the 8-byte point of the 12-byte region (capacity for 3 `int`s) the `vector` allocated, that is, the slot of the third element, outside the current size, and classifies it as `container-overflow`. The read is on line 22 of `pop()`, and the memory was allocated by the constructor's `reserve` (line 9).
- The test has turned into a failure, so this bug cannot hide as long as the tests run in the sanitizer build.
- Because sanitizer builds are slow, a common split is to run tests often in the normal build and to run them in the sanitizer build before merging changes.

> **Caution:** The original `pop()`, which fixes this bug, copies the value first with `int top = data_.back();` and only then calls `pop_back()`. It is the same problem as the rule in Section 4.4 of Chapter 15: do not use a reference, pointer, or iterator to an element after removing it.

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| CMake is a build tool that reads `CMakeLists.txt` and calls the compiler directly. | **F.** CMake generates the input files for a native build system such as Ninja or Makefiles, and that build tool runs the compile commands (Section 1.2). |
| With only `target_link_libraries(sum PRIVATE numparse)`, `sum` can use `numparse`'s `include` directory. | **T.** `numparse` specified `include` as `PUBLIC`, so that usage requirement propagates to `sum`, which links `numparse` (Section 2.3). |
| Changing one header file recompiles every source file in the project. | **F.** The build system recompiles only the sources that include that header; when `parse.h` changed in Section 2.5, `bounded_stack.cpp` was not recompiled. |
| `assert` is still checked in tests built with `CMAKE_BUILD_TYPE=Release`. | **F.** `Release` adds `-DNDEBUG`, so the whole `assert` statement disappears and calls inside it are not executed either (Sections 3.1 and 4.2). |
| When an `EXPECT_EQ` fails, that test function ends on the spot. | **F.** `EXPECT_*` records a nonfatal failure and continues; ending the function is what `ASSERT_*` does (Section 4.3). |
| `TEST_F` tests that use the same fixture share one fixture object in turn. | **F.** GoogleTest creates a new fixture object for each test so that tests do not affect each other (Section 4.3). |
| If all tests pass in a normal build, the code has no undefined behavior. | **F.** The `pop()` of Section 4.6 passed every test in the normal build despite its undefined behavior and was exposed only in the sanitizer build. |
| When fetching a repository you do not control with FetchContent, a commit hash in `GIT_TAG` is better than a branch name. | **T.** What a commit hash points to cannot change, which is safer and helps confirm that the downloaded content is what was expected (Section 3.4). |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Build system | Describes the rules for making executables and libraries from sources and rebuilds only the results that depend on changed inputs. |
| CMake and generators | From `CMakeLists.txt`, CMake generates the input files for native build systems such as Ninja, Makefiles, Visual Studio, and Xcode. |
| Targets | Executables or libraries defined with `add_library` and `add_executable`, with dependencies expressed by `target_link_libraries`. |
| Usage requirements | `PUBLIC` applies include paths and options to the target and its users, `PRIVATE` only to the target, and `INTERFACE` only to its users. |
| Configuring and building | `cmake -S . -B build` generates the buildsystem and `cmake --build build` builds, with build results kept only in a build directory outside the source tree. |
| Incremental builds | By recording the headers each source includes, the build system rebuilds only the edited files and the results that depend on them. |
| Build types | `Debug`, `Release`, `RelWithDebInfo`, and `MinSizeRel` set optimization and debug information, and the `Release` family removes `assert` through `NDEBUG`. |
| Project options | `option()` declares settings that can be switched on and off and changed with `-D`, and builds with different settings use separate build directories. |
| FetchContent | Fetches an external library at configure time and makes it usable as targets, with the fetched version pinned by a commit hash. |
| `compile_commands.json` | Records the actual compile command of every translation unit for tools such as clang-tidy. |
| Unit and regression tests | Check the behavior of small units in code, and rerun them after changes to confirm that earlier behavior and fixed bugs stay fixed. |
| CTest | Runs registered tests and counts exit code 0 as a pass, with `--output-on-failure` and `-R` controlling the report and the selection. |
| GoogleTest assertions | `EXPECT_*` continues after a failure, `ASSERT_*` ends the function, and both report the failing expressions and values. |
| Test fixtures | Create a new object for each `TEST_F` test so that each starts independently from the same prepared state. |
| Boundary values | Test the ends of ranges and the values just inside and outside them, empty input, invalid input, and exception paths. |
| Tests under sanitizers | Undefined behavior that passes in a normal build shows up as failures in tests run in a sanitizer build. |

---

<br>

## Self-Check Questions

1. **Incremental builds:** After building the project of Section 2.2 (the one without tests), only `bounded_stack.h` is edited and the project is rebuilt. Which source files are recompiled, and which outputs are rebuilt?

   <details>
   <summary>Answer</summary>

   `src/bounded_stack.cpp` and `app/main.cpp`, which include `bounded_stack.h`, are recompiled. `src/parse.cpp` does not include that header, so it is not recompiled. Then `libnumparse.a` is re-archived and `sum` is relinked.

   </details>

2. **Scope of the include path:** If `target_include_directories(numparse PUBLIC include)` is changed to `PRIVATE`, at which step does an error occur, and what error? Why must it be `PUBLIC`?

   <details>
   <summary>Answer</summary>

   `numparse`'s two sources still compile, but compiling `sum`'s `main.cpp` fails with `'numparse/bounded_stack.h' file not found`. `PRIVATE` uses the include path only when building `numparse` and does not pass it to targets that use `numparse`. Code that uses the library also includes its headers, so the include path must be `PUBLIC`.

   </details>

3. **Standard version:** If only `numparse`'s `.cpp` files used C++23 features and its headers used only C++17, what scope should `target_compile_features` have? Why can't this chapter's `parse.h` do that?

   <details>
   <summary>Answer</summary>

   It is a requirement of the implementation only, so it can be `PRIVATE cxx_std_23` (the headers' C++17 requirement is stated separately with `PUBLIC cxx_std_17`). But this chapter's `parse.h` exposes C++23's `std::expected` as a return type, so `main.cpp`, which includes that header, must also be compiled as C++23. It must therefore be `PUBLIC`; with `PRIVATE`, `main.cpp` fails with `no template named 'expected'`.

   </details>

4. **`assert` and build types:** The `stack_smoke_test` of Section 4.2 failed in `Debug` and passed in `Release`. Explain why, and give two ways to prevent this.

   <details>
   <summary>Answer</summary>

   `Release` adds `-DNDEBUG`, which removes `assert` statements, so even the `pop()` call inside `assert(s.pop() == 2)` disappears and nothing is checked. Write tests with assertions that check regardless of `NDEBUG`, such as GoogleTest's `EXPECT_EQ`, and run calls with side effects outside the assertion, as in `int top = s.pop();`, before checking the result.

   </details>

5. **`EXPECT` and `ASSERT`:** Explain why the first assertion in the following test is written as `ASSERT_TRUE`.

   ```cpp
   TEST(ParseIntTest, ReadsFortyTwo) {
       auto r = numparse::parse_int("42");
       ASSERT_TRUE(r.has_value());
       EXPECT_EQ(*r, 42);
   }
   ```

   <details>
   <summary>Answer</summary>

   Executing `*r` when `r` holds no value is undefined behavior (Chapter 15, Section 2.3). `ASSERT_TRUE` ends the test function when it fails, so `*r` is never reached. With `EXPECT_TRUE`, the failure would be recorded and then `*r` would be executed.

   </details>

6. **Boundary values:** Give four test cases for a `BoundedStack` of capacity 2, focusing on boundary values and error paths.

   <details>
   <summary>Answer</summary>

   Popping from an empty stack throws `std::out_of_range`. Pushing one value and popping it returns that value and leaves the stack empty again. Pushing two values (equal to the capacity) succeeds without an exception and `size()` is 2. Pushing one more onto the full stack throws `std::length_error` and `size()` stays 2. Also check that values come out in the reverse order of pushing.

   </details>

7. **Regression tests:** You receive a bug report: "`parse_int("12ab")` returns 12 instead of an error." Describe the order of fixing it, including the test.

   <details>
   <summary>Answer</summary>

   First write a test that reproduces the report, such as `EXPECT_EQ(error_of("12ab"), ParseError::not_a_number);`, and run it to confirm that it fails. If it does not fail, the report was not reproduced correctly. Next fix `parse_int` by adding the `ptr != last` check, and confirm that this test and the existing tests all pass. Keep the test as a regression test that checks every time whether the same bug has returned.

   </details>

8. **Sanitizer builds:** Explain why the wrong `pop()` of Section 4.6 passed the tests in the normal build and failed in the sanitizer build, and why the sanitizer build lives in a separate directory rather than `build`.

   <details>
   <summary>Answer</summary>

   The memory of the element removed by `pop_back()` stays within the `vector`'s capacity and its value is unchanged, so in a normal build reading that slot gives the right value. In the sanitizer build, ASan reports the read of the capacity area outside the size as `container-overflow` and aborts the program, so the test fails. The sanitizer build uses different compile and link options, so sharing a directory would mix or overwrite object files. Separate directories keep each build incremental on its own.

   </details>

---

<br>

## References

1. Kitware, "cmake(1)," *CMake Documentation*. https://cmake.org/cmake/help/latest/manual/cmake.1.html
2. Kitware, "cmake-generators(7)," *CMake Documentation*. https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html
3. Kitware, "cmake-buildsystem(7)," *CMake Documentation*. https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html
4. Kitware, "target_compile_features," *CMake Documentation*. https://cmake.org/cmake/help/latest/command/target_compile_features.html
5. Kitware, "target_link_libraries," *CMake Documentation*. https://cmake.org/cmake/help/latest/command/target_link_libraries.html
6. Kitware, "CMAKE_BUILD_TYPE," *CMake Documentation*. https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html
7. Kitware, "CXX_EXTENSIONS," *CMake Documentation*. https://cmake.org/cmake/help/latest/prop_tgt/CXX_EXTENSIONS.html
8. Kitware, "option," *CMake Documentation*. https://cmake.org/cmake/help/latest/command/option.html
9. Kitware, "add_compile_options," *CMake Documentation*. https://cmake.org/cmake/help/latest/command/add_compile_options.html
10. Kitware, "FetchContent," *CMake Documentation*. https://cmake.org/cmake/help/latest/module/FetchContent.html
11. Google, "Quickstart: Building with CMake," *GoogleTest*. https://google.github.io/googletest/quickstart-cmake.html
12. Kitware, "CMAKE_EXPORT_COMPILE_COMMANDS," *CMake Documentation*. https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html
13. Kitware, "add_test," *CMake Documentation*. https://cmake.org/cmake/help/latest/command/add_test.html
14. Kitware, "ctest(1)," *CMake Documentation*. https://cmake.org/cmake/help/latest/manual/ctest.1.html
15. Google, "GoogleTest Primer," *GoogleTest*. https://google.github.io/googletest/primer.html
16. Google, "Assertions Reference," *GoogleTest*. https://google.github.io/googletest/reference/assertions.html
17. Google, "Advanced GoogleTest Topics," *GoogleTest*. https://google.github.io/googletest/advanced.html
18. Kitware, "GoogleTest," *CMake Documentation*. https://cmake.org/cmake/help/latest/module/GoogleTest.html
