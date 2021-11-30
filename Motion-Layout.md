> 그물잠🐟 은 기술적인 도전으로 모션 레이아웃을 적용해봤습니다!
> 

### 🤷‍♂️ Why MotionLayout?

- 기존 애니메이션은 java / kotlin 코드로 구현하는 반면에, 모션 레이아웃을 사용하면 애니메이션을 xml상에 선언적으로 구현할 수 있다.
- 모션을 트리거하는 동작 또한 xml 상에서 모두 나타낼 수 있다.
- 코드상에서 애니메이션을 구현하는 것보다 훨씬 간단하게 애니메이션 구현이 가능하다.
- 기존의 애니메이션 방식과 레이아웃을 표현하는 방식과 달라서 학습이 필요하지만, ConstraintLayout 기반이기 때문에 적용하는데 큰 무리는 없다.

### 🤷‍♂️ MotionLayout?

<p align="center"><img src="https://user-images.githubusercontent.com/38002959/144005347-83899300-444b-4294-8e1d-c3904a3d6de1.png" widht="600px"></p>

- ConstraintLayout 을 MotionLayout 으로 변환할 수 있고, MotionScene에 모션에 대한 정보를 담는다.
- 두개 이상의 ConstraintSet을 생성하고, 이들 사이의 Transition 을 선언 함으로서 모션을 구현할 수 있다.
- OnSwipe / OnClick 로 어떤 동작에 의해 모션이 트리거 될 것인지 정할 수 있다.