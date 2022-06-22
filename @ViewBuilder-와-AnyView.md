# @ViewBuilder 와 AnyView

## AnyView , Group 

<img width="1197" alt="스크린샷 2022-06-22 오전 9 27 40" src="https://user-images.githubusercontent.com/46097621/174918040-dec82a80-c04e-4347-86bc-eff00565efbf.png">

이렇게 각 타입에 맞게 다른 뷰를 리턴해주면 컴파일 에러가 발생한다.

Swift는 function에 대해 single return type을 요구하기 때문이다. 

<img width="1073" alt="스크린샷 2022-06-22 오전 9 29 51" src="https://user-images.githubusercontent.com/46097621/174918255-b417c8b1-c8bf-4221-9679-2155d2d1f264.png">

AnyView로 감싸면 에러가 없어진다. 여기서 return은 생략이 불가능하다.

<img width="1098" alt="스크린샷 2022-06-22 오전 9 31 41" src="https://user-images.githubusercontent.com/46097621/174918432-030277c6-cb31-4093-8465-c06e6e822009.png">

Group을 활용해도 된다. 여기서는 return이 생략된다.

## @ViewBuilder

<img width="1076" alt="스크린샷 2022-06-22 오전 9 34 55" src="https://user-images.githubusercontent.com/46097621/174918715-e8005ccf-9e1f-43fa-972a-9274b4cd9f5d.png">

애플에서는 WWDC2021에서 @Viewbuilder를 사용할 것을 권장하고 있다.

@ViewBuilder는 여러 logic single statements 으로부터 single generic view를 구성하도록 해주며,

이미 SwiftUI의 여러곳에서 쓰이고 있다.

![스크린샷 2022-06-22 오전 9 39 40](https://user-images.githubusercontent.com/46097621/174919132-588f9388-5244-4a2c-8714-1b84375f24a8.png)

![스크린샷 2022-06-22 오전 9 39 44](https://user-images.githubusercontent.com/46097621/174919138-786bede2-4fc6-40b3-906d-2058823a3ea4.png)

![스크린샷 2022-06-22 오전 9 39 47](https://user-images.githubusercontent.com/46097621/174919141-46c8a86b-2fad-4d0a-bdf5-f426d111c4fb.png)

View 프로토콜의 body 앞에도 붙어있고 VStack과 Group의 content 앞에도 붙어있기 떄문에 저렇게 쓸 수 있는 것이다. 

## AnyView는 Not Recommended! 

![스크린샷 2022-06-22 오전 9 43 13](https://user-images.githubusercontent.com/46097621/174919492-01dabcac-e024-4b9f-9956-528cf6ad7269.png)

코드를 이해하기 힘들며 퍼포먼스가 안좋을 수 도 있는 AnyView는 안쓰기를 권장한다. 

![스크린샷 2022-06-22 오전 9 43 19](https://user-images.githubusercontent.com/46097621/174919499-8df927c6-1a11-4c47-8152-8e7b73fab16a.png)

AnyView는 확실히 복잡하고 알아보기 힘들다.

![스크린샷 2022-06-22 오전 9 43 26](https://user-images.githubusercontent.com/46097621/174919503-b2fd95cd-6091-4594-9255-9bb87c0bf9c0.png)

@ViewBuilder가 훨씬 가독성이 좋아보인다.

### 참고자료 

https://eunjin3786.tistory.com/403?category=804738