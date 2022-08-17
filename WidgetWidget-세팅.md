# Widget 세팅

## 위젯 세팅

![스크린샷 2022-08-16 오전 10 31 06](https://user-images.githubusercontent.com/46097621/184779685-3be4e6cd-c594-4d3d-8f92-8247c9263e81.png)

![스크린샷 2022-08-16 오전 10 31 12](https://user-images.githubusercontent.com/46097621/184779697-c2d2f5d4-2452-4015-b44d-edd71a7b621f.png)

Widget Extension Target을 추가한다.

![스크린샷 2022-08-16 오전 10 32 02](https://user-images.githubusercontent.com/46097621/184779755-70d976ef-c463-4491-877d-73632390819e.png)

이름을 지어주고

![스크린샷 2022-08-16 오전 10 34 29](https://user-images.githubusercontent.com/46097621/184780080-d11b04a5-2bb0-4473-a0f0-0692b3b3760a.png)

빌드를 하면 위젯 앱이 있는 것을 확인할 수 있다.

![스크린샷 2022-08-16 오전 10 35 16](https://user-images.githubusercontent.com/46097621/184780100-8b989a97-ded3-4b03-bdd4-d0a6b6935450.png)

또한 위젯 edit에서 추가버튼을 누른 후 검색을 해보면 우리 앱이 존재하는 것도 볼 수 있다.

여기에서 앱을 터치해보면

아래 처럼 3종류의 사이즈를 선택할 수 있는 화면을 볼 수 있다.

![스크린샷 2022-08-16 오전 10 37 42](https://user-images.githubusercontent.com/46097621/184780322-30258146-8a9a-4f31-8939-6b3100ef8735.png)

![스크린샷 2022-08-16 오전 10 38 46](https://user-images.githubusercontent.com/46097621/184780439-90ebbef7-df5f-4aa0-85be-73266ff60c29.png)

medium을 선택하면 위 처럼 선택한 사이즈의 위젯이 생성된다.

여기까지 위젯 생성이 완료되었고 코드를 작성해보자

## Widget 코드 작성

![스크린샷 2022-08-16 오전 10 41 51](https://user-images.githubusercontent.com/46097621/184780735-e90d7752-f6f6-4722-9d0a-d77a28efce3c.png)

위에서 MyWidget라는 이름으로 위젯을 생성했다. 

MyWidget.swift파일에는 여러 코드들이 작성되어 있다.

Widget에는 3가지 주요 구성요소가 있다.

- `Configuration`: 위젯을 식별하며, 위젯의 Content를 표시하면 SwiftUI View를 정의.

- `Timeline provider`: 시간이 지남에 따라 위젯 View를 업데이트하는 프로세스를 주도. 

- `SwiftUI View`: WidgetKit에서 위젯을 표시하는데 사용하는 View.

여기까지 간단한 기능과 정의들을 살펴보았다. 

이제 이것들을 수정해 가면서 자세하게 알아보자

### 참고 자료

https://zeddios.tistory.com/1077