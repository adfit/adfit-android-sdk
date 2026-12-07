## AdFit 시작하기

* 최신 버전의 AdFit SDK 사용을 권장합니다. [![AdFit SDK](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fdevrepo.kakao.com%2Fnexus%2Fcontent%2Fgroups%2Fpublic%2Fcom%2Fkakao%2Fadfit%2Fads-base%2Fmaven-metadata.xml&query=%2Fmetadata%2Fversioning%2Flatest&label=AdFit%20SDK&color=brightgreen)](https://github.com/adfit/adfit-android-sdk/releases)
* 최신 버전의 [Android Studio](https://developer.android.com/studio/) 사용을 권장합니다.
* 최신 버전의 [Kotlin](https://developer.android.com/kotlin/) 사용을 권장합니다.
* AdFit SDK는 [Android 5.0(Lollipop, API Level 21)](https://developer.android.com/about/versions/android-5.0) 이상 기기에서 동작합니다.
* AdFit SDK의 API는 메인 스레드(UI 스레드)에서 호출하시기 바랍니다. 앱으로 전달되는 콜백(광고 수신 결과, 노출·클릭 이벤트 등)도 메인 스레드에서 호출됩니다.


### 광고단위 ID 발급받기

광고를 수신하기 위해서는 먼저 [AdFit 플랫폼](https://adfit.kakao.com)에서 앱을 등록하고 광고단위 ID를 발급받아야 합니다.<br/>
아래의 웹 사이트에서 앱을 등록하고 광고단위 ID를 발급 받을 수 있습니다.<br/>
* AdFit 플랫폼 : [https://adfit.kakao.com](https://adfit.kakao.com)


### 프로젝트에 AdFit SDK 추가하기

AdFit SDK를 추가하는 방법은 다음과 같습니다.

> 빌드 스크립트는 사용 중인 DSL에 따라 **Kotlin DSL(`build.gradle.kts`)** 또는 **Groovy DSL(`build.gradle`)** 예시 중 하나를 선택해 적용하세요.

1. 먼저 `settings.gradle(.kts)` 파일의 `dependencyResolutionManagement` 하위 `repositories` 항목에 Maven repository를 추가합니다.

   Kotlin DSL — `settings.gradle.kts`
    ```kotlin
    dependencyResolutionManagement {
        repositories {
            google()
            mavenCentral()
            maven { url = uri("https://devrepo.kakao.com/nexus/content/groups/public/") }
        }
    }
    ```

   Groovy DSL — `settings.gradle`
    ```gradle
    dependencyResolutionManagement {
        repositories {
            google()
            mavenCentral()
            maven { url 'https://devrepo.kakao.com/nexus/content/groups/public/' }
        }
    }
    ```

   > 최상위 `build.gradle(.kts)`의 `allprojects` 하위에서 저장소를 관리하는 기존 프로젝트라면, `settings`에 추가해도 무시되므로(`RepositoriesMode` 기본값 `PREFER_PROJECT`) 해당 `allprojects`의 `repositories` 항목에 추가하세요.

2. App 모듈 `build.gradle(.kts)` 파일에 최신 버전의 AdFit SDK를 추가합니다.

   > 최신 버전과 변경 내역은 [릴리즈](https://github.com/adfit/adfit-android-sdk/releases) 또는 [Change Log](CHANGELOG.md)에서 확인할 수 있습니다.

   AdFit SDK를 추가하면 Kotlin 표준 라이브러리(`kotlin-stdlib`)와 Google Play 서비스 광고 ID 라이브러리(`play-services-ads-identifier`) 등 SDK가 사용하는 라이브러리도 함께 추가됩니다.
   최신 버전 사용을 권장하며, 아래 예시처럼 버전을 지정해 추가할 수 있습니다. 버전과 설정 방법은 아래 문서를 참고하시기 바랍니다.
   * Kotlin 설정 방법: [https://kotlinlang.org/docs/tutorials/kotlin-android.html](https://kotlinlang.org/docs/tutorials/kotlin-android.html)
   * 기존 앱에 Kotlin 설정 방법: [https://developer.android.com/kotlin/add-kotlin](https://developer.android.com/kotlin/add-kotlin)
   * Google Play Service SDK 설정 방법: [https://developers.google.com/android/guides/setup](https://developers.google.com/android/guides/setup)

   > Kotlin을 사용하는 앱은 Kotlin 2.1.0 이상으로 빌드해야 합니다. 이전 버전으로 빌드하면 SDK와 함께 추가되는 Kotlin 표준 라이브러리를 읽지 못해 컴파일 오류가 발생합니다.

   Kotlin DSL — `build.gradle.kts`
    ```kotlin
    dependencies {
        // recommended :: AdFit SDK 추가 시 함께 추가되는 의존성으로, 최신 버전 사용을 권장
        implementation("org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version")
        implementation("com.google.android.gms:play-services-ads-identifier:$play_service_version")

        // required :: AdFit SDK
        implementation("com.kakao.adfit:ads-base:$adfit_version")
    }
    ```

   Groovy DSL — `build.gradle`
    ```gradle
    dependencies {
        // recommended :: AdFit SDK 추가 시 함께 추가되는 의존성으로, 최신 버전 사용을 권장
        implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"
        implementation "com.google.android.gms:play-services-ads-identifier:$play_service_version"

        // required :: AdFit SDK
        implementation "com.kakao.adfit:ads-base:$adfit_version"
    }
    ```
3. 설정 후, 툴바의 Sync Project with Gradle Files를 눌러 변경사항을 반영합니다.


## 광고 추가하기

앱에 광고를 노출하기 위해서는 광고유형에 따라 앱 화면에 광고를 추가하는 과정이 필요합니다.<br/>
[AdFit 플랫폼](https://adfit.kakao.com)에서 설정한 광고유형에 따라 아래 문서를 참고하시기 바랍니다.
* [배너 광고 시작하기](BANNERAD.md)
* [네이티브 광고 시작하기](NATIVEAD.md)
* [비즈보드 광고 시작하기](BIZBOARDAD.md)
* [앱 전환 광고 시작하기](app-transition-ad.md)
* [앱 종료 광고 시작하기](app-exit-ad.md)
* [WebView 내에서 광고 시작하기](WEBVIEWAD.md)


## FAQ


### Q1. 광고 영역이 비어보입니다. 버그 아닌가요?

최초 광고를 서버로부터 수신하여 로딩하기 전 까지는 시간이 걸리기 때문에 잠시 비어있을 수 있습니다.
광고를 노출하는 시점에 [AdFit 플랫폼](https://adfit.kakao.com)에서 설정한 크기에 맞춰 영역의 크기가 조절되며,
최초 광고를 수신한 이후에는 새로운 광고를 요청 중이거나 로딩에 실패해도 이전 광고를 계속 보여주게 됩니다.
광고 로딩 완료 또는 로딩 실패할 때에 대한 처리가 필요한 경우, 리스너를 등록하여 각 시점에 맞게 처리하시면 됩니다.

### Q2. 광고 수신이 되지 않을때는 어떻게 하나요?

AdFit은 유효 광고의 100% 노출을 보장하지 않습니다. 유효 광고 노출율은 송출 가능한 광고의 총 수량과 광고 호출수에 따라 달라지게 됩니다.
광고의 총 수량은 한정되어 있으나, 이에 비해 광고의 호출수가 많기 때문에 유효 광고의 수신에 실패하는 경우가 자주 발생할 수 있습니다.
또한 시간대나 앱의 종류, 날짜에 따라서도 노출 가능한 광고의 수가 달라질 수 있습니다.

### Q3. 3.0.0 이후 버전에서 오류 코드는 어떻게 되나요?

광고 수신 리스너의 에러 콜백에서 받을 수 있는 오류 코드는 아래와 같습니다.

code | 발생 상황
-----|--------------
202  | 네트워크 또는 서버 오류로 광고 요청에 실패한 경우 발생하는 에러
301  | 광고단위 ID와 광고유형이 맞지 않거나, 유효하지 않은 광고 응답을 받은 경우 발생하는 에러
302  | 요청에는 성공했으나 노출 가능한 광고가 없는 경우 발생하는 에러 (NO_AD)
501  | WebView 로딩 실패 등 배너 광고 렌더링에 실패한 경우 발생하는 에러
601  | SDK 내부에서 발생한 에러

### Q4. ProGuard(R8)를 적용할 때 별도 설정이 필요한가요?

필요하지 않습니다. AdFit SDK에는 Consumer ProGuard Rules가 포함되어 있어,
앱에서 R8(`minifyEnabled`/`isMinifyEnabled`)을 적용하면 자동으로 함께 반영됩니다.
앱의 `proguard-rules.pro`에 AdFit 관련 규칙을 추가하지 않으셔도 됩니다.

### Q5. 앱 매니페스트에 권한을 추가해야 하나요?

필요하지 않습니다. AdFit SDK에 필요한 아래 권한은 SDK의 매니페스트에 포함되어 있어, 빌드 시 앱의 매니페스트에 자동으로 병합됩니다.
* `android.permission.INTERNET`
* `android.permission.ACCESS_NETWORK_STATE`
* `com.google.android.gms.permission.AD_ID` (광고 ID)

> 위 권한은 SDK 버전에 따라 추가되거나 삭제될 수 있습니다.

AdFit SDK를 사용하면 앱 매니페스트에 `AD_ID` 권한이 포함되므로, Google Play Console에서 광고 ID 사용 여부를 선언할 때 이 점을 반영하시기 바랍니다.
