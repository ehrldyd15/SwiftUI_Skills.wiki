# TextField, onSubmit, textFieldStyle, @FocusState TextField ViewModifier 개념

## TextField

placeholder와 값을 입력할 수 있는 컴포넌트다.

사용할땐 `@State` 프로퍼티를 하나 두고 이 프로퍼티에 바인딩하여 현재 입력값을 상태에 저장한다.

    struct ContentView: View {
        @State private var username = ""
        
        var body: some View {
            TextField(
                "User name",
                text: $username
            )
        }
    }

![스크린샷 2022-08-02 오전 9 49 28](https://user-images.githubusercontent.com/46097621/182268588-e6b0b322-1d62-4b05-8135-0482216841a6.png)

![스크린샷 2022-08-02 오전 9 49 32](https://user-images.githubusercontent.com/46097621/182268592-bb819faf-11ff-48bc-becc-88a74662bdea.png)

## TextField 활용

### 1. 키보드 타입 .keyboardType(_:)

    struct ContentView: View {
        @State private var username = ""
        
        var body: some View {
            TextField(
                "User name",
                text: $username
            )
            .keyboardType(.numberPad) // ✅
        }
    }
    

### 2. onSubmit

return 키를 눌렀을때 처리

![스크린샷 2022-08-02 오전 9 52 08](https://user-images.githubusercontent.com/46097621/182268770-5ddea5ab-ccd1-40c0-88b6-9238d06343a9.png)

    struct ContentView: View {
      @State private var username = ""
      
      var body: some View {
          TextField(
            "User name",
            text: $username
          )
          .keyboardType(.numberPad)
          .onSubmit { // ✅
            print("user did tap return , \(username)")
          }
      }
    }

### 3. 첫글자를 대문자로 표출 방지

    struct ContentView: View {
        @State private var username = ""
        
        var body: some View {
            TextField(
                "User name",
                text: $username
            )
            .keyboardType(.numberPad)
            .onSubmit {
                print("user did tap return , \(username)")
            }
            .textInputAutocapitalization(.never) // ✅
        }
    }

### 4. 자동 수정 기능 비활성화

    struct ContentView: View {
        @State private var username = ""
        
        var body: some View {
            TextField(
                "User name",
                text: $username
            )
            .keyboardType(.numberPad)
            .onSubmit {
                print("user did tap return , \(username)")
            }
            .disableAutocorrection(true) // ✅
        }
    }

### 5. Rounded 윤곽선

.textFieldStyle에.roundedBorder사용 주입

![스크린샷 2022-08-02 오전 9 56 31](https://user-images.githubusercontent.com/46097621/182269136-34b4bc06-5250-4415-b10c-72031cf5a887.png)

    struct ContentView: View {
        @State private var username = ""
        
        var body: some View {
            TextField(
                "User name",
                text: $username
            )
            .keyboardType(.numberPad)
            .onSubmit {
                print("user did tap return , \(username)")
            }
            .textFieldStyle(.roundedBorder) // ✅
        }
    }

## @FocusState

### 1. iOS 15 부터 가능하다.

### 2. TextField의 포커스를 코드에서 제어할 수 있는 방법

![스크린샷 2022-08-02 오전 9 57 46](https://user-images.githubusercontent.com/46097621/182269251-9574d666-3d2f-414b-b756-6446b9cfc530.png)

예를들어 유저이름, 이메일 입력 화면이 있을 때, 특정 TextField에 입력을 안한 경우, 해당 TextField로 포커스되도록 설정할때 사용한다.

![스크린샷 2022-08-02 오전 9 58 48](https://user-images.githubusercontent.com/46097621/182269389-43b29346-5009-46d9-a148-e58f1cdd13f6.png)

![스크린샷 2022-08-02 오전 9 58 56](https://user-images.githubusercontent.com/46097621/182269395-9f58a2db-0236-4cf8-8ad6-e283df5fc095.png)

email 입력 안하고 Sign in버튼을 누를 경우, 포커스가 email 텍스트 필드로 이동한다.

### 3. `Hashable`을 따르는 enum타입 정의

    // 아래 타입은 hashable을 따르므로, 따로 Hashable 프로토콜을 선언할 필요 x
    enum Field {
      case username
      case email
    }

### 4. `텍스트 필드` 2개와, `@State` 두 개 준비

    struct ContentView: View {
        @State private var username = ""
        @State private var email = ""
        
        var body: some View {
            VStack {
                TextField(
                    "User name",
                    text: $username
                )
                
                TextField(
                    "Email",
                    text: $email
                )
                
                Button("Sign in") {
                    if username.isEmpty {
                        print("focus to username field")
                    } else if email.isEmpty {
                        print("focus to email field")
                    } else {
                        print("Complete Input and sign in...")
                    }
                }
            }
        }
    }

### 5. focus 상태를 기록하고 있는 `@FocusState`를 붙여서 프로퍼티 선언

    @FocusState private var focusField: Field?

### 6. 각 TextField에 바인딩

바인딩의 의미는 양방향을 의미 (한쪽 값이 바뀌면 다른 쪽에 값 전달)

`.focused(_:equals:)`를 사용하여 구현한다.

    var body: some View {
        VStack {
            TextField(
                "User name",
                text: $username
            )
            .focused($focusField, equals: .username) // ✅
            
            TextField(
                "Email",
                text: $email
            )
            .focused($focusField, equals: .email) // ✅
            
            Button("Sign in") {
                
                ...

### 7. 버튼이 눌릴때, `focusField`값을 바꾸면 자동으로 포커스도 이동

                Button("Sign in") {
                    if username.isEmpty {
                        focusField = .username // ✅
                    } else if email.isEmpty {
                        focusField = .email // ✅
                    } else {
                        print("Complete Input and sign in...")
                    }
                }

## 키보드 숨기기

### 1. View에서 self로 손쉽게 쓸 수 있도록 extension 정의

    extension View {
        func hideKeyboard() {
            UIApplication.shared.sendAction(#selector(UIResponder.resignFirstResponder), to: nil, from: nil, for: nil)
        }
    }

### 2. Button이 눌리고 텍스트 필드가 다 채워져 있는 경우, hideKeybaord() 호출하여 키보드 숨기기 실행

    Button("Sign in") {
        if username.isEmpty {
            focusField = .username
        } else if email.isEmpty {
            focusField = .email
        } else {
            hideKeyboard() // ✅
            print("Complete Input and sign in...")
        }
    }

### 3. 버튼 뿐만이 아닌 빈 곳을 탭해도 키보드가 내려가게 하고싶은 경우

VStack의 크기는 내부 contents의 크기만큼 늘어나 있으므로, VStack을 먼저 화면에 꽉차게 정의

    VStack {
        ...
    }
    .frame(maxWidth: .infinity, maxHeight: .infinity) // ✅

### 4. .onTapGesture 를 통해 탭 이벤트 처리

    VStack {
        ...
    }
    .frame(maxWidth: .infinity, maxHeight: .infinity) // ✅

### 참고자료

https://ios-development.tistory.com/1067?category=1068117