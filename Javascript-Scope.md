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

default로 _this_ 는 가장 바깥의 global object인 _Window_ 객체를 가리킨다.
_this_ 의 값은 function을 어떻게 호출하느냐에 따라 달라지는데, JavaScript에서는 아래의 네 가지 방식으로 function을 실행할 수 있다.

* 함수실행: `alert('Hellow World!')`
* 메소드로서의 함수 실행: `console.log('Hellow World!')`
* 생성자 실행: `new RegExp('\d')`
* 간접 실행: `alert.call(undefined, 'Hello World!')`

### 함수 실행과 함수 실행에서의 this
함수 실행은 함수 객체로 계산 될 표현식이 열림 괄호, 콤마로 구분되는 인자들, 그리고 닫힘 괄호와 함께 수행된다.
<br>
이 표현식은 myObject.myFunction 과 괕이 메소드를 실행하기 위해 사용하는 속성 접근자가 될 수 없다. 예를 들어 `[1,5].join(',')` 는 함수 실행이 아니라 **메소드 호출** 이다

함수 실행에 대한 간단한 예제
```javascript
function hello(name) {
  return `Hello ${name}!`;
}

var message = hello('World');
console.log(message); //'Hello World!'
```
`hello('World')`는 **함수 실행** 이다. `hello` 표현식은 뒤따라 오는 'World' 인자와 함께 함수 객체로 계산 될 것이다.

심화 예제로 **IIFE(즉시실행함수)** 가 있다.
```javascript
var message = (function(name) {
   return `Hello ${name}!`;
})('World');
console.log(message) // => 'Hello World!'
```
즉시실행함수 역시 함수 실행의 종류 중 하나다. 앞 부분에 위치한 괄호 쌍은 함수 객체로 바뀔 표현식이고, 뒤에 위치한 괄호 쌍은 함수에 전달될 인자들이다.

함수 실행에 대한 설명은 이 정도로 하고, 이 때의 this는 어떤 값일까?
> 함수 실행에서의 this는 전역 객체(Window) 이며, 엄격 모드(strict mode)에서는 undefined다.

엄격 모드에 대해서는 다음에 정리해보도록 하고...
아래 예제를 통해 확인해보자.
```javascript
function sum(a, b) {
   console.log(this === window); // => true
   this.myNumber = 20; // 전역 객체에 'myNumber'라는 속성을 추가
   return a + b;
}
// sum()은 함수 호출이다.
// sum()에서의 this는 전역 객체다. (window)
sum(15, 16);     // => 31
window.myNumber; // => 20
```
sum(15, 16)이 실행되자마자, 자바스크립트는 자동으로 this를 전역 객체로 가진다.
<br>
this가 함수 스코프 밖(최상단: 전역 실행 문맥)에서 사용되었을 경우, 여기서의 this 역시 전역 객체를 참조하게 된다.
```javascript
console.log(this === window); // => true
this.myString = 'Hello World!';
console.log(window.myString); // => 'Hello World!'
```
```html
<!-- In an html file -->
<script type="text/javascript">
   console.log(this === window); // => true
</script>
```
#### 주의! 내부 함수에서 this를 사용할 때!
함수 실행할 때 흔히 하는 실수가 외부 함수에서의 this와 내부 함수에서의 this를 동일하게 생각하는 것이다.

내부 함수의 문맥은 외부 함수의 문맥에 의존되는 게 아니라 오직 실행 환경에 좌우된다. 기대하는대로 this가 동작되려면 수정이 필요하다 (call, apply, bind 함수를 적용)

아래의 예제는 두 수의 함계를 계산해준다.
```javascript
var numbers = {
   numberA: 5,
   numberB: 10,
   sum: function() {
     console.log(this === numbers); // => true
     function calculate() {
       // this는 window, 엄격 모드였으면 undefined
       console.log(this === numbers); // => false
       return this.numberA + this.numberB;
     }
     return calculate();
   }
};
numbers.sum(); // NaN, 엄격 모드였으면 TypeError
```
>`numbers.sum()`은 객체 내에 있는 메소드를 실행하는 것이다. 그래서 `sum` 메소드 내의 this는 `numbers` 객체다. `calculate` 함수는 `sum` 내부에 정의되어있다. 그래서 아마도 `calculate()` 역시 this를 `numbers` 객체로 바라보고 있을 거라고 예상한다. 하지만 `calculate()`은 메소드 실행이 아닌 **함수 실행** 이다. 그리고 이 함수에서의 this는 전역 객체인 window다. (만약, 엄격 모드였다면 undefined) 비록 외부 함수의 문맥이 numbers 객체지만, calculate 함수에는 영향을 미치지 않는다.

이 문제를 해결하기 위해 calculate 함수 역시 sum method와 동일한 문맥이 되어야 한다. 그래야 numberA와 numberB 속성에 접근 할 수 있기 때문이다. 해결책 중 하나로 .call 메소드를 사용하는 것이다.

```JavaScript
var numbers = {
   numberA: 5,
   numberB: 10,
   sum: function() {
     console.log(this === numbers); // => true
     function calculate() {
       console.log(this === numbers); // => true
       return this.numberA + this.numberB;
     }
     // 문맥을 수정하기 위해 .call() 메소드를 적용
     return calculate.call(this);
   }
};
numbers.sum(); // => 15
```
메소드 실행, call 은 뒤에 자세히 보기로 하자!

### 메소드 실행과 메소드 실행에서의 this
메소드는 객체의 속성으로 있는 함수다. 예를 들어
```JavaScript
var myObject = {
  // helloFunction is a method
  helloFunction: function() {
    return 'Hello World!';
  }
};
var message = myObject.helloFunction();
```
`helloFunction` 은 myObject의 메소드이다. 메소드에 접근하기 위해서는 `myObject.helloFunction` 과 같은 속성 접근자를 이용해야한다.<br>
메소드 실행은 속성 접근자 형태의 표현식이 함수 객체로 계산되면서 실행된다. 이 표현식은 함수와 마찬가지로 열림 괄호, 함수에 전달할 인자, 닫힘 괄호의 구조이다.

앞서 설명한 함수 실행과 메소드 실행이 다르다는 점은 중요하다. 왜냐하면 둘은 서로 다른 타입이기 때문이다. 둘의 가장 큰 차이점은 메소드 실행은 속성 접근자를 통해 function(.functionProperty() or 'functionProperty')를 호출한다. 반면에 함수 실행은 속성 접근자를 사용하지 않고, ()와 같이 바로 호출한다.
```javascript
['Hello', 'World'].join(', '); // 메소드 실행
({ ten: function() { return 10; } }).ten(); // 메소드 실행
var obj = {};
obj.myFunction = function() {
  return new Date().toString();
};
obj.myFunction(); // 메소드 실행

var otherFunction = obj.myFunction;
otherFunction();     // 함수 실행
parseFloat('16.60'); // 함수 실행
isNaN(0);            // 함수 실행
```
메소드 실행에서의 this는?
> 메소드 실행에서의 this는 메소드를 소유하고 있는 객체다. 객체 내에 있는 메소드를 실행할 때, 여기서의 this는 객체 자신이다.

숫자를 증가하는 메소드를 가진 객체를 하나 만들어보자.
```JavaScript
var calc = {
  num: 0,
  increment: function() {
    console.log(this === calc); // => true
    this.num += 1;
    return this.num;
  }
};
// 메소드 실행. 여기서의 this는 calc.
calc.increment(); // => 1
calc.increment(); // => 2
```
calc.increment() 호출은 increment 함수의 문맥을 calc 객체로 만들어준다. 그래서 this.num 참조로 number 속성을 증가시하는 게 가능하도록 해준다. <br>


그리고 자바스크립트 객체는 프로토타입에 있는 메소드를 상속 받는다. 상속 받은 메소드를 객체 내에서 실행한다면 메소드에서의 문맥은 객체 자신을 가리키게 된다. 음 프로토타입에 대해서도 나중에 다뤄보기로..

```JavaScript
var myDog = Object.create({
  sayName: function() {
     console.log(this === myDog); // => true
     return this.name;
  }
});
myDog.name = 'Milo';
// 메소드 실행. 여기서의 this는 myDog.
myDog.sayName(); // => 'Milo'
```
Object.create()는 myDog라는 새로운 객체를 만들고, 프로토타입을 설정한다. myDog 객체는 sayName이라는 메소드를 상속받는다. myDog.sayName()이 실행될 때, myDog가 실행 문맥이다.

ECMAScript 6의 class 예약어에서 메소드 실행 문맥은 위와 마찬가지로 인스턴스 자신을 가리킨다.
```JavaScript
class Planet {
  constructor(name) {
    this.name = name;
  }
  getName() {
    console.log(this === earth); // => true
    return this.name;
  }
}
var earth = new Planet('Earth');
// 메소드 실행. 여기서의 this는 earth.
earth.getName(); // => 'Earth'
```

#### 주의! 객체로부터 메소드를 분리할 때!
객체 내에 있는 메소드는 별도의 변수로 분리할 수 있다. 이 변수를 통해 메소드를 호출할 때, 여기서의 this가 메소드가 정의되어있는 객체라고 생각할 수 있다.

사실, 객체 밖에 있는 메소드를 호출할 경우, 함수 실행을 한 결과와 같다. 함수 실행을 할 경우 this는 전역 객체인 window를 가리킨다.(엄격 모드에서는 undefined)

아래는 Animal 생성자로 myCat이라는 인스턴스를 생성하는 예제다. 그리고 setTimeout() 함수로 1초 뒤 myCat 객체의 정보를 출력한다.
```JavaScript
function Animal(type, legs) {
  this.type = type;
  this.legs = legs;
  this.logInfo = function() {
    console.log(this === myCat); // => false
    console.log('The ' + this.type + ' has ' + this.legs + ' legs');
  }
}
var myCat = new Animal('Cat', 4);
// "The undefined has undefined legs" 출력
// 혹은 엄격모드라면 TypeError 출력
setTimeout(myCat.logInfo, 1000);
```
아마도 setTimeout으로 myCat.logInfo()를 호출할 때, myCat 객체가 출력될 거라고 예상할 것이다.
<br>
하지만 **setTimeout의 매개변수로 전달되었기 때문에 메소드는 객체로부터 분리** 되어있고, 1초 뒤 함수 실행이 된다. **logInfo가 함수로써 실행되기 때문에 여기서의 this는 전역 객체** 이거나 엄격 모드에서라면 undefined다. 그렇기 때문에 객체의 정보를 기대한 것대로 출력하지 못한다.

이럴 경우 .bind 를 통해 강제로 scope을 지정해줄 수 있다.
```javascript
setTimeout(myCat.logInfo.bind(myCat), 1000);
```
.bind 에 대해서는 조금 있다가 다시 보기로 하자!

### 생성자 실행과 생성자 실행에서의 this

생성자 실행은 표현식 앞에 new라는 키워드가 붙었을 때, 함수 객체로 계산되어 수행된다. 이 표현식은 함수와 마찬가지로 열림 괄호, 함수에 전달할 인자, 닫힘 괄호의 구조다. 예를 들어 new RegExp('\d')와 같다.

아래의 예제는 Country라는 함수가 생성자로 실행되는 내용이다.
```javascript
function Country(name, traveled) {
   this.name = name ? name : 'United Kingdom';
   this.traveled = Boolean(traveled); // boolean으로 타입 변환
}
Country.prototype.travel = function() {
  this.traveled = true;
};
// Constructor invocation
var france = new Country('France', false);
// Constructor invocation
var unitedKingdom = new Country;

france.travel(); // Travel to France
```
`new Country('France', false)`은 Country 함수의 생성자 실행이다. 이것의 실행 결과는 France라는 이름을 가진 새로운 객체다. 만약 생성자에 아무런 매개 변수 없이 실행 된다면, `new Country` 처럼 괄호가 생략되어도 된다.

ECMAScript 6에서는 생성자를 class라는 키워드로 정의할 수 있게 해준다.
```javascript
class City {
  constructor(name, traveled) {
    this.name = name;
    this.traveled = false;
  }
  travel() {
    this.traveled = true;
  }
}
// 생성자 실행
var paris = new City('Paris', false);
paris.travel();
```
new City('Paris')은 생성자 실행이다. 이 객체에서 초기 값은 constructor라는 특수 메소드로 설정할 수 있다. 이 메소드 내에서의 this는 새로 만들어지는 객체를 바라보게 된다.

생성자 호출은 **생성자의 프로토타입으로부터 속성을 상속받는 새로운 빈 객체** 를 만든다. 생성자 함수의 역할은 객체를 초기화하는 것이다. 이미 알고 있을지도 모르지만, 이 타입에서 this는 인스턴스를 가리킨다.

myObject.myFunction과 같은 속성 접근자가 new 키워드 뒤에 오게되면, 자바스크립트는 메소드 실행이 아닌 생성자 실행으로 계산한다. 예를 들어 new myObject.myFunction()의 경우, 첫 번째로 extractedFunction = myObject.myFunction과 같이 함수가 추출되고, 그 다음으로 new extractedFunction()와 같이 생성자 실행으로 새로운 객체가 만들어진다.

생성자 실행에서의 this는?
> 생성자 실행에서의 this는 새롭게 만들어진 객체이다.

생성자 실행에서의 문맥은 새롭게 만들어진 객체다. 생성자 실행은 객체에 초기값을 셋팅하기 위해 사용된다. 초기값 셋팅의 예로는 생성자 함수의 매개 변수로 받은 데이터, 속성을 위한 환경 변수, 이벤드 핸들러 등이 있다.

아래 예제를 통해 문맥을 체크해보자.
```javascript
function Foo () {
  console.log(this instanceof Foo); // => true
  this.property = 'Default Value';
}
// 생성자 실행
var fooInstance = new Foo();
fooInstance.property; // => 'Default Value'
```
new Foo()은 생성자 실행이다. 여기서의 문맥은 Foo의 인스턴스가 된다. Foo의 내부에서는 초기값이 셋팅되었다. this.property는 default value라는 값을 가진다.

#### 주의! new 를 깜빡할 때!
new 키워드를 작성하지 않으면 생성자 실행이 아닌 함수 실행이 되기 때문에 this가 전역 객체를 가리키게 된다. 생성자 실행을 할 때 반드시 new 를 잊지말고 작성할 것!

```JavaScript
function Vehicle(type, wheelsCount) {
  this.type = type;
  this.wheelsCount = wheelsCount;
  return this;
}
// Function invocation
var car = Vehicle('Car', 4);
car.type;       // => 'Car'
car.wheelsCount // => 4
car === window  // => true
```
위의 예제에서 Vehicle('Car', 4)은 속성을 window 객체에 추가한다.


마지막으로 네 번째 방식인 간접 실행에 대해서 자세히 보도록 하자.

## .call(), .apply(), .bind()를 이용하여 scope 변경하기
우리는 위에서 본 것 처럼 함수를 call 하는 방식에 따라 this값이 변경되는 걸 알았기 때문에 scope을 조작할 필요가 있다는 것도 알았다.

반복문에서의 this를 고쳐볼 샘플 코드
```javascript
var links = document.querySelectorAll('nav li');
for (var i = 0; i < links.length; i++) {
  console.log(this); // [object Window]
}
```
위의 코드에서 this값은 어떤 element를 가리키지 않고, scope을 변경하기 위해 아무런 행동도 안했기 때문에 this는 전역객체인 window를 가리킨다.

### .call()과 .apply()
위의 코드를 변경해서 배열 내의 각  element를 this 값으로 바꿔보자
```JavaScript
var links = document.querySelectorAll('nav li');
for (var i = 0; i < links.length; i++) {
    (function () {
      console.log(this);
    }).call(links[i]);
}
```
위의 this의 값이 반복되는 element를 가리키도록 function의 scope을 links[i]로 변경했다.

### .call()과 .apply() 차이
위처럼 scope을 변경할 때 두 메소드를 사용하는데, 이 둘 사이에 약간의 차이가 있다.
<br>
.call()(scope, arg1, arg2, arg3)은 쉼표를 이용해 각 각의 인수를 구분하는 반면, .apply(scope, [arg1, agr2])는 하나의 배열을 이용해 인수를 넘겨준다.

call() 또는 .apply()를 하더라도 실제 function을 호출한다는 점에서는 동일하다.

```JavaScript
myFunction(); //myFunction 호출
```
.call()을 사용해서 function을 호출 해보자.
```javascript
myFunction.call(scope); //.call()을 이용해 myFunction 호출
```

### .bind()
.bind()는 function을 호출하지 않는다. 대신 function을 호출하기 전에 그 값들과 바인드 할 뿐이다.
<br>
무슨 소리인고 하니..

우리는 function reference에 인수를 넣어 다른 function의 인수로 사용할 수 없다. 다음의 예처럼..
```javascript
// toggleNav가 addEventListener의 인수로 동작한다.  
nav.addEventListener('click', toggleNav, false);

// toggleNav(arg1, arg2)가 addEventListener의 인수로 동작하지 않고, 바로 실행된다.
nav.addEventListener('click', toggleNav(arg1, arg2), false);
```
위의 경우 보통 아래 방식처럼 수정한다.
```javascript
nav.addEventListener('click', function () {
  toggleNav(arg1, arg2);
}, false);
```
다만 이 방식은 한 function의 내부 function으로 바뀌었기 때문에 scope에 변경되어 버렸다. 이럴 때 우리는 .bind()를 쓴다!
```javascript
nav.addEventListener('click', toggleNav.bind(scope, arg1, arg2), false);
```
이처럼 작성하면 toggleNav는 호출되지 않고, 또한 scope이 변화되지 않은채로(필요하다면 변화시킬 수 있다.) 그 인수들과 함께 다른 function의 인수로 사용되어 졌다.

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
