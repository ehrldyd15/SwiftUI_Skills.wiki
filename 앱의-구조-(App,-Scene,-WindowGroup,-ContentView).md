# 앱의 구조 (App, Scene, WindowGroup, ContentView)

## App이란?

Star라는 앱을 만들면 자동으로 StarApp.swift파일과 ContentView.swift파일이 자동으로 생성된다.

![스크린샷 2022-08-02 오전 10 16 01](https://user-images.githubusercontent.com/46097621/182271027-9de474bc-305c-4be5-abda-13d3d6543ba3.png)

![스크린샷 2022-08-02 오전 10 16 11](https://user-images.githubusercontent.com/46097621/182271033-0baaec91-e7d3-414d-b5f8-e10e2829a0d4.png)

### 1. App을 상속받고 있는 StarApp을 확인

    import SwiftUI
    
    @main
    struct StarApp: App {
        var body: some Scene {
            WindowGroup {
                ContentView()
            }
        }
    }

### 2. App이란?

앱의 구조와 동작을 나타내는 타입이다.

App 위에는 `@main`이라는 어노테이션을 사용하여 앱의 `entry point`를 명시하여 같이 사용한다.

예) SwiftUI를 공부하면서 사용할 유용한 단축키 (document 오픈 + 검색): control + cmd + option + /

![스크린샷 2022-08-02 오전 10 18 40](https://user-images.githubusercontent.com/46097621/182271263-17d9d591-b7d5-4c0d-9098-a11ba5f3466c.png)

### 3. body라는 computed property를 이용하여 앱의 content를 표시

### 4. App의 body 부분에는 Scene 이라는 프로토콜을 준수하는 형태

    @main
    struct StarApp: App {
        var body: some Scene { // ✅
            WindowGroup {
                ContentView()
            }
        }
    }

### 5. Scene은 뷰 계층에서 가장 `root`에 해당되며, 시스템에 의해 `라이프 사이클`을 가지고 있는 형태

Scene타입에서만 WindowGroup, Settings 등을 사용

    @main
    struct Mail: App {
        var body: some Scene {
            WindowGroup { // ✅
                MailViewer()
            }
            Settings { // ✅
                SettingsView()
            }
        }
    }

### 6. WindowGroup 개념

Window라는 개념은 뷰들의 `컨테이너 역할`을 하면서 동시에 `터치 이벤트`와 같은 이벤트를 가장 먼저 수신하여 subview들에게 이벤트를 전달하는`(responder chain)` 기능이다.

macOS와 iPadOS와 같이 그룹으로부터 여러개의 window를 띄울 수 있는 형태일때 `WindowGroup`을 여러개 정의하여 사용한다.

### 7. 자동으로 생성된 ContentView를 선언하여 사용

ContentView는 단순히 뷰들이 위치할 공간 `(=컨테이너)`를 나타내고, ContentView안에 뷰들을 구현한다.

    @main
    struct StarApp: App {
        var body: some Scene {
            WindowGroup {
                ContentView() // ✅
            }
        }
    }

## ContentView

### 1. ContentView는 단순히 뷰들이 위치할 공간 (=컨테이너)를 나타내고, ContentView안에 뷰들을 구현

<img width="305" alt="스크린샷 2022-08-02 오전 10 24 08" src="https://user-images.githubusercontent.com/46097621/182271811-d9bdeca5-ef9a-43f6-87b6-3f432bd5ca90.png">

### 2. ContentView에 본격적으로 뷰를 선언

    struct ContentView: View {
        var body: some View {
            VStack {
                Image(systemName: "globe")
                    .imageScale(.large)
                    .foregroundColor(.accentColor)
                Text("Hello, world!")
            }
        }
    }

### 3. padding을 선언하면 플랫폼별로(iOS, macOS, watchOS) 자동으로 디폴트 패딩이 설정

아래에서는 VStack에 padding()을 설정했으므로 VStack의 edges에 패딩이 존재한다.

    struct ContentView: View {
        var body: some View {
            VStack {
                Image(systemName: "globe")
                    .imageScale(.large)
                    .foregroundColor(.accentColor)
                Text("Hello, world!")
            }
            .padding() // ✅
        }
    }

### 4. padding은 배열로 특정 구간 설정도 가능

![스크린샷 2022-08-02 오전 10 26 57](https://user-images.githubusercontent.com/46097621/182272046-5ff6aeb3-1e30-4943-9f4c-4272f18dbf3f.png)

        .padding([.bottom, .trailing], 20)

### 참고 자료

https://ios-development.tistory.com/1063?category=1068117