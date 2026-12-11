# abyss-s.github.io

abyss-s의 개발 블로그. [AstroPaper](https://github.com/satnaing/astro-paper) 테마 기반 (Astro 7).

- Node.js 24 LTS에서 `npm ci`로 의존성을 설치하고 `npm run dev`로 개발 서버를 실행한다.
- `npm run build`로 정적 사이트와 Pagefind 검색 인덱스를 생성한다. 로컬에서 검색까지 확인하려면 빌드 후 `npm run preview`를 실행한다.
- 글은 `src/content/posts/`에 저장하고 frontmatter의 `pubDatetime`으로 게시일을 지정한다.
- 작업은 새 브랜치에서 시작한다. CI가 `develop`과 `main` 대상 PR을 검사하며 GitHub Pages는 `main`에서 배포한다.
- 저장소 작업과 글 작성 규칙은 [AGENTS.md](AGENTS.md)를 참고한다.
