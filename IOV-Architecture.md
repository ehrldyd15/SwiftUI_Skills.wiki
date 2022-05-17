# IOV Architecture

## SwiftUI에 IVO가 적용된 배경

기존의 다양한 아키텍터들 즉, VIPER, RIB 및 MVVM-R의 핵심은 코디네이터(라우터)이다.

화면 탐색을 위한 별도의 모듈 할당은 UIKit 앱에서 적합하다. 왜냐하면 UIView 및 UIViewController는 언제든지 계층구조에서 추가 및 제거가 가능하기 때문이다.

SwiftUI의 경우 이러한 역동성은 설계상 불가능 하기 때문에 다양한 아키텍처가 개발되었는데 그 중 하나인 IVO를 알아보겠다.

## IVO 아키텍처란?

<img width="1012" alt="스크린샷 2022-05-17 오전 9 17 33" src="https://user-images.githubusercontent.com/46097621/168703556-c1727cec-c1ce-4ced-822b-1c4686570688.png">

IVO는 Identifiable, View, Observed로 구성된다.

코드로 살펴보자

![스크린샷 2022-05-17 오전 9 56 16](https://user-images.githubusercontent.com/46097621/168706140-da0f45ac-4254-4367-8a5f-e6b650a8f3ec.png)

Identifiable은 모델과 비슷하다..

다만 구조체 타입에 Identifiable을 선언해주고 객채로 id를 생성해주어야 오류가 발생되지 않는다.

![스크린샷 2022-05-17 오전 9 56 33](https://user-images.githubusercontent.com/46097621/168706176-db7e423f-4005-4c34-83de-6c59c903c8c9.png)

Obsseved가 class인 이유는 ObservableObject가 class-bound프로토콜이기 때문이다.

여기서 비즈니스 로직을 처리한다.

참고로 @Published로 선언된 객체가 변경되면 View를 리로드 하게된다.

![스크린샷 2022-05-17 오전 9 56 25](https://user-images.githubusercontent.com/46097621/168706159-acb57a74-870b-4178-8600-bcde6694ba3c.png)

View에서는 View를 그리는 작업과 동시에 observed의 fetch함수를 실행시켜 데이터를 바인딩한다.

### 참고자료

https://www.youtube.com/watch?v=4uQ8ph9wPDc
