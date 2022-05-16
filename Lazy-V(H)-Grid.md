# Lazy V(H) Grid

## Lazy V(H) Grid

### List와 Grid의 차이

<img width="397" alt="스크린샷 2022-05-16 오전 9 43 05" src="https://user-images.githubusercontent.com/46097621/168502127-80e54b6a-d080-4801-aced-f2f562d78bc0.png">

 - List는 일반적으로 Vertical Direction으로 목록을 나타낸다. 가장 많이 사용한다.

 - Grid는 Horizontal Dirention으로 사진을 배열하여 화면을 구성하기 좋다. Instargram, Pinterest, Netflix가 이러한 경우

## LazyVGrid

<img width="479" alt="스크린샷 2022-05-16 오전 9 47 12" src="https://user-images.githubusercontent.com/46097621/168502336-f8175b4b-33c8-4264-8add-70b237de1070.png">

LazyVGrid는 columns를 사용하여 반드시 GridItem이라는 매개변수를 같은 변수를 생성해줘야 한다.

    struct ContentView: View {
        //목록을 1부터 1000까지 만듬
        let data = Array(1...1000).map { "목록 \($0)"}
        
        //화면을 그리드형식으로 꽉채워줌
        let columns = [
            GridItem(.adaptive(minimum: 100))
        ]
        
        var body: some View {
        
        }
    }

GridItem(.adaptive(minimum: ) 레이아웃의 최소 사이즈를 100으로 일단 정해서 화면을 그리드 형식으로 꽉 차게 만든다. 

이제 ScrollView로 화면을 구성해주도록 한다. 

이 단계에서 알아야 할 것은 LazyVGrid이다. LazyVGrid를 작성해보면 어떻게 사용해야 할지 아래와 같이 나온다.

<img width="563" alt="스크린샷 2022-05-16 오전 9 54 30" src="https://user-images.githubusercontent.com/46097621/168502778-76ef81be-2c11-49ff-9d7b-2953534feeac.png">

    var body: some View {
        ScrollView {
            LazyVGrid(columns: columns, spacing: 20) {
                ForEach(data, id: \.self) {i in
                    Text(i)
                }
            }
            .padding(.horizontal)
        }
    }

<img width="481" alt="스크린샷 2022-05-16 오전 9 56 52" src="https://user-images.githubusercontent.com/46097621/168502890-4a5ab071-4057-413a-be2d-3d7e46ccec4f.png">

만약 목록 위에 사진이나 도형을 추가하려면 VStack을 이용한다.

    ScrollView {
        LazyVGrid(columns: columns,  spacing: 20) {
            ForEach(data, id: \.self) {i in
             //VStack으로 도형추가
               VStack {
                    Capsule()
                        .fill(Color.yellow)
                        .frame(height: 50)
                    Text(i)
                        .foregroundColor(.secondary)
                }
            }
        }
        .padding(.horizontal)
    }

<img width="465" alt="스크린샷 2022-05-16 오전 9 59 13" src="https://user-images.githubusercontent.com/46097621/168503034-7c10a543-4b31-4817-8028-82f64611eb70.png">

만약 '목록1' 부분을 한줄로 꽉 채우고 싶다면?

위에서는 'let columns = [ GridItem(.adaptive(minimum: 100))' 최소 레이아웃 사이즈를 100으로 설정했다. 

이 부분을 수정하려면 .adaptive()를 삭제하고 .flexibel() 확장자를 사용한다.

<img width="430" alt="스크린샷 2022-05-16 오전 10 01 04" src="https://user-images.githubusercontent.com/46097621/168503146-51ea2699-4017-4ae6-818d-bce85da85dad.png">

flexible의 최소값과 최대값을 할당해줘도 되지만, 두가지 모두 쓰지 않으면 자동으로 화면을 꽊 채운다.

이렇게 하면 아이패드 또는 아이폰 미니를 사용해도 꽉찬 화면을 볼 수 있다.

    let columns = [
        GridItem(.flexible())
    ]

<img width="448" alt="스크린샷 2022-05-16 오전 10 03 06" src="https://user-images.githubusercontent.com/46097621/168503235-40ae330c-0fbb-4a18-ac76-0cccfb3d2d9b.png"> 

만약 Layout쪽에 GridItem을 추가해보면?

    let columns = [
      //추가 하면 할수록 화면에 보여지는 개수가 변함
        GridItem(.flexible()),
        GridItem(.flexible()),
        GridItem(.flexible()),
        GridItem(.flexible())
    ]

<img width="1029" alt="스크린샷 2022-05-16 오전 10 05 06" src="https://user-images.githubusercontent.com/46097621/168503339-d547815a-bc83-414b-8a92-3e5e9d3cdc7f.png">

화면의 여백이 너무 작다면 최대값을 주면 된다.

    let columns = [
        GridItem(.flexible(maximum: 80)),
        GridItem(.flexible(maximum: 80))
    ]

<img width="398" alt="스크린샷 2022-05-16 오전 10 08 56" src="https://user-images.githubusercontent.com/46097621/168503544-9d9539f1-3a58-4063-9ac0-cafba1c0f945.png">

    import SwiftUI
     
    struct ContentView: View {
        let columns: [GridItem] = [
            GridItem(.fixed(50), spacing: nil, alignment: nil),
            GridItem(.fixed(50), spacing: nil, alignment: nil),
            GridItem(.fixed(50), spacing: nil, alignment: nil),
            GridItem(.fixed(50), spacing: nil, alignment: nil),
            GridItem(.fixed(50), spacing: nil, alignment: nil)
        ]

        var body: some View {
            LazyVGrid(columns: columns) {
                ForEach(0..<50) { index in
                    Rectangle()
                        .frame(height: 50)
                }
            }
        }
    }

<img width="185" alt="스크린샷 2022-05-16 오전 10 11 05" src="https://user-images.githubusercontent.com/46097621/168503683-f95366b5-0822-429d-a8aa-8d07203a01d2.png">

### 고급 예제

LazyGrid의 인스펙터를 확인해보면 아래와 코드를 확인할 수 있다.

<img width="971" alt="스크린샷 2022-05-16 오전 10 12 55" src="https://user-images.githubusercontent.com/46097621/168503794-6f24939c-e47e-4640-9995-1957896c8a48.png">

이 인스펙터를 사용해보자. 우선 columns라는 변수를 만들어주고 할당한다.

    let columns: [GridItem] = [
        GridItem(.flexible(), spacing: nil, alignment: nil),
        GridItem(.flexible(), spacing: nil, alignment: nil),
        GridItem(.flexible(), spacing: nil, alignment: nil)
    ]

GridItem에 flexible()를 넣어 화면에 꽉 차게 한다.

    import SwiftUI
     
    struct ContentView: View {
        let columns: [GridItem] = [
            GridItem(.flexible(), spacing: nil, alignment: nil),
            GridItem(.flexible(), spacing: nil, alignment: nil),
            GridItem(.flexible(), spacing: nil, alignment: nil)
        ]
        
        var body: some View {
            ScrollView {
                LazyVGrid(
                    columns: columns,
                    alignment: .center,
                    spacing: nil,
                    pinnedViews: [],
                    content: {
                        ForEach(0..<50) { index in
                            RoundedRectangle(cornerRadius: 10)
                                .fill(Color.blue)
                                .frame(height: 150)
                        }
                    })
            }
        }
    }

body의 LazyVGrid spacing을 수정해가면서 간격 조절해보도록 하자.

<img width="1031" alt="스크린샷 2022-05-16 오전 10 17 40" src="https://user-images.githubusercontent.com/46097621/168504131-554e4c9d-1e59-4eb0-a23b-68be5079bb05.png">

<img width="1032" alt="스크린샷 2022-05-16 오전 10 18 00" src="https://user-images.githubusercontent.com/46097621/168504147-1c75f7b4-77c2-4149-af90-e0cf0cbc5483.png">

Section도 추가해 보자.

    ScrollView {
        LazyVGrid(
            columns: columns,
            alignment: .center,
            spacing: 6,
            pinnedViews: [],
            content: {
                Section(header:
                            Text("첫 번째 섹션")
                            .font(.title)
                            .foregroundColor(.white)
                            .frame(maxWidth: .infinity)
                            .background(Color.accentColor)
                ) {
                    ForEach(0..<10) { index in
                        RoundedRectangle(cornerRadius: 10)
                            .fill(Color.white)
                            .shadow(radius: 10)
                            .frame(height: 150)
                            .padding(5)
                    }
                }
                
                Section(header:
                            Text("두 번째 섹션")
                            .font(.title)
                            .foregroundColor(.white)
                            .frame(maxWidth: .infinity)
                            .background(Color.accentColor)
                        
                ) {
                    ForEach(0..<10) { index in
                        RoundedRectangle(cornerRadius: 10)
                            .fill(Color("Peach"))
                            .frame(height: 150)
                            .padding(5)
                    }
                }
            })
    }

<img width="274" alt="스크린샷 2022-05-16 오전 10 23 08" src="https://user-images.githubusercontent.com/46097621/168504478-df44038a-5a51-4881-b428-2307490db247.png">

## LazyHGrid

위에서는 LazyVGrid를 사용했다면 가로로 스크롤을 배치하고 싶을 땐 LazyHGrid를 사용해야 한다.

위에서 썼던 코드를 수정하여 사용하도록 하자. 

수정해야 할 부분은 ScrollView와 LazyVGrid쪽이다.

LazyVGrid에서 사용됐던 columns이 rows로 바뀐 것을 확인할 수 있다.

<img width="554" alt="스크린샷 2022-05-16 오전 10 31 12" src="https://user-images.githubusercontent.com/46097621/168504988-0b4a25b2-0b53-4f0a-9019-80daae60c35d.png">

    struct ContentView: View {
        //목록을 1부터 1000까지 만듬
        let data = Array(1...1000).map { "목록 \($0)"}
        //화면을 그리드형식으로 꽉채워줌
        let layout = [
            GridItem(.flexible(maximum: 80)),
            GridItem(.flexible(maximum: 80)),
            GridItem(.flexible(maximum: 80)),
            GridItem(.flexible(maximum: 80))
        ]
        
        var body: some View {
         //스크롤뷰를 horizontal로 수정
            ScrollView(.horizontal) {
              //LazyVGrid에서 LazyHGrid로 수정
                LazyHGrid(rows:layout, spacing: 20) {
                    ForEach(data, id: \.self) {i in
                        VStack {
                            Capsule()
                                .fill(Color.yellow)
                                .frame(height: 30)
                            Text(i)
                                .foregroundColor(.secondary)
                        }
                    }
                }
                .padding(.horizontal)
            }

<img width="425" alt="스크린샷 2022-05-16 오전 10 33 15" src="https://user-images.githubusercontent.com/46097621/168505149-866f6780-83dd-4ba8-9894-c2e56aa70113.png">

위와 동일한 결과값에 동일한 코드

    import SwiftUI
     
    struct ContentView: View {
        //화면을 그리드형식으로 꽉채워줌
        let layout = [
            GridItem(.flexible(maximum: 80)),
            GridItem(.flexible(maximum: 80)),
            GridItem(.flexible(maximum: 80)),
            GridItem(.flexible(maximum: 80))
        ]
        
        var body: some View {
            ScrollView(.horizontal) {
                LazyHGrid(rows:layout, spacing: 20) {
                    ForEach(0...1000, id: \.self) { i in
                        VStack {
                            Capsule()
                                .fill(Color.yellow)
                                .frame(height: 30)
                            Text("목록 \(i)")
                                .foregroundColor(.secondary)
                        }
                    }
                }
                .padding(.horizontal)
            }
        }
    }

### 자료출처 

https://seons-dev.tistory.com/58
