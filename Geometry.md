# Geometry

View를 구성할 때 하위뷰들의 위찬 모양을 직접 조작해야하는 경우 containerView와 비슷한 개념인

GeometryReader를 사용한다.

기본적으로 상위뷰는 하위뷰의 위치와 크기를 제안해주기 때문에 별다른 설정이 없다면 하위뷰는 상위뷰의 제안에 따른다.

하지만 상위뷰의 제안이 마음에 안들면 하위뷰는 직접 위치와 크기를 설정할 수 있다. 이떄 사용되는것이 GeometryReader이다.

## GeometryReader란?

A container view that defines its content as a function of its own size and coordinate space.

그 자체로 View이며 콘테이너 안에서 View 자신의 크기와 위치를 함수로 정의한다.

### 예제1.

![스크린샷 2022-05-24 오후 1 43 12](https://user-images.githubusercontent.com/46097621/169950709-8528026d-77ee-4423-9303-37e987dda638.png)

VStack에 frame같은 특수한 modifier가 없으므로 VStack은 텍스트를 제일 위쪽으로 이동시키고 

그 밑으로 남는 모든 공간에 anotherView로 채워준다.

### 예제2.

![스크린샷 2022-05-24 오후 2 11 04](https://user-images.githubusercontent.com/46097621/169953766-7d9f53bc-9f7e-44d1-9883-3f479205983e.png)

VStack은 anotherView에게 예제1과 같은 공간을 제공 했지만 이번에는 anotherView가 스스로 위치와 크기를 선택했다.

Geometry를 사용하여 VStack이 제안한 크기와 위치에 접근할 수 있어서 

VStack이 제안한 높이 및 넓이를 geometry.size.width와 geometry.size.height로 접근했다.

이에 접근해 width와 height를 반으로 깎고, 위치는 VStack에서 제안한 너비의 절반 위치로 옮겼다.

### 중요한점은,

GeometryReader가 ‘상위 View가 ContainerView(GeometryReader)에게 제안한’ 위치, 크기에 대한 정보에 접근할 수 있도록 돕는 도구라는 것이다.

GeometryReader 안에 뷰를 여러개 넣어보면 알겠지만,

GeometryReader 내부 View 하나하나에 제안한 위치, 크기 정보가 아닌 GeometryReader라는 큰 View 자체에 제안된 위치에 접근할 수 있는 것이다.

## GeometryProxy





### 자료출처

