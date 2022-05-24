# Geometry

View를 구성할 때 하위뷰들의 위찬 모양을 직접 조작해야하는 경우 containerView와 비슷한 개념인

GeometryReader를 사용한다.

기본적으로 상위뷰는 하위뷰의 위치와 크기를 제안해주기 때문에 별다른 설정이 없다면 하위뷰는 상위뷰의 제안에 따른다.

하지만 상위뷰의 제안이 마음에 안들면 하위뷰는 직접 위치와 크기를 설정할 수 있다. 이떄 사용되는것이 GeometryReader이다.

## GeometryReader

###  GeometryReader란?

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

GeometryReader는 Container View이기 때문에, 그 속에 집어넣을 Content를 클로저로 받는다. 

VStack, HStack같은 것들도 선언과 함께 클로저를 사용해주니까, 똑같다고 생각할 수 있다. 

하지만 여기서 받는 클로저의 타입은 () -> Content가 아니라, (GeometryProxy) -> Content다. 

따라서 클로저 시작 부분에 { geometry in ... } 처럼 GeometryProxy 타입의 argument를 표기해준다.

### GeometryProxy란?

A proxy for access to the size and coordinate space (for anchor resolution) of the container view.

GeometryProxy는 GeometryReader, 즉 Container View의 크기와 위치에 접근할 수 있도록 해준다. 

위에서 말했듯 내부 각각의 View가 아니라 그들을 감싸고 있는 GeometryReader 자체에게 할당된 크기, 위치를 뜻함을 알아야 한다.

이 GeometryProxy는 2개의 프로퍼티와 1개의 메서드를 가지고 있다.

    public var size: CGSize { get }
    public var safeAreaInsets: EdgeInsets { get }
    public func frame(in coordinateSpace: CoordinateSpace) -> CGRect

하나씩 살펴보자

**1. size**

Container View의 size. 위 코드 예제에서도 사용했는데, GeometryReader의 크기에 접근할 수 있다.

**2. safeAreaInsets**

Safe Area 정보에 접근할 수 있다. 

이를 이용하면 화면 내의 Safe Area의 크기에도 접근할 수 있다. 

조금 더 자세히 알아보자면, EdgeInsets는 사각형 각 변이 더 큰 사각형 공간의 각 변과 얼마나 떨어져있는지 거리를 나타내고 있는 구조체다. 

지금껏 이런저런 View들을 집어넣던 사각형 공간의 가장자리에 남는 공간을 정의한다고 생각할 수 있고, Safe Area와 연결지어 생각하면 편하다. 

geometry.safeAreaInsets.top 은 스크린 상단과의 거리라고 생각하면 되어서, 상단 Safe Area의 높이라고 생각할 수 있다.

하지만 safeAreaInsets에서 주의할 점이 있다. 

GeometryReader라는 View 자체가 가용할 수 있는 공간 안에서 얼마나 Safe Area의 방해를 받았냐를 알 수 있는 것이라,

아무데서나 Safe Area의 크기, 상단바의 높이에 접근할 수 있는 것은 아니다.

![스크린샷 2022-05-24 오후 2 54 27](https://user-images.githubusercontent.com/46097621/169958900-2a4a552b-96f8-4b6b-84c4-176e22bd880c.png)

두 Text는 모두 .top 방향에서 Safe Area의 방해를 얼마나 받았는지 출력한다. 

하지만 여기서는 GeometryReader 2개가 겹쳐있다. ContentView의 가장 상위에 하나, VStack안의 anotherView() 안에 하나. 

가장 상위에 있는 GeometryReader는 (Preview에선 보이진 않지만) Safe Area의 공간을 침범하지 못했다. 

그래서 safeAreaInsets.top 을 호출했을 때 47이라는 상단 Safe Area의 높이를 알 수 있다.

하지만 내부에 있는 View인 RightView에서 같은 값에 접근해봤자 0이 나온다. 

이는 anotherView 내부의 GeometryReader가 할당 받은 최대 영역을 모두 사용하고 있기 때문이다. 

상위 VStack에서 이 anotherView가 사용할 수 있는 최대 영역을 제안해줬고, 그 영역 내에는 Safe Area가 없으므로 같은 값에 접근해도 0이 나온다.

**3. frame**

상위 View로부터 제안받은 공간'을 사각형(CGRect)로 받을 수 있다. 

저기서 요구하는 CoordinateSpace는 .global, .local, .named로 나뉜다.

.named의 경우는 커스텀 좌표공간이라 패스하고 .global과 .local만 설명하자면, 

.global은 스크린 전체에 대한 정보를 얻을 수 있는 좌표 공간이고,

.local은 계층 상 가장 가까운 Container View가 제안 받은 위치에 대한 정보를 얻을 수 있는 좌표 공간이다. 

즉, 이 메서드를 사용하면 .local은 GeometryReader의 좌표 공간을 뜻한다. 

이에 대한 좀 더 자세한 예시는 [여기](https://www.hackingwithswift.com/books/ios-swiftui/understanding-frames-and-coordinates-inside-geometryreader)를 참고하면 좋을 것 같다.

## 결론

GeometryReader를 쓰면 Alignment나 기능이 제대로 실행안되거나 하는 문제가 있어서, 

반드시 GeometryReader의 기능이 필요할 때만 사용하는 것이 좋다.

또한, 사용할 때 GeometryReader의 사이즈는 .frame modifier 등을 이용해(GeometryReader의 메서드가 아닌, View의 modifier) 크기를 정확히 정해주고 사용하면

의도치 않은 결과를 방지할 수 있다. 그리고 가급적이면 가장 상위 View, 화면 전체를 뒤덮는 View에서 적용하는게 이상한 결과가 나올 가능성이 적어진다.


### 자료출처

https://medium.com/hcleedev/swift-geometryreader%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%BC%EA%B9%8C-564896c6d6e0