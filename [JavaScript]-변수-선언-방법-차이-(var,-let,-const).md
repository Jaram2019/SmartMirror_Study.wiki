# [JavaScript] 변수 선언 방법 차이 (var, let, const)
- var : ES6(ESMA Script 6, 자바 스크립트 버전) 표준 이전 방법
- let, const : ES6 표준 이후 방법

## var
- function 단위의 scope를 가진다. 
var로 선언한 변수의 유효 범위가 변수가 선언된 해당 함수 내이다.

```javascript
// 1. 함수 내에서 선언하지 않은 경우
for(var i=0; i<10; i++){
    console.log('i is ',i);
}
console.log('After for loop \'i\' is ', i); // i is 10 정상적으로 출력된다

// 2. 함수 내에서 선언한 경우
function counter(){
    for(var j=0; j<10; j++){
        console.log('j is ', j);
    }
}

counter();
console.log('After counter() \'j\' is ', j); // ReferenceError: j is not defined
```
{} 블록 단위가 아닌 function 단위이기 때문에 1번의 경우 for 문 안에서 i를 선언했지만 for 문 바깥에서도 i를 불러 올 수 있다.

- 동일한 이름의 변수 재선언 가능

```javascript
var temp = 'Hello World!';
console.log(temp);

var temp = 'Hell World!';
console.log(temp);
```
동일한 이름을 가진 변수를 재선언해도 오류가 나지 않는다.

이는 유연하다는 장점을 가지지만 재선언하면 안 되는 변수를 재선언해 버리는 문제가 있다.

이 때문에 ES6부터는 새로운 변수 선언 방법이 제시되었다.

## let
- block 단위의 scope를 가진다.
let으로 선언한 변수의 유효 범위는 해당 변수가 선언된 block ({}) 내부이다.

```javascript
for(let i=0;i<10;i++){
    console.log('i is ',i);
}
console.log('After loop \'i\' is ',i); // Reference Error: i is not defined
```
var로 변수를 선언했을 때와는 다르게 for 문이 끝난 후 i의 값을 출력했을 때 Reference Error를 출력한다.

이는 let으로 선언한 i의 유효범위(scope)가 for 문 block 내부이기 때문이다.

- 동일한 이름의 변수 재선언 불가능

```javascript
let temp = "Hello World!";
console.log(temp);

let temp = "Hell World!"; // SyntaxError: Identifier 'temp' has already been declared
console.log(temp);
```
이미 선언한 이름의 변수를 재선언하면 SyntaxError가 발생하게 된다.

## const
- let과 동일하게 block 단위의 scope를 가진다.
- 선언과 동시에 값 할당을 해야하며 변수의 재선언, 재할당이 불가능하다.(읽기 전용 상수)

```javascript
const temp = 'CODE';
temp = 'COODE'; // TypeError: Assignment to constant variable.
```

let과 동일하게 재선언이 불가능하며, const 변수에 재할당 시에도 TypeError가 발생한다.

**let과 const를 이용하면 좀 더 명확한 변수 선언이 가능하다.**

++ 
- var, let, const를 생략하고 변수 선언을 할 수 있다.
이는 어디서 선언해도 전역 변수로 선언되기 때문에 예상치 못한 오작동을 초래할 수 있다.