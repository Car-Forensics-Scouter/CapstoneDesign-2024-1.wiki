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
  - 클래스 리터럴은 블록과 동일하게 들여쓴다.
  - 클래스의 각 메소드와 닫는 중괄호 다음에는 세미콜론을 사용하지 않는다.
  - 클래스의 상속 키워드로 @extends가 아닌 extends를 사용한다.

- 함수 표현식을 작성할 대에는 함수를 이전 레벨보다 2칸 들여써 작성한다.
   ```js
   prefix.something.LongFunctionName('whatever', (a1, a2) => {
     // Indent the function body +2 relative to indentation depth
     // of the 'prefix' statement one line above.
     if (a1.equals(a2)) {
       someOtherLongFunctionName(a1);
     } else {
       andNowForSomethingCompletelyDifferent(a2.parrot);
     }
   });
   ```

- **스위치문**은 블록과 동일하게 들여쓰며, break와 다음 case 사이의 공백은 선택

   ```js
   switch (animal) {
     case Animal.BANDERSNATCH:
       handleBandersnatch();
       break;
   
     case Animal.JABBERWOCK:
       handleJabberwock();
       break;
   
     default:
       throw new Error('Unknown animal');
   }
   ```
- **점\(** **\.** **\)** 을 이용하여 긴 메소드 체인을 작성할 때는 각 메소드마다 들여쓴다.
   ```js
   // bad 
   $('#items').find('.selected').highlight().end().find('.open').updateCount();
   
   // bad
   $('#items').
     find('.selected').
       highlight().
       end().
     find('.open').
       updateCount();
   
   // good
   $('#items')
     .find('.selected')
       .highlight()
       .end()
     .find('.open')
       .updateCount();
   
   // bad
   const leds = stage.selectAll('.led').data(data).enter().append('svg:svg').classed('led', true)
       .attr('width', (radius + margin) * 2).append('svg:g')
       .attr('transform', `translate(${radius + margin},${radius + margin})`)
       .call(tron.led);

   // good
   const leds = stage.selectAll('.led')
       .data(data)
     .enter().append('svg:svg')
       .classed('led', true)
       .attr('width', (radius + margin) * 2)
     .append('svg:g')
       .attr('transform', `translate(${radius + margin},${radius + margin})`)
       .call(tron.led);

   // good
   const leds = stage.selectAll('.led').data(data);
   ```
### 구문
- 한 줄에는 하나의 구문만을 작성한다.
- 모든 구문의 끝에는 세미콜론을 붙인다.
   ```js
   // bad
   let name = 'Cada'
   
   doSomething() saySomething()
   
   // good
   let name = 'Cada';
   
   doSomething();
   saySomething();
   ```

### 공백
- 한 줄이 80자를 넘기지 않도록 한다.

- 줄 공백 (Vertical Whitespace)

  - 줄 공백은 아래의 사항에서 나타날 수 있다.
    1. 각 구문 사이
    2. 클래스나 객체 리터럴 내의 연속적으로 작성된 메소드 사이
    3. 오브젝트 리터럴 내의 연속적으로 작성된 속성 사이에서는 선택적으로 빈 줄을 사용할 수 있다. 이는, 논리적 그룹을 만드는데 사용된다.
    4. 클래스나 객체 리터럴 내의 첫 메소드 전이나 마지막 메소드 다음에 빈 줄을 선택적으로 사용할 수 있다.
  - 줄 공백으로 2줄 이상 연속으로 사용하지 않는다.

```js
   // bad
   if (foo) {
     return bar;
   }
   return baz;
   
   // good
   if (foo) {
     return bar;
   }
   
   return baz;
   
   // bad
   const obj = {
     foo() {
     },
     bar() {
     },
   };
   return obj;
   
   // good
   const obj = {
     foo() {
     },
   
     bar() {
     },
   };
   
   return obj;
   
   // bad
   const arr = [
     function foo() {
     },
     function bar() {
     },
   ];
   return arr;
   
   // good
   const arr = [
     function foo() {
     },
   
     function bar() {
     },
   ];
   
   return arr;
   ```
- 칸 공백 (Horizontal Whitespace) <br>
  칸 공백은 리딩(줄의 시작), 트레일링(줄의 끝), 인터널로 나눌 수 있다.

  - 리딩 공백은 들여쓰기 규칙에 따라 언제든지 사용될 수 있다.

  - 트레일링 공백은 사용하지 않는다.

  - 칸 공백은 아래의 사항에서 나타날 수 있다.

    - if, for, catch와 같은 키워드와 소괄호 사이 (단, function과 super는 예외)
   ```js
   // bad
   if(myCondition) {
     // do something
   }
   
   // good
   if (myCondition) {
     // do something
   }
   ```
      - 안녕