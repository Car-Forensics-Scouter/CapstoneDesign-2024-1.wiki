# 목차
- 소스파일
- 형식
- 변수
- 배열
- 객체
- 클래스
- 함수
- 문자열
- 숫자
- 제어문
<br>
<br>

## 소스파일
- 소스파일의 이름은 알파벳 대소문자, 하이픈(-), 밑줄(_)만으로 작성한다.
- 소스파일의 확장자명은 .js 으로 작성한다.
- 소스파일의 인코딩은 UTF-8 으로 작성한다.
- 탭을 이용한 들여쓰기는 하지 않는다.

## 형식
### 중괄호
- 중괄호는 하나의 구문만을 포함하고 있더라도 모든 제어문(i.e. if, else, for, do, while..)에 사용되어야 한다.
- if문의 경우, 하나의 구문만 포함할 경우, 같은 라인에 작성하고 중괄호를 생략할 수 있다.

```js
// bad
if (someVeryLongCondition())
  doSomething();

// No
for (let i = 0; i < foo.length; i++) bar(foo[i]);

// Yes
if (shortCondition()) foo();
```
1. 
- 중괄호의 사용은 **Kernighan and Ritchie Style**에 따른다.
  1. 여는 중괄호 전에는 줄을 바꾸지 않는다.
  2. 여는 중괄호 이후에 줄을 바꾼다.
  3. 닫는 중괄호 전에 줄을 바꾼다.
  4. 닫는 중괄호 이후에 줄을 바꾼다. 단, 닫는 중괄호 다음에 else, catch, while, 점, 세미콜론, 닫는 소괄호가 따라올 경우에는 줄을 바꾸지 않는다.
```js
class InnerClass {
  constructor() {}

  /** @param {number} foo */
  method(foo) {
    if (condition(foo)) {
      try {
        something();
      } catch (err) {
        recover();
      }
    }
  }
}
```

- 빈 블록의 경우, 여는 중괄호( { ) 바로 다음에 닫는 중괄호를 사용한다.
단, if-else 구조 혹은 try-catch-finally 구조에서의 빈 블록에서는 줄을 바꾼다.
```js
// Yes
function doNothing() {} 

// No
if (condition) {
// …
} else if (otherCondition) {} else {
  // …
}

// No
try { 
  // …
} catch (e) {}
```

### 들여쓰기
- 새로운 블록이 나타날 때 마다 두 칸의 공백(스페이스바)를 통해 들여쓴다.

- 배열, 객체는 블록과 동일하게 들여쓴다.

- 클래스