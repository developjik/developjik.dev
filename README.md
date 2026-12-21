# developjik.dev — 에이전트 시대의 프론트엔드 블로그

Astro 5 + Tailwind CSS 4 + MDX로 구축된 정적 개발자 블로그.

> **📍 블로그 주소** — <https://developjik-nextra-blog.vercel.app>
> `developjik.dev` 커스텀 도메인은 현재 보유·연결되어 있지 않습니다(2026-11-22 확인, DNS 미해석).
> 도메인을 구매·연결하기 전까지 위 Vercel 주소가 공식 주소이며, `astro.config.mjs`의 `site`·canonical도 이 주소를 기준으로 유지합니다.
GitHub 프로필과 통일된 브랜드(#0e1116 / #4d8dff), Pretendard + Space Grotesk + JetBrains Mono 타이포그래피.

## 스택

- **Astro 5** — 콘텐츠 컬렉션(glob loader) + 정적 생성
- **MDX** — 포스트 126편 (frontmatter: title / date / description / tags)
- **Tailwind CSS 4** — CSS-first 토큰 디자인 시스템 (src/styles/global.css)
- **Pagefind** — 전문 검색 + ⌘K 커맨드 팔레트
- **Shiki** — 코드 하이라이팅 (github-light / github-dark-dimmed 듀얼 테마)
- **satori + sharp** — 포스트별 OG 이미지 자동 생성 (1200×630)
- **Giscus** — GitHub Discussions 댓글 (바닐라 스크립트, 환경변수로 활성화 — React 런타임 없음)

## 주요 기능

- 다크/라이트 테마 (system 우선, ?theme= 파라미터 지원, FOUC 없음)
- 시리즈 11종 — frontend-ai-ops(완결 5편) · 자바스크립트 엔진(6편) · AWS 입문(6편) · Git 브랜칭(5편) · AI 코딩 도구(10편) · 웹 성능(5편) · React 19(4편) · 상태관리(4편) · Next.js(3편) · 구축기(5편) · 로컬 우선 AI 엔지니어링(완결 3편). series/seriesPart 프론트매터 기반 EP 넘버링·진행 바(goal)
- ⌘K / Ctrl+K / / 커맨드 팔레트 (pagefind 전문 검색, 키보드 내비게이션)
- 전체 글 페이지 실시간 필터 (텍스트 + 태그 칩), 태그 인덱스 주제 6그룹 + 실시간 필터 (2026-11 태그 체계: 307개 → 45개 캐노니컬 토큰, 구 태그 페이지 301)
- 아카이브 타임라인, 태그 인덱스, 스크롤 리빌, 읽기 진행 바, TOC 액티브 트래킹
- 뷰 트랜지션(Astro ClientRouter), 모바일 완전 대응
- RSS(/rss.xml), sitemap, robots, JSON-LD(BlogPosting/WebSite/Blog)

## 측정 (2026-11)

토큰 기반 env 게이트 — 미설정 시 스크립트/메타 미렌더 (0바이트):

| env | 용도 | 발급 |
| --- | --- | --- |
| `PUBLIC_GSC_VERIFICATION` | Google Search Console 소유 확인 메타 | GSC > URL 접두어 > HTML 태그 |
| `PUBLIC_BING_VERIFICATION` | Bing Webmaster 소유 확인 메타 | Bing > GSC에서 가져오기 |
| `PUBLIC_CF_BEACON_TOKEN` | Cloudflare Web Analytics 비컨 (무료·쿠키 없음) | CF 대시보드 > Web Analytics |

Vercel Project Settings > Environment Variables에 넣고 재배포하면 켜진다.

## 개발

```bash
pnpm install
pnpm dev        # http://localhost:4321
pnpm build      # dist/ 생성 (pagefind 인덱싱 포함)
pnpm preview    # 프로덕션 프리뷰
pnpm check      # biome + astro check
```

## 포스트 작성

src/content/posts/<slug>.mdx 형식:

```mdx
---
title: '포스트 제목'
date: '2026-01-23'
description: '한 줄 요약'
tags: ['태그1', '태그2']
series: 'javascript-engine'   # 선택 — SERIES 정의된 시리즈 ID
seriesPart: 3               # 선택 — EP 순서 (미지정 시 발행일 순)
updated: '2026-11-22'       # 선택 — 업데이트 표시·JSON-LD dateModified
---

본문…
```

- slug이 frontend-ai- 로 시작하면 시리즈에 자동 포함
- OG 이미지(/og/<slug>.png)는 빌드 시 자동 생성

## 댓글(Giscus) 설정

.env 파일:

```bash
PUBLIC_ENABLE_COMMENTS=true
PUBLIC_GISCUS_REPO=developjik/developjik.dev
PUBLIC_GISCUS_REPO_ID=R_kgDO...
PUBLIC_GISCUS_CATEGORY_ID=DIC_kwDO...
```

값이 없으면 댓글 섹션은 렌더링되지 않습니다.

## 프로젝트 구조

```
src/
├── content.config.ts      # zod 스키마 (posts 컬렉션)
├── content/posts/         # MDX 포스트 126편
├── consts.ts              # 사이트 설정, 대표 글
├── lib/posts.ts           # 쿼리·시리즈·태그·읽기시간 유틸
├── styles/global.css      # 디자인 토큰 + 컴포넌트 CSS
├── layouts/               # BaseLayout
├── components/            # Header/Footer/CommandPalette/PostCard/Toc/Giscus…
└── pages/                 # index, posts, tags, series, archives, about, 404, rss, og
```

## 배포

완전 정적(dist/)이므로 Vercel / Netlify / Cloudflare Pages 어디든 가능.
사이트 URL은 astro.config.mjs의 site과 src/consts.ts의 SITE.url로 관리.

- `vercel.json`의 `git.deploymentEnabled: false`로 Git push·PR에 따른 Vercel 자동 배포(프로덕션·프리뷰)를 꺼 두었다. 대신 GitHub Actions `.github/workflows/daily-vercel-deploy.yml`이 매일 04:30 KST(19:30 UTC)에 Vercel Deploy Hook을 호출해 하루 1회 프로덕션 배포만 만든다.
- 리포 시크릿 `VERCEL_DEPLOY_HOOK_URL`(Vercel 프로젝트 Settings → Git → Deploy Hooks의 `main` 브랜치 훅 URL)이 필요하다. 없으면 예약 실행은 경고만 남기고 건너뛰고, 수동 실행(`workflow_dispatch`)은 실패한다.
- 수동 배포: GitHub Actions 탭 → `Daily Vercel Deploy` → Run workflow.

## 라이선스

MIT
