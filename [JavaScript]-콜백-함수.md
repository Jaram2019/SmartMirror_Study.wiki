# 콜백 함수
## 콜백 함수를 설명하기 전
자바스크립트에서 함수는 일급 객체이다.

일급 객체는 다음과 같은 조건을 만족한다.
1. 모든 요소는 할당의 대상이 될 수 있다.. (함수 표현식을 생각하면 쉽다)
2. 모든 요소는 함수의 매개변수로 전달할 수 있다.
3. 모든 요소는 함수의 반환값이 될 수 있다.
4. 모든 요소는 비교의 대상이 될 수 있다.

```javascript
// Example 1

function temp() {
    console.log("temp function");
}

let tf = temp;

tf(); // print "temp function"

let tf2 = function(){console.log("temp function 2");}

tf2(); // print "temp function 2"
```
1번 조건에 대한 예시이다.

함수를 생성해 tf라는 변수로 가리켜 함수를 호출했다.

함수 표현식 자체가 익명 함수를 변수로 가리키는 방식이다.

```javascript
function temp(callback){
    console.log(typeof(callback)); // print "function"
    callback();
}

function temp2(){
    console.log("Callback Function");
}

temp(temp2); // print "Callback Function"
```
2번 조건에 대한 예시이다.

temp 함수는 callback이라는 매개변수를 받아서 callback의 타입을 출력하고

callback을 함수로써 실행한다.

temp 함수를 실행할 때 temp2라는 함수를 매개변수로 넣어서 실행했다.

즉 함수를 매개변수로 넣을 수 있다.

이 때 temp2()라고 괄호를 작성해 전달하면 이는 함수 실행문을 전달한 것이기에 불가능하다.

```javascript
function temp(){
    return function() {console.log("Function Return");}
}

temp(); // temp가 리턴한 함수 그 자체
temp()(); // temp가 리턴한 함수 실행 print "Function Return"

let rf = temp();
rf(); // print "Function Return"
```
3번 조건에 관한 예시이다.

temp 함수는 익명 함수를 반환한다.

따라서 temp()를 실행하면 temp가 반환한 함수 그 자체를 가져오지만

temp()()를 실행하면 temp가 반환한 함수를 실행한다.

```javascript
function temp(){
    console.log("I am Groot");
}

function temp2(){
    console.log("I am not Groot");
}

let f1 = temp;
let f2 = temp;
let f3 = temp2;

if(f1 === f2){
    console.log("f1 and f2 is Same");
}
else{
    console.log("f1 and f2 is Diffrent");
}

if(f1 === f3){
    console.log("f1 and f3 is Same");
}
else{
    console.log("f1 and f3 is Diffrent");
}
```
4번 조건에 대한 예시이다.

간단하다. 함수를 비교할 수 있다.

위 코드에서는 함수를 할당한 변수를 비교한 것이지만

여기까지 이해했다면 감이 올 것이다. 그냥 비교할 수 있다.

하여튼 이러한 특성을 이용해 사용되는 기술 중 하나가 콜백 함수이다.

## 콜백 함수
콜백 함수를 한 마디로 하자면 함수의 매개변수로 넘겨주는 함수를 의미한다.

매개변수로 함수를 넘겨서 특정 이벤트가 발생하면 

해당 콜백 함수를 실행시키는 방법으로 많이 사용된다.

간단하게 예시를 들어보자면

웹 페이지에서 특정 버튼을 눌렀을 때,

눌린 버튼에 따라서 다른 동작을 하기 위해 콜백 함수를 사용한다.

```javascript
$("myButton").click(function() { //콜백 함수 });
```

이를 비동기 프로그래밍이라고 한다.

어떤 작업을 요청한 후 다른 작업을 수행하다 이벤트가 발생하면

그에 대한 응답을 받아 처리하는 것이다.

```javascript
function add(x, y, callback){
    setTimeout(callback, 1000, x + y); // callback 함수를 1000ms 이후에 실행, callback 함수에 x+y를 매개변수로 전달
}

let a = 3;
let b = 5;

add(a, b, function(num){
    a = a + 4;
    console.log(num); // a + b = 8 (1000ms 후에 실행)
});

console.log(a); // a = 3 (콜백 함수가 실행되기 전(1000ms 전) 값이 출력)

// add의 콜백함수가 완전히 실행된 후(2000ms 후) a 의 값을 출력
setTimeout(function(){
    console.log(a); // a = a + 4 = 7
}, 2000);
```
이에 대한 예시이다.

setTimeout이라는 함수를 이용해 일정 시간이 지났다는 이벤트가 발생하면

콜백 함수를 호출하도록 했다.

여기서 알 수 있듯이 콜백 함수를 이용하다보면

함수의 실행 시점이나 순서에 유의해야 한다.

또한 콜백 함수가 또다른 콜백 함수를 부르는 등의 콜백 함수 지옥에 빠질 수 있다.

이를 방지하기 위해서는 대표적으로 익명 함수를 전달하기 보다는

따로 함수를 작성하여 기명 함수로 전달하는 수가 있다.

이외에도 promise라는 방법이 있다.(미작성)

또한 콜백 함수는 클로저다. (미작성)