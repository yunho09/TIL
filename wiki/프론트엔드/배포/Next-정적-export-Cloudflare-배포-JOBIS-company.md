---
tags: [nextjs, static-export, cloudflare, pages, wrangler, jobis]
updated: 2026-12-05
---

# Next 정적 export로 Cloudflare 배포 준비 — JOBIS-FE company

JOBIS v1 모노레포(`JOBIS-FE`)의 Next.js 앱 `apps/company`를 Cloudflare에 올리려고 `output: "export"` 정적 빌드까지 성공시킨 기록(2026-12-02 캡처 세션). **업로드는 하지 않았다.** 정적 export에서 막힌 지점과 해결, 이 머신에서 빌드할 때의 함정을 남긴다.

## 정적 export를 위해 바꾼 것
- `next.config.js`에 `output: "export"` 추가. 결과물은 `apps/company/out`(정적 페이지 9개).
- 동적 라우트 `/recruitments/[id]` → **`/recruitments/edit?id=…`** 쿼리 방식으로 변경. 이동 코드(`my/page.tsx`)도 함께 수정.
  - `useSearchParams`를 쓰는 쪽은 `Suspense`로 감쌌다.
  - (Claude 보충) 정적 export의 동적 라우트는 `generateStaticParams`로 빌드 때 값을 모두 알아야 해서, 서버 데이터 id에는 맞지 않는다. Next 동작 일반은 [[Next-16-App-Router-동적-라우트-서버-클라이언트-cacheComponents]].
- **API 라우트가 남아 있으면 정적 빌드가 에러**를 낸다. Sentry 제거 때 남은 `api/sentry-example-api`를 삭제해 해결.

## 빌드 함정
- `.tool-versions`는 **Node 20.11.1**. 이 머신 기본 Node 26에서는 빌드 스크립트가 안 돌아 mise로 20.11.1을 설치해 빌드했다.
- `packages/design-token`의 `"build": "… & yarn build:css"`는 `dist`가 생기기 전에 css를 쓰는 **경쟁 상태**가 있다. 빌드 전에 `packages/design-token/dist`를 만들어 두면 통과. 코드는 고치지 않았다.
- `yarn install`이 **추적 파일**(`.pnp.cjs`, `.yarn/cache`)까지 바꾼다. 커밋에는 `apps/` 아래 변경만 담는다.
- 반대로 **wrangler는 Node 22 이상**이 필요해, 빌드(Node 20)와 업로드(Node 26)의 Node 버전이 다르다.

## 업로드 인증
- 세션의 `wrangler`(4.170.0)는 `You are not authenticated`, `CLOUDFLARE_API_TOKEN`도 없었다.
- **브라우저에서 대시보드에 로그인돼 있어도 CLI 인증으로는 못 쓴다.**
- 방법: ① 내 터미널에서 `npx wrangler login`(인증이 `~/.config/.wrangler`에 저장돼 Claude 세션도 사용) ② Pages/Workers 편집 권한 API 토큰을 세션 시작 전에 `CLOUDFLARE_API_TOKEN`으로 설정(채팅에 붙여넣지 않기).
- 업로드 명령(미실행): `npx wrangler pages deploy apps/company/out --project-name company-v1`

## 대시보드에서 확인한 것
- Workers: `student-v2`, `admin-v2`, `company-stag-v1`
- **Pages: `company-v1`**(`jobis-v1-company.pages.dev` 외 도메인 1개) — "company v1" 배포 대상으로 보인다.
- Claude in Chrome 확장이 클릭 실패 직후 끊겨(`Browser extension is not connected`) 상세 화면은 못 봤다.

## 남은 일·미확인
- `company-v1`이 **Git 연동인지 직접 업로드인지 미확인**. Git 연동이면 직접 업로드가 안 될 수 있어, 그 경우 브랜치를 푸시해 Cloudflare가 빌드하게 해야 한다(세션의 추정, 검증 안 함).
- 변경은 `chore/company-static-export` 브랜치에 **커밋 전** 상태이고, worktree가 세션 scratchpad(`/tmp/claude-1000/…`)에 있어 재부팅 등으로 사라질 수 있다(사라질 위험은 Claude 보충).
- 이 변경을 `main`에 머지하면 기존 Vercel 배포 경로의 빌드 방식도 바뀐다. Cloudflare에 먼저 직접 올려 본 뒤 PR 여부를 정하자는 제안까지만 했다.
- 정적 빌드 성공만 확인했고 화면 동작은 확인하지 않았다.

## 관련
- [[Cloudflare-Workers-Builds-모노레포-앱별-Worker]]
- [[Cloudflare-Workers-SPA-fallback-404]]
- [[JOBIS-FE-V2/프로젝트-현황]] — 현재 기업 페이지가 `JOBIS-FE`의 `apps/company`라는 조사

## 출처
- Claude Code 세션 자동 캡처 (/work/code/project/JOBIS-FE)
