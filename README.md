# zwolf.org

[zwolf.org](https://zwolf.org) 개인 블로그. [Astro](https://astro.build) 블로그 예제로 만들었고, `main`에 푸시하면 GitHub Actions(`.github/workflows/deploy.yml`)가 빌드해 GitHub Pages에 배포한다.

## 글 쓰기

`src/content/blog/<slug>.md`를 만든다. 주소는 `/blog/<slug>/`가 된다.

```markdown
---
title: '제목'
description: '한 줄 설명'
pubDate: '2026-12-05'
---
```

이미지는 `src/assets/`에 두고 글에서 상대 경로로 넣는다.

## 로컬에서 보기

Node.js 22.23.4 이상과 pnpm이 필요하다.

```bash
pnpm install
pnpm dev       # http://localhost:4321
pnpm build     # dist/에 결과물
pnpm preview
```

## 구성

- `src/consts.ts` - 사이트 제목·소개·링크
- `public/` - 파비콘, `CNAME`, 네이버 서치어드바이저 확인 파일(`naver*.html`)
