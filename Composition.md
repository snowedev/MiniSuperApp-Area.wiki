# 들어가며

우리가 알고 있는 아키텍쳐인 MVC, MVP, MVVM, VIPER 그리고 RIBs 등은 모두 저마다 다른 아키텍쳐의 단점을 보완하고자 발전해왔다.

대표적으로 MVC는  Massive View Controller 라고 불릴만큼 프로젝트의 규모가 커질수록 뷰컨이 하는 일이 너무 많아져서, 테스트 및 유지보수의 관점에서 좋지 못한 아키텍쳐였다. 그래서 사람들이 많이 사용하는 MVVM은 그럼 Massvie ViewController의 사례에서 완전히 벗어났을까?

그렇지 않다. MVVM도 ViewModel이 하는 일이 많아지면 Massive ViewModel이 될 수 있다. 모든 아키텍쳐는  Massive 해질 수 있다. 아래처럼..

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

### `상속(화이트박스)`

* B에서 A의 setup을 부르고 B 내부 레이아웃을 잡는 형식이다. 이는 A와 굉장히 끈끈하게 엮여있기에 나중에 유지보수 관점에서 좋지 않다. 
* B는 A의 모든 것을 알고있다.(화이트박스)

<img width="696" src="https://user-images.githubusercontent.com/42789819/156726817-e5d65102-caba-4eda-9786-51c0d80e3674.png">


### `Composition(블랙박스)`

* 조립의 역할만 하는 C가 새롭게 생겨나고, 그 결과 A와 B의 의존성을 분리할 수 있다.  
* A와 B는 서로의 존재를 모른다(블랙박스)

<img width="688" src="https://user-images.githubusercontent.com/42789819/156726870-272cbf47-0627-4ddf-8b82-7ba70dba4f5a.png">



# iOS 프레임워크에서 컴포지션의 활용 예(Composi pattern)

`UIView `

* 여러개의 subview를 가질 수 있고 그렇다고 하더라도 하나의 UIView처럼 같이 움직이고 속성도 같이 적용받는다

`NavigationController, TabBarController`

* 화면에 어떤 UI를 표시하기보다 Child VC를 가지고 관리하는 역할을 한다.
* 하지만 이를 사용할 때 상속을 전혀 사용하지 않는다.