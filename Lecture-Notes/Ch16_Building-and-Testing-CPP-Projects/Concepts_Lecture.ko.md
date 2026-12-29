# 16장 — C++ 프로젝트의 빌드와 테스트

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **최종 수정일:** 2026-12-29

> **학습 목표:**
> 1. 여러 소스 파일로 된 프로젝트를 명령으로 직접 빌드할 때의 문제를 설명하고 빌드 시스템이 대신하는 일을 말할 수 있다
> 2. CMake로 라이브러리 타깃과 실행 파일 타깃을 정의하고 `PUBLIC`과 `PRIVATE`에 따라 사용 요구 사항이 전달되는 방식을 설명할 수 있다
> 3. 빌드 유형, 컴파일러별 옵션, 새니타이저 빌드, 외부 라이브러리를 CMake 설정으로 지정하고 소스 밖의 빌드 디렉터리에서 구성하고 빌드할 수 있다
> 4. GoogleTest로 함수와 클래스의 단위 테스트를 작성하고 CTest로 실행하여 실패 보고를 읽을 수 있다
> 5. 경계값과 오류 경로를 포함하도록 시험할 경우를 고르고, 새니타이저를 켠 시험으로 테스트가 놓치는 오류를 찾을 수 있다

---

## 목차

- [1. 빌드 시스템이 필요한 이유](#1-빌드-시스템이-필요한-이유)
  - [1.1 명령으로 하는 빌드의 한계](#11-명령으로-하는-빌드의-한계)
  - [1.2 빌드 시스템과 CMake](#12-빌드-시스템과-cmake)
- [2. CMake로 정의하는 프로젝트](#2-cmake로-정의하는-프로젝트)
  - [2.1 예제 프로젝트의 구조](#21-예제-프로젝트의-구조)
  - [2.2 `CMakeLists.txt`와 타깃](#22-cmakeliststxt와-타깃)
  - [2.3 사용 요구 사항과 `PUBLIC`, `PRIVATE`](#23-사용-요구-사항과-public-private)
  - [2.4 구성과 빌드](#24-구성과-빌드)
  - [2.5 증분 빌드](#25-증분-빌드)
- [3. 빌드 설정](#3-빌드-설정)
  - [3.1 빌드 유형](#31-빌드-유형)
  - [3.2 컴파일러에 따른 옵션](#32-컴파일러에-따른-옵션)
  - [3.3 프로젝트 옵션과 새니타이저 빌드](#33-프로젝트-옵션과-새니타이저-빌드)
  - [3.4 외부 라이브러리 가져오기](#34-외부-라이브러리-가져오기)
  - [3.5 `compile_commands.json`](#35-compile_commandsjson)
- [4. 단위 테스트](#4-단위-테스트)
  - [4.1 단위 테스트와 회귀 테스트](#41-단위-테스트와-회귀-테스트)
  - [4.2 프레임워크 없는 테스트와 CTest](#42-프레임워크-없는-테스트와-ctest)
  - [4.3 GoogleTest의 기본](#43-googletest의-기본)
  - [4.4 테스트의 실행과 실패 보고](#44-테스트의-실행과-실패-보고)
  - [4.5 시험할 경우의 선택](#45-시험할-경우의-선택)
  - [4.6 새니타이저를 켠 시험](#46-새니타이저를-켠-시험)
- [개념 적용](#개념-적용)
- [요약](#요약)
- [점검 문제](#점검-문제)
- [참고 문헌](#참고-문헌)

---

<br>

## 1. 빌드 시스템이 필요한 이유

### 1.1 명령으로 하는 빌드의 한계

1장 4.4절은 소스 파일을 `-c`로 하나씩 목적 파일로 컴파일한 뒤 링크했다. 2.1절의 예제 프로젝트를 같은 방식으로 빌드하면 다음 명령이 필요하다.

```text
$ c++ -std=c++23 -Wall -Wextra -Iinclude -c src/parse.cpp -o parse.o
$ c++ -std=c++23 -Wall -Wextra -Iinclude -c src/bounded_stack.cpp \
      -o bounded_stack.o
$ c++ -std=c++23 -Iinclude -c app/main.cpp -o main.o
$ c++ main.o parse.o bounded_stack.o -o sum
```

파일이 셋일 때는 이 명령을 외울 수 있지만, 파일이 수십 개로 늘면 다음 문제가 생긴다.

- **무엇을 다시 컴파일할지:** 헤더 하나를 고치면 그 헤더를 포함하는 모든 소스 파일을 다시 컴파일해야 한다(1장 4.5절의 번역 단위). 어느 소스가 어느 헤더를 포함하는지 사람이 추적하면 빠뜨리기 쉽고, 빠뜨리면 이전 선언으로 컴파일된 목적 파일이 섞인다. 반대로 매번 모두 다시 컴파일하면 시간이 낭비된다.
- **옵션의 일관성:** 표준의 판, 경고, 최적화, 포함 경로를 모든 명령에 같게 주어야 한다. 위 셋째 명령에는 경고 옵션이 빠져 있는데, 이런 차이는 눈에 잘 띄지 않는다.
- **환경의 차이:** 같은 프로젝트를 Windows의 MSVC, macOS의 Clang, Linux의 GCC에서 빌드하려면 옵션의 이름부터 다르다.
- **외부 라이브러리:** 테스트 프레임워크 같은 라이브러리를 내려받아 빌드하고 포함 경로와 링크 옵션을 맞추는 일이 따로 필요하다.

### 1.2 빌드 시스템과 CMake

> **용어 정의:** **빌드 시스템(buildsystem)** 은 프로젝트의 실행 파일과 라이브러리를 소스 코드로부터 어떻게 만드는지 기술한 것으로, 빌드 도구가 이를 읽어 필요한 컴파일과 링크 명령을 실행한다.

Make와 Ninja 같은 빌드 도구는 "이 파일은 저 파일들로부터 이 명령으로 만든다"는 규칙을 읽고, 바뀐 입력에 의존하는 파일만 다시 만든다. CMake는 이런 규칙 파일을 직접 쓰지 않고, 프로젝트를 기술한 `CMakeLists.txt`로부터 각 사용자의 환경에 맞는 빌드 시스템을 생성한다[1]. 이 생성을 맡는 부분을 생성기(generator)라 하며, 생성기는 Makefile, Ninja, Visual Studio, Xcode 같은 고유 빌드 시스템의 입력 파일을 쓴다[2]. 생성기는 플랫폼마다 쓸 수 있는 것이 다르며 `cmake --help`가 그 목록을 보여 준다[2].

```mermaid
flowchart LR
    CL["CMakeLists.txt"] --> CM["cmake (configure, generate)"]
    CM --> NB["build.ninja"]
    NB --> NJ["ninja"]
    NJ --> CC["c++ -c ... (compile)"]
    NJ --> LD["c++ ... -o sum (link)"]
```

*그림 1. CMake가 생성한 빌드 시스템으로 빌드하는 흐름*

CMake 기반 빌드 시스템은 고수준의 논리적 타깃들로 이루어진다[3].

> **용어 정의:** **타깃(target)** 은 CMake 빌드 시스템의 단위로, 하나의 실행 파일이나 라이브러리에 해당하며 그것을 만드는 소스와 옵션, 다른 타깃과의 의존 관계를 함께 가진다.

---

<br>

## 2. CMake로 정의하는 프로젝트

### 2.1 예제 프로젝트의 구조

이 장의 예제는 15장 2.3절의 `parse_int`와, 용량이 정해진 스택 클래스 `BoundedStack`을 라이브러리로 묶고, 표준 입력의 낱말 가운데 수만 더하는 프로그램 `sum`을 만든다.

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

*그림 2. 예제 프로젝트의 디렉터리 구조*

- 헤더는 `include/numparse/`에 두고 `#include "numparse/parse.h"`처럼 라이브러리 이름을 붙여 포함한다. 다른 라이브러리에도 `parse.h`가 있을 때 이름이 겹치지 않는다.
- `src/`는 라이브러리의 구현, `app/`은 라이브러리를 쓰는 프로그램, `tests/`는 4절의 테스트이다.
- `#pragma once`는 3장 7절에서 본 것처럼 헤더가 한 번역 단위에 두 번 포함되는 것을 막는다.

`parse.h`는 15장 2.3절의 선언을 이름 공간 `numparse`에 넣은 것이고, `parse.cpp`는 같은 절의 `parse_int` 정의이다.

```cpp
#pragma once
#include <expected>
#include <string_view>

namespace numparse {

enum class ParseError { empty, not_a_number, out_of_range };

std::expected<int, ParseError> parse_int(std::string_view s);

}  // namespace numparse
```

`BoundedStack`은 용량을 넘겨 넣거나 빈 스택에서 꺼내면 13장의 표준 예외를 던진다.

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

`app/main.cpp`는 낱말을 읽어 수이면 스택에 넣고, 수가 아니면 표준 오류에 알린 뒤 건너뛴다.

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

### 2.2 `CMakeLists.txt`와 타깃

프로젝트의 맨 위 디렉터리에 다음 `CMakeLists.txt`를 둔다.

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

| 명령 | 하는 일 |
|:-----|:-----|
| `cmake_minimum_required(VERSION 3.14)` | 이 파일이 요구하는 CMake의 가장 낮은 판을 밝힌다(3.4절) |
| `project(numparse LANGUAGES CXX)` | 프로젝트의 이름과 쓰는 언어를 정하고, C++ 컴파일러를 찾는다 |
| `add_library(numparse ...)` | 두 소스로 라이브러리 타깃 `numparse`를 만든다. 기본은 정적 라이브러리(`libnumparse.a`)이다 |
| `target_include_directories(numparse PUBLIC include)` | `numparse`를 컴파일할 때와 `numparse`를 쓰는 타깃을 컴파일할 때 `include`를 포함 경로에 넣는다 |
| `target_compile_features(numparse PUBLIC cxx_std_23)` | C++23을 요구한다. 필요한 컴파일러 플래그는 CMake가 자동으로 붙인다[4] |
| `target_compile_options(numparse PRIVATE -Wall -Wextra)` | `numparse` 자신을 컴파일할 때만 경고 옵션을 준다 |
| `add_executable(sum app/main.cpp)` | 실행 파일 타깃 `sum`을 만든다 |
| `target_link_libraries(sum PRIVATE numparse)` | `sum`을 `numparse`와 링크하고, `numparse`의 사용 요구 사항을 받는다[5] |

*표 1. 예제의 `CMakeLists.txt`가 쓰는 명령*

실행 파일과 라이브러리는 `add_executable()`과 `add_library()`로 정의하고, 타깃 사이의 의존 관계는 `target_link_libraries()`로 나타낸다[3]. 명령줄에서는 1.1절처럼 파일과 옵션을 나열했지만, 여기서는 "`sum`은 `numparse`를 쓴다"는 관계만 적고 구체적인 명령은 CMake가 만든다.

> **[시스템프로그래밍]** 시스템프로그래밍에서 배우는 정적 라이브러리는 여러 목적 파일을 하나로 묶은 아카이브 파일(`.a`, Windows는 `.lib`)이다. 링커는 정적 라이브러리에서 프로그램이 참조하는 기호를 정의한 목적 파일만 골라 실행 파일에 복사하므로, `sum`은 실행할 때 `libnumparse.a`가 없어도 된다.

### 2.3 사용 요구 사항과 `PUBLIC`, `PRIVATE`

`numparse`를 쓰는 타깃은 `numparse`의 헤더를 찾을 수 있어야 하고, 그 헤더가 `std::expected`를 쓰므로 C++23으로 컴파일되어야 한다. CMake는 이런 조건을 그 라이브러리의 사용 요구 사항으로 기록해 두었다가 라이브러리를 쓰는 타깃에 전달한다.

> **용어 정의:** **사용 요구 사항(usage requirement)** 은 어떤 타깃을 쓰는(링크하는) 다른 타깃이 컴파일되고 링크될 때 따라야 하는 포함 경로, 컴파일 옵션, 정의, 링크할 라이브러리 같은 조건이다.

`target_` 명령의 범위 키워드가 이 전달을 정한다[3].

| 키워드 | 자기 자신을 빌드할 때 | 자기를 쓰는 타깃을 빌드할 때 | 예제의 쓰임 |
|:-----|:-----|:-----|:-----|
| `PRIVATE` | 적용 | 적용하지 않음 | 경고 옵션, `sum`이 `numparse`를 링크하는 것 |
| `PUBLIC` | 적용 | 적용 | `include` 경로, C++23 요구 |
| `INTERFACE` | 적용하지 않음 | 적용 | 헤더만 있는 라이브러리의 포함 경로 |

*표 2. 범위 키워드와 사용 요구 사항의 전달*

사용 요구 사항은 의존 관계를 따라 이어서 전달된다[3]. `target_link_libraries`로 연결한 라이브러리 타깃의 사용 요구 사항이 전달되므로[5], `sum`은 `numparse`를 링크한다고만 적었는데도 `-Iinclude`와 C++23 플래그를 받는다. 반면 `PRIVATE`인 경고 옵션은 `sum`의 `main.cpp`에 붙지 않는다(3.5절에서 실제 명령으로 확인한다).

범위를 잘못 고르면 라이브러리 자신은 빌드되고 그것을 쓰는 쪽에서 오류가 난다.

- `target_include_directories(numparse PRIVATE include)`로 바꾸면 `numparse`는 빌드되지만, `main.cpp`를 컴파일할 때 `fatal error: 'numparse/bounded_stack.h' file not found`가 난다.
- `target_compile_features(numparse PRIVATE cxx_std_23)`로 바꾸면 `main.cpp`는 컴파일러의 기본 판으로 컴파일되어, `parse.h`에서 `error: no template named 'expected' in namespace 'std'`가 난다.

> **핵심:** 라이브러리의 헤더가 드러내는 것(포함 경로, 헤더가 쓰는 표준의 판과 다른 라이브러리)은 `PUBLIC`으로, 라이브러리의 구현에만 필요한 것(경고 옵션, `.cpp`에서만 쓰는 라이브러리)은 `PRIVATE`로 둔다.

### 2.4 구성과 빌드

CMake로 빌드하는 과정은 두 단계이다. 먼저 `cmake -S <소스> -B <빌드>`로 구성(configure)하여 빌드 시스템을 생성하고, 다음에 `cmake --build <빌드>`로 생성된 빌드 시스템을 실행한다[1].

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

- `-S`는 프로젝트의 맨 위 디렉터리, `-B`는 빌드 디렉터리이며 없으면 만든다. `-G`는 생성기를 고른다[1]. `-G`를 생략하면 환경 변수 `CMAKE_GENERATOR`가 정한 생성기를 쓰고, 이 변수가 없으면 CMake에 내장된 기본 생성기를 쓴다.
- `cmake --build`는 생성기의 종류와 관계없이 같은 명령으로 빌드한다. Ninja는 빌드 명령마다 `[번호/전체]`를 보이며, 독립된 컴파일을 여러 프로세스로 함께 실행한다.
- 라이브러리의 목적 파일 두 개가 먼저 만들어져 `libnumparse.a`로 묶이고, 그 뒤에 `sum`이 링크된다. 이 순서는 2.2절의 의존 관계에서 나온다.

> **용어 정의:** **소스 밖 빌드(out-of-source build)** 는 목적 파일과 실행 파일 같은 빌드 결과를 소스 디렉터리와 따로 떨어진 빌드 디렉터리에만 만드는 방식으로, 소스 트리를 깨끗하게 유지한다[1].

빌드 디렉터리는 언제 지워도 `cmake -S . -B build`로 다시 만들 수 있으므로 버전 관리에 넣지 않는다(`.gitignore`에 `build/`를 적는다). 3.1절과 3.3절처럼 설정이 다른 빌드를 디렉터리마다 따로 둘 수도 있다.

### 2.5 증분 빌드

> **용어 정의:** **증분 빌드(incremental build)** 는 지난 빌드 뒤에 바뀐 입력과 그 입력에 의존하는 결과만 다시 만드는 빌드이다.

CMake가 생성한 빌드 시스템은 각 소스가 포함하는 헤더를 기록해 두므로, 1.1절의 "무엇을 다시 컴파일할지"를 사람이 추적하지 않아도 된다. 다음은 파일의 수정 시각만 바꾸는 `touch`로 고친 것처럼 만든 뒤 다시 빌드한 결과이다.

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

- 아무것도 바뀌지 않았으면 아무 일도 하지 않는다.
- `parse.h`를 고치면 그것을 포함하는 `parse.cpp`와 `main.cpp`만 다시 컴파일한다. `bounded_stack.cpp`는 `parse.h`를 포함하지 않으므로 그대로 둔다.
- `bounded_stack.cpp`를 고치면 그 파일만 다시 컴파일한다. 헤더가 바뀌지 않았으므로 `main.cpp`는 다시 컴파일할 필요가 없고, 라이브러리를 다시 묶어 `sum`을 다시 링크하기만 한다.

---

<br>

## 3. 빌드 설정

### 3.1 빌드 유형

Ninja와 Makefile 생성기처럼 빌드 디렉터리 하나에 구성을 하나만 두는 생성기에서는 `CMAKE_BUILD_TYPE`으로 빌드 유형을 고른다. 표준 값은 `Debug`, `Release`, `RelWithDebInfo`, `MinSizeRel`이다[6]. 각 유형이 붙이는 플래그는 컴파일러마다 정해져 있으며, Apple clang 21에서 CMake 4.5가 정한 값은 다음과 같다.

| 빌드 유형 | 플래그 | 용도 |
|:-----|:-----|:-----|
| `Debug` | `-g` | 디버거로 한 줄씩 따라가는 개발 |
| `Release` | `-O3 -DNDEBUG` | 배포 |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | 최적화한 프로그램을 디버거나 프로파일러로 볼 때 |
| `MinSizeRel` | `-Os -DNDEBUG` | 실행 파일의 크기를 줄일 때 |

*표 3. 빌드 유형과 Apple clang 21에서의 플래그*

```text
$ cmake -S . -B build-release -G Ninja -DCMAKE_BUILD_TYPE=Release
$ cmake --build build-release
```

`-D`는 CMake의 캐시 변수를 만들거나 바꾼다[1]. 빌드 유형을 지정하지 않으면 도구에 따른 기본값이 쓰이며 흔히 빈 문자열이다[6]. 이때 Apple clang은 최적화와 디버그 정보 없이 컴파일한다. `Release` 계열의 `-DNDEBUG`는 13장 1.3절의 `assert`를 없앤다. 4.2절에서 이것이 테스트에 주는 영향을 본다. 여러 구성을 한 빌드 디렉터리에 두는 생성기에서는 `CMAKE_BUILD_TYPE` 대신 빌드할 때 `cmake --build build --config Release`로 구성을 고른다[1].

### 3.2 컴파일러에 따른 옵션

`-Wall -Wextra`는 GCC와 Clang의 옵션이고, MSVC는 경고 수준을 `/W4`처럼 지정한다. 여러 컴파일러에서 빌드할 프로젝트는 컴파일러를 확인하여 옵션을 고른다.

```cmake
if(MSVC)
  target_compile_options(numparse PRIVATE /W4)
else()
  target_compile_options(numparse PRIVATE -Wall -Wextra)
endif()
```

또 CMake는 컴파일러 확장을 켠 판(`-std=gnu++23`)을 기본으로 쓴다. 타깃의 `CXX_EXTENSIONS` 속성이 기본으로 `ON`이기 때문이며, 표준 기능만 쓰도록 `-std=c++23`을 원하면 이 속성이나 그 초기값인 `CMAKE_CXX_EXTENSIONS`를 `OFF`로 둔다[7].

### 3.3 프로젝트 옵션과 새니타이저 빌드

15장 6절의 새니타이저는 컴파일과 링크 모두에 `-fsanitize=` 옵션이 필요하다. 프로젝트에 켜고 끌 수 있는 옵션을 두면 같은 소스로 보통 빌드와 새니타이저 빌드를 따로 만들 수 있다.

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

- `option()`은 사용자가 고를 수 있는 불리언 옵션을 제공하며, 초기값을 주지 않으면 `OFF`이다[8]. 명령줄의 `-DNUMPARSE_SANITIZE=ON`이 그 값을 바꾼다.
- `add_compile_options`는 그 디렉터리와 그 아래 디렉터리의 타깃을 컴파일할 때 쓰는 옵션을 더한다[9]. 새니타이저는 프로젝트의 모든 타깃(3.4절에서 가져오는 GoogleTest도 포함)이 같은 옵션으로 빌드되는 편이 안전하므로 여기서는 디렉터리 단위의 명령을 쓴다. 한 타깃에만 필요한 옵션은 `target_compile_options`로 주며, CMake 문서도 새로 쓰는 코드에는 이쪽을 권한다[9].
- 이 블록은 타깃을 정의하는 명령보다 앞에 둔다. CMake 4.5.1에서 확인해 보면, `add_compile_options`보다 앞에서 만든 타깃에는 그 옵션이 붙지 않았다.
- 보통 빌드(`build`)와 새니타이저 빌드(`build-asan`)를 디렉터리로 나누면 두 빌드가 서로의 목적 파일을 덮어쓰지 않는다.

### 3.4 외부 라이브러리 가져오기

4.3절의 테스트 프레임워크 GoogleTest는 이 프로젝트 밖의 라이브러리이다. CMake의 FetchContent 모듈은 구성 단계에서 외부 내용을 가져와 프로젝트의 빌드에서 쓸 수 있게 한다[10].

```cmake
include(FetchContent)
FetchContent_Declare(
  googletest
  GIT_REPOSITORY https://github.com/google/googletest.git
  GIT_TAG        063de7e9578f82b369302001269680b4b1553359 # v1.18.0
)
FetchContent_MakeAvailable(googletest)
```

- `FetchContent_Declare`는 내용을 어떻게 가져올지 기록하고, `FetchContent_MakeAvailable`은 그 내용이 이 명령이 끝날 때까지 프로젝트에서 쓸 수 있게 한다[10]. `FetchContent_MakeAvailable`은 CMake 3.14에서 더해졌으므로[10] 2.2절의 `cmake_minimum_required(VERSION 3.14)`가 필요하다. GoogleTest는 이렇게 가져오면 `GTest::gtest_main` 같은 타깃을 만든다.
- `GIT_TAG`에는 GoogleTest v1.18.0 태그가 가리키는 커밋 해시를 적었다. 직접 관리하지 않는 저장소에서 가져올 때는 브랜치나 태그 이름보다 커밋 해시가 더 안전하고, 받은 내용이 기대한 것인지 확인하는 데도 도움이 된다[10]. 태그는 나중에 다른 커밋을 가리키도록 옮겨질 수 있기 때문이다.
- GoogleTest를 쓰려면 C++17 이상이 필요하다[11]. Windows에서 MSVC로 빌드할 때는 GoogleTest의 안내대로 `FetchContent_MakeAvailable` 앞에 `set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)`를 더한다[11].
- 구성할 때 내려받으므로 처음 구성하는 데 네트워크와 시간이 필요하다. 이 예제에서 처음 구성은 네트워크에 따라 5초에서 20초쯤 걸렸고, 받은 소스는 `build/_deps/` 아래에 있다.

### 3.5 `compile_commands.json`

15장 6.4절의 clang-tidy와 편집기의 코드 분석 기능은 파일마다 실제 컴파일 옵션을 알아야 한다. `CMAKE_EXPORT_COMPILE_COMMANDS`를 켜면 CMake는 모든 번역 단위의 정확한 컴파일러 호출을 담은 `compile_commands.json`을 빌드 디렉터리에 만든다. 이 기능은 Makefile 생성기와 Ninja 생성기에서만 동작하고 다른 생성기에서는 무시된다[12].

```text
$ cmake -S . -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

다음은 2.2절의 프로젝트에서 생성된 파일의 일부로, 첫 항목인 `parse.cpp`와 셋째 항목인 `main.cpp`의 앞부분이다. 그 사이의 `bounded_stack.cpp` 항목은 뺐다(경로는 줄였다).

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

두 명령을 비교하면 2.3절의 내용이 그대로 보인다. `PUBLIC`인 `-I.../include`와 `-std=gnu++23`은 `numparse`의 `parse.cpp`와 `sum`의 `main.cpp`에 모두 붙었고, `PRIVATE`인 `-Wall -Wextra`는 `parse.cpp`에만 붙었다.

---

<br>

## 4. 단위 테스트

### 4.1 단위 테스트와 회귀 테스트

> **용어 정의:** **단위 테스트(unit test)** 는 함수나 클래스처럼 프로그램의 작은 단위 하나를 따로 실행하여, 정해 둔 입력에 대해 기대한 결과를 내는지 자동으로 확인하는 테스트이다.

> **용어 정의:** **회귀 테스트(regression test)** 는 코드를 고친 뒤에도 이전에 올바르던 동작이 그대로인지, 한 번 고친 버그가 다시 생기지 않았는지 확인하려고 기존 테스트를 다시 실행하는 것이다.

`sum`을 손으로 실행해 결과를 눈으로 확인하는 것도 시험이지만, 코드를 고칠 때마다 같은 확인을 반복해야 하고 무엇을 확인했는지 남지 않는다. 테스트를 코드로 써 두면 빌드할 때마다 같은 확인을 몇 초 만에 다시 할 수 있다. 버그를 고칠 때는 먼저 그 버그를 재현하는 테스트를 쓰고, 그 테스트가 실패하는 것을 본 뒤 코드를 고쳐 통과시킨다. 그 테스트는 그대로 남아 같은 버그가 돌아오는 것을 막는 회귀 테스트가 된다.

> **[소프트웨어공학]** 소프트웨어공학에서 배우는 테스트 단계에서 단위 테스트는 가장 작은 단위를 따로 검사하는 첫 단계이며, 그 위에 여러 단위를 묶어 검사하는 통합 테스트와 시스템 전체를 검사하는 시스템 테스트가 있다. 이 장의 테스트는 모두 단위 테스트이다.

### 4.2 프레임워크 없는 테스트와 CTest

가장 단순한 테스트는 `assert`로 결과를 확인하는 `main` 함수이다. CTest는 등록된 테스트 프로그램을 실행하여 종료 코드가 0이면 통과, 아니면 실패로 판정한다[13].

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

- `enable_testing()`을 호출해야 CMake가 테스트를 생성한다[13].
- `add_test`의 `COMMAND`에 `add_executable`로 만든 타깃 이름을 쓰면 빌드된 실행 파일의 위치로 바뀐다[13].
- `ctest`는 CMake의 테스트 실행 프로그램이다[14]. `ctest --test-dir build`처럼 테스트를 찾을 빌드 디렉터리를 지정한다.

```text
$ cmake --build build
$ ctest --test-dir build
Test project ~/numparse/build
    Start 1: stack_smoke
1/1 Test #1: stack_smoke ......................   Passed    0.24 sec

100% tests passed out of 1
```

이 방식에는 두 가지 약점이 있다. 첫째, `assert`가 실패하면 프로그램이 그 자리에서 끝나므로 뒤의 검사는 실행되지 않고, 어떤 값이 나왔는지도 알려 주지 않는다. 둘째, 3.1절의 `Release` 빌드에서는 `-DNDEBUG`가 `assert`를 없앤다. `pop()`이 꺼낸 값에 1을 더해 리턴하는 버그를 넣고 두 빌드 유형으로 시험하면 결과가 갈린다.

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

`Release`에서는 `assert(s.pop() == 2)`라는 문장 전체가 사라져 `pop()`이 호출조차 되지 않으므로, 아무것도 검사하지 않은 테스트가 통과한다.

> **주의:** 부수 효과가 있는 식(`s.pop()`처럼 객체를 바꾸는 호출)을 `assert` 안에 쓰면 `NDEBUG`에서 그 효과까지 사라진다. 테스트는 `NDEBUG`와 관계없이 검사하는 테스트 프레임워크의 단언으로 쓴다.

### 4.3 GoogleTest의 기본

테스트 프레임워크는 테스트를 등록하고, 실패해도 다음 검사를 계속하며, 실패한 값을 보고하는 일을 맡는다. GoogleTest에서 테스트 하나는 `TEST(테스트 묶음 이름, 테스트 이름)` 매크로로 정의한다[15]. 두 이름은 C++ 식별자여야 하며 밑줄(`_`)을 넣지 않는다[15].

검사는 단언 매크로로 한다. `EXPECT_*`가 실패하면 치명적이지 않은 실패로 기록하고 그 함수를 계속 실행하며, `ASSERT_*`가 실패하면 치명적인 실패로 기록하고 그 함수를 끝낸다[15][16].

| 단언 | 확인하는 것 |
|:-----|:-----|
| `EXPECT_EQ(a, b)` | `a == b` |
| `EXPECT_NE(a, b)` | `a != b` |
| `EXPECT_TRUE(c)`, `EXPECT_FALSE(c)` | 조건이 참, 거짓 |
| `EXPECT_DOUBLE_EQ(a, b)` | 두 `double`이 4 ULP 안에서 같음 |
| `EXPECT_THROW(s, E)` | 문장 `s`가 `E` 타입의 예외를 던짐 |
| `EXPECT_NO_THROW(s)` | 문장 `s`가 예외를 던지지 않음 |

*표 4. 자주 쓰는 GoogleTest 단언 (`ASSERT_` 형태도 있다)*

단언 뒤에 `<<`로 메시지를 이어 쓰면 실패할 때 함께 출력된다[16]. 다음은 `parse_int`의 테스트이다.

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

- `EXPECT_EQ(parse_int("42"), 42)`는 C++23의 `expected`와 값의 비교를 쓴다. 성공하여 42를 담고 있을 때만 같다.
- 실패를 검사할 때 `parse_int("12ab").error()`를 바로 쓰지 않고 `error_of`를 거친다. 버그 때문에 파싱이 성공하면 성공한 `expected`의 `error()`를 부르게 되어 테스트 자체가 정의되지 않은 동작이 되기 때문이다(15장 2.3절). `error_of`는 성공을 `nullopt`로 바꾸어 비교가 실패하도록 한다.
- GoogleTest는 출력할 줄 모르는 타입의 값을 원시 바이트로 출력한다. 타입과 같은 이름 공간에 `PrintTo`를 정의하면 실패 메시지에 그 함수로 만든 글이 나온다[17].

> **용어 정의:** **테스트 픽스처(test fixture)** 는 여러 테스트가 같은 준비 상태에서 시작하도록 그 상태를 만드는 클래스로, GoogleTest는 `TEST_F`로 정의한 테스트마다 픽스처 객체를 새로 만든다.

비슷한 데이터를 다루는 테스트가 둘 이상이면 픽스처를 쓴다. 테스트마다 새 객체를 쓰므로 한 테스트가 바꾼 상태가 다른 테스트에 영향을 주지 않는다[15]. 다음은 `BoundedStack`의 테스트이다.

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

`PopsInReverseOrder`가 스택을 비워도 `RejectsPushWhenFull`은 새 픽스처에서 시작하므로 가득 찬 스택을 받는다. 테스트는 서로 독립적이고 반복할 수 있어야 한다[15].

테스트 프로그램은 `CMakeLists.txt`에 다음과 같이 더한다.

```cmake
add_executable(numparse_tests
  tests/parse_test.cpp tests/bounded_stack_test.cpp)
target_link_libraries(numparse_tests
  PRIVATE numparse GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(numparse_tests)
```

- `GTest::gtest_main`은 GoogleTest와 함께 모든 테스트를 실행하는 `main` 함수를 제공하므로 테스트 파일에 `main`을 쓰지 않는다.
- `gtest_discover_tests`는 빌드된 테스트 프로그램을 `--gtest_list_tests`로 실행하여 테스트 목록을 얻고, 테스트 하나하나를 CTest의 테스트로 등록한다. 목록을 빌드할 때 얻으므로 테스트를 더하거나 지워도 CMake를 다시 구성할 필요가 없다[18].

지금까지의 조각을 모은 `CMakeLists.txt` 전체는 다음과 같다.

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

### 4.4 테스트의 실행과 실패 보고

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

`gtest_discover_tests`가 등록한 일곱 테스트는 `묶음.이름`으로, `add_test`로 등록한 테스트는 그 이름으로 나온다. 이제 `parse_int`에서 `ptr != last` 검사를 빼는 버그를 넣고 `--output-on-failure`로 실행한다. 이 옵션은 실패한 테스트가 출력한 내용을 보여 준다[14].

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

- 보고는 실패한 단언의 파일과 줄(47행), 비교한 두 식과 각각의 값을 보여 준다. `error_of("12ab")`가 `nullopt`, 곧 파싱이 성공했다는 뜻이므로 `"12ab"`를 수로 받아들인 버그임을 알 수 있다.
- 같은 테스트의 `" 5"`와 `"+5"` 검사는 통과했다. 두 입력은 `from_chars`가 첫 글자에서 실패하므로 `ptr` 검사 없이도 거부되기 때문이다. `EXPECT_EQ`는 실패해도 다음 단언을 계속 실행하므로, 하나의 실행으로 어느 입력이 실패하고 어느 입력이 통과하는지를 함께 볼 수 있다.
- `ctest -R <정규식>`은 이름이 정규식에 맞는 테스트만 실행한다[14]. `ctest --test-dir build -R Stack`은 `FullStackTest`와 `BoundedStackTest`의 세 테스트를 실행하고, 대소문자가 다른 `stack_smoke`는 실행하지 않는다.

### 4.5 시험할 경우의 선택

테스트가 통과했다는 것은 시험한 입력에서 기대한 결과가 나왔다는 뜻일 뿐이다. 그래서 어떤 입력을 고르느냐가 테스트의 가치를 정한다. 입력을 같은 방식으로 처리될 것으로 보이는 무리로 나누고, 무리마다 대표 값과 무리의 경계에 있는 값을 고른다.

> **용어 정의:** **경계값(boundary value)** 은 입력 범위의 양 끝과 그 바로 안팎의 값처럼, 처리 방식이 바뀌는 지점에 있는 입력으로, 비교 연산자나 반복 횟수의 실수가 가장 잘 드러난다.

| 무리 | 고른 입력 | 테스트 |
|:-----|:-----|:-----|
| 보통의 수 | `"42"`, `"-7"`, `"0"` | `ReadsOrdinaryNumbers` |
| `int` 범위의 끝 | `"2147483647"`, `"-2147483648"` | `ReadsTheLimitsOfInt` |
| 범위 바로 밖 | `"2147483648"`, `"-2147483649"` | `RejectsValuesOutsideInt` |
| 빈 입력 | `""` | `RejectsMalformedText` |
| 수가 아닌 글자 | `"12ab"`, `" 5"`, `"+5"` | `RejectsMalformedText` |

*표 5. `parse_int`의 입력 무리와 고른 입력*

`BoundedStack`에서는 비어 있는 상태와 가득 찬 상태가 경계이다. 가득 찬 스택에 넣기, 빈 스택에서 꺼내기는 예외를 던지는 오류 경로이며, 보통의 사용에서는 거의 지나지 않으므로 테스트가 일부러 지나가게 해야 한다. 15장 6.5절에서 본 것처럼 새니타이저와 강화 모드도 테스트가 지나간 경로의 오류만 찾으므로, 경계값과 오류 경로를 지나는 테스트가 도구의 효과를 정한다.

> **핵심:** 대표 값 하나, 경계의 양쪽, 빈 입력, 잘못된 입력, 예외를 던지는 경로를 테스트마다 확인한다. 버그를 찾으면 그 입력을 회귀 테스트로 더한다.

### 4.6 새니타이저를 켠 시험

정의되지 않은 동작은 테스트가 통과하는 가운데 숨어 있을 수 있다. 다음은 `pop()`을 잘못 고친 것이다. 원소를 먼저 지우고, 지운 자리를 읽어 리턴한다.

```cpp
int BoundedStack::pop() {
    if (data_.empty())
        throw std::out_of_range("stack is empty");
    data_.pop_back();
    return data_.data()[data_.size()];  // the removed element
}
```

`pop_back()`으로 소멸한 원소를 읽는 것은 정의되지 않은 동작이지만, 그 메모리는 `vector`가 확보해 둔 용량 안에 있고 값도 그대로 남아 있어 보통 빌드에서는 맞는 값이 나온다. 그래서 보통 빌드의 테스트는 모두 통과한다.

```text
$ cmake --build build && ctest --test-dir build
...
100% tests passed out of 8
```

3.3절의 새니타이저 빌드로 같은 테스트를 실행하면 결과가 다르다(호출 스택은 줄였다).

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

- ASan은 `vector`가 할당한 12바이트(`int` 3개의 용량) 영역의 8바이트 지점, 곧 현재 크기 밖에 있는 세 번째 원소의 자리를 읽었다고 보고하며, 이를 `container-overflow`로 분류한다. 읽은 곳은 `pop()`의 22행, 그 메모리를 할당한 곳은 생성자의 `reserve`(9행)이다.
- 테스트가 실패로 바뀌었으므로, 이 버그는 새니타이저 빌드에서 테스트를 돌리는 한 숨을 수 없다.
- 새니타이저 빌드는 느리므로, 평소에는 보통 빌드로 테스트를 자주 실행하고 새니타이저 빌드의 테스트는 변경을 합치기 전에 실행하는 식으로 나누어 쓸 수 있다.

> **주의:** 이 버그를 고친 원래의 `pop()`은 `int top = data_.back();`으로 값을 먼저 복사한 뒤 `pop_back()`을 호출한다. 원소를 지운 뒤에 그 원소를 가리키는 참조, 포인터, 반복자를 쓰지 않는다는 15장 4.4절의 규칙과 같은 문제이다.

---

<br>

## 개념 적용

**T/F 점검:**

| 문장 | 판단과 근거 |
|:-----|:-----|
| CMake는 `CMakeLists.txt`를 읽어 직접 컴파일러를 호출하는 빌드 도구이다. | **F.** CMake는 Ninja나 Makefile 같은 고유 빌드 시스템의 입력 파일을 생성하고, 컴파일 명령은 그 빌드 도구가 실행한다(1.2절). |
| `target_link_libraries(sum PRIVATE numparse)`만 적어도 `sum`은 `numparse`의 `include` 디렉터리를 쓸 수 있다. | **T.** `numparse`가 `include`를 `PUBLIC`으로 지정했으므로 그 사용 요구 사항이 `numparse`를 링크하는 `sum`에 전달된다(2.3절). |
| 헤더 파일 하나를 고치면 프로젝트의 모든 소스 파일이 다시 컴파일된다. | **F.** 빌드 시스템은 그 헤더를 포함하는 소스만 다시 컴파일하며, 2.5절에서 `parse.h`를 고쳤을 때 `bounded_stack.cpp`는 다시 컴파일되지 않았다. |
| `CMAKE_BUILD_TYPE=Release`로 빌드한 테스트에서도 `assert`는 검사된다. | **F.** `Release`는 `-DNDEBUG`를 붙이므로 `assert` 문장이 통째로 사라지고, 그 안의 호출도 실행되지 않는다(3.1절, 4.2절). |
| `EXPECT_EQ`가 실패하면 그 테스트 함수는 그 자리에서 끝난다. | **F.** `EXPECT_*`는 치명적이지 않은 실패로 기록하고 계속 실행하며, 함수를 끝내는 것은 `ASSERT_*`이다(4.3절). |
| 같은 픽스처를 쓰는 `TEST_F` 테스트들은 하나의 픽스처 객체를 차례로 이어 쓴다. | **F.** GoogleTest는 테스트마다 픽스처 객체를 새로 만들어 테스트끼리 영향을 주지 않게 한다(4.3절). |
| 보통 빌드에서 모든 테스트가 통과하면 그 코드에는 정의되지 않은 동작이 없다. | **F.** 4.6절의 `pop()`은 정의되지 않은 동작이 있는데도 보통 빌드의 테스트를 모두 통과했고, 새니타이저 빌드에서만 드러났다. |
| 직접 관리하지 않는 저장소를 FetchContent로 가져올 때는 `GIT_TAG`에 브랜치 이름보다 커밋 해시를 쓰는 편이 낫다. | **T.** 커밋 해시는 가리키는 내용이 바뀌지 않아 더 안전하고, 받은 내용이 기대한 것인지 확인하는 데 도움이 된다(3.4절). |

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:-----|
| 빌드 시스템 | 소스로부터 실행 파일과 라이브러리를 만드는 규칙을 기술하며, 바뀐 입력에 의존하는 결과만 다시 만든다. |
| CMake와 생성기 | `CMakeLists.txt`로부터 Ninja, Makefile, Visual Studio, Xcode 같은 고유 빌드 시스템의 입력 파일을 생성한다. |
| 타깃 | `add_library`와 `add_executable`로 정의하는 실행 파일이나 라이브러리이며, 의존 관계는 `target_link_libraries`로 나타낸다. |
| 사용 요구 사항 | `PUBLIC`은 자신과 자신을 쓰는 타깃에, `PRIVATE`은 자신에게만, `INTERFACE`는 쓰는 타깃에만 포함 경로와 옵션을 적용한다. |
| 구성과 빌드 | `cmake -S . -B build`로 빌드 시스템을 생성하고 `cmake --build build`로 빌드하며, 빌드 결과는 소스 밖의 빌드 디렉터리에만 둔다. |
| 증분 빌드 | 각 소스가 포함하는 헤더를 기록해 두어 고친 파일과 그 파일에 의존하는 결과만 다시 만든다. |
| 빌드 유형 | `Debug`, `Release`, `RelWithDebInfo`, `MinSizeRel`이 최적화와 디버그 정보를 정하며, `Release` 계열은 `NDEBUG`로 `assert`를 없앤다. |
| 프로젝트 옵션 | `option()`으로 켜고 끌 수 있는 설정을 두고 `-D`로 바꾸며, 설정이 다른 빌드는 빌드 디렉터리를 나눈다. |
| FetchContent | 구성 단계에서 외부 라이브러리를 가져와 타깃으로 쓰게 하며, 가져올 판은 커밋 해시로 고정한다. |
| `compile_commands.json` | 모든 번역 단위의 실제 컴파일 명령을 기록하여 clang-tidy 같은 도구가 쓴다. |
| 단위 테스트와 회귀 테스트 | 작은 단위의 동작을 코드로 확인하고, 고친 뒤에도 이전 동작과 고친 버그가 유지되는지 다시 실행한다. |
| CTest | 등록된 테스트를 실행하여 종료 코드 0을 통과로 판정하며, `--output-on-failure`와 `-R`로 보고와 대상을 조절한다. |
| GoogleTest의 단언 | `EXPECT_*`는 실패해도 계속하고 `ASSERT_*`는 그 함수를 끝내며, 실패한 식과 값을 보고한다. |
| 테스트 픽스처 | `TEST_F` 테스트마다 새 객체를 만들어 같은 준비 상태에서 독립적으로 시작하게 한다. |
| 경계값 | 범위의 끝과 그 바로 안팎, 빈 입력, 잘못된 입력, 예외 경로를 골라 시험한다. |
| 새니타이저를 켠 시험 | 보통 빌드에서 통과하는 정의되지 않은 동작도 새니타이저 빌드의 테스트에서 실패로 드러난다. |

---

<br>

## 점검 문제

1. **증분 빌드:** 2.2절의 프로젝트(테스트가 없는 것)를 빌드한 뒤 `bounded_stack.h`만 고치고 다시 빌드한다. 다시 컴파일되는 소스 파일과 다시 만들어지는 결과물을 쓰라.

   <details>
   <summary>정답</summary>

   `bounded_stack.h`를 포함하는 `src/bounded_stack.cpp`와 `app/main.cpp`가 다시 컴파일된다. `src/parse.cpp`는 그 헤더를 포함하지 않으므로 다시 컴파일되지 않는다. 그 뒤 `libnumparse.a`가 다시 묶이고 `sum`이 다시 링크된다.

   </details>

2. **포함 경로의 범위:** `target_include_directories(numparse PUBLIC include)`를 `PRIVATE`로 바꾸면 어느 단계에서 어떤 오류가 나는가? 왜 `PUBLIC`이어야 하는가?

   <details>
   <summary>정답</summary>

   `numparse`의 두 소스는 그대로 컴파일되지만, `sum`의 `main.cpp`를 컴파일할 때 `'numparse/bounded_stack.h' file not found` 오류가 난다. `PRIVATE`은 `numparse`를 빌드할 때만 포함 경로를 쓰고 `numparse`를 쓰는 타깃에는 전달하지 않기 때문이다. 라이브러리를 쓰는 쪽도 그 헤더를 포함하므로 포함 경로는 `PUBLIC`이어야 한다.

   </details>

3. **표준의 판:** `numparse`의 `.cpp` 파일만 C++23 기능을 쓰고 헤더는 C++17만 쓴다면 `target_compile_features`의 범위를 어떻게 정하는가? 이 장의 `parse.h`에서는 왜 그렇게 할 수 없는가?

   <details>
   <summary>정답</summary>

   구현에만 필요한 요구이므로 `PRIVATE cxx_std_23`으로 둘 수 있다(헤더가 요구하는 C++17은 `PUBLIC cxx_std_17`로 따로 밝힌다). 그러나 이 장의 `parse.h`는 C++23의 `std::expected`를 리턴 타입으로 드러내므로, 그 헤더를 포함하는 `main.cpp`도 C++23으로 컴파일되어야 한다. 그래서 `PUBLIC`이어야 하며, `PRIVATE`이면 `main.cpp`에서 `no template named 'expected'` 오류가 난다.

   </details>

4. **`assert`와 빌드 유형:** 4.2절의 `stack_smoke_test`가 `Debug`에서는 실패하고 `Release`에서는 통과했다. 이유를 설명하고, 이런 일을 막는 방법을 둘 쓰라.

   <details>
   <summary>정답</summary>

   `Release`는 `-DNDEBUG`를 붙여 `assert` 문장을 없애므로, `assert(s.pop() == 2)` 안의 `pop()` 호출까지 사라져 아무것도 검사하지 않는다. 테스트를 `NDEBUG`와 관계없이 검사하는 GoogleTest의 `EXPECT_EQ` 같은 단언으로 쓰고, 부수 효과가 있는 호출은 `int top = s.pop();`처럼 단언 밖에서 실행한 뒤 결과를 검사한다.

   </details>

5. **`EXPECT`와 `ASSERT`:** 다음 테스트에서 첫 단언을 `ASSERT_TRUE`로 쓴 이유를 설명하라.

   ```cpp
   TEST(ParseIntTest, ReadsFortyTwo) {
       auto r = numparse::parse_int("42");
       ASSERT_TRUE(r.has_value());
       EXPECT_EQ(*r, 42);
   }
   ```

   <details>
   <summary>정답</summary>

   `r`이 값을 담지 않았는데 `*r`을 실행하면 정의되지 않은 동작이다(15장 2.3절). `ASSERT_TRUE`는 실패하면 그 테스트 함수를 끝내므로 `*r`에 도달하지 않는다. `EXPECT_TRUE`였다면 실패를 기록한 뒤 `*r`을 실행하게 된다.

   </details>

6. **경계값:** 용량이 2인 `BoundedStack`을 시험할 경우를 경계값과 오류 경로를 중심으로 넷 쓰라.

   <details>
   <summary>정답</summary>

   빈 스택에서 `pop()`하면 `std::out_of_range`를 던진다. 하나를 넣고 꺼내면 그 값이 나오고 다시 비게 된다. 두 개를 넣으면(용량과 같음) 예외 없이 들어가고 `size()`가 2이다. 가득 찬 스택에 하나 더 넣으면 `std::length_error`를 던지고 `size()`는 2 그대로이다. 이 밖에 넣은 역순으로 꺼내지는지도 확인한다.

   </details>

7. **회귀 테스트:** "`parse_int("12ab")`가 오류 대신 12를 리턴한다"는 버그 보고를 받았다. 고치는 순서를 테스트와 함께 쓰라.

   <details>
   <summary>정답</summary>

   먼저 `EXPECT_EQ(error_of("12ab"), ParseError::not_a_number);`처럼 보고를 재현하는 테스트를 쓰고, 실행하여 실패하는 것을 확인한다. 실패하지 않으면 보고를 잘못 재현한 것이다. 다음에 `parse_int`에 `ptr != last` 검사를 넣어 고치고, 그 테스트와 기존 테스트가 모두 통과하는지 확인한다. 그 테스트는 지우지 않고 남겨 같은 버그가 돌아오는지 매번 확인하는 회귀 테스트로 쓴다.

   </details>

8. **새니타이저 빌드:** 4.6절의 잘못된 `pop()`이 보통 빌드의 테스트를 통과한 이유와 새니타이저 빌드에서 실패한 이유를 쓰고, 새니타이저 빌드를 `build`가 아닌 별도 디렉터리에 두는 이유를 쓰라.

   <details>
   <summary>정답</summary>

   `pop_back()`으로 지운 원소의 메모리는 `vector`의 용량 안에 남아 있고 값도 바뀌지 않아, 보통 빌드에서는 그 자리를 읽어도 맞는 값이 나온다. 새니타이저 빌드에서는 ASan이 크기 밖의 용량 영역을 읽는 것을 `container-overflow`로 보고하고 프로그램을 중단시켜 테스트가 실패한다. 새니타이저 빌드는 컴파일과 링크 옵션이 다르므로 같은 디렉터리에 두면 목적 파일이 섞이거나 서로를 덮어쓴다. 디렉터리를 나누면 두 빌드를 각각 증분 빌드로 유지할 수 있다.

   </details>

---

<br>

## 참고 문헌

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
