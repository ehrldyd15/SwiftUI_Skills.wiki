# Modifier의 순서 

Modifier 작성 순서에 따른 뷰의 변화를 알아보자

<img width="797" alt="스크린샷 2022-06-20 오전 10 04 46" src="https://user-images.githubusercontent.com/46097621/174508295-d7bb5c94-8bf6-4239-8dd3-679e02908527.png">

위의 코드는 background -> frame의 순서이다.

<img width="808" alt="스크린샷 2022-06-20 오전 10 07 18" src="https://user-images.githubusercontent.com/46097621/174508517-81327d08-e4d2-4a8a-a54d-5a94d5cca35d.png">

위 코드는 frame -> background의 순서이다.

순서에 따라 결과가 다른 것을 확인할 수 있는데 

그 이유는 SwiftUI에서는 View에 modifier를 적용할 떄마다 새로운 View를 만들기 때문이다.

(단순히 view의 속성을 바꾼다기 보다는 새로운 view를 리턴하는 개념이다.)

### 자료출처

https://eunjin3786.tistory.com/231?category=804738