# zwolf.org

[zwolf.org](https://zwolf.org) 개인 블로그. [Astro](https://astro.build)와 [AstroPaper](https://github.com/satnaing/astro-paper) 테마를 기반으로 구성했으며, `main`에 푸시하면 GitHub Actions(`.github/workflows/deploy.yml`)가 빌드해 GitHub Pages에 배포한다.

## 글 쓰기

`src/content/posts/<slug>.md`를 만든다. 주소는 `/posts/<slug>/`가 된다.

```markdown
---
title: '제목'
description: '한 줄 설명'
pubDatetime: 2026-12-05T15:00:00+09:00
tags:
  - tag1
---
```

이미지는 `src/assets/images/`에 두고 글에서 상대 경로로 넣는다.

## 로컬에서 보기

Node.js 22.23.4 이상과 pnpm이 필요하다.

```bash
pnpm install
pnpm dev       # http://localhost:4321
pnpm build     # dist/에 결과물과 Pagefind 검색 인덱스 생성
pnpm preview
```

## 구성

- `astro-paper.config.ts` - 사이트 제목·소개·소셜 링크·기능 설정
- `src/custom/Head.astro` - Pretendard Variable 한글 웹폰트 로드
- `src/styles/` - 색상 토큰(`theme.css`), 한글 타이포그래피(`typography.css`, `global.css`)
- `public/` - 파비콘, `CNAME`, 네이버 서치어드바이저 확인 파일(`naver*.html`)
