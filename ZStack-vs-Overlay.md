# ZStack vs Overlay

ZStack은 자신의 children를 z축으로 overlay하는 View이고, 

overlay는 현재 뷰에 secondary view를 overlay(중첩)하는 modifier다. 

<img width="1019" alt="스크린샷 2022-06-21 오후 5 28 26" src="https://user-images.githubusercontent.com/46097621/174753994-99b5b6ed-40d8-4fdb-8fab-672710a39c30.png">

눈으로만 보면 둘 다 똑같아 보인다.

하지만 둘 사이에는 차이점이 있다.

ZStack의 자식뷰들은 서로에 대해 independent 함 

그리고 ZStack에 frame을 따로 주지 않은 이상 가장 큰 자식뷰를 기준으로 ZStack의 fit이 결정된다.

반면 overlay의 경우

overlay되는 view는 parent view에 종속된다.

항상 overlay view는 parent view의 위에 위치하고 

parent view의 좌표 공간(coordinate space)에 있다.

예제로 알아보자

## 1. zIndex

<img width="1011" alt="스크린샷 2022-06-21 오후 5 38 35" src="https://user-images.githubusercontent.com/46097621/174756203-042f00ce-9813-438d-87fa-9791b3a7d6f3.png">

폴더 이미지를 스마일보다 더 위로 위치시키고 싶어서

image의 zIndex를 2로 주었다. 

zindex는 기본 값이 0이고 클 수록 더 front에 위치한다.

ZStack의 경우 예상대로 동작하지만

overlay의 경우 항상 overlay view가 parent view위에 있는 것을 볼 수 있다.

## 2. fit

<img width="1006" alt="스크린샷 2022-06-21 오후 5 45 08" src="https://user-images.githubusercontent.com/46097621/174757588-8ccb75c4-7ed0-407e-a8d9-75234fce9d09.png">

overlay는 parent view를 기준으로 fit이 잡히지만 

ZStack은 가장 큰 뷰를 기준으로 fit이 잡히는 것을 볼 수 있다. 

<img width="1047" alt="스크린샷 2022-06-21 오후 5 46 55" src="https://user-images.githubusercontent.com/46097621/174758023-ef1da7f8-0846-4026-9823-ec1c7532b7b8.png">

clipped() 해보면 이렇게 된다. 

<img width="1015" alt="스크린샷 2022-06-21 오후 5 49 05" src="https://user-images.githubusercontent.com/46097621/174758481-b814089d-00e3-4bd1-9574-5a08df4c1416.png">

.leading을 해보면 더 명확히 알 수 있다.

### 참고자료

https://eunjin3786.tistory.com/339?category=804738