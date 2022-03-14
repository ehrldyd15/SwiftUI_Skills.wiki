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






















