서버로 Firebase를 사용하여, 피드 기능을 완성하였다. 하지만 Firebase의 고질적인 속도문제와, 데이터, 이미지를 동기적으로 요청해야하는 이유로 데이터 요청후 꽤나 긴 대기시간이 요구되었다. 이런 직접적인 이유와 성능, 메모리, 비용 측면을 고려하여 Paging을 도입하기로 하였다.

### Pagination? paging?

Paging 혹은 Paginatation이라고 불리는 이 과정은 데이터(문서)를 페이지 단위로 나누는 것을 의미한다. 프론트엔드, 백엔드 모두 구현해야 한다. 프론트엔드에서 현재의 위치(Offset)와 추가로 요청할 데이터의 수(Limit)를 벡인드에 전달하여야 하고, 백엔드는 해당 요청에 맞춰 데이터를 끊어서 전송하여야 한다.

### Jetpack Paging3 Library

페이징 구현 방식으로 두가지를 두고, 고민하였다.

1. onScrollListener를 통해 스크롤의 위치를 확인하여, 필요시 데이터 요청 메소드 호출을 통한 구현
2. Paging 라이브러리(Paging Adapter, PagingData)를 이용한 구현

Paging 라이브러리는 구글에서 권장하는 안드로이드 아키텍처에 맞게 설계되었고, 다른 Jetpack 컴포넌트와 원활하게 통합되고 최고 수준으로 Kotlin(paging3부터 flow, LoadStateAdapter지원)을 지원한다. 또한, 페이징된 데이터의 메모리내 캐싱, 요청 중복 제거기능 등, 페이징 적용을 통해 얻고자 했던 이점을 극대화 해주기에 라이브러리 사용하여 구현하기로 하였다.

![Untitled](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c0f9ddad-44d3-4e8f-9066-4ac793dfe056/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T181242Z&X-Amz-Expires=86400&X-Amz-Signature=9bf8583f42a3395a4b69d3f6e61cd0595635668c613657ea992d2d84c384bfa2&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

### Flow?

Flow는 순차적으로 값을 배출해서, 정상적으로 완료하거나 에러를 던지는 비동기 데이터 스트림이다. 한번에 연산되거나 처리되지 않는, 순차적인 데이터(스트림)반환에 유용하다.

아래는 이해를 돕기위한 간단한 flow 예제이다.

```kotlin
fun foo(): Flow<Int> = flow{// flow builder
    for (i in 1..3) {
        delay(100) // pretend we are doing something useful here
        emit(i) // emit next value
    }
}

fun main() = runBlocking<Unit>{
// Launch a concurrent coroutine to check if the main thread is blocked
    launch{
for (k in 1..3) {
println("I'm not blocked $k")
            delay(100)
        }
}
    foo().collect{value->println(value)}
}
```

출력 결과

```kotlin
I'm not blocked 1
1
I'm not blocked 2
2
I'm not blocked 3
3
```

- `Flow` 타입의 생성은`flow {}` 빌더를 이용한다
- `flow { ... }` 블록 안의 코드는 언제든 중단 가능하다
- `foo()` 함수는 더이상 `suspend` 로 마킹 되지 않아도 된다
- 결과 값들은 flow 에서 `emit()` 함수를 이용하여 방출 된다
- flow 에서 방출된 값들은 `collect` 함수를 이용하여 수집 된다

### PagingSource

데이터 소스로 부터 데이터를 로드하는 역할을 하는 추상클래스로 페이지 키 타입을 정의해야한다.

파이어베이스에서 쿼리에서 페이지화를 위해 키로 id(타임스탬프)를 사용한다.

load와 getRefreshKey메소드를 필수적으로 구현해야 한다.

```kotlin
inner class FeedRemotePagingSource(private val type: Type) :
    PagingSource<Timestamp, FeedData>() {
    override val keyReuseSupported = true // 키 재사용을 허가

    override suspend fun load(params: LoadParams<Timestamp>): LoadResult<Timestamp, FeedData> {
        return try {
            ...
            var response = fetchFeedDataList(feedList)
            LoadResult.Page(
                data = response,
                prevKey = null,
                nextKey = snapshotList?.last()?.get(FEED_IDENTIFIER_NAME) as Timestamp
            )
        } catch (e: Exception) {
            LoadResult.Error(e)
        }
    }

    override fun getRefreshKey(state: PagingState<Timestamp, FeedData>): Timestamp? {
	  ...
		}
}
```

### Pager

PagingSource 객체 및 PagingConfig 객체를 바탕으로 반응형 스트림을 생성한다. 각 PagingData는 페이징 된 데이터 스냅샷을 나타내며, Pager로부터 Flow 형태로 반환한다.

```kotlin
private fun fetchPagingData(type: Type): Flow<PagingData<FeedData>> {
		...
    return Pager(PagingConfig(pageSize = 2)){FeedRemotePagingSource(type)}.flow
}
```

### PagingData

PagineData는 페이징 된 데이터를 담아두는 컨테이너. PagingSource 객체를 쿼리 하여 결과를 저장하며, 최종적으로 반환되는 데이터는 일반적으로 UI layer의 PagingDataAdapter가 전달받게 된다.

### PagingDataAdapter

```kotlin
class FeedAdapter : PagingDataAdapter<FeedData, FeedAdapter.FeedViewHolder>(diffCallback) {
		...
```

리스트어댑터와 큰 차이는 없고 아래와 같은 방식으로 데이터를 전달해주면 된다.

```kotlin
class FeedFragment : BaseFragment<FragmentFeedBinding, FeedViewModel>(R.layout.fragment_feed) {
		...
		viewLifecycleOwner.lifecycleScope.launch(Dispatchers.IO){
				viewModel.[Flow객체 반환하는 메소드].collectLatest{newData->
						(binding.rvFeed.adapteras FeedAdapter).submitData(newData)
				}
		}
```