_이 문서는 공식 자료가 아니고 개인 공부를 정리한 것이기 때문에 틀린 내용이 있을 수 있습니다._
<br>
_제일 헷갈렸던 정렬 알고리즘 우선으로 작성 할 생각입니다._
# 정렬 알고리즘 (Sorting Algorithm)

## 퀵 소트(Quick sort) 알고리즘
이름처럼 내가 아는 정렬 알고리즘 중엔 평균적으로 제일 빠르다. O(NlogN) 으로 알려져 있다고 한다.
### 기본 개념
퀵 소트의 기본 개념은 의외로 간단한데, **어떤 기준점(pivot) 왼쪽에는 기준점보다 작은 값, 오른쪽에는 기준점보다 큰 값** 을 놓는다.
그리고 기준점의 왼쪽, 오른쪽 배열을 다시 같은 과정을 반복 하면서 정렬한다. 즉 재귀를 통한 [분할정복](http://janghw.tistory.com/entry/%EC%95%8C%EA%B3%A0%EB%A6%AC%EC%A6%98-Divide-and-Conquer-%EB%B6%84%ED%95%A0%EC%A0%95%EB%B3%B5) 알고리즘이다.

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_1.jpg">

이제 이 기본적인 개념을 가지고 잘 동작하는 지 한 번 훑어보자~!

**주의!**
<br>
**아래 설명은 작은 값을 왼쪽으로 보내고, 큰 값을 오른쪽으로 보내고 분할해서 반복하면 잘 정렬이 되는지 확인하기 위함이고 실제 구현은 조금 다르게 구현할 것이다..!!**

> 퀵 소트를 구글에 검색하다보면 left, right 값을 가지고 두개를 swap 해서 구하는 법이 많이 나오는 데 이건 마지막 pivot이랑 바꿀 때 어떻게 바꿀지 개인적으로 많이 헷갈려서 다른 방법을 채택했다.

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_2.jpg">
<br>
<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_3.jpg">

위의 과정을 거쳐서 한 번 정렬이 완료 되었고 pivot을 기준으로 왼쪽에는 pivot인 7보다 작은 수, 오른쪽에는 7보다 큰 수가 모였다.
이제 다음으로 해야할 일은 7보다 왼쪽에 있는 숫자들의 배열을 다시 위의 과정으로 거치는 것이고, 오른쪽의 배열은 length가 1이므로 정렬이 완료 되었음을 알 수 있다.

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_4.jpg">

이제 왼쪽 배열 정렬을 다시 해보자!

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_5.jpg">
<br>
<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_6.jpg">

위의 결과로 아래 처럼 정돈된 배열을 얻었고 코드 상으론 왼쪽 배열도 다시 정렬을 돌릴 테지만 일단 우연히 정렬이 완료 되었음으로 오른쪽만 돌려 보자.

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_7.jpg">
<br>

다시 정렬을 하고,

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_8.jpg">

바로 결과를 얻었다. 이제 마지막으로 정렬 된 각 배열을 합치면 원래 배열의 정렬된 모습을 갖추고 있다.

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_9.jpg">

자! 이렇게 해서 **1.pivot을 선정하고**, **2.pivot을 기준으로 왼쪽, 오른쪽에 각각 작은 값, 큰 값을 둔 다음**, **3.분할하고 같은 과정을 반복** 하면 정렬 된 배열을 얻을 수 있다는 것을 알았다. 이제 이 개념을 가지고 코드로 한 번 짜보자!

### 실제 구현
이제 여기까지 이해하는 건 쉬웠는데, 나는 구현이 문제 였다.. 왼쪽으로 보내고 오른쪽으로 보내는 건 알겠는데 Swap 하는 과정이 복잡했다..!
그래서 여러 글을 읽어 보고 제일 이해가 잘 가는 방법을 선택해봤다.
<br>

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_10.jpg">

* pivot: 기준
* i: 비교할 값
* j: 교체할 값

나는 pivot, j를 첫 번째 index에 놓았고, i는 j+1 값에 놓았다.
i는 순회를 하면서 해당 값이 pivot보다 크면 이미 오른쪽에 있으니 다음 값을 볼 것이고, pivot보다 작으면 pivot의 왼쪽으로 값을 보낼 것이다. 이 때 왼쪽으로 편하게 보내기 위해 j라는 인덱스를 하나 더 설정 해 놓은 것이다.
<br>
<br>
결과적으로는 i는 배열 끝까지 순회를 하고, pivot 보다 작으면 j를 한칸 오른쪽(j++)으로 움직인 뒤 i 와 교환을 할 것이다. 이제 다시 그림으로 보자.

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_11.jpg">

여기까지 해서 i의 순회를 마쳤고 마지막 과정이 하나 남았다.
<br>
바로 pivot과 j를 교체 하는 것!

<img src="https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/quick_12.jpg">

짠, 운 좋게 한번에 다 정렬이 됐지만 여튼 결과적으로 3(pivot) 보다 작은 수는 왼쪽으로, 큰 수는 오른쪽으로 위치하게 되었다. 이제 왼쪽, 오른쪽 배열을 다시 위의 과정을 거치면 된다.
<br>
갑자기 pivot과 j를 교환해버린 이유가 뭘까?
<br>

여기서 j의 역할을 다시 살펴보자.

j는 처음에 pivot과 같은 값을 설정했으므로 pivot과 같은 값이라는 것을 보장한다.
<br>
그 후에 i와 pivot을 비교하게 되면서
<br>
i가 pivot보다 크면 j는 유지 (pivot과 같음)
<br>
i가 pivot보다 작으면 j는 오른쪽으로 한 칸 이동하고 i 값과 바꾸게 된다. 즉 j 의 값은 무조건 i보다 같거나 작을 것이고, [0(pivot) ~ j] 까지의 구간은 무조건 pivot보다 같거나 작다는 것을 알 수 있다.
<br>
**왜냐하면 pivot보다 작은 i 일 때 j 와 교환하게 되므로!!!**
<br>

즉, array = [...] 가 있을 때 array[j] <= array[pivot] && array[j] <= array[i] 를 만족한다는 뜻이다. 그러므로 array[pivot]과 array[j]를 마음 놓고 바꿔도 되고, 바꿨을 시 pivot 왼쪽으로는 작은 값, 오른쪽으로는 큰 값이 정렬 되는 것이다.

혹시 지금은 이해가 안 갈 지라도 차근히 생각하다보면.. 이해가 갈 것이다.

실제 구현 코드는 아래와 같다.
```Javascript
function quickSort(left, right, arr) {
    let pivot = left;
    let j = pivot;
    let i = left + 1;
    var tmp;

    if (left < right) {
      for (; i <= right; i++) {
        if (arr[i] < arr[pivot]) {
          j++;
          //swap i<->j
          tmp = arr[j];
          arr[j] = arr[i];
          arr[i] = tmp;
        }
      }
      //swap pivot<->j
      tmp = arr[pivot];
      arr[pivot] = arr[j];
      arr[j] = tmp;
      pivot = j;
      quickSort(left, pivot - 1, arr);
      quickSort(pivot + 1, right, arr);
    }
  }
```
* **[CodePen 에서 확인하기](https://codepen.io/lottie_zzing/pen/BYLyZL/)**
* 전체 코드는 [이 곳](https://github.com/LottieS2/FEstudy/blob/master/ETC/Algorithm/Sorting/QuickSort/index.html)에


## 병합 정렬(Merge sort) 알고리즘



### Reference
* [퀵소트(quick sort) 알고리즘](http://coderkoo.tistory.com/7)
