# nabul releases

nabul(회의 녹음·전사 앱)의 설치 파일만 올리는 공개 배포 저장소임. 소스 코드는 비공개 저장소에 있고 여기에는 없음. 이슈는 받지 않음.

## 받기

[최신 Release](https://github.com/zsgg/nabul-releases/releases/latest)에서 로그인 없이 받음.

| 파일 | 대상 |
| --- | --- |
| `nabul-mac-<태그>.dmg` | macOS(Apple Silicon) |
| `nabul-android-<태그>.apk` | Android 12 이상(arm64) |

Release 노트의 sha256으로 받은 파일을 확인할 수 있음(`shasum -a 256 <파일>`).

## Mac 설치

1. dmg를 열고 nabul을 Applications로 끌어 놓음.
2. 개인용 ad-hoc 서명이고 Apple 공증을 받지 않았음. 처음 열 때 Gatekeeper가 막으면 시스템 설정 → 개인정보 보호 및 보안에서 "그래도 열기"를 누름.
3. 새 버전은 같은 방법으로 덮어 설치함. 이미 허용한 마이크·시스템 오디오 녹음 권한은 그대로 남음.

## Android 설치(사이드로드)

1. 폰 브라우저로 APK를 받아 엶.
2. 처음이면 그 브라우저에 "출처를 알 수 없는 앱 설치"를 허용함.
3. 새 버전은 이전 버전을 지우지 않고 그 위에 설치함. 같은 서명 키로 서명해 업데이트로 깔리고 데이터와 로그인이 남음.

앱은 스스로 업데이트하지 않음. 새 Release가 나오면 위 방법으로 받아 설치함.
