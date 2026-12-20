# TripleHome

Triple J Apps 공식 앱 소개 페이지 — https://chungjaehong.github.io/TripleHome/

- `index.html` — Triple J Apps 브랜드 소개와 6개 앱 요약 카드
- `pixel-art.html`, `weapon-origami.html`, `bible-companion.html`, `daily-english.html`, `daily-sutra.html`, `daily-health.html` — 앱별 상세 페이지
- `en/` — 같은 7개 페이지의 영어 버전 (`index.html`, 앱별 상세 6개). 헤더의 `KO / EN` 토글로 전환하며, 한국어 페이지는 `localStorage.tj-lang`이 없고 브라우저 언어가 한국어가 아니면 `/en/`으로 자동 이동합니다. `hreflang`(ko/en/x-default)로 연결됩니다.
- `*-privacy.html` — 앱별 개인정보처리방침 (Google Play 등록용, 삭제 금지)
- `robots.txt`, `sitemap.xml` — 검색엔진 색인용
- `assets/apps/` — 앱 아이콘, OG 이미지, 로고

정적 HTML 사이트입니다. 별도 빌드 없이 main 브랜치에 푸시하면 GitHub Pages가 그대로 배포합니다.
