_이 문서는 공식 자료가 아니고 개인 공부를 정리한 것이기 때문에 틀린 내용이 있을 수 있습니다._


## DOM 조작의 문제점
기존 DOM 조작이 왜 문제가 되는지 알려면 브라우저가 돔을 어떻게 렌더링 하는지부터 알아야 하는데..
지금 껏 열 번은 읽기 시도 했는데 매번 볼때마다 초면인 [브라우저는 어떻게 동작하는가?](http://d2.naver.com/helloworld/59361) 를 다시 읽고 와보자! 다만 좀 옛날 문서라 HTML4, CSS2에 맞춰진 설명 같지만 대략적 이해는 갈 것이다.
[(여기에 잘 요약된 글도 찾았다.)](https://github.com/nhnent/fe.javascript/wiki/Reflow%EC%99%80-Repaint)

간단히 내가 이해한 바로 얘기하자면 돔이 트리 구조이고, 자식과, 형제 노드 간에 영향을 주다보니 개발자 입장에선 작은 것 하나만 고쳤는데 (사이즈 변경, 위치 변경, 추가, 삭제 등) 그 노드와 자식, 형제가 다시 그려지는 reflow 및 repaint가 일어나므로,, 성능에 큰 영향을 미칠 수 있다! 
그리고 SPA기반의 모던웹 생태계에서 DOM 객체는 매우 많고, Data나 Event에 따른 DOM 조작 또한 매우 많으므로,, 하나씩 변경되어야 할 돔 노드를 찾는 것 또한 성능에 영향을 미칠 수 있다.

## 그래서 Virtual DOM 이란?
위의 DOM 조작에 대한 문제 때문에 React에서는 Virtual DOM 이란 것을 도입했는데, 일단 실체는 HTML DOM을 복사한 것이다!
<br>
사실 알고보면 대단한 것은 아니다. 만약 뷰에서 변화가 있다면 이걸 바로 바로 실제 DOM에 적용시키는 게 아니라
**Virtual DOM에 먼저 적용 시키고 최종적인 결과물을 모아서 실제 DOM에 적용시켜 DOM조작과 연산을 최소화 한다는 개념.**
<br>
<br>
그리고 간단히 코드로 정말 추상적으로 짜본다면..


```Javascript
<div id="testDIV">
   ...
</div>
```
> width와 height을 따로 따로 변경 하는 바람에 쓸데 없는 reflow가 일어나버렸다!
```Javascript
var testDIV = document.getElementById("testDIV");
testDIV.style.width="400px";
testDIV.style.height="300px";
```

> Virtual DOM은 대략 이런 맥락의 일을 할 것이다. ~(이렇게 동작한다는 것이 아닙니다...)~
```Javascript
var testDIV = document.getElementById("testDIV");
var testDIVClone = testDIV.cloneNode(true);
testDIVClone.style.width="400px";
testDIVClone.style.height="300px";

testDIV.parentNode.replaceChild(testDIVClone, testDIV );
```

핵심은 clone이나 fragment를 사용해서 따로 미리 적용해두고, 다 적용이 되면 실제 local DOM에 적용 한다는 것!
<br>
<br>
애초에 코드를 잘 짜거나, 복잡하지 않은 페이지라면 dom을 또 하나 관리한다는게 오히려 비효율적이지도 모르지만..
<br>
React에서는 저런 번거로운 작업들을 대신 해준다는 장점이 있다! (참고로 React에서 제안한 개념은 아니라고 한다)
<br>
코드가 복잡해지고 프로젝트가 커질 수록 빛을 발할 것 같다 👍 





