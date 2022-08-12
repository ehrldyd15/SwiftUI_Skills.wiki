# NavigationView

## NavigationView의 정의

NavigationView는 UIKit의 UINavigationController의 역할을 한다.

navigation hierarchy에서 경로를 나타내는 여러 View를 표시하기 위한 View

![스크린샷 2022-08-12 오전 8 55 37](https://user-images.githubusercontent.com/46097621/184261296-81e71d7c-d4a6-4828-af18-bd6a43c5a92a.png)

보여주고 싶은 View를 NavigationView로 감싸주면 된다.

하지만 아무것도 안나온다.

NavigationBarTitle이나 NavigationItem를 추가하면 GNB영역이 나오게된다.

NavigationTitle을 추가하는 메소드는 `navigationBarTitle`

NavigationItem를 추가하는 메소드는 `navigationBarItem`

![스크린샷 2022-08-12 오전 9 12 46](https://user-images.githubusercontent.com/46097621/184262832-469b3bec-4e99-4b2c-94f1-da2bccdfff41.png)

이렇게 하면 될것 같지만 아무 반응이 없다.

navigationBarTitle은 View가 NavigationView 내부에 있고, 

NavigationView 내에서 표시되는 경우에면 적용이 되기 때문이다.

![스크린샷 2022-08-12 오전 9 16 58](https://user-images.githubusercontent.com/46097621/184263084-bd7c4156-82c6-4def-9751-86e7f55e04f8.png)

이렇게 NavigationView 내부에 작업해주면 된다.

NavigationTitle의 DisplayMode도 설정할 수 있는데

![스크린샷 2022-08-12 오전 9 18 59](https://user-images.githubusercontent.com/46097621/184263234-f7176ccb-2a45-4469-a5a8-664020156348.png)

`.inline`을 설정하면 Title이 중간에 위치하는 것을 볼 수 있다.

<img width="1034" alt="스크린샷 2022-08-12 오전 9 21 25" src="https://user-images.githubusercontent.com/46097621/184263386-dbb83c52-e1be-494e-9d30-1752f84c7028.png">

.inline 외에도 .automatic, .large 등의 옵션이 있다.

NavigationItem도 추가해보자

![스크린샷 2022-08-12 오전 9 38 42](https://user-images.githubusercontent.com/46097621/184264674-d07ffa16-e902-45f4-a99b-23ee470201ad.png)

leading, trailing 둘 중 한개만 넣을 수도 있다.

또한 View 프로토콜을 채택하는 어떤 View든 들어갈 수 있다.

### 참고 자료 

https://zeddios.tistory.com/986