# 창지단 앱 런처 (설치형 웹앱)

국립순천대학교 창업지원단 웹앱들을 휴대폰 홈 화면처럼 아이콘으로 모아 둔 런처입니다.
GitHub Pages에 올리면 휴대폰·PC에 앱처럼 설치할 수 있습니다.

## 들어 있는 파일

- index.html : 런처 화면 (아이콘·독·편집·백업·앱 설치 버튼)
- manifest.webmanifest : 앱 이름·아이콘·색 정보
- sw.js : 설치와 빠른 실행을 위한 서비스 워커
- icons/ : 앱 아이콘 (192, 512, 마스커블 512, 아이폰용 180, 파비콘)

## GitHub Pages에 올리는 방법

1. GitHub에서 New repository → 이름 예: `scnu-launcher` → Create
2. Add file → Upload files → 이 폴더의 파일과 icons 폴더를 통째로 끌어다 놓기 → Commit
3. Settings → Pages → Branch를 `main`, 폴더를 `/ (root)`로 선택 → Save
4. 1~2분 뒤 `https://<깃허브아이디>.github.io/scnu-launcher/` 주소로 접속
5. 화면의 ‘앱 설치’ 버튼을 누르면 설치됩니다 (아이폰은 Safari 공유 → 홈 화면에 추가)

## 주의

- GitHub Pages는 공개 사이트입니다. 주소를 아는 사람은 누구나 런처와 기본 링크 목록을 볼 수 있으니
  관리자 비밀번호 같은 정보는 index.html이나 메모 칸에 적지 마세요.
- 앱에서 추가·수정한 아이콘은 그 기기 브라우저에만 저장됩니다. 기기 간에 맞추려면 ‘백업’ 코드를 복사해 붙여넣으세요.
- 모든 사람에게 기본으로 보일 목록을 바꾸려면 index.html 안의 `DEFAULTS` 목록을 고치세요.
- index.html을 고쳐 다시 올릴 때는 sw.js의 `CACHE` 버전 숫자를 하나 올려 주세요.
