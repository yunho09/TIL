---
tags: [테스트, 뮤테이션테스트, StrykerJS, 단위테스트, ToyVillage]
updated: 2026-11-30
---

# 뮤테이션 테스트와 StrykerJS

**뮤테이션 테스트**는 소스 코드에 작은 버그를 일부러 심고, 기존 테스트가 그 버그를 잡는지 보는 "테스트의 테스트"다. JS/TS 도구는 **StrykerJS**이며 단위 테스트 위에서 돌리는 것이 현실적이다. ToyVillage-Admin-FE는 2026-11-29 기준 라이브러리 추가 PR(#305)만 올렸고, 설정·테스트·CI는 아직 없다.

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

## 판정과 점수 계산

- **잡았다(killed)** = 변형 코드에서 테스트가 **실패**. 평소와 반대로, 일부러 망가뜨렸으니 실패해야 좋다
- Stryker는 정답을 모른다. **정답은 테스트의 `expect` 기대값**이고 Stryker는 통과/실패만 본다. 버그 결과를 기대값으로 베끼면 그대로 정답이 된다
- 점수 = 잡은 것(killed+timeout) ÷ (잡은 것 + survived + no coverage)
- **Ignored**(제외 주석)와 compile error는 계산에서 빠진다

## Equivalent mutant와 제외 주석

- 코드를 바꿨는데 **동작이 원본과 똑같은** 변형. 어떤 테스트로도 못 잡는다
  - 1씩 증가하는 루프의 `i < n` → `i !== n` ((Claude 보충) 개념 설명용. Stryker의 `EqualityOperator`가 `!==`를 만든다는 뜻은 아님)
  - 윗줄에서 `null`을 이미 걸렀는데 아래의 `amount !== null`을 `true`로
  - 빈 배열 조기 반환을 지워도 뒤의 `map`이 빈 배열을 돌려주는 경우
- Stryker는 스스로 판별하지 못해 **survived로 세고 점수가 깎인다** (진짜 8개를 다 잡고 동등 변형이 2개면 80%)
- 제외하려면 주석에 **이유를 꼭 적고** 리뷰에서 확인한다 (남발하면 진짜 구멍까지 숨김)

```ts
// Stryker disable next-line EqualityOperator: i는 1씩 증가하므로 동일
```

- 로그 문구 상수처럼 잡을 수는 있어도 잡을 필요가 없는 변형은 넘어간다

## 비용과 한계

- 시간 ≈ mutant 수 × 테스트 실행 시간. 5분짜리 테스트에 mutant 1,000개면 약 83시간
- 줄이는 법: 해당 줄을 지나는 테스트만 실행(기본), **incremental 모드**, 바뀐 파일만 대상
- **e2e 위에서는 비현실적** (mutant마다 브라우저 테스트 반복). 단위 테스트가 먼저
- 대상은 로직 파일로 좁힘. 페이지·라우팅·UI 컴포넌트·DB 스키마 제외
- 100%는 목표가 아님: 동작이 원본과 같은 **equivalent mutant**는 원리상 못 잡음
- "테스트가 코드 변화를 알아채는가"를 잴 뿐, "구현이 스펙에 맞는가"는 못 잼
- 점수를 KPI로 걸면 점수용 테스트가 생김 (**굿하트의 법칙**)

## e2e에 붙이는 경우

기술적으로는 가능하지만 상시 자동화로는 비추천. 아래 시간은 **실측이 아니라 추정**이고, 실제로 연결되는지도 시험하지 않았다.

- **느림**: mutant마다 e2e를 다시 돌림. e2e spec은 소스를 import하지 않아 "이 줄을 지나는 테스트"를 고르기 어렵다
- **연결을 직접 만들어야 함**: 변형 코드가 dev 서버를 거쳐 브라우저에서 돌고, "몇 번 mutant를 켤지" 신호도 브라우저까지 넘겨야 함. (Claude 보충) 공식 러너의 지원 범위는 도입 전에 확인
- **오판**: flaky 실패가 killed로 잘못 기록됨
- **메우는 비용**: survived를 막으려면 e2e를 추가해야 하고, 하네스의 시나리오 승인·동결을 다시 거침

| ToyVillage 추정 | 시간 |
|---|---|
| mutant 약 2,000개 × e2e 전체(로컬 병렬 6~12분) | 10일 이상 |
| 로직 파일 1개(mutant 약 150) + 관련 spec(1회 20~40초) | 40분~1시간 남짓 |
| 같은 파일을 단위 테스트로 | 1~2분 |

- 로컬에서만 해도 같은 문제. CI처럼 4대로 나눌 수 없어 오히려 불리
- "개발한 파트만" 돌리는 안: 바뀐 것이 `.tsx`면 문구·스타일 값 mutant가 노이즈로 쏟아지고, 로직 파일로 좁히면 대부분의 PR은 검사 대상이 없다. "파일 → spec" 대응표도 직접 만들어야 하고 공용 파일은 애매
- **쓸 만한 용도**: 파일 1~2개를 골라 "e2e가 어느 경계값을 놓치는지" 보는 일회성 진단. 그 결과로 단위 테스트를 둘 곳을 정함
- 예약 `validation.ts` 하나로 실험하자는 제안은 했으나 실행하지 않았다

## QE 관점

- **테스트 피라미드**: ToyVillage는 e2e만 두껍고 단위·통합이 비어 있는 역피라미드. 이번 작업은 단위 층 채우기
- **Shift-left**: 결함은 작성 직후(로컬 단위 테스트)에 잡을수록 싸고, PR CI → QA·운영 순으로 비싸짐
- **Test adequacy**: "우리 테스트를 믿어도 되는가". 커버리지는 실행 여부, 뮤테이션 점수는 결함 탐지 능력 (fault injection과 같은 원리)
- **테스트 오라클**: 뮤테이션은 테스트의 민감도만 재고 기대값이 맞는지는 못 잼. 오라클 근거는 기획·명세·UI 문구에 둔다 (e2e의 시나리오 승인·동결과 같은 원칙)
- **리스크 기반**: 결함 확률 × 영향도가 큰 파일부터 (`draft.ts`는 작성 내용 유실, 예약 `validation.ts`는 잘못된 예약)

## 뮤테이션 없이 단위 테스트만 넣거나 미룰 때

- 약한 단언(`toBeTruthy()`)에 경계값이 빠지면, 테스트가 있어도 `>`→`>=` 실수가 통과
- 버그 있는 현재 결과를 기대값으로 굳히면 버그를 고칠 때 테스트가 깨짐 (뮤테이션도 이건 완전히 못 잡음. 기대값 리뷰가 필요)
- 커버리지만 높으면 거짓 안심. 못 잡는 테스트는 유지보수 비용만 남김
- 나중에 한꺼번에 돌리면 survived가 쌓여 있어 도입이 흐지부지되기 쉬움
- 미루는 장점: 첫 PR이 단순하고 팀이 새로 배울 것이 적음
- 사람이 경계값을 의식해 테스트를 쓰고 꼼꼼히 리뷰한다면 없어도 큰 문제는 없다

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

| 대상 | 실행 방법 | 추가 준비 |
|---|---|---|
| 순수 함수 | 입력 넣고 출력 비교 | 없음 (Node 환경) |
| zustand 스토어 | `getState()`로 읽고 액션 직접 호출 | 없음. **`beforeEach`에서 `setState`로 초기화** (테스트끼리 상태 공유) |
| React 훅 | `renderHook` + `act` | `@testing-library/react`, `jsdom`, 훅이 쓰는 provider(`useSearchParams`면 `MemoryRouter`) |

- `toggle()`을 한 번만 부르고 `true`만 확인하면 일부 변형이 살아남을 수 있다. 양방향을 확인
- URL 상태 훅(`useListSearchParams`)은 "기본값이면 URL에서 지운다" 같은 규칙까지 확인해야 `===`·`delete` 변형이 잡힌다

## vitest

- 단위 테스트를 짜는 문법이자 실행기(러너). `test`·`expect`·`toBe` 문법은 Playwright와 비슷
- **Vite에 내장된 것이 아니라** 같은 팀이 만든 별도 패키지 (`yarn add -D vitest`)
- `vite.config.ts`를 그대로 읽어 경로 별칭·TS 변환·플러그인을 다시 설정하지 않아도 됨. jest는 따로 맞춰야 함
- 역할: **vitest**(테스트 작성·실행) → **Stryker**(vitest를 반복 호출해 테스트를 검사). **Playwright**는 e2e로 유지

## ToyVillage-Admin-FE 도입 검토 (2026-11-29)

세션 시점의 코드 확인 결과:

- 테스트는 **Playwright e2e**와 하네스용 `node --test`뿐, **vitest/jest 없음** → 지금 Stryker를 실행해도 돌릴 단위 테스트가 없음
- 순수 로직(`model/`, `lib/`) 약 1,700줄. 후보: `create-work-log-form/model/draft.ts`, `reservation-form/model/validation.ts`, `export-excel/lib/exportPeriod.ts`, `dashboard/model/format.ts`, `shared/lib/calendarDate.ts`
- CI는 lint·typecheck·e2e 4샤드

**정한 것**

- 범위는 `model/`, `lib/`의 **순수 함수**만. 버그가 숨기 쉽고, 변형이 의미 있는 버그가 되며, 빠르고 짜기 쉽기 때문
- 화면·흐름은 기존 e2e, API 계약은 기존 API 하네스가 계속 담당
- 순서: vitest 도입 → 순수 함수 단위 테스트 → Stryker

**운영 강도 선택지**

- A: 로컬 명령(`test:unit`, `test:mutation:changed`)+하네스 규칙, CI에는 단위 테스트만
- B: A + PR마다 CI가 바뀐 로직 파일만 돌려 리포트 (막지 않음)
- C: B + 점수 미달이면 PR 차단

**제안 흐름 (B안 기준)** — 설계 문서 승인 전이라 확정 아님. "이 도입으로 어떤 문제를 줄이고 싶은가"도 미답

- **PR 1**: vitest·Stryker 설정 + 상위 5개 파일(위 후보) 테스트 + 명령 `test:unit`·`test:mutation`·`test:mutation:changed`(뒤 둘은 직접 만드는 스크립트) + CI + 하네스 규칙. 나머지 파일은 이후 PR로
  - 5개만 먼저 하는 이유: 환경 문제(경로 별칭, eslint boundaries, tsconfig, CI의 변경 파일 탐지)를 작게 확인, 허수 테스트 양상을 보고 규칙 보완 후 확대, 기대값을 사람이 리뷰할 수 있는 크기, 조건·날짜 계산이 많은 중요한 파일 우선
- **설정**: `incremental: true`, `reporters`에 html 포함, `types`·`mock`·`queryKeys`·`use*.ts`는 `mutate`에서 제외
- **테스트 작성 규칙**: 구현 결과를 베끼지 말고 기획·UI 문구 기준으로 기대값 작성, `toBeDefined()`·`toBeTruthy()`만 쓰는 테스트 금지, 경계값(0, 빈 문자열, 시작=종료) 필수
- **로컬**: 고치기 위해 실행 (바로 보강·재실행). 에이전트가 스스로 돌리도록 `harness/shared/code-rules.md`에 규칙 추가. 부담되면 로컬은 선택으로 시작 가능
- **CI**: 잊어도 돌고 결과가 PR에 남는 안전망
  - 단위 테스트는 기존 `check` job에 추가, **실패하면 PR 차단**
  - mutation은 별도 job, `pull_request`에서만, develop 대비 바뀐 로직 파일만 (`actions/checkout`의 `fetch-depth: 0` 필요), **막지 않음**
- **주 1회 정도** 전체 실행(수동)으로 점수 추이 확인 → 현실적 기준이 보이면 C 전환 검토, 범위 확대(스토어 → 로직 있는 훅)

**점수로 PR을 막지 않자고 추천한 이유**

- equivalent mutant 때문에 테스트가 멀쩡해도 미달할 수 있음
- 바뀐 파일만 돌리면 mutant가 적어 점수가 크게 흔들림 (3개 중 1개 생존이면 67%)
- 단위 테스트 0개에서 시작해 기준을 정할 근거가 없음
- 점수 맞추기용 테스트가 생김. 실제로 볼 것은 점수보다 **살아남은 mutant 목록**

**리포트를 보는 곳**

| 방법 | 특징 |
|---|---|
| CI 로그 | 설정 없이 됨. 직접 열어야 해서 잘 안 봄 |
| HTML 리포트 (artifact) | 가장 자세함. 내려받아야 함. 로컬은 `reports/mutation/mutation.html` |
| GitHub Job Summary | 실행 페이지에 바로 표시, 추가 권한 불필요. JSON 결과를 마크다운으로 바꾸는 스크립트 필요 |
| PR 댓글 | 가장 눈에 띔. `pull-requests: write` 권한(현재 `contents: read`)과 댓글 갱신 처리 필요 |

- 처음에는 Job Summary + HTML artifact 추천

### 필요성 근거 (2026-11-29 develop 집계, 세션 보고 기준)

- 소스 446개 파일 중 화면과 분리된 순수 로직은 약 40개 파일, 1,700줄. 대부분은 화면·API 연동이고 e2e가 덮고 있다
- git `fix` 커밋 301개 중 `model/`·`lib/`를 건드린 것은 18개(약 6%). 상당수는 기획 변경이고, 실제 로직 버그로 본 것은 5~6건(세션의 판단): `d8f8e01f` 퇴장<입장 검증 누락, `101752a1` date-time 날짜 처리, `bffe090c` 빈 서버 message, `17b83999` 자동 생성 범위 상한, `5050473a` 열거형 검증
- 결론: 단위 테스트를 대대적으로 까는 게 아니라 **로직 파일만 좁게** 덮고 뮤테이션으로 확인
- e2e 규모는 세션 안에서도 수치가 갈림: 약 140개 파일·약 1,400개 / 11-09 CI 기록 기준 143 spec·1,575개 (인용 전 재확인)

### `.tsx`에 숨은 로직

- 화면 자체(레이아웃·스타일, `.tsx` 약 230개)는 단위 테스트 대상이 아님
- `.tsx` 안의 컴포넌트 아닌 함수가 약 90개. 위험 높음: `NoticeGuidePage.tsx`의 휴관일 달력 계산, `OperatingHoursForm.tsx`의 시간 변환·검증. 그 밖에 `DataTable.tsx` 페이지 번호, `NoticeForm.tsx`의 `validate`, `TaskAssigneeTree.tsx`의 `checkState`, `DateCalendar.tsx` 날짜 파싱
- 대부분 export되지 않아 먼저 `model/`·`lib/`로 옮겨야 테스트 가능
- 제안: 기존 로직 파일 → 화면 속 로직 분리 순. 퍼블리싱 규칙에 "순수 계산은 컴포넌트 파일 밖에" 추가

### 이후 바뀐 제안: 뮤테이션 CI는 나중에

위 B안 흐름보다 뒤에 나온 제안. 설계 문서는 아직 없다.

1. PR 1: vitest + 상위 5개 파일 테스트, Stryker는 **로컬에서만** 돌려 보강. CI에는 `test:unit`만 (실패 시 차단)
2. PR 2~: 나머지 로직 파일을 몇 개씩, 로컬에서 Stryker 확인
3. 화면 속 로직 분리
4. 팀이 익숙해지면 CI에 뮤테이션 리포트 (막지 않음)

- 뮤테이션 자체를 통째로 미루지 않는 이유: AI가 처음 짜는 테스트가 검증 없이 쌓임
- **담당**: 기반 PR은 한 명(설정 충돌 방지, 스타일 통일), 이후는 로직을 만든 사람이 직접 (기대값을 가장 잘 알고, 병목을 피함). 기존 로직 파일은 도메인별 분담 또는 다음에 고치는 사람
- **비용**: 개발용 패키지 3개 + 설정 파일 2개, 배포 번들 영향 없음. 실제 비용은 기대값 리뷰와 survived 판별 시간. 단위 테스트 수 초, 바뀐 파일 뮤테이션 1~2분은 **추정**

### 라이브러리 PR (2026-11-29)

- 이슈 #304 / PR #305 (→ `develop`): `package.json`·`yarn.lock`만 변경
- `vitest` ^5.1.2 (지원 Vite 범위에 현재 8.1.3 포함), `@stryker-mutator/core`·`@stryker-mutator/vitest-runner` ^10.1.1
- `yarn install --immutable`·lint·typecheck 통과, `vitest`·`stryker` 명령 실행 확인. 세션 종료 시점에 CI 결과와 머지는 미확인

**라이브러리 3개인데 diff가 큰 이유** (세션 보고 기준)

- 직접 고친 것은 `package.json`의 라이브러리 이름 세 개뿐이고, 늘어난 줄은 거의 `yarn.lock`(+1,600줄 정도, 자동 생성)
- 전이 의존성까지 설치됨: lock 항목 약 150개, 새 패키지 119개(33MB). 특히 Stryker는 코드를 분석·변형하느라 Babel 계열을 많이 쓴다
- `yarn.lock`은 정확한 버전과 해시를 적는 파일이라 **반드시 커밋**한다 (CI의 `yarn install --immutable` 기준). 리뷰는 `package.json` 변경 줄을 보면 됨
- 전부 `devDependencies`라 배포 번들에는 안 들어감
- PR을 줄이려면 `vitest`만 남기고 Stryker 두 개를 빼는 선택지를 제안함 (세션 종료 시점에 미답)

## 관련

- [[ToyVillage-Admin-FE/프로젝트-현황]]
- [[ToyVillage-Admin-FE/하네스-시스템]]
- [[PR-CI-설계-job-분리-e2e-샤딩-훅과-AI-토큰]]
- [[네트워크-레벨-모킹]]

## 출처

- Claude Code 세션 자동 캡처 (/work/code/project/ToyVillage-Admin-FE), 2026-11-29, 2026-11-30
- https://velog.io/@k-svelte-master/ai-generated-tests-mutation-testing (세션에서 요약한 내용을 옮김)
