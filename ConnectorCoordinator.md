# ConnectorCoordinator

SwiftUI와 UIKit간의 브릿지 역할을 수행하는 Coordinator에 대하여 알아보자

@Binding property의 경우 SwiftUI에서 특정 뷰가 나타났을때 세팅해주거나, 버튼을 터치했을떄 토글해준다는 식의 형태로

@State를 설정하면 UIKit에서는 이 값을 ready-only로 읽어들일 수 있었다.

반대로 바인딩 프로퍼티의 입장에서는 UIKit의 변수를 SwiftUI로 전달할 수 없다는 것이다.

이 반대의 개념은 UIKit와 SwiftUI를 혼용해서 쓰다보면 필수적이다. 예를들어 테이블뷰를 UIKit으로 생성했다면 테이블뷰의 컬럼값을 

SwiftUI로 전달할 필요도 생긴다는 것이다.

이때 필요한게 Coordinator다.

요약하면

**@Binding property는 SwiftUI -> UIKit으로 데이터 전달**

**Coordinator는 UIKit -> SwiftUI로 데이터 전달**

Coordinator라고 해서 특별한 것이 아니다. 사실상 delegate의 역할을 하는데 TableViewDelegate같은 것들이 그 것이다.

    struct ContentView: View {
        @State var presented: Bool ✅
        
        var body: some View {
            VStack {
                TableView(presented: $presented) ✅
                    .onAppear(perform: {
                        self.presented = true
                    })
            }
        }
    }
    
    struct TableView: UIViewRepresentable {
        @Binding var presented: Bool ✅
        
        func makeUIView(context: Context) -> some UIView {
            let view = UITextView()
            
            return view
        }
        
        func updateUIView(_ uiView: UIViewType, context: Context) {
            if self.presented { ✅
                
            }
        }
    }

위의 예시는 SwiftUI의 presented라는 바인딩 프로퍼티를 읽어들여서 상태에 따라서 컬럼ㄱ밧을 업데이트 하고자 한다.














### 참고자료 

https://ally10.tistory.com/44?category=887966