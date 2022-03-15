# ForEach

일반적으로 ForEach를 사용하여 SwiftUI에서 View를 반복할 수 있다.

SwiftUI의 ForEach는 Struct구조 이므로 보기 본문에서 직접 반환할 수 있다.

항목 배열을 제공하고, 각 항목을 고유하게 식별하여 값이 변경될 때 업데이트 하는 방법을 알 수 있다.

또한, 루프의 각 항목에 대한 뷰를 생성하기 위해 실행할 클로저를 전달한다.

아래는 1부터 10까지 row값이 화면에 노출되도록 하는 코드

    Form {
        ForEach(1..<10) { number in
            Text("Row \(number)")
        }
    }

위 코드보다 간단하게 사용하려면 

    Form {
        ForEach(1..<100) {
            Text("Row \($0)")
        }
    }

이렇게 사용 가능하다.

# 배열의 각 요소를 고유하게 식별

id: \.self부분은 SwiftUI가 배열의 각 요소를 고유하게 식별할 수 있도록 하기 위해 필요하다.

즉, 항목을 추가하거나 제거하면 SwiftUI가 정확히 어떤 요소를 알고 있는지 확인할 수 있다.

이 접근 방식을 사용하여 모든 유형의 루프를 만들 수 있다.

예제를 살펴보자

    struct ContentView: View {
        @State var arr1: [String] = ["하나", "둘", "셋"]
        @State var arr2: [String] = ["넷", "다섯", "여섯"]
        
        var body: some View {
            List {
                Section(header: Text("first section")) {
                    ForEach(arr1, id: \.self) { s in
                        Text(s)
                    }
                }.textCase(nil) //대문자를 사용자가 지정한 텍스트로 보여줌
                
                Section(header: Text("second section")) {
                    ForEach(arr2, id: \.self) { s in
                        Text(s)
                    }
                }.textCase(nil) //대문자를 사용자가 지정한 텍스트로 보여줌
            }
        }
    }

클로저의 반환값 s를 활용한다.

    struct ContentView: View {
        let people = ["하나", "둘", "셋", "넷"]
        
        var body: some View {
            List {
                Section(header: Text("숫자")) {
                    ForEach(people, id: \.self) {
                        Text($0)
                    }
                }
            }
        }
    }

$0을 변수값으로 사용할 수 있다.

    struct ContentView: View {
        let people: [String] = ["하나", "둘", "셋"]
        
        var body: some View {
            VStack {
                List {
                    Section(header: Text("숫자")) {
                        ForEach(people.indices) { index in 
                            Text("\(people[index])")
                        }
                    }
                }
            }
        }
    }

indices를 활용할 수 있다.

indices란? 컬렉션을 오름차순으로 구독하는데 유용한 인덱스다.

    struct ContentView: View {
        let colors: [Color] = [.red, .green, .blue]
        
        var body: some View {
            VStack {
                ForEach(colors, id: \.self) { color in
                    Text(color.description.capitalized)
                        .font(.title)
                        .foregroundColor(Color.white)
                        .padding(30)
                    //background에 ForEach에서 color in 해놓은것을 할당해준다
                        .background(color)
                        .clipShape(Capsule())
                        .overlay(Capsule().stroke(Color.black, lineWidth: 1))
                }
            }
        }
    }

세가지 색상의 배열을 생성하고, 모든 색상을 반복하며, 각 색상 이름과 생상 값을 사용하여 텍스트뷰를 생성한다.

**자료출처**

https://seons-dev.tistory.com/33


