---
tags: [테스트, 뮤테이션테스트, StrykerJS, 단위테스트, ToyVillage]
updated: 2026-11-29
---

# 뮤테이션 테스트와 StrykerJS

**뮤테이션 테스트**는 소스 코드에 작은 버그를 일부러 심고, 기존 테스트가 그 버그를 잡는지 보는 "테스트의 테스트"다. JS/TS 도구는 **StrykerJS**이며 단위 테스트 위에서 돌리는 것이 현실적이다. ToyVillage-Admin-FE 도입은 검토 단계다(2026-11-29 기준 미착수).

## 핵심 개념

- 망가뜨리는 대상은 **테스트 코드가 아니라 소스 코드**. 테스트는 손대지 않고 그대로 돌린다 (테스트가 심판, 망가진 소스가 시험 문제)
- **예외 입력 테스트와 다름**: 예외·엣지 케이스 테스트는 입력을 바꿔 함수를 검사하고, 뮤테이션 테스트는 코드를 바꿔 테스트를 검사한다. 살아남은 mutant는 빠진 엣지 케이스를 알려준다
- **커버리지와 다름**: 커버리지는 코드가 실행됐는지만 알려주고, 결과를 확인했는지는 알려주지 않는다
- 테스트를 AI가 짰든 사람이 짰든 똑같이 검사한다

| 용어 | 뜻 |
|---|---|
| **Mutant** | 버그를 하나 심은 코드 변형 |
| **Mutation operator** | 변형 규칙 (`<`→`<=`, `+`→`-`, 조건 `true`/`false` 고정, 문자열 비우기, 함수 본문 비우기) |
| **Killed** | 테스트가 하나라도 실패 → 버그를 잡음 |
| **Survived** | 전부 통과 → 테스트에 구멍 |
| **No coverage** | 그 줄을 지나는 테스트가 없음 |
| **Timeout** | 무한루프 등. 잡은 것으로 침 |
| **Compile error** | 타입이 안 맞는 mutant. 점수에서 제외 ((Claude 보충) 타입 검사기 플러그인을 쓸 때 나오는 상태) |
| **Mutation score** | 잡아낸 mutant의 비율 |

## 도는 순서 (StrykerJS)

1. 원본으로 테스트를 한 번 돌린다. 실패하면 중단. 이때 어떤 테스트가 어떤 줄을 지나는지 기록
2. 소스를 문자열이 아니라 코드 구조로 분석해 규칙대로 mutant 생성
3. 모든 변형을 코드 한 벌에 스위치처럼 넣고 **한 번에 하나만** 켠다 (빌드 1번). 그 줄을 지나는 테스트만 실행
4. Killed/Survived 등으로 분류
5. 점수와 HTML 리포트 출력

- 프로젝트를 임시 폴더(`.stryker-tmp`)에 복사해 복사본만 바꾼다. `src/` 원본은 그대로
- 하나씩 켜는 이유: 둘을 같이 켜면 어느 변형 때문에 실패했는지 알 수 없음
- Stryker는 규칙 기반. AI가 "그럴듯한 버그"를 만드는 방식(Meta 사례)은 별개

## 예시: 함수 한 줄

ToyVillage의 `src/entities/activity/model/format.ts`:

```ts
export function formatAttachmentCount(count: number): string {
  return count > 0 ? `${count}개` : '-'
}
```

테스트가 `expect(formatAttachmentCount(3)).toBe('3개')` 하나뿐이면 커버리지는 100%지만 (아래는 설명용으로 손으로 추정한 것, 실제 실행 결과 아님):

| 변형 | 판정 |
|---|---|
| `count >= 0` | **Survived** |
| `count <= 0` | Killed |
| 조건을 `true`로 | **Survived** |
| 조건을 `false`로 | Killed |
| 템플릿 문자열 비우기 | Killed |
| `'-'` → `""` | **Survived** |
| 함수 본문 비우기 | Killed |

- 4/7 = 57%. 살아남은 3개는 "0개일 때 `-`"를 확인하지 않았다는 한 가지 구멍
- `expect(formatAttachmentCount(0)).toBe('-')` 한 줄로 셋 다 잡힘
- `toBeDefined()`처럼 대충 짠 단언은 빈 문자열 mutant도 통과시킨다

## 설치와 설정

- `devDependencies`로 설치하는 오픈소스 도구
- **테스트를 만들어 주지 않는다.** vitest/jest로 짠 테스트가 있어야 한다
- 대상 파일은 `mutate`에 직접 적는다

```bash
yarn add -D @stryker-mutator/core @stryker-mutator/vitest-runner
npx stryker run
```

```js
// stryker.config.mjs
export default {
  testRunner: 'vitest',
  mutate: ['src/**/model/**/*.ts', 'src/**/lib/**/*.ts', '!src/**/*.test.ts'],
}
```

- 다른 언어 도구: PIT(Java·Kotlin), mutmut(Python), cargo-mutants(Rust), Infection(PHP), Gremlins(Go), Stryker.NET(C#)

## 비용과 한계

- 시간 ≈ mutant 수 × 테스트 실행 시간. 5분짜리 테스트에 mutant 1,000개면 약 83시간
- 줄이는 법: 해당 줄을 지나는 테스트만 실행(기본), **incremental 모드**, 바뀐 파일만 대상
- **e2e 위에서는 비현실적** (mutant마다 브라우저 테스트 반복). 단위 테스트가 먼저
- 대상은 로직 파일로 좁힘. 페이지·라우팅·UI 컴포넌트·DB 스키마 제외
- 100%는 목표가 아님: 동작이 원본과 같은 **equivalent mutant**는 원리상 못 잡음
- "테스트가 코드 변화를 알아채는가"를 잴 뿐, "구현이 스펙에 맞는가"는 못 잼
- 점수를 KPI로 걸면 점수용 테스트가 생김 (**굿하트의 법칙**)

## AI가 짠 테스트와 함께 쓰기

참고 글(velog, 2026-10-07)의 사례. 글이 인용한 다른 출처는 확인하지 않았다.

- Claude Code가 쓴 테스트 451개 대상, mutant 550개 중 killed 273 · survived 161 · no coverage 116
- 허수 테스트 유형
  - 구현이 내놓은 값을 그대로 기대값으로 씀 (`divide(10, 0)` → `toBe(0)`): 버그를 정답으로 굳힘
  - 소스 파일을 문자열로 읽어 `toContain` 검사 (코드를 실행하지 않음)
  - `expect(true).toBe(true)`
  - 경계값 누락
- 살아남은 mutant 목록을 에이전트에게 주고 보강시킴 (사례: 94.7→96.3%, 60→82%)
- 에이전트 규칙에 "테스트를 고치면 뮤테이션 테스트 실행", "소스를 문자열로 읽는 테스트 금지" 추가
- 처리 기준: 경계값은 그 값 케이스 추가, 빠진 분기는 입력 추가, 로그 문구 상수와 equivalent mutant는 무시

## 단위 테스트의 "단위"

- 기능이 아니라 **함수(작은 코드 단위) 하나**. e2e는 기능 하나를 사용자처럼 처음부터 끝까지 검사
- 예: "예약 생성" 기능 안의 `validation.ts`, `toCreateRequest.ts`, `format.ts`가 각각 단위 테스트 대상
- 함수만 가능한 것은 아님 (zustand 스토어, React 훅, 컴포넌트, API 호출도 가능하나 난이도·도구가 다름)

## ToyVillage-Admin-FE 도입 검토 (2026-11-29)

세션 시점의 코드 확인 결과:

- 테스트는 **Playwright e2e**와 하네스용 `node --test`뿐, **vitest/jest 없음** → 지금 Stryker를 실행해도 돌릴 단위 테스트가 없음
- 순수 로직(`model/`, `lib/`) 약 1,700줄. 후보: `create-work-log-form/model/draft.ts`, `reservation-form/model/validation.ts`, `export-excel/lib/exportPeriod.ts`, `dashboard/model/format.ts`, `shared/lib/calendarDate.ts`
- CI는 lint·typecheck·e2e 4샤드

**정한 것**

- 범위는 `model/`, `lib/`의 **순수 함수**만. 버그가 숨기 쉽고, 변형이 의미 있는 버그가 되며, 빠르고 짜기 쉽기 때문
- 화면·흐름은 기존 e2e, API 계약은 기존 API 하네스가 계속 담당
- 순서: vitest 도입 → 순수 함수 단위 테스트 → Stryker

**아직 안 정한 것** (운영 강도, Claude 추천은 B였고 사용자 답 전에 세션 중단)

- A: 로컬 명령(`test:unit`, `test:mutation:changed`)+하네스 규칙, CI에는 단위 테스트만
- B: A + PR마다 CI가 바뀐 로직 파일만 돌려 리포트 (막지 않음)
- C: B + 점수 미달이면 PR 차단 (equivalent mutant로 억울하게 막힐 위험, 점수 맞추기 테스트)
- "이 도입으로 어떤 문제를 줄이고 싶은가"도 미답

## 관련

- [[ToyVillage-Admin-FE/프로젝트-현황]]
- [[ToyVillage-Admin-FE/하네스-시스템]]
- [[PR-CI-설계-job-분리-e2e-샤딩-훅과-AI-토큰]]
- [[네트워크-레벨-모킹]]

## 출처

- Claude Code 세션 자동 캡처 (/work/code/project/ToyVillage-Admin-FE), 2026-11-29
- https://velog.io/@k-svelte-master/ai-generated-tests-mutation-testing (세션에서 요약한 내용을 옮김)
