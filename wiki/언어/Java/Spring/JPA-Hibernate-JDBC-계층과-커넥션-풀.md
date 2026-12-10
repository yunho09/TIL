---
tags: [spring, jpa, hibernate, jdbc, 커넥션풀, 면접]
updated: 2026-12-10
---

# JPA-Hibernate-JDBC 계층과 커넥션 풀

**JPA는 규칙, Hibernate는 그 구현체, JDBC는 DB에 SQL을 전달하는 통로**다. JPA는 JDBC를 대체하지 않고 감싼 것이며, DB와의 연결은 **커넥션 풀**이 미리 만들어 돌려쓴다.

## 계층

```
내 코드
  ↓
Spring Data JPA   → Repository 인터페이스만 쓰면 되게 해 주는 편의 도구
  ↓
JPA               → 규약(인터페이스). @Entity, EntityManager
  ↓
Hibernate         → JPA 구현체. 객체를 보고 SQL을 만듦
  ↓
JDBC              → 자바에서 DB에 SQL을 보내는 표준 API
  ↓
JDBC 드라이버      → MySQL, PostgreSQL 등 DB별 연결 부품
  ↓
DB
```

## `save()`를 호출하면

1. Spring Data JPA가 JPA의 `EntityManager`를 호출한다
2. Hibernate가 객체를 **영속성 컨텍스트**(엔티티를 담아 두는 메모리 공간)에 올리고 INSERT SQL을 만든다
3. **flush**(보통 커밋 직전) 때 JDBC로 DB에 보낸다. 그때까지 SQL을 모아 두는 곳이 **쓰기 지연 SQL 저장소**
   - ID를 DB가 생성하는 `IDENTITY` 방식이면 INSERT가 바로 나간다

- 영속성 컨텍스트 덕분에 값만 바꿔도 UPDATE가 나간다 → **변경 감지(dirty checking)**
- N+1 같은 문제는 실제로 나가는 SQL 로그를 봐야 보인다

## 커넥션 풀

- **커넥션** = 서버와 DB 사이에 데이터가 오가는 길 하나. **커넥션 풀** = 그 길을 미리 여러 개 만들어 두고 돌려쓰는 보관함 (데이터 이동 자체를 말하는 게 아니다)
- 새로 만들 때마다 TCP 연결과 DB 인증이 필요해 비싸다
- 흐름: 빌림 → SQL 실행 → 반납(끊지 않음)
- 빌릴 커넥션이 없으면 **대기**, 너무 오래 걸리면 타임아웃 에러
- 크다고 무조건 좋지 않다. DB도 커넥션마다 자원을 쓴다
- Spring Boot 기본 커넥션 풀은 **HikariCP**
- 트랜잭션이 길면 그동안 반납하지 못한다 → `@Transactional` 안에서 외부 API를 호출하면 풀이 금방 바닥날 수 있다

## 실측: 긴 트랜잭션과 이벤트 N+1 (어디갈래, 2026-12-10)
- `JpaTransactionManager`는 **첫 쿼리가 아니라 `@Transactional`에 들어갈 때** 커넥션을 잡고 커밋까지 쥔다.
- 외부 API 4초 지연·풀 10개·동시 저장 20건: 메서드 전체 트랜잭션은 저장 10건 실패에 상관없는 조회 API까지 실패. 외부 호출을 밖으로 빼고 쓰기만 `TransactionTemplate`으로 감싸자 실패 0건. 풀을 늘리는 것은 외부 장애가 DB로 번지는 구조를 남긴다.
- **N+1은 지연 로딩에서만 생기지 않는다**: 항목마다 `@Async` `AFTER_COMMIT` `REQUIRES_NEW` 이벤트를 발행해도 생긴다(30곳 저장에 SQL 2,595개). 묶음 이벤트 1개로 159개.
- 상세: [[JKYMHS-Backend/성능-개선-6건-구현과-측정-결과-2026-12]] (출처: Claude Code 세션 자동 캡처, /work/code/project/JKYMHS-Backend/.claude/worktrees/portfolio-writing-plan-646c53)

## 면접에서 말할 문장

> JPA는 자바 ORM의 표준 명세이고, Hibernate는 그 구현체입니다. Hibernate가 객체를 바탕으로 SQL을 만들면 내부적으로 JDBC를 통해 DB에 전달합니다. JPA를 써도 결국 JDBC 위에서 동작합니다.

> 커넥션 풀은 DB 커넥션을 미리 만들어 두고 재사용하는 방식입니다. 연결을 매번 맺고 끊는 비용을 줄이고, 동시에 열리는 커넥션 수를 제한해 DB를 보호합니다.

## 관련

- [[JPA-엔티티와-리포지토리]]
- [[JDBC-batchUpdate-rewriteBatchedStatements-동작-확인과-적재-측정-방법]]
- [[겨울인턴-면접-질문-DB-노션-구성]]

## 출처

- Claude Code 세션 자동 캡처 (/home/yunho/.config/Claude/scratch-workspaces/68eef3b8-da94-4db5-b563-9565e29705a3/4cebf249-3d72-4a77-a55b-e742194ef06a/scratch-2026-11-24-b83c0d) — 세션의 설명을 정리한 것으로, 공식 문서 대조는 하지 않았다
