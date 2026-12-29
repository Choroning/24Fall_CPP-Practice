# 9장 연습 문제 — 가상 함수와 추상 클래스

[레포지토리 안내](../../README.ko.md) | [English](Exercises.md) | [한국어](Exercises.ko.md)

> **최종 수정일:** 2026-12-29
>
> 명품 C++ Programming, 황기태, Ch 9

**문항 출처:** 임영희 교수, 컴퓨터언어Ⅱ (DCCS102-04)

연습 문제 1과 2는 실습 문제이고, 연습 문제 3\~9는 교재 9장 이론 문제의 짝수 번 문항(2\~14번)이다.

---

<br>

## 목차

- [연습 문제 1: 가상 함수를 사용한 학생 성적 관리](#연습-문제-1-가상-함수를-사용한-학생-성적-관리)
- [연습 문제 2: 가상 함수를 사용한 단위 변환](#연습-문제-2-가상-함수를-사용한-단위-변환)
- [연습 문제 3: 가상 함수를 재정의하는 것의 이름](#연습-문제-3-가상-함수를-재정의하는-것의-이름)
- [연습 문제 4: 함수 중복, 오버라이딩, 연산자 중복의 객체지향 특성](#연습-문제-4-함수-중복-오버라이딩-연산자-중복의-객체지향-특성)
- [연습 문제 5: 가상 함수의 판별과 호출 결과](#연습-문제-5-가상-함수의-판별과-호출-결과)
- [연습 문제 6: `g()`에서 여러 `f()` 호출하기](#연습-문제-6-g에서-여러-f-호출하기)
- [연습 문제 7: `Person`과 `Student` 클래스의 실행 결과와 문제점](#연습-문제-7-person과-student-클래스의-실행-결과와-문제점)
- [연습 문제 8: 순수 가상 함수에 대한 설명](#연습-문제-8-순수-가상-함수에-대한-설명)
- [연습 문제 9: `Shape`와 `Circle` 객체의 선언](#연습-문제-9-shape와-circle-객체의-선언)

---

<br>

## 연습 문제 1: 가상 함수를 사용한 학생 성적 관리

**문제:** 예시 코드와 실행 예시를 참고하여 `main()` 함수를 완성하고, 정상적으로 실행되도록 상속 구조를 고려하여 `Student` 클래스와 파생 클래스를 완성하라. `Student` 클래스는 세 파생 클래스 `FirstGrade`, `SecondGrade`, `ThirdGrade`에서 중복되는 요소를 가지고 있으며, 세 파생 클래스는 `Student` 클래스 상속을 통해 구현된다.

![그림 1. Student 클래스와 세 학년 파생 클래스의 설계도](../../images/Ch09_Student-and-Grade-Classes.png)

*그림 1. Student 클래스와 세 학년 파생 클래스의 설계도*

위 클래스 설계도에서 빨간색으로 표시한 요소는 `private`, 초록색으로 표시한 요소는 `protected`로 접근을 제어하고, 노란색으로 표시한 요소는 `virtual` 키워드를 사용해 가상 함수로 선언하거나 재정의한다. 각 클래스는 멤버 변수로 이름과 과목별 성적을, 멤버 함수로 생성자, 소멸자, 성적 평균을 구하는 `getAverage()`, 성적을 출력하는 `displayGrade()`를 가진다. 설계도의 내용을 표로 옮기면 다음과 같다.

| 클래스 | 멤버 변수 | 멤버 함수 |
|:-----|:-----|:-----|
| `Student` | `name`(이름, `private`), `kor`(국어, `protected`), `pro`(정보, `protected`) | 생성자 `Student()`와 가상 함수 `getAverage()`, `displayGrade()`, `~Student()` |
| `FirstGrade` | `mat`(수학, `private`) | 생성자 `FirstGrade()`와 가상 함수 `getAverage()`, `displayGrade()`, `~FirstGrade()` |
| `SecondGrade` | `sci`(과학, `private`), `mor`(도덕, `private`) | 생성자 `SecondGrade()`와 가상 함수 `getAverage()`, `displayGrade()`, `~SecondGrade()` |
| `ThirdGrade` | `eng`(영어, `private`), `his`(한국사, `private`) | 생성자 `ThirdGrade()`와 가상 함수 `getAverage()`, `displayGrade()`, `~ThirdGrade()` |

*표 1. Student 계층의 멤버와 접근 제어*

**프로그램 요구 사항:**

1. 주어진 예시 코드는 변경할 수 없다.
2. `Student` 클래스의 멤버 함수 `getAverage()`는 순수 가상 함수로 선언하라.
3. `Student` 클래스의 `displayGrade()` 함수는 이름과 국어, 정보 과목의 성적을 출력하도록 작성하라.
4. 클래스 설계도에 제시된 요소 외에 추가로 멤버 변수와 멤버 함수를 선언하거나 정의할 수 없다.

**예시 코드:**

```cpp wide-ok
#include <iostream>
#include <string>
using namespace std;

int main() {
    Student* p[4];
    p[0] = new FirstGrade("고길동", 80, 70, 70);
    p[1] = new SecondGrade("둘리", 70, 60, 90, 70);
    p[2] = new ThirdGrade("또치", 90, 100, 90, 100);
    p[3] = new SecondGrade("도우너", 80, 90, 60, 100);

    for (int i = 0; i < 4; i++) {
        // Implement displayGrade() correctly using the base class pointer p.
        [ blank ]
    }

    // Write the code that releases the dynamically allocated memory using the delete operator.
    [ blank ]

    return 0;
}
```

**실행 예시:**

```text wide-ok
[1학년]
이름: 고길동
국어: 80
정보: 70
수학: 70
---------------
평균: 73.3333

[2학년]
이름: 둘리
국어: 70
정보: 60
과학: 90
도덕: 70
---------------
평균: 72.5

[3학년]
이름: 또치
국어: 90
정보: 100
영어: 90
한국사: 100
---------------
평균: 95

[2학년]
이름: 도우너
국어: 80
정보: 90
과학: 60
도덕: 100
---------------
평균: 82.5

Program ended with exit code: 0
```

**[풀이](Solutions.ko.md#연습-문제-1-가상-함수를-사용한-학생-성적-관리)**

---

<br>

## 연습 문제 2: 가상 함수를 사용한 단위 변환

**문제:** 예시 코드와 실행 예시를 참고하여 `main()` 함수를 완성하고, 정상적으로 실행되도록 상속 구조를 고려하여 `Convert` 클래스와 파생 클래스를 완성하라. `Convert` 클래스는 단위 변환을 수행하는 세 파생 클래스 `LtoG`(리터-갤런), `CtoF`(섭씨-화씨), `MtoKm`(마일-킬로미터)에서 중복되는 요소를 가지고 있으며, 세 파생 클래스는 `Convert` 클래스 상속을 통해 구현된다.

![그림 2. Convert 클래스와 세 단위 변환 파생 클래스의 설계도](../../images/Ch09_Convert-Classes.png)

*그림 2. Convert 클래스와 세 단위 변환 파생 클래스의 설계도*

위 클래스 설계도에서 초록색으로 표시한 요소는 `protected`로 접근을 제어하고, 노란색으로 표시한 요소는 `virtual` 키워드를 사용해 가상 함수로 선언하거나 재정의한다. `Convert` 클래스는 변환 전후의 값을 멤버 변수로 가지고, 각 클래스는 변환을 계산하는 `compute()`와 결과를 출력하는 `display()`를 멤버 함수로 가진다. 설계도의 내용을 표로 옮기면 다음과 같다.

| 클래스 | 멤버 변수 | 멤버 함수 |
|:-----|:-----|:-----|
| `Convert` | `before`(변환 전 값, `protected`), `after`(변환 후 값, `protected`) | 생성자 `Convert()`와 가상 함수 `compute()`, `display()`, `~Convert()` |
| `LtoG` | 없음 | 생성자 `LtoG()`와 가상 함수 `compute()`, `display()`, `~LtoG()` |
| `CtoF` | 없음 | 생성자 `CtoF()`와 가상 함수 `compute()`, `display()`, `~CtoF()` |
| `MtoKm` | 없음 | 생성자 `MtoKm()`와 가상 함수 `compute()`, `display()`, `~MtoKm()` |

*표 2. Convert 계층의 멤버와 접근 제어*

**프로그램 요구 사항:**

1. 주어진 예시 코드는 변경할 수 없다.
2. `Convert` 클래스의 멤버 함수 `compute()`와 `display()`는 순수 가상 함수로 선언하라.
3. 각 파생 클래스의 변환 공식은 아래와 같다.
   ```text
   LtoG class:   gallons (G) = liters (L) / 3.7854
   CtoF class:   Fahrenheit (F) = Celsius (C) * 9 / 5 + 32
   MtoKm class:  kilometers (Km) = miles (M) * 1.609344
   ```
4. `compute()` 함수는 `before` 값을 변환하여 `after`에 저장하고, `display()` 함수는 변환 결과를 실행 예시와 같은 형식으로 출력하도록 작성하라.
5. 클래스 설계도에 제시된 요소 외에 추가로 멤버 변수와 멤버 함수를 선언하거나 정의할 수 없다.

**예시 코드:**

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    Convert* p[3] = { 
        new MtoKm(23.2), new LtoG(10.3), new CtoF(24.5)
    };

    for (int i = 0; i < 3; i++) {
        // Perform the unit conversion using the base class pointer p.
        [ blank ]

        // Print the conversion result using the base class pointer p.
        [ blank ]
    }

    // Write the code that releases the dynamically allocated memory using the delete operator.
    [ blank ]

    return 0;
}
```

**실행 예시:**

```text wide-ok
23.2 마일 = 37.3368 킬로미터
10.3 리터 = 2.72098 갤런
섭씨 24.5도 = 화씨 76.1도

Program ended with exit code: 0
```

**[풀이](Solutions.ko.md#연습-문제-2-가상-함수를-사용한-단위-변환)**

---

<br>

## 연습 문제 3: 가상 함수를 재정의하는 것의 이름

**교재 문항:** 9장 이론 문제 2번

**문제:** 기본 클래스의 가상 함수와 동일한 타입의 함수를 파생 클래스에서 재정의하는 것을 무엇이라고 하는가?

- ① overloading
- ② overriding
- ③ virtual
- ④ dynamic binding

**[풀이](Solutions.ko.md#연습-문제-3-가상-함수를-재정의하는-것의-이름)**

---

<br>

## 연습 문제 4: 함수 중복, 오버라이딩, 연산자 중복의 객체지향 특성

**교재 문항:** 9장 이론 문제 4번

**문제:** 함수 중복, 오버라이딩, 연산자 중복 등은 C++ 언어의 어떤 객체지향 특성인가?

**[풀이](Solutions.ko.md#연습-문제-4-함수-중복-오버라이딩-연산자-중복의-객체지향-특성)**

---

<br>

## 연습 문제 5: 가상 함수의 판별과 호출 결과

**교재 문항:** 9장 이론 문제 6번

**문제:** 다음 코드에 대해 물음에 답하라.

```cpp
class A {
public:
    void func() { f(); }
    virtual void f() { cout << "A::f() called" << endl; }
};
class B : public A {
public:
    void f() { cout << "B::f() called" << endl; }
};
class C : public B {
public:
    void f() { cout << "C::f() called" << endl; }
};
```

(1) 다음 함수 중 가상 함수를 모두 골라라. ① `A`의 `f()` ② `B`의 `f()` ③ `C`의 `f()` ④ `A`의 `func()`

(2)~(5) 다음 코드에서 표시한 각 문장이 실행될 때 출력되는 결과는 무엇인가?

```cpp
C c;
c.f();        // (2)
A* pa;
B* pb;
pa = pb = &c;
pb->f();      // (3)
pa->f();      // (4)
pa->func();   // (5)
```

**[풀이](Solutions.ko.md#연습-문제-5-가상-함수의-판별과-호출-결과)**

---

<br>

## 연습 문제 6: `g()`에서 여러 `f()` 호출하기

**교재 문항:** 9장 이론 문제 8번

**문제:** 각 문항에 따라 함수 `g()`의 빈칸에 들어갈 적절한 코드는?

```cpp
void f() {
    cout << "f() called" << endl;
}
class A {
public:
    virtual void f() { cout << "A::f() called" << endl; }
};
class B : public A {
public:
    void g() {
        // blank
    }
    void f() { cout << "B::f() called" << endl; }
};
```

(1) 함수 `g()`가 외부 함수 `f()`를 호출한다.

(2) 함수 `g()`가 클래스 `A`의 멤버 함수 `f()`를 호출한다.

(3) 함수 `g()`가 자신의 멤버 함수 `f()`를 호출한다.

**[풀이](Solutions.ko.md#연습-문제-6-g에서-여러-f-호출하기)**

---

<br>

## 연습 문제 7: `Person`과 `Student` 클래스의 실행 결과와 문제점

**교재 문항:** 9장 이론 문제 10번

**문제:** 다음은 `Person` 클래스와 파생 클래스 `Student`를 작성한 사례이다.

```cpp wide-ok
class Person {
    int id;
public:
    Person(int id = 0) { this->id = id; }
    ~Person() { cout << "id=" << id << endl; }
};
class Student : public Person {
    char* name;
public:
    Student(int id, const char* name) : Person(id) {
        int len = strlen(name);
        this->name = new char[len + 1];
        strcpy(this->name, name);
    }
    ~Student() {
        cout << "name=" << name << endl;
        delete [] name;
    }
};
int main() {
    Person *p = new Student(10, "손연재");
    delete p;
}
```

(1) 이 코드의 실행 결과는 무엇인가? 실행 결과에 어떤 문제가 있다고 생각되는가?

(2) `Person` 클래스나 `Student` 클래스를 수정하여 문제점을 해결하라.

**[풀이](Solutions.ko.md#연습-문제-7-person과-student-클래스의-실행-결과와-문제점)**

---

<br>

## 연습 문제 8: 순수 가상 함수에 대한 설명

**교재 문항:** 9장 이론 문제 12번

**문제:** 순수 가상 함수에 대해 잘못 말한 것은?

- ① 순수 가상 함수를 가진 클래스는 무조건 추상 클래스이다.
- ② 순수 가상 함수는 실행이 목적이 아니라, 파생 클래스가 구현해야 할 함수를 알려주기 위한 것이다.
- ③ 외부 함수도 순수 가상 함수로 선언 가능하다.
- ④ 순수 가상 함수가 호출되면 동적 바인딩이 일어난다.

**[풀이](Solutions.ko.md#연습-문제-8-순수-가상-함수에-대한-설명)**

---

<br>

## 연습 문제 9: `Shape`와 `Circle` 객체의 선언

**교재 문항:** 9장 이론 문제 14번

**문제:** 다음 코드에 대해 물음에 답하라.

```cpp
class Shape {
public:
    void paint() { draw(); }
    virtual void draw() = 0;
};
class Circle : public Shape {
    int radius;
public:
    Circle(int radius = 1) { this->radius = radius; }
    double getArea() { return 3.14 * radius * radius; }
};
```

(1) 다음 중 오류가 발생하는 것을 있는 대로 골라라. ① `Shape shape;` ② `Shape *p;` ③ `Circle circle(10);` ④ `Circle *pCircle;`

(2) 다음 코드를 실행한 결과가 `반지름=10인 원`이 되도록 `Shape`이나 `Circle` 클래스를 수정하라.

```cpp
Circle *p = new Circle(10);
p->paint();
```

**[풀이](Solutions.ko.md#연습-문제-9-shape와-circle-객체의-선언)**
