# V50 NaviDock · S24+ 원격 대시보드

LG V50 NaviDock 앱의 원격 대시보드 한 장짜리 페이지입니다.

- 주소: https://gogong722-boop.github.io/v50-navidock-web/ (GitHub Pages)
- CDN: https://cdn.jsdelivr.net/gh/gogong722-boop/v50-navidock-web@main/index.html
- 개인 데이터는 이 저장소에 없습니다. 화면에 표시할 상태는 브라우저가 V50이 올린 Firebase 경로에서 직접 읽고,
  **26자 비밀키는 각 기기의 localStorage에만** 저장됩니다.
- 사용법: 페이지를 열고 V50 앱 → 원격 동기화 → 동기화 비밀키에서 복사한 26자를 붙여넣기 → 홈 화면에 추가.

## 네이버앱 중계 페이지 (naver.html)

카카오톡 등에서 링크를 눌렀을 때 네이버앱(`com.nhn.android.search`) 인앱 브라우저로 여는 중계 페이지입니다. 개인 데이터는 없습니다.

- 기본 링크: https://gogong722-boop.github.io/v50-navidock-web/naver.html
- 임의 주소: `https://gogong722-boop.github.io/v50-navidock-web/naver.html?u=` + `encodeURIComponent(주소)` (`?url=`도 동일, `http://`·`https://`만 허용)
- 카카오톡 미리보기 이미지: `naver-og.png` (1200×630)

## OTA (v1.3.0부터)

- 버전 정보: https://gogong722-boop.github.io/v50-navidock-web/ota/version.json
- APK: `ota/CarAutoNavigator-<버전>-debug.apk` (version.json 의 `apk`·`sha256`·`size` 와 일치해야 앱이 설치 대기에 올립니다)
- 새 버전을 낼 때: APK를 `ota/`에 올리고 `ota/version.json` 의 versionCode·versionName·sha256·size 를 고친 뒤 커밋·푸시합니다.
