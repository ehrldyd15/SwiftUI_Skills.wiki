# State & Binding

## 특징

 1. 뷰 내부에서 특정뷰의 상태를 나타내는 변수
 2. 뷰 내부에서 밖에 사용이 불가능 하기 때문에 Private로 선언한다.
 3. 하위 뷰나 다른 뷰에서 참조하기 위해서는 @Binding을 해야 한다.
 4. State property에 해당하는 변수값이 변경되면 뷰를 다시 렌더링 하기 때문에 항상 최신값을 가진다.
 5. 뷰 전체가 다시 렌더링 되는 것을 방지하기 위하여 변동이 반영되는 뷰는 따로 빼서 State property를 Binding한다.

State property는 상태에 대한 가장 기본적인 형태이며, 뷰 레이아웃의 현재 상태에 (토글 여부, 텍스트필드의 입력값, 피커뷰의 선재선택 등)

저장하기 위해서만 사용한다. State property는 String이나 Int값처럼 간단한 데이터 타입을 저장하기 위하여 사용된다.

    struct ContentView: View {
        @state private var wifiEnabled = true
        @state private var userName = ""
    }

상태 값은 해당 뷰에 속한 것이기 때문에 private프로퍼티로 선안한다.

State property의 값이 변경되면 그것이 선언된 뷰 계층구조를 다시 렌더링 한다는 신호를 보낸다.

즉, 계층구조안에 있는 모든 뷰를 빠르게 재생성하고 표시해야한다. 결국, 그 프로퍼티에 의존하는 모든뷰는 최신값이 반영되도록 업데이트 된다.

State property를 선언했다면 레이아웃에 있는 뷰와 바인딩 할 수 있다. 바인딩 되어있는 뷰에서 어떤 변경이 발생하면 

해당 상태에 프로퍼티를 자동으로 업데이트 할 것이다.

State property와의 바인딩은 프로퍼티 이름 앞에 $를 붙이면 된다. 

    struct ContentView: View {
        @State private var wifiEnabled = true
        @State private var userName = ""
        
        var body : some View {
            VStack {
                TextField("Enter user name", text : $userName)
            }
        }
    }

사용자가 TextField에 입력하게 되면 바인딩은 현재의 텍스트를 userName 프로퍼티에 저장할 것이다.

이 State property에 변화가 생길 때마다 뷰 계층구조는 SwiftUI에 의해 다시 렌더링된다.

몰론, State property에 값을 저장하는 것은 단방향 프로세스다. 앞에서 설명했듯이, 상태가 변하면 레이아웃에 있는 다른 뷰들도 변경 된다.

다음 예제에서 Text뷰는 입력된 사용자의 이름을 반영하기 위한 업데이트가 되어야 한다. 이를 위해 Text뷰를 위한 콘텐츠로

userName이라는 State property값을 선언하면 된다.

    var body : some View {
        VStack {
            TextField("Enter user name", text : $userName)
            Text(userName)
        }
    }

사용자가 텍스트를 입력하면 Text뷰는 사용자의 입력을 반영하기 위해 자동으로 업데이트 된다.

여기서는 userName 프로퍼티가 $표시 없이 사용된다는 것이다. 

왜냐하면 이제는 State property에 할당된 값(즉, 사용자에 의해 입력된 String값)을 참조하려고 사용하기 떄문이다. 

마찬가지로, 앞서 설명한 Toggle뷰와 wifiEnabled 상태 프로퍼티 간의 바인딩은 다음과 같이 구현 한다.

    var body : some View {
        VStack {
            Toggle(isOn: $wifiEnabled) {
                Text("Enable Wi-fi")
            }
            
            TextField("Enter user name", text: $userName)
            Text(userName)
            Image(systemName : wifiEnabled ? "wifi" : "wifi.slash")
        }
    }

앞의 선언부에서 Toggle뷰와 Stage Property 간의 바인딩이 구현되었다. 

이 프로퍼티에 할당 된 값을 어떤 이미지를 image뷰에 표시할지를 결장하기 위하여 사용된다.

# 상태 바인딩

State property는 선언된 뷰와 그 하위 뷰에 대한 현재 값이다. 하지만, 어떠 ㄴ뷰가 하나이상의 하위뷰를 가지고 있으며 

동일한 상태 프로퍼티에 대해 접근해야 하는 경우가 발생한다.

예를들어, 앞의 예제에 있는 와이파이 이미지 뷰가 하위 뷰로 부리되는 상황을 살펴보자

    struct WifiImageView: View {
        var body : some View {
            Image(systemName : wiwfiEnable ? "wifi", "wifi.slash")
        }
    }

WifiImageView 하위 뷰는 여전히 wiwfiEnable라는 State property에 접근해야 한다. 

하지만 분리된 하위 뷰의 요소인 image뷰는 이제 메인 뷰의 범위 밖이다. 

다시말해 WifiImageView입장에서 보면 WifiImageView에 있는 wiwfiEnable는 정의되지 않은 변수인 것이다.

이것은 @Binding 프로퍼티 래퍼를 이용하여 해결한다.

    @Binding var wifiEnabled : Bool

전체코드는 아래와 같다.

    struct ContentView: View {
        @State private var userName = ""
        @State private var wifiEnabled = true
        
        var body: some View {
            VStack {
                Toggle(isOn: $wifiEnabled) {
                    Text("Enable Wi-fi")
                }.padding()
                
                TextField("Enter user name", text: $userName).padding()
                
                if userName.isEmpty {
                    Text("이름을 입력해주세요.")
                } else {
                    Text(userName)
                }
                
                WifiImageView(wifiEnabled: $wifiEnabled)
            }.border(Color.black, width: 1.5).padding()
        }
    }
    
    struct WifiImageView: View {
        @Binding var wifiEnabled : Bool

        var body : some View {
            Image(systemName : wifiEnabled ? "wifi" : "wifi.slash")
            .resizable()
            .frame(width: 130, height: 100, alignment: .center)
            .padding()
        }
    }

참고자료

https://huniroom.tistory.com/entry/SwiftUI-state-property





