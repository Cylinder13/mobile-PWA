# 스타레일 DB 모바일(PWA) · GitHub 동기화 설정 가이드

이 폴더(`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`)는 **오프라인 실행을 지원하는 단독 PWA 웹앱**입니다.
처음 한 번만 인터넷이 켜진 상태에서 열어 홈 화면에 설치해 두면, 이후에는 **비행기 모드나 인터넷이 없는 환경에서도** 앱처럼 전체화면으로 열리고 자막을 수정·검토할 수 있습니다.

## 1. 데이터 저장용 비공개 저장소 & PAT 발급
1. GitHub에서 **Private(비공개)** 저장소를 하나 만듭니다. (예: `hsr-db-sync`)
2. GitHub 프로필 → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
3. **Only select repositories**에서 방금 만든 저장소만 선택하고, **Repository permissions → Contents**를 **Read and write**로 설정합니다.
4. 발급된 `github_pat_...` 토큰을 복사합니다.

## 2. PC에서 첫 업로드
1. `run_app.bat`을 실행하고 뷰어 상단 **GitHub 동기화** 버튼을 누릅니다.
2. `owner`, `repo`, `branch`(`main`), `path`(기본: `profiles/<프로필명>/final.json`), `PAT 토큰`을 입력하고 **설정 저장**을 누릅니다.
3. **GitHub에 올리기**를 눌러 첫 `final.json`을 업로드합니다.

## 3. 모바일 PWA 설치 (오프라인 사용 가능)
1. GitHub에 **별도 저장소**(예: `hsr-mobile-viewer`)를 만들고 이 폴더 안의 5개 파일(`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`)을 루트에 업로드합니다.
   - 이 파일들에는 토큰이나 대사 데이터가 전혀 들어있지 않아 무료 GitHub Pages로 공개해도 안전합니다.
2. 해당 저장소 **Settings → Pages → Build and deployment**에서 `Source: Deploy from a branch`, `Branch: main / (root)`로 저장합니다.
3. 생성된 `https://<아이디>.github.io/<저장소명>/` 주소를 스마트폰 브라우저(Chrome / Safari)로 엽니다.
4. 브라우저 메뉴에서 **앱 설치** 또는 **홈 화면에 추가**를 누르면 아이콘이 생깁니다.
5. 앱을 열고 오른쪽 위 **동기화/설정**에 PC와 같은 `owner / repo / branch / path`와 `PAT 토큰`을 입력한 뒤 **받아오기·병합**을 누릅니다.
   - 이후에는 **인터넷이 꺼져 있어도** 홈 화면 아이콘으로 바로 열리고 검토할 수 있으며, 인터넷이 연결됐을 때만 `받아오기·병합` / `GitHub에 올리기`를 누르면 PC와 3-way 병합됩니다.

## (선택) APK 파일로 변환하고 싶다면
위 GitHub Pages 주소를 [PWABuilder](https://www.pwabuilder.com/)에 입력하면 별도 안드로이드 스튜디오 설치 없이 `.apk` 패키지로 내려받을 수 있습니다.
