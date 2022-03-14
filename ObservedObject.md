# ObservedObject

## 특징

 1. 더 복잡한 프로퍼티(여러 프로퍼티나 메소드가 있거나, 여러  view에서 공유할 수 있는 커스텀타입이 있는 경우) 대신 @ObservedObject를 사용한다.
 2. String이나 integer같은 간단한 로컬 프로퍼티 대신 외부 참조 타입을 사용한다는 점을 제외하면 @State와 유사하다.
 3. @ObservedObject와 함꼐 사용하는 타입은 ObservavleObject프로토콜을 따라야 함.
 4. ObservedObject가 데이터가 변경되었음을 view에 알리는 방법은 여러가지가 있지만 가장 쉬운 방법은 @Published프로퍼티 래퍼를 사용한다.

## 전체코드 

    class UserProgress: ObservableObject {
        @Published var score = 0
    }

    struct InnerView: View {
        @ObservedObject var progress: UserProgress
        
        var body: some View {
            Button("Increase Score") {
                progress.score += 1
            }
        }
    }

    struct ContentView: View {
        @StateObject var progress = UserProgress()
        
        var body: some View {
            VStack {
                Text("Your score is \(progress.score)")
                InnerView(progress: progress)
            }
        }
    }

위와같이 UserProgress의 score앞에 @Published가 붙었기 때문에 score가 변경되면 view를 리로드하게 된다.

참고로 UserProgress가 class인 이유는 ObservableObject가 class-bound프로토콜이기 때문이다.