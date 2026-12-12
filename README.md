# EarllnClear — 안드로이드 파일 정리 앱

휴대폰 내부 저장소의 파일을 쉽고 안전하게 정리하는 개인용 Android 앱입니다. (Kotlin + Jetpack Compose)

## 기능
| 기능 | 설명 |
|---|---|
| 🔁 중복 파일 | 크기 → 앞부분 해시 → 전체 SHA-256 순서로 비교해 **내용이 완전히 같은** 파일만 찾습니다. 원본으로 보이는 파일(카메라 폴더 > 이름에 (1)이 없는 파일 > 오래된 파일) 1개를 남기고, 그룹 전체를 선택할 수 없게 막아 둡니다. |
| 🐘 대용량 파일 | 50MB / 100MB / 500MB / 1GB 이상 파일을 크기순으로 보여줍니다. |
| 🕰️ 오래된 파일 | 6개월 / 1년 / 2년 / 3년 이상 수정되지 않은 파일을 보여줍니다. |
| 🧹 빈 폴더 · 임시파일 | 빈 폴더(표준 폴더 DCIM·Download 등은 제외)와 `.tmp`, 미완료 다운로드(`.crdownload`, `.part`), 썸네일 캐시를 청소합니다. |
| 📦 APK 정리 | 설치 파일(APK)을 설치된 앱과 비교해 **이미 설치됨 / 예전 버전 / 업데이트 대기 / 설치 안 됨 / 손상**으로 나눕니다. '사용 정보 접근'을 허용하면 앱의 **마지막 사용일**도 보여줍니다. |
| 🗂️ 자동 분류 | 선택한 폴더(하위 폴더 포함, 카메라 폴더는 기본 제외) 바로 아래의 파일을 **종류별 / 날짜(연-월)별 / 종류+날짜별** 하위 폴더로 옮깁니다. 미리보기 후 실행하고, **마지막 분류는 되돌릴 수 있습니다.** |
| 🗑️ 휴지통 | 삭제한 파일은 `/.EarllnClearTrash`로 옮겨지며 **보관 기간(기본 30일) 안에 복원**할 수 있습니다. 기간이 지나면 자동으로 영구 삭제됩니다(앱 실행 시 + 하루 1회 백그라운드). |
| ⚙️ 설정 | 하위 폴더 포함, 카메라 폴더 제외, 날짜 기준(촬영일/수정일), 중복 파일 남길 기준과 최소 크기, 대용량·오래된 기본값, 휴지통 보관 기간(7/30/60/90일), 숨김 폴더 제외, 테마, 앱 버전, 설정 초기화 |

## 안전장치
- 모든 삭제는 확인 창을 거쳐 휴지통으로 옮겨집니다(빈 폴더만 바로 삭제).
- `Android/data`, `Android/obb`, `Android/media` 폴더는 검사하거나 건드리지 않습니다.
- 파일 목록이나 내용은 휴대폰 밖으로 전송되지 않습니다. 인터넷은 **새 버전 확인**(GitHub Releases 조회와 APK 받기)에만 씁니다.

## 설치 방법
1. GitHub 저장소의 **Releases**에서 최신 `EarllnClear-v*.apk`를 휴대폰으로 받아 설치합니다. ("출처를 알 수 없는 앱" 설치를 허용해야 합니다.)
2. 처음 실행하면 **모든 파일 접근 허용**을 켜 주세요.
3. 그 뒤로는 새 버전이 올라오면 앱을 켤 때 안내 창이 뜹니다. **받아서 설치**를 누르면 APK를 받아 설치 화면을 엽니다. (설정 → 앱 정보 → **업데이트 확인**으로 직접 확인할 수도 있습니다)

> **v1.3.0으로 처음 바꿀 때 한 번만:** 예전 Actions 디버그 APK와 서명 키가 달라서 위에 덮어 설치되지 않습니다.
> 기존 앱을 지우고 v1.3.0을 설치해 주세요. 그 뒤로는 같은 키로 서명되어 업데이트가 그대로 설치됩니다.
> 휴지통 파일과 목록은 저장소의 `/.EarllnClearTrash`에 있어서, 앱을 지웠다 다시 설치해도 그대로 남습니다. (앱 설정 값은 기본값으로 돌아갑니다)

## 새 버전 내보내기
1. `app/build.gradle.kts`의 `versionCode`를 1 올리고 `versionName`을 바꿉니다.
2. 커밋한 뒤 같은 이름의 태그를 올립니다: `git tag v1.3.1 && git push origin v1.3.1`
3. **Release APK** 워크플로가 서명된 APK를 Releases에 올립니다. 태그와 `versionName`이 다르면 실패합니다.

### 정식 서명 키 만들기 (처음 한 번)
키는 **저장소에 올리지 않습니다.** PC에서 만들고 GitHub Secrets에만 넣어 둡니다.
```
keytool -genkeypair -v -keystore earllnclear-release.jks -alias earllnclear -keyalg RSA -keysize 4096 -validity 36500
```
- 비밀번호를 정하고, **jks 파일과 비밀번호를 안전한 곳에 백업**해 둡니다. (잃어버리면 다음 버전을 같은 키로 서명할 수 없어 다시 지우고 설치해야 합니다)
- 저장소 **Settings → Secrets and variables → Actions → New repository secret**에 4개를 등록합니다.
  - `KEYSTORE_BASE64`: jks 파일을 base64로 바꾼 값
    - Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("earllnclear-release.jks")) | Set-Clipboard`
    - macOS/Linux: `base64 -w0 earllnclear-release.jks`
  - `KEYSTORE_PASSWORD`, `KEY_PASSWORD`: 정한 비밀번호
  - `KEY_ALIAS`: `earllnclear`

## 직접 빌드
Android Studio로 열거나 다음 명령을 실행합니다.
```
./gradlew assembleDebug
```
요구사항: JDK 17, Android SDK 35 / 최소 지원: Android 8.0 (API 26)
