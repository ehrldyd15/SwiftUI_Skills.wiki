# UIRepresentable

SwiftUI에서 UIKit을 사용하는 방법에 대하여 알아보자

SwiftUI에서는 UIKit을 SwiftUI에 맞게 wrapping해주는 기능을 제공해 주는데 

UIViewRepresentable 프로토콜이 그 것이다.

ActivityIndicator를 사용해보자

    struct ActivityIndicator: UIViewRepresentable { 
     ❌ // error: Type 'ActivityIndicator' does not conform to protocol 'UIViewRepresentable'
    }

구조체를 추가하면 에러가 발생할건데 프로토콜을 준수하기 위하여 두가지 함수를 추가해 주어야 한다.

    struct ActivityIndicator: UIViewRepresentable {
        func makeUIView(context: Context) -> some UIView {
            ✅ // UIView를 생성하는 메소드로 SwiftUI의 View라이프 사이클 동안 한번만 호출된다.
            ✅ // 여기서 생성한 UIView를 UIViewRepresentable로 래핑하여 SwiftUI의 View가 된다. 
            ✅ // 여기서 원하는 뷰를 생성하고 리턴해주면 된다.
        }
        
        func updateUIView(_ uiView: UIViewType, context: Context) {
            ✅ // SwiftUI View의 state가 바뀔때마다 트리거된다.
            ✅ // 이 메소드 안에서 view의 정보를 업데이트 할 수 있다.
            ✅ // @Ninding기능을 이용해서 SwiftUI view의 상태도 가져올수있다 (단, read only) 
        }
    }

위 메소드의 예제코드를 살펴보자.

    struct ActivityIndicator: UIViewRepresentable {
        @Binding var isAnimating: Bool
        
        func makeUIView(context: Context) -> some UIView {
            let view = UIActivityIndicatorView()
            view.style = .large
            
            return view
        }
        ✅ // 원하는 뷰를 리턴
        
        func updateUIView(_ uiView: UIViewType, context: Context) {
            if isAnimating {
                uiView.startAnimating()
            } else {
                uiView.stopAnimating()
            }
        }
        ✅ // Binding 변수를 이용해서 swfitUI로부터 감지한 상태 변화를 이용하여 Indicator를 start/stopt 시킨다.
    }

이렇게 내부는 UIKit지만 UIRepresentable로 감싼 struct가 생긴다.

    struct ContentView: View {
        @State var isAnimating: Bool = false ✅
        
        var body: some View {
            VStack {
                ActivityIndicator(isAnimating: $isAnimating) ✅

                Button(action: {
                    self.isAnimating = !self.isAnimating
                }, label: {
                    Text("show/hide")
                        .foregroundColor(Color.white)
                })
                .background(Color.black)
            }
        }
    }

위처럼 사용하면 되는데 유의할 점은 @Binding한 변수를 @State로 정의해주어야 한다.

즉, 이 변수는 SwiftUI에서 직접 트리거를 해야한다.

### 참고자료

https://ally10.tistory.com/43?category=887966