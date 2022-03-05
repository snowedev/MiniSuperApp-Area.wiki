<img width="425" alt="image" src="https://user-images.githubusercontent.com/42789819/156727039-38c54862-1fe5-411c-b2c8-8eafbfd5228c.png">

이걸 여러 독립적인 모듈로 나누면 복잡한 참조관계를 해소할 수 있다.

<img width="695" alt="image" src="https://user-images.githubusercontent.com/42789819/156727068-b8f74a4e-d2b5-456d-a8b4-1b845b4670d7.png">



Compositon을 염두하고 만든 아키텍쳐

Redux, **RIBs**

<img width="748" alt="image" src="https://user-images.githubusercontent.com/42789819/156727197-e92ee3ab-f5d9-4633-931b-9f8dee726495.png">

( Builder, Router, Interactor, Presenter, View ) -> One Riblet

하나의  Riblet은 여러개의 Riblet을 가질 수 있게 된다.

RIB Tree

<img width="516" alt="image" src="https://user-images.githubusercontent.com/42789819/156727262-2e835bf1-44c2-449a-909b-f196e88cce36.png">

<img width="691" alt="image" src="https://user-images.githubusercontent.com/42789819/156727369-29ec2b02-3bf1-46f4-b670-13ccacfb91bd.png">

<img width="655" alt="image" src="https://user-images.githubusercontent.com/42789819/156727441-b2b6213d-b478-4c65-86a4-066733f8204f.png">



---



Builder는 Riblet객체들을 생성하는 역할을 한다.

ex) AppHomeBuilder는 AppHomeRiblet을 생성

- build메서드에서 Riblet에 필요한 객체들을 생성하고(component로) Router를 Return한다.
  - Router를 Return하는데 이건 부모 Riblet의 build메서드에서 자식 Riblet을 붙일 때 쓰인다.
  - Riblet의 Component는 RIblet이 필요한 객체들을 담는 바구니(자식들이 필요한것도 담는다)

- Interactor는 비즈니스 로직을 담당하는 두뇌
  - 모든 로직의 시작점
  - interactor에서  View의 update를 지시하고싶다면 presenter를 이용(presenter protocol을 통해)

- router는 Riblet간의 이동을 담당하는 역할
  - 자식 Riblet을 뗐다 붙였다
  - router는 routing프로토콜을 준수하고 있고 routing프로토콜에서 구현되어야 하는 메서드들은 interactor에서 정의한다.
  - 자식 Riblet을 붙일 때 자식 Riblet build메서드를 호출해야하고 이때 Listener를 넘겨주어야 하는데 자식 Riblet의 Listener는 비즈니스 로직을 담당하는  interactor가 된다.
- AppHomeListener
  - AppHomeRiblet이 부모 Riblet에게 이벤트를 전달할때 쓰임

부모 Riblet은 자식 Riblet들을 받아서 두가지 작업을 한다.

* 자식 Riblet의 build메서드를 호출해서 Router를 건네받고
* Router에서 viewControllerable을 호출해서 attach를 한다.
  * viewControllerable은 ViewController를 감싼형태로 UIKit을 import하지 않을 수 있다는 장점이 있다. 이를 통해 얻을 수 있는 효과는 2부에서 게속..

* 변동이 많은 데이터 여러 곳에서 쓰이는 데이터는 Stream으로 관리하면 좋다.
  * 잔액이 궁금한 객체는 해당 Stream을 subscribe해서 데이터의 변화가 일어날때마다 업데이트되어 좋다
  * 부모 -> 자식 방향의 데이터 전달에는 부모가 여러 자식을 가질 수 있기 때문에 Stream이 유리하다. 반대로 자식 -> 부모 방향에서 자식은 하나의 부모만을 가지기 때문에 delegate가 더 낫다.

![image-20220206125558405](/Users/ws/Library/Application Support/typora-user-images/image-20220206125558405.png)