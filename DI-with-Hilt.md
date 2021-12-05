![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/feaf0cd5-d8f6-4a9d-ac50-2e3ec4f0a2f3/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T181557Z&X-Amz-Expires=86400&X-Amz-Signature=c12e25951f41d14ccba2dfda32ff9e8973b41c65d395d054e2f10bb0128aee9a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

## 의존 항목이란

---

![출처 : [https://developer.android.com/training/dependency-injection?hl=ko](https://developer.android.com/training/dependency-injection?hl=ko)](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d8dc08bd-3885-4cf1-860a-d09c229e8999/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T181744Z&X-Amz-Expires=86400&X-Amz-Signature=1754029dbd0d9ab39bc6bcd9393fed7720b3975ca0861ffd2d45f3b68a35278e&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

출처 : [https://developer.android.com/training/dependency-injection?hl=ko](https://developer.android.com/training/dependency-injection?hl=ko)

클래스에는 흔히 다른 클래스 참조가 필요하다. 이처럼 클래스 내부에 필요한 클래스를 **의존 **항목**이라고 한다.

클래스가 필요한 객체를 얻는 세 가지 방법이 있다.

1. 클래스가 필요한 의존 항목의 인스턴스를 직접 생성한다.
2. 다른 곳에서 객체를 가져온다. ex) Context getter 
3. 클래스가 구성될 때 생성자로 의존 항목을 제공하거나, 메서드의 매개변수로 의존 항목을 제공한다.

3 번이 의존성(의존 항목) 주입 (Dependency Injection) 에 해당한다.

## DI 의 장점

---

![출처 : [https://developer.android.com/training/dependency-injection?hl=ko](https://developer.android.com/training/dependency-injection?hl=ko)](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/50c0282a-43d3-48ba-a8e7-62f43f569227/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T181858Z&X-Amz-Expires=86400&X-Amz-Signature=762bf33f4c0dc7812f42f8740e57c486a5fb3243953b37fcbda2cff22f24e503&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

출처 : [https://developer.android.com/training/dependency-injection?hl=ko](https://developer.android.com/training/dependency-injection?hl=ko)

1. **재사용이 쉽다**
    1. 클래스 내부에서 인스턴스를 직접 생성하는 경우에, 다른 인스턴스를 의존하도록 만들기 위해서는 클래스를 다시 만들어야한다. 하지만 의존성을 주입을 받게되면 예를 들어 A 인터페이스를 주입받는 경우, A 인터페이스를 구현하는 다양한 구현체에 대한 의존성을 주입받도록 클래스를 재사용 할 수 있다.
2. **테스트 가능한 구조가 된다.**
    1. 의존 항목에 대한 인스턴스를 직접 생성하게 되면 테스트 시 실제 의존 항목 인스턴스를 사용해야하기 때문에 다양한 시나리오에 따른 테스트 더블을 만들 수 없다. 하지만 외부에서 의존성을 주입받는 경우 이에 대한 테스트 더블을 만들 수 있고, 다양한 시나리오에 대한 테스트를 진행할 수 있다.
3. **리팩터링이 쉽다**
    1. 의존성이 클래스 내부 구현으로 숨겨지는 것이 아니라 외부로 드러나기 때문에 확인 및 수정이 간단하다.

## DI 방법

---

라이브러리를 사용하지 않고 의존성을 직접 생성해서 주입할 수도 있고, 라이브러리를 사용하는 방법이 있다.

직접 생성해서 주입하는 방법은 **수동 의존성 주입**, 라이브러리를 통한 방법은 **자동 의존성 주입**이라고 한다.

그리고 **서비스 로케이터 패턴**으로 의존성을 주입할 수도 있다.

```kotlin
object ServiceLocator {
    fun getProtein(): Protein = Protein()
}

...

val person = Person(ServiceLocator.getProtein())
```

## 왜 DI 라이브러리를  사용하는가

---

수동으로 의존성을 주입하는 경우의 문제점

1. 보일러 플레이트 코드
    1. 규모가 큰 경우에 최상위 레이어의 객체를 생성하기 위해서는 하위 의존항목을 모두 생성해주어야하기 때문에 상당한 보일러 플레이트 코드가 발생하게 된다.
2. 의존성 객체 관리
    1. 외부에서 의존성을 주입받는 경우에는 인스턴스에 대한 전반적인 생명주기에 대한 관리가 필요하다. 이를 수동적으로 관리하는 것은 많은 리소스를 요구하게 된다.

DI 라이브러리를 사용하면 의존성을 생성하고 제공하는 프로세스를 자동화하여 이 문제를 해결할 수 있게 된다.

## 왜 하필 Hilt 인가?

---

DI 라이브러리는 두가지로 분류할 수 있다.

- 런타임 시 종속 항목을 연결하는 리플렉션 기반 솔루션
- 컴파일 타임에 의존성을 연결하는 코드를 생성하는 정적 솔루션

DI 라이브러리로 다음과 같은 선택지가 있다.

`Dagger2`  

- Code generate 기반
- 컴파일 시 의존성 주입
- 라이브러리에 대한 많은 이해를 필요로 하기 때문에 처음 도입할 때 러닝커브가 높은 편

`Koin`  

- Kotlin DSL 기반
- 런타임 시 의존성 주입
- 테스트 코드를 아무리 잘 작성한다 하더라도 발생하는 모든 런타임 에러를 대응하는 데 제한이 있음

`Hilt`

- Dagger를 기반으로 한 Dagger-Hilt
- Dagger에 비해 낮은 러닝 커브

굳이 이유를 만들자면 DI 라이브러리를 처음 사용해보는 입장에서 **빠르게 학습 / 적용이 가능하고**, **컴파일 시 에러를 확인**할 수 있는 Hilt 를 사용하는 것이 최선의 선택이었다고 할 수 있음.

## Hilt 맛보기

---

Hilt를 사용하는 앱은 `@HiltAndroidApp`으로 애너테이션이 지정된 `Application` 클래스를 포함해야 한다

```kotlin
@HiltAndroidApp
class ExampleApplication : App() { ... }
```

애플리케이션 수준 의존성 컨테이너 역할을 하는 애플리케이션의 기본 클래스를 비롯하여 Hilt의 코드 생성을 트리거한다.

Hilt를 설정하고 애플리케이션 레벨 구성요소를 사용할 수 있게 되면 Hilt는 `@AndroidEntryPoint` 애너테이션이 있는 다른 Android 클래스에 의존성을 제공할 수 있다.

```kotlin
@AndroidEntryPoint
class TestActivity : AppCompatActivity() { ... }
```

Android 클래스에 `@AndroidEntryPoint` 애너테이션을 지정하면 이 클래스에 종속된 Android 클래스에도 주석을 지정해야 한다. 

예를 들어 프래그먼트에 애너테이션을 지정하면 이 프래그먼트를 사용하는 액티비티에도 주석을 지정해야 한다.

```kotlin
@AndroidEntryPoint
class TestFragment : Fragment() { ... }
```

Hilt 와 Jetpack 의 통합으로 인해 아주 간단하게 뷰에서 뷰모델을 주입받을 수 있다.

```kotlin
@HiltViewModel
class TestViewModel : ViewModel() {
  ...
}

class TestFragment : Fragment() {
		private val viewModel : TestViewModel by viewModels()
}
```

@HiltViewModel 과 `ViewModelProvider` 또는 `by viewModels()` ktx 확장으로 뷰모델을 쉽게 주입받을 수 있다.

필요한 의존성 주입을 하려면 Hilt가 해당 구성요소에서 필요한 **의존성의 인스턴스를 제공하는 방법을 알아야 한다**. 

```kotlin
class TestActivity : AppCompatActivity() {
		@Inject private val adapter: TestAdapter
}

class TestAdapter @Inject constructor(
  private val service: TestService
) { ... }
```

클래스의 생성자에서 `@Inject` 를 사용하여 클래스의 인스턴스를 만드는 방법을 Hilt에게 알려준다.

이렇게 되면 Hilt는 TestAdapter를 생성하기 위해서는 TestService 가 필요하다는 것을 알게 되고, 마찬가지로 TestService 인스턴스를 만드는 방법 또한 알아야한다.

`@Inject` 로 의존성을 주입할 수 없는 상황도 있다. 

예를 들어 인터페이스는 생성자가 없기 때문에 불가능하다. 또한 외부 라이브러리의 클래스와 같이 내가 작성하지 않은 클래스도 셍성자에 애너테이션을 붙일 수 없다. 

이럴 때는 **Hilt 모듈**을 사용하여 Hilt에 의존성 생성 방법을 알려줄 수 있다.

```kotlin
@Module
@InstallIn(ViewModelComponent::class)
abstract class DiModule {...}
```

Hilt 모듈은 `@Module`로 주석이 지정된 클래스로, 이 모듈은 특정 유형의 인스턴스를 제공하는 방법을 Hilt에 알려준다. Hilt 모듈에 `@InstallIn` 주석을 지정하여 각 모듈을 사용하거나 설치할 Android 클래스를 Hilt에 알려야 한다.

인터페이스에 대한 구현체를 생성해야하는 경우 `@Bind` 를 사용하면 된다.

```kotlin
interface TestService {
  fun analyticsMethods()
}

class TestServiceImpl @Inject constructor(
  ...
) : TestService { ... }

@Module
@InstallIn(ViewModelComponent::class)
abstract class DiModule {

  @Binds
  abstract fun bindTestService(
    testServiceImpl: TestServiceImpl
  ): TestService
}
```

바인딩 메서드의 리턴 타입이 인터페이스 타입이고, 매개변수에 구현체가 들어간다.

이 정보를 바탕으로 Hilt 가 해당 인터페이스 타입에 대해서는 매개변수에 있는 구현체 타입으로 객체를 생성한다.

빌더 패턴을 사용하거나, 라이브러리에서 제공하는 타입의 객체를 생성해야하는 경우 `@Provides` 를 사용한다.

```kotlin
@Module
@InstallIn(ActivityComponent::class)
object AnalyticsModule {

  @Provides
  fun provideAnalyticsService(): AnalyticsService {
      return Retrofit.Builder()
               .baseUrl("https://example.com")
               .build()
               .create(AnalyticsService::class.java)
  }
}
```

## Hilt 컴포넌트

---

Android 클래스마다 연관된 Hilt 컴포넌트가 있다. 이는 Module 의 @InstallIn 애너테이션에서 참조가능한 그 녀석들이다.

(install in 이라는 단어를 보고 알 수 있듯이 참조하는 컴포넌트에 module을 설치하고 의존성에 대한 바인딩을 수행하는 구조가 되는 듯하다.)

각 Hilt 컴포넌트는 관련 Android 클래스에 의존성을 주입하게 된다.

아래와 같은 애너테이션을 통해 관련 컴포넌트가 생성되고 의존성을 주입할 수 있도록 하는 것이다.

```kotlin
@AndroidEntryPoint
class TestActivity : AppCompatActivity() { ... }
```

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/fbb7f860-9a48-4100-a1a4-ac84efa449b4/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T181941Z&X-Amz-Expires=86400&X-Amz-Signature=429c3f62144c96b175eff4bedb842b51d829de0d9dd137b46dcbd3d02df5ab3d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

Hilt는 해당 Android 클래스의 lifecycle 에 따라 생성된 컴포넌트 클래스의 인스턴스를 자동으로 만들고 제거한다.

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/41c20718-f7e0-4cb6-83de-7416f82ecb6a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T181959Z&X-Amz-Expires=86400&X-Amz-Signature=303c9ed160d26910ab64abb3932aaf5c8d759e749be0fee641c5a54c13eb8405&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

기본적으로 Hilt의 모든 의존성 바인딩은 스코프가 지정되지 않는다. 즉, 앱이 의존성을 요청할 때마다 Hilt는 필요한 유형의 인스턴스를 새로 생성한다. 

하지만 Hilt는 의존성 바인딩을 특정 컴포넌트의 스코프로 지정할 수도 있습니다. 즉, 컴포넌트의 스코프동안 해당 의존성 바인딩에 대항 요청이 들어오면, 동일한 의존성 인스턴스를 공유하게 된다.

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/09f77d62-8f11-48ca-a3fb-253385bd0c05/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T182012Z&X-Amz-Expires=86400&X-Amz-Signature=f011ad251e73af4eb1fd7b6ff37926a39dc659d45fe5647ff8b2d5af0984eb27&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

```kotlin
@ActivityScoped
class TestAdapter @Inject constructor(
  private val service: TestService
) { ... }
```

이 경우에 액티비티의 생명주기 동안 Hilt 는 동일한 TestAdapter 인스턴스를 제공하게 된다.

Hilt 컴포넌트는 계층 구조를 가진다.

컴포넌트에 모듈을 설치하면 이 컴포넌트의 다른 바인딩 또는 계층 구조에서 하위 컴포넌트에 설치된 모듈의 바인딩에 액세스할 수 있다고한다.

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/5911f438-7466-41f1-8cbe-335f8e2096c5/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T182024Z&X-Amz-Expires=86400&X-Amz-Signature=553b0b8ffff2c00ff00fde5d35ed70edb34f116a5c47452dd41977488d6332e9&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)