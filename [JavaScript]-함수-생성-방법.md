# 함수 생성 방법
JavaScript에서는 세 가지 방식으로 함수를 정의할 수 있다.

## 함수 선언식(Function Declaration)
- function 이라는 키워드로 함수를 선언한다.
```javascript
// function 함수명(인자){
//    내용
//}

function temp(){
    console.log('Function Declaration.');
}

temp(); // print Function Declaration.
```
일반적인 프로그래밍 언어의 함수 선언, 호출과 비슷하다.

반드시 함수 이름을 명시해야 한다.

## 함수 표현식(Function Expression)
- 값을 반환하는 식 또는 코드를 의미한다. 

```javascript
// let 변수명 = function (인자) {
//    내용
//};

let temp = function() { console.log("Function Expression."); };

temp(); // print Function Expression
```
위의 코드는 function으로 표현한 익명 함수의 참조값을 temp라는 변수에 할당한 것이다.
 
해당 함수는 temp를 통해 호출할 수 있다.

function으로 표현한 익명 함수에 이름을 붙일 수는 있으나 

그 이름으로 함수를 호출하는 것은 불가능하다. (ReferenceError : not defined 발생)

## 함수 생성자
- new 키워드를 통해 Function 객체를 생성하는 방법이다.
```javascript
let temp = new Function('x', 'y','return x+y');

console.log(temp(1,2)); // print 3
```
위 코드는 Function 객체를 생성해 temp에 저장하고 이를 호출한 것이다.

함수 생성자에 관해서는 여기서 크게 다루지 않겠습니다. 

## 함수 선언 vs 함수 표현
- 함수 선언식은 호이스팅에 영향을 받지만, 함수 표현식은 호이스팅에 영향을 받지 않는다. (호이스팅에 관한 위키 문서 참조{미완})

- 함수 표현식은 클로저(Closure)로 사용될 수 있다. (클로저에 관한 위키 문서 참조{미완})

- 함수 표현식은 콜백 함수로 사용될 수 있다. (콜백에 관한 위키 문서 참조{미완})

-> 함수 표현식의 장점이 더 많지만 편한 방식으로 코딩하기