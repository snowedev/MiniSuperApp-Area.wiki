# 들어가며

우리가 알고 있는 아키텍쳐인 MVC, MVP, MVVM, VIPER 그리고 RIBs 등은 모두 저마다 다른 아키텍쳐의 단점을 보완하고자 발전해왔다.

대표적으로 MVC는  Massive View Controller 라고 불릴만큼 프로젝트의 규모가 커질수록 뷰컨이 하는 일이 너무 많아져서, 테스트 및 유지보수의 관점에서 좋지 못한 아키텍쳐였다. 그래서 사람들이 많이 사용하는 MVVM은 그럼 Massvie ViewController의 사례에서 완전히 벗어났을까?

그렇지 않다. MVVM도 ViewModel이 하는 일이 많아지면 Massive ViewModel이 될 수 있다. 모든 아키텍쳐는  Massive 해질 수 있다.

* MVC : Massive ViewController
* MVVM: Massive ViewModel
* RIBs: Massive Interactor

우리가 어떤 아키텍쳐를 택하던 `Composition`을 연습하고 활용하지 않는다면 Massvie ~ 시리즈가 계속해서 늘어날 것이다. 



# Composition(합성, 조립)의 필요성

> A way to combine objects and data types into more complex ones

우리는 Massive에서 벗어나기 위해 객체를 작게 쪼개고 로직을 분산시킬 필요가있다. 작은 객체로 이루어진 코드는 재사용성, 유지보수성이 좋고, 테스트에 용이하기 때문이다.

또한, 상속 대신 객체를 선호하는 편이 좋다. 상속은 강한 결합의 형태라서 만약 원치 않는 것 까지 상속받게 되는 경우 이를 피하기 위해 Super를 호출하지 않거나 override 메서드의 바디를 비워두거나 하게 되는데, **이는 리스코프 원칙을 위배하는 일이 된다.**

예를 들어 , UIView를 상속하고 있는 많은 컴포넌트들은 frame 프로퍼티를 잘 사용한다. 하지만 UISwitch의 경우에는 UIView를 상속하고 있음에도불구하고, frame을 통해 사이즈를 적용해도 원하는대로 적용되지 않는 것을 경험해보았을 것이다. 실제로 UISwitch 내부를 살펴보면 아래의 주석을 볼 수 있다.

<img width="634" alt="image" src="https://user-images.githubusercontent.com/42789819/156729131-95a7ae55-7395-4660-b091-667dae61c0df.png">

이런식으로 상속에 대한 당연한 결과들이 어느 한 곳에서 적용되지 않는 경험을 지속적으로 하게 되면 그 상속에 대한 결과값에 혼선이 생길 수 있다. 그래서 상속을 많이 사용한다면 요구사항에 유연하게 대처할 수 없다.

앞으로 점점 많이 사용 될 SwiftUI의 View들은 value타입인데(value타입에는 대표적으로 Struct가 있다.), 이들은 상속을 할 수 없기 때문에 이를 확장하기 위해서는 Composition을 활용해야한다.

### 상속(화이트박스)

<img width= 60% src="https://user-images.githubusercontent.com/42789819/156726817-e5d65102-caba-4eda-9786-51c0d80e3674.png">  

* B에서 A의 setup을 부르고 B 내부 레이아웃을 잡는 형식이다. 이는 A와 굉장히 끈끈하게 엮여있기에 나중에 유지보수 관점에서 좋지 않다. 
* B는 A의 모든 것을 알고있다.(화이트박스)


### Composition(블랙박스)

<img width= 60% src="https://user-images.githubusercontent.com/42789819/156726870-272cbf47-0627-4ddf-8b82-7ba70dba4f5a.png">

* 조립의 역할만 하는 C가 새롭게 생겨나고, 그 결과 A와 B의 의존성을 분리할 수 있다.  
* A와 B는 서로의 존재를 모른다(블랙박스)



# iOS 프레임워크에서 Composi pattern 활용 예

`UIView `

* 여러개의 subview를 가질 수 있고 그렇다고 하더라도 하나의 UIView처럼 같이 움직이고 속성도 같이 적용받는다

`NavigationController, TabBarController`

* 화면에 어떤 UI를 표시하기보다 Child VC를 가지고 관리하는 역할을 한다.
* 하지만 이를 사용할 때 상속을 전혀 사용하지 않는다.

## map, flatMap을 활용해서 함수를 Composition하는 방법

map 함수는 Sequence(array), Optional, Result, Publisher 모두 사용가능하다.

```swift
let result = [1,2,3].map { $0 + 1 } // [2,3,4]
let result2 = [1,2,3].map { $0 + 1 }.map { "만 \($0) 살"} // ["만 2 살","만 3 살","만 4 살 "]

let num: Int? = 1
let result3 = num.map { $0 + 1} // Optional(2)

let num: Int? = nil
let result4 = num.map { $0 + 1} // nil

let myResult: Result<Int, Error> = .success(2)
let result5 = myResult.map { $0 + 1 } // success(3)

```

### 공통점

#### 첫 번째, 4가지 (타입/프로토콜) 모두 generic 타입

* `Optional`: Wraped라는 Generic Type을 가짐.  
    <img width=50% src="https://user-images.githubusercontent.com/42789819/156874231-34b98409-8f7b-48b9-afdd-2ff0c7f6b932.png">

* `Sequece`: Sequence는 protocol이지만 associatedtype으로 Element라는 Generic Type을 가짐  
    <img width=55% alt="image" src="https://user-images.githubusercontent.com/42789819/156874329-46a3719a-077a-49b3-9095-e3647701f5b9.png"> <img width=34% alt="image" src="https://user-images.githubusercontent.com/42789819/156874289-7e2d6ef6-b383-482f-860a-24cd17847309.png">


* `Result`: Success, Failure라는 Generic Type을 가짐  
    <img width=50% alt="image" src="https://user-images.githubusercontent.com/42789819/156874680-ced46c3a-8741-4874-8677-963a64b2487d.png">


* `Publisher`: Publisher도 Protocol이지만 associatedType으로 Output이라는  Generic Type을 가짐  
    <img width=49% alt="image" src="https://user-images.githubusercontent.com/42789819/156874364-e2e3e7bc-e8f5-4489-9f22-cd791728526a.png"> <img width=49% src="https://user-images.githubusercontent.com/42789819/156874373-8d5d4bcb-d94e-4437-9290-175acb88fdc6.png">



#### 두 번째, 4가지 map 모두 transform이라는 함수를 인자로 받는다

* `Optional`

  <img width=60% alt="image" src="https://user-images.githubusercontent.com/42789819/156874450-97f764e6-79b3-4745-a2fe-545c252c7a86.png">

* `Sequence`

  <img width=60% alt="image" src="https://user-images.githubusercontent.com/42789819/156874468-9d23b60c-319b-428a-947d-6b2363ee6251.png">

* `Result`

  <img width=60% alt="image" src="https://user-images.githubusercontent.com/42789819/156874483-812c6627-cc10-46e7-83c0-15a2557bd3ef.png">

* `Publisher`

  <img width=60% alt="image" src="https://user-images.githubusercontent.com/42789819/156874489-807e84a3-a385-4af6-88d1-c7bdddd69e1a.png">


### 그래서 하고자 하는 말은

transform 함수의 역할은 `A를 B로 만들어주는 것`, 수식으로 나타내면 ` F<A> - (map-transfrom) -> F<B>`으로 표현된다. 따라서 우리는  `A를 B로 만들어주는` transform 함수만 잘 만들어두면 여러 곳에서 같은 역할을 하는 함수를 구현할 수 있다.


### 그럼 `flatMap`은 언제 사용할까?

기존에 쓰던 map은 Optional의 경우 `Optional<A> - (map) - Optional<B>`의 역할을 해주고 있었다.  
그런데 Int의 이니셜라이저는 Failable하기 때문에 transform함수가 `A -> Optional(B)`의 역할을 한다.  
때문에 map을 돌리면 `Optional<A> - (map) -> Optional<Optional<B>>` 의 결과가 나온다.
  
```swift
let ageString: String? = "10"
let result6 = ageString.map { Int($0) }

if let x = ageString.map(Int.init), let y = x {
  print(y)
}
// 방법1. 위처럼 if let을 두번 해주어야 10.

if case let .some(.some(x)) = ageString.map(Int.init) {
  print(x)
}
// 방법2

if case let x?? = ageString.map(Int.init) {
  print(x)
}
// 방법3
```

이럴 때 `flatMap`을 사용한다. transform함수가 `A- > Optional<B>` 가 되는건 동일하지만, `Optional<A> - (flatMap) -> Optional<B>`의 결과가 나온다.

```swift
let result6 = ageString.flatMap(Int.init)
```

이렇듯 map과 map, flatMap을 사용하면 굉장히 작은 함수들을 Composition을 해서 더 복잡한 작업을 파이프라인처럼 구성할 수 있게 된다.

```swift
// MARK: 우리가 JSON데이터를 디코딩해서 뷰에 뿌리는 과정 
struct MyModel: Decodable {
  let name: String
}

if let data = UserDefault.standard.data(forKey: "my_data_key") {
  if let model = try? JSONDecoder().decode(MyModel.self, from: data) {
    let welcomeMessage = "Hello \(model.name)"
    myLabel.text = welcomMessage
  }
}

// MARK: 우리가 JSON데이터를 디코딩해서 뷰에 뿌리는 과정-map, flatMap활용
let welcomeMessage = UserDefaults.standard.data(forKey: "my_data_key")
.flatMap { try? JSONDecoder().decode(MyModel.self, from: $0)}
.map(\.name)
.map { "Hello \($0)" }

myLabel.text = welcomeMessage
```

# 모듈화의 중요성

<img width=34% alt="image" src="https://user-images.githubusercontent.com/42789819/156727039-38c54862-1fe5-411c-b2c8-8eafbfd5228c.png"> <img width=55% alt="image" src="https://user-images.githubusercontent.com/42789819/156727068-b8f74a4e-d2b5-456d-a8b4-1b845b4670d7.png">

왼쪽처럼 택시호출 모듈 하나만 존재한다면 해당 모듈이 하는 일이 너무 많아진다. 하지만 이것을 여러 독립적인 모듈로 나누면 오른쪽처럼 복잡한 참조관계를 해소할 수 있다. 각 모듈이 자신의 UI만 가지고 모듈자체를 조립하는 방식으로 구성한다면 훨씬 참조관계가 직선적이며 재사용성도 좋아질것이다.

## Composition을 염두하고 만든 아키텍쳐
대표적으로 Redux, RIBs가 있다. 두 아키텍쳐 모두 자칫하면 Massive가 될 수 있는 점을 고려하여 만들어져있다.

그 중에서도 RIBs는 Interactor, Router기반의 아키텍쳐인 VIPER의 발전형 아키텍쳐인데, `Builder`, `Router`, `Interactor`, `Presenter`, `View`가 모여 하나의 Riblet을 이룬다.

<img width=100% alt="image" src="https://user-images.githubusercontent.com/42789819/156727197-e92ee3ab-f5d9-4633-931b-9f8dee726495.png">

하나의 Riblet은 여러개의 자식 Riblet을 가질 수 있기 떄문에 Composititon에 최적화되어있으며 다음과 같은 트리 구조로 나타낼 수 있다.

<img width=100% alt="image" src="https://user-images.githubusercontent.com/42789819/156727262-2e835bf1-44c2-449a-909b-f196e88cce36.png">


아키텍쳐에서 컴포지션이 중요한 이유는 앱은 처음에 작게 시작하지만 점점 코드가 많아지고 규모도 커진다. 컴포지션이 가능한 아키텍쳐는 앱이 아무리 커지고 복잡해져도 깊이 들어가보면 결국엔 이해하기 쉬운 작은 요소들로 분해가 된다. 그렇기 떄문에 코드를 이해하기도 찾기도 쉽다. 너무 많은 일을 하는 객체 없이도 복잡한 뷰와 객체를 만들 수 있게 된다.

