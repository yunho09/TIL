---
tags: [Spring, Java, enum, Jackson, JPA, Converter]
updated: 2026-11-30
---
# Spring enum과 FE 값 매핑 — CodeEnum

같은 의미의 값이 FE(`"kids"`), 자바(`Companion.KIDS`), DB(`KIDS`)에서 표기가 다를 때, **enum 상수 하나가 FE 값을 함께 들고** 변환 지점마다 쓸 값을 지정하는 방식이다. 자바 enum은 기본적으로 이름 그대로 주고받아서 FE가 `"kids"`를 보내면 에러가 난다.

## 구조
```java
public interface CodeEnum {
    @JsonValue String code();
}

public enum Companion implements CodeEnum {
    KIDS("kids"), PARENTS("parents");
    private final String code;
    // 생성자 생략
    @Override public String code() { return code; }
}
```

## 변환 지점 3곳
| 위치 | 누가 변환 | 쓰는 값 | 설정 |
|---|---|---|---|
| JSON 본문(요청·응답) | Jackson | `code()` | `@JsonValue` |
| 쿼리 파라미터 → enum | Spring 변환기 | `code()` | `ConverterFactory` 등록 |
| enum ↔ DB | JPA | `name()` | `@Enumerated(EnumType.STRING)` |

- `@JsonValue`는 **JSON에만** 적용된다 → 쿼리 파라미터(`?companion=kids`)용 변환기를 따로 만들어야 한다.
- `CodeEnumConverterFactory implements ConverterFactory<String, CodeEnum>`: 먼저 `code()` 일치를 찾고, 없으면 `name()`을 대소문자 무시로 비교, 둘 다 없으면 `IllegalArgumentException`(→ 400).
- 등록: `WebMvcConfigurer.addFormatters`에서 `registry.addConverterFactory(...)`.
- 변환 세부: 앞뒤 공백은 `trim`(` FRIENDS `→`FRIENDS`로 ②에서 매칭), **빈 값은 null**(필수 여부는 `@NotNull`이 판단), `dog`처럼 둘 다 실패하면 400.
- JSON 쪽은 모르는 값이면 `HttpMessageNotReadableException` → 400.
- **`ConverterFactory<String, CodeEnum>`로 만든 이유**: 스프링은 변환기를 "enum 자기 타입 → 구현한 인터페이스 → `Enum`" 순서로 찾는다. 그래서 이 변환기는 `CodeEnum` 구현 enum에만 적용되고 다른 enum은 기본 변환기가 처리한다.

## 이점
- FE 표기를 바꿔도 `KIDS("kids")`의 괄호 안만 고치면 되고, DB에는 이름이 저장돼 있어 데이터를 건드릴 필요가 없다.
- 새 enum은 `implements CodeEnum`만 하면 JSON·쿼리 파라미터 변환이 적용된다. 구현하지 않은 enum은 Spring 기본 방식(이름 그대로).
- 백엔드 코드는 문자열 대신 상수로만 다뤄 오타가 없고, 없는 값은 입구에서 400으로 막힌다.
- (Claude 보충) 반대로 DB에 이름이 저장되므로 **상수 이름을 바꾸면** 기존 데이터와 맞지 않게 된다.

## 관련
- [[커서-기반-페이지네이션]], [[JKYMHS-Backend/남은-API-스택-PR-구성과-개발환경-Docker]]

## 출처
- Claude Code 세션 자동 캡처 (/home/yunho/orca/workspaces/JKYMHS-Backend/develop-2)
