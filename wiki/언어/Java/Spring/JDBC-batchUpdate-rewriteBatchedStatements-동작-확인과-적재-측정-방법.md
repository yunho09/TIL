---
tags: [Spring, JDBC, MySQL, 성능측정, JPA]
updated: 2026-12-10
---
# JDBC batchUpdate와 rewriteBatchedStatements — 동작 확인과 적재 측정 방법

MySQL Connector/J는 기본 설정에서 `batchUpdate`로 묶은 문장을 **서버에 행마다 따로 실행**한다. `rewriteBatchedStatements=true`를 켜야 여러 행 INSERT 한 문장으로 다시 써서 보낸다. 실제로 다시 써지는지는 SQL마다 직접 확인한다.

## 동작
- 옵션 없음: 묶음은 자바 쪽에만 있고 INSERT가 행 수만큼 간다. 코드만 보면 batch처럼 보여서 놓치기 쉽다.
- 옵션 켬: `INSERT ... VALUES (...),(...),... AS new ON DUPLICATE KEY UPDATE ...` 형태가 된다. `ON DUPLICATE KEY UPDATE`에도 적용된다.
- 실측(32,547건, 1000건 단위): INSERT 32,547개 → 33개, 최초 적재 18.7초 → 5.3초. 상세는 [[JKYMHS-Backend/성능-측정-기준선과-개선-후보]].

## 주의점
- **반환값이 바뀐다**: 다시 쓴 upsert는 건별 영향 행 수 대신 `0` 또는 `SUCCESS_NO_INFO(-2)`가 온다. `batchUpdate` 반환값을 갱신 건수로 쓰는 코드가 있으면 깨지고, 신규/갱신 구분도 못 한다.
- **영향 범위**: 같은 DataSource의 다른 `batchUpdate`도 함께 바뀐다. 켜기 전에 사용처의 반환값 사용 여부를 확인한다.
- **UPDATE/DELETE는 방식이 다르다**: 여러 행짜리 한 문장으로 다시 쓰는 것은 INSERT/REPLACE뿐이다. UPDATE/DELETE는 `allowMultiQueries`처럼 여러 문장을 묶어 보내며, 공식 문서에 SQL 인젝션 경고가 있다(조사 에이전트의 문서 확인, 직접 측정 안 함). INSERT에서 잰 개선 폭을 UPDATE batch에 그대로 기대하지 말고 따로 잰다.
- **조용한 폴백 가능성**: 드라이버 파서가 대상을 놓쳐 단건으로 보내던 버그가 있었다(VALUES 안의 괄호 [#109377](https://bugs.mysql.com/bug.php?id=109377), [#111203](https://bugs.mysql.com/bug.php?id=111203)). 행 별칭 `AS new`는 다시 쓸 때 문법 오류가 난 버그가 있었다([#99604](https://bugs.mysql.com/bug.php?id=99604), 수정 버전은 표기가 엇갈림).
  - Connector/J 9.7.0에서는 `AS new` + `COALESCE(...)` SQL이 정상으로 다시 써졌다(직접 측정).

## 다시 써지는지 확인하는 법
- 전후의 `SHOW SESSION STATUS LIKE 'Com_insert'` 차이를 본다. 1000건에 +1이면 성공, +1000이면 폴백.
- 세션 카운터는 커넥션별이다. `JdbcTemplate`은 호출마다 다른 커넥션을 쓸 수 있으니 `TransactionTemplate` 하나로 감싸 고정한다.
- `SHOW STATUS`는 별도 권한이 필요 없다. `general_log`를 켜려면 SUPER 권한이 필요하다.
- 테스트에서만 켤 때는 공용 JDBC URL을 건드리지 말고 Hikari 속성을 쓴다.
  ```java
  @TestPropertySource(properties =
      "spring.datasource.hikari.data-source-properties.rewriteBatchedStatements=true")
  ```

## UPDATE batch 직접 측정 (2026-12-10, 위 "직접 측정 안 함"의 후속)
- 5,000건 UPDATE가 `;`로 이은 multi-statement 5번으로 갔다. **서버는 문장을 하나씩 실행·계수**하므로 `Questions`·`Com_update`·general_log 항목 수는 안 줄고 왕복만 준다(왕복 수는 `;` 패턴에서 추정). 시간은 710 → 402ms(잠정치).
- `allowMultiQueries`는 필요 없다. 공식 문서상 rewrite는 설정과 무관하게 multi-queries를 쓴다.
- `hibernate.jdbc.batch_size`를 나중에 켜면 rewrite된 반환값이 `SUCCESS_NO_INFO`라 Hibernate가 검사를 건너뛰어 낙관락 충돌을 놓칠 수 있다(리뷰 지적, 미검증).
- 대량 적재가 안 빨라지면 rewrite 대상이 아닌 구간(건별 SELECT·커밋)을 본다. 어디갈래에서는 건별 커밋을 1,000건 청크로 묶은 것이 175.5 → 5.4초의 대부분이었다([[JKYMHS-Backend/성능-개선-6건-구현과-측정-결과-2026-12]]).

## JPA와 비교할 때
- id를 직접 넣는 엔티티는 `saveAll`이 `merge`로 가서 행마다 SELECT가 먼저 나간다. `Persistable.isNew()`를 구현하면 `persist`로 간다.
- 비교 대상은 둘로 나눈다.
  - `saveAll`(merge): 기존 행 갱신까지 upsert와 의미가 같은 "전" 상태.
  - `persist` + `hibernate.jdbc.batch_size`: 최적화한 JPA. 중복 키에서 예외가 나므로 **최초 적재만** 비교한다.
- JPA batch도 드라이버 옵션이 없으면 16.3초, 켜면 5.3초였다.

## 측정 방법
- 수 초짜리 DB 적재는 JMH 대신 테스트에서 `System.nanoTime`으로 직접 잰다(Claude 판단).
- CSV 파싱·변환은 측정 전에 끝내고 DB 쓰기만 잰다.
- 워밍업 회차는 버리고 반복해 **중앙값과 최소~최대**를 남긴다.
- "최초 insert"와 "전부 update(재적재)"를 따로 잰다. 최초 적재는 회차마다 `TRUNCATE`.
- tmpfs나 durability 완화 설정은 fsync 비용이 사라져 운영과 달라진다. 쓰면 반드시 밝힌다.
- 시간보다 **SQL 문장 수·왕복 수**가 매번 같아서 근거로 믿을 만하다.
- 조회 쿼리를 `EXPLAIN ANALYZE`로 볼 때 `actual time`은 **loop 한 번당 평균(ms)**이다. 총 시간은 시간 × `loops`로 계산한다. `EXPLAIN ANALYZE`는 쿼리를 실제로 실행한다([MySQL 8.4 문서](https://dev.mysql.com/doc/refman/8.4/en/explain.html), [Percona](https://www.percona.com/blog/using-explain-analyze-in-mysql-8/)).
- 환경(CPU·RAM, DB 버전·설정, 드라이버 버전, 데이터 건수, 반복 횟수)과 한계(로컬이라 네트워크 지연 없음, 단일 커넥션)를 함께 적는다.
- SQL 수를 셀 때 Hibernate Statistics는 `JdbcTemplate` 쿼리를 못 센다(미검증). DataSource를 감싸는 도구나 서버 쪽 카운터를 쓴다.
- 측정용 코드는 별도 브랜치에 두고 `@Tag("bench")`로 구분해 develop에 합치지 않는다.

## 출처
- Claude Code 세션 자동 캡처 (/work/code/project/JKYMHS-Backend/.claude/worktrees/portfolio-writing-plan-646c53)
- [Connector/J 성능 속성](https://dev.mysql.com/doc/connector-j/en/connector-j-connp-props-performance-extensions.html), [Vlad Mihalcea 실험](https://vladmihalcea.com/mysql-rewritebatchedstatements/), [Spring Data 엔티티 저장](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
