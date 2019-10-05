# 호이스팅 (Hoisting)
- 변수나 함수의 선언이 해당 유효범위 최상단으로 끌어올려지는 것을 의미한다.
- 정의는 선언과 할당으로 분리된다.
- 자바스크립트 엔진은 코드를 실행하기 전 선언된 변수와 함수들을 메모리에 미리 저장한다.

## 변수에서의 호이스팅
- 모든 변수선언은 호이스팅된다. 
- 변수가 함수 내에서 정의되었을 경우 변수 선언은 함수의 최상위로, 함수 바깥에서 정의되었을 경우 전역 컨텍스트의 최상위로 변경된다.

```javascript
console.log("temp : ", temp); // temp : undefined
var temp = "Hoisting"; // 정의 (선언 + 할당)
console.log("Really? temp is ", temp); // Really? temp is Hoisting
```

위에서 temp 변수는 첫 번째 출력 이후에 정의되었다. 

이는 첫 번째 출력 시 temp가 선언되지 않았다는 오류가 출력되었어야 했다. 

그러나 호이스팅이 발생해서 temp의 선언이 유효범위(위에서는 전역 컨텍스트) 최상위로 변경되면서 temp의 값은 undefined로 출력되었다. 

호이스팅에 의해서 자바스크립트 엔진은 아래와 같이 인식한 것이다.

```javascript
var temp; // 선언
console.log("temp : ", temp); // temp : undefined
temp = "Hoisting"; // 할당
console.log("Really? temp is ", temp); // Really? temp is Hoisting
```

- let/const 변수 역시 호이스팅된다. 
그러나 var와 동일하게 호출/할당 후 정의가 불가능하다.

이는 TDZ(Temporal Dead Zone) 때문이다.

let/const 변수는 유효범위의 시작부터 정의가 실행되기 전까지 TDZ에 존재한다.

TDZ에 존재하면 var의 경우와 같은 접근이 불가능하다.

```javascript
console.log("temp : ", temp); // ReferenceError: temp is not defined
let temp = "Hoisting";
console.log("Really? temp is ", temp);
```

var 변수의 호이스팅을 테스트해본 것 처럼 let 변수를 테스트 해보면 ReferenceError가 발생한다.

호이스팅은  되었으나 TDZ에 의해 변수 접근으로부터 보호받은 것이다.

-> 헷갈리니까 var 대신 TDZ에 의해 보호받는 let/const를 사용하도록 하자

## 함수에서의 호이스팅
- 함수 선언식은 호이스팅 되고 함수 표현식은 호이스팅 되지 않는다.

```javascript
temp(); // Hello, World!

function temp(){
    console.log('Hello, World!');
}
```
위 코드의 경우 temp()의 선언이 호출보다 아래에 있지만 

호이스팅에 의해서 유효범위 최상위로 끌어올려지게 되므로 temp() 호출에서 정상적으로 작동한다.

그러나 함수 표현식은 다르다.

```javascript
temp(); // TypeError: temp is not a function

var temp = function(){ console.log('Hello, World!') };
```
함수 표현식으로 함수를 작성한 위 코드의 경우 temp()를 호출했을 때 TypeError가 발생한다. 

그 이유는 temp라는 변수가 호이스팅에 의해서 유효범위의 최상위에서 선언은 되었지만 

temp가 가리키는 함수의 참조값이 할당이 되지 않았기 때문이다.

즉 temp를 호출했을 때 까지는 temp는 그저 변수의 형태를 취하고 있기 때문에 함수가 아니라는 오류가 발생한 것이다.

-> 이 역시 헷갈리니까 함수 표현식을 쓰도록 하자

## 결론
- 호이스팅에 의해서 복잡해 질 수 있기 때문에 var 보다는 let/const를, 함수 선언식보다는 함수 표현식을 권장한다. 