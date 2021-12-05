## Room을 쓴 이유

> Apps that handle non-trivial amounts of structured data can benefit greatly from persisting that data locally.
The most common use case is **to cache relevant pieces of data so that when the device cannot access the network**, the user can still browse that content while they are offline.
> 

(안드로이드 공식 문서 - [https://developer.android.com/training/data-storage/room](https://developer.android.com/training/data-storage/room))

> **어떤 종류의 데이터를 저장해야 하나요?**
앱에만 의미 있는 데이터가 있다면 앱별 저장소를 사용합니다. 공유 가능한 미디어 콘텐츠의 경우 다른 앱이 콘텐츠에 액세스할 수 있도록 공유 저장소를 사용합니다. 구조화된 데이터의 경우 환경설정(키-값 데이터일 때) 또는 데이터베이스(3개 이상의 열이 포함된 데이터일 때)를 사용합니다.
> 

[https://developer.android.com/training/data-storage](https://developer.android.com/training/data-storage)

- Room 라이브러리는 SQLite에 대한 추상화 계층을 제공하여 SQLite의 모든 기능을 활용할 수 있음
- 컴파일타임에 SQL 쿼리에 대한 검증 가능
- 반복되고 에러를 발생시키기 쉬운 보일러플레이트 코드를 최소화할 수 있도록 편리한 어노테이션 기능 제공
- 마이그레이션 경로가 간소화됨

## Data Switching

피드 데이터 캐싱 방식

![그림1.jpg](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/273c1a5e-c519-435c-a813-95f06bf0ed18/%EA%B7%B8%EB%A6%BC1.jpg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T182111Z&X-Amz-Expires=86400&X-Amz-Signature=9b472c556ba1b569d20344c8b0e78a58c76e75b8f853c309194874ad938a0e42&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25EA%25B7%25B8%25EB%25A6%25BC1.jpg%22&x-id=GetObject)

1. 뷰모델이 데이터 요청
2. `Repository` 에서 네트워크 연결 여부 체크
3. **Online**시 Remote(Firestore)에서 데이터를 가져온 후 로컬 DB에 캐시로 저장
    1. 기존에 저장된 캐시는 삭제
4. **Offline**시 로컬 DB에 캐싱된 데이터를 가져와서 표시

## Glide

### Cache Keys

> In Glide 4, all cache keys contain at least two elements:
> 
> - The model the load is requested for (File, Uri, Url). If you are using a custom model, it needs to correctly implements `hashCode()` and `equals()`
> - An optional `Signature`
- **Url, Uri, File**에 대해 로드가 요청된 모델
- 선택 사항 : Signature
- [https://bumptech.github.io/glide/doc/caching.html#cache-keys](https://bumptech.github.io/glide/doc/caching.html#cache-keys)

In fact, the cache keys for steps 1-3 (Active resources, memory cache, resource disk cache) also include a number of other pieces of data including:

1. The width and height
2. The optional `Transformation`
3. Any added `[Options](https://bumptech.github.io/glide/javadocs/400/com/bumptech/glide/load/Option.html)`
4. The requested data type (Bitmap, GIF, etc)

The keys used for active resources and the memory cache also differ slightly from those used from the resource disk cache to accomodate in memory `[Options](https://bumptech.github.io/glide/javadocs/400/com/bumptech/glide/load/Option.html)` like those thataffect the configuration of the Bitmap or other decode time only parameters.

To generate the name of disk cache keys on disk, the individual elements of the keys are hashed to create a single String key, which is then used as the file name in the disk cache.

### 자원 관리

> Glide’s disk and memory caches are LRU which means that they take increasingly more memory and/or disk space until they reach their limit at which point they will use at or near the limit continuously.
> 
- 디스크와 메모리 캐시는 LRU 방식이므로 한계에 도달할 때까지 지속적으로 메모리or디스크 공간을 차지

### 디스크 캐시

> Glide provides only limited controls for the disk cache size at run time, but the size and configuration can be changed in an `AppGlideModule`.
> 
- 런타임에 디스크 캐시 사이즈에 대한 제한된 제어를 제공
- 기본 디스크 캐시 사이즈 :  `250MB`
- 어플리케이션 캐시 폴더의 특정 디렉토리에 위치
- `AppGlideModule`을 변경해서 디스크 크기와 구성을 변경할 수 있음

- 실제 작성한 GlideModule

```kotlin
@GlideModule
class GlideModule : AppGlideModule() {

    override fun applyOptions(context: Context, builder: GlideBuilder) {
        val diskCacheSizeBytes: Long = 1024 * 1024 * 1024 //1GB

        builder.setDiskCache(
            InternalCacheDiskCacheFactory(
                context,
                diskCacheSizeBytes
            )
        )
    }
}
```

## ExternalScope

> 뷰모델 스코프가 아니라 Application 스코프 내에서 캐시 저장/삭제가 이루어지도록 함
> 

🔊 **참고자료**
[https://medium.com/androiddevelopers/create-an-application-coroutinescope-using-hilt-dd444e721528](https://medium.com/androiddevelopers/create-an-application-coroutinescope-using-hilt-dd444e721528)

- remote에서 받아온 데이터를 비동기로 Room에 저장하도록 함

```kotlin
private fun fetchFeedDataList(feedList: List<FeedDTO>?): List<FeedData> {
        val list = mutableListOf<FeedData>()
        if (feedList != null) {
            feedList.forEach { feed ->
                when (feed.typeInfo.isTimeline) {
                    true -> list.add(feed.toFeedTimeLineData())
                    false -> list.add(feed.toFeedPhotoData())
                }
            }
            externalScope.launch {
                saveFeedListInCache(feedList)
            }
        }
        return list
    }
```

- `AppDiModule` 에서 `ExternalScope` 제공

```kotlin
@Singleton
@ApplicationScope
@Provides
fun providesCoroutineScope(
    @IoDispatcher ioDispatcher:CoroutineDispatcher
): CoroutineScope {
    return CoroutineScope(SupervisorJob() + ioDispatcher)
}
```