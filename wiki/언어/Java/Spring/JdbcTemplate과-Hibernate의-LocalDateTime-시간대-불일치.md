---
tags: [Spring, JDBC, Hibernate, MySQL, 시간대]
updated: 2026-12-10
---
# JdbcTemplate과 Hibernate의 LocalDateTime 시간대 불일치

같은 `LocalDateTime`을 넣어도 **Hibernate와 JdbcTemplate이 드라이버에 넘기는 방식이 달라**, JVM 시간대와 연결 시간대(`serverTimezone`)가 다르면 DB에 다른 값이 저장된다. JPA 저장을 JdbcTemplate batch로 바꿀 때 조용히 섞이기 쉽다.

## 원인
- Hibernate 7.4: `setTimestamp(Timestamp.valueOf(ldt))`. Connector/J 9.x가 JVM 시간대 → 연결 시간대로 **변환한다**.
- JdbcTemplate: `setObject(ldt)`. 변환 **없이 그대로** 저장한다.
- 예: JVM이 UTC, `serverTimezone=Asia/Seoul`, 넣는 값 10:00 → JPA 행은 `19:00`(읽으면 10:00), JDBC 행은 `10:00`(JPA로 읽으면 01:00).

## 해결
- 바인딩 값을 `Timestamp.valueOf(ldt)`로 넘겨 Hibernate와 같은 경로를 타게 한다.
- 또는 JVM 시간대를 고정한다(`-Duser.timezone=Asia/Seoul`, 컨테이너면 `TZ`).

## 테스트가 못 잡는 이유와 재현
- 개발 PC가 KST면 두 경로가 우연히 같아 통과한다.
- 재현: 테스트에서 `TimeZone.setDefault(UTC)`로 바꾸고(finally에서 복구) 두 경로의 저장 원본 값을 비교한다. 풀의 커넥션이 KST일 때 맺은 세션 시간대를 유지해 운영과 같은 상황이 됐다.

## 관련
[[Spring-Boot-4-JPA-실전-함정-메모]], [[JKYMHS-Backend/성능-개선-6건-구현과-측정-결과-2026-12]]

## 출처
- Claude Code 세션 자동 캡처 (/work/code/project/JKYMHS-Backend/.claude/worktrees/portfolio-writing-plan-646c53)
