<pre>SDK 최신버전은 3.1.1 입니다.</pre>

# build.gradle 설정

build.gradle 파일에 아래의 내용을 추가합니다.

[Project script]
<pre><code>allprojects {
    repositories {
        ...
        maven {
            url "https://nexus.adforus.com/repository/greenp/"
        }
    }
}</code></pre>

[Module script]
<pre><code>dependencies {
    ...
    // adid 사용을 위해 필요
    implementation 'com.google.android.gms:play-services-ads-identifier:18.0.1'
    // UI 구성을 위해 필요
    implementation 'androidx.appcompat:appcompat:1.4.1'
    implementation 'com.google.android.material:material:1.6.0'

    // 가이드 문서 내 최신버전 참고
    implementation 'com.adbc.sdk.greenp.v3:greenp_v3:3.x.x@aar'
}</code></pre>

<br><br>

# AndroidManifest.xml 설정
개인 식별과 리워드 적립을 위해 아래의 권한이 필요합니다. 권한 설정이 되지 않는 경우
SDK를 사용할 수 없습니다.

<pre><code>&lt;uses-permission android:name="android.permission.INTERNET"/&gt;
&lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/&gt;
&lt;uses-permission android:name="com.google.android.gms.permission.AD_ID"/&gt;

&lt;!-- CS 첨부파일 등록을 위해 외부 파일 접근권한이 필요합니다. api level에 따라 선택해서 선언해주세요. --&gt;
&lt;!-- targetSdk 32 이하 --&gt;
&lt;uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/&gt;
&lt;!-- targetSdk 33 이상 --&gt;
&lt;uses-permission android:name="android.permission.READ_MEDIA_IMAGES"/&gt;</code></pre>

### HTTP 트래픽 허용 관련
그린피 SDK 에서는 HTTPS 를 사용하고 있지 않습니다. 따라서 SDK의 AndroidManifest.xml 을 통해 아래의 내용을 포함하고 있습니다.<br>
(그린피에서는 많은 광고사를 실시간으로 연동하고 있어 여러 도메인이 추가/삭제 될 수 있습니다. 가급적 모든 HTTP 트래픽의 허용을 권장드립니다.)

<pre><code>&lt;application
...
android:usesCleartextTraffic="true"&gt;
...
&lt;application/&gt;</code></pre>

앱의 보안을 위해 HTTP 프로토콜을 허용하지 않고자 하시는 경우 usesCleartextTraffic 을 false 로 변경 후 
<br>
network_security_config.xml 에 아래의 도메인을 예외사항으로 추가해주세요.<br>
(허용이 필요한 도메인의 목록은 예고없이 추가/삭제 될 수 있습니다.)

<pre><code>&lt;domain includeSubdomains="true"&gt;greenp.kr&lt;/domain&gt;
&lt;domain includeSubdomains="true"&gt;decaffeine.net&lt;/domain&gt;
&lt;domain includeSubdomains="true"&gt;adboost.co.kr&lt;/domain&gt;</code></pre>

<br><br>

# Proguard 설정

<pre>-keep class com.adbc.sdk.greenp.v3.** { *; }
-dontwarn com.adbc.sdk.greenp.v3.**</pre>

<br><br>

# SDK 초기화

### init 호출

앱의 최초 실행 부분에서 SDK 를 초기화 합니다. ( ex. Application, MainActivity 등 )

<pre>/**
* @params
*   - Context context
*   - String appCode ( 발급받은 매체 코드 )
*   - String appUid( 매체사 유저 아이디 )
*   - OnGreenpRewardListener listener
* */
GreenpReward.init(Context context, String appCode, String appUid, GreenpReward.OnGreenpRewardListener listener);</pre>

※ 유저 구분값 생성 규칙
1. 각각의 유저별 고유한 값을 이용해야 합니다.
2. 개인정보 및 ADID는 사용할 수 없습니다. ( 암호화 후 사용 가능 )
3. 한글, 특수문자, 공백은 반드시 URL 인코딩 후 사용하셔야 합니다.

### OnGreenpRewardListener 결과 값

SDK 초기화 시 결과 값을 listener 로 전달합니다.

<pre>/**
* @params
*   - boolean result
*   - String msg( 초기화 실패 시 에러 메시지 )
* */
public void onResult(boolean result, String msg){ ... }</pre>

### OfferwallBuilder

OnGreenpRewardListener 를 통해 SDK 초기화에대한 성공을 리턴받으면 OfferwallBuilder 객체를 가져옵니다.
<pre>OfferwallBuilder builder = GreenpReward.getOfferwallBuilder();

//필요한 경우 매체 고유키를 등록합니다. ( 광고 참여에 대한 postback 전송 시 전달될 리퍼러 )
builder.setAppUniqKey(String appUniqKey);
//GreenpReward.getOfferwallBuilder().setAppUniqKey(String appUniqKey);

//그린피의 기본 폰트설정 사용여부를 설정합니다. 
//true로 설정한 경우 그린피 기본폰트, false로 설정한 경우 시스템폰트를 적용합니다. ( 기본값 false )
builder.useGreenpFontStyle(boolean use);</pre>

# SDK 사용법

### Offerwall 호출

Greenp Offerwall Activity 를 호출합니다.

<pre>//오퍼월 호출
builder.showOfferwall(Activity activity);</pre>

### 배너 호출

Activity가 아닌 띠, native, popup 형태의 배너를 이용하고자 하는 경우 호출합니다.

#### 배너 요청 함수

<pre>/**
* @params
*   - Activity activity
*   - int bannerType ( 배너 형태 - OfferwallBuilder.BANNER_320x50, OfferwallBuilder.BANNER_POPUP, 
*      OfferwallBuilder.BANNER_MINI, OfferwallBuilder.BANNER_FRAGMENT )
*   - OnRequestBannerListener listener
* */
builder.requestBanner(Activity activity, int bannerType, OfferwallBuilder.OnRequestBannerListener listener);</pre>

#### 배너 요청 결과 함수

<pre>/**
* @params
*   - boolean result
*   - String errMsg (실패 시 에러 메시지 )
*   - GreenpBanner banner ( 배너정보 클래스 )
* */
interface OnRequestBannerListener.onResult(boolean result, String errMsg, GreenpBanner banner)</pre>

#### 배너 요청 결과로 전달받은 GreenpBanner class

<pre>/**
* @method
*   - View getView() ( 띠, 미니배너 요청 시 배너 view를 반환 )
*   - View getFragment() ( 오퍼월 Fragment 요청 시 Fragement 를 반환 )
*   - void showPopupBanner ( popup 배너 요청 시 팝업배너 호출 )
* */
class GreenpBanner</pre>
