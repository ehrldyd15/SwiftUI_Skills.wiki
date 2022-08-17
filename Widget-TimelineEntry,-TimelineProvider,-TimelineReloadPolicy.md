# Widget TimelineEntry, TimelineProvider, TimelineReloadPolicy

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

([TimelineProviderContext](https://github.com/ehrldyd15/SwiftUI_Skills/wiki/Widget-TimelineProviderContext)) 참고

### 2. 현재 상태 및 Widget상태가 변경 될 미래 날짜가 포함된 타임라인 엔트리 배열 요청

사용자가 Widget을 추가하면 WidgetKit은 Widget을 추가한 후 timeline 요청을 한다.

Widget extension이 항상 실행되는 것이 아니기 때문에 WidgetKit은 Widget을 업데이트 하기 위해 언제 활성화해야하는지 알아야하기 때문이다.

![스크린샷 2022-08-17 오전 10 49 13](https://user-images.githubusercontent.com/46097621/185016737-5da9c8bf-d487-488d-80c5-4734da9021ec.png)

처음에 Widget을 rendering하기 위해 Provider에게 timeline을 요청한다.

그떄 아래의 메소드가 불린다.

![스크린샷 2022-08-17 오전 10 50 17](https://user-images.githubusercontent.com/46097621/185016874-7b6d3e27-e8ca-4281-94cc-bf4e362c29a9.png)

현재 Date를 만들고 현재에 1시간씩 더해주는 것을 볼 수 있다.

현재가 2시라면 엔트리 배열에는 [2시, 3시, 4시, 5시, 6시]가 담기게 된다.

![스크린샷 2022-08-17 오전 10 51 48](https://user-images.githubusercontent.com/46097621/185017049-44d53de1-847c-40a0-af84-d447f891ef00.png)

그래서 잘 보면 현재시간과 Widget에 표시된 시간이 다른 것이다.

왜냐하면 업데이트 할 시간이 아니기 때문이다.

지금은 byAdding 파라메터에 hour로 되어있지만 minute로 바꾸면 조금 더 쉽게 변화를 볼 수 있다.

(세스템 시간이 1분 지났다고 위젯이 거기에 맞추는게 아니라 currentDate를 만든 시간에 따른다는 것을 잊지말자)

![스크린샷 2022-08-17 오전 10 55 08](https://user-images.githubusercontent.com/46097621/185017360-80e2c83c-a60d-47a6-a93d-9e541ec1f88b.png)

1분마다 업데이트 되는 timeline을 받았기 때문에 위 처럼 보인다.

이제 timeline인스턴스를 만드는 코드를 보자

![스크린샷 2022-08-17 오전 10 56 56](https://user-images.githubusercontent.com/46097621/185017595-1aa9fabe-ab5f-4e8f-ac72-63ae63d252c2.png)

entries는 내 시간을 담는 배열이고 policy라는게 있는데 이것은 `TimelineReloadPolicy` 타입이다.

## TimelineReloadPolicy

가장 이른 날짜(the earliest date)를 나타내는 타입이며 `atEnd` `after(date:)` `never`의 타입프로퍼티 3개를 가지고 있다.

### 1. atEnd

타임라인의 마지막 날짜가 지난 후 WidgetKit이 새 타임라인을 요청하도록 지정하는 policy다.

![스크린샷 2022-08-17 오전 11 00 49](https://user-images.githubusercontent.com/46097621/185018090-52dce656-f9dc-4880-8702-9dd59c810846.png)

atEnd는 기본 refresh policy다.

예를들어 

지금이 2시면 [2시, 3시, 4시, 5시, 6시]가 넘어갈텐데 6시가 넘으면 어떻게 될까?

![스크린샷 2022-08-17 오전 11 02 22](https://user-images.githubusercontent.com/46097621/185018273-84538e5d-1de7-465d-b867-1910424f40a3.png)

위 그림을 보면 타입라인에 [Now, 1hr, 2hr, 3hr]가 담긴 것을 볼 수 있다. 그럼 3hr가 넘어간 후에는

![스크린샷 2022-08-17 오전 11 03 38](https://user-images.githubusercontent.com/46097621/185018372-b64f9b49-15b0-49bd-a18b-d36cbb13f039.png)

타입라인을 reload하게 된다.

atEnd의 정의는 타임라인의 마지막 날짜가 지난 후 WidgetKit이 새 타입라인을 요청하도록 지정하는 policy이기 때문이다.

다시 refresh로 never를 넘긴 것을 볼 수 있는데 일단 무시하도록 하자

atEnd 지정 > 마지막 날짜 지남 > 다시 타임라인 요청 > policy가 never로 변경 된다. <-- 이게 아니다.

atEnd로 주고 따로 refresh policy를 주지 않으면 계속 currentDate를 업데이트하고 timeline 배열을 다시 생성한다. 

예를들어 6시에 끝났으면 6시 넘어서 timeline을 요청하고 새로운 timeline 배열은 [6시, 7시, 8시, 9시, 10시]가 되는 것이다.

### after(date:)

WidgetKit이 새 타임라인을 요청할 미래 날짜를 지정하는 policy.

![스크린샷 2022-08-17 오전 11 10 07](https://user-images.githubusercontent.com/46097621/185019126-ba9153fb-9686-4b43-95f9-719ef7b27b6c.png)

refresh policy가 after(2hr)이고, tileline은 [now, 1hr, 2hr, 3hr]이다.

원래대로 라면 3hr가 마지막날짜인데 2hr뒤에 refresh하라는 policy를 넘겼기 때문에

![스크린샷 2022-08-17 오전 11 12 20](https://user-images.githubusercontent.com/46097621/185019391-28094cf8-9bc5-46ff-9482-5be4a54ae7f5.png)

2hr가 넘었을 때 다시 timeline을 요청하는 것을 볼 수 있다.

### never

WidgetKit은 앱이 `WidgetCenter`를 사용하여 WidgetKit에 새 타임라인을 요청하도록 지시 할 때 까지 

다른 timeline을 요청하지 않는 policy다

### 참고 자료

https://zeddios.tistory.com/1089?category=796110