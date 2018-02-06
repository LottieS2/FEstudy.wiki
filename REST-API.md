_이 문서는 공식 자료가 아니고 개인 공부를 정리한 것이기 때문에 틀린 내용이 있을 수 있습니다._
> 요즘 채용 공고를 보다보면 REST API 설계에 능하신 분? 같은 걸 많이 보는데.. 정확히 딱 뭐다! 라고 말하기가 애매해서 여러 글을 읽어보고 종합해서 좀 정리해보고자 한다.

## REST API
REST는 Representational State Transfer 의 약자로 HTTP의 주요 저자 중의 한 사람인 Roy Fielding의 2000년 논문에 의해서 소개되었다. 그 당시에 사용 되는 아키텍쳐가 웹 설계의 우수성을 잘 반영하지 못하다고 생각해서라고 한다. 웹의 장점을 최대한 활용할 수 있는 **네트워크 기반의 아키텍쳐** 가 REST이다.
<br>
그러니까 REST 라는 것은 네트워크 아키텍처 원리의 모음! 이라고 한다.

## REST 구성
REST API는 다음의 구성으로 이루어져있다.
* 자원(RESOURCE) - URI
* 행위(Verb) - HTTP METHOD
* 표현(Representations)

예를 들어서 "이름이 Lottie인 사용자를 생성한다" 는 호출이 있을 때 
<br>
"사용자" 는 생성되는 **"자원"**, "생성한다" 라는 행위는 **"HTTP METHOD"** 그리고 "이름이 Lottie인 사용자" 는 **"표현"** 이 된다.
<br>
이를 REST 형태로 표현해보면 아래와 같고,

```
HTTP POST , http://mypage/users/
{  
   "users":{  
      "name":"Lottie"
   }
}

```
* "생성한다" -> HTTP POST  METHOD
* "사용자" -> http://mypage/users/ 라는 형태의 URI
* 생성하고자 하는 사용자의 표현(이름이 Lottie인 사용자) -> JSON 형태의 문서

임을 알 수 있다.

## REST의 특징

1. **Uniform (유니폼 인터페이스)**
  <br> Uniform Interface는 URI로 지정한 리소스에 대한 조작을 통일되고 한정적인 인터페이스로 수행하는 아키텍처 스타일을 말한다.
2. **Stateless (무상태성)**
  <br> 작업을 위한 상태정보를 따로 저장하고 관리하지 않는다. 세션 정보나 쿠키 정보를 별도로 저장하고 관리하지 않기 때문에 API 서버는 들어오는 요청만 처리하면 된다. 때문에 서비스의 자유도가 높아지고 구현이 단순해진다.
3. **Cacheable (캐시 가능)**
  <br> 클라이언트는 응답을 캐싱할 수 있다. REST의 가장 큰 특징 중 하나는 HTTP 라는 기존 웹 표준을 그대로 사용하기 때문에 웹에서 사용하는 기존 인프라를 활용할 수 있다. 따라서 HTTP가 가진 캐싱 기능을 적용할 수 있다. HTTP 프로토콜 표준에서 사용하는 Last-Modified태그나 E-Tag를 이용하면 캐싱 구현이 가능하다고 한다.
4. **Self-descriptiveness (자체 표현 구조)**
  <br> REST API 메세지만 보고도 이를 쉽게 이해할 수 있는 자체 표현 구조를 가지고 있다.
5. **Client - Server 구조**
  <br> REST 서버는 API제공, 클라이언트는 사용자 인증이나 컨텍스트(세션, 로그인 정보)등을 직접 관리하는 구조로 각각의 역할이 확실히 구분되기 때문에 클라이언트와 서버에서 개발해야 할 내용이 명확해지고 서로간 의존성이 줄어든다.
6. **계층형 구조**
  <br> REST 서버는 다중 계층으로 구성될 수 있으며 보안, 로드 밸런싱, 암호화 계층을 추가해 구조상의 유연성을 둘 수 있고 PROXY, 게이트웨이 같은 네트워크 기반의 중간매체를 사용할 수 있게 한다. 여기서 클라이언트는 대상 서버에 직접 연결되었는지, 중간 서버를 통해 연결되었는지 알 수 없다.

## REST API 디자인
> 앞서 REST의 개념과 특징에 대해 알아 보았고, 이제 REST API를 어떻게 만들어야 하는 지 가이드와 안티패턴을 알아보고자 한다. 예제는 거의 [REST API 제대로 알고 사용하기](http://meetup.toast.com/posts/92) 에서 가져왔다.

### REST API 디자인 가이드
REST API 설계 시 가장 중요한 항목은 다음의 2가지로 요약할 수 있다.
<br>
<br>
**첫 번째,** URI는 정보의 자원을 표현해야 한다.
<br>
**두 번째,** 자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE)로 표현한다.
#### URI는 정보의 자원을 표현해야 한다. (리소스명은 동사보다 명사를 사용)
```
  GET /members/delete/1
```
위와 같은 방식은 REST를 제대로 적용하지 않은 URI인데, 이유는 URI는 자원을 표현하는 데 중점을 두어야 하기 때문이다. delete와 같은 행위의 표현은 들어가면 안 된다.

#### 자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE 등)로 표현한다.
```
  DELETE /members/1
```
위에서 잘못된 URI는 이렇게 바꿀 수 있다.
<br>
정보를 가져올 때는 GET, 추가할 때는 POST를 사용할 수 있다. (아래 표 참고)
<br>
<br>
HTTP METHOD의 역할


| METHOD         | 역할           |
| ------------- |:-------------:|
| POST        |  POST를 통해 해당 URI를 요청하면 리소스를 생성한다. |
|  GET        |  GET을 통해 해당 리소스를 조회한다.   |
| PUT         |  PUT을 통해 해당 리소스를 수정한다.  |
| DELETE      |  DELETE를 통해 리소스를 삭제한다.   |

#### URI 설계 시 주의 점
**1) 슬래시 구분자(/)는 계층 관계를 나타내는 데 사용**
```
  http://restapi.example.com/houses/apartments
  http://restapi.example.com/animals/mammals/whales
```
**2) URI 마지막 문자로 슬래시(/)를 포함하지 않는다.**
<br>
URI에 포함되는 모든 글자는 리소스의 유일한 식별자로 사용되어야 하며, URI가 다르다는 것은 리소스가 다르다는 것이다. 그리고 리소스가 다르면 URI도 달라져야 한다. REST API는 분명한 URI를 만들어 통신을 해야 하기 때문에 혼동을 주지 않도록 URI 경로의 마지막에는 슬래시(/)를 사용하지 않는다.
```
  http://restapi.example.com/houses/apartments/ (X)
  http://restapi.example.com/houses/apartments  (O)
```
**3) 하이픈(-)은 URI 가독성을 높이는 데 사용**
<br>
URI가 길어질 경우 가독성을 위하여 하이픈을 사용할 수 있다.
<br>
**4) 언더바(_)는 URI에 사용하지 않는다.**
<br>
글꼴에 따라서 밑줄은 보기 어려울 수 있으므로 사용하지 않는다.
<br>
**5) URI는 소문자가 적합**
<br>
**6) 파일 확장자는 URI에 포함시키지 않는다.**
```
  http://restapi.example.com/members/soccer/345/photo.jpg (X)
  GET / members/soccer/345/photo HTTP/1.1 Host: restapi.example.com Accept: image/jpg (O)
```
확장자를 포함하지 않고 Accept header를 사용하자!
#### 리소스 간의 관계를 표현하는 방법
REST 리소스 간에는 연관 관계가 있을 수 있고, 이런 경우 다음과 같이 표현한다.
```
  /리소스명/리소스 ID /관계가 있는 다른 리소스명

  GET : /users/{userid}/devices (일반적으로 'has'의 관계)

```
만약 관계명이 복잡하다면 서브 리소스에 명시적으로 표현하는 방법이 있다.
예를 들어 사용자가 '좋아하는' 디바이스 목록을 표현해야할 경우
```
  GET : /users/{userid}/likes/devices (관계명이 애매하거나 구체적 표현이 필요할 때)
```
#### 자원을 표현하는 Collection과 Document
Document는 단순히 문서로 이해해도 되고, 한 객체로 받아들여도 된다. Collection은 문서들의 집합, 객체들의 집합이라고 생각하면 된다. Collection과 Document는 모두 리소스라고 표현할 수 있으며 URI에 표현된다.
```
    http:// restapi.example.com/sports/soccer
```
위 URI를 보면 sports라는 컬렉션과 soccer라는 도큐먼트로 표현되고 있다고 생각하면 된다.
```
  http:// restapi.example.com/sports/soccer/players/13
```
위에서는 sports, players 컬렉션과 soccer, 13(13번인 선수)를 의미하는 도큐먼트로 URI가 이루어지게 된다. 여기서 중요한 점은 **컬렉션은 복수 형태** 를 사용하고 있다는 점이다. 좀 더 직관적인 REST API를 위해서 컬렉션과 도큐먼트를 사용할 때 단/복수도 지켜주면 좋다!



### REST API 안티 패턴
REST API 디자인 시 하지 말아야 할 안티 패턴에 대해 알아보자! 사실 안티패턴은 위에 써 놓은 것을 지키지 않은 것에 불과하다.

#### 1) GET/POST를 이용한 터널링
앞 서 말한 부분이랑 겹치는 부분이 있지만..
```
  http://myweb/users?method=update&id=Lottie
```
이 경우가 대표적인 GET 터널링이라고 한다. 실제 동작은 리소스를 업데이트 하는 내용인데 HTTP PUT을 사용하지 않고 GET에 쿼리 파라미터로 method=update라고 넘겨서 이 메서드가 수정 메서드임을 명시했다.
<br>
또 많이 사용하는 안 좋은 예는 POST를 이용한 터널링이다. 추가하는 행위가 아닌데도 JSON 바디에 오퍼레이션 명을 넘기는 형태인데, 예를 들어 특정 사용자 정보를 가지고 오는 API를 아래와 같이 POST를 이용해서 만든 경우이다.
```
HTTP POST, http://myweb/users/
{  
   "getuser":{  
      "id":"Lottie",   
    }
}
```

위처럼 사용하지말고 GET, POST, PUT, DELETE를 잘 지키자..!

#### 2) Self-descriptiveness 속성을 사용하지 않음
앞서 말했듯이 REST의 특성 중 하나는 자체 표현 구조(Self-descriptiveness)이다. 이를 잘 지키려고 고민을 많이 해야하고, 특히 위처럼 GET, POST 터널링으로 이를 망치면 안된다!!

#### 3) HTTP Response code를 사용하지 않음
많이 하는 실수 중 하나가 HTTP Response code 를 충실하게 따르지 않고, 성공은 200 실패는 500 처럼 한 두개만 사용한다는 점이다. 잘 숙지하고 정확히 내보내자!

> 이 외에도 가이드는 더 많은 것 같은데 일단 여기까지 데려와봤다. 나중에 필요한 부분은 더 추가해야지.

## HTTP Response code
이거는 외우면 참 좋겠지만 너무 길어서 일단 링크로 가져와봤다. 실무를 많이 접하다보면 자주 발생하는 건 외우겠지... [링크는 이 곳에](https://ko.wikipedia.org/wiki/HTTP_%EC%83%81%ED%83%9C_%EC%BD%94%EB%93%9C)

## Reference
* [REST API 제대로 알고 사용하기](http://meetup.toast.com/posts/92)
* [REST API의 이해와 설계](http://bcho.tistory.com/953)
* [위키백과 REST](https://ko.wikipedia.org/wiki/REST)
* [What is REST?](http://www.restapitutorial.com/lessons/whatisrest.html)
