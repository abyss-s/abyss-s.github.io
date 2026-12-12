# abyss-s.github.io

abyss-s의 개발 블로그. [AstroPaper](https://github.com/satnaing/astro-paper) 테마 기반 (Astro 7).

- Node.js 24 LTS에서 `npm ci`로 의존성을 설치하고 `npm run dev`로 개발 서버를 실행한다.
- `npm run build`로 정적 사이트와 Pagefind 검색 인덱스를 생성한다. 로컬에서 검색까지 확인하려면 빌드 후 `npm run preview`를 실행한다.
- 글은 `src/content/posts/`에 저장하고 frontmatter의 `pubDatetime`으로 게시일을 지정한다.
- 작업은 새 브랜치에서 시작한다. CI가 `develop`과 `main` 대상 PR을 검사하며 GitHub Pages는 `main`에서 배포한다.
- 저장소 작업과 글 작성 규칙은 [AGENTS.md](AGENTS.md)를 참고한다.

## Google Analytics

1. GA4 관리 화면에서 웹 데이터 스트림을 만들고 `G-`로 시작하는 측정 ID를 복사한다.
2. 그 스트림의 **향상된 측정 → 페이지 조회 → 고급 설정**에서 **브라우저 방문 기록 이벤트에 따른 페이지 변경사항**을 켠다. Astro에서 글을 이동하면 Google 태그가 조회를 자동으로 집계한다.
3. `astro-paper.config.ts`의 `site.googleAnalyticsId`에 측정 ID를 넣는다. 태그는 측정 ID가 있는 프로덕션 빌드에서만 추가된다.
4. 배포 후 [DebugView](https://developers.google.com/analytics/devguides/collection/ga4/single-page-applications#verify_your_measurement_setup)에서 홈, 글, 뒤로 가기마다 `page_view`가 한 번씩 기록되는지 확인한다.
