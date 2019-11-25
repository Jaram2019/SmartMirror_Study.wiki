# Promise
- 자바스크립트 비동기 처리에 사용되는 객체
- 비동기 처리 : 특정 코드의 실행이 완료될 때까지 기다리지 않고 다음 코드를 먼저 수행하는 자바스크립트의 특성
- 서버에서 받아온 데이터를 화면에 표시할 때 사용함
- 콜백 함수로는 **에러, 예외처리가 어렵고 중첩으로 인해 복잡**해지기 때문

```JavaScript
//프로미스 생성
const promise1 = function(param){
  return new Promise(function(resolve,reject){
    if(param){
      resolve("바보");
    }
    else{
      reject("아닌데");
    }
  });
}
//프로미스 실행
promise1(true).then(function(result){
  console.log(result);//바보
},function(err){
  console.log(err);//아닌데
});
```
출처: https://jeong-pro.tistory.com/128 [기본기를 쌓는 정아마추어 코딩블로그]

- promise의 생성 방법은 new Promise((resolve, reject){...})

# Promise의 3가지 상태(states)
## Pending(대기) 
- 비동기 처리 로직이 아직 완료되지 않은 상태
- new Promise() 메서드를 호출하면 대기 상태가 됨

## Fulfilled(이행)
- 비동기 처리 로직이 완료된 상태
- Promise의 콜백 함수 인자 resolve를 실행하면 이행 상태가 됨
- 이에 대한 결과 값은 이후에 then() 메서드를 이용해 받을 수 있음

## Rejected(실패)
- 비동기 처리 로직이 실패한 상태 
- Promise의 콜백 함수 인자 reject를 실행하면 실패 상태가 됨
- 이에 대한 결과 값(실패한 이유, 실패 처리의 값)은 catch() 메서드를 이용해 받을 수 있음

![Promise](https://user-images.githubusercontent.com/17093142/69525716-0cb1ec80-0fac-11ea-8065-0f99b444c718.png)

```JavaScript
function getData() {
  return new Promise(function (resolve, reject) {
    reject('failed');
  });
}

// 1. then()으로 에러를 처리하는 코드
getData().then(function () {
  // ...
}, function (err) {
  console.log(err);
});

// 2. catch()로 에러를 처리하는 코드
getData().then().catch(function (err) {
  console.log(err);
});
```
