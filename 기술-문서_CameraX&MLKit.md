## CameraX 라이브러리 없이 카메라 기능 개발하기

---

### 1. 안드로이드 내장 카메라를 사용하기

```kotlin
val intent = Intent(MediaStore.ACTION_IMAGE_CAPTURE)
startActivityForResult(intent)
```

안드로이드 내장 카메라의 경우 다음과 같이 Intent를 통해 액티비티를 실행시켜 사용할 수 있다.

```kotlin
override fun onActivityResult(requestCode: Int, data: Intent) {
	val extras = data.getExtras()
}
```

그리고 위의 방법을 통해서 결과를 얻고, 간단하게 이미지를 전송받을 수 있다.

이 방식의 경우, 개발자가 따로 카메라 기능 개발을 위해서 큰 노력을 들이지 않고 이미지를 전송받을 수 있다.

그러나 다음과 같은 치명적인 단점이 존재한다.

1. 고해상도 이미지를 얻기가 어렵다
2. 카메라의 회전이 있으면 전송받은 이미지의 방향이 돌아가게 된다
3. 외부 액티비티를 여는 방식으로,  개발자가 필요한 부분을 변경할 수 없다

> **고해상도 이미지를 얻어보자**
> 

  위 방식에서 고해상도 이미지를 얻지 못하는 이유는, Bundle을 통해서 건내받을 수 있는 용량의 한계가 있기 때문이다. 예시로 1920 * 1080 해상도의 이미지를 24비트 비트맵으로 표시할 경우, 1920x1080x24 = 49766400bit의 용량이 필요하다. 이를 바이트로 환산할 경우 약 5.93MB 정도이다. 비트맵의 헤더, 그리고 메타 데이터를 저장할 경우 더 용량이 커지게 된다. Bundle의 경우 50KB 내외의 데이터만 전송이 가능하므로, 이미지는 compress되어 저해상도로 전달되게 된다.

  따라서, 내장 카메라를 이용하여 고해상도 이미지를 얻기 위해선, 내장 카메라를 통해 촬영한 이미지를 File API를 사용하여 직접 경로를 지정하고 저장해주어야 한다. 그리고 File Provider를 통해서 이미지의 URI를 제공받아, 이를 Bundle에 담아 액티비티로 전달받아야 한다.

```kotlin
private fun createImageFile() {
 // 파일이름을 세팅 및 저장경로 세팅 
	val timeStamp = SimpleDateFormat("yyyyMMdd_HHmmss").format(new Date())
	val imageFileName = "JPEG_" + timeStamp + "_"
	val storageDir = getExternalFilesDir(Environment.DIRECTORY_PICTURES)
	val image = File.createTempFile( imageFileName, ".jpg", storageDir )
	return image
}

출처: https://crazykim2.tistory.com/530 [잡다한 프로그래밍]
(코틀린 코드로 수정함)
```

  

  이 과정에서 생기는 문제로, 먼저 현재 deprecated 된 onActivityResult 콜백을 사용해야한다. 그리고 이미지의 저장이 필요하지 않은 상황에서도 이미지를 저장하여야만 데이터를 전송받을 수 있다는 한계가 있다. 또, 이미지를 메모리상에 올려서 전달하고 싶을 경우, URI를 통해서 이미지를 찾아 메모리에 올리는 과정이 필요하다.

> **카메라의 회전을 고려하자**
> 

  위의 방식을 통해서 고해상도의 이미지를 전달받으면, 카메라가 돌아가 있는 경우 사진도 돌아간 채로 저장이 되어 있다. 이를 해결하기 위해서, 디바이스의 돌아간 각도를 액티비티에서 직접 얻어 계산하고, 계산한 각도를 기반으로 이미지 비트맵 파일을 회전시켜주어야 한다.

```kotlin
private fun calculateLotateDegree(degree: Int): Int {
	return when(degree) {
		ExifInterface.ORIENTATION_ROTATE_90 -> 90
		ExifInterface.ORIENTATION_ROTATE_180 -> 180
		ExifInterface.ORIENTATION_ROTATE_270 -> 270
		else -> 0
	}
}

private fun rotate(bitmap: Bitmap, degree: Float): Bitmap { 
	val matrix = Matrix()
	matrix.postRotate(degree)
	return Bitmap.createBitmap(bitmap, 0, 0, bitmap.getWidth(), bitmap.getHeight(), matrix, true) 
}
```

  이 방법의 경우 이미지 회전을 해결할 수 있으나, 액티비티에서 회전 각도를 계산한 후 카메라에서 촬영한 이미지를 이를 기반으로 돌려서 다시 저장을 해야한다.

> **필요한 부분을 커스텀하자**
> 

  이 부분이 가장 문제이다. 기본 내장 카메라를 사용해야 하므로, 결국 외부 액티비티를 실행을 시켜야한다. 그리고 이 액티비티랑 상호작용을 할 방법은 서비스 정도밖에 없다. 즉 현재 촬영 중인 화면 위에 새로운 뷰를 그리는 등의 방법을 도입할 수 없다

## **→ 내장 카메라를 실행하는 방법으로는 실시간 탐지가 불가능하다**

### 2. Camera(1) API 사용하기

  안드로이드에서 처음으로 제공된 카메라 관련 API이다. Camera API의 공식 문서의 경우 간단한 스냅샷 혹은 동영상 촬영의 경우 위에서 설명한 Intent를 통해 기본 카메라를 사용한 촬영을 권장하고 있다. 그리고 어플리케이션에 맞는 카메라 UI가 필요하거나 특수 기능이 필요한 경우 해당 라이브러리의 사용을 권장하고 있다. 즉 위의 3번 문제를 해결하기 위해선 이 라이브러리를 사용하여 카메라 앱을 개발해야 한다.

  Camear API의 경우 아래의 스텝을 통해서 사용한다.

> **카메라 감지 및 엑세스 (권한 요청)**
> 

```kotlin
private fun checkCameraHardware(context: Context): Boolean {
    if (context.packageManager.hasSystemFeature(PackageManager.FEATURE_CAMERA)) {
        // this device has a camera
        return true
    } else {
        // no camera on this device
        return false
    }
}
```

  먼저 다음과 같은 코드를 통해서 카메라가 존재하는지 여부를 체크하여 카메라를 사용할 준비를 해야한다.

```kotlin
fun getCameraInstance(): Camera? {
    return try {
        Camera.open() // attempt to get a Camera instance
    } catch (e: Exception) {
        // Camera is not available (in use or does not exist)
        null // returns null if camera is unavailable
    }
}
```

  그리고 다음 코드를 통해서 카메라 인스턴스를 생성하고, 카메라에 엑세스를 해야한다. 여기서 구글 공식 문서에 따르면, try-catch를 통해서 발생할 수 있는 예외를 다 잡아야 한다. 즉 이 부분에서 예외처리를 통해서 각각 예외에 따른 사용자와 상호작용하는 부분이 필요해지는 문제점이 있다.

> **미리보기 클래스 만들기 & 미리보기 레이아웃 빌드**
> 

```kotlin
class CameraPreview(
        context: Context,
        private val mCamera: Camera
) : SurfaceView(context), SurfaceHolder.Callback {

    private val mHolder: SurfaceHolder

    override fun surfaceCreated(holder: SurfaceHolder)

    override fun surfaceDestroyed(holder: SurfaceHolder)

    override fun surfaceChanged(holder: SurfaceHolder, format: Int, w: Int, h: Int)
```

  현재 촬영 중인 화면의 미리보기를 표현하기 위해선 SurfaceView를 상속받은 View인 Preview 클래스를 생성해야 한다. 그리고 SurfaceHolder.Callback 인터페이스를 상속받아, 뷰를 생성하고 제거하는 콜백을 구현해야 한다. 세 가지 함수를 override 해야 하는데, 각각 미리보기가 생성될 때, 제거될 때, 그리고 변경될 때의 처리를 담당한다.

  여기서 첫 번쨰 **문제점**이 등장한다. 위 방법을 통해서 미리보기를 표현할 수 있으나, 미리보기를 표시하는 단순한 유스케이스를 처리하기 위해서 프리뷰를 담당하는 클래스를 생성해야 하며, 해당 클래스를 구현하기 위해서 여러 상속이 필요하다. 즉, 개발자가 프리뷰를 표시하기 위해서 처리해야하는 boilerplate 코드가 증가한다.

  마지막으로 이 View를 Layout의 XML에 선언하여 표시하면 사용자에게 프리뷰를 표시하게 된다.

> **사진** **캡처**
> 

```kotlin
private val mPicture = Camera.PictureCallback { data, _ ->
    val pictureFile: File = getOutputMediaFile(MEDIA_TYPE_IMAGE) ?: run {
        Log.d(TAG, ("Error creating media file, check storage permissions"))
        return@PictureCallback
    }

    try {
        val fos = FileOutputStream(pictureFile)
        fos.write(data)
        fos.close()
    } catch (e: FileNotFoundException) {
        Log.d(TAG, "File not found: ${e.message}")
    } catch (e: IOException) {
        Log.d(TAG, "Error accessing file: ${e.message}")
    }
}
```

  사진 캡처의 경우 Camera.PictureCallback 인터페이스를 상속하는 방법을 통해서 구현하게 된다. 여기서 데이터는 byteArray의 형태로 전달받으며, File을 생성하여 FileOutputStream을 통해서 파일에 데이터를 기록하게 된다.

  이 방식의 경우 Intent를 통해서 이미지를 얻는 방식보다는 조금 개선되어 있는데, 무조건 이미지를 URI로 저장할 필요는 없고, byteArray의 형태로 먼저 전달받는다. 따라서 약간의 개선을 할 수 있다. 그러나 만약 이미지를 분석하는 Tool을 추가하게 된다면 매번 byteArray를 비트맵으로 변환하는 과정이 추가되며, 그 후 분석을 할 수 있으므로 레이턴시가 늘어지는 문제점이 등장한다.

> **카메라 해제**
> 

  카메라의 경우 한 개의 리소스를 모든 어플리케이션이 공유해서 사용하는 구조이다. 카메라를 사용할 때 카메라 인스턴스를 얻고 open하여 사용을 시작한다. 그러나 이 때 다른 어플리케이션에서 카메라를 사용하고 있는 중이거나, 심지어 현재 애플리케이션에서 카메라를 해제하지 않았을 경우 카메라 사용 시도가 실패하게 된다. 그리고 현재 애플리케이션 혹은 다른 애플리케이션까지 같이 종료시키는 위험성이 존재하게 된다. 따라서 카메라를 사용하면 `Camera.release()` 메소드를 호출하여 반드시 종료시켜야 한다. 이 시점은 카메라 사용이 종료되었을 때, 그리고 어플리케이션이 일시중지 되었을 때 (`Activity.onPause()` )이다.

  여기서 마지막 문제점이 드러나는데, 개발자가 직접 라이프사이클을 따라서 카메라의 해제를 manual하게 해주어야 한다는 점이다. 만약 이 부분에서 실수가 있을 경우 본인의 앱 뿐만 아니라 다른 카메라를 사용하는 앱도 같이 정지시킬 수 있는 큰 위험성이 있다.

> **문제점 정리**
> 

1. 미리보기 유스케이스를 해결하기 위해서 많은 코드가 필요하다.
2. 사진 캡처시 byteArray를 비트맵으로 compress하는 과정이 필요하다.
3. 카메라를 lifecycle에 맞춰서 **반드시** 해제해야 하는 어려움이 있다.
4. 결정적으로 API가 **지원 중단 되었다.**

위의 문제점을 개선하여 Camera2 API와 CameraX 라이브러리가 등장했다.

## CameraX 라이브러리를 통해서 카메라 기능 개발하기

---

### 1. Camera2 API 알아보기

  Camera API가 지원 중단된 이후, Camera2 API가 새롭게 개발되었다.  API 1에서 처음 개발되었던 Camera API의 경우 위에서 서술한 문제점이 존재했고, API 21이 개발될 때까지 API의 큰 변경 없이 계속 사용되었다. 그리고 산적한 문제들이 해결되지 않은 채로 남아있었다. Camera2의 경우 이 문제점을 해결하고 다양한 기능을 추가하였다. Camera2 API의 특징, 그리고 Camera와 비교했을 때의 장점은 다음이 있다.

> **3개 이상의 카메라 사용을 지원한다**
> 

  기존 Camera API의 경우 카메라의 개수가 2개일 때까지만 지원을 했다. 즉 3개 이상의 카메라의 경우 하나의 카메라는 인식이 되지 못해서 사용할 수 없는 문제점이 있었다. 그러나 하드웨어가 개발됨에 따라서 전면 카메라 1개에 후면 카메라 2개 이상이 보편화되었고, API 21이 넘어가는 시점에서는 이를 해결할 필요가 있었다.

> **수동 컨트롤을 지원한다**
> 

  기존 Camera API의 경우 초점을 컨트롤 하는 정도의 간단한 수준의 기능만 제공했으나, Camera2 API에는 초점 거리 변경, ISO 변경, 셔터 속도 변경 등의 다양한 기능을 제공한다.

> **비동기 처리 방식에서 동기 처리 방식으로 변경**
> 

![camera2 동작 방식.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/17cec032-f632-41e6-b8f3-264fdc1d0652/camera2_%E1%84%83%E1%85%A9%E1%86%BC%E1%84%8C%E1%85%A1%E1%86%A8_%E1%84%87%E1%85%A1%E1%86%BC%E1%84%89%E1%85%B5%E1%86%A8.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T164737Z&X-Amz-Expires=86400&X-Amz-Signature=435d74157f60480921fc106e30e2704339b8053f1c1e198c8e69d1211bbe2230&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22camera2%2520%25E1%2584%2583%25E1%2585%25A9%25E1%2586%25BC%25E1%2584%258C%25E1%2585%25A1%25E1%2586%25A8%2520%25E1%2584%2587%25E1%2585%25A1%25E1%2586%25BC%25E1%2584%2589%25E1%2585%25B5%25E1%2586%25A8.png%22&x-id=GetObject)

  기존의 Camera API의 경우 요청 후 과정이 비동기식으로 실행되었다. 따라서 어떤 Request를 보낸 이후 언제 실행이 완료되었는지 알 수 없었다. 그러나 Camera 2 API의 경우 파이프라인 모델을 적용하여 동기적으로 처리하게 변경되었다. 즉 피드백이 필요한 경우 콜백을 통해서 결과값을 얻을 수 있게 되었다.

  위의 모델을 보면 Request가 queue에 차례대로 입력되고, 파이프라인을 따라서 순서대로 처리된 후 Result를 돌려받게 된다. 그리고 In-progress Step에서 여러 Surface에 동시에 이미지를 전달한다. 그리고 ImageReader에도 Surface를 통해 전달되어 byteArray가 아닌 Image 형태의 데이터를 건내받게 된다.

![이미지 프로세싱1.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/da280645-828e-4cc5-9288-731252e46ccf/%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5_%E1%84%91%E1%85%B3%E1%84%85%E1%85%A9%E1%84%89%E1%85%A6%E1%84%89%E1%85%B5%E1%86%BC1.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T164745Z&X-Amz-Expires=86400&X-Amz-Signature=97eaad481ad2993cdf54e448d52530990a6ede90134f64b333d039b1f5a6b2cd&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%258B%25E1%2585%25B5%25E1%2584%2586%25E1%2585%25B5%25E1%2584%258C%25E1%2585%25B5%2520%25E1%2584%2591%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25A9%25E1%2584%2589%25E1%2585%25A6%25E1%2584%2589%25E1%2585%25B5%25E1%2586%25BC1.png%22&x-id=GetObject)

![이미지 프로세싱2.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/063d638c-8ca1-4d9d-a3cd-42486e93c27c/%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5_%E1%84%91%E1%85%B3%E1%84%85%E1%85%A9%E1%84%89%E1%85%A6%E1%84%89%E1%85%B5%E1%86%BC2.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T164929Z&X-Amz-Expires=86400&X-Amz-Signature=d6ab883efcc114c58797d00d96685ad9afd2ab5dd1fedb5df99ae122a4532869&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%258B%25E1%2585%25B5%25E1%2584%2586%25E1%2585%25B5%25E1%2584%258C%25E1%2585%25B5%2520%25E1%2584%2591%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25A9%25E1%2584%2589%25E1%2585%25A6%25E1%2584%2589%25E1%2585%25B5%25E1%2586%25BC2.png%22&x-id=GetObject)

  그리고 여기서 핵심적인 차이가 하나 생기는데, Capture Request를 보낼 때 Capture Parameter를 함께 보내게 된다. 기존의 Camera API의 경우 비동기로 처리되는 특징으로 인해 중간에 Parameter가 변경되는 문제를 해결하기 위해서 하나의 이미지가 전부 프로세싱이 된 이후 다음 변경된 설정을 반영할 수 밖에 없었다. 즉 위의 그림에서 1 ~ 4번 Request와 같이 프로세싱의 결과가 섞이는 것을 방지하기 위해서, 1 ~ 4번 Request는 무시되고 기다리며, 기존 Request가 온전히 프로세싱되어 결과로 넘겨진 이후에, 변경된 Parameter를 적용하여 새로운 이미지를 프로세싱 했다. 이로 인해서 한 이미지가 처리되기 전까지 다음 이미지를 처리할 수 없는 레이턴시가 존재하게 됐다.

![이미지 프로세싱3.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/52545821-062a-4a3a-8ed1-d068bb96312e/%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5_%E1%84%91%E1%85%B3%E1%84%85%E1%85%A9%E1%84%89%E1%85%A6%E1%84%89%E1%85%B5%E1%86%BC3.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T164939Z&X-Amz-Expires=86400&X-Amz-Signature=1ed4698c020401a39834f224060643b4f72071e178dc4f413736ef2346e72ab6&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%258B%25E1%2585%25B5%25E1%2584%2586%25E1%2585%25B5%25E1%2584%258C%25E1%2585%25B5%2520%25E1%2584%2591%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25A9%25E1%2584%2589%25E1%2585%25A6%25E1%2584%2589%25E1%2585%25B5%25E1%2586%25BC3.png%22&x-id=GetObject)

  Camera2 API의 경우 파이프라인 모델을 적용함과 더불어 Request에 설정을 같이 첨부하여 보내는 구조를 가지고 있다. 따라서 전역적인 Parameter를 사용하지 않으므로, 하나의 이미지가 프로세싱 되는 중에도 다른 이미지가 처리될 수 있다.

![이미지 프로세싱4.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2514e022-598f-433b-8b18-b89c7561ecbc/%E1%84%8B%E1%85%B5%E1%84%86%E1%85%B5%E1%84%8C%E1%85%B5_%E1%84%91%E1%85%B3%E1%84%85%E1%85%A9%E1%84%89%E1%85%A6%E1%84%89%E1%85%B5%E1%86%BC4.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T165004Z&X-Amz-Expires=86400&X-Amz-Signature=5d91e97da7f9815afc675dd9b1773c3e1401ca878e5226782334fe913944f777&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%258B%25E1%2585%25B5%25E1%2584%2586%25E1%2585%25B5%25E1%2584%258C%25E1%2585%25B5%2520%25E1%2584%2591%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25A9%25E1%2584%2589%25E1%2585%25A6%25E1%2584%2589%25E1%2585%25B5%25E1%2586%25BC4.png%22&x-id=GetObject)

  따라서 Camera API가 이미지 하나를 처리하는 간격에 비해서 월등하게 짧은 간격으로 이미지를 처리할 수 있게 되었다. 이로 인해서 Camera2 API 에는 연사 기능이 추가될 수 있었다.

### 2. CameraX 라이브러리

  CameraX 라이브러리는 Camera2 API의 사용성을 개선해주는 Android Jetpack의 부가 기능이다. Camera2 API는 Camera API의 기능 부족을 충분히 개선했지만, Camera API에 비해서 사용성은 개선된 부분이 크지 않고, 거의 비슷한 방법으로 사용하게 되었다. 단적인 예시로,

```kotlin
surfaceViewHolder = surfaceView.holder
        mSurfaceViewHolder.addCallback(object : SurfaceHolder.Callback {
            override fun surfaceCreated(holder: SurfaceHolder) {
                initCameraAndPreview()
            }

            override fun surfaceDestroyed(holder: SurfaceHolder) {
                mCameraDevice.close()
            }

            override fun surfaceChanged(
                holder: SurfaceHolder, format: Int,
                width: Int, height: Int
            ) {

            }
        })
```

  프리뷰를 처리하기 위해선 여전히 SurfaceHolder.Callback 인터페이스를 상속받아 그 메소드를 구현해야 했으며, Camera Manager를 통해서 Camere를 open하고 lifecycle에 맞춰서 close하는 과정이 필요했다. 그리고 이런 유스케이스의 사용성을 개선한 라이브러리가 CameraX 라이브러리이다. CameraX 라이브러리의 경우 미리보기, 이미지 분석, 이미지 캡처 유스케이스를 간단하게 사용할 수 있도록 기능을 제공하고 있다. 

> **미리보기**
> 

```kotlin
cameraProviderFuture.addListener(Runnable {
	val preview = Preview.Builder()
		.build()
		.also {
			it.setSurfaceProvider(viewFinder.surfaceProvider)
		}
}
```

  CameraX 라이브러리의 경우 camraProvider의 listener로 아래의 preview를 build한 후, Layout의 XML에 Preview를 생성하여주면 자동적으로 미리보기 화면이 출력된다.

> **이미지 캡처**
> 

```kotlin
imageCapture.takePicture(
       outputOptions, ContextCompat.getMainExecutor(this), object : ImageCapture.OnImageSavedCallback {
           override fun onError(exc: ImageCaptureException) {
               Log.e(TAG, "Photo capture failed: ${exc.message}", exc)
           }

           override fun onImageSaved(output: ImageCapture.OutputFileResults) {
               val savedUri = Uri.fromFile(photoFile)
               val msg = "Photo capture succeeded: $savedUri"
               Toast.makeText(baseContext, msg, Toast.LENGTH_SHORT).show()
               Log.d(TAG, msg)
           }
       })
```

  CameraX 라이브러리를 활용하면 ImageCapture 인스턴스에 takePicture 메소드에 다음 callback을 달아주는 것으로 이미지 캡처 처리를 해결할 수 있다. 

그리고,`takePicture(OnImageCapturedListener)`, 

`takePicture(File, OnImageSavedListener)`, `takePicture(File, OnImageSavedListener, Metadata)` 세 종류의 takePicture 메소드를 제공하는데, 이를 통해서 메모리 버퍼를 받을지, 이미지 데이터를 파일로 저장할지, 메타데이터를 저장할지 쉽게 선택할 수 있다.

> **이미지 분석**
> 

```kotlin
val imageAnalysisConfig = ImageAnalysisConfig.Builder()
    .setTargetResolution(Size(1280, 720))
    .build()
val imageAnalysis = ImageAnalysis(imageAnalysisConfig)

imageAnalysis.setAnalyzer({ image: ImageProxy, rotationDegrees: Int ->
    // 여기에 코드를 작성합니다.
})
```

  CameraX 라이브러리의 경우 이미지 프로세싱, ML 처리 등의 분석을 처리하기 쉽도록 CPU가 접근 할 수 이미지를 앱에 제공한다. 그리고 앱은 각 프레임마다 실행될 Analyzer 메소드를 구현하면, 매 프레임마다 imageProxy와 rotaionDegree를 기반으로 분석을 실행할 수 있다.

  여기서 이후 서술할 FIrebase MLKit과의 좋은 호환성을 볼 수 있는데, Firebase MLKIt의 CV 라이브러리의 경우 메소드에서 imageProxy를 받아서 반환 값을 전달한다. 따라서 메 프레임마다 처리하는 ML 기능을 쉽게 도입할 수 있게 한다.

> **Lifecycle Bind**
> 

```kotlin
val camera = cameraProvider.bindToLifecycle(
                this as LifecycleOwner, cameraSelector, preview, imageCapture)
```

  CameraX 라이브러리를 사용하면 lifecycle 문제를 해결하기 위해서 개발자가 따로 callback에서 카메라를 종료할 필요가 없어진다. bindToLifecycle 메소드에 사용할 preview, imageCapture, analyzer 객체를 선택하여 바인딩하면 자동으로 lifecycle을 추적하여 camera 객체를 해제한다.

![스크린샷 2021-12-01 오전 2.31.03.png](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/981c0a9e-9705-4c14-a189-0438eefcc199/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-01_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_2.31.03.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211205T165059Z&X-Amz-Expires=86400&X-Amz-Signature=2475c112ba71af1d82bb570c3e774880590437a8c86d7dee3d553fd69928afe0&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202021-12-01%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25202.31.03.png%22&x-id=GetObject)

## Android에 ML 도입하기

---

### 1. Tensorflow Lite 사용

  TensorFlow Lite는 개발자가 모바일, 내장형 기기, IoT 기기에서 모델을 실행할 수 있도록 지원하여 기기 내 머신러닝을 사용할 수 있도록 하는 도구이다. 모바일 디바이스 환경에서 사용할 수 있도록 지연 시간, 연결성, 크기, 전력 소비 등을 개선하였다. 

  TensorFlow Lite은 다음과 같은 workflow로 진행되는데,

- 모델 선택
    - TF Lite에서 구동할 TensorFlow 모델을 사전 학습한 모델을 선택하거나 직접 코드를 작성하고 학습을 시킨다.
- TFLite 모델로 변환
    - TensorFlow용으로 작성한 pb 모델 파일을 TFLite 포맷은 tflite 파일로 변환(convert)한다.
- 배포(deploy)
    - tflite 모델 파일을 실제 구동할 디바이스에서 inference 수행을 배포한다.
- 모델 최적화
    - tflite 모델 생성 완료 후, 모델 파일 최적화를 수행할 수 있다. 이 과정을 통해서 모델 사이즈를 더 작게 만들어서 inference 시간을 절약할 수 있다.
    - 모델 사이즈를 줄이는 과정은 정확도를 희생시키는 이슈가 발생한다. 정확도를 지켜내면서 모델 사이즈를 줄이는 것이 목표가 된다.

  그물잠 프로젝트의 경우 시간적 문제로 인해서 직접 모델을 학습하거나 Pre-trained 된 모델을 Tensorflow Lite 모델로 변환하기가 어려웠기에 이를 적용할 수 없었다.

### 2. REST API 사용

  REST API 형태로 제공되는 Vision API를 사용해서 이미지를 프로세싱 할 수 있다. KAKAO Vision API 에서 제공되는 상품 검색 API의 경우 이미지 URL을 POST 하면 Bounding Box의 좌표와 분류 클래스를 반환한다. 

  그러나 REST API의 경우 서버와 통신하는 레이턴시로 인해서 실시간으로 박스를 그려 사용자와 인터렉션 해야하는 그물잠 프로젝트와는 맞지 않아 사용을 포기하였다.

### 3. Firebase MLKit

  Firebase에서 제공하는 Android 및 iOS 앱에 Google의 머신러닝 전문 지식을 적용하는 모바일 SDK이며, 신경망이나 모델 최적화에 대한 심층적인 지식 없이 바로 사용할 수 있는 간단한 모델이다. MLKit의 경우 OCR, Object-Detection 등 다양한 형태의 인식 기능을 제공하는데, 이 중 그물잠은 Object-Detection을 사용하였다.

```kotlin
private val options =  ObjectDetectorOptions.Builder()
        .setDetectorMode(ObjectDetectorOptions.SINGLE_IMAGE_MODE)
        .enableMultipleObjects()
        .enableClassification()
        .build()

private val detector = ObjectDetection.getClient(options)
```

  Object Detector의 경우 ObjectDetectorOptions를 정의하고 build한 후, 이를 기반으로 ObjectDetection 인스턴스를 얻는다. 이때 obtions에서 SINGLE_IMAGE_MODE와 STREAM_MODE를 선택할 수 있으며, 각각 프레임을 다른 사진으로 고려할지 영상으로 고려할지를 선택하는 옵션이다.

```kotlin
val process = detector.process(image)

process.addOnSuccessListener{
	successCallback(it.map{
        it.boundingBox
	})
}

process.addOnCompleteListener{
	imageProxy.close()
}
```

  이후 detector에 imageProxy를 넘겨 process를 생성하고, process의 성공 실패 여부를 반환하는 callback을 넘겨 받아, 이를 통해서 화면에 Bounding Box를 표시했다.

## CameraX with MLKit Trouble Shooting

---

  CameraX와 MLKit를 통해서 실시간 물고기 Detecting을 하면서 겪은 문제점은 다음이 있었다.

1. CameraX를 통해 받아오는 이미지, 처리하는 이미지, 그리고 프리뷰 화면의 해상도 차이
2. 위치를 통한 물고기와 지폐 인식 방법
3. CameraX 촬영 후 셔터 레이턴시 처리

> **CameraX를 통해 받아오는 이미지, 처리하는 이미지, 그리고 프리뷰 화면의 해상도 차이**
> 

  CameraX를 통해서 처리되는 이미지는 총 3개가 있다. 먼저 카메라를 통해서 입력되어 preview를 통해서 보여지는 이미지, 캡처 버튼을 눌렀을 때 callback을 통해서 입력받는 이미지, analyzer를 통해서 매 프레임 입력받는 이미지. 여기서 세 이미지는 각각 다른 해상도를 가지고 있는게 문제였다.

1. 미리보기  : 기기의 화면 해상도에 맞는 최적의 크기 또는 1080p(1920x1080) 중 더 작은 크기 (내부 표면 해상도 View에서 타겟 가로세로 비율에 따라 자르고 조정하고 회전할 수 있도록 메타데이터가 제공된다)
2. 이미지 분석 : 타겟 해상도는 기본적으로 640x480으로 설정되므로 640x480보다 큰 해상도를 원하는 경우 `[setTargetResolution()](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.Builder?hl=ko#settargetresolution)` 및 `[setTargetAspectRatio()](https://developer.android.com/reference/kotlin/androidx/camera/core/ImageAnalysis.Builder?hl=ko#settargetaspectratio)`를 사용하여 지원되는 해상도 중 가장 가까운 해상도를 가져와야 함
3. 이미지 캡쳐 : 카메라 기기의 최대 출력 해상도(JPEG 형식). `[StreamConfigurationMap.getOutputSizes()](https://developer.android.com/reference/android/hardware/camera2/params/StreamConfigurationMap?hl=ko#getOutputSizes(int))`를 사용하여 가져올 수 있다.

  즉 처음 상태에서는 미리보기 해상도의 경우 1080p, 이미지 분석의 경우 640x480, 이미지 캡쳐의 경우 3840x2160 해상도의 이미지로 선택이 되었다. 따라서 이를 해결하기 위해서 먼저 각 이미지 해상도를 최대한 일정하게 하였다.

  미리보기의 경우 화면에 표시되는 그대로를 얻기 위해서 현재 screen size를 액티비티에서 가져왔으며, 이미지 분석 해상도는 1920 x 1080이 최대 지원 가능 해상도여서 이를 사용했다. 그리고 이미지 캡쳐의 경우 테스트 한 디바이스의 해상도인 3840x2160을 선택하였다.

  이후 각 해상도를 변환할 수 있는 변환 함수를 작성하였다. 방법은 다음과 같다.

1. 두 해상도의 가로와 세로의 변환 비율을 각각 구한다. 
    
    가로 비율 : targetWidth / currentWidth, 세로 비율 : targetHeigth / currentHeigth
    
2. 두 해상도의 가로 세로 비율을 현재 top, down, left, right 좌표와 곱한다.
3. 변환 좌표를 list 형태로 변환하여 반환한다.

  위의 방법을 두 부분에 적용했다. 먼저 MLKitd의 분석 결과로 얻어진 Bounding Box의 경우 분석 이미지 해상도에 맞춰서 Rect 자료형으로 반환된다. 이를 화면에 표시하기 위해서 분석 이미지를 current, 미리보기를 target으로 설정하여 변환하였다. 이후 이를 뷰모델을 통해서 view에 전달하여, 사각형을 표시하였다.

  또, Bounding Box를 통해서 물고기 부분을 Crop하는 부분에 사용하였다. 역시 분석 이미지 해상도로 들어온 Rect를 셔터를 눌렀을 때 찍히는 캡쳐 해상도로 변환해주는 과정이 필요했다. 따라서 이를 위와 동일한 과정으로 변환하고, Bitmap에서 이미지를 크롭하였다.

> **위치를 통한 물고기와 지폐 인식 방법**
> 

  머신러닝 모델의 한계로 물체를 분류하여 얻은 라벨을 통해 천 원 짜리 지폐와 물고기를 구분할 수 없었다. 이를 해결하기 위해서 위에 인식된 이미지와 아래에 인식된 이미지를 나누어서 물고기와 지폐로 처리하였다. 이때 각 이미지의 y 좌표의 평균 값 (즉 물체의 y 좌표 중심)을 기준으로 위에 있는 이미지와 아래에 있는 이미지를 나누었다.

> **CameraX 촬영 후 셔터 레이턴시 처리**
> 

  

  셔터를 누르면 이미지를 Surface를 통해서 공급받고, 또 Analyzer가 해당 이미지를 분석하여 얻은 사각형을 받아서 이미지를 crop해야한다. 위의 과정의 레이턴시가 짧지 않아 해당 과정을 모두 마무리하고 업로드에 크롭된 이미지를 넘기기 전까지 셔터를 여러 번 누를 수 있는 문제가 있었다. 이 경우 최초로 셔터를 눌렀을 때 이미지를 처리하는 것이 맞다고 생각하였고, 이후 요청을 처리할 수 없도록 셔터를 막았다.