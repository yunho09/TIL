---
tags: [xquare, openapi, docker, docker-compose, nextjs, 배포]
updated: 2026-12-05
---

# XQUARE 컨테이너에 docker compose로 프론트 배포하는 절차 (2026-12-05)

user·admin 두 앱을 XQUARE에서 받은 컨테이너 안에서 `docker compose`로 빌드·실행하는 절차 안이다. `develop`의 Dockerfile 빌드·실행은 로컬에서 확인했지만, `compose.yaml`은 문법만 확인했고 XQUARE 환경에서는 해 보지 않았다.

## 전제와 확인 상태
- XQUARE는 **컨테이너 하나를 할당**하고 그 안에서 compose와 env로 올린다고 한다(사용자가 전해 들은 내용).
- **확인됨**: `develop`에서 user·admin 이미지 빌드 성공, 실행 후 `GET /` 200 (백엔드는 스테이징 주소, admin의 문서 주소는 `localhost:3000`으로 시험).
- **미확인**: 할당 컨테이너 안에서 Docker를 쓸 수 있는지, 외부 포트·도메인 개수, HTTPS를 누가 연결하는지, 운영 백엔드 주소, 로그인 등 백엔드 연동.
- 저장소에는 `compose.yaml`이 아직 없다. 이미지를 빌드해 레지스트리에 올리는 CI 설정도 보이지 않았다.

## 흐름
컨테이너 접속 → 코드 받기 → `compose.yaml`·`.env` 작성 → `docker compose up -d --build`. 이미지는 그 안에서 만들어지므로 따로 만들어 올릴 필요가 없다.

## 용어
- `Dockerfile`: 이미지를 **어떻게 만들지** (저장소에 있음)
- `compose.yaml`: 어떤 값을 넣어 **몇 개를 어느 포트로 띄울지**
- 이미지: 빌드 결과물 / 컨테이너: 이미지를 실행한 것

## Dockerfile 3단계
- `deps`: Node 24 + `npm ci`
- `build`: `APP`으로 고른 앱을 `npm run build`
- `runner`: 실행에 필요한 결과물만 옮겨 non-root로 `node server.js`
- 단계를 나눠 최종 이미지에서 전체 소스와 빌드 도구를 뺀다. 상세는 [[Next-Turborepo-npm-workspaces-모노레포-세팅]].

## 절차
1. 도구 확인: `git --version`, `docker compose version`, `docker ps`. Docker가 에러면 멈추고 XQUARE 담당자에게 문의한다.
2. 코드 받기
```bash
git clone https://github.com/team-xquare/xquare-openapi-frontend.git
cd xquare-openapi-frontend
git checkout develop   # 배포용 브랜치가 따로 있으면 그 브랜치
```
3. 저장소 루트에 `compose.yaml`
```yaml
services:
  user:
    build:
      context: .
      args:
        APP: user
        NEXT_PUBLIC_API_BASE_URL: ${API_BASE_URL:?}
    ports: ["3000:3000"]
    restart: unless-stopped
  admin:
    build:
      context: .
      args:
        APP: admin
        NEXT_PUBLIC_API_BASE_URL: ${API_BASE_URL:?}
        NEXT_PUBLIC_OPEN_API_DOCS_URL: ${USER_APP_URL:?}
    ports: ["3001:3000"]
    restart: unless-stopped
```
4. 같은 위치에 `.env` (git에 올리지 않음)
```env
API_BASE_URL=https://openapi-backend-stag.dsmhs.kr
USER_APP_URL=https://<user 앱 도메인>
```
5. 실행: `docker compose up -d --build`
6. 확인: `docker compose ps`, `curl -I http://localhost:3000`, `curl -I http://localhost:3001`, 이어서 브라우저에서 도메인으로 접속해 로그인까지.

## env 넣는 법
- `NEXT_PUBLIC_*`는 **빌드 때 코드에 박힌다**. 반드시 **빌드 인자**로 넣고, 실행 환경변수에만 넣으면 적용되지 않는다. 따로 필요한 실행 환경변수는 없다.
- `.dockerignore`가 `.env*`를 제외하므로 로컬의 `apps/*/.env.local`은 이미지 빌드에 들어가지 않는다.
- 브라우저에 그대로 보이는 값이라 키·비밀번호는 넣지 않는다.
- `USER_APP_URL`은 **사용자가 브라우저로 접속하는** user 주소다. `localhost`를 넣으면 배포된 admin의 링크가 깨진다.
- 위 백엔드 주소는 **스테이징**이다. 운영 배포면 운영 주소를 받아 바꾼다.

## 변경별 명령

| 바꾼 것 | 명령 |
|---|---|
| 코드 | `git pull` 후 `docker compose up -d --build` |
| `.env`의 주소 | `docker compose up -d --build` |
| 포트 | `docker compose up -d` (재빌드 불필요) |

## 포트와 도메인
- `ports`는 `"바깥:안"`이다. **왼쪽만** 바꾸고 오른쪽 `3000`은 둔다. 두 앱의 왼쪽 번호는 겹치면 안 된다.
- 포트·도메인을 2개 받으면 위 구성 그대로 연결한다.
- 포트를 하나만 받으면 nginx를 더 띄워 도메인 이름으로 나눈다(도메인 2개 필요).
- 도메인도 하나면 컨테이너를 하나 더 요청하는 것이 가장 간단하다. `/admin` 경로로 나누려면 앱 코드를 바꿔야 한다.

## 문제 확인

| 증상 | 확인할 것 |
|---|---|
| `required variable ... is missing` | `.env` 위치, 빈 값 |
| `port is already allocated` | 바깥 포트 변경 |
| 컨테이너 반복 재시작 | `docker compose logs user` (또는 `admin`) |
| 빌드 중 `killed`, 용량 부족 | 컨테이너의 메모리·디스크 |
| 안에서는 되는데 밖에서 안 됨 | XQUARE의 포트·도메인 연결 |
| 화면은 뜨는데 로그인·데이터 실패 | 백엔드 주소, 백엔드 CORS에 프론트 도메인 허용 |

## 관련
- [[xquare-openapi-frontend/운영-메일-500-원인과-프론트-배포-방식-후보-2026-12-01]] — XQUARE 컨테이너 배포를 결정한 경위

## 출처
- Claude Code 세션 자동 캡처 (/work/code/project/xquare-openapi-frontend)
