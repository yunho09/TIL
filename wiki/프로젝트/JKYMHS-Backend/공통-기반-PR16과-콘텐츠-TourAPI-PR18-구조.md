---
tags: [JKYMHS, Spring, PR리뷰, TourAPI, 배치, 스키마]
updated: 2026-12-02
---
# 공통 기반 PR #16과 콘텐츠·TourAPI PR #18 구조

#16은 API 없이 이후 도메인 PR들이 같이 쓸 기반만 넣은 PR이고(이슈 #15), #18은 #16 위에 쌓아 콘텐츠 테이블과 TourAPI 적재·동기화 배치를 넣은 PR이다(이슈 #17, 100개 파일). 둘 다 머지됨. 세션에서 PR 본문·diff를 읽고 설명한 내용이며 코드를 직접 재확인하지는 않았다.

## #16 — 들어간 6가지
1. **에러 코드 25개 + 상황별 메시지**, 바인딩 실패 한국어 400 → [[Spring-공통-기반-예외-문구-ExecutorFactory-Clock]]
2. **FE 코드 값 enum** `CodeEnum`·`CodeEnumConverterFactory`, `Companion`·`ChildAgeGroup`은 `global/model` → [[Spring-enum-FE값-매핑-CodeEnum]]
3. **커서 목록** `CursorCodec`·`CursorPage` → [[커서-기반-페이지네이션]]
4. **Clock(Asia/Seoul)·SchedulingConfig(`batch.enabled`)·ExecutorFactory**
5. **도메인 간 이벤트 3개** (리스너는 각 도메인 PR에서 추가)
6. **테스트 지원** `MutableClock`·`FixedClockConfig`·`ClockTestSupport`, `config/application-test.yml`은 batch·async off
- PR 본문 기준 테스트 51개 통과(신규 37). 인증 PR(#13)과는 `ErrorCode.java`만 충돌했고 이 PR 커밋에서 해결됨.
- 노션 명세와 다른 점: enum 값을 대문자로 통일하지 않고 FE 값(소문자)을 그대로 주고받는다.
- PR 본문 하단 CodeRabbit 요약에 구글 로그인·리프레시 쿠키가 섞인 건 머지된 #13 브랜치 변경이 요약에 들어간 것(이 PR 내용 아님).
- 가장 실수하기 쉬운 곳: 커서에서 꺼낸 값을 `requireXxx` 없이 바로 캐스팅 → 조작된 커서가 500이 됨. 이후 탐색(#21)·찜(#25) PR에서 지켰는지 확인 포인트.

## #18 — 콘텐츠 데이터
**테이블**
- `regions`: 시·도·시·군·구를 **법정동 코드**로 저장(2026 행정구역 개편이 옛 관광공사 지역코드보다 먼저 반영). 시·도 행의 시·군·구 코드는 NULL 대신 `''` — **MySQL UNIQUE는 NULL끼리 중복으로 보지 않아** NULL이면 같은 시·도가 두 번 들어갈 수 있다.
- `tour_classifications`(대·중·소, 실내·실외·혼합은 손정리 `indoor_outdoor.csv`), `categories`/`category_mappings`(분류 250개가 화면 필터와 안 맞아 화면용 묶음 — 장소 6·축제 3·홈 칩 4 — 을 따로 둠).
- `contents`: PK는 TourAPI `contentid`, 소프트 삭제, 큰 데이터는 `content_details`·`content_images`로 분리. `batch_job_logs`, `tour_sync_cursors`(동기화 기준일).
- `pet_allowed`는 CSV에 없어 상세 갱신(#21) 전까지 NULL(모름).

**서비스·저장 방식**
- 다른 도메인은 `RegionService`·`CategoryService`·`ContentService`만 쓰고 엔티티 대신 `ContentSnapshot` record를 받는다.
- 대량 저장은 JdbcTemplate `INSERT … ON DUPLICATE KEY UPDATE` 1000건씩(3만 건 적재 단축) → [[JDBC-batchUpdate-rewriteBatchedStatements-동작-확인과-적재-측정-방법]].
- 찜 수는 `GREATEST(wish_count + ?, 0)` 한 줄 UPDATE라 동시 찜에도 수가 사라지지 않는다.
- 영업 중/곧 마감, 축제 진행 상태처럼 시각에 따라 변하는 값은 **저장하지 않고 조회 때 계산**(`OperatingHoursParser`·`RestDayParser`·`OpenStatusCalculator`·`FestivalStatus`).

**TourAPI 클라이언트**
- 하루 호출 수를 Redis로 세고 한도(기본 1000)에 닿으면 호출 중단. 5xx·네트워크 오류만 최대 3회 재시도.
- 공공데이터포털은 `_type=json`을 줘도 **한도 초과를 XML로 응답** → 별도 처리. 서비스 키는 Decoding 키를 받아 한 번만 인코딩.

**CSV 적재와 04:00 동기화**
- CSV 적재는 `TOUR_IMPORT_CSV_DIR` 설정 시에만 서버 시작 때 실행, 전부 upsert라 반복해도 결과 동일.
- 동기화: 바뀐 콘텐츠 upsert, 운영 정보는 하루 300건씩 분할, 끝에 AI 후보 캐시를 `SCAN`으로 찾아 삭제.
- 한도로 중간에 멈추면 **PARTIAL로 기록하고 기준일을 그대로 둬** 다음 실행이 같은 날짜부터 재개. 실패는 FAILED + 웹훅 알림.
- **함정**: 서비스 키가 틀려도 XML로 응답이 와서 FAILED가 아니라 PARTIAL로 기록된다 → 운영에서는 `error_message`로 원인 구분.

**API**: `GET /api/regions`(2단계 목록+축제·관광지 개수, `max-age=86400`), `GET /api/categories?tab=place|festival`. 테스트 108개 통과(신규 57, PR 본문 기준). 다음은 #21 탐색 API.

## 관련
- [[JKYMHS-Backend/남은-API-스택-PR-구성과-개발환경-Docker]], [[JKYMHS-Backend/TourAPI-데이터-수집과-FE-ERD-불일치]], [[JKYMHS-Backend/프로젝트-현황]]

## 출처
- Claude Code 세션 자동 캡처 (/home/yunho/orca/workspaces/JKYMHS-Backend/develop-2-2)
