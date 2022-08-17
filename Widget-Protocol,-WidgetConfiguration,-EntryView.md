# Widget Protocol, WidgetConfiguration, EntryView

![스크린샷 2022-08-16 오전 11 19 53](https://user-images.githubusercontent.com/46097621/184784550-3ce42da2-0d2e-4484-88b4-68d0fc4fcbd7.png)

위와 같은 코드가 있을텐데

![스크린샷 2022-08-16 오전 11 21 29](https://user-images.githubusercontent.com/46097621/184784730-f2c03bef-ca10-4cc4-b88c-d43090fa5601.png)

조금 아래쪽에 이 코드를 먼저 살펴보자

## Widget Protocol

![스크린샷 2022-08-16 오전 11 25 13](https://user-images.githubusercontent.com/46097621/184785131-ff5c9610-346f-48aa-970c-5ce7d5f8722d.png)

타입이 [Widget 프로토콜](https://developer.apple.com/documentation/swiftui/widget)을 채택하고 있다.

Widget 프로토콜은 Widget의 콘텐츠를 나타내는 `configuration` 타입이다.

프로토콜이니까 required 프로퍼티가 있을 수 있는데 View와 마찬가지로 body 프로퍼티가 required 된다.

이 body는 Widget의 content를 나타낸다.

(body는 WidgetConfiguration 타입)

## WidgetConfiguration

WidgetConfiguration 또한 프로토콜이며 Widget의 content를 나타내는 타입이다.

![스크린샷 2022-08-16 오후 12 58 38](https://user-images.githubusercontent.com/46097621/184795092-563f67f4-44eb-4cf4-99c0-da4dfa830b78.png)

우선 Widget에서 사용할 수 있는 Configuration은 2가지가 있다.

- [StaticConfiguration](https://developer.apple.com/documentation/widgetkit/staticconfiguration)

- [IntentConfiguration](https://developer.apple.com/documentation/widgetkit/intentconfiguration)

`StaticConfiguration`은 사용자가 구성할 수 있는 프로퍼티가 없는 위젯이다.

예를들어 일반적인 시장 정보를 표시하는 주식시장 위젯 또는 트렌딩 헤드라인을 표시하는 뉴스 위젯이 있다.

![스크린샷 2022-08-16 오후 1 01 38](https://user-images.githubusercontent.com/46097621/184795299-e72208a9-d563-43df-8160-02c50c654981.png)

위와 같은 활동 위젯이 바로 그것이다.

활동 위젯과 같은 것들은 사용자가 어떤 방식으로든 위젯을 구성할 필요가 없다.

단순히 내 활동을 보여주기만 할 뿐이다.

`StaticConfiguration`은 사용자가 구성할 수 있는 프로퍼티 위젯이다.

예를들어 도시에 대한 우편번호가 필요한 날씨 위젯 또는 추적번호가 필요한 패키지 추적 위젯이 있다.

![스크린샷 2022-08-16 오후 1 04 56](https://user-images.githubusercontent.com/46097621/184795597-464a3ddd-0f6e-4480-8380-c9679bdc182b.png)

위의 위젯은 미리알림 위젯이다.

미리알림 위젯 -> 꾹 누르기 -> Edit Widget을 누르면 나타낼 List를 고를 수 있다. 

이처럼 사용자 정의가 가능한 것들이다.

![스크린샷 2022-08-16 오후 1 06 18](https://user-images.githubusercontent.com/46097621/184795744-e832eecf-dbb7-4755-8974-b6be2566778f.png)

처음 Widger extension을 추가할 때, Include Configuration Intent 체크박스가 있는데 

체크하면 IntentConfiguration을 사용하고, 체크하지 않으면 StaticConfiguration을 사용하게 된다.

우선 Static으로 만들어 보자

![스크린샷 2022-08-16 오후 1 16 50](https://user-images.githubusercontent.com/46097621/184796742-cda0ddb9-79ce-4a5e-84b2-ac74f092aff3.png)

StaticConfiguration의 생성자를 보면 `Kind` `provider` `content`와 같이 3가지를 넘겨주고 있다.

- kind: 모든 Widget에는 고유한 문자열이 존재하는데 이 문자열을 가지고 위젯을 식별할 수 있다.

![스크린샷 2022-08-16 오후 1 18 56](https://user-images.githubusercontent.com/46097621/184796965-036526a3-62c4-4f0a-ab9c-2b0141efb4ad.png)

만들면 기본적으로 target의 이름으로 생성이 되는것 같다.

Apple 예제에서는 

![스크린샷 2022-08-16 오후 1 20 00](https://user-images.githubusercontent.com/46097621/184797068-ab630519-bf1e-4c5c-b9b7-f1afa41a3dc9.png)

앱의 Bundle Identifier를 사용하는데 이것이 더 유니크해 보여서 좋을듯하다..

- provider: 위젯을 새로고침할 타임라인을 결정하는 객체이다.

위젯 업데이트를 위한 미래 날짜를 주면 시스템이 새로고침 프로세스를 최적화 할 수 있다.

![스크린샷 2022-08-16 오후 1 33 31](https://user-images.githubusercontent.com/46097621/184798489-05b89b7c-4b72-4a9f-a553-0ff2b99fc0b0.png)

가장 위에있는 Provider 타입을 인스턴스화 해서 그냥 넣어준 것 같다.

- content: 이 클로저에는 WidgetKit이 Widget을 렌더링하는데 필요한 SwiftUI View가 포함된다.

WidgetKitdms 은 이 클로저를 호출할 때, 

Widget Provider의 `getSnapshot(in:completion:)` 또는 `getTimeline(in:completion:)` 메소드로 타임라인 항목들을 전달한다고 한다.

SwiftUI View를 넣어줘야하니

![스크린샷 2022-08-16 오후 1 37 34](https://user-images.githubusercontent.com/46097621/184798912-5ad7a138-7909-4a93-9b7f-5fe3c4eb3d46.png)

위와 같이 넣어준 것을 볼 수 있다.

## Widget Modifier

![스크린샷 2022-08-16 오후 1 45 22](https://user-images.githubusercontent.com/46097621/184804305-8473d582-7e7c-47ed-9ad2-3e415c5a36d1.png)

간단하게 3가지만 알아보자

- `configurationDisplayName`: 사용자가 위젯을 추가/편집 할 때 위젯에 표시되는 이름을 설정하는 메소드

- `description`: 사용자가 위젯을 추가/편집할 때 위젯에 표시되는 설명을 설정하는 메소드 

![스크린샷 2022-08-16 오후 2 40 37](https://user-images.githubusercontent.com/46097621/184805988-cf52d4ae-7bd4-4692-b89e-1b887213f997.png)

추가할 떄 저렇게 나오는 친구들이 configurationDisplayName과 description이다.

## supportedFamilies

Widget은 3가지의 size가 존재한다.

![스크린샷 2022-08-16 오후 2 43 26](https://user-images.githubusercontent.com/46097621/184806364-e6bbd757-832c-4ae5-a09c-a90505f499e9.png)

supportedFamilies는 위젯이 지원하는 크기를 설정할 수 있다.

.small만 입력했을 떄(왼쪽)와 따로 설정 해주지 않았을때(오른쪽)를 비교해보자

![스크린샷 2022-08-16 오후 2 45 30](https://user-images.githubusercontent.com/46097621/184806678-a234a044-bd01-476c-b142-5e044d2be970.png)

왼쪽은 딱 하나만 나오고

오른쪽은 따로 설정해 주지 않았는데 기본적으로 3가지 사이즈를 지원하고 있다.

## EntryView

![스크린샷 2022-08-16 오후 2 48 25](https://user-images.githubusercontent.com/46097621/184807043-5515bab6-4084-4eb0-b646-e46cc6f80387.png)

EntryView가 Widget의 content를 보여주는 SwiftUI View다.

![스크린샷 2022-08-16 오후 2 51 33](https://user-images.githubusercontent.com/46097621/184807381-e2f5560f-9d3c-4043-bbe0-f22a743ec57c.png)

위처럼 Widget family에 따라 분기처리를 할 수 있다.

![스크린샷 2022-08-16 오후 2 52 24](https://user-images.githubusercontent.com/46097621/184807490-cc95fc48-deaf-4881-a96c-6b1ff5fd75a9.png)

위 처럼 분기처리된 화면을 볼 수 있다.

### 참고 자료 

https://zeddios.tistory.com/1088?category=796110