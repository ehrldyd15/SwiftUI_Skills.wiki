# Form, Group, GroupBox, Section 

## [Form](https://developer.apple.com/documentation/swiftui/form)

settings 또는 inspectors같이 데이터 입력에 사용되는 컨트롤을 그룹화하기 위한 컨테이너

![스크린샷 2022-08-16 오전 8 29 15](https://user-images.githubusercontent.com/46097621/184743036-f2237ad0-13a0-4426-a7f9-559d125d783d.png)

왼쪽이 Form을 쓴것이고, 오른쪽이 안썼을때

## [Group](https://developer.apple.com/documentation/swiftui/group)

view content를 위한 affordance(행위유발성..)

![스크린샷 2022-08-16 오전 8 37 10](https://user-images.githubusercontent.com/46097621/184747102-057446ab-76ba-41f6-ac0b-4653a4bce580.png)

VStack 안에 10개의 아이템이 있다.

여기에서 11번째 아이템을 추가해보면

![스크린샷 2022-08-16 오전 8 38 08](https://user-images.githubusercontent.com/46097621/184747601-a6f8c02e-6368-464e-8628-94874b6f1c01.png)

에러가 발생한다.

SwiftUI에서 VStack, HStack, LazyVStack, LazyHStack들은 구현상 최대 10개의 아이템만 가질 수 있다.

이럴떄 `Group`를 쓰면 된다.

![스크린샷 2022-08-16 오전 8 43 28](https://user-images.githubusercontent.com/46097621/184750483-935dddce-c459-48f2-8ab7-6716f329a2b6.png)

이렇게 하면 된다.

## [GroupBox](https://developer.apple.com/documentation/swiftui/group)

GroupBox는 content의 논리적인 그룹과 연관된 optional label이 있는 stylized view이다.

![스크린샷 2022-08-16 오전 8 45 33](https://user-images.githubusercontent.com/46097621/184754066-7523d8a3-02b8-4686-a892-39954ef2f7b5.png)

위 그림은 기본적인 사용법과 UI이며 GroupBox는 꽤나 활용성이 높다.

![스크린샷 2022-08-16 오전 8 50 11](https://user-images.githubusercontent.com/46097621/184754575-2bf2a69f-948e-4e0b-801b-9cb4a3912b08.png)

위와같은 UI도

![스크린샷 2022-08-16 오전 8 51 51](https://user-images.githubusercontent.com/46097621/184754847-4d30f39e-3cf2-47e4-b724-4d5b0b3c25ab.png)

위 처럼 구현할 수 있으며 content에 어떤 뷰를 넣느냐에 따라 다양한 UI를 구현할 수 있다.

## [Section](https://developer.apple.com/documentation/swiftui/section)

hierarchical view content(계층적 view content)를 만들기 위한 affordance

![스크린샷 2022-08-16 오전 9 14 16](https://user-images.githubusercontent.com/46097621/184757219-ed51cd8f-9e3d-4fa6-be24-bcd2174ac589.png)

기본적은 사용법이다. header와 footer는 옵셔널이라 안넣어도 된다.

Swction은 어느 View 안에서 쓰이느냐에 따라 약간 다른데

Form 안에서 쓰면 설정처럼 UI를 구현할 수 있다.

## 애플 문서

![스크린샷 2022-08-16 오전 9 18 22](https://user-images.githubusercontent.com/46097621/184757580-a9d1e5da-a152-4667-9ea1-db1f146f6052.png)

애플문서의 ContainerViews 섹션에 있는 것들만 살펴보았다. 

GroupBox는 유용할듯 싶다.

### 참고 자료

https://zeddios.tistory.com/1178?category=796110