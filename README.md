# MindSoft Android SDK Maven Repository

MindSoft 안드로이드 SDK를 Gradle 의존성으로 배포하는 **공개 Maven 저장소**입니다.
보호판(DexGuard) AAR 을 Maven 레이아웃으로 호스팅하며, 소비 앱은 **토큰 없이** 좌표로 의존합니다.

## 사용법 (연동 앱)

`settings.gradle` (또는 `build.gradle`) 의 repositories 에 아래 저장소를 추가합니다:

```gradle
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url "https://raw.githubusercontent.com/mindsoftlab-dev/maven-repo/main/" }
    }
}
```

앱 `build.gradle` 의 dependencies 에 좌표를 추가합니다:

```gradle
implementation "io.mindsoftware:wm-sdk:<version>"
```

- **토큰·인증 불필요** (public repo 의 raw 경로 제공)
- 버전 목록은 [`io/mindsoftware/wm-sdk/`](io/mindsoftware/wm-sdk/) 경로에서 확인

## 수록 아티팩트

| groupId | artifactId | 설명 |
|---|---|---|
| `io.mindsoftware` | `wm-sdk` | wm-sdk (보호판 AAR) |

## 레이아웃

```
io/mindsoftware/wm-sdk/<version>/
  ├ wm-sdk-<version>.aar
  ├ wm-sdk-<version>.pom
  └ maven-metadata.xml
```
