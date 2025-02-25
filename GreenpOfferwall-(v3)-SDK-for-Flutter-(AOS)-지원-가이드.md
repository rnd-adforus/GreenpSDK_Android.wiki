> Flutter GreenpOfferwall(v3) SDK  지원 가이드는 Native로 개발되어 있는 GreenpOfferwall SDK를 Flutter에 연동하는 <b>개발 코드 작성 가이드<b> 입니다. <br><b>Plugin 형태로 지원되지 않으니 유의하시기 바랍니다.<b> <br>
> 다음의 가이드를 준수한 샘플 프로젝트를 경로를 참고 하시여 개발에 적용하시길 바랍니다. [[Sample Guide]](https://drive.google.com/file/d/1Q7k6ocFRsMrn7WjMnog6qWzFX8Mp3O5Z/view?usp=drive_link)

##  바로가기
1. [build.gradle 설정](#chapter-1)
2. [AndroidManifest.xml 설정](#chapter-2)
3. [Proguard 설정](#chapter-3)
4. [Flutter 채널 연결](#chapter-4)
5. [SDK 초기화](#chapter-5)
6. [SDK 사용법](#chapter-6)
7. [콜백 URL 파라미터 설정](#chapter-7)

## 1. build.gradle 설정 <a id="chapter-1"></a>
flutter 프로젝트 파일의 android 모듈 하위 app 레벨의 build.gradle 파일에 아래의 내용을 추가합니다.
3.5.0이상 버전 부터 오퍼월 UI 내 Google Admob 광고를 게시 되도록 설정을 추가 할 수 있습니다. <br>
오퍼월 UI 내에 Admob 광고는 Admob Mediation Adapter SDK 중 일부를 포함합니다. <br>
Admob 광고 게시를 위해 프로젝트 레벨의 build script 내에 Google Admob Mediation 관련 repositories를 작성해주세요.<br>
 
[Project script]
```groovy
allprojects {
    repositories {
        ...
        maven {
            url "https://nexus.adforus.com/repository/greenp/"
        }
        maven { // Optional - 오퍼월 내 구글 광고를 사용하시려면 작성 해주세요!
            url 'https://artifact.bytedance.com/repository/pangle/'
        }
    }
}
```

3.5.0이상 버전 부터는 viewBinding 옵션을 필수로 요구합니다. 다음과 같이 viewBinding 옵션을 true로 설정하여 주세요 <br>
오퍼월 내 Google Admob 광고 게시를 위해서는 ADSU SDK를 의존성 목록에 추가 하여주세요.<br> 
[Module script]
```groovy
android {
    viewBinding{
        enabled = true
    }
}

dependencies {
    ...
     // 가이드 문서 내 최신버전 참고
    implementation 'com.adforus.sdk:greenp_v3:3.5.2'
    implementation 'com.adforus.sdk:adsu:1.2.0' // Optional - 오퍼월 내 구글 광고를 사용하시려면 작성 해주세요!

}
```

##  2. AndroidManifest.xml 설정 <a id="chapter-2"></a>
개인 식별과 리워드 적립을 위해 아래의 권한이 필요합니다. 권한 설정이 되지 않는 경우
SDK를 사용할 수 없습니다.
```xml
<uses-permission android:name=“android.permission.ACCESS_NETWORK_STATE”/>  
<uses-permission android:name=“com.google.android.gms.permission.AD_ID”/>

<!-- CS 첨부파일 등록을 위해 외부 파일 접근권한이 필요합니다. api level에 따라 선택해서 선언해주세요. -->  
<!-- targetSdk 32 이하 -->  
<uses-permission android:name=“android.permission.READ_EXTERNAL_STORAGE”/>  
<!-- targetSdk 33 이상 -->  
<uses-permission android:name=“android.permission.READ_MEDIA_IMAGES”/>
```

### HTTP 트래픽 허용 관련
그린피 SDK 에서는 HTTPS 를 사용하고 있지 않습니다. 따라서 SDK의 AndroidManifest.xml 을 통해 아래의 내용을 포함하고 있습니다.<br>
(그린피에서는 많은 광고사를 실시간으로 연동하고 있어 여러 도메인이 추가/삭제 될 수 있습니다. 가급적 모든 HTTP 트래픽의 허용을 권장드립니다.)

[AndroidManifest.xml]
```xml
<application 
	... 
	android:usesCleartextTraffic="true"> 
	... 
<application/>
```
앱의 보안을 위해 HTTP 프로토콜을 허용하지 않고자 하시는 경우 usesCleartextTraffic 을 false 로 변경 후 network_security_config.xml 에 아래의 도메인을 예외사항으로 추가해주세요.
(허용이 필요한 도메인의 목록은 예고없이 추가/삭제 될 수 있습니다.)

[network_security_config.xml]
```xml 
<domain includeSubdomains="true">greenp.kr</domain> 
<domain includeSubdomains="true">decaffeine.net</domain> 
<domain includeSubdomains="true">adboost.co.kr</domain>
```

## 3. Proguard 설정 <a id="chapter-3"></a>

```groovy
-keep class com.adforus.sdk.greenp.v3.** { *; }
-dontwarn com.adforus.sdk.greenp.v3.**

-keep class com.adforus.sdk.adsu.** {*;}
-dontwarn com.adforus.sdk.adsu.**
```


## 4. Flutter 채널 연결 <a id="chapter-4"></a>
플러터 엔진 초기화 시에 채널을 설정합니다. Flutter 프로젝트 내부의 MainActivity에 GreenpFlutter 인스턴스를 생성하여주세요. 채널 연결에 필요한 parameter를 Greenp SDK로 전달합니다.
```java
public class MainActivity extends FlutterActivity {  
  
    private GreenpFlutter greenpFlutter;  
  
    @Override  
  protected void onCreate(@Nullable Bundle savedInstanceState) {  
        super.onCreate(savedInstanceState);  
        greenpFlutter.setActivity(this);  
    }  
  
    @Override  
  public void configureFlutterEngine(@NonNull FlutterEngine flutterEngine) {  
        super.configureFlutterEngine(flutterEngine);  
        greenpFlutter = new GreenpFlutter(flutterEngine);  
    }  
}
```

## 5. SDK 초기화 <a id="chapter-5"></a>
채널 이름을 다음과 같이 'com.adforus.sdk/greenp_channel' 으로 설정하여주세요.
### init 호출
```dart
late MethodChannel greenpChannel;
bool isInit = false;

Future<void> greenpInit() async {  
  try{  
    // 채널 id 설정
    greenpChannel = MethodChannel('com.adforus.sdk/greenp_channel');  
    // 'initOfferWall' 키값으로 Native 초기화 함수 호출, 매개변수 이름 'appCode, userId에 각 value 입력
    await greenpChannel.invokeMethod('initOfferWall', {'appCode': 'Your App Code','userId':'User Name'});
    isInit = true;  
  }catch(e){  
    print("greenpChannel error !! : ${e.toString()}");  
  }  
}
```
```dart
@override  
Widget build(BuildContext context) {  
  greenpInit();
  return Scaffold( 
	  '''
	  '''
  );
}
```
※ 유저 구분값 생성 규칙
1. 각각의 유저별 고유한 값을 이용해야 합니다.
2. 개인정보 및 ADID는 사용할 수 없습니다. ( 암호화 후 사용 가능 )
3. 한글, 특수문자, 공백은 반드시 URL 인코딩 후 사용하셔야 합니다.

## 6. SDK 사용법 <a id="chapter-6"></a>

### Offerwall 호출
초기화 성공 이후 'startOfferWallActivity' 키 값으로 그린피 OfferWall을 게재 합니다.
```dart
if(isInit) {  
  greenpChannel.invokeMethod('startOfferWallActivity');  
}
```

### 배너 호출
초기화 성공 이후 'loadGreenpBannerView' 키 값으로 그린피 띠배너 320X50 규격을 호출 합니다.
```dart
bool isBannerLoaded = false;

Future<void> loadBanner() async {  
  try{  
    await greenpChannel.invokeMethod('loadGreenpBannerView');  
    setState(() {  
      isBannerLoaded = true;  
    });  
  }on PlatformException catch(e){  
    print('PlatformException!! : ${e.message}');  
  }  
}

loadBanner();

```
AndroidView의 뷰타입을 'ViewTypeGreenpBanner' 값으로 하고 로드가 완료되면 호출 합니다.
```dart
Container(  
  width: double.infinity,  
  height: 50.0,  
  child: isBannerLoaded ?  
  const AndroidView(  
    viewType: 'ViewTypeGreenpBanner',  
    creationParamsCodec: StandardMessageCodec(),  
  ):const Center(child: Text('No AD!', style: TextStyle(fontSize: 20.0),)),  
),
```

## 7. 파라미터 콜백 설정 <a id="chapter-7"></a>
> 광고 참여가 정상적으로 완료된 경우, 매체사에서 등록 하신 콜백 URL로 암호화키를 전송해 드립니다.
> <pre><b>CallBack url : 매체사 URL</b></pre>
> <pre><b>Method : GET or POST (기본은 GET 방식이나 요청시 POST 방식으로도 가능합니다.</b></pre>
|Ad Parameter|Type|설명|
|----------------|-------------------------------|-----------------------------|
|ads_idx   |`int`    |광고키             |
|ads_name  |`string` |갬페인 타이틀        |
|rwd_cost  |`int`    |매체사에 지급되는 단가 |
|app_uid   |`string` |매체사에 보낸 유저 구분 값 (UserID) |
|gp_key    |`int`    |전환 건에 대한 유니크 값 |
|etc       |`int`    |referrer 값. 매체용 추가 정보(매체 uniq 클릭값 등) etc 대신 원하는 파라미터로 변경가능 |
