# 6장 연습 문제 풀이 — 함수 중복과 static 멤버

[레포지토리 안내](../../README.ko.md) | [English](Solutions.md) | [한국어](Solutions.ko.md)

> **최종 수정일:** 2026-12-29
>
> 명품 C++ Programming, 황기태, Ch 6

**문항 출처:** 임영희 교수, 컴퓨터언어Ⅱ (DCCS102-04)

---

<br>

## 목차

- [연습 문제 1: 게시판](#연습-문제-1-게시판)
- [연습 문제 2: 구구단](#연습-문제-2-구구단)
- [연습 문제 3: 함수 중복에 대한 설명](#연습-문제-3-함수-중복에-대한-설명)
- [연습 문제 4: 함께 선언할 수 없는 함수](#연습-문제-4-함께-선언할-수-없는-함수)
- [연습 문제 5: 중복된 함수의 바인딩 시점](#연습-문제-5-중복된-함수의-바인딩-시점)
- [연습 문제 6: 디폴트 매개변수를 가진 함수의 호출](#연습-문제-6-디폴트-매개변수를-가진-함수의-호출)
- [연습 문제 7: 호출이 모호해질 수 있는 중복 함수](#연습-문제-7-호출이-모호해질-수-있는-중복-함수)
- [연습 문제 8: 디폴트 매개변수를 가진 생성자의 출력](#연습-문제-8-디폴트-매개변수를-가진-생성자의-출력)
- [연습 문제 9: `area()` 함수 중복의 문제](#연습-문제-9-area-함수-중복의-문제)
- [연습 문제 10: static 멤버 함수의 호출](#연습-문제-10-static-멤버-함수의-호출)

---

<br>

## 연습 문제 1: 게시판

**문제:** 게시물 문자열을 static 배열에 보관하는 `Board` 클래스의 static 멤버 함수 `add()`, `del()`, `clear()`, `print()`, `modify()`를 완성한다. 게시판이 가득 찬 상태의 추가, 존재하지 않는 번호의 삭제와 수정, 게시물이 없는 상태의 출력에서는 프로그램을 끝내지 않고 오류 메시지를 출력한다. 전체 문제는 [연습 문제 1](Exercises.ko.md#연습-문제-1-게시판)에 있다.

### 풀이

`Board`의 생성자는 private이므로 객체를 만들 수 없고, 데이터 `no`, `board`와 모든 함수가 static이다. 따라서 `main()`은 `Board::add(...)`처럼 클래스 이름으로만 함수를 호출하며, 게시판 데이터는 프로그램 전체에 하나만 존재한다. `no`는 현재 게시물 수이면서 다음 게시물이 들어갈 칸의 인덱스이므로, 유효한 게시물 번호는 0부터 `no - 1`까지이다.

**코드:** [Lab_Q1.cpp](../../Coursework/Lab06_Overloading-and-Static-Members/Lab_Q1.cpp)

```cpp wide-ok
/**
 * @file    A10204-1_C06Q1.cpp
 * @brief   Q1. Bulletin board
 * @author  Cheolwon Park
 * @date    2024-10-30
 */

#include <iostream>
#include <string>
#define MAX_NO 5        // maximum number of posts
using namespace std;

class Board {
    static int no;       // current number of posts
    static string board[MAX_NO];
    Board() {}           // private access control prevents creating objects from outside
public:
    static void add(string t);
    static void del(int i);
    static void clear();
    static void print();
    static void modify(int no, string newtext);
};

// definitions of each member function
void Board::add(string t) {
    if (no < MAX_NO) {
        board[no] = t;
        no++;
    } else {
        cout << "추가 실패! 게시물 개수가 " << MAX_NO << "개를 초과할 수 없습니다.\n" << endl;
    }
}

void Board::del(int i) {
    if ((board[i] != "") && (MAX_NO >= i)) {
        board[i] = "";
        
        if (i < no) {
            for (int j = i; j < no - 1; j++) {
                board[j] = board[j+1];
            }
            board[no] = "";
        }
        no--;
    } else {
        cout << "삭제 실패! 존재하지 않는 게시물입니다.\n" << endl;
    }
}

void Board::clear() {
    for (int i = 0; i < MAX_NO; i++) {
        if (board[i] != "") {
            board[i] = "";
        }
    }
    no = 0;
}

void Board::print() {
    int count = 0;
    cout << "********** [컴퓨터언어II 게시판] **********" << endl;
    
    for (int i = 0; i < no; i++) {
        cout << i << ": " << board[i] << endl;
        count++;
    }
    if (!count) {
        cout << "<등록된 게시물이 없습니다.>\n" << endl;
    }
    cout << endl;
}

void Board::modify(int no, string newtext) {
    if (no >= Board::no) {
        cout << "수정 실패! 존재하지 않는 게시물입니다.\n" << endl;
    } else {
        board[no] = newtext;
    }
}


// out-of-class definition of the static member variable
int Board::no = 0;
string Board::board[MAX_NO] = {};


int main() {
    Board::add("PL센터 이용확인증 미제출자는 이번주까지 최소 1회 방문하시기 바랍니다.");
    Board::add("PL센터 이용확인증은 다음주까지 제출하세요.");
    Board::print();

    Board::add("6장 이론과제는 다음주 화요일까지 온라인 제출하세요.");
    Board::add("6장 실습과제는 이번주 토요일까지 온라인 제출하세요.");
    Board::add("수업시간에 확인받지 못한 경우에만 업로드하면 됩니다.");
    Board::print();

    // add() error case - maximum number of posts exceeded
    Board::add("소스코드는 압축 없이 개별 파일로 업로드하세요.");
    Board::modify(3, "(수정) 6장 실습과제는 이번주 금요일까지 온라인 제출하세요.");
    Board::print();

    Board::del(5);       // del() error case - request to delete a post that does not exist
    Board::del(2);
    Board::print();
    Board::del(0);
    Board::print();

    // modify() error case - post that does not exist
    Board::modify(4, "프로그램 제출기한 엄수바랍니다.");
    Board::add("실습과제 수행 시 PL센터의 도움을 받을 수 있습니다.");
    Board::print();
    Board::clear();
    Board::print();

    return 0;
}
```

각 함수는 다음과 같이 동작한다.

- `add(t)`는 `no < MAX_NO`이면 `board[no]`에 `t`를 저장하고 `no`를 1 늘린다. 가득 찼으면 오류 메시지를 출력하며, 메시지 끝의 `\n`과 `endl` 때문에 메시지 뒤에 빈 줄이 하나 생긴다.
- `del(i)`는 `i`번 칸을 비우고, `i`가 `no`보다 작으면 뒤의 게시물을 한 칸씩 앞으로 당긴 뒤 `no`를 1 줄인다. 그래서 `del(2)` 다음 출력에서 원래 3번, 4번 게시물이 2번, 3번이 된다.
- `clear()`는 모든 칸을 빈 문자열로 만들고 `no`를 0으로 되돌린다.
- `print()`는 제목 줄과 0번부터 `no - 1`번까지의 게시물을 출력하고, 하나도 출력하지 않았으면 `<등록된 게시물이 없습니다.>`를 출력한다.
- `modify(no, newtext)`는 번호가 `Board::no`보다 작으면 그 칸의 문자열을 바꾼다. 매개변수 이름 `no`가 static 멤버 `no`를 가리므로 static 멤버는 `Board::no`로 지정한다.
- static 멤버 변수는 클래스 밖에서 `int Board::no = 0;`, `string Board::board[MAX_NO] = {};`로 정의한다. 이 정의가 없으면 링크 오류가 난다([6장 3.1절](Concepts_Lecture.ko.md#31-static-멤버-변수)).

**실행 결과:** 출력은 마지막 부분 하나가 실행 예시와 다르다. 게시물이 없을 때 `print()`는 `"<등록된 게시물이 없습니다.>\n"`을 출력한 뒤 `endl`로 줄을 한 번 더 바꾸고, 함수 끝에서 `cout << endl;`을 다시 실행한다. 그래서 안내 메시지 뒤에 빈 줄이 두 개 생기며, 실행 예시에는 한 개만 있다.

> **주의:** **`del()`의 번호 검사.** 조건 `(board[i] != "") && (MAX_NO >= i)`에는 세 가지 문제가 있다. 첫째, `&&`는 왼쪽부터 평가하므로 범위를 확인하기 전에 `board[i]`를 읽는다. 크기가 5인 배열에서 `del(5)`는 범위 밖의 `board[5]`를 읽으므로 정의되지 않은 동작이며, AddressSanitizer(`-fsanitize=address`)로 실행하면 이 줄에서 global-buffer-overflow가 보고된다. 실행 예시와 같은 "삭제 실패! 존재하지 않는 게시물입니다." 메시지가 나온 것은 우연이다. 둘째, `MAX_NO >= i`는 `i == 5`를 통과시키고 음수 번호도 막지 못한다. 셋째, 유효성을 `i < no`가 아니라 `board[i] != ""`로 판단하므로, `no` 이상의 칸에 이전 문자열이 남아 있으면 `del(no)`처럼 존재하지 않는 게시물의 삭제가 성공한 것으로 처리되고 `no`가 잘못 줄어든다. 예를 들어 `A`, `B`, `C`, `D`, `E`를 추가한 뒤 `del(2)`, `del(0)`을 실행하면 `board[3]`에 `E`의 복사본이 남아, `del(3)`이 실패하지 않고 목록의 마지막 게시물 `E`를 사라지게 한다.

> **주의:** **삭제 후 비우는 칸.** 게시물을 당긴 뒤 비워야 하는 칸은 마지막 게시물이 있던 `board[no - 1]`인데, 코드는 `board[no]`를 비운다. 게시판이 가득 찬 상태(`no == 5`)에서 `del(2)`를 실행하면 범위 밖의 `board[5]`에 쓰게 되어 정의되지 않은 동작이고, 그렇지 않을 때도 마지막 게시물의 복사본이 `board[no - 1]`에 남아 위의 셋째 문제를 일으킨다. 또 `modify()`는 `no >= Board::no`만 검사하므로 음수 번호를 막지 못한다.

다음은 두 문제를 고친 `del()`이다. Lab 파일의 코드가 아니라 비교를 위해 고친 구현이며, 같은 `main()`으로 실행하면 출력은 그대로이고 범위 밖 접근이 없어진다.

```cpp wide-ok
void Board::del(int i) {
    if (i < 0 || i >= no) {
        cout << "삭제 실패! 존재하지 않는 게시물입니다.\n" << endl;
        return;
    }
    for (int j = i; j < no - 1; j++)
        board[j] = board[j + 1];
    board[no - 1] = "";
    no--;
}
```

---

<br>

## 연습 문제 2: 구구단

**문제:** 디폴트 매개변수를 사용하여 `print99(3)`은 3단만, `print99()`는 1단부터 9단까지 전체를 출력하는 `print99()` 함수를 작성한다. 전체 문제는 [연습 문제 2](Exercises.ko.md#연습-문제-2-구구단)에 있다.

### 풀이

하나의 함수로 두 가지 호출을 처리하려면 인자를 생략한 경우를 구별할 디폴트 값이 필요하다. 풀이는 단으로 쓰이지 않는 값 19를 디폴트로 정해, `i`가 19이면 전체 단을, 그렇지 않으면 `i`단만 출력한다. 1~9 밖의 값이면 어느 것이든 이 표지 역할을 할 수 있으며, 0을 쓰는 방법도 흔하다.

**코드:** [Lab_Q2.cpp](../../Coursework/Lab06_Overloading-and-Static-Members/Lab_Q2.cpp)

```cpp wide-ok
/**
 * @file    A10204-1_C06Q2.cpp
 * @brief   Q2. Multiplication table
 * @author  Cheolwon Park
 * @date    2024-10-30
 */

#include <iostream>
using namespace std;

void print99(int i = 19) {
    
    if (i != 19) {
        cout << i << "단" << endl;
        for (int j = 1; j < 10; j++) {
            cout << i << " * " << j << " = " << i * j << endl;
        }
        cout << endl;
    } else {
        for (int k = 1; k < 10; k++) {
            cout << k << "단" << endl;
            for (int j = 1; j < 10; j++) {
                cout << k << " * " << j << " = " << k * j << endl;
            }
            cout << endl;
        }
    }
}

int main() {
    print99(3);     // print the 3 times table
    print99();      // print the 1 - 9 times tables (all)
    
    return 0;
}
```

- `print99(3)`은 `i = 3`이므로 첫 번째 분기에서 `3단` 제목과 `3 * 1 = 3`부터 `3 * 9 = 27`까지의 식을 출력한 뒤 빈 줄을 출력한다.
- `print99()`는 컴파일러가 `print99(19)`로 바꾸므로 두 번째 분기에서 `k`를 1부터 9까지 바꾸며 같은 형식으로 아홉 단을 출력한다.

**실행 결과:** 3단(제목 1줄, 식 9줄, 빈 줄 1줄)과 1단부터 9단까지의 아홉 단을 합쳐 모두 110줄이며, 실행 예시에서 `(중략)`으로 생략한 부분에는 `1 * 4 = 4`부터 `9 * 6 = 54`까지가 들어간다.

> **참고:** 표지 값을 디폴트로 쓰는 방식에서는 `print99(19)`처럼 그 값을 직접 넘겨도 전체 단이 출력되고, `print99(10)`처럼 범위를 벗어난 단도 검사 없이 출력된다. 문제의 두 호출만 다루면 충분하지만, 범위를 검사하려면 `i`가 1 이상 9 이하인지 확인하는 조건을 추가한다.

---

<br>

## 연습 문제 3: 함수 중복에 대한 설명

**교재 문항:** 6장 이론 문제 2번

**문제:** 함수 중복에 관한 설명 중 틀린 것을 고르라. 보기는 [연습 문제 3](Exercises.ko.md#연습-문제-3-함수-중복에-대한-설명)에 있다.

### 풀이

**정답:** ③

**해설:** 클래스의 멤버 함수도 일반 함수와 같은 규칙으로 중복할 수 있으며, 대표적인 사례가 생성자의 중복이다([6장 1.4절](Concepts_Lecture.ko.md#14-생성자-중복과-소멸자)). 나머지는 옳다. C 언어는 같은 이름의 함수를 둘 이상 정의할 수 없고(①), C++에서는 이름이 같아도 매개변수의 타입이나 개수가 다르면 중복이 성립하며(②), 리턴 타입만 다른 두 함수는 호출문만으로 구별할 수 없으므로 중복이 아니라 컴파일 오류가 된다(④)([6장 1.1절](Concepts_Lecture.ko.md#11-개념)).

---

<br>

## 연습 문제 4: 함께 선언할 수 없는 함수

**교재 문항:** 6장 이론 문제 4번

**문제:** 네 함수 중 한 프로그램에 함께 선언할 수 없는 두 함수를 고르라. 보기는 [연습 문제 4](Exercises.ko.md#연습-문제-4-함께-선언할-수-없는-함수)에 있다.

### 풀이

**정답:** ①, ②

**해설:** `void g();`와 `int g();`는 매개변수 목록이 같고 리턴 타입만 다르다. 호출문 `g();`만으로는 둘 중 어느 함수인지 정할 수 없으므로 함께 선언하면 컴파일 오류가 난다. ③의 `double g(int x)`와 ④의 `double g(int x, int y)`는 매개변수의 개수가 서로 다르고 ①, ②와도 다르므로, ①이나 ② 중 하나와 함께 선언하면 함수 중복이 성립한다.

---

<br>

## 연습 문제 5: 중복된 함수의 바인딩 시점

**교재 문항:** 6장 이론 문제 6번

**문제:** 중복된 함수와 호출문의 연결(바인딩)이 이루어지는 시점을 고르라. 보기는 [연습 문제 5](Exercises.ko.md#연습-문제-5-중복된-함수의-바인딩-시점)에 있다.

### 풀이

**정답:** ②

**해설:** 컴파일러는 호출문에 쓰인 인자의 개수와 타입을 중복된 함수들의 매개변수와 비교하여 호출할 함수를 컴파일할 때 결정한다([6장 1.2절](Concepts_Lecture.ko.md#12-함수-중복-해석-규칙)). 이를 정적 바인딩이라 하며, 실행 중에는 이미 정해진 함수를 호출할 뿐이다. 실행 시간에 호출할 함수를 정하는 동적 바인딩은 9장의 가상 함수에서 다룬다.

---

<br>

## 연습 문제 6: 디폴트 매개변수를 가진 함수의 호출

**교재 문항:** 6장 이론 문제 8번

**문제:** `int add(int a, double b = 10.0);`에 대해 적절하지 않은 호출을 고르라. 문제 전문과 코드는 [연습 문제 6](Exercises.ko.md#연습-문제-6-디폴트-매개변수를-가진-함수의-호출)에 있다.

### 풀이

**정답:** ②

**해설:** `add()`는 매개변수가 두 개이므로 인자를 최대 두 개까지 받을 수 있다. ②의 `add(10, 3.14, 10)`은 인자가 세 개여서 일치하는 함수가 없으므로 컴파일 오류가 난다. ①은 `b`에 디폴트 값 10.0을 써서 `add(10, 10.0)`으로 호출되고, ③과 ④는 두 인자를 모두 넘긴다. ③처럼 리턴값을 쓰지 않는 호출도 문법상 문제가 없다([6장 2.1절](Concepts_Lecture.ko.md#21-문법)).

---

<br>

## 연습 문제 7: 호출이 모호해질 수 있는 중복 함수

**교재 문항:** 6장 이론 문제 10번

**문제:** 네 쌍의 중복 함수 중 호출이 모호해질 수 있는 쌍을 고르라. 보기는 [연습 문제 7](Exercises.ko.md#연습-문제-7-호출이-모호해질-수-있는-중복-함수)에 있다.

### 풀이

**정답:** ②

**해설:** `int add(int a, int b)`와 `int add(int a, int &b)`에 `int x, y;`를 넘겨 `add(x, y)`로 호출하면, 두 번째 인자는 값으로 받는 `int`와 참조로 받는 `int&`에 똑같이 잘 맞는다. 두 변환의 우열을 가릴 수 없으므로 컴파일러는 `call to 'add' is ambiguous` 오류를 낸다([6장 2.3절](Concepts_Lecture.ko.md#23-함수-중복과의-모호성)). 다른 쌍은 모호하지 않다.

- **①:** 인자의 개수가 다르므로 `add(x)`와 `add(x, y)`가 각각 다른 함수를 부른다.
- **③:** 두 번째 인자가 정수이면 `int b` 버전을, 주소이면 `int* b` 버전을 부른다.
- **④:** 두 번째 인자가 주소(`&y`)이면 `int* b` 버전을, 변수(`y`)이면 `int &b` 버전을 부른다.

---

<br>

## 연습 문제 8: 디폴트 매개변수를 가진 생성자의 출력

**교재 문항:** 6장 이론 문제 12번

**문제:** 디폴트 매개변수를 가진 생성자와 매개변수 2개 생성자를 가진 클래스의 객체 세 개를 만들 때의 출력을 쓰라. 문제 전문과 코드는 [연습 문제 8](Exercises.ko.md#연습-문제-8-디폴트-매개변수를-가진-생성자의-출력)에 있다.

### 풀이

**정답:** (1) `0`, (2) `3`, (3) `5hello`

**해설:** `Overloading a;`는 인자가 없으므로 `Overloading(int x = 0)`이 디폴트 값 0으로 호출되어 0을 출력한다. `Overloading b(3);`은 같은 생성자를 인자 3으로 호출하고, `Overloading c(5, "hello");`는 인자가 두 개이므로 두 번째 생성자를 호출하여 5와 `hello`를 붙여 출력한다. 세 객체를 차례로 만들면 출력에 줄바꿈이나 공백이 없으므로 화면에는 `035hello`가 이어서 나타난다.

---

<br>

## 연습 문제 9: `area()` 함수 중복의 문제

**교재 문항:** 6장 이론 문제 14번

**문제:** `float area(float f);`와 `double area(double d);`의 중복에 문제가 있음을 호출 예로 보이라. 문제 전문과 코드는 [연습 문제 9](Exercises.ko.md#연습-문제-9-area-함수-중복의-문제)에 있다.

### 풀이

**정답:** `area(3);`처럼 정수를 인자로 호출하면 모호한 호출로 컴파일 오류가 난다.

**해설:** 정수 3은 `float`와 `double` 어느 쪽과도 정확히 일치하지 않는다. `int`를 `float`로 바꾸는 것과 `double`로 바꾸는 것은 둘 다 같은 등급의 표준 변환이므로 컴파일러는 어느 쪽이 더 낫다고 판단할 수 없다. 컴파일러가 임의로 하나를 고르면 개발자의 의도와 다를 수 있으므로, 이런 호출을 모호한 호출로 판정하여 `call to 'area' is ambiguous` 오류를 낸다. `area(3.0)`은 `double` 버전과, `area(3.0f)`는 `float` 버전과 정확히 일치하므로 모호하지 않다.

---

<br>

## 연습 문제 10: static 멤버 함수의 호출

**교재 문항:** 6장 이론 문제 16번

**문제:** static 멤버 함수 `getA()`를 호출하는 네 줄 중 잘못된 것을 고르라. 문제 전문과 코드는 [연습 문제 10](Exercises.ko.md#연습-문제-10-static-멤버-함수의-호출)에 있다.

### 풀이

**정답:** ③

**해설:** 범위 지정 연산자 `::`의 왼쪽에는 클래스 이름이 와야 하므로 `StaticTest::getA()`((1))는 옳지만, 객체 이름을 쓴 `s::getA()`는 컴파일 오류이다. static 멤버 함수는 객체를 통해 호출할 수도 있으므로 `s.getA()`((2))와 `p->getA()`((4))도 옳다([6장 3.2절](Concepts_Lecture.ko.md#32-static-멤버의-접근-방법)). 객체를 통해 호출해도 그 객체와 관계없이 클래스에 하나뿐인 static 멤버가 쓰인다.

> **참고:** 이 클래스는 `static int a;`를 선언만 하고 정의하지 않았다. 실제로 `getA()`를 호출하는 프로그램을 링크하려면 클래스 밖에 `int StaticTest::a;`처럼 정의를 두어야 하며, 정의가 없으면 컴파일은 되지만 링크 단계에서 `StaticTest::a`를 찾지 못한다는 오류가 난다([6장 3.1절](Concepts_Lecture.ko.md#31-static-멤버-변수)).
