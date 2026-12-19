---
tags: [JKYMHS, 배포, Docker, compose, GHCR, GitHub Actions, 마이그레이션, xquare]
updated: 2026-12-19
---
# 운영 서버 도커 compose 전환과 이전 자동화 (2026-12-17)

호스트에 직접 설치해 돌리던 앱·MySQL·Redis를 **app + mysql:8.4 + redis:7.4 compose 3컨테이너**로 옮기고(B안), 이미지는 CI가 GHCR에 올리게 했다. 이전 절차는 `setup.sh` / `migrate.sh` / `rollback.sh`로 자동화했고, 2026-12-17 18:48 KST에 실제 이전을 마쳤다(31개 테이블·52,463행 일치, 서비스 정지 약 45초). 옛 구조는 [[생-컨테이너-직접-배포-systemd-자동배포-프록시-IP]], 프로젝트 전반은 [[JKYMHS-Backend/프로젝트-현황]].

## 개념 정리 (헷갈렸던 것)
- **Dockerfile = 이미지를 어떻게 만들지**(Java 21 위에 `app.jar`), **compose.yaml = 만든 이미지를 어떻게 띄울지**(환경변수·포트·메모리 제한·재시작·여러 컨테이너). compose의 `build:`는 Dockerfile을 읽어 빌드까지, `image:`는 받아서 실행만.
- 도커는 "컨테이너 안의 도커"가 아니라 **서버에 설치된 도커 엔진**. 서버 자체가 Proxmox LXC라 도커를 돌리려면 **nesting**이 필요(`sudo docker run --rm hello-world`로 확인, 안 되면 호스팅 측에 요청).
- 이미지는 서버(2코어·4GB)에서 Gradle 빌드하면 MySQL·앱이 느려지므로 **CI에서 만들어 GHCR에 올리고 서버는 받아 실행만** 한다.

## 구성 결정
- Dockerfile: `eclipse-temurin:21-jre-noble`, `TZ=Asia/Seoul`, 비root 계정, exec-form ENTRYPOINT(SIGTERM이 java에 전달), `-XX:+ExitOnOutOfMemoryError`. jar는 밖에서 `bootJar`로 만들고 이름을 `app.jar`로 고정(`.dockerignore`는 allowlist).
- compose 메모리 제한: MySQL 1g(버퍼풀 512M, `performance_schema` OFF), Redis 256m(maxmemory 128mb), 앱 1600m. 로그는 20m×5 회전. 밖으로 여는 포트는 8080 하나.
- env는 3파일로 분리: `docker.env`(앱), `mysql.env`(root 비밀번호, 앱 컨테이너에 안 들어가게 분리), `tag.env`(현재 이미지 태그).
- **CI 분리**: `ci.yml`은 PR 검사만(새 push면 이전 실행 취소), `develop.yml`은 develop push마다 테스트+이미지 빌드(`concurrency: queue: max`, 취소 안 함). GitHub 동시성은 대기 실행을 1개만 남기고 나머지를 취소하므로 `queue: max`로 커밋마다 이미지를 남긴다. 이미지 태그는 커밋 7자리 + (그 커밋이 아직 develop 끝일 때만) `develop`.
- 배포는 커밋 태그로 한다: `sudo ./deploy.sh <커밋7자리>`. `develop` 태그는 끝 커밋 테스트가 실패하면 한 단계 전에 머물 수 있다.
- **태그 유지**: `deploy.sh`가 쓴 태그를 `tag.env`에 남긴다. 안 그러면 되돌린 뒤 `compose up -d`를 다시 칠 때 `${TAG:-develop}`로 슬쩍 최신(문제 버전)으로 돌아간다. 이미지 pull이 실패하면 `tag.env`는 안 바뀐다.

## 함정과 해결
- **`$` 처리 차이**: systemd `EnvironmentFile`은 `$`를 그대로 두지만 compose는 따옴표 없는 값·큰따옴표 값에서 `$`를 치환한다. `$$`가 리터럴 `$`, **작은따옴표 값은 치환 안 함**. 그래서 원본 `jkymhs.env`는 건드리지 않고 복사본 `docker.env`를 도커용으로 변환(되돌릴 때 원본 그대로 사용 가능). `docker compose config` 출력은 `$`를 `$$`로 다시 이스케이프한다. `KEY = value`처럼 `=` 주위 공백, 따옴표 없는 값의 ` #주석`, `export` 접두사도 compose는 허용.
- 도커가 publish한 포트는 **ufw/iptables INPUT 규칙을 우회**한다 → 8080을 특정 주소로만 열어 뒀다면 이전 후 전체 공개될 수 있다(`127.0.0.1:` 바인딩 또는 DOCKER-USER 체인).
- **`sudo -E`는 사용자 HOME을 유지**해 `sudo docker login`이 쓴 `/root/.docker/config.json`을 못 읽는다 → `sudo env TAG=… docker compose`처럼 `-E` 없이.
- DB 비밀번호·MySQL root 비밀번호(`MYSQL_PASSWORD`/`MYSQL_ROOT_PASSWORD`)는 **볼륨 최초 생성 때만** 쓰인다. 나중에 바꾸려면 env와 DB 안에서 `ALTER USER`를 함께.
- `depends_on: service_healthy`는 `compose up`에만 적용된다. 서버 재부팅 때 도커 데몬이 컨테이너를 재시작하면 순서 보장이 없어 앱이 한 번 실패한 뒤 재시작될 수 있다(허용).
- mysqldump의 DEFINER가 `user@localhost`인 트리거·루틴·이벤트는 컨테이너(`@'%'`)에서 실행 때 실패한다 → 이전 전 `SHOW TRIGGERS`/`SHOW EVENTS` 확인(JPA 스키마라 0개였음).
- 쉘 스크립트: **`set -e` 상태에서 EXIT 트랩 안 명령이 실패하면 트랩의 나머지가 중단**된다(`set +e` 필요), `A && B`의 A 실패는 errexit를 안 건다, `trap '' HUP`은 `exec > >(tee)` 전에 걸어야 tee가 상속한다. `pkill -f` 패턴이 자기 쉘 명령줄에 있으면 자기도 죽는다. `docker compose exec -T`는 stdin으로 흘려보낸 나머지 스크립트를 삼킨다(`</dev/null`).
- 이미지에는 `app.jar`만 있고 시크릿은 서버 env에서 읽으므로 공개해도 안전하다. GHCR 패키지는 기본 비공개(익명 pull 403)이고 **조직 설정에서 Public 허용 → 패키지 설정에서 가시성 변경** 두 단계가 필요. 조직 설정 변경은 Claude 안전장치가 막아 사람이 직접 했다.

## 이전 스크립트 흐름
- `setup.sh`(서비스 영향 없음, 멱등): 도커 설치(`NEEDRESTART_MODE=l`) → hello-world → `docker.env` 변환(해석이 모호한 systemd 문법은 추측하지 않고 중단, `SPRING_DATASOURCE_*`·`SPRING_DATA_REDIS_*`는 제거, DB 이름은 URL 값 우선) → `mysql.env` 랜덤 비밀번호 → 이미지 pull → `preflight.sh`.
- `preflight.sh`: 읽기 전용 OK/WARN/FAIL 점검(도커·디스크·ufw 8080·env `$` 오류·compose config·GHCR 접근·DB 테이블/트리거). 시크릿 값은 키 이름만 출력하고 compose 오류 메시지도 가린다(오류에 값이 통째로 들어가기 때문).
- `migrate.sh [--fresh] <태그>`: 이미지 pull을 **정지 전에** → 호스트 앱 정지 → 컨테이너 DB 기동(`--wait`) → 호스트 덤프(`--single-transaction --routines --triggers --events`) → 복원 → **테이블별 행 수 비교** → 호스트 mysql/redis 정지(메모리) → `deploy.sh` → `migrated.ok` 표시 → cron 백업(03:30) → 옛 인덱스 정리. 중간 실패 시 트랩이 컨테이너를 내리고 `tag.env`를 되돌리고 호스트 서비스를 다시 켠다. 이전 성공 후 `--fresh`로 데이터를 날리지 못하게 표시 파일로 거부.
- `rollback.sh [--with-data]`: 호스트로 복귀, `--with-data`는 이전 후 쌓인 데이터를 호스트 DB로 덤프→복원(덮어쓰기 전 호스트 덤프를 따로 떠 둠). 실패해도 양쪽이 다 꺼진 채 끝나지 않게 cron 삭제를 앱 응답 확인 뒤로 미룸.
- 로컬에서 호스트 MySQL 대역 컨테이너로 성공·재실행 차단·실패 복구·롤백·동시 실행 차단·백업을 end-to-end로 시험(정지 31~36초).

## xquare 게이트웨이 SSH 특성
- **대화형 셸만** 준다. 접속 때 붙인 명령, 파일 전송(scp/tar), ControlMaster 다중화는 조용히 rc 255. 동작한 방법: `{ sleep 2; echo '명령'; sleep N; } | ssh -tt -o ControlPath=none <호스트>`(비밀번호는 tty에서 사람이 입력). 파일은 서버가 공개 레포 raw URL에서 `curl`로 받는다. 로그인하면 바로 root 셸이라 sudo 비밀번호가 필요 없다. 서버에 tmux가 없어 장시간 작업은 `setsid … &` + 로그 `tail -F`.
- Claude의 `!` 입력은 **PC에서** 실행되므로 서버 경로(`/opt/jkymhs`)가 없다는 오류가 난다.

## 이후 변경과 운영 상태 (2026-12-18~19)
- 이전 후 `jkymhs`·`mysql`·`redis-server` 호스트 서비스는 비활성(데이터는 12/31경까지 되돌리기용으로 보존). **앱이 실제로 읽는 env는 `/etc/jkymhs/docker.env`**(옛 `jkymhs.env`가 아님) — 옛 구조 기준 지시(`systemctl restart jkymhs`, `app.jar`)는 더 이상 안 맞는다.
- 점검 결과: CORS(`CORS_ALLOWED_ORIGINS`)는 비어 있어 **Origin 헤더가 붙은 요청은 전부 403**, 없으면 200. 프론트 Vite 프록시는 Origin을 지워 넘기므로 로컬 개발은 CORS 없이 동작하고, 프론트를 어딘가에 배포해 브라우저가 직접 부를 때만 필요(주소 미정이라 미설정).
- 메모리 사용: app 378~444MiB, mysql 320~325MiB, redis 4~7MiB. 사용자 몫으로 남긴 것: 로그인·일정 저장 수동 확인, 12/31 이후 호스트 DB·옛 jar 삭제, 옛 env 백업 파일(`jkymhs.env.bak-날짜`, 시크릿 포함) 삭제.
- 확인 못 한 것: 이전 후 로그인이 필요한 기능(밖에서 검증 불가), `develop.yml`의 `queue: max` 장기 동작.

## 출처
- Claude Code 세션 자동 캡처 (/work/code/project/JKYMHS-Backend/.claude/worktrees/portfolio-writing-plan-646c53) — PR #52~#54
- 관련: [[TourAPI-데이터-수집과-FE-ERD-불일치]]
