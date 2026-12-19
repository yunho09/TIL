---
tags: [TourAPI, 데이터수집, ERD, JKYMHS, 어디갈래]
updated: 2026-12-20
---
# TourAPI 데이터 수집(지역·관광지·축제)과 FE↔ERD 불일치 정리

"어디갈래" 백엔드의 지역·관광지·축제 데이터는 한국관광공사 **국문 관광정보 서비스_GW**(TourAPI) 하나로 전부 받는다. 개발계정은 하루 1,000건이라 상세 정보 수집이 약 16일 걸리고, 삭제 예정인 옛 코드(`areaCode2`) 대신 법정동·새 분류 체계를 써야 한다. FE 요구와 ERD가 어긋난 곳은 별도 표로 정리했다. 프로젝트 전반은 [[JKYMHS-Backend/프로젝트-현황]], 이 데이터를 쓰는 PR 구성은 [[JKYMHS-Backend/남은-API-스택-PR-구성과-개발환경-Docker]].

## API 개요
- 신청 대상은 **국문 관광정보 서비스_GW**(data.go.kr 15101578) 1개, Base URL `https://apis.data.go.kr/B551011/KorService2`. 오퍼레이션 이름은 끝이 `2`. 공통 파라미터 `serviceKey`(**Decoding 키**), `MobileOS=ETC`, `MobileApp`, `_type=json`.
- 개발계정은 **자동 승인·하루 1,000건**. 승인 직후엔 게이트웨이 반영에 보통 1시간 안쪽이 걸려 `SERVICE_KEY_IS_NOT_REGISTERED_ERROR`가 날 수 있다(이번엔 바로 동작). 더 필요하면 활용사례 등록 후 운영계정 한도 증가 신청.
- 키는 사용자가 직접 `.env`의 `TOUR_API_KEY=`에 넣는다(Claude가 브라우저에서 키를 꺼내 옮기지 않음). `echo '키=복사한키'` 예시 문구를 그대로 실행하면 가짜 값이 `.env`에 들어가니 **예시 자리표시자는 실제 값으로 바꿔 실행**해야 한다. 빈 `TOUR_API_KEY=` 줄을 만들어 두고 편집기에서 붙여 넣는 편이 안전.

## 데이터별 오퍼레이션
| 필요한 것 | 오퍼레이션 | 비고 |
|---|---|---|
| 지역(시·도→시·군·구) | `ldongCode2` | 법정동 코드 `lDongRegnCd`/`lDongSignguCd` |
| 분류 | `lclsSystmCode2` | 새 분류 lclsSystm1/2/3 |
| 관광지(12)·문화시설(14)·음식점(39)·숙박(32) 목록 | `areaBasedList2`, `searchStay2` | |
| 축제 | `searchFestival2` | `eventStartDate` 필수 |
| 주소·좌표·개요·대표 이미지 | `detailCommon2` | |
| **운영 시간·쉬는 날·행사 시간** | `detailIntro2` | `usetime`/`restdate`, 축제는 `eventstarttime`/`playtime`/`usetimefestival` |
| 추가 이미지·요금 등 반복 정보 | `detailImage2`, `detailInfo2` | |
| 변경·삭제 동기화 | `areaBasedSyncList2` | `modifiedtime`, `showflag` |
| 반경 목록·반려동물 | `locationBasedList2`, `detailPetTour2` | |

## 꼭 알아둘 점
- **`areaCode2`·`categoryCode2`는 "미사용·삭제 예정"**. 지역은 법정동 코드, 분류는 lclsSystm. FE 리서치 기록상 옛 분류(cat1~3)는 관광지의 31%만 채워지고 새 분류는 100% 채워져 있어 실내·실외·스타일 매핑은 새 분류 기준.
- **시·도 코드가 옛 체계와 다르다**: 시·도 16개, 광주+전남이 `12 전남광주통합특별시` 하나로 묶임, 세종은 `36110`(시·도 코드가 5자리), 강원 `51`, 전북 `52`. 화면에 지역 코드를 고정하지 말고 데이터에서 읽어야 한다. 세종처럼 시군구 코드가 시도 코드와 같은 경우는 시군구 행을 따로 만들지 않도록 처리.
- lclsSystm 대분류: AC, C01(추천코스), EV, EX, FD, HS, LS, NA, SH, VE.
- 축제는 날짜가 빠진 것을 목록에서 제외, 진행 상태는 KST 기준. 이번 수집(지난 1년치 876건) 중 오늘 기준 진행·예정은 102건.
- 인기 점수는 TourAPI에 없어 찜·조회 수로 자체 집계(1시간 주기). 출발지 검색은 TourAPI가 아니라 카카오 로컬.
- 전국문화축제표준데이터는 TourAPI 축제가 부족할 때만 보조로(지자체 입력이라 중복 제거 필요).

## 수집 결과와 운영 방법 (2026-11-10)
- `tools/tourapi/collect.py`(표준 라이브러리만): `codes` → `lists` → `intro --limit N` → `export`. `intro`는 항목당 1회 호출하고 하루 한도에 걸리면 멈췄다가 이어서 받는다. `export`는 ERD 컬럼에 맞춘 CSV 4개(`regions`, `lcls_codes`, `contents`, `content_details`)를 만들고 좌표·날짜 없는 항목을 뺀다. 결과 폴더(`tools/tourapi/data/`)는 `.gitignore`.
- 받은 양: 지역 284, 분류 246, 콘텐츠 32,548(관광지 15,314·음식점 13,413·숙박 2,945·축제 876). 운영 시간은 950건 중 941건에 있지만 **쉬는 날은 71건뿐**. 상세 소개는 **16,190건 중 950건**만 받아 15,240건이 남음(하루 950건씩 약 16일).
- 매일 `python3 tools/tourapi/collect.py intro --limit 950 && python3 tools/tourapi/collect.py export`. 하루 한도를 **수집 스크립트와 서버 동기화 배치가 함께** 쓰므로 수집이 끝날 때까지 로컬 서버는 `BATCH_ENABLED=false` 권장. 서버는 `TOUR_IMPORT_CSV_DIR`를 지정하면 시작 시 CSV를 적재한다.
- 실내·실외 매핑 초안 `indoor_outdoor.csv`(소분류 246개 중 추천코스 6개 제외, 중분류 기준 + 이름 예외: 고궁 MIXED·동굴 INDOOR·전시/박람회 INDOOR 등)는 **Claude가 임의로 정한 것이라 사람의 검토 필요**.

## 일일 수집 cron 자동화 (2026-11-15)
- Claude는 세션이 열려 있을 때만 움직여서 수동 수집은 11-08 이후 3일 멈췄다(950/16,190에서 정체). 그래서 **PC의 crontab에 등록**해 세션과 무관하게 돌린다. (Claude 보충: 같은 방식이 필요하면 이 구성을 재사용)
- 구성: `7 * * * * ~/.local/share/tourapi-runner/run.sh` — **매시 7분에 실행하되 스크립트가 "오늘 이미 돌았나"를 확인해 하루 1회만 수집**. 실행되면 `intro --limit 950` 후 곧바로 `export`, 로그는 `~/.local/share/tourapi-runner/logs/날짜.log`.
- 수집 스크립트·실행 파일은 **레포 밖** `~/.local/share/tourapi-runner/`에 둔다 → 브랜치를 바꿔도 `collect.py`가 사라지지 않고 메인 트리에 복원할 필요가 없다. 데이터는 기존 `tools/tourapi/data/`에 쌓인다.
- 매시 실행하는 이유: PC가 꺼져 있던 날도 켠 뒤 첫 7분에 따라잡는다. 대신 PC가 하루 종일 꺼져 있으면 그날은 빠진다. 중단은 `crontab -e`에서 줄 삭제.
- cron 최소 환경에서 데이터 경로·`.env`의 API 키 읽기·당일 중복 건너뛰기를 미리 검증했다(실제 cron 실행은 2026-11-16 00:07이 첫 번째).
- 진행: 2026-11-15 수동 분량 950건 완료 → **1,900/16,190**(14,290 남음). 매일 돌면 11월 27일쯤 완료 예상. 자정 전에 끝나면 다음 날 한도 1,000건은 그대로 남는다.

## FE ↔ ERD 불일치 (P1 위주)
| 영역 | FE 기대 | 기존 ERD | 제안 |
|---|---|---|---|
| 여행 구조 | 여행 > 일정안 여러 개 > 하나 확정 | `schedules` 한 단계 | `trips`+`plans`, `confirmed_plan_id`, `schedule_items`→`plan_id`, 만든 방식 AI/AI_RETRY/MANUAL |
| 여행 지역·출발지 | 시·군·구 여러 곳, 출발지 | 없음 | `trip_regions`, `trips.origin_*` |
| 온보딩 | 스타일 7개 중 1~3개, 시간대 EARLY/MORNING/AFTERNOON, 이동 편의 토글 1개 | 시간대 MORNING/EVENING/ANY, 유모차·휠체어 2개 | `travel_styles`+lcls 매핑, `need_easy_mobility` 하나로 |
| 동의 | 위치·행동 데이터·이메일 알림 | AGE_14/TERMS/PRIVACY/BEHAVIOR_DATA | `LOCATION`, `EMAIL_NOTIFICATION` 추가 |
| 지역 코드 | 법정동 | 옛 `area_code` | `ldong_regn_cd VARCHAR(5)`, `ldong_signgu_cd` |
| 분류·실내외 | lcls 저장, 실내/실외/혼합 라벨 | `tour_cat_code` 하나 | `lcls_systm1/2/3`, 분류 마스터, `contents.io_type` |
| 목록 표시 | 오늘 운영 상태·쉬는 날·행사 시간·장소·빠른 칩 | 자유 텍스트 `operating_hours`뿐 | 운영 시간·쉬는 날·행사 시간 칼럼을 배치로 적재 |
| 추천 요청 | 시·군·구 여러 곳, 실내 위주 | `region_id` 하나 | `recommendation_request_regions`, `indoor_preferred` |
| 반려동물 | 장소 쪽 필터 | 장소 데이터 없음 | `contents.pet_allowed` (TourAPI `detailPetTour2`) |

- **정책 충돌**: PRD는 "현재 위치 좌표 저장 안 함"인데 ERD는 추천 요청의 출발지 좌표가 필수. 선호 시간대도 FE 안에서 온보딩 3개(09·10·13시) vs 추천 요청 4개(09·10·11·13시)로 다르다. 여행 스타일은 8개가 아니라 7개(문화·역사 통합).
- 구현 단계에서 바뀐 것: MySQL 예약어라 `accessible`→`accessible_only`, `content_details.fetched_at`은 NULL 허용(상세 새로고침 규칙은 "행 없음 OR fetched_at NULL OR 7일 경과").
- ERD에는 있지만 FE가 안 쓰는 것: 관심 카테고리(질문 삭제), `users.last_companion_type`, `event_program`·`host`·`homepage` 등 일부 상세 칼럼.

## 수집 데이터를 담는 테이블 구조 (PR #18, 2026-11-11 기준 develop 미반영)
- 당시 develop에는 `User`·`RefreshToken` 테이블뿐이고, 수집 데이터용 엔티티는 `17-feat-content-foundation` 브랜치(PR #18, 대상 브랜치가 develop이 아니라 `15-chore-api-common-base`)에 있다. PR #15·#18이 develop에 합쳐져야 CSV를 적재할 수 있다.
- **`contents`**: 장소·축제 1건=1행, PK `id`=TourAPI contentid. `content_type`(ATTRACTION/FESTIVAL/RESTAURANT/LODGING), `tour_content_type_id`(12 관광지·14 문화시설·15 축제·32 숙박·39 음식점), `sido_region_id`·`region_id`, `lcls1~3`, `category_id`, `io_type`(INDOOR/OUTDOOR/MIXED, lcls3별로 손수 지정, 비 오는 날 실내 추천용), 축제 `event_*`·`playtime_raw`, 운영 `operating_hours_raw`·`open_time`·`close_time`·`rest_date_raw`·`rest_days`·`pet_allowed`, `popularity_score`·`wish_count`·`is_deleted`.
- **`content_details`**(1:1, `@MapsId`): `overview`·`homepage`·`fee`·`contact`·`host`·`age_limit`·`event_program`·`fetched_at`. **`overview`(소개글)와 `content_images`(detailImage2)는 CSV에 없어** 상세 새로고침 배치가 돌 때까지 비어 있다 → AI 추천에서 소개글을 쓸 계획이면 주의.
- `regions`(depth 1 시·도 / 2 시·군·구, `parent_id`), `tour_classifications`(분류 코드 트리), `categories`(group_type PLACE_FILTER/FESTIVAL_FILTER/CHIP)·`category_mappings`, 그리고 `tour_sync_cursors`·`batch_job_logs`.
- **CSV 적재**: `collect.py`가 CSV 4개(contents 32,548행·content_details 950·lcls_codes 246·regions 284)를 만들고, `TOUR_IMPORT_CSV_DIR`를 주면 `TourCsvImporter`가 서버 기동 시 읽는다. 같은 키 한도(하루 1,000건)를 새벽 4시 `TourSyncJob`이 나눠 쓰므로 개발용 키로는 `BATCH_ENABLED=false`를 권한다. `content_details.event_start_time`은 TourAPI에 필드가 없어 항상 비고, 축제 시간은 `operating_hours`(→`playtime_raw`)에 있다. 데이터는 git에 올리지 않는다.
- **수집 데이터 분포 (2026-11-08 기준)**: `io_type` 실내 19,612·실외 10,495·혼합 2,441(비 오는 날 실내 추천용, lcls3별 수동 매핑). 썸네일은 82%에 있지만 **전화번호는 3%(874건)뿐**. 상세 소개 대상은 축제·관광지이고 **음식점·숙박은 수집 대상이 아니다**. 축제는 수집일 1년 전(2025-11-08)을 기준으로 조회해 시작일이 2022-11-01~2027-09-23로 퍼져 있다("최근 1년 시작"이 아님).

## 자동 수집 진행 (2026-11-15 기준)
- 전체 16,190건 중 4,750건(약 29%) 수집, 크론이 하루 950건(API 951회, 한도 1,000 안)씩 받아 PC가 매일 켜져 있으면 **11-27쯤 완료**. PC가 꺼진 날은 그만큼 지연(11-14는 저녁에 켜져 20:12에 실행). 로그 오류 없음.
- 수집이 끝날 때까지 로컬 서버는 `BATCH_ENABLED=false`로 — 서버 배치가 같은 API 키의 하루 한도를 같이 쓴다.

## 운영 소개글 수집과 하루 한도 429 (2026-12-18)
- 운영 04:00 동기화가 소개글(`detailCommon2`)을 하루 약 1,000회 수집(PR #42, `TOUR_SYNC_COMMON_PER_RUN`). 12/9~12/14 배치는 마지막 기록 단계에서 DB 제약 오류로 실패(소개글 저장은 정상), 12/14 수정. 12/18 기준 삭제 제외 전체 32,436곳 중 9,992곳 수집(소개글 있음 9,938, 수집분의 약 0.5%는 원본에 소개글 없음). 종류별 수집: 관광지·문화시설 7,109/15,320, 음식점 1,906/13,311, 숙박 751/2,932, 축제 226/873. 타입 12·14는 DB에서 모두 `ATTRACTION`이라 따로 셀 수 없다(15 FESTIVAL, 32 LODGING, 39 RESTAURANT).
- **문제**: 상세 화면의 즉석 호출이 전부 `429 TOO_MANY_REQUESTS`. TourAPI 개발계정은 **API 종류마다 하루 1,000회**인데 새벽 배치가 `detailCommon2` 한도를 다 쓰기 때문(서버 자체 카운터 한도는 2,000이라 우리가 막은 게 아님). 그 결과 상세를 받아 둔 장소가 0곳(`detailAvailable: false`)이었고, 상세 화면은 소개글을 먼저 받고 실패하면 사진·운영정보도 안 받는 구조라 한도가 남은 다른 API까지 같이 빠졌다. 서버 로그와 Redis 일일 호출 수로 확인(추정이 맞았음).
- **조치**: `TOUR_SYNC_COMMON_PER_RUN` 1000→800(낮용 하루 200회 확보, 완료 예상 1월 10일→15일경, `docker.env`·옛 `jkymhs.env` 모두 수정 후 앱 컨테이너만 재기동, 23초에 200). **PR #55**: 소개글이 429일 때만 운영정보·사진·반려동물을 따로 받아 저장(다른 실패는 지금처럼 즉시 중단해 TourAPI 장애 때 느려지지 않게), 하나도 못 받으면 저장 안 함, 소개글 못 받았을 땐 배치가 모은 소개글·홈페이지를 지우지 않고 `fetched_at`만 갱신, 배치 대상은 `overview_fetched_at`만 보고 고르며 상세를 열어 본 장소를 먼저 처리. 운영 반영은 새 태그로 `deploy.sh`를 따로 돌려야 한다([[운영-서버-도커-compose-전환과-이전-자동화-2026-12]]).
- **운영계정 신청**: 개발계정 1,000회는 자동 승인, 운영계정은 활용사례 등록 후 심의(신청한 계정이 키를 발급받은 계정이어야 함 — 서버 키는 값만 있어 소유 계정을 서버에서 알 수 없음). 2026-12-18 신청서 제출(18개 상세기능, 하루 100,000회 항목). 서비스 URL로 줄 프론트 배포 주소가 없어 GitHub 저장소를 넣었고 반려 가능성이 있어 반려되면 프론트 배포 뒤 재신청. 승인 결과는 이메일, 미확인.

### 소개글 수집 원인·AI 전달용 데이터 계약 (2026-12-14 기준)
- 원인: `detailCommon2`를 일괄로 받는 경로가 없어 상세 화면을 열 때만 한 건씩 받았고, 서버에 TourAPI 키도 없어 새벽 동기화가 계속 건너뛰어졌다. 12/14에 키 설정+수집 단계 추가(PR #42)로 해결.
- DB 제약 오류의 정체는 `OVERVIEW_LAST_ID` CHECK 누락 — [[AI-추천-연동-데이터-의미와-운영-CHECK-제약-불일치]].
- AI가 읽는 위치: `content_details.overview`(TEXT), 받아 본 장소 `overview_fetched_at IS NOT NULL`, 소개글 있음 `overview IS NOT NULL`(원본에 없으면 계속 NULL). 수집 순서는 id순(종류 우선순위 없음), 소개글은 30일마다 재수집돼 바뀔 수 있다. 12/14 기준 32,547곳 중 6,000곳(5,972곳 소개글 있음), 하루 1000건이면 1월 10일쯤 완료.
- 운영계정 승인 후 `TOUR_API_DAILY_CALL_LIMIT`·`TOUR_SYNC_COMMON_PER_RUN`을 올리고(운영 인증키가 따로 나오면 `TOUR_API_KEY`도 교체) 서비스 재시작. 키가 든 `.env` 백업은 설정이 안정되면 삭제.

## 출처
- Claude Code 세션 자동 캡처 (/work/code/project/JKYMHS-Backend/.claude/worktrees/portfolio-writing-plan-646c53)
- Claude Code 세션 자동 캡처 (/data/project/JKYMHS-Backend)
- Claude Code 세션 자동 캡처 (/home/yunho/orca/workspaces/JKYMHS-Backend/develop-2)
