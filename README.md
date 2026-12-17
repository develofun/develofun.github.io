# develofun 놀이터 (develofun.github.io)

https://develofun.github.io/ 메인 페이지입니다. 각 앱은 자기 저장소에서 하위 경로로 배포됩니다.

| 경로 | 저장소 |
|---|---|
| `/` | 이 저장소 |
| `/memory-playground/` | [memory-playground](https://github.com/develofun/memory-playground) |
| `/woori-when/` | [woori-when](https://github.com/develofun/woori-when) |

## 검색·AI 노출용 파일
사이트 전체에 하나씩만 있어야 해서 모두 이 저장소 루트에 둡니다 (앱 저장소에 두면 인정되지 않음).

- `robots.txt`: 모든 크롤러 허용, sitemap 위치
- `sitemap.xml`: 검색엔진에 알리는 페이지 목록과 수정 날짜
- `llms.txt`: AI가 읽는 사이트·앱 소개
- `index.html`의 `naver-site-verification`, `google-site-verification` 태그: 네이버 서치어드바이저·Google Search Console 소유 확인용. **지우면 안 됩니다.**

## 페이지를 바꿀 때 같이 고칠 것

### 앱 페이지 내용을 크게 바꿨을 때
(기능 추가·삭제, 소개 글이나 제목·설명 변경. 버그 수정이나 작은 문구 수정은 해당 없음)
1. `sitemap.xml`에서 그 페이지의 `<lastmod>`를 바꾼 날짜(YYYY-MM-DD)로 고칩니다.
2. 기능이 바뀌었다면 `llms.txt`의 앱 설명도 고칩니다.
3. 앱 저장소의 `index.html`에서 같이 확인할 것:
   - 소개 글: 모일날 `#intro`, 기억력 놀이터 `#about` (JS를 실행하지 않는 크롤러는 이 글만 읽음)
   - `description` 메타, 구조화 데이터(`application/ld+json`)의 `description`·`featureList`
4. 메인 페이지(이 저장소 `index.html`)의 앱 카드 설명도 맞춥니다.

### 새 앱을 추가할 때
1. `index.html`의 `.apps`에 앱 카드를 추가합니다 (방법은 파일 안 주석 참고).
2. `index.html` 구조화 데이터의 `ItemList`에 앱을 추가합니다.
3. `sitemap.xml`에 앱 주소(개인정보 안내 페이지가 있으면 그것도)를 추가합니다.
4. `llms.txt`의 `## 앱`과 `## 개인정보`에 추가합니다.
5. 앱 저장소의 `index.html`에 canonical, og 태그, 구조화 데이터, 정적 소개 글을 넣습니다 (기존 두 앱 참고).
6. 네이버 서치어드바이저에서 새 주소로 "웹 페이지 수집 요청"을 합니다.

### 공유 이미지 (og.png, 1200×630)
앱 이름이나 핵심 문구가 바뀌면 다시 만듭니다. 위치: 이 저장소 `images/og.png`, 각 앱 저장소의 `public/og.png`(모일날)·`web/og.png`(기억력 놀이터).
카카오톡은 이미지를 캐시하므로, 바꾼 뒤 [카카오 공유 디버거](https://developers.kakao.com/tool/debugger/sharing)에서 캐시를 지웁니다.

## 배포
`main`에 푸시하면 GitHub Pages가 바로 배포합니다 (1~2분).
