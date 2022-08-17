# Widget 3

## TimelineEntry

![스크린샷 2022-08-17 오전 9 41 34](https://user-images.githubusercontent.com/46097621/185009485-a36e3452-2494-46ae-b9b2-70b7b0493581.png)

SimpleEntry가 TimelineEntry 타입을 채택하고 있다.

TimelineEntry에 대하여 알아보기 전에 WidgetKit의 작동원리를 알아보자

![스크린샷 2022-08-17 오전 9 48 50](https://user-images.githubusercontent.com/46097621/185009711-7183b41f-2414-4363-afd5-bae843261b64.png)

홈화면에서 Widget을 보면 위젯은 있는데 로딩중이다.

애플에서는 일반적인 사람은 하루에 90번 이상 홈 화면을 보지만 그중 단 몇분만 홈화면에 머무른다고 한다.

그래서 애플은 이 Widget이 바로바로 나올 수 있도록 구현을 했다.

위젯은 항상 정적인 내용을 보여주는게 아니라 볼때마다 업데이트가 돼야한다.

![스크린샷 2022-08-17 오전 9 51 29](https://user-images.githubusercontent.com/46097621/185009965-81cf4fcf-66b6-466e-84da-06e09078b6f8.png)

위 그림은 WidgetKit의 작동방식이다.

위젯을 업데이트 할 Date를 Widget한테 줘야한다.

Widget에게 언제 언제 업데이트를 하라고 시간을 담은 배열을 넘겨주면 WidgetKit은 그걸 보고 그 시간이 되면 그 때 나와야 할 view를 Widget에 전송한다.

이미 view는 준비되어 있고 이것을 패키징 해놓은 후 정해놓은 시간마다 업데이트를 하는 것이다.

여기서 우리가 알아야 할 것은 언제 업데이트를 할지, 즉 `Date를 담은 배열`을 넘겨줘야 한다는 것이다.

이것을 `Timeline`이라고 한다.

Provider의 `getTimeline` 메소드를 살펴보자

![스크린샷 2022-08-17 오전 9 56 01](https://user-images.githubusercontent.com/46097621/185010775-eeab9fcd-e8f0-466c-b377-22c8a7511612.png)

Timeline을 만들어서 completion으로 넘기는 것을 알 수 있다.

넘겨주는 entries는 [TimelineEntry] 타입이다.

`TimelineEntry`는 프로토콜이다.

따라서 필수적으로 요구하는 프로퍼티나 메소드가 존대한다. 

date라는 프로퍼티를 필수적으로 요구한다.

이 `date`는 위에서 언급한 WidgetKit이 widget을 rendering할 date를 의미한다.

반대로 필수적이지 않은 프로퍼티가 있는데 `relevance`다.

relevance는 [TimelineEntryRelevance타입](https://developer.apple.com/documentation/widgetkit/timelineentryrelevance) 이다.

relevance는 현재 및 과거 타임라인의 다른 항목과 비교하여 타임 라인 항목의 상대적 중요성을 나타내는 객체이다.

(smart stack과 관련 [참고](https://zeddios.tistory.com/1077))

## TimelineProvider

![스크린샷 2022-08-17 오전 10 09 02](https://user-images.githubusercontent.com/46097621/185012575-22e73cbc-ff1d-4821-abd6-9e1ccf6581d6.png)

Provider는 TimelineProvider을 채택하고 있다.

TimelineProvider는 Widget의 디스플레이를 `업데이트 할 시기`를 WidgetKit에 알려주는 타입이다.

WidgetKit은 다양한 시간에 Provider에게 Timeline을 요청한다. 

또한, WidgetKit은 `2가지` 방법중 하나로 타임라인을 요청한다.

### 1. Widget 현재 상태 나타내는 스냅샷 요청 (정확히는 single immediate snapshot)

사용자가 위젝을 추가할 때

![스크린샷 2022-08-17 오전 10 28 54](https://user-images.githubusercontent.com/46097621/185014644-b5594bbf-1937-4def-aafb-2e0db5747cd5.png)

Widget View가 이미 보이는데 이것은 어디서 오는 것일까?

WidgetKit은 이런 위젯을 추가할 때와 같이 일시적인 상황에서 위젯을 표시하기 위해서 Snapshot 요청한다.

![스크린샷 2022-08-17 오전 10 38 14](https://user-images.githubusercontent.com/46097621/185015558-9455e5bf-991e-4aa9-a3f1-a3afde783dab.png)

이 메소드를 호출한다.

여기에 context가 있는데 이것의 타입은

![스크린샷 2022-08-17 오전 10 39 28](https://user-images.githubusercontent.com/46097621/185015690-90ed6e00-72da-4223-8eb1-2e0e7211d2c3.png)

TimelineProviderContext라는 구조체이다. 

([zeddios.tistory.com/1091](https://zeddios.tistory.com/1091)) 참고





### 2. 현재 상태 및 Widget상태가 변경 될 미래 날짜가 포함된 타임라인 엔트리 배열 요청
































### 참고 자료

https://zeddios.tistory.com/1089?category=796110