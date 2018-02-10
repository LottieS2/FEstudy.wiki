_이 문서는 공식 자료가 아니고 개인 공부를 정리한 것이기 때문에 틀린 내용이 있을 수 있습니다._
<br>
글의 내용은 [MDN web docs ](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API), [레진 기술 블로그](http://tech.lezhin.com/2017/07/13/intersectionobserver-overview) 를 참고했습니다.

## Intersection Observer
Intersection Observer API는 한 element (target이라고 부름) 가 device viewport나 특정 element를(root element 혹은 root라고 부름) 교차(intersect)할 때  callback을 달 수 있게 해준다.
<br>

### 기본 사용법 및 Options

예제는 [여기서](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
가져왔다.
```Javascript
var options = {
  root: document.querySelector('#scrollArea'),
  rootMargin: '0px',
  threshold: 1.0
}

var observer = new IntersectionObserver(callback, options);
```
> threshold: 1.0 의 의미는 target이 root에 대해서 100% 보일 때 callback 이 invoke 된다는 의미!

* root
  * viewport로 사용되는 element. target을 포함하는 element여야 하고, default는 browser viewport이고 넘겨준 값이 null 일 때도 browser viewport로 설정 된다.
* rootMargin
  * root의 margin값. CSS의 margin 처럼  "10px 20px 30px 40px", "10px", "10px 20px" 모두 가능하고, 음수값도 가능하다. default는 0이고, root 를 지정했으면 퍼센트값을 사용할 수도 있다고 한다. 이 옵션을 이용하면 target이 나오기 전에 이미지를 불러오는 등의 동작을 미리 수행할 수 있다.
* threshold
  * target의 몇 퍼센트가 보일 때 callback을 부를거냐 결정하는 옵션. 엘리먼트의 전체 영역 중에 현재 보이는 영역의 비율이라고 한다. 0~1 사이의 숫자 혹은 숫자 배열을 지정할 수 있다. eg. 0.5 혹은 [0, 0.25, 0.5, 0.75, 1]

위처럼 observer를 만든 다음 element에 붙이면 된다.

```Javascript
var target = document.querySelector('#listItem');
observer.observe(target);
```

### Example1
간단한 예제를 작성해봤는데, IntersectionObserver callback이 호출되고, 현재 viewport에 target이 보이면 Indicator의 배경색이 변하는 예제다.
<br>
<br>
**[CodePen](https://codepen.io/lottie_zzing/pen/qxZjay/) 에서 확인하기**
<br>
전체 소스는 이 곳에 [FEstudy/javascript/IntersectionObserver/example1](https://github.com/LottieS2/FEstudy/blob/master/javascript/IntersectionObserver/example1/index.html)

```Javascript
var observer = [];

function callback(entries, observer) {
  var targetId = entries[0].target.id;
  var signalElement = document.querySelector('#signalFor' + targetId[0].toUpperCase() + targetId.substring(1));

  if (entries[0].isIntersecting) {
    signalElement.classList.add('active');
    if (targetId === "target4") {
      if (entries[0].intersectionRatio < 0.5 && signalElement.classList.contains('active'))
        signalElement.classList.remove('active');
    }
  } else if (signalElement.classList.contains('active')) {
    signalElement.classList.remove('active');
  }
}

observer[0] = new IntersectionObserver(callback, {
  root: document.querySelector('#root'),
  rootMargin: '0px',
});
observer[1] = new IntersectionObserver(callback, {
  root: document.querySelector('#root'),
  rootMargin: '50px',
});
observer[2] = new IntersectionObserver(callback, {
  root: document.querySelector('#root'),
  rootMargin: '-50px',
});
observer[3] = new IntersectionObserver(callback, {
  root: document.querySelector('#root'),
  threshold: '0.5',
});

var targets = document.querySelectorAll(".target");
targets.forEach(function(e, i) {
  observer[i].observe(e);
});
```
>일부로 option을 다르게 적용해봤다.
><br>
>threshold가 0 인 것은 isIntersecting 속성으로 판별이 잘 되는데 threshold가 0이 아니면 isIntersecting가 내 예상대로(?) 적용되지 않아서 intersectionRatio 로 판별했다.

### Example2 - 무한 스크롤
한 때 무한 스크롤 기능을 구현할 일이 있어 [이 글](http://programmingsummaries.tistory.com/213)을 보면서 구현 했던 기억이 있다.
<br>
다만, 계산법을 이해하는 데 좀 시간이 많이 걸렸다.
<br>
<br>
IntersectionObserver를 사용하면 보이고/안 보일 때를 딱 알려주기 때문에 무한 스크롤 코드를 이를 이용해서 짜볼 수 있는데 [레진 기술 블로그](http://tech.lezhin.com/2017/07/13/intersectionobserver-overview) 에 소개 되어있다.
<br>
<br>
하지만 이 코드는.. 계속 추가하는 것만 구현되어 있어 안 보이는 부분을 삭제할 수가 없다. 이게 계속 스크롤이 되면 무한히 늘어 나는데 안 보이는 부분을 삭제하지 않으면 결국 돔이 늘어나서 느려질 수 밖에 없고.. 이건 무한 스크롤의 제대로 된 기능이라고 할 수 없다.
<br>
<br>
그래서 제거 하는 기능도 추가 구현해보려고 하는데 생각보다 계산이 복잡해진다... 그래서 바로 올리려다가 실패했다 ㅠㅠ 이건 아직 구현 중이라.. 다 구현되면 업데이트 해야지.
<br>
~~Repository에 push 되어 있는데.. 혹시나 누군가 받지 않길 바란다 ㅜㅜ 아니면 받아서 저에게 좀 알려주세요..!~~

### Polyfill

아쉽게도 아직 지원하는 브라우저가 많이 없다..!
<br>
<img src="https://github.com/LottieS2/FEstudy/blob/master/javascript/IntersectionObserver/browser_support.PNG">
<br>
[Polyfill](https://github.com/w3c/IntersectionObserver/tree/master/polyfill) 은 있으니 이걸 사용 하면 된다.
~~(본인은 아직 사용해본적 없음)~~
