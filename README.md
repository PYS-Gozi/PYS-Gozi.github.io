# BURING Labs 홈페이지 (예전 이름 Shaburing Studio, 2026-12-11 바꿈)

GitHub Pages로 https://pys-gozi.github.io 에 공개되는 정적 페이지 (Claude가 만들고 고침).

| 파일 | 내용 |
|---|---|
| `index.html` | 스튜디오 홈 (게임 목록·문의) |
| `fruit-stroll/privacy.html` · `privacy-en.html` | Fruit Stroll 개인정보 처리방침 (한국어·영어). 게임 설정 '개인정보 처리방침'과 Play Console에 넣는 주소 |
| `sudoku/privacy.html` · `privacy-en.html` | 스도쿠 개인정보 처리방침 (한국어·영어). Play Console과 게임 설정에 넣는 주소 |
| `licenses.html` | 오픈소스 라이선스 (게임 설정 '만든 사람들' → '오픈소스 라이선스') |
| `assets/` | 공통 스타일, 로고 글꼴(Fredoka 굵게에서 로고 글자만 남긴 `buring-logo.woff2` = Fruit Stroll 인트로와 같은 파일, SIL OFL — `OFL-Fredoka.txt`) |
| `app-ads.txt` | AdMob 광고 판매자 확인 (게시자 번호 pub-9201043280690887, Fruit Stroll·스도쿠 같은 계정). Play Console의 '개발자 웹사이트'를 https://pys-gozi.github.io 로 해야 AdMob이 찾음. 맨 위(루트)에 있어야 함 |

새 게임이 생기면 `게임이름/privacy.html`을 같은 모양으로 추가하고 `index.html`에 카드 하나를 더함.
개인정보 처리방침 같은 문서 페이지는 `<body class="doc">` 틀을 씀 (`style.css` 아래쪽 `.doc-*`): 세로 줄 3개(바깥 선·번호 / 점 / 본문)에 맞추고,
항목은 `doc-sec`(번호 `doc-num` + 내용), 목록은 `doc-list`, 표 대신 `doc-rows`(목적·기간 두 줄). 본문은 왼쪽 맞춤(양쪽 맞춤은 한국어 낱말 사이가 벌어져서 안 씀).
새 문서는 `sudoku/privacy.html`을 본떠 만들기.
게임의 광고·결제·수집 정보가 바뀌면 처리방침도 같이 고치고 시행일을 바꿀 것.
**`assets/style.css`를 고치면 모든 페이지의 `style.css?v=숫자`를 하나 올릴 것** (폰 브라우저가 예전 스타일을 10분쯤 기억해서 새 글과 옛 모양이 섞여 보임).
영어는 한국어 아랫줄에 `<span class="en">`으로 (한 줄에 붙여 쓰면 영어 단어가 이름처럼 보임).
