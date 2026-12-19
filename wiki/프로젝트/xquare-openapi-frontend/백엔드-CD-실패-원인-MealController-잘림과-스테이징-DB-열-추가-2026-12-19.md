---
tags: [xquare, CD, 스테이징, docker-compose, 디버깅]
updated: 2026-12-20
---

# 백엔드 CD 실패 원인(MealController 잘림)과 스테이징 DB 열 추가

오픈 API 백엔드(`xquare-openapi-backend`)의 CD가 안 도는 원인은 배포 설정이 아니라 **develop 코드가 컴파일되지 않는 것**이었다. 충돌 해결 머지 중 파일이 잘렸고, PR #104로 복구했다. 머지 전에 스테이징에서 DB 열 추가와 journald 확인이 필요하다. 머지·배포 결과는 이 세션에서 확인하지 못했다.

## 원인
- PR #103(일괄 등록)에 develop을 합치며 충돌을 푼 커밋 `3ab33aa`에서 `MealController.kt`가 74번째 줄 뒤에서 잘렸다. 급식 등록·일괄 등록·상세·수정·삭제 API가 사라졌다.
- 해당 PR의 CI는 컴파일 에러로 실패했지만, 실패가 나오기 전에 이미 머지됐다. **CI 결과를 보기 전 머지**가 사고의 원인이다.
- 마지막 배포 로그에는 Gradle 다운로드 403만 보였다. 컴파일 전에 멈춘 일시 오류였고, 재실행해도 컴파일에서 다시 실패한다.
- 취소(cancelled) 배포가 많은 것은 머지가 연달아 들어와 대기 배포가 다음 배포로 교체됐기 때문이다. 최신 배포만 성공하면 앞의 변경도 함께 올라간다.
- 스테이징은 PR #97까지만 배포된 상태였고 #98~#103은 미반영이었다.

## 복구
- 잘린 부분을 되살린다. 일괄 등록 API는 남기고, 조회는 #102대로 API 키 인증을 유지한다.
- 같은 머지에서 `CLAUDE.md`의 일괄 등록 권한 설명도 빠졌으므로 함께 복구한다.
- 복구 후 로컬 `./gradlew test` 995개 통과, PR #104 CI 통과.

## 머지 전 스테이징 선행 작업
#98~#103이 한꺼번에 배포되므로 머지 전에 서버에서 한다. 운영 DB에도 main 머지 직전에 1번이 필요하다.
1. **DB 열 추가 (#99)** — 없으면 앱이 켜지지 않는다.
   - `show columns from api_projects like 'key_prefix';` 가 `Empty set`일 때만 `alter table api_projects add column key_prefix varchar(11) null after key_hash;`
   - null 허용 빈 열이라 기존 데이터와 실행 중 앱에 영향이 없다.
2. **journald 로그 드라이버 확인 (#100)** — 안 되면 앱 컨테이너가 뜨지 않는다.
   - `docker run --rm --log-driver journald --log-opt tag=xq-journald-check redis:7-alpine echo ok` 후 `journalctl -t xq-journald-check -n 1 --no-pager`에서 둘 다 `ok`.

## compose 실행 폴더 함정
- `docker compose`는 **명령을 실행한 폴더의 `.env`**를 자동으로 읽는다. 배포 폴더는 `/srv/xquare-openapi-backend`이고 `.env`도 여기에만 있다.
- 다른 폴더(`/root/xquare-openapi-server-stag`)에서 실행하면 `DB_USERNAME`·`DB_PASSWORD`·`MYSQL_ROOT_PASSWORD` "variable is not set" 경고가 뜬다.
- `additional properties 'ces' not allow` 는 그 폴더 `compose.yml`의 `services:` 앞부분이 지워진 파일 손상이다(Claude 추정). 저장소 원본은 정상이다.
- mysql 접속 비밀번호 변수는 `DB_PASSWORD`가 아니라 **`MYSQL_ROOT_PASSWORD`**이고, mysql 컨테이너 안에 이미 있다.
- 진단: `docker ps --format '{{.Names}}\t{{.Status}}\t{{.Label "com.docker.compose.project.working_dir"}}'` 로 컨테이너가 어느 폴더에서 실행됐는지 확인한다.
- 다른 폴더에서 `docker compose up/down`을 하지 않는다. 프로젝트 이름이 같으면 실제 스테이징 컨테이너가 바뀌거나 내려갈 수 있다.

## 관련
- [[JKYMHS-Backend/운영-서버-도커-compose-전환과-이전-자동화-2026-12]]
- [[API-키-인증-서버-동작과-프론트-키-처리-2026-12-17]]

## 출처
- Claude Code 세션 자동 캡처 (/work/code/project/xquare-openapi-frontend, 2026-12-19)
