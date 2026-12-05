# Shaburing Studio 홈페이지

GitHub Pages로 https://pys-gozi.github.io 에 공개되는 정적 페이지 (Claude가 만들고 고침).

| 파일 | 내용 |
|---|---|
| `index.html` | 스튜디오 홈 (게임 목록·문의) |
| `fruit-stroll/privacy.html` · `privacy-en.html` | Fruit Stroll 개인정보 처리방침 (한국어·영어). 게임 설정 '개인정보 처리방침'과 Play Console에 넣는 주소 |
| `licenses.html` | 오픈소스 라이선스 (게임 설정 '만든 사람들' → '오픈소스 라이선스') |
| `assets/` | 공통 스타일, 로고 글꼴(Fredoka, SIL OFL — `OFL-Fredoka.txt`) |
| `app-ads.txt` | (나중에) AdMob 계정이 생기면 맨 위에 추가 |

새 게임이 생기면 `게임이름/privacy.html`을 같은 모양으로 추가하고 `index.html`에 카드 하나를 더함.
게임의 광고·결제·수집 정보가 바뀌면 처리방침도 같이 고치고 시행일을 바꿀 것.
**`assets/style.css`를 고치면 모든 페이지의 `style.css?v=숫자`를 하나 올릴 것** (폰 브라우저가 예전 스타일을 10분쯤 기억해서 새 글과 옛 모양이 섞여 보임).
영어는 한국어 아랫줄에 `<span class="en">`으로 (한 줄에 붙여 쓰면 영어 단어가 이름처럼 보임).
