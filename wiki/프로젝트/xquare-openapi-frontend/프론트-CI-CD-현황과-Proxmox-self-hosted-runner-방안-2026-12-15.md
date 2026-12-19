---
tags: [CI, CD, GitHub-Actions, Proxmox, Docker, xquare-openapi-frontend]
updated: 2026-12-20
---

# 프론트 CI/CD 현황과 Proxmox self-hosted runner 방안 (2026-12-15)

xquare-openapi-frontend 저장소에는 2026-12-15 기준 CI·CD가 모두 없다. 배포는 XQUARE 대시보드가 아니라 **Proxmox 서버에 직접** 올리는 전제로 정리했고, CI는 워크플로 파일 1개로 충분하다고 결론냈다. 단 CI 이슈 #189는 "계획 안 함"으로 닫았고 실제 파일은 만들지 않았다.

## 당시 저장소 상태
- `.github/workflows` 없음 → main에 머지해도 서버에 변화 없음. husky 같은 로컬 git hook도 없음.
- 검사는 사람이 손으로: `npm run lint`, `npm test`(packages/api), `npm run build`(두 앱 빌드, 타입 검사 포함).
- 루트 `Dockerfile` 하나로 user·admin 이미지를 만든다. 컨테이너 포트 3000. 빌드 인자 `APP`(user/admin), `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_OPEN_API_DOCS_URL`(admin만). 관련 절차는 [[XQUARE-컨테이너-docker-compose-프론트-배포-절차-2026-12-05]].
- main은 첫 "환경세팅" 커밋 이후 처음으로 PR #188(develop→main, 266파일·약 3.3만 줄)로 합쳐졌다. 머지 순서: develop 대상 수정 PR 10개(#178~#187) 먼저 → #188. 서로 충돌한 #184·#185는 하나 먼저 머지 후 나머지를 풀어 머지(충돌 해결: `hasApiKey` 제거, `urlError` 유지).
- 머지 후 develop에만 있는 커밋 0개, 열린 PR 0개. `feature/#81`에 남은 커밋 1개는 11/29 #84가 develop 대신 `feature/#81`로 머지돼 생긴 머지 기록일 뿐 빠진 코드는 없음.

## CI (GitHub Actions)
- `.github/workflows/ci.yml` **파일 하나**면 된다. 여러 개(`lint.yaml`, `build.yaml`)로 나누면 PR 체크가 따로 보여 실패 위치 파악은 쉽지만, 이 규모면 하나로 충분.
- 트리거: develop·main 대상 `pull_request`와 `push`. 단계: `actions/checkout@v4` → `setup-node@v4`(node 24, Dockerfile과 동일, `cache: npm`) → `npm ci` → lint → test → build.
- admin 빌드에는 `NEXT_PUBLIC_OPEN_API_DOCS_URL`이 필요해 검사용 더미값(`http://localhost:3000`)을 env로 준다.
- 결과는 저장소 **Actions** 탭과 PR 하단 체크(초록 ✓/빨간 X)로 확인. 빨간 X일 때 머지를 막으려면 브랜치 보호 설정 필요. 서버·비밀값 불필요.
- 비용: 공개 저장소면 무료, 비공개면 조직 무료 시간(월 2,000분) 내. 이 저장소가 어느 쪽인지는 확인 안 함. 소요 2~4분은 추정.
- 로컬 git hook은 각자 설치해야 하고 건너뛸 수 있어, 누가 올리든 걸러지는 GitHub CI를 추천.

## CD: Proxmox 자동 배포 방식 3가지
1. **self-hosted runner (추천)** — Proxmox 안 VM/LXC에 runner 설치. main 머지 → runner가 `docker build`(user·admin 각각) → 기존 컨테이너 교체 → `GET /` 상태 확인. runner가 GitHub로 먼저 연결하므로 포트·SSH를 외부에 열 필요 없음. 백엔드 쪽도 같은 방식(`runs-on: [self-hosted, ...]`, [[프로젝트-소개서용-팀-구성과-백엔드-스택-2026-11-30]])이라 팀에 익숙.
2. **SSH 배포** — Actions가 SSH로 접속해 `git pull`·build·재시작. 서버 SSH 외부 접근 필요.
3. **이미지 레지스트리** — Actions가 GHCR에 push, 서버가 Watchtower 등으로 pull·교체.
- 어느 방식이든 Dockerfile은 그대로 쓰고, 빌드 인자는 Actions(GitHub environment 변수)에서 넘기면 된다. develop=스테이징, main=운영으로 나눌 수 있다.
- runner 설치에는 저장소 관리자 권한 필요.

## 정정: XQUARE 대시보드 방식은 이 팀 배포가 아님
- README의 "XQUARE 컨테이너 배포" 문구를 보고 대시보드(앱 등록 → 브랜치 연결 → docker 빌드 → 포트 3000 → 환경변수)로 배포하는 줄 잘못 짚었다. 실제로는 대시보드를 안 쓰고 Proxmox로 직접 배포한다.
- 대시보드 방식의 걸림돌이던 "빌드 인자(APP 등)를 넣을 칸이 없음"은 Actions에서 넘기면 사라지는 문제라 Proxmox 방식에서는 해당 없음.

## 미정 (CD 붙이기 전 확인할 것)
- 프런트용 VM/LXC 존재 여부와 Docker 설치 여부
- user·admin 도메인·포트, nginx 등 프록시 유무
- 스테이징(develop)을 따로 띄울지
- 현재 배포 방식(손으로 빌드하는지)과 백엔드 자동 배포 방식에 맞출지
- 순서: CI → 위 확인 → 스테이징 CD → 운영 CD

## 출처
- [[raw/Claude Code 세션 자동 캡처 (/work/code/project/xquare-openapi-frontend)]]
