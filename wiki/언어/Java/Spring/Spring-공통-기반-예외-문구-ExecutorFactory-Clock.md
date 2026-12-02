---
tags: [Spring, 예외처리, Clock, TaskExecutor, 바인딩, 테스트]
updated: 2026-12-02
---
# Spring 공통 기반 — 예외 문구, 바인딩 실패, ExecutorFactory, Clock

여러 도메인이 같이 쓰는 공통 코드에서 나온 설계 이유 모음이다. 같은 에러 code에 상황별 문구를 싣는 법, 쿼리 파라미터 타입 변환 실패 문구 정리, 도메인별 스레드 풀 팩토리에서 `initialize()`를 안 부르는 이유, `Clock` 빈으로 시간대와 테스트를 잡는 법을 다룬다. JKYMHS 백엔드 PR #16 코드 기준.

## 같은 code, 다른 message
- FE는 `code`로 동작을 나누고 `message`는 화면에 그대로 띄운다. "일정 30곳 초과"와 "하루 10곳 초과"는 FE 동작이 같으니 code를 새로 만들 이유가 없고 **문구만** 다르면 된다.
- `CustomException(code, message, description)` 생성자를 추가하고 `super(message)`로 넘긴다. 기존 `(code, description)` 생성자는 `errorCode.getMessage()`를 기본 문구로 넘겨 **기존 동작이 그대로**다.
- 핸들러는 `ErrorResponse.of(code, e.getMessage(), e.getDescription())`로 예외가 가진 문구를 쓴다(전에는 항상 `ErrorCode` 기본 문구).

## 바인딩 실패 문구
- 목록 API가 `@ModelAttribute @Valid XxxRequest`로 쿼리 파라미터를 받을 때 `?size=abc`처럼 **타입 변환**이 실패하면 스프링 영어 문구(`Failed to convert property value of type…`)가 FE로 나간다.
- `FieldError.isBindingFailure()`가 true면 타입 변환 실패 → 공통 한국어 문구, false면 `@NotNull`·`@Min` 같은 검증 실패 → 개발자가 적은 문구 그대로.
- 결과 예: `{"message":"입력값이 올바르지 않습니다.","description":"size: 요청 형식이 올바르지 않습니다."}`

## ErrorCode를 공통 PR에서 미리 정의한 이유
- 도메인 PR 7개가 각자 `ErrorCode.java`의 같은 그룹 아래에 한 줄씩 추가하면 머지마다 같은 자리에서 충돌한다 → 공통 PR에서 25개를 한꺼번에 정의.
- 422는 Spring 7에서 deprecated 되지 않은 `HttpStatus.UNPROCESSABLE_CONTENT`를 쓴다.

## ExecutorFactory — 도메인별 스레드 풀
```java
public TaskExecutor create(String name, int core, int max, int queue) {
    if (!asyncEnabled) return new SyncTaskExecutor();   // 테스트: 호출 스레드에서 즉시 실행
    ThreadPoolTaskExecutor e = new ThreadPoolTaskExecutor();
    // 이름 접두사·풀 크기·큐 설정, setWaitForTasksToCompleteOnShutdown(true)
    return e;   // initialize() 호출 안 함
}
// @Bean TaskExecutor recommendationExecutor(ExecutorFactory f) { return f.create("recommendation", 2, 4, 50); }
// @Async("recommendationExecutor")
```
- **도메인마다 따로 두는 이유**: 하나를 공유하면 AI 추천처럼 수십 초 걸리는 작업이 스레드를 다 차지해 "조회 기록 저장" 같은 짧은 작업까지 대기열에서 밀린다.
- **`initialize()`를 안 부르는 이유**: `@Bean`으로 등록하면 스프링이 초기화·종료 정리를 해 준다. 팩토리에서 먼저 초기화하면 한 번 더 초기화돼 스레드 풀이 두 개 생긴다.
- **테스트는 `async.enabled=false`** → `SyncTaskExecutor`라 `sleep`·폴링 없이 바로 결과 확인.
- 종료 시 실행 중인 작업을 최대 10초 기다린다.
- `SchedulingConfig`는 `batch.enabled=false`면 스케줄러 자체를 켜지 않고, 테스트는 배치 메서드를 직접 호출한다.

## Clock 빈
- `Clock.system(ZoneId.of("Asia/Seoul"))`를 빈으로 두고 서비스는 `LocalDate.now(clock)`을 쓴다.
- **이유 1**: 서버·컨테이너가 UTC면 한국 00:00~09:00 사이 `LocalDate.now()`가 "어제"를 돌려줘 축제 진행 상태·D-day가 하루 틀린다.
- **이유 2**: 테스트에서 `MutableClock`(기본 2026-11-09(월) 10:00 KST)을 `@Primary`로 넣고 `setNow`/`advance`로 "축제 종료 다음 날" 같은 경계를 확인한다.
- 관련 메모: [[Spring-Boot-4-JPA-실전-함정-메모]]의 시간대 항목.

## 도메인 간 이벤트 (참고)
- 다른 도메인 Repository를 직접 부르지 않고 이벤트 record로 알린다: 탈퇴(`UserWithdrawnEvent`), 행동 데이터 동의 철회(`BehaviorConsentRevokedEvent`), 행동 신호(`BehaviorSignalEvent`).
- 탈퇴 이벤트는 각 도메인이 **같은 트랜잭션** 안에서 자기 데이터를 먼저 지워야 회원 행 삭제 때 FK 오류가 나지 않는다.
- 행동 신호 가중치: VIEW 1 … VISIT_SATISFIED 10, AI_REMOVE -3.

## 관련
- [[커서-기반-페이지네이션]], [[Spring-enum-FE값-매핑-CodeEnum]], [[JKYMHS-Backend/공통-기반-PR16과-콘텐츠-TourAPI-PR18-구조]]

## 출처
- Claude Code 세션 자동 캡처 (/home/yunho/orca/workspaces/JKYMHS-Backend/develop-2-2)
