# Widget TimelineProviderContext

## TimelineProviderContext

TimelineProviderContext는 Widget이 렌더링 되는 방법에 대한 세부 정보가 포함된 객체이다.

TimelineProviderContext에는 `isPreview` `family` `displaySize` `environmentVariantes`의 프로퍼티들이 존재한다.

### 1. isPreview

isPreview는 Widget 갤러리에 있는 Widget이 표시되는 시기를 나타낸다.

![스크린샷 2022-08-17 오전 11 35 03](https://user-images.githubusercontent.com/46097621/185022010-5d0e33f2-9539-43e8-9d30-b1243de9f6f4.png)

여기서 Widget이 어떻게 보일건지 정하고 싶을때가 있을 수 있는데

이 때 isPreview를 사용하면 된다.

<img width="841" alt="스크린샷 2022-08-17 오전 11 38 17" src="https://user-images.githubusercontent.com/46097621/185022405-e1230384-a47e-46da-ab3c-360ced42abec.png">

이렇게 사용하면 된다.

(SimpleEntry에 title 프로퍼티를 옵셔널로 선언해 놓고 title을 넘긴다.)

![스크린샷 2022-08-17 오전 11 40 42](https://user-images.githubusercontent.com/46097621/185022685-0c051adc-018e-42cc-b7d3-b35a5aa49926.png)

그러면 왼쪽처럼 Preview 상태일 때의 화면과 실제 Widge이 사용될 떄의 화면을 구분 할 수 있다.

### 2. family

![스크린샷 2022-08-17 오전 11 42 52](https://user-images.githubusercontent.com/46097621/185022980-4f756c97-a659-4acc-b132-e89c22029a8f.png)

이렇게 사용하면

![스크린샷 2022-08-17 오전 11 43 19](https://user-images.githubusercontent.com/46097621/185023039-fdfb15e4-cdc5-4661-8a79-92c2e58fff2a.png)

이런 결과가 나온다.

### 3. displaySize

![스크린샷 2022-08-17 오전 11 44 04](https://user-images.githubusercontent.com/46097621/185023150-198976da-636b-4a5a-97e2-44bc841a8206.png)

이런식으로 나온다.

### 4. environmentVariants

Widget이 표시될 떄 설정될 수 있는 모든 environment values

그 중 몇개는 .colorScheme .displayScale 이런것들이 있으며 둘 다 `배열`이다.

`colorScheme`
 
![스크린샷 2022-08-17 오전 11 49 17](https://user-images.githubusercontent.com/46097621/185023769-74c6e983-fd5a-45ad-b4ad-675dccdaa114.png)

`displayScale`

![스크린샷 2022-08-17 오전 11 49 21](https://user-images.githubusercontent.com/46097621/185023781-75a93587-85cf-4eb0-b65b-8d8b1d9c6a89.png)

### 참고 자료

https://zeddios.tistory.com/1091?category=796110