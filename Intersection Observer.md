_이 문서는 공식 자료가 아니고 개인 공부를 정리한 것이기 때문에 틀린 내용이 있을 수 있습니다._
<br>
글의 내용은 [MDN web docs ](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API), [레진 기술 블로그](http://tech.lezhin.com/2017/07/13/intersectionobserver-overview) 를 참고했습니다.

## Intersection Observer
Intersection Observer API는 한 element (target이라고 부름) 가 device viewport나 특정 element를(root element 혹은 root라고 부름) 교차(intersect)할 때  callback을 달 수 있게 해준다.
<br>

### 기본 사용법 및 Options

예제는 [여기서](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
가져왔다.
```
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

```
var target = document.querySelector('#listItem');
observer.observe(target);
```

### Example1

간단한 예제를 작성해봤는데, IntersectionObserver callback이 호출되고, 현재 viewport에 target이 보이면 Indicator의 배경색이 변하는 예제다.
<br>
```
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
threshold가 0 인 것은 isIntersecting 속성으로 판별이 잘 되는데 threshold가 0이 아니면 isIntersecting가 내 예상대로(?) 적용되지 않아서 intersectionRatio 로 판별했다.


<p data-height="301" data-theme-id="0" data-slug-hash="qxZjay" data-default-tab="js,result" data-user="lottie_zzing" data-embed-version="2" data-pen-title="Intersection Observer - Example1" class="codepen">See the Pen <a href="https://codepen.io/lottie_zzing/pen/qxZjay/">Intersection Observer - Example1</a> by JinYeong Lee (<a href="https://codepen.io/lottie_zzing">@lottie_zzing</a>) on <a href="https://codepen.io">CodePen</a>.</p>
<script async src="https://production-assets.codepen.io/assets/embed/ei.js"></script>

소스는 이 곳에 [FEstudy/javascript/IntersectionObserver/example1](https://github.com/LottieS2/FEstudy/blob/master/javascript/IntersectionObserver/example1/index.html)
