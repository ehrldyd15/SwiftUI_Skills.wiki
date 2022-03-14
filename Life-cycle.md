# Life cycle

SwiftUI에도 view의 LifeCycle이 존재한다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbQXlq9%2FbtqAWyhISAT%2Fb1jT48rvBDSjQ3Ccc8VM3k%2Fimg.png)

위와 같이 onAppear와 onDisappear라는 메소드가 있다.

https://www.hackingwithswift.com/quick-start/swiftui/how-to-respond-to-view-lifecycle-events-onappear-and-ondisappear

위 링크를 확인해보면 

viewDidAppear -> onAppear

viewDidDisappear -> onDisappear 로 이해하면 될 것 같다.

## onAppear

https://developer.apple.com/documentation/swiftui/view/3278614-onappear

위의 문서를 살펴보면 

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F1szGt%2FbtqAWyaWntH%2FDMcGkd9vVnXLPbpbdJkbwk%2Fimg.png)

view가 나타날 때 수행할 action을 추가합니다.

파라미터 perform에 들어가는 action은 optional이다.

        .onAppear() // no effect
        .onAppear(perform: {
            // action
        })

따라서 위와같은 코드가 가능하다. 

action이 nil이면 onAppear()은 효과가 없고, 리턴은 view가 나타날 때 action을 트리거한 view를 리턴한다.

따라서 리턴 타입도 아래와 같다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FsZ1uy%2FbtqAXPC1JBu%2FUrKOeMN5OSPZdqrpyfHMG0%2Fimg.png)

## onDisappear

https://developer.apple.com/documentation/swiftui/view/3278616-ondisappear

위 링크를 확인해보면 

onAppear와 유사하지만 disappear될 떄 수행되는 메소드이다.

여기서 주의할 점!!!

    struct ContentView: View {
        var body: some View {
            NavigationView {
                NavigationLink(destination: DetailView()) {
                    Text("Hello World")
                }
            }
            .onAppear() {
                print("ContentView onAppear")
            }
            .onDisappear() {
                print("ContentView onDisAppear")
            }
        }
    }

    struct DetailView: View {
        var body: some View {
            Text("Hello World!")
                .onAppear() {
                    print("DetailView onAppear")
                }
                .onDisappear() {
                    print("DetailView onDisAppear")
                }
        }
    }

위 처럼 코딩하고 테스트를 해보면 (ContentView 처음 로드해서 DetailView로 이동 후 Back버튼으로 다시 ContentView로 되돌아 옴)

###  1. 처음 로드할때 

   ContentView onAppear

###  2. DetailView로 이동 시 

   DetailView onAppear

###  3. ContentView로 되돌아올 시

   DetailView onDisAppear

2번과 3번케이스에서 ContentView의 onAppear와 onDisappear의 로그가 찍히지 않는다.

이를 해결하기 위해서는 ContentView의 스택에 함수를 쓰지말고 그 내부의 각 view에 함수를 활용한다.

    struct ContentView: View {
        var body: some View {
            NavigationView {
                NavigationLink(destination: DetailView()) {
                    Text("Hello World")
                }
                .onAppear() {
                    print("ContentView onAppear")
                }
                .onDisappear() {
                    print("ContentView onDisAppear")
                }
            }
        }
    }

    struct DetailView: View {
        var body: some View {
            Text("Hello World!")
                .onAppear() {
                    print("DetailView onAppear")
                }
                .onDisappear() {
                    print("DetailView onDisAppear")
                }
        }
    }

이렇게 NavigationLink의 스택에 함수를 호출하면 정상적으로 호출된다.

이게 맞는지는 모르겠으나 NavigationLink 내부의 각 view에 함수를 걸어도 같은 결과를 얻을 수 있다.

###  1. 처음 로드할때 

   ContentView onAppear

###  2. DetailView로 이동 시 

   DetailView onAppear

   ContentView onDisAppear

###  3. ContentView로 되돌아올 시

   ContentView onAppear

   DetailView onDisAppear

**참고자료**

https://zeddios.tistory.com/936













