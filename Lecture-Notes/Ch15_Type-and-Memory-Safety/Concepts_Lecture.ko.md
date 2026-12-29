# 15장 — 타입 안전성과 메모리 안전성

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **최종 수정일:** 2026-12-29

> **학습 목표:**
> 1. 정의되지 않은 동작을 구현 정의 동작, 지정되지 않은 동작, 오류 동작과 구별하고 앞선 장에서 본 예를 그 종류로 분류할 수 있다
> 2. `std::optional`과 `std::expected`로 값이 없거나 실패할 수 있는 결과를 타입으로 나타내고 검사하여 꺼낼 수 있다
> 3. `std::variant`와 `std::visit`로 정해진 여러 타입 가운데 하나를 담고, 빠뜨린 경우를 컴파일러가 찾게 할 수 있다
> 4. `std::string_view`와 `std::span`이 가리키는 원본의 수명을 따져 댕글링 뷰를 찾고 고칠 수 있다
> 5. 경계 검사, 표준 라이브러리의 강화 모드, 새니타이저, 정적 분석이 각각 찾는 오류와 한계를 설명하고 상황에 맞게 고를 수 있다

---

## 목차

- [1. 정의되지 않은 동작](#1-정의되지-않은-동작)
  - [1.1 표준이 정하는 동작의 종류](#11-표준이-정하는-동작의-종류)
  - [1.2 정의되지 않은 동작을 전제한 최적화](#12-정의되지-않은-동작을-전제한-최적화)
  - [1.3 앞선 장에서 본 정의되지 않은 동작](#13-앞선-장에서-본-정의되지-않은-동작)
- [2. 값이 없거나 실패할 수 있는 결과](#2-값이-없거나-실패할-수-있는-결과)
  - [2.1 특별한 리턴값의 한계](#21-특별한-리턴값의-한계)
  - [2.2 `std::optional`의 접근 방법](#22-stdoptional의-접근-방법)
  - [2.3 `std::expected`](#23-stdexpected)
  - [2.4 실패할 수 있는 단계의 연결](#24-실패할-수-있는-단계의-연결)
  - [2.5 실패를 알리는 방법의 비교](#25-실패를-알리는-방법의-비교)
- [3. 정해진 타입 가운데 하나를 담는 `std::variant`](#3-정해진-타입-가운데-하나를-담는-stdvariant)
  - [3.1 `union`의 위험](#31-union의-위험)
  - [3.2 `std::variant`와 `std::visit`](#32-stdvariant와-stdvisit)
  - [3.3 검사하는 접근과 빠뜨린 경우의 검출](#33-검사하는-접근과-빠뜨린-경우의-검출)
  - [3.4 가상 함수와의 비교](#34-가상-함수와의-비교)
- [4. 소유하지 않는 뷰의 수명](#4-소유하지-않는-뷰의-수명)
  - [4.1 `std::string_view`](#41-stdstring_view)
  - [4.2 `std::span`](#42-stdspan)
  - [4.3 댕글링 뷰의 두 경우](#43-댕글링-뷰의-두-경우)
  - [4.4 뷰를 안전하게 쓰는 규칙](#44-뷰를-안전하게-쓰는-규칙)
- [5. 경계 검사와 표준 라이브러리의 강화](#5-경계-검사와-표준-라이브러리의-강화)
  - [5.1 `at()`과 `operator[]`](#51-at과-operator)
  - [5.2 표준 라이브러리의 강화 모드](#52-표준-라이브러리의-강화-모드)
- [6. 오류를 찾는 도구](#6-오류를-찾는-도구)
  - [6.1 컴파일러 경고](#61-컴파일러-경고)
  - [6.2 AddressSanitizer](#62-addresssanitizer)
  - [6.3 UndefinedBehaviorSanitizer](#63-undefinedbehaviorsanitizer)
  - [6.4 정적 분석](#64-정적-분석)
  - [6.5 도구의 선택과 한계](#65-도구의-선택과-한계)
- [개념 적용](#개념-적용)
- [요약](#요약)
- [점검 문제](#점검-문제)
- [참고 문헌](#참고-문헌)

---

<br>

## 1. 정의되지 않은 동작

### 1.1 표준이 정하는 동작의 종류

4장 2.1절과 2.3절은 해제한 메모리를 다시 `delete`하거나 `new[]`로 받은 메모리를 `delete`로 반환하는 일을 정의되지 않은 동작이라고 했다. C++ 표준은 프로그램의 동작을 표준이 얼마나 정해 두는지에 따라 몇 가지로 나눈다[1]. 이 구분을 알아야 "내 컴퓨터에서는 잘 돌았다"가 왜 프로그램이 옳다는 근거가 되지 못하는지 설명할 수 있다.

> **용어 정의:** **비적격 프로그램(ill-formed program)** 은 문법 오류나 컴파일 시간에 진단할 수 있는 의미 오류가 있는 프로그램으로, 표준을 따르는 컴파일러는 반드시 진단 메시지(대개 컴파일 오류)를 낸다.

> **용어 정의:** **구현 정의 동작**(implementation-defined behavior)은 구현(컴파일러, 표준 라이브러리, 실행 환경)마다 다를 수 있지만, 각 구현이 그 동작을 문서로 밝혀야 하는 동작이다.

> **용어 정의:** **지정되지 않은 동작(unspecified behavior)** 은 표준이 허용한 몇 가지 결과 가운데 하나가 일어나지만, 구현이 어느 쪽인지 문서로 밝히지 않아도 되는 동작이다.

> **용어 정의:** **오류 동작(erroneous behavior)** 은 C++26에 들어온 분류로, 잘못된 코드에서 생기며 결과는 오류값(erroneous value)이 되고, 구현은 이를 진단하도록 권장되며 그 자리에서 실행을 멈출 수도 있는 동작이다.

> **용어 정의:** **정의되지 않은 동작(undefined behavior, UB)** 은 표준이 프로그램의 동작에 아무 제약도 두지 않는 경우로, 컴파일러는 이를 진단하지 않아도 되고 번역된 프로그램은 의미 있는 일을 하지 않아도 된다.

| 분류 | 표준이 정하는 것 | 예 |
|:-----|:-----|:-----|
| 비적격 | 컴파일러가 진단해야 한다 | 선언하지 않은 이름의 사용, 축소 변환이 있는 중괄호 초기화(14장 9.3절) |
| 구현 정의 | 구현이 동작을 정하고 문서로 밝힌다 | `std::size_t`의 타입, 한 바이트의 비트 수, `bad_alloc::what()`의 문자열 |
| 지정되지 않음 | 허용된 결과 가운데 하나이며 문서로 밝히지 않아도 된다 | `f(a(), b())`에서 `a()`와 `b()`의 계산 순서, 같은 내용의 문자열 리터럴이 같은 주소인지 |
| 오류 동작 (C++26) | 결과는 오류값이고 진단이 권장된다 | 초기화하지 않은 지역 변수의 값 읽기 |
| 정의되지 않음 | 아무 제약이 없다 | 배열 범위 밖 접근, 부호 있는 정수의 오버플로, 널 포인터 역참조, 데이터 경쟁 |

*표 1. 표준이 정하는 동작의 종류와 예*

이 밖에 **진단이 필요 없는 비적격(ill-formed, no diagnostic required)** 이라는 분류도 있다. 하나의 정의 규칙(ODR)을 여러 번역 단위에 걸쳐 어기는 것처럼 일반적으로는 진단할 수 없는 오류이며, 그런 프로그램을 실행하면 동작이 정의되지 않는다[1]. 1장 4.5절의 번역 단위마다 따로 컴파일하는 구조가 이런 오류를 컴파일러가 보지 못하게 만든다.

초기화하지 않은 지역 변수를 읽는 일은 C++23까지 정의되지 않은 동작이었고, 1장 4.6절의 `int y;` 예제가 이 경우이다. C++26은 이를 오류 동작으로 바꾸었으며[1], C++26으로 다시 컴파일하는 것만으로 이 범주의 취약점을 없애는 변화이다[2]. 다만 오류 동작도 잘못된 코드라는 점은 같으므로, 변수는 선언할 때 초기화한다.

### 1.2 정의되지 않은 동작을 전제한 최적화

정의되지 않은 동작은 "이상한 값이 나온다"가 아니라 "어떤 결과도 보장되지 않는다"는 뜻이다. 올바른 C++ 프로그램에는 정의되지 않은 동작이 없으므로, 최적화를 켠 컴파일러는 정의되지 않은 동작이 일어나지 않는다고 보고 코드를 바꿀 수 있다[1]. 다음 함수는 `x`에 1을 더하면 `x`보다 커지는지 묻는다.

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

| 컴파일 | `will_grow(5)` | `will_grow(INT_MAX)` |
|:-----|:-----|:-----|
| Apple clang 21, `-O0` | 1 | 0 |
| GCC 16, `-O0` | 1 | 1 |
| Apple clang 21, `-O2` | 1 | 1 |
| GCC 16, `-O2` | 1 | 1 |

*표 2. 같은 소스의 컴파일러와 최적화 옵션별 출력*

- Apple clang의 `-O0`은 덧셈을 그대로 실행한다. `INT_MAX + 1`은 2의 보수 하드웨어에서 `INT_MIN`이 되므로 비교가 거짓이 되어 0을 출력한다.
- 최적화를 켜면 두 컴파일러 모두 `x + 1 > x`를 언제나 참으로 바꾼다. 부호 있는 정수의 덧셈은 오버플로하지 않는다고 가정해도 되므로, 이 식은 수학의 부등식처럼 언제나 참이기 때문이다. GCC는 `-O0`에서도 이 단순화를 한다.
- 결과적으로 같은 소스가 컴파일러와 옵션에 따라 다른 값을 낸다. 어느 쪽도 컴파일러의 잘못이 아니며, 잘못은 오버플로가 일어날 수 있는 식을 쓴 소스에 있다. 디버그 빌드에서 시험을 통과한 프로그램이 최적화 빌드에서 다르게 동작하는 흔한 원인이 이것이다.

고치려면 오버플로가 일어나기 전에 비교한다. `x`가 최댓값이 아닐 때만 1을 더해도 커지므로 `return x < INT_MAX;`로 쓰면 덧셈 자체가 없어진다. 부호 없는 정수(`unsigned`)의 산술은 2ⁿ으로 나눈 나머지로 정의되어 있어 최댓값을 넘으면 0부터 다시 시작하며, 정의되지 않은 동작이 아니다.

> **[컴퓨터구조]** 컴퓨터구조에서 배우는 2의 보수 표현에서 32비트 덧셈기는 `0x7FFFFFFF + 1`을 `0x80000000`, 곧 -2147483648로 만든다. 하드웨어는 이렇게 값을 감싸지만, C++ 표준은 부호 있는 정수의 오버플로를 정의되지 않은 동작으로 두므로 컴파일러는 이 감싸기를 전제하지 않고 위와 같이 식을 바꿀 수 있다.

### 1.3 앞선 장에서 본 정의되지 않은 동작

앞선 장들의 여러 실수가 같은 범주에 든다. 표 3은 그 실수들을 모으고, 이 장의 어느 절이 그 실수를 막거나 찾는 방법을 다루는지 함께 보인다.

| 실수 | 예 | 다룬 곳 | 막거나 찾는 방법 |
|:-----|:-----|:-----|:-----|
| 해제한 메모리의 사용 | `delete p;` 뒤의 `*p` | 4장 4.2절 | 스마트 포인터(4장 6절), 6.2절 |
| `delete`의 오용 | 이중 `delete`, `new[]`와 `delete`의 혼용 | 4장 4.4절 | 스마트 포인터, 6.2절 |
| 지역 변수에 대한 참조의 리턴 | `int& f() { int x; return x; }` | 5장 5.1절 | 6.1절, 6.2절 |
| 범위 밖 원소 접근 | 원소가 3개인 `v`의 `v[3]` | 10장 4.2절 | 5절 |
| 무효화된 반복자의 사용 | `insert` 뒤에 이전 반복자로 접근 | 10장 11.1절 | 4.2절, 6.2절 |
| 비가상 소멸자를 통한 `delete` | `Base*`로 파생 객체를 `delete` | 9장 3.1절 | 가상 소멸자, 6.1절 |
| 0으로 나누기 | `x / 0` | 1장 4.2절 | 6.3절 |
| 비어 있는 `optional`의 역참조 | 값이 없는 `o`의 `*o` | 10장 8.5절 | 2.2절, 5.2절 |
| 부호 있는 정수의 오버플로 | `INT_MAX + 1` | 1.2절 | 6.3절 |

*표 3. 앞선 장의 정의되지 않은 동작과 이 장의 대응*

이 실수들은 두 부류로 나뉜다. 하나는 타입이 막을 수 있는 실수로, 값이 없을 수 있음을 타입에 드러내거나(2절) 담을 수 있는 타입을 정해 두면(3절) 컴파일러가 잘못된 접근을 거부하거나 검사하는 접근만 남는다. 다른 하나는 수명과 범위의 실수로, 타입만으로는 막기 어려워 수명 규칙을 지키고(4절) 실행 중 검사(5절)와 도구(6절)로 찾는다.

---

<br>

## 2. 값이 없거나 실패할 수 있는 결과

### 2.1 특별한 리턴값의 한계

10장 8.5절의 `findIndex`는 찾지 못했을 때 `-1` 같은 특별한 값을 리턴하는 대신 `std::optional<int>`를 리턴했다. 특별한 값으로 실패를 알리는 방식에는 세 가지 약점이 있다.

- 호출한 쪽이 검사를 잊어도 컴파일러가 알려 주지 않는다. `-1`을 그대로 첨자로 쓰면 범위 밖 접근이 된다.
- 특별한 값이 정상 결과와 겹칠 수 있다. C 표준 라이브러리의 `atoi`는 변환할 수 없는 문자열에 0을 리턴하므로, `atoi("0")`과 `atoi("abc")`를 리턴값만으로 구별할 수 없다. 또 결과가 `int`의 범위를 넘으면 동작이 정의되지 않는다[3].
- 실패의 이유를 담을 자리가 없다. 빈 문자열인지, 숫자가 아닌지, 범위를 넘었는지를 구별하려면 전역 변수나 출력 매개변수 같은 다른 통로가 필요하다.

13장 5.5절은 실패를 알리는 방법으로 예외, 리턴값과 `optional`, 스트림 상태, `assert`, `exit`를 비교했다. 이 절은 그 가운데 리턴값으로 알리는 방식을 타입으로 안전하게 만드는 두 도구, `std::optional`과 `std::expected`를 다룬다.

### 2.2 `std::optional`의 접근 방법

`std::optional<T>`는 `T`의 값 하나를 담거나 비어 있는 객체이다(C++17)[4]. 값을 꺼내는 방법은 네 가지이며, 비어 있을 때의 결과가 서로 다르다.

| 접근 | 값이 있을 때 | 비어 있을 때 |
|:-----|:-----|:-----|
| `o.has_value()`, `if (o)` | `true` | `false` |
| `o.value()` | 값의 참조 | `std::bad_optional_access` 예외 |
| `o.value_or(d)` | 값의 복사본 | `d` |
| `*o`, `o->m` | 값의 참조, 멤버 | C++23까지 정의되지 않은 동작, C++26에서 강화된 구현이면 계약 위반 |

*표 4. `std::optional`의 접근 방법과 비어 있을 때의 결과*

`*o`는 검사하지 않는 접근이므로 바로 앞에서 `if (o)`로 확인한 자리에서만 쓴다. 확인하지 않았다면 `value()`나 `value_or()`를 쓴다[5]. C++26의 강화된 구현(5.2절)에서는 비어 있는 `optional`의 `*o`가 정의되지 않은 동작 대신 계약 위반으로 처리된다[5].

```cpp
std::optional<int> idx = findIndex(v, 99);    // from Chapter 10
if (idx)
    std::cout << v[*idx] << '\n';             // checked just above
int i = idx.value_or(-1);                      // explicit default
```

### 2.3 `std::expected`

`optional`은 값이 없다는 사실만 알릴 뿐 이유를 담지 못한다. C++23의 `std::expected<T, E>`는 성공하면 `T`의 값을, 실패하면 `E`의 오류값을 담는다[6]. 다음은 문자열을 `int`로 바꾸며 실패의 이유를 세 가지로 구별하는 함수이다.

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

- `return value;`처럼 `T`를 리턴하면 성공한 `expected`가 되고, `return std::unexpected(e);`로 리턴하면 오류를 담은 `expected`가 된다. `std::unexpected`로 감싸는 이유는 `T`와 `E`가 같은 타입이어도 성공과 실패를 구별하기 위해서이다.
- `std::from_chars`(C++17)는 로캘에 따라 달라지지 않고, 메모리를 할당하지 않으며, 예외를 던지지 않는다. 정수를 읽을 때 앞의 공백을 건너뛰지 않고 `+` 부호도 받지 않는다. 숫자를 하나도 읽지 못하면 `ec`가 `errc::invalid_argument`, 범위를 넘으면 `errc::result_out_of_range`가 되며, 두 경우 모두 `value`는 바뀌지 않는다[7].
- `"12ab"`는 `12`까지 읽고 `ptr`이 `a`를 가리키므로 `ptr != last`로 걸러 낸다. 13장 4.2절의 `stoi("12x")`가 12를 리턴하고 멈추는 것과 달리, 문자열 전체가 수인지 확인한다.
- `r.error()`는 오류를 담고 있을 때만 쓴다. `value()`는 오류를 담고 있으면 `std::bad_expected_access` 예외를 던지고, `*r`은 오류를 담고 있을 때 쓰면 정의되지 않은 동작이다[6]. 접근 방법의 규칙은 표 4의 `optional`과 같다.

> **용어 정의:** **`std::expected<T, E>`** 는 C++23의 클래스 템플릿으로, 기대한 `T`의 값이나 예상하지 못한 `E`의 오류값 가운데 정확히 하나를 언제나 담으며, 둘 다 담지 않은 상태는 없다.

### 2.4 실패할 수 있는 단계의 연결

실패할 수 있는 단계가 여럿 이어지면 단계마다 `if (!r)`을 쓰는 코드가 길어진다. C++23은 `optional`과 `expected`에 연결 연산을 더했다[6]. `and_then(f)`는 성공했을 때만 `expected`를 리턴하는 다음 단계 `f`를 부르고, `transform(f)`는 성공했을 때만 값에 `f`를 적용하며, 실패는 두 연산을 그대로 지나간다. 다음은 2.3절의 `parse_int`에 나이의 범위 검사를 잇는 예이다.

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

`"200"`은 `parse_int`를 통과하지만 `check_age`에서 `out_of_range`(열거자 값 2)가 되고, `"abc"`는 첫 단계에서 `not_a_number`(1)가 되어 뒤의 두 단계를 건너뛴다. 오류를 바꾸는 `transform_error`와 실패했을 때만 부르는 `or_else`도 있다[6].

### 2.5 실패를 알리는 방법의 비교

| 방법 | 실패의 이유 | 검사를 잊었을 때 | 어울리는 경우 |
|:-----|:-----|:-----|:-----|
| 특별한 리턴값 (`-1`, `nullptr`) | 담지 못한다 | 잘못된 값이 그대로 쓰인다 | C와 함께 쓰는 인터페이스 |
| `std::optional<T>` | 담지 못한다 | `value()`는 예외, `*o`는 정의되지 않은 동작 | 찾기처럼 없음이 정상인 결과 |
| `std::expected<T, E>` | `E`에 담는다 | `value()`는 예외, `*r`은 정의되지 않은 동작 | 입력 검사처럼 실패가 흔하고 이유가 필요한 경우 |
| 예외 (13장) | 예외 객체에 담는다 | 잡지 않으면 `terminate` | 생성자의 실패, 여러 호출 단계를 건너 알려야 하는 드문 실패 |

*표 5. 실패를 알리는 방법의 비교*

> **핵심:** 실패가 호출한 쪽이 당연히 처리해야 하는 정상적인 결과이면 리턴 타입(`optional`, `expected`)에 드러내고, 드물고 그 자리에서 처리할 수 없는 실패이면 예외를 쓴다. 어느 쪽이든 검사하지 않는 접근(`*o`, `*r`)은 검사한 바로 뒤에서만 쓴다.

---

<br>

## 3. 정해진 타입 가운데 하나를 담는 `std::variant`

### 3.1 `union`의 위험

C에서 물려받은 `union`은 여러 멤버가 같은 메모리를 나누어 쓰며, 한 번에 하나의 멤버만 활성 상태이다. 가장 최근에 쓰지 않은 멤버를 읽는 것은 정의되지 않은 동작이다. 많은 컴파일러가 비표준 확장으로 이를 허용하지만, 표준 C++에서는 보장되지 않는다[8].

```cpp
union Number {
    int i;
    float f;
};

Number n;
n.f = 1.5f;            // f is now the active member
int bits = n.i;        // reads the inactive member: undefined
```

`union`은 지금 어느 멤버가 활성인지 기억하지 않으므로, 프로그래머가 별도의 표시 변수를 두고 늘 맞게 갱신해야 한다. 또 `std::string`처럼 생성자와 소멸자가 있는 타입을 멤버로 두면 생성과 소멸도 직접 호출해야 한다. 표준 라이브러리의 `std::variant`는 `union`과 `union`처럼 쓰는 클래스(union-like class)의 많은 쓰임을 대신할 수 있다[8].

### 3.2 `std::variant`와 `std::visit`

`std::variant<T1, T2, ...>`(C++17)는 나열한 타입 가운데 정확히 하나의 값을 담고, 지금 어느 타입을 담고 있는지 스스로 기록한다. 담은 값은 `variant` 객체 안에 들어 있으며, `variant`는 추가로 동적 메모리를 할당하지 않는다[9].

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

- `s.index()`는 지금 담은 타입의 순서(0부터)를 리턴한다. `Circle`은 0, `Rect`는 1이다.
- `std::visit(f, s)`는 `s`가 담은 타입에 맞는 `f`의 `operator()`를 호출한다. `overloaded`는 람다 여러 개를 상속하여 그 `operator()`들을 한 클래스의 중복 함수로 모으는 짧은 템플릿이다(8장의 다중 상속, 14장 8.1절의 함수 객체). 이 형태로 쓰려면 C++20이 필요하며, C++17에서는 추론 지침 한 줄을 더 써야 한다.
- 원주율 `std::numbers::pi`는 C++20의 `<numbers>` 헤더에 있다.

### 3.3 검사하는 접근과 빠뜨린 경우의 검출

| 접근 | 그 타입을 담고 있을 때 | 다른 타입을 담고 있을 때 |
|:-----|:-----|:-----|
| `std::holds_alternative<T>(v)` | `true` | `false` |
| `std::get<T>(v)` | 값의 참조 | `std::bad_variant_access` 예외 |
| `std::get_if<T>(&v)` | 값을 가리키는 포인터 | `nullptr` |
| `std::visit(f, v)` | 담은 타입에 맞는 `f`를 호출 | (해당 없음) |

*표 6. `std::variant`의 접근 방법*

`variant`의 접근에는 `union`처럼 검사 없이 다른 멤버를 읽는 방법이 없다. 또 `visit`에 넘긴 방문자가 어떤 타입을 처리하지 못하면 컴파일 오류가 난다. 3.2절의 `area`에서 `Rect`를 처리하는 람다를 지우고 컴파일하면 Apple clang은 다음과 같이 거부한다.

```text
error: static assertion failed due to requirement 'is_invocable_v<overloaded<(lambda at missing.cpp:15:9)>, const Rect &>': `std::visit` requires the visitor to be exhaustive.
```

새 도형 `Triangle`을 `Shape`에 더하면, 그 타입을 처리하지 않는 모든 `visit` 호출이 컴파일 오류가 되어 고칠 곳을 컴파일러가 모두 알려 준다.

### 3.4 가상 함수와의 비교

같은 문제를 9장처럼 `Shape` 기본 클래스와 가상 함수 `area()`로도 풀 수 있다. 두 방법은 무엇을 쉽게 바꿀 수 있는지가 반대이다.

| 기준 | 가상 함수 (9장) | `std::variant` |
|:-----|:-----|:-----|
| 타입의 집합 | 열려 있다. 기존 코드를 고치지 않고 파생 클래스를 더한다 | 닫혀 있다. 담을 타입을 선언에 모두 적는다 |
| 연산의 추가 | 기본 클래스에 가상 함수를 더하고 모든 파생 클래스를 고친다 | 방문자 함수 하나를 새로 쓴다 |
| 빠뜨린 처리의 검출 | 순수 가상 함수를 오버라이딩하지 않은 클래스는 객체를 만들 수 없다(9장 4.1절) | 방문자가 한 타입이라도 빠뜨리면 컴파일 오류 |
| 객체의 저장 | 대개 포인터로 다루고 동적 할당한다 | 값으로 저장하고 동적 할당하지 않는다 |

*표 7. 가상 함수와 `std::variant`의 비교*

> **핵심:** 담을 타입이 정해져 있고 연산이 자주 늘어나면 `variant`가, 타입이 계속 늘어나고 연산이 정해져 있으면 가상 함수가 어울린다. 어느 쪽이든 "지금 무엇을 담고 있는가"를 프로그래머의 기억이 아니라 타입이 기록한다.

---

<br>

## 4. 소유하지 않는 뷰의 수명

### 4.1 `std::string_view`

`const std::string&` 매개변수에 문자열 리터럴을 넘기면 임시 `std::string`이 만들어지며 문자를 복사한다. C++17의 `std::string_view`는 문자 배열의 시작 주소와 길이만 담는 객체로, `std::string`, 문자열 리터럴, `char` 배열을 복사 없이 같은 방식으로 받는다[10].

> **용어 정의:** **뷰(view)** 는 다른 객체가 소유한 연속된 원소를 복사하지 않고 가리키기만 하는 객체로, 원소의 수명을 늘리지 않는다.

뷰는 원소를 소유하지 않으므로, 뷰가 가리키는 배열보다 오래 살지 않게 하는 책임은 프로그래머에게 있다[10]. 4장 4.2절의 댕글링 포인터와 같은 문제가 포인터 문법 없이 생기는 것이 뷰의 위험이다.

```cpp
std::string_view first_word(std::string_view s) {
    return s.substr(0, s.find(' '));    // a view into s's characters
}
```

`first_word`는 받은 뷰의 일부를 가리키는 새 뷰를 리턴한다. `substr`은 `std::string`의 `substr`과 달리 문자를 복사하지 않으므로 빠르지만, 리턴값도 원래 문자열이 살아 있는 동안만 쓸 수 있다.

### 4.2 `std::span`

C++20의 `std::span<T>`는 `T`의 연속된 원소를 가리키는 뷰로, 배열, `std::vector`, `std::array`를 같은 방식으로 받는다[11]. `span<const int>`로 받으면 원소를 읽기만 한다.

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

- 원소 수를 타입에 넣는 정적 크기(`span<int, 3>`)와 실행 중에 정하는 동적 크기(`span<int>`)가 있다[11].
- `span`은 포인터와 길이를 따로 넘기던 C의 `f(int* p, int n)`를 대신한다. 길이를 잘못 넘기는 실수가 사라진다.
- `span`이 가리키는 원소는 그 원본 컨테이너의 반복자와 같은 조건에서 무효화된다. 10장 11.1절에서 `vector`의 `insert`가 반복자를 무효화한 것처럼, 재할당이 일어나면 그 전에 만든 `span`도 무효가 된다[11].

### 4.3 댕글링 뷰의 두 경우

다음 프로그램은 인자 없이 실행하면 `string_view`의, 인자를 하나 주어 실행하면 `span`의 댕글링을 일으킨다.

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

- **경우 1:** `make_title()`이 리턴한 임시 `std::string`은 18행의 식이 끝날 때 소멸한다. `w`는 그 문자열의 문자를 가리키므로 19행에서는 해제된 메모리를 읽는다. 이 문자열은 길어서 문자를 힙에 두므로, 해제된 힙 메모리를 읽게 된다.
- **경우 2:** `v`의 용량이 3이면 `push_back(4)`가 더 큰 배열을 새로 할당하고 원소를 옮긴 뒤 이전 배열을 해제한다. `s`는 이전 배열을 가리키므로 25행의 `s[0]`은 해제된 메모리를 읽는다.

Apple clang 21로 `-O0` 컴파일해 새니타이저 없이 실행하면 경우 1은 알아볼 수 없는 문자를 출력하고 정상 종료했다. 정의되지 않은 동작이므로 우연히 맞는 값이 나올 수도 있다. 6.2절의 AddressSanitizer로 실행하면 두 경우 모두 `heap-use-after-free`로 멈춘다. 경우 1의 보고는 다음과 같다(주소는 줄였다).

```text
==86780==ERROR: AddressSanitizer: heap-use-after-free on address 0x...
READ of size 15 at 0x... thread T0
    #8 0x... in main dangling.cpp:19
freed by thread T0 here:
    #7 0x... in main dangling.cpp:18
previously allocated by thread T0 here:
    #9 0x... in make_title() dangling.cpp:12
```

보고는 읽은 곳(19행), 해제한 곳(18행), 할당한 곳(12행)을 모두 알려 준다. 읽은 15바이트는 `"Object-Oriented"`의 길이이다. 이 두 경우에 Apple clang 21과 GCC 16은 `-Wall -Wextra`로도 경고하지 않았다.

### 4.4 뷰를 안전하게 쓰는 규칙

```cpp
std::string title = make_title();        // owner lives on
std::string_view w = first_word(title);  // view of a live string

v.push_back(4);
std::span<int> s = v;       // made after the last change to v
```

- **매개변수로 받는 데 쓴다.** 함수가 실행되는 동안 호출한 쪽의 인자는 살아 있으므로, 읽기만 하는 매개변수의 `const std::string&`를 `std::string_view`로, `const std::vector<T>&`를 `std::span<const T>`로 바꾸는 것이 가장 안전한 쓰임이다.
- **리턴하거나 멤버로 저장할 때는 원본의 수명을 따진다.** 뷰를 리턴하는 함수는 리턴값이 무엇의 수명에 묶이는지 주석이나 이름으로 밝히고, 임시 객체를 넘겨 호출하지 않는다. 객체가 오래 들고 있어야 하는 문자열은 `std::string`으로 소유한다.
- **원본을 바꾼 뒤에는 뷰를 다시 만든다.** 재할당이 일어날 수 있는 `push_back`, `insert`, `resize` 뒤에는 그 전에 만든 `span`, 반복자, 포인터를 버린다(10장 11.1절).
- **`std::string`을 `string_view`로 받아 저장한 뒤 그 `string`을 바꾸지 않는다.** 문자열이 늘어나면 재할당으로 뷰가 무효가 된다.

> **주의:** `std::string_view sv = std::string("temp");`처럼 임시 `std::string`으로 뷰를 초기화하면 그 문장이 끝나는 순간 댕글링이 된다. Apple clang 21은 이렇게 바로 보이는 경우에 `-Wdangling-gsl` 경고를 내지만, 4.3절처럼 함수를 한 번 거치면 경고하지 않았다(6.1절).

---

<br>

## 5. 경계 검사와 표준 라이브러리의 강화

### 5.1 `at()`과 `operator[]`

10장 4.2절에서 본 것처럼 `vector`의 `v[i]`는 범위를 검사하지 않고, `v.at(i)`는 범위를 넘으면 `std::out_of_range` 예외를 던진다. `span`은 C++20에서 `operator[]`만 있었고, `at()`은 C++26에서 더해졌다[11].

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

Apple clang 21로 별다른 옵션 없이 컴파일해 실행하면 `out_of_range` 다음 줄에 배열 뒤의 메모리에 있던 값 `0`을 출력하고 정상 종료했다. `v[3]`의 잘못은 실행 결과만으로는 드러나지 않는다.

### 5.2 표준 라이브러리의 강화 모드

`at()`으로 모든 접근을 바꾸지 않고도 `operator[]`의 범위 검사를 켤 수 있다. 표준 라이브러리 구현들은 컴파일할 때 정하는 매크로로 사전 조건 검사를 켜는 방법을 제공한다.

> **용어 정의:** **강화된 구현(hardened implementation)** 은 표준 라이브러리 함수의 사전 조건(범위 안의 첨자, 비어 있지 않은 `optional` 등)을 실행 중에 검사하여, 어기면 정의되지 않은 동작으로 넘어가는 대신 프로그램을 멈추는 표준 라이브러리 구현이다.

LLVM의 표준 라이브러리 libc++는 `_LIBCPP_HARDENING_MODE` 매크로로 네 가지 모드를 고른다[12].

| 모드 | 검사 | 실패했을 때 | 용도 |
|:-----|:-----|:-----|:-----|
| `NONE` | 없음 | (해당 없음) | libc++ 문서의 기본값 |
| `FAST` | 비용이 적고 보안에 중요한 검사(원소 접근의 범위 등) | 즉시 트랩 | 배포 프로그램 |
| `EXTENSIVE` | `FAST`에 정의되지 않은 동작에 대한 검사를 더함 | 즉시 트랩 | 배포 프로그램 |
| `DEBUG` | 경험적 검사까지 모든 검사 | 메시지를 출력하고 종료 | 개발과 시험 (배포용이 아니다) |

*표 8. libc++의 강화 모드*

모드는 `-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_FAST`처럼 지정한다. libc++ 문서가 정한 기본값은 `NONE`이지만, 컴파일러를 배포하는 쪽이 다른 기본값을 정할 수 있다[12]. 5.1절의 프로그램을 `DEBUG` 모드로 컴파일해 실행한 결과는 다음과 같다(경로는 줄였다).

```text
out_of_range
.../__vector/vector.h:414: libc++ Hardening assertion __n < size() failed: vector[] index out of bounds
```

`FAST` 모드에서는 메시지 없이 트랩으로 멈추어 셸이 종료 코드 133(시그널 5, `SIGTRAP`)을 보였다. GCC의 표준 라이브러리 libstdc++는 `_GLIBCXX_ASSERTIONS` 매크로로 문자열 첨자의 검사, 스마트 포인터 역참조의 널 검사 같은 사전 조건 검사를 켠다[13]. 같은 프로그램을 GCC 16과 `-D_GLIBCXX_ASSERTIONS`로 컴파일하면 `Assertion '__n < this->size()' failed.`를 출력하고 중단한다. libstdc++ 문서에 따르면 이 매크로는 최적화 없이 컴파일할 때 기본으로 정의되고 최적화를 켜면 정의되지 않으며[13], 실제로 GCC 16은 옵션 없이 컴파일한 프로그램에서도 검사했고 `-O2`에서는 검사하지 않았다.

C++26은 이런 검사를 표준으로 정했다. 강화된 표준 라이브러리는 `vector`, `span`, `string` 같은 표준 타입의 흔한 범위 접근에 대해 플랫폼에 관계없는 범위 안전성을 보장한다[2]. 표 4의 `optional`의 `*o`처럼, 강화된 구현에서 사전 조건을 어기면 계약 위반이 된다[5].

> **주의:** 강화 모드는 표준 라이브러리 안의 검사이다. 원시 배열의 `a[3]`, 원시 포인터의 산술, 해제한 메모리의 접근은 검사하지 않으므로, 이런 실수는 6.2절의 AddressSanitizer로 찾는다.

---

<br>

## 6. 오류를 찾는 도구

### 6.1 컴파일러 경고

가장 비용이 적은 도구는 1장 4.6절의 경고 옵션이다. 4.4절의 주의 상자처럼 바로 보이는 댕글링은 Apple clang이 경고한다.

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

같은 파일을 GCC 16의 `-Wall -Wextra`로 컴파일하면 경고가 없었다. 또 9장 3.1절처럼 비가상 소멸자를 가진 클래스의 객체를 기본 클래스 포인터로 `delete`하는 코드에는 두 컴파일러 모두 `-Wall -Wextra`에서도 경고하지 않았다. 기본 클래스에 가상 함수가 하나라도 있어야 `-Wall`에서 Apple clang은 `-Wdelete-non-abstract-non-virtual-dtor`, GCC는 `-Wdelete-non-virtual-dtor` 경고를 낸다. 어떤 실수를 경고하는지는 컴파일러와 판, 코드의 모양에 따라 다르므로, 경고가 없다는 것은 오류가 없다는 근거가 되지 못한다. 경고를 켜는 것은 시작일 뿐이며, 경고로 찾지 못하는 오류는 아래의 도구로 찾는다.

### 6.2 AddressSanitizer

> **용어 정의:** **새니타이저(sanitizer)** 는 컴파일러가 프로그램에 검사 코드를 넣어, 실행 중에 특정 종류의 오류가 일어나는 순간 그 위치와 원인을 보고하게 하는 도구이다.

4장 4.4절과 5장 5.5절에서 쓴 AddressSanitizer(ASan)는 메모리 오류를 찾는 새니타이저이다. Clang 문서에 따르면 다음 오류를 찾으며, 보통 프로그램이 2배쯤 느려진다[14].

- 힙, 스택, 전역 변수의 범위 밖 접근
- 해제한 메모리의 사용(use-after-free)
- 리턴한 함수의 지역 변수 사용(use-after-return)과 유효 범위를 벗어난 지역 변수 사용(use-after-scope)
- 이중 해제, 잘못된 해제
- 메모리 누수(실험적 기능)

```text
$ clang++ -std=c++20 -g -O1 -fno-omit-frame-pointer \
      -fsanitize=address dangling.cpp -o dangling
$ ./dangling
```

`-fsanitize=address`가 ASan을 켠다. `-O1` 이상은 적당한 속도를, `-fno-omit-frame-pointer`는 더 나은 호출 스택을 위한 것이고[14], `-g`는 보고에 소스 파일과 줄 번호를 넣는다. 누수 검사는 Linux에서는 기본으로 켜져 있고, macOS에서는 `ASAN_OPTIONS=detect_leaks=1`로 켠다[14]. 4장 4.4절의 `alloc_dealloc_mismatch=1`처럼 다른 검사도 `ASAN_OPTIONS`로 조절한다.

### 6.3 UndefinedBehaviorSanitizer

UndefinedBehaviorSanitizer(UBSan)는 정의되지 않은 동작을 찾는 빠른 새니타이저이며 `-fsanitize=undefined`로 켠다[15]. 이 묶음에는 부호 있는 정수의 오버플로, 널 포인터, 정렬, 시프트, 배열의 범위(`bounds`), 값을 리턴하지 않는 함수의 끝(`return`), 도달할 수 없는 코드(`unreachable`), 부동소수점에서 정수로의 변환 오버플로 같은 검사가 들어 있다. 1.2절의 프로그램을 UBSan으로 실행하면 다음과 같다.

```text
$ clang++ -std=c++20 -O2 -fsanitize=undefined overflow.cpp -o overflow
$ ./overflow
overflow.cpp:5:14: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior overflow.cpp:5:14
1 0
```

- 보고는 `runtime error:`로 시작하고 파일, 줄, 열을 알려 준다. 5행 14열은 `x + 1`이다.
- UBSan은 대부분의 검사에서 보고한 뒤 실행을 계속한다. 그래서 마지막 줄의 출력이 이어진다. `-fno-sanitize-recover=...`로 지정하면 보고한 뒤 프로그램을 끝낸다[15].
- 부호 없는 정수의 오버플로(`unsigned-integer-overflow`)는 이 묶음에 들어 있지 않다. 정의되지 않은 동작이 아니기 때문이며, 의도하지 않은 경우가 많으므로 따로 켤 수 있다[15].

ASan과 UBSan은 `-fsanitize=address,undefined`로 함께 켤 수 있어, 시험을 실행하는 빌드에 둘을 함께 쓰는 경우가 많다(16장 4.6절).

### 6.4 정적 분석

새니타이저는 실행한 경로의 오류만 찾는다. 정적 분석은 프로그램을 실행하지 않고 소스를 분석한다.

> **용어 정의:** **정적 분석(static analysis)** 은 프로그램을 실행하지 않고 소스 코드나 중간 표현을 분석하여 오류일 가능성이 있는 곳을 찾는 방법이다.

Clang Static Analyzer는 C, C++, Objective-C 프로그램의 버그를 찾는 소스 분석 도구로, 기호 실행에 기반하여 경로를 구별하고 함수 경계를 넘어 분석한다[16]. 다음 함수는 `early`가 참일 때만 해제한 메모리를 읽는다.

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

`-Wall -Wextra`는 아무 경고도 내지 않았지만, 분석기는 `early`가 참인 경로를 따라가 5행의 해제 후 사용을 찾았다. 시험이 `read_after_free(false)`만 호출하면 ASan도 이 오류를 보지 못한다. clang-tidy는 Clang 기반의 린터로, 흔한 실수 유형을 찾는 `bugprone-`, C++ Core Guidelines의 규칙을 검사하는 `cppcoreguidelines-`, 새 문법으로 바꾸기를 권하는 `modernize-`, Clang Static Analyzer의 검사를 실행하는 `clang-analyzer-` 같은 검사 묶음을 제공한다[17]. clang-tidy는 파일마다 컴파일 옵션이 필요하여, 16장 3.5절의 `compile_commands.json`을 읽는다[17].

### 6.5 도구의 선택과 한계

| 도구 | 찾는 오류 | 언제 | 비용 |
|:-----|:-----|:-----|:-----|
| 컴파일러 경고 | 바로 보이는 실수 | 컴파일할 때 | 거의 없음 |
| 정적 분석 | 실행하지 않은 경로의 오류 포함 | 컴파일할 때 | 분석 시간, 잘못된 경보 |
| 강화 모드 | 표준 라이브러리의 사전 조건 위반 | 실행할 때 | 작음 (`FAST`) |
| AddressSanitizer | 범위 밖 접근, 해제 후 사용, 이중 해제, 누수 | 실행할 때 | 보통 2배 느려짐 |
| UndefinedBehaviorSanitizer | 오버플로, 널, 시프트 등 정의되지 않은 동작 | 실행할 때 | 작음 |
| ThreadSanitizer | 데이터 경쟁 | 실행할 때 | 보통 5\~15배 느려짐 |

*표 9. 오류를 찾는 도구의 비교*

ThreadSanitizer(TSan)는 여러 스레드가 같은 메모리에 동기화 없이 접근하는 데이터 경쟁을 찾으며 `-fsanitize=thread`로 켠다. 보통 5\~15배 느려지고 메모리를 5\~10배 더 쓴다[18]. Apple clang 21은 `-fsanitize=address`와 `-fsanitize=thread`를 함께 지정하면 컴파일을 거부하므로, TSan은 따로 빌드해 실행한다.

이 도구들에는 공통된 한계가 있다.

- **실행 중 도구는 실행한 경로만 본다.** ASan, UBSan, TSan, 강화 모드는 그 실행에서 일어난 오류만 보고한다. 보고가 없다는 것은 시험한 입력에서 오류가 드러나지 않았다는 뜻일 뿐이다. 시험이 경계값과 오류 경로를 지나가야 도구가 쓸모 있다(16장 4.5절).
- **정적 분석은 틀릴 수 있다.** 실제로는 일어나지 않는 경로를 오류로 보고하기도 하고, 분석 범위 밖의 오류는 놓친다.
- **어느 도구도 설계를 대신하지 않는다.** 4장 6절의 스마트 포인터, 이 장의 `optional`, `expected`, `variant`처럼 잘못된 코드를 쓰기 어렵게 만드는 타입이 먼저이고, 도구는 남은 실수를 찾는 그물이다.

> **핵심:** 타입으로 막을 수 있는 실수는 타입으로 막고(2\~3절), 수명은 규칙으로 지키며(4절), 남은 실수는 경고, 정적 분석, 강화 모드, 새니타이저를 켠 시험으로 찾는다(5\~6절).

---

<br>

## 개념 적용

**T/F 점검:**

| 문장 | 판단과 근거 |
|:-----|:-----|
| 정의되지 않은 동작이 있는 프로그램도 `-O0`에서 원하는 결과가 나오면 `-O2`에서도 같은 결과가 나온다. | **F.** 최적화는 정의되지 않은 동작이 없다고 가정하고 코드를 바꾸므로, 1.2절의 `will_grow(INT_MAX)`는 옵션에 따라 0과 1로 달라졌다. |
| 부호 없는 정수의 덧셈이 최댓값을 넘는 것은 정의되지 않은 동작이다. | **F.** 부호 없는 산술은 2ⁿ으로 나눈 나머지로 정의되어 있으며, 그래서 UBSan의 `undefined` 묶음에도 들어 있지 않다(1.2절, 6.3절). |
| `std::expected<int, E>`의 `value()`를 오류를 담은 객체에 호출하면 정의되지 않은 동작이다. | **F.** `value()`는 `std::bad_expected_access` 예외를 던지고, 정의되지 않은 동작은 검사하지 않는 `*r`이다(2.3절). |
| `std::get<T>(v)`는 `v`가 `T`를 담고 있지 않으면 `nullptr`를 리턴한다. | **F.** `std::get`은 `std::bad_variant_access`를 던지고, `nullptr`를 리턴하는 것은 `std::get_if`이다(3.3절). |
| `std::visit`의 방문자가 `variant`의 한 타입을 처리하지 않으면 컴파일 오류가 난다. | **T.** 방문자는 모든 타입에 대해 호출할 수 있어야 하므로 빠뜨린 타입이 있으면 컴파일러가 거부한다(3.3절). |
| `std::string_view`는 가리키는 문자열을 복사해 두므로 원본이 사라져도 쓸 수 있다. | **F.** 뷰는 시작 주소와 길이만 담고 원소를 소유하지 않으므로 원본보다 오래 쓰면 댕글링이 된다(4.1절). |
| `vector`에 `push_back`을 한 뒤에도 그 전에 만든 `span`은 언제나 유효하다. | **F.** 재할당이 일어나면 원소가 새 배열로 옮겨지고 이전 배열을 가리키는 `span`은 무효가 된다(4.2절, 4.3절). |
| AddressSanitizer로 시험을 실행해 오류가 보고되지 않으면 프로그램에 메모리 오류가 없다. | **F.** 새니타이저는 실행한 경로의 오류만 보고하므로, 6.4절의 `read_after_free(true)` 같은 경로를 시험이 지나지 않으면 찾지 못한다(6.5절). |

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:-----|
| 동작의 분류 | 표준은 비적격(진단 필수), 구현 정의(문서화), 지정되지 않음(허용된 결과 중 하나), 오류 동작(C++26, 진단 권장), 정의되지 않음(제약 없음)을 구별한다. |
| 정의되지 않은 동작과 최적화 | 컴파일러는 정의되지 않은 동작이 없다고 가정하므로, 같은 소스가 컴파일러와 최적화 옵션에 따라 다른 결과를 낼 수 있다. |
| 오류 동작 | C++26부터 초기화하지 않은 지역 변수를 읽는 일은 정의되지 않은 동작이 아니라 진단이 권장되는 오류 동작이다. |
| 특별한 리턴값의 한계 | 검사를 잊어도 컴파일러가 알리지 않고, 정상 값과 겹칠 수 있으며, 실패의 이유를 담지 못한다. |
| `std::optional` | 값이 있거나 없음을 타입에 담으며, `value()`는 예외를, `value_or()`는 기본값을 주고 `*o`는 검사한 뒤에만 쓴다. |
| `std::expected` | 기대한 값이나 오류값 가운데 하나를 담아 실패의 이유를 리턴하며, `std::unexpected`로 오류를 만든다. |
| `std::from_chars` | 공백과 `+`를 받지 않고 예외를 던지지 않으며, `ec`와 `ptr`로 실패와 읽은 위치를 알려 준다. |
| 연결 연산 | `and_then`과 `transform`은 성공했을 때만 다음 단계를 실행하고 실패는 그대로 넘긴다. |
| `union`의 위험 | 활성 멤버를 기록하지 않으며, 최근에 쓰지 않은 멤버를 읽으면 정의되지 않은 동작이다. |
| `std::variant` | 정해진 타입 가운데 하나를 담고 담은 타입을 기록하며, 동적 할당을 하지 않는다. |
| `std::visit` | 담은 타입에 맞는 함수를 호출하고, 처리하지 않은 타입이 있으면 컴파일 오류를 낸다. |
| 가상 함수와 `variant` | 타입이 늘어나면 가상 함수가, 연산이 늘어나면 `variant`가 고칠 곳이 적다. |
| 뷰 | `string_view`와 `span`은 원소를 소유하지 않으므로 원본보다 오래 살면 댕글링이 된다. |
| 뷰의 규칙 | 매개변수로 받는 데 쓰고, 리턴하거나 저장할 때는 원본의 수명을 따지며, 원본을 바꾼 뒤에는 다시 만든다. |
| 경계 검사 | `at()`은 범위를 검사해 예외를 던지고, `operator[]`는 검사하지 않는다. |
| 강화 모드 | libc++의 `_LIBCPP_HARDENING_MODE`와 libstdc++의 `_GLIBCXX_ASSERTIONS`가 표준 라이브러리의 사전 조건을 실행 중에 검사하며, C++26은 이를 강화된 구현으로 표준화했다. |
| 새니타이저 | ASan은 메모리 오류를, UBSan은 정의되지 않은 동작을, TSan은 데이터 경쟁을 실행 중에 보고한다. |
| 정적 분석 | Clang Static Analyzer와 clang-tidy는 실행하지 않은 경로의 오류도 찾지만 잘못된 경보를 낼 수 있다. |
| 도구의 한계 | 실행 중 도구는 실행한 경로만 보므로, 시험이 경계값과 오류 경로를 지나가야 한다. |

---

<br>

## 점검 문제

1. **동작의 분류:** 다음을 표 1의 분류로 나누라. (가) `sizeof(long)`의 값, (나) `f(g(), h())`에서 `g`와 `h` 중 먼저 호출되는 함수, (다) `int a[3]; a[3] = 1;`, (라) C++26에서 `int x; int y = x;`의 둘째 문장, (마) `int m = INT_MIN; m - 1`, (바) `unsigned u = 0; u - 1`

   <details>
   <summary>정답</summary>

   (가)는 구현 정의이다. 정수 타입의 크기는 구현이 정하고 밝힌다. (나)는 지정되지 않은 동작이다. 함수 인자의 계산 순서는 표준이 정하지 않는다. (다)는 범위 밖 접근이므로 정의되지 않은 동작이다. (라)는 C++26에서 오류 동작이다. (마)는 부호 있는 정수의 오버플로이므로 정의되지 않은 동작이다. (바)는 부호 없는 산술이므로 정의되어 있으며 결과는 `UINT_MAX`이다.

   </details>

2. **최적화와 오버플로:** 다음 함수는 `x`가 `int`의 최댓값인지 검사하려고 쓴 것이다. 최적화를 켰을 때 어떤 결과가 나올 수 있는지 설명하고 고치라.

   ```cpp
   bool is_max(int x) { return x + 1 < x; }
   ```

   <details>
   <summary>정답</summary>

   컴파일러는 부호 있는 정수의 덧셈이 오버플로하지 않는다고 가정할 수 있으므로 `x + 1 < x`를 언제나 거짓으로 바꿀 수 있다. 그러면 `is_max(INT_MAX)`도 `false`를 리턴한다. 덧셈 없이 `return x == INT_MAX;`로 쓴다.

   </details>

3. **`parse_int`의 결과:** 2.3절의 `parse_int`에 `"007"`, `"-0"`, `"1e3"`, `"-2147483649"`, `"+5"`를 넘기면 각각 무엇을 리턴하는가?

   <details>
   <summary>정답</summary>

   `"007"`은 앞의 0을 받아들여 7, `"-0"`은 0이다. `"1e3"`은 `1`까지만 읽고 `ptr`이 `e`를 가리키므로 `not_a_number`이다. `"-2147483649"`는 `int`의 최솟값보다 작으므로 `out_of_range`이다. `"+5"`는 `from_chars`가 `+` 부호를 받지 않아 숫자를 하나도 읽지 못하므로 `not_a_number`이다.

   </details>

4. **`optional`의 접근:** `std::optional<int> o;`(비어 있음)에 대해 `o.value()`, `o.value_or(5)`, `*o`가 각각 어떻게 되는지 쓰라.

   <details>
   <summary>정답</summary>

   `o.value()`는 `std::bad_optional_access` 예외를 던진다. `o.value_or(5)`는 5를 리턴한다. `*o`는 C++23까지 정의되지 않은 동작이고, C++26에서 강화된 구현이면 계약 위반으로 처리된다. 강화하지 않은 구현에서는 여전히 정의되지 않은 동작이다.

   </details>

5. **`variant`의 접근:** `std::variant<int, std::string> v = std::string("hi");`일 때 `v.index()`, `std::get_if<int>(&v)`, `std::get<int>(v)`의 결과를 쓰라.

   <details>
   <summary>정답</summary>

   `v`는 두 번째 타입인 `std::string`을 담으므로 `v.index()`는 1이다. `std::get_if<int>(&v)`는 `int`를 담고 있지 않으므로 `nullptr`를 리턴한다. `std::get<int>(v)`는 `std::bad_variant_access` 예외를 던진다.

   </details>

6. **멤버로 저장한 뷰:** 다음 코드의 `lg.log("started");`는 무엇을 출력하는가? 문제를 설명하고 고치라.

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
   <summary>정답</summary>

   `name_`은 `make_logger`의 지역 변수 `name`의 문자를 가리키는데, `name`은 `make_logger`가 끝날 때 소멸한다. 따라서 `log`는 해제된 메모리를 읽는 정의되지 않은 동작이며, 출력은 보장되지 않는다. AddressSanitizer로 실행하면 `Logger::log`에서 `heap-use-after-free`가 보고된다. 객체가 오래 들고 있어야 하므로 멤버를 `std::string name_;`으로 바꾸어 문자열을 소유하게 한다. 생성자의 매개변수는 `std::string_view`로 두어도 된다.

   </details>

7. **리턴한 `span`:** 다음 함수의 문제를 설명하고 고치라.

   ```cpp
   std::span<const int> first_two(std::vector<int> v) {
       return std::span<const int>(v).first(2);
   }
   ```

   <details>
   <summary>정답</summary>

   `v`는 값으로 받은 매개변수라 호출한 쪽의 `vector`를 복사한 함수 자신의 객체이며, 늦어도 호출한 식이 끝날 때 소멸한다. 리턴한 `span`은 소멸한 복사본의 원소를 가리키므로, 호출한 쪽이 그 `span`을 쓰면 해제된 메모리를 읽는다. 매개변수를 `const std::vector<int>& v`나 `std::span<const int> v`로 바꾸면 리턴한 `span`이 호출한 쪽의 `vector`를 가리키므로, 그 `vector`가 살아 있고 바뀌지 않는 동안 쓸 수 있다.

   </details>

8. **도구의 선택:** 다음 상황마다 가장 먼저 쓸 도구를 고르라. (가) 두 스레드가 같은 카운터를 잠금 없이 증가시키는지 의심된다. (나) 반복문의 `int` 누적 합이 오버플로하는지 확인하려 한다. (다) 시험이 지나가지 않는 오류 처리 경로에 해제 후 사용이 있는지 찾으려 한다. (라) 배포하는 프로그램에서 적은 비용으로 `vector`의 첨자 범위를 검사하려 한다.

   <details>
   <summary>정답</summary>

   (가)는 데이터 경쟁이므로 ThreadSanitizer이다. (나)는 부호 있는 정수의 오버플로이므로 UndefinedBehaviorSanitizer이다. (다)는 실행되지 않는 경로이므로 새니타이저로는 찾을 수 없고, Clang Static Analyzer 같은 정적 분석을 쓴다. (라)는 libc++의 `FAST` 강화 모드나 libstdc++의 `_GLIBCXX_ASSERTIONS`처럼 표준 라이브러리의 강화 모드를 쓴다.

   </details>

---

<br>

## 참고 문헌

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
