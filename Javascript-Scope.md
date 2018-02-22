_이 문서는 공식 자료가 아니고 개인 공부를 정리한 것이기 때문에 틀린 내용이 있을 수 있습니다._

<br>
나한테 Javascript의 scope은 정확히는 몰라도 여차저차 개발하다보면 되기는 되어서 좀 꼼꼼하지 못하게 공부하고 사용하는 경향이 있다. 이번에 한 번 쫙 공부를 해봤는데 정리를 해보기로. (레퍼런스에 있는 링크를 다시 적은 수준이지만...)

## Scope이란?
Javascript에서 scope은 내 코드의 현재 context 이다. scope은 전역(global) 또는 지역(local)으로 정의될 수 있다. 쉽게 말하자면 내가 ScopeA에 속하는가 아니면 ScopeB에 속하는가를 파악하는 것이라고 볼 수 있다.

## Global Scope
어떤 특정 Javascript 코드를 작성하기 전에 우리는 Global scope에 있다. 만약 어떤 변수를 선언한다면 이것은 global로 정의된다.
```javascript
//glocal scope
var name = 'Lottie';
```

## Local Scope
local scope은 global scope외의 scope을 말한다. 일반적으로 javascript는 block scope이 아닌 **function scope** 을 가진다고 한다. 즉 어떤 function을 정의 할 때 마다 그 자신의 local scope이 생긴다는 말이다. 그리고 어떤 function 내에 정의된 function은 바깥의 function에 연결된 local scope을 가지고 있다.
또, local scope에 있는 변수들은 바깥에 노출되지 않는다는 특징을 가지고 있다.

```javascript
//global scope
var myFunction = () => {
  //myFunction's local scope
  var name = 'Lottie';
  console.log(name); //Lottie
};

console.log(name); //Uncaught ReferenceError: name is not defined
```
변수 _name_ 의 scope은 local로 제한되고, 부모 scope(여기서는 global)에 노출되지 않기 때문에 에러가 뜬다.

## Function Scope
앞서 말했듯이 Javascript에서는 무조건 Function 단위로 새로운 scope이 생긴다. block scope이 아니라는 말은 for문이나 while문, if문, switch문 등에 의해 새로운 scope이 생기지 않는다는 말이다. (C, Java 등의 언어는 이에 의해 생긴다.)

```javascript
// Scope A
var myFunction = function () {
  // Scope B
  var myOtherFunction = function () {
    // Scope C
  };
};
```
잊지말자! `new function = new scope`
<br>
_(주의할 점은 new scope이라는 개념과 this는 또 다르다는 점..이거 너무 헷갈린다)_

## Lexical Scope
하나의 function내에 다른 function이 있다면, 내부의 function은 외부의 function의 scope에 접근할 수 있다. 우리는 이것을 **Lexical Scope** 혹은 **Closure**, 또는 **Static Scope** 이라고 부른다.

아래는 간단한 예.
```javascript
// Scope A
var myFunction = function () {
  // Scope B
  var name = 'Lottie'; // defined in Scope B
  var myOtherFunction = function () {
    // Scope C: `name` is accessible here!
  };
};
```
Lexical Scope은 부모 scope에 정의된 어떠한 변수, object, function과도 쉽게 연동되고, scope chain에서 접근 가능하다.

```javascript
var name = 'Lottie';
var scope1 = function () {
  // name 은 여기서 접근 가능하다.
  var scope2 = function () {
    //  name 은 여기서도 접근 가능하다.
    var scope3 = function () {
      //  name 은 여기서도 역시 접근 가능하다.
    };
  };
};
```
반대의 경우에는 적용되지 않는다.
```javascript
// name = undefined
var scope1 = function () {
  // name = undefined
  var scope2 = function () {
    // name = undefined
    var scope3 = function () {
      var name = 'Lottie'; // local scope
    };
  };
};
```

## Scope Chain

정의된 function 각각은 자신만의 중첩된 scope을 가지고 있다. 다른 function 안에 정의된 local scope을 가진 내부 function은 바깥 function과 연결되어 있다. 그 연결을 우리는 scope chain이라고 부른다(위의 예제에서 처럼). 코드 안에 어디에 위치하느냐가 scope chain에서의 scope을 결정한다. function내의 어떤 변수를 ‘resolve’할 때, Javascript는 변수를 찾을 때까지 그 scope - scope chain의 가장 내부 scope - 에서 시작해서 scope chain을 따라 바깥쪽 scope 방향으로 검색을 한다.


## Closure 클로저
위에서도 잠깐 나온 클로저란 개념. 짚고 넘어가보자.
클로저는 외부함수의 변수에 접근할 수 있는 내부함수를 말한다. 위의 Lexical scope, scope chain 과 다 일맥상통하는 말이다.
<br>
클로저는 세 가지의 scope chain을 가진다. 클로저 자신에 대한 접근, 외부 함수의 변수에 대한 접근, 그리고 전역 변수에 대한 접근 !

내부함수는 외부함수의 변수뿐만 아니라 파라미터에도 접근할 수 있고, 외부함수의 arguments객체를 호출할 수는 없다고 한다.
```javascript
function showName(firstName, lastName) {
    var nameIntro = "Your name is ";
    // 이 내부 함수는 외부함수의 변수뿐만 아니라 파라미터 까지 사용할 수 있습니다.
    function makeFullName() {
        return nameIntro + firstName + " " + lastName;
    }
    return makeFullName();
}
showName("Michael", "Jackson"); // Your name is Michael Jackson
```
### 클로저 특징
1. 클로저는 외부함수가 리턴된 후에도 외부함수의 변수에 접근할 수 있다.
2. 클로저는 외부함수 변수에 대한 **참조** 를 저장한다.

클로저는 위의 두 특징이 있고, 이에 따라 사용할 때 주의해야한다.

먼저 _1. 클로저는 외부함수가 리턴된 후에도 외부함수의 변수에 접근할 수 있다._
<br>
음, 이 말은.. 자바스크립트의 함수가 실행되었을 때, 함수는 **자신이 생성되었을 때와 동일한 스코프 체인을 사용한다.** 그러므로 내부함수를 외부함수가 리턴된 후에 호출해도 외부함수의 변수를 사용할 수 있게 된다는 말이다.
아래 예제를 보자.
```javascript
function celebrityName(firstName) {
    var nameIntro = "This is celebrity is ";
    // 이 내부 함수는 외부함수의 변수와 파라미터에 접근할 수 있습니다.
    function lastName(theLastName) {
        return nameIntro + firstName + " " + theLastName;
    }
    return lastName;
}
var mjName = celebrityName("Michael"); // 여기서 celebrityName 외부함수가 리턴됩니다.
// 외부함수가 위에서 리턴된 후에, 클로저(lastName)가 호출됩니다.
// 아직, 클로저는 외부함수의 변수와 파라미터에 접근 가능합니다.
mjName("Jackson"); // This celebrity is Michael Jackson
```

다음으로 _2. 클로저는 외부함수 변수에 대한 **참조** 를 저장한다._ 를 살펴보자.
<br>
클로저는 실제 값을 저장하지 않고, 참조값을 저장한다. 클로저가 호출되기 전에 외부함수의 변수가 변경되면 나의 예상과는 다른 결과가 나오기 때문에 주의해야한다!

```javascript
function celebrityID() {
    var celebrityID = 999;
    // 우리는 몇개의 내부 함수를 가진 객체를 리턴할것입니다.
    // 모든 내부함수는 외부변수에 접근할 수 있습니다.
    return {
        getID: function() {
            // 이 내부함수는 갱신된 celebrityID변수를 리턴합니다.
            // 이것은 changeThdID함수가 값을 변경한 이후에도 celebrityID의 현재값을 리턴합니다.
            return celebrityID;
        },
        setID: function(theNewID) {
            // 이 내부함수는 외부함수의 값을 언제든지 변경할 것입니다.
            celebrityID = theNewID;
        }
    }
}
var mjID = celebrityID(); // 이 시점에, celebrityID외부 함수가 리턴됩니다.
mjID.getID(); // 999
mjID.setID(567); // 외부함수의 변수를 변경합니다.
mjID.getID(); // 567; 변경된 celebrityID변수를 리턴합니다.
```
> 위 예제는 내부함수가 외부함수의 변수를 변경하는 것을 보여준다.

주의 할 유형
<br>
클로저가 갱신된 외부함수의 변수에 접근함으로써, 외부함수의 변수가 for문에 의해 변결될 경우 의도치 않은 버그가 발생할 수 있다.
```javascript
function celebrityIDCreator(theCelebrities) { //외부함수
    var i;
    var uniqueID = 100;
    for (i=0; i<theCelebrities.length; i++) {
        theCelebrities[i]["id"] = function() { ///익명의 내부함수
            return uniqueID + i;
        }
    }
    return theCelebrities;
}
var actionCelebs = [{name:"Stallone", id:0}, {name:"Cruise", id:0}, {name:"Willis", id:0}];
var createIdForActionCelebs = celebrityIDCreator(actionCelebs); //외부함수 리턴
var stalloneID = createIdForActionCelebs[0];
console.log(stalloneID.id()); // 103 //익명의 내부함수 실행
```
위의 예제에서, 익명의 내부함수가 실행될 시점에서는 i의 값이 3이다. 숫자 3은 uniqueID인 100이 더해져 모든 celebritiesID에 103을 할당하게 된다. 그래서 기대했던 (100, 101, 102) 와는 달리 모든 리턴된 배열의 id가 103이 된다.

이런 결과가 나타난 이유는, 클로저는(이 예제에서 내부의 익명함수) 외부 변수에 대해 값이 아닌 참조로 접근하기 때문이다. 즉, 클로저는 최종 갱신된 변수(i)에 대해서만 접근할 수 있으므로, 외부 함수가 전체 for문을 실행하고 리턴한 최종 i의 값을 리턴하게 된다.

이런 부작용을 해결하기 위해 IIFE가 사용된다.

```javascript
function celebrityIDCreator(theCelebrities) {
    var i;
    var uniqueID = 100;
    for (i=0; i<theCelebrities.length; i++) {
        theCelebrities[i]["id"] = function(j) {
            // j 파라미터는 호출시 즉시 넘겨받은(IIFE) i의 값이 됩니다.
            return function() {
                // for문이 순환할때마다 현재 i의 값을 넘겨주고, 배열에 저장합니다.
                return uniqueID + j;
            } () // 함수의 마지막에 ()를 추가함으로써 함수를 리턴하는 대신 함수를 즉시 실행하고 그 결과값을 리턴합니다.
        } (i); // i 변수를 파라미터로 즉시 함수를 호출합니다.
    }
    return theCelebrities;
}
var actionCelebs = [{name:"Stallone", id:0}, {name:"Cruise", id:0}, {name:"Willis", id:0}];
var createIdForActionCelebs = celebrityIDCreator(actionCelebs);
var stalloneID = createIdForActionCelebs[0];
console.log(stalloneID.id); // 100
var cruiseID = createIdForActionCelebs[1];
console.log(cruiseID.id); // 101
```
내가 본 블로그에서 저렇게 써있었지만, 이런식으로 바꿔도 같은 동작을한다.
```javascript
function celebrityIDCreator(theCelebrities) {
    var i;
    var uniqueID = 100;
    for (i=0; i<theCelebrities.length; i++) {
        theCelebrities[i]["id"] = function(j) {
            return uniqueID + j;
        } (i);
    }
    return theCelebrities;
}
```
혹은
```javascript
function celebrityIDCreator(theCelebrities) { //외부함수
    var i;
    var uniqueID = 100;
    for (i=0; i<theCelebrities.length; i++) {
        theCelebrities[i]["id"] = (function() { ///익명의 내부함수
            return uniqueID + i;
        })();
    }
    return theCelebrities;
}
```
굳이 더 복잡하게 매개변수를 넣고, function을 두 번이나 감싸는 지 그 이유에 대해서는 [자바스크립트 클로저 쉽게 이해하기
](http://chanlee.github.io/2013/12/10/understand-javascript-closure/) 이 곳 댓글란에 토론이 있으니 참고하는 게 좋을 것 같다.

## 'this'

## .call(), .apply(), .bind()를 이용하여 scope 변경하기

## Private 및 Public Scope 만들기

_**이 문서는 현재 작성 중입니다.**_

### Reference
* [Everything you wanted to know about JavaScript scope](https://toddmotto.com/everything-you-wanted-to-know-about-javascript-scope/)
* [Javascript - scope에 대해 알고자 했던 모든 것](http://hochulshin.com/everything-about-javascript-scope/)
* [자바스크립트 클로저 쉽게 이해하기
](http://chanlee.github.io/2013/12/10/understand-javascript-closure/)
* [Understand JavaScript Closures With Ease](http://javascriptissexy.com/understand-javascript-closures-with-ease/)
* [자바스크립트에서 사용되는 this에 대한 설명 1
](http://webframeworks.kr/tutorials/translate/explanation-of-this-in-javascript-1/)
