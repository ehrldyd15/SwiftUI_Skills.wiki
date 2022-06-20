# Button의 Tappable 영역

<img width="784" alt="스크린샷 2022-06-20 오전 10 24 48" src="https://user-images.githubusercontent.com/46097621/174509611-d486b5de-fb23-449d-a450-670395f0eb50.png">

Button은 딱 빨간 상자 안의 텍스트 영역에서만 탭이 가능하다.

<img width="797" alt="스크린샷 2022-06-20 오전 10 27 53" src="https://user-images.githubusercontent.com/46097621/174509864-e16bc949-339a-4547-9d97-2f5870e47aeb.png">

이미지를 넣어도 딱 이미지 영역만 탭이 가능하다.

UIKit과는 달리 SwiftUI에서는 버튼을 만들기 위해서 Label이라고 불리는 다른 뷰를 꼭 넣어줘야 하는데

그래서 Label만 탭이 가능한가보다..

![스크린샷 2022-06-20 오전 10 29 46](https://user-images.githubusercontent.com/46097621/174510028-a53dba39-d286-49b3-9e90-3be215c062d2.png)

문서에서는 위와같이 정의되어 있다.

## 1. Button말고 Label에 frame을 주기

<img width="796" alt="스크린샷 2022-06-20 오전 10 31 03" src="https://user-images.githubusercontent.com/46097621/174510216-53172090-93ca-4927-b78e-ea9d358595cc.png">

프레임 영역 전체에 탭이 가능하게 하려면 Label내부의 뷰에 frame을 줘야한다.

## 2. 버튼 아닌 뷰를 만든 후, onTapGesture 사용

<img width="763" alt="스크린샷 2022-06-20 오전 10 34 23" src="https://user-images.githubusercontent.com/46097621/174510444-fd72aff6-9a48-4957-87fa-fcf14976b389.png">

또는 SwiftUI의 버튼이 Label 영역만 탭이 가능하도록 디자인 되었다고 한다면 

버튼이 아닌 뷰를 만들고 onTapHesture를 사용해도 된다.

## 3. 주의사항

Text나 Image에 onTapgesture를 쓴다면 전체영역이 다 탭이 가능하다. 

하지만 VStack이나 HStack과 같이 그룹핑을 한다면 

SwiftUI는 콘테이너 안에서 뭔가 안에 있는 뷰(예를들어 backgroundColor를 가지고있는..)에게만 탭이 가능한 영역을 제공한다.

<img width="855" alt="스크린샷 2022-06-20 오후 1 26 57" src="https://user-images.githubusercontent.com/46097621/174525301-44bdc959-3a30-4edf-b1be-90719ffe549b.png">

위 코드는 HStack의 background color을 clear로 설절하면

텍스트와 이미지에만 탭이 가능하고 stack의 영역은 탭이 불가능하다.

<img width="831" alt="스크린샷 2022-06-20 오후 1 31 30" src="https://user-images.githubusercontent.com/46097621/174525680-bd16a69a-44ad-4770-ad9a-1343693f3d2a.png">

하지만 color를 yellow로 바꾸면 전체영역에서 탭이 가능해진다.

<img width="845" alt="스크린샷 2022-06-20 오후 1 33 37" src="https://user-images.githubusercontent.com/46097621/174525916-155bb196-54bb-41c6-b298-c2e9e732614f.png">

위 코드에서처럼 contentShape()를 쓰게되면 안에 뭐가 있든 없든 stack 전체에서 탭이 가능하게 해준다.

그 이유는 stack을 콘테이너가 아니라 Rectangle이라는 shape로 인식하게 해서 모든 영역에서 탭이 가능해지는 것이다.

위의 주의사항들은 우리가 뷰를 1번 방법으로 구현했을 경우 고려할 필요가 전혀 없다.

<img width="837" alt="스크린샷 2022-06-20 오후 1 39 09" src="https://user-images.githubusercontent.com/46097621/174526466-f721cd64-eaa2-46e0-9e65-c1d2d25f78ca.png">

버튼의 label은 모두 탭이 가능한 영역이기 때문에 아래의 HStack의 모든 영역은 탭이 가능하다.

### 참고자료

https://eunjin3786.tistory.com/232?category=804738