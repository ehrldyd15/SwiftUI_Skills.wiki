# WidgetCenter

## WidgetCenter란?

사용자가 구성한 Widget 리스트를 포함하고 Widget Timeline을 다시 로드하는데 사용되는 객체

하나씩 살펴보자

## 1. 사용자가 구성한 Widget 리스트를 포함

WidgetCenter가 Widget에 대한 정보를 제공한다.

[getCurrentConfigurations(_:)](https://developer.apple.com/documentation/widgetkit/widgetcenter/getcurrentconfigurations(_:)) 메소드를 통하여 정보를 얻을 수 있다.

![스크린샷 2022-09-05 오전 11 24 19](https://user-images.githubusercontent.com/46097621/188348929-3a6012cd-1037-4dc0-8cdb-a1112709137a.png)

위 처럼 completion을 WidgetInfo의 배열과 Error을 제공해 준다.

WidgetInfo는 `구조체`이다.

![스크린샷 2022-09-05 오전 11 25 59](https://user-images.githubusercontent.com/46097621/188349092-e799aa3a-da26-4a23-bae2-d76806e7e191.png)

`configuration`은 IntentConfiguration을 사용활 때, 사용자 지정 intent를 제공한다.

`family`는 WidgetFamily고 small, medium, large 중 하나인 size의 정보를 담고 있다.

`kind`는 Widget을 식별하는 identifier이며 

![스크린샷 2022-09-05 오전 11 44 42](https://user-images.githubusercontent.com/46097621/188350899-836b119c-9e69-4656-893d-9a50892ab853.png)

위처럼 생겼다.

이제부터 getCurrentConfigurations(_:)를 사용해보자.

![스크린샷 2022-09-05 오전 11 35 28](https://user-images.githubusercontent.com/46097621/188350000-a1ee0775-1a6b-41fa-a1db-dc0fb068a256.png)

ViewController에 WidgetKit import해주고 

list, 즉 [Widget]를 주기 때문에 for문을 활용하여

family와 kind를 출력해보면 아무것도 출력이 되지 않는다.

![스크린샷 2022-09-05 오전 11 42 48](https://user-images.githubusercontent.com/46097621/188350711-31d60b49-6ac9-4de2-b3cb-4c59bd750bce.png)

위 처럼 small size widget 하나를 추가해보고 빌드를 해보면

![스크린샷 2022-09-05 오전 11 44 05](https://user-images.githubusercontent.com/46097621/188350973-6cd9243a-03dd-4062-940f-d4fe9369fe0e.png)

systemSmall, widget kind가 출력되는 것을 볼 수 있다.

medium을 추가해보면

![스크린샷 2022-09-05 오전 11 46 51](https://user-images.githubusercontent.com/46097621/188351234-b5fd63ce-fd1b-4dd0-9e24-4b2131309bf4.png)

배열에 medium이 추가되고

![스크린샷 2022-09-05 오전 11 46 58](https://user-images.githubusercontent.com/46097621/188351247-416b7b2a-37f1-40d2-a856-39c3e09df973.png)

large역시 배열에 추가가 되는 것을 알 수 있다.

이 처럼 WidgetCenter를 통하여 지금 유저가 설정한 Widget에 대한 정보를 가져올 수 있다.

여기서 유의할 점은

- Widget을 삭제한다고 리스트에서 사라지지 않는다.

- 똑같은 위젯을 추가하면, 예를들어 small을 2개 추가한다고 해서 리스트에 2개가 나오는 것은 아니라는 것이다.

## 2. Widget Timeline을 다시 로드

우선 refresh policy중 `never`의 정의를 다시한번 보자

WidgetKit은 앱이 WidgetCenter를 사용하여 WidgetKit에 새 타임라인을 요청하도록 지실할 때 까지 다른 timeline을 요청하지 않는다.

예를 들어

![스크린샷 2022-09-05 오전 11 55 09](https://user-images.githubusercontent.com/46097621/188352002-0402634f-591f-49a1-a2c3-13a499fa1fab.png)

세번째 일정을 삭제하고

![스크린샷 2022-09-05 오전 11 55 35](https://user-images.githubusercontent.com/46097621/188352010-25cd6463-4902-4795-acfa-0952815133b0.png)

새로운 일정을 만들어 보자

이미 timeline은 넘어간 상태고, refresh policy가 뭐든지 기존 일정이 삭제되고 다른일정으로 변경되었으니

WidgetKit에게 이것을 알려야 한다. 그래야 WidgetKit이 view를 바꿀 수 있다.

이럴 때 WidgetCenter의 API를 사용하면 된다.

![스크린샷 2022-09-05 오전 11 59 57](https://user-images.githubusercontent.com/46097621/188352491-c38faf35-feda-4eba-8d31-0ea9dbf4a517.png)

타임라인을 리로드하라고 지시하는 API는 2가지가 있다.

reloadTimelines(ofKind:), reloadAllTimelines() 이렇게 2가지다.

**reloadTimelines(ofKind:)**

특정 Widget에 대한 타임라인을 다시 로드할때 이 메소드를 사용한다.

![스크린샷 2022-09-05 오후 12 30 41](https://user-images.githubusercontent.com/46097621/188355415-8375a99a-3fce-458b-becf-60e7545d335b.png)

이 친구를 넘겨주는데

![스크린샷 2022-09-05 오후 12 31 59](https://user-images.githubusercontent.com/46097621/188355469-87244b47-ade4-4ad0-89c4-d970cd683fbc.png)

코드는 이렇게 작성해주면 된다.

**reloadAllTimelines()**

모든 종류의 Widget에 대한 타임라인을 다시 로드할떄 이 메소드를 사용한다.

WidgetBundle을 사용하여 여러 Widget을 지원하는 경우에 유용하다.

![스크린샷 2022-09-05 오후 12 33 17](https://user-images.githubusercontent.com/46097621/188355598-94d42b54-b4eb-4d8c-89f0-390a9cad8c47.png)

위처럼 reload 메소드들은 그냥 써도 좋지만 getCurrentConfigurations(_:)과 같이 쓰면 더 좋다.

![스크린샷 2022-09-05 오후 12 34 43](https://user-images.githubusercontent.com/46097621/188355743-af0adccb-a686-48d2-9e48-11453f207031.png)

위 처럼 내 Widget들을 찾고, 특정 조건에 만족하면 해당 Widget의 타임라인을 다시 요청하게 하는 것이다.

위에서 Widget을 삭제하면 리스트에서 사라지지 않는 다고 언급했다.

역시 홈화면에서 Widget을 삭제하고, reloadTimelines(ofKind:)나 reloadAllTimelines()을 호출한다 하더라도 사라지지 않는다.

### 참고 자료

https://zeddios.tistory.com/1092