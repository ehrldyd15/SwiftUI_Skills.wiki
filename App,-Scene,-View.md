# App, Scene, View

## App

1. 프로토콜

2. 앱의 구조와 동작을 나타내는 타입 or 앱의 content를 나타내는 scene representing타입

![스크린샷 2022-08-11 오전 9 51 35](https://user-images.githubusercontent.com/46097621/184047142-9938a23c-2f69-4095-ba21-a0bb3008510b.png)

SwiftUI앱을 만들면 기본적으로 (내 타겟 이름) + App이라는 타입이 App 프로토콜을 준수하도록 되어있다.

3. body라는 프로퍼티가 요구되며 body는 Scene 프로토콜을 준수하는 인스턴스를 리턴해야 한다.

4. 앱의 진입점을 제공하기 위해 타입 앞에 `@main` attribute를 추가해야 합니다.

## Scene

1. 프로토콜

2. Scene은 시스템에서 관리 & life cycle이 있는 앱 UI의 일부

3. WindowGroup: SwiftUI가 기본적으로 제공하는 primitive scene type중 하나이며

   iPadOS나 macOS에서 아래처럼 여러 Window를 띄울 수 있는데

<img width="1004" alt="스크린샷 2022-08-11 오전 10 04 28" src="https://user-images.githubusercontent.com/46097621/184048074-1836d9f3-ca82-4312-8a36-eecdefd34567.png">

<img width="1022" alt="스크린샷 2022-08-11 오전 10 04 34" src="https://user-images.githubusercontent.com/46097621/184048093-ab537bac-f147-4ee6-8c65-f941bba7d502.png">

WindowGroup이 자동으로 이 기능을 제공한다.

WindowGroup은 iPadOS / macOS와 같이 여러 window를 지원하는 플랫폼에서 여러 자식을 인스턴스화 할 수 있다.

각 Scene은 UI는 공유하지만, 모두 자신만의 `독립적인 State`를 가지게 된다.

<img width="1038" alt="스크린샷 2022-08-11 오전 10 06 00" src="https://user-images.githubusercontent.com/46097621/184048182-d13bd914-4a02-4576-bfcd-dc44107d5796.png">

즉, 한 Window에서 상태를 변경해도 다른 Window에 영향을 주지 않는 것이다.

`생명주기`는 실행중인 플랫폼에서 담당한다.

## View

1. 프로토콜

2. Scene의 content를 형성하고, 플랫폼에서 독립적으로 표시 가능하다.

3. body라는 프로퍼티가 요구되며 body는 View 프로토콜을 준수하는 인스턴스를 리넡해야 한다.

4. View + View = View

## 정리하자면

<img width="1001" alt="스크린샷 2022-08-11 오전 10 22 33" src="https://user-images.githubusercontent.com/46097621/184049353-4584ecb3-8384-4314-83c6-5fde7173c758.png">

View가 Scene을 구성하고, 그렇게 만들어진 Scene(1개 또는 그 이상)이 모여서 App이 완성된다. 

### 참고 자료

https://zeddios.tistory.com/1182