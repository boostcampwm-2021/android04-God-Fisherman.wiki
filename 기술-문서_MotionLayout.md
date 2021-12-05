## MotionLayout

MotionLayout은 `ConstraintLayout`의 서브클래스로 레이아웃 전환과 복잡한 모션 처리를 제공한다.

property animation, TransitionManger, CoordinatorLayout 의 혼합체라고 할 수 있는데,

1. TransitionManager 와 같이 두 layout 간의 변화를 애니메이션 처리 할 수 있고,
2. Property Animation 과 같이 View의 속성을 애니메이션 처리 할 수 있고,
3. CoordinatorLayout 과 같이 사용자의 터치에 상호작용 하는 애니메이션 처리 할 수 있다.

결론적으로, MotionLayout 은 , UI 구성요소 와 사용자가 실시간으로 상호작용하는 애니메이션 처리가 필요 할 때 적절한 선택지가 될 수 있다.

## MotionLayout 특징

1. 검색 가능한 Transition(전환) 을 제공한다.
    1. MotionLayout을 사용하면 특정 조건에서 transition의 특정 위치로 이동할 수 있다. (이는 뒤에서 좀 더 자세히 설명하겠음.)
2. KeyFrame을 지원한다.
    1. Transition이 동작하는 과정에서 key frame 단위로 뷰의 위치 및 속성을 지정할 수 있다. 
3. 완전히 선언 가능한 형태이다.
    1. 복잡도에 상관없이 XML로 모든 transition에 대해 설명할 수 있다.
    

## MotionLayout 사용 시 고려사항

> MotionLayout은 버튼 및 제목 표시줄과 같이 사용자가 상호작용하는 UI 요소의 이동, 크기 조절 및 애니메이션에 사용합니다. 앱의 모션은 단지 애플리케이션의 불필요한 특수 효과가 되어서는 안 됩니다.
> 

## MotionLayout 적용해보기

### 1. ConstraintLayout을 MotionLayout으로 변환하기

```xml
<androidx.constraintlayout.motion.widget.MotionLayout
        ...
        app:layoutDescription="@xml/scene_01">

        <View
	    ...
	/>

</androidx.constraintlayout.motion.widget.MotionLayout>
```

IDE 에서 XML design 탭에 들어가서 바꿀수도 있다.

### 2. **MotionScene 만들기**

```xml
// scene_01.xml

 <MotionScene xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:motion="http://schemas.android.com/apk/res-auto">

        <Transition
            motion:constraintSetStart="@+id/start"
            motion:constraintSetEnd="@+id/end"
            motion:duration="1000">
            <OnSwipe
                motion:touchAnchorId="@+id/button"
		motion:touchAnchorSide="right"
                motion:dragDirection="dragRight" />
        </Transition>

        <ConstraintSet android:id="@+id/start">
            <Constraint
               android:id="@+id/button"
               android:layout_width="64dp"
               android:layout_height="64dp"
               motion:layout_constraintBottom_toBottomOf="parent"
               motion:layout_constraintStart_toStartOf="parent"
               motion:layout_constraintTop_toTopOf="parent"
						 />
        </ConstraintSet>

        <ConstraintSet android:id="@+id/end">
            <Constraint
		android:id="@+id/button"
                android:layout_width="64dp"
                android:layout_height="64dp"
                android:layout_marginEnd="8dp"
                motion:layout_constraintBottom_toBottomOf="parent"
                motion:layout_constraintEnd_toEndOf="parent"
                motion:layout_constraintTop_toTopOf="parent"
						/>
        </ConstraintSet>
    </MotionScene>
```

MotionLayout의 layoutDescription 속성에 MotionScene을 지정해준다.

MotionScene이 MotionLayout의 모션 동작에 대한 모든 설명이 들어있는 파일이다.

**<Transition>**

Transition 태그 에는 모션의 기본 정의가 포함되어 있다.

`motion:constraintSetStart` 및 `motion:constraintSetEnd`는 모션의 엔드포인트에 대한 참조다. 엔드포인트는 나중에 MotionScene의 `<ConstraintSet>` 요소에 정의된다.

**<OnSwipe> / <OnClick>**

OnSwipe, OnClick 태그를 사용해서 지정된 transition에 대한 트리거를 설정할 수 있다.

`motion:touchAnchorId` 는 스와이프할 수 있는 뷰를 의미한다.

`motion:dragDirection`은 드래그의 진행 방향을 나타낸다.

모션의 진행률은 progress 라는 필드로 코드 상에서 참조가 가능한데 **0이 start** 상태, **1이 end** 상태를 의미한다.

그래서 특정 조건에서 모션의 특정 상태로 이동하고 싶으면 progress를 0.0 ~ 1.0 사이의 값으로 설정해주면 된다.

**<ConstraintSet>**

ConstraintSet으로 모션을 설명하는 다양한 제약조건을 정의할 수 있다.

위의 예시에서는 start와 end 두가지의 상태(제약조건)에 대해서 정의를 해놓은 상태이다.

이는 Transition의 `constraintSetStart` 와 `constraintSetEnd` 에 의해서 transition의 시작과 끝의 상태에 대한 정의가 된다.

즉, transition이 시작될 때 상태는 start ConstraintSet에 의해서, 종료될 때의 상태는 end ConstratinSet에 의해서 정의된다.

ConstratintSet 내부에는 다수의 Constraint를 선언할 수 있다.

**<Constraint>**

Constraint 로 모션 동작을 구성하는 요소 하나(뷰)의 위치와 속성을 지정할 수 있다.

특정 ConstraintSet에서 하나의 뷰에 대한 constraint를 설정하는 것이다. (위치 및 속성)

<Constraint> 요소는 표준 `ConstraintLayout` 속성을 지원한다.

위치 및 View 속성 이외의 속성은 `<CustomAttribute>` 으로 설정할 수 있다.

### 3. 결과

위에서 **선언한** MotionScene에 의하면 우측으로 스와이프 할 때 id="button" 에 해당하는 뷰가 우측으로 이동하게 된다.

## 그물잠에 적용된 MotionLayout 방식

### 축소 / 확대 화면 전환

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e5c5d33f-f701-4404-81fb-b3fb2d2f336a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T181925Z&X-Amz-Expires=86400&X-Amz-Signature=aee6410ece9c5566b0f19b6099e8d1b13d27daa0c9800b6198b8eb931441dc4b&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject" width="600" />

스와이프로 모션을 트리거 하고, 축소된 화면이 확대 화면으로 Constraint가 변경되도록 설정을 해주었다.

현재 축소화면이 start ConstrantSet 확대화면이 end ConstraintSet 에 해당된다.

스와이프가 가능한 영역으로 cl_container_stopwatch , 위로 드래그 하는 경우에 progress가 진행되는 것으로 설정이 된다.

```xml
<Transition
        android:id="@+id/transition"
        motion:constraintSetEnd="@+id/end"
        motion:constraintSetStart="@id/start"
        motion:duration="400">

        <OnSwipe
            motion:touchAnchorId="@id/cl_container_stopwatch"
            motion:touchRegionId="@id/cl_container_stopwatch"
            motion:dragDirection="dragUp" />
</Transition>
```

이제 각각의 ConstraintSet을 살펴보자.

```xml
// 축소화면 ConstraintSet
<ConstraintSet android:id="@+id/start">
        
	// 스와이프 가능한 영역에 해당하는 투명한 레이어
	<Constraint
            android:id="@id/cl_container_stopwatch"
            android:layout_width="0dp"
            android:layout_height="56dp"
            motion:layout_constraintBottom_toTopOf="@+id/nav_view"
            motion:layout_constraintStart_toStartOf="parent"
            motion:layout_constraintEnd_toEndOf="parent"
            android:layout_marginEnd="60dp"/>

	// 스톱워치 축소 뷰
        <Constraint
            android:id="@+id/cl_stopwatch_small"
            android:layout_width="0dp"
            android:layout_height="0dp"
            motion:layout_constraintBottom_toBottomOf="@+id/cl_container_stopwatch"
            motion:layout_constraintEnd_toEndOf="parent"
            motion:layout_constraintStart_toStartOf="parent"
            motion:layout_constraintTop_toTopOf="@+id/cl_container_stopwatch"
            />
        // 스톱워치 확대 뷰
        <Constraint
            android:id="@+id/fl_stopwatch_big"
            android:layout_width="0dp"
            android:layout_height="0dp"
            motion:layout_constraintEnd_toEndOf="parent"
            motion:layout_constraintStart_toStartOf="parent"
            motion:layout_constraintTop_toBottomOf="@+id/cl_container_stopwatch"
            />
        // 하단 네비게이션
        <Constraint
            android:id="@+id/nav_view"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:background="?android:attr/windowBackground"
            motion:layout_constraintBottom_toBottomOf="parent"
            motion:layout_constraintLeft_toLeftOf="parent"
            motion:layout_constraintRight_toRightOf="parent"
            motion:layout_constraintTop_toBottomOf="@+id/nav_host_fragment_activity_main"
            />
        // 스톱워치 뒤에 표시되는 화면(프래그먼트 표시 용도)
        <Constraint
            android:id="@+id/fl_fragment_container"
            motion:layout_constraintBottom_toTopOf="@id/cl_container_stopwatch"
            motion:layout_constraintHorizontal_bias="0.0"
            motion:layout_constraintLeft_toLeftOf="parent"
            motion:layout_constraintRight_toRightOf="parent"
            motion:layout_constraintTop_toTopOf="parent"
            motion:layout_constraintVertical_bias="0.0" />
    </ConstraintSet>
```

축소 화면에 해당하는 ConstratinSet을 보면 축소 화면이 바텀 네비게이션 위에 존재하고, 확대화면에 해당하는 뷰는 축소 화면 아래에 0 height로 존재하기 때문에 보이지 않는다.

그리고 스와이프 가능 영역은 x 버튼 왼쪽의 영역으로 지정된다.

```xml
// 확대화면 ConstraintSet
<ConstraintSet android:id="@+id/end">
        
      // 스와이프 가능한 영역에 해당하는 투명한 레이어
      <Constraint
            android:id="@id/cl_container_stopwatch"
            android:layout_width="0dp"
            android:layout_height="300dp"
            motion:layout_constraintTop_toTopOf="parent"
            motion:layout_constraintEnd_toEndOf="parent"
            motion:layout_constraintStart_toStartOf="parent" />
				
       // 스톱워치 축소 뷰
        <Constraint
            android:id="@+id/cl_stopwatch_small"
            android:layout_width="0dp"
            android:layout_height="0dp"
            motion:layout_constraintBottom_toTopOf="@+id/cl_container_stopwatch"
            motion:layout_constraintEnd_toEndOf="@+id/cl_container_stopwatch"
            motion:layout_constraintStart_toStartOf="@+id/cl_container_stopwatch"
            />

        // 스톱워치 확대 뷰
        <Constraint
            android:id="@+id/fl_stopwatch_big"
            android:layout_width="0dp"
            android:layout_height="0dp"
            android:alpha="1"
            motion:layout_constraintEnd_toEndOf="parent"
            motion:layout_constraintStart_toStartOf="parent"
            motion:layout_constraintTop_toTopOf="parent"
            motion:layout_constraintBottom_toBottomOf="parent"
            />

        // 하단 네비게이션
        <Constraint
            android:id="@+id/nav_view"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            motion:layout_constraintLeft_toLeftOf="parent"
            motion:layout_constraintRight_toRightOf="parent"
            motion:layout_constraintTop_toBottomOf="parent"
            />

        // 스톱워치 뒤에 표시되는 화면(프래그먼트 표시 용도)
        <Constraint
            android:id="@+id/fl_fragment_container"
            motion:layout_constraintBottom_toTopOf="@id/nav_view"
            motion:layout_constraintHorizontal_bias="0.0"
            motion:layout_constraintLeft_toLeftOf="parent"
            motion:layout_constraintRight_toRightOf="parent"
            motion:layout_constraintTop_toTopOf="parent"
            motion:layout_constraintVertical_bias="0.0"
            />
    </ConstraintSet>
```

확대 화면에 해당하는 ConstratinSet을 보면 확대 화면이 전체 영역을 차지하고, 스와이프 가능 영역을 상단 300dp 영역에 해당되게 설정했다.

그리고 축소 화면 뷰는 화면 상단으로 올라가고 0 height로 보이지 않게 된다. 그리고 하단 네비게이션도 화면 바닥으로 내려가기 때문에 보이지 않게된다.

### 축소화면 닫기

현재 닫기 버튼을 누르면 축소화면이 사라지는 모션을 적용했다.

스톱워치 화면이 닫혀있는 경우에 해당하는 `ConstraintSet(id = end_close)` 이 존재하고, 닫기 버튼을 누르는 경우에 모션이 동작하도록 했다.

이 경우에는 닫기 버튼을 누르는 경우에 코드 상에서 스톱워치 화면이 닫혀있는 ConstraintSet으로 이동하도록 하였다.

```kotlin
motionLayout.transitionToState(R.id.end_close)
```

이 경우 닫기 버튼을 누르면 축소 화면이 화면 아래로 사라지는 모션이 동작하게 된다. 

### 모션 레이아웃 내의 뷰 속성 변경

특수한 조건에 따라 뷰의 속성을 변경하고 싶은 경우가 있을 것이다.

그물잠의 경우를 예를 들어서 설명을 해보자!

위에서 정의한 것처럼 현재 `start ConstratintSet` 은 스톱워치 축소 화면을 의미한다.

근데 우리는 스톱워치 화면에 들어가지 않은 경우에는 축소화면이 보이면 안된다.

그래서 스톱워치 화면을 열었다는 플래그인 `stopwatchOnFlag` 를 사용해서 이를 판단한다.

즉, start ConstraintSet 에서 stopwatchOnFlag의 여부에 따라서 스톱워치 축소화면의 visibility를 조절하면 된다.

<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/991acd0c-1e51-4b81-ac12-b921cf2c8dda/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T182621Z&X-Amz-Expires=86400&X-Amz-Signature=bd94faf49f9518eb5c28f44077613bcc2ea6bbf72b7d82948d00d4b33ea2ed68&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject" width="600"/>

```kotlin
viewModel.stopwatchOnFlag.observe(this) { flag ->
    ....
    val visibility = if (flag) View.VISIBLE else View.GONE
    binding.clContainerStopwatch.visibility = visibility
}
```

그래서 이렇게 하면 되겠지 싶었으나... 전혀 동작하지 않았다.

`binding.clContainerStopwatch` 에 해당하는 뷰는 모션의 Constraint로 지정이 되어 있다.

즉, Constraint 로 구성되어 있다는 것은 모션의 **특정 상태(ex. start, end, end_close...)** 마다 뷰의 속성이 변경된다는 것을 의미한다.

그렇기 때문에 모션을 구성하는 뷰의 속성을 변경하는 것은 해당 뷰의 Constraint를 통해 이루어져야 한다.

그래서 속성을 변경하는 코드를 다음과 같이 수정하였다.

```kotlin
for (constraintSetId in motionLayout.constraintSetIds) {
    motionLayout.getConstraintSet(constraintSetId)?.let { constraintSet ->
        constraintSet.setVisibility(R.id.cl_container_stopwatch, visibility)
    }
}
```

특정 ConstraintSet을 선택하고, ConstraintSet을 구성하는 뷰의 Constraint를 수정할 수 있다.

이런 방식으로 모션의 특정 상태에 존재하는 뷰의 속성을 수정할 수 있다.

이 [부분](https://github.com/boostcampwm-2021/android04-God-Fisherman/wiki/%EA%B8%B0%EC%88%A0-%EB%AC%B8%EC%84%9C_MotionLayout#:~:text=%EB%AA%A8%EC%85%98%EC%9D%B4%20%EB%8F%99%EC%9E%91%ED%95%98%EA%B2%8C%20%EB%90%9C%EB%8B%A4.-,%EB%AA%A8%EC%85%98%20%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83%20%EB%82%B4%EC%9D%98%20%EB%B7%B0%20%EC%86%8D%EC%84%B1%20%EB%B3%80%EA%B2%BD,-%ED%8A%B9%EC%88%98%ED%95%9C%20%EC%A1%B0%EA%B1%B4%EC%97%90%20%EB%94%B0%EB%9D%BC)을 공식 문서에는 자세히 나와있지 않아서 직접 문제를 마주하고 해결한 내용을 토대로 정리한 것이라 정확한 이론적 접근은 아닐 수 있지만, 이렇게 추측할 수 있었음.