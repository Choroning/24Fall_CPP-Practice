# HW5 과제 해설 — 참조 리턴과 복사 생성자

[레포지토리 안내](../../README.ko.md) | [English](Assignment-Explanation.md) | [한국어](Assignment-Explanation.ko.md)

> **최종 수정일:** 2026-12-29
>
> 명품 C++ Programming, 황기태, Ch 5

> **학습 목표:**
> 1. 참조를 리턴하는 멤버 함수를 연결하여 호출할 때 각 호출이 어느 객체에 작용하는지 설명하고, 값으로 리턴할 때의 결과와 비교할 수 있다
> 2. 포인터 멤버를 가진 클래스에서 컴파일러가 만드는 디폴트 복사 생성자가 어떻게 동작하고 어떤 문제를 일으키는지 설명할 수 있다
> 3. 새 메모리를 할당하고 내용을 복사하는 깊은 복사 생성자를 작성할 수 있다
> 4. 메모리 오류의 종류를 구분하고 `leaks`와 AddressSanitizer의 보고로 그 원인을 찾을 수 있다

**문항 출처:** 이종욱 교수, 컴퓨터언어실습Ⅱ (DCCS104-03)

---

## 목차

- [1. 과제 구성과 실행 방법](#1-과제-구성과-실행-방법)
- [2. Q1. 값을 누적하는 Accumulator 클래스](#2-q1-값을-누적하는-accumulator-클래스)
  - [2.1 요구 사항](#21-요구-사항)
  - [2.2 설계와 해결 방법](#22-설계와-해결-방법)
  - [2.3 실행 결과와 검토](#23-실행-결과와-검토)
- [3. Q2. 깊은 복사 생성자를 갖춘 Book 클래스](#3-q2-깊은-복사-생성자를-갖춘-book-클래스)
  - [3.1 요구 사항](#31-요구-사항)
  - [3.2 설계와 해결 방법](#32-설계와-해결-방법)
  - [3.3 실행 결과와 검토](#33-실행-결과와-검토)

---

<br>

## 1. 과제 구성과 실행 방법

> **풀어 보기:** 이 문서는 정답과 풀이를 담고 있다. 먼저 [과제 안내문](Original/Assignment.ko.md)의 문제를 직접 풀어 본 뒤 읽는다.

이 과제는 5장의 참조 리턴과 복사 생성자를 연습한다. Q1과 Q2는 10주차 강의자료의 [실습 2]와 [실습 3]이다. 과제 안내문은 [`Original/Assignment.ko.md`](Original/Assignment.ko.md)에 있고, 각 코드를 처음부터 끝까지 따라가는 설명은 [HW5 코드 총정리](Code-Walkthrough.ko.md)에 있다.

```text
Coursework/HW05_Reference-Return-and-Copy-Constructors/
├── Original/
│   ├── Assignment.md        # assignment handout (English)
│   └── Assignment.ko.md     # assignment handout (Korean)
└── Solution/
    ├── Q1.cpp               # the Accumulator class that returns a reference to itself
    └── Q2.cpp               # the Book class with a deep copy constructor
```

*그림 1. HW5 과제의 디렉토리 구성*

각 풀이는 C++11 이상의 표준으로 다음과 같이 컴파일하고 실행한다.

```bash
cd Coursework/HW05_Reference-Return-and-Copy-Constructors/Solution
g++ -std=c++17 -Wall -o q2 Q2.cpp
./q2
```

Xcode에서 실행할 때 콘솔의 마지막 줄에 나타나는 `Program ended with exit code: 0`은 프로그램이 출력한 것이 아니라 Xcode가 프로그램이 끝난 뒤 표시하는 문구이다. 두 `main()`에는 `return` 문이 없지만, C++에서는 `main()`의 끝에 도달하면 0을 리턴한 것으로 처리하므로 종료 코드는 0이다.

---

<br>

## 2. Q1. 값을 누적하는 Accumulator 클래스

### 2.1 요구 사항

주어진 선언대로 `Accumulator` 클래스를 구현하여, `acc.add(5).add(6).add(7);`처럼 `add()`를 이어서 호출한 문장이 `acc`의 `value`를 10에서 28로 바꾸게 한다. 생성자와 `get()`은 선언에 몸체까지 주어졌으므로, 작성할 부분은 리턴 타입이 `Accumulator&`인 `add(int n)`의 정의이다.

### 2.2 설계와 해결 방법

입출력을 위해 `<iostream>`을 포함하고, `using namespace std;`로 표준 네임스페이스를 기본으로 쓴다. `Accumulator` 클래스는 값을 누적하는 객체를 표현하며, 누적값을 저장하는 `value`를 `private` 멤버로 두어 바깥에서 직접 접근하지 못하게 한다. 클래스에서 접근 지정자 없이 선언한 멤버는 `private`이다. `public` 아래에는 생성자, `add()`, `get()`을 둔다.

- **생성자:** 매개변수 `value`를 멤버 변수 `value`에 대입한다. 두 이름이 같으므로 `this->value`로 멤버 변수를 가리켜 매개변수와 구분한다.
- **`add(n)`:** 클래스 밖에서 `Accumulator::`를 붙여 정의하였다. `value`에 `n`을 더한 뒤 `*this`, 즉 `add()`를 호출한 객체 자신을 참조로 리턴한다.
- **`get()`:** 현재 `value`를 리턴한다.

`main()`은 초기값 10으로 객체 `acc`를 만들고, `add()`를 이어서 호출하여 5, 6, 7을 차례로 더한 뒤 `get()`으로 최종값 28을 출력한다. `acc.add(5).add(6).add(7)`은 왼쪽부터 계산된다. `acc.add(5)`가 `acc` 자신에 대한 참조를 리턴하므로 그 결과에 대한 `.add(6)`은 다시 `acc`의 멤버 함수 호출이 되고, `.add(7)`도 마찬가지이다. 이처럼 함수가 리턴한 객체에 대해 다음 함수를 이어서 호출하는 방식을 **체이닝(chaining)** 이라 한다. 참조를 리턴하는 함수의 결과는 복사본이 아니라 현존하는 객체 자체를 가리킨다([5장 3.3절](../../Lecture-Notes/Ch05_Functions-and-Copy-Control/Concepts_Lecture.ko.md#33-참조-리턴)).

리턴 타입의 `&`가 이 동작을 결정한다. `add()`를 `Accumulator add(int n)`으로 선언하여 값으로 리턴하면 컴파일은 되지만 출력은 15이다. 첫 번째 `acc.add(5)`는 `acc`에 작용하여 `value`를 15로 만들지만, 리턴되는 것은 `acc`의 복사본인 임시 객체이다. 따라서 `.add(6)`과 `.add(7)`은 그 임시 객체의 값을 21, 28로 바꾼 뒤 문장이 끝날 때 임시 객체와 함께 사라지고, `acc.get()`은 15를 리턴한다. 리턴 타입을 `void`로 하면 `acc.add(5);`처럼 따로 호출하는 것은 되지만, `void`에는 멤버 함수를 호출할 수 없으므로 연결한 호출은 컴파일 오류가 된다.

### 2.3 실행 결과와 검토

```text
28
```

이 프로그램은 동적 메모리를 쓰지 않으며, `acc`는 `main()`이 끝날 때 자동으로 소멸한다.

---

<br>

## 3. Q2. 깊은 복사 생성자를 갖춘 Book 클래스

### 3.1 요구 사항

책의 제목을 동적으로 할당한 문자열로, 가격을 정수로 저장하는 `Book` 클래스에 대해 네 물음에 답한다. 물음과 답이 있는 곳은 다음과 같다.

| 물음 | 내용 | 답 |
|:-----|:-----|:-----|
| 1) | 생성자, 소멸자, `set()`의 구현 | `Q2.cpp`의 22\~26행, 32\~35행, 36\~43행 |
| 2) | 컴파일러가 추가하는 디폴트 복사 생성자의 코드 | 3.2절의 답 |
| 3) | 복사 생성자를 정의하지 않을 때 생기는 문제 | 3.2절의 답 |
| 4) | 오류가 생기지 않는 복사 생성자의 정의 | `Q2.cpp`의 27~31행 |

*표 1. Q2의 물음과 답의 위치*

### 3.2 설계와 해결 방법

입출력과 문자열 처리를 위해 `<iostream>`과 `<cstring>`을 포함하고, `using namespace std;`로 표준 네임스페이스를 기본으로 쓴다. `Book` 클래스는 책을 표현하며, `private` 멤버로 제목 `title`과 가격 `price`를 둔다. `title`은 제목 문자열을 동적으로 할당받아 그 시작 주소를 저장하는 `char` 포인터이다. `public` 아래에는 생성자, 복사 생성자, 소멸자, `set()`, `show()`를 둔다.

- **생성자:** 받은 제목의 길이에 문자열 끝의 널 문자 자리 하나를 더한 `strlen(title) + 1`바이트를 `new char []`로 할당하고, `strcpy()`로 제목을 복사한 뒤 가격을 저장한다. 매개변수와 멤버의 이름이 같으므로 `this->`로 멤버를 가리킨다.
- **복사 생성자:** 원본 객체 `b`의 가격을 복사하고, `b.title`의 길이만큼 새 메모리를 할당하여 문자열의 내용을 복사한다. 원본과 사본이 각자의 메모리를 가지므로 **깊은 복사(deep copy)** 이며, 물음 4)의 답이다([5장 4.5절](../../Lecture-Notes/Ch05_Functions-and-Copy-Control/Concepts_Lecture.ko.md#45-깊은-복사)).
- **소멸자:** `title`이 가리키는 메모리를 `delete []`로 해제하도록 작성하였다. 조건문에 오류가 있으며 3.3절에서 다룬다.
- **`set()`:** 새 제목이 기존 제목보다 길면 기존 메모리를 해제하고 새 길이에 맞게 다시 할당한다. 길지 않으면 기존 메모리를 그대로 쓴다. 이어서 제목을 복사하고 가격을 바꾼다.
- **`show()`:** 제목과 가격을 `명품c++ 10000원` 형식으로 출력한다.

`main()`은 `cpp`를 만들고, `Book java = cpp;`로 `cpp`를 복사하여 `java`를 만든다. 같은 클래스의 객체로 새 객체를 초기화하므로 복사 생성자가 호출된다([5장 4.1절](../../Lecture-Notes/Ch05_Functions-and-Copy-Control/Concepts_Lecture.ko.md#41-개념)). 이어서 `java.set()`으로 `java`의 제목과 가격을 바꾸고 두 책을 출력한다. 프로그램이 끝나면 두 객체의 소멸자가 생성의 역순으로 호출된다.

물음 2)에 대한 답은, 컴파일러가 만드는 디폴트 복사 생성자가 멤버 대 멤버 복사를 수행하며 다음 코드와 같다는 것이다.

```cpp
Book::Book(Book& b) {
    title = b.title;
    price = b.price;
}
```

물음 3)에 대한 답은 다음과 같다. 위의 디폴트 복사 생성자에서 `title`은 포인터이므로 얕은 복사만 수행되어 `title`이 가리키는 주소만 복사되고, 동적으로 할당된 내용은 복사되지 않는다. 소멸자가 한 객체의 `title`을 `delete`한 뒤 다른 객체의 `title`을 다시 `delete`하면 같은 메모리를 두 번 삭제하게 되며, 답은 이를 메모리 누수라고 불렀다.

두 답은 다음과 같이 보완할 수 있다.

- **디폴트 복사 생성자의 원형:** 멤버 단위 복사라는 답은 맞다([5장 4.2절](../../Lecture-Notes/Ch05_Functions-and-Copy-Control/Concepts_Lecture.ko.md#42-디폴트-복사-생성자)). 다만 표준 C++에서 컴파일러가 암시적으로 선언하는 복사 생성자는 모든 멤버를 `const` 객체에서 복사할 수 있으면 `Book(const Book&)` 형태이며, `char*`와 `int` 멤버는 이 조건을 만족한다. 그래서 디폴트 복사 생성자로는 `const Book` 객체도 복사할 수 있지만, `Book(Book&)`만 정의한 클래스에서는 `const Book` 객체를 복사하면 "no matching constructor" 오류가 난다. 두 객체 사이에서 하는 일, 즉 `title`과 `price`를 그대로 복사하는 일은 같다.
- **문제의 이름:** 같은 메모리를 두 번 해제하는 것은 메모리 누수가 아니라 **이중 해제(double free)** 이다. 메모리 누수는 해제하지 않은 메모리가 남는 것이고, 이중 해제는 이미 해제한 메모리를 다시 해제하는 것으로, 결과가 정의되지 않은 동작이며 대개 프로그램이 비정상 종료된다([5장 4.3절](../../Lecture-Notes/Ch05_Functions-and-Copy-Control/Concepts_Lecture.ko.md#43-얕은-복사의-문제)).
- **이 `main()`에서 먼저 생기는 문제:** 이 `main()`에서는 이중 해제보다 앞서 해제된 메모리의 사용이 생긴다. `"명품자바"`는 UTF-8로 12바이트이고 `"명품c++"`는 9바이트이므로, `java.set()`은 `cpp`와 공유하던 메모리를 해제하고 `java`에만 새 메모리를 할당한다. 그러면 `cpp.title`은 해제된 메모리를 가리키는 **댕글링 포인터(dangling pointer)** 가 되고, `cpp.show()`가 그 메모리를 읽는다([4장 4.2절](../../Lecture-Notes/Ch04_Pointers-Arrays-and-Dynamic-Memory/Concepts_Lecture.ko.md#42-댕글링-포인터)). 이 상황은 3.3절의 끝에 적은 방법으로 재현할 수 있다.

코드를 더 견고하게 만들려면 다음 세 가지를 고려할 수 있다.

- **`const char*` 매개변수:** 문자열 리터럴의 타입은 `const char[N]`이며, 이를 `char*`로 바꾸는 변환은 C++11 표준에서 삭제되었다. Apple clang은 확장으로 받아들이고 `-Wwritable-strings` 경고를 내지만, Visual Studio 2022의 표준 준수 모드(`/permissive-`)는 이 변환을 오류로 처리한다. 과제 안내문이 Visual Studio 2022에서 `const`를 추가해야 할 수 있다고 한 것은 이 변환 때문이다. 생성자와 `set()`의 매개변수를 `const char* title`로 바꾸면 47행과 49행의 두 경고가 사라진다.
- **`const` 참조를 받는 복사 생성자:** 복사 생성자는 원본을 바꾸지 않으므로 `Book(const Book& b)`로 선언하면 `const` 객체와 임시 객체로부터도 복사할 수 있다([5장 5.3절](../../Lecture-Notes/Ch05_Functions-and-Copy-Control/Concepts_Lecture.ko.md#53-복사-생성자의-매개변수는-참조)).
- **대입 연산자:** 깊은 복사 생성자가 있어도 이미 만든 객체끼리 `java = cpp;`로 치환하면 컴파일러가 만든 디폴트 대입 연산자가 포인터 값만 복사한다. 소멸자가 올바르게 해제하는 `Book`이라면 두 소멸자가 같은 메모리를 해제하므로 AddressSanitizer가 이중 해제를 보고하고, `java`가 원래 가리키던 메모리는 누수된다. 포인터 멤버를 가진 클래스는 복사 생성자, 소멸자와 함께 대입 연산자도 작성해야 한다([5장 2.3절](../../Lecture-Notes/Ch05_Functions-and-Copy-Control/Concepts_Lecture.ko.md#23-객체-치환)).

### 3.3 실행 결과와 검토

```text wide-ok
명품c++ 10000원
명품자바 12000원
```

`java`의 제목을 바꾼 뒤에도 `cpp`의 제목이 그대로인 것은 복사 생성자가 깊은 복사를 했기 때문이다. `-Wall`의 경고 두 개는 47행과 49행에서 문자열 리터럴을 `char*` 매개변수에 넘기기 때문이며, 3.2절처럼 `const char*`로 고치면 사라진다.

이 코드를 메모리 검사 도구로 실행하면 다음과 같이 보고된다.

- **AddressSanitizer와 UndefinedBehaviorSanitizer:** 오류가 보고되지 않는다. 복사 생성자가 깊은 복사를 하므로 해제된 메모리를 읽거나 같은 메모리를 두 번 해제하는 일이 없다.
- **`leaks --atExit`:** 블록 2개, 합계 64바이트의 누수가 보고된다. 하나는 생성자가 `cpp`의 제목에 할당한 메모리이고, 다른 하나는 `set()`이 `java`의 새 제목에 할당한 메모리이다. 복사 생성자가 `java`에 할당한 메모리는 `set()`이 해제했으므로 남지 않는다.

누수의 원인은 32~35행 소멸자의 조건문 `if (!title)`이다. 이 조건은 `title`이 널 포인터일 때만 참이므로, 제목이 할당되어 있는 보통의 경우에는 `delete []`가 실행되지 않는다. 널 포인터를 검사하려면 조건이 `if (title)`이어야 하지만, `delete []`에 널 포인터를 넘기면 아무 일도 하지 않으므로 조건 없이 `delete [] title;`만 쓰면 된다([4장 4.3절](../../Lecture-Notes/Ch04_Pointers-Arrays-and-Dynamic-Memory/Concepts_Lecture.ko.md#43-소멸자의-책임)). 이렇게 고치면 출력은 같고 `leaks`는 누수를 보고하지 않는다.

물음 3)의 상황은 27~31행의 복사 생성자와 17행의 선언을 지우고 디폴트 복사 생성자로 실행하여 확인할 수 있다.

- **AddressSanitizer:** `cpp.show()`가 `set()`에서 해제된 메모리를 읽는다는 heap-use-after-free를 보고한다.
- **ASan 없이 실행:** macOS에서는 첫 줄이 `명품자바 10000원`으로 출력될 수 있다. 할당기가 `set()`에서 해제된 블록을 `java`의 새 제목에 다시 내주어 `cpp.title`이 그 문자열을 가리켰기 때문이며, 정의되지 않은 동작이므로 결과는 환경에 따라 다르다.
- **소멸자도 고친 경우:** 프로그램이 끝날 때 `cpp`의 소멸자가 이미 해제된 메모리를 다시 해제한다. AddressSanitizer는 이를 attempting double-free로 보고하고, ASan 없이 실행하면 출력 뒤에 프로그램이 비정상 종료된다.
- **풀이의 소멸자 그대로인 경우:** 소멸자가 아무것도 해제하지 않으므로 이중 해제는 나타나지 않지만, 해제된 메모리의 사용은 그대로 생긴다.
