# List

## List

List는 단일 열에 정렬된 데이터의 행을 표시한다.

<img width="1066" alt="스크린샷 2022-06-17 오후 3 03 01" src="https://user-images.githubusercontent.com/46097621/174235713-1effcd89-6908-48be-a618-95cc2ef92582.png">

## 정적 콘텐츠

List의 생성자에 원하는 뷰를 전달하면 각 row에 담아서 표현한다. 뷰 하나는 row 하나에 해당한다.

UIKit에서 테이블뷰셀이 SwiftUI에서는 row로 표현한다.

<img width="1033" alt="스크린샷 2022-06-17 오후 3 09 39" src="https://user-images.githubusercontent.com/46097621/174236141-76cc116b-56ca-44cd-b212-00d808d39148.png">

텍스트 말고 다른 뷰를 넣어도 동일하게 List를 장성할 수 있다.

## 동적 콘텐츠

**1. Range<Int>**

Range<Int> 타입의 값을 넘겨주어 1부터 100까지의 숫자를 출력해보자

<img width="901" alt="스크린샷 2022-06-17 오후 3 12 58" src="https://user-images.githubusercontent.com/46097621/174236546-7cc66f32-2b20-4d59-9da1-c9d494a3d858.png">


**2. RandomAccessCollection**

RandomAccessCollection 프로토콜을 준수하는 데이터를 제공한다.

이 경우 각 데이터의 요소들을 구분하고 식별할 수 있도록 다음 두가지 방법중 하나를 선택하여 id값을 제공해야 한다.

**<첫째>**

id로 사용할 값을 직접 인수로 제공하는 것이다. SwiftUI에서는 이것을 self라고 입력할 수 있다.

<img width="908" alt="스크린샷 2022-06-17 오후 3 22 23" src="https://user-images.githubusercontent.com/46097621/174237779-90c50b1d-c6e1-43a9-85e6-5994dadcdbd2.png">

**<둘째>**

매개 변수에 id를 전달하는 대신 데이터 타입 자체에 identifiable 프로토콜을 채택하는 것이다. 타입 자체에 id 프로퍼티를 만들고 이것을 식별자로 삼는다.

<img width="911" alt="스크린샷 2022-06-17 오후 3 33 12" src="https://user-images.githubusercontent.com/46097621/174239944-ea7e96ac-93e6-4c66-9494-8278c683398b.png">

원하는 상수와 식별가능한 코드 id = UUID()를 작성한다.

(UUID는 유형, 인터페이스 및 기타 항목을 식별하는데 사용할 수 있는 보편적이고 고유한 것이다.)

이처럼 identifiable 프로토콜을 준수한다면, 이미 식별자가 있으므로 리스트에 id를 제공하지 않아도 무방하다.

## 정적 콘텐츠와 동적 콘텐츠의 조합

**1. ForEach**

SwiftUI에서 ForEach는 List처럼 id로 식별할 수 있는 데이터를 받아서 동적으로 뷰를 생성하는 역할을 한다.

전달받은 매개변수도 RandomAccessCollection이나 Range<Int> 타입을 사용한다는 점도 같다. 

<img width="882" alt="스크린샷 2022-06-17 오후 3 54 16" src="https://user-images.githubusercontent.com/46097621/174242610-f59571c7-9823-47a9-bcb8-f2cc2cc9258c.png">

하지만 리스트에서는 정적인 뷰도 포함할 수 있기 때문에, ForEach와 함께 사용하면 정적 + 동적 콘텐츠를 조합할 수 있는 것이다.

<img width="885" alt="스크린샷 2022-06-17 오후 3 56 09" src="https://user-images.githubusercontent.com/46097621/174242875-c396e85f-7e2c-4917-8542-209eb47efbec.png">

위처럼 하나의 row를 차지하는 목록과 30개의 동적 뷰를 생성 가능하다.

**2. 조합**

<img width="866" alt="스크린샷 2022-06-17 오후 4 00 59" src="https://user-images.githubusercontent.com/46097621/174243705-2c199b6c-2069-489b-b042-ef1506c8065e.png">

위처럼 조합이 가능하다.

**3. Section**

섹션에는 header와 footer를 생략하거나 추가할 수 있고, 둘 중 하나만 사용할 수 있다.

<img width="1099" alt="스크린샷 2022-06-17 오후 4 15 35" src="https://user-images.githubusercontent.com/46097621/174246265-6e7c2b51-c025-45b5-94e7-31ec56ab7676.png">

위는 list style을 미적용한 상태이다.

적용하면 아래와 같다.

<img width="1126" alt="스크린샷 2022-06-17 오후 4 18 50" src="https://user-images.githubusercontent.com/46097621/174246517-976610f5-c50c-4815-b211-644c009e511f.png">

GroupedListStyle을 적용한 상태이다.

스타일에는 아래처럼 여러 종류가 있다.

![스크린샷 2022-06-17 오후 4 20 35](https://user-images.githubusercontent.com/46097621/174246807-76dd4020-450a-4ae7-925e-393f153f0234.png)

![스크린샷 2022-06-17 오후 4 20 48](https://user-images.githubusercontent.com/46097621/174246825-523917a5-1b90-460b-8956-7a2deeb46df0.png)

위의 이미지를 보면 Default 와 Plain은 똑같은 화면인 것을 확인 할 수 있는데

- Default는 플랫폼의 기본적인 동작 / appearance인 ListStyle.

- Plain은 그냥 plain list의 동작 / appearance인 ListStyle.

- insetListStyle도 똑같아 보이지만 Default/Plain에 비해  Header 부분 Leading space 가 더 크다.

- Sidebar리스트 스타일은 보시다시피 섹션을 접었다 펼 수 있는데, footer 부분은 사라지는것을 확인 할 수 있다.

## onDelete / onMove

위 코드를 사용하기 위해서는 List를 NavigationView 로 감싸고, 

그 옆에 EditButton을 추가해줘야 한다. 이 버튼이 없으면 Text를 슬라이스 해서 삭제는 할 수 있지만 Move는 할 수 없다.

<img width="1119" alt="스크린샷 2022-06-17 오후 4 33 01" src="https://user-images.githubusercontent.com/46097621/174248987-2b903038-f1c3-409e-a94f-4533a837257b.png">

텍스트를 왼쪽으로 슬라이드 하면 삭제할 수 있는 버튼이 나온다.

버튼을 누르면 리스트에서 제거된다.

<img width="1017" alt="스크린샷 2022-06-17 오후 4 34 09" src="https://user-images.githubusercontent.com/46097621/174249280-d3f66d74-8dbc-49ed-a587-4a6d9f471ec1.png">

EditButton를 추가하면 오른쪽에 보이는 햄버거 버튼으로 리스트의 위치를 옮길 수 있다.

## Selection in Lists

<img width="907" alt="스크린샷 2022-06-17 오후 4 51 00" src="https://user-images.githubusercontent.com/46097621/174252301-35cec2c7-1c49-4348-98cd-6b2346dcdca4.png">

.toolbar { EditButton() } 를 추가해 edit 버튼을 만들어준다.

<img width="925" alt="스크린샷 2022-06-17 오후 4 50 03" src="https://user-images.githubusercontent.com/46097621/174252069-40381aef-f816-4d1f-9797-6efac4c4a0e8.png">

화면에 몇개가 선택되었는지 하단에 텍스트가 나와야 하는데 버그가 있나.... 안나온다.

## 리스트의 여백 설정 listRowInsets

<img width="955" alt="스크린샷 2022-06-17 오후 4 56 05" src="https://user-images.githubusercontent.com/46097621/174253306-d75f2d16-b152-4186-a9a4-64eb0db11350.png">

<img width="938" alt="스크린샷 2022-06-17 오후 4 56 19" src="https://user-images.githubusercontent.com/46097621/174253329-eee5f1ed-c05d-496c-9490-c6054deadb48.png">

list에는 기본적으로 padding이 들어가있다. 이미지를 적용시켜보면 더 쉽게 볼 수 있다. 

이 여백을 설정하고 싶으면 listRowInsets 를 사용하면된다.

### 참고자료 

https://seons-dev.tistory.com/entry/SwiftUI-List