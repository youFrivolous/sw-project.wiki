# Defines
- 낙타체(camelCasing) : 첫 단어는 소문자로 시작하며, 나머지 단어은 대문자로 시작하여 구분한다.
    - ex) `theNameOfVariable`, `howManyApplesIn` ...
- 파스칼체(PascalCasing) : 첫 단어는 대문자로 시작하며, 나머지 단어들도 대문자로 시작하여 구분한다.
    - ex) `TheNameOfVariable`, `HowManyApplesIn` ...
- 언더바체(underbar_casing) : 단어는 모두 소문자로 시작하며, 각 단어는 언더바(`_`)로 구분한다.
    - ex) `the_name_of_varibale`, `how_many_apples_in` ...
- 헝가리안 표기법(Hungarian Notation) : 변수명에 변수타입을 간단한 접두사로 지정한다.
    - ex) `int iNum`, `char cLastName` ...
    - https://en.wikipedia.org/wiki/Hungarian_notation

# Rules on
## Commit
- 기능에 대한 세부 내용의 변경 사항을 저장한다.
- master 브랜치에 절대로 바로 push하지 않는다.
- 커밋 전, 반드시 pull을 통해 코드를 최신으로 유지하고 충돌을 확인한다.
- IDE가 생성하는 설정 파일은 절대로 올리지 않는다. (주로 숨김파일로 존재한다.)
- 커밋 메시지의 규칙은 다음과 같다.
```
자신의 역할군 - 한 문장의 간단한 요약\n
- 수정 내용 1\n
- 추가 내용 2
```
예를 들어, 클라이언트 개발에 대해 스켈레톤 코드를 간략히 작성한 커밋의 메시지는 다음과 같다.
```
Client - Add Skeleton Base\n
- client.c 파일 작성
```

## Branch
- master 브랜치에 절대로 바로 push하지 않는다.
- 하나의 기능에 대해 브랜치를 생성한다.
- 브랜치의 이름은 ASCII와 숫자로만 입력하며, 단어 사이에 하이픈(`-`)을 두어 구분한다. `dev-1.0`, `add-function`

## Pull Request
- 항상 pull-request를 통해 master 브랜치와 작업할 수 있도록 한다.
- 제목과 내용의 형식은 두지 않는다.
- 작업이 끝난 브랜치는 4주 동안 삭제하지 않는다.

## Issues
- 새로 필요한 기능 또는 코드의 변경 사항에 대해서만 작성한다.
- 원격 저장소에 커밋된 내역에 한해서만, 문제 제기 또는 코드의 수정 의견을 작성한다. 그 외에는 작성하지 않는다.

## Milestone
- 마일스톤의 기간은 2~3주 내외로 설정한다.

# Coding Convention
## 에디터 관련 설정
- 탭 사이즈(Tab Size)의 크기는 4 로 지정한다.
- 탭문자는 soft tabs가 아니여도 상관없다.

## 파일
- 파일명은 언더바(`_`)로 시작하지 않는다. `_main.c (X)`
- 파일명은 ASCII와 숫자만을 이용한 언더바체로 작성한다. `file_list.txt`
- 파일명과에 디렉토리의 이름을 포함하지 않는다. `/home/document/home_document_content.doc (X)`

## 변수
- 변수는 낙타체를 기본으로 한다.  `int theNameOfVariable = 10;`
- 전역변수는 `g_`로 시작하며, 구조체나 클래스의 멤버 변수는 `m_`으로 시작한다.
- 포인터나 참조표기는 타입이 아닌 변수명에 붙여적는다. `int &a = n; int *p = &n;`
- 상수는 대문자로만 표기한다. `#define MAX_NUMBER 1000`

## 구조체 및 클래스
- 구조체와 클래스의 이름은 파스칼체로 작성한다.

## 함수
- 함수 인자와 괄호 사이에는 공백을 두지 않는다. `func(10)`, `int func(int k);`

## 주석
- 한 줄 주석인 경우, 주석 표기와 메시지 사이의 1개의 공백을 적는다. `// comments`
- 여러 줄인 경우, 각 줄에 asterisk(`*`)를 두어 구분할 수 있도록 한다.

## 예시
```cpp
/*
 * File: example.cpp
 */
static int g_processes = 0;
class Foo {
private:
    // this is data
    int m_data;
public:
    Foo(int n = 0) : m_data(n) {}
    int get() const {
        return this.m_data;
    }
};
int main(){
    Foo bar(5);
    printf("%d\n", bar.get());
    return 0;
}
```
