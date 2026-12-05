---
tags: [github, pull-request, ruleset, codeowners, branch-protection]
updated: 2026-12-05
---

# GitHub: closing keyword 자동 닫힘과 코드오너 룰셋 함정

`resolved #N` 같은 닫기 키워드는 **저장소 기본 브랜치로 머지될 때** 대상 이슈/PR을 자동으로 닫는다. 그리고 main 보호 룰셋의 "코드오너 승인 필수"는 일반 승인 개수와 별개 조건이라, 승인이 있어도 머지가 막힌 것처럼 보인다. 둘 다 PR 본문·룰셋을 읽는 방식 때문에 생기는 오해.

## 닫기 키워드가 다른 PR까지 닫는다
- 사례: 리뷰 반영 PR(#161, 대상 `develop`) 본문의 템플릿 항목 `## 해결 이슈`에 `- resolved #160 리뷰 코멘트`라고 적음 → 이 저장소 **기본 브랜치가 `develop`**이라 #161 머지 2초 뒤 `develop→main` PR #160이 자동으로 닫힘(타임라인 `closer: PullRequest #161`). 닫기 키워드의 대상은 이슈뿐 아니라 PR도 된다.
- 복구: PR 재오픈 + 본문 문구를 단순 참조("#160 리뷰 코멘트 반영")로 교체. 리뷰 스레드는 닫혔다 열려도 resolve 상태 유지.
- 예방: 템플릿을 채울 때 `resolved/closes/fixes #N`을 PR 간 참조에 쓰지 않는다. 이슈를 닫으려는 의도일 때만 쓴다(작업 PR이 develop에 머지돼 이슈가 자동으로 닫히게 하는 용도는 정상).

## 룰셋 읽는 법 (main "Protect Main" 예시)
| 필드 | 의미 |
|---|---|
| `required_approving_review_count` | 필요한 승인 수 |
| `require_code_owner_review` | CODEOWNERS에 적힌 사람의 승인이 **별도로** 필요 |
| `require_last_push_approval` | 마지막 푸시한 사람의 승인은 카운트 안 됨 |
| `required_review_thread_resolution` | 리뷰 스레드 전부 resolve |
| `dismiss_stale_reviews_on_push` | 새 푸시 시 기존 승인 무효화 |

- `* @a @b` 식 CODEOWNERS면 모든 파일의 오너가 그 둘뿐이라, **오너가 아닌 사람이 몇 명 승인해도** `REVIEW_REQUIRED`/`BLOCKED`. 승인 1 + 코드오너 필수일 때 실제로 필요한 사람은 **오너 1명**(오너 승인이 카운트도 같이 채움). 리뷰 "요청"이 걸린 사람 수(PR 화면의 4명처럼 보이는 것)는 승인 의무가 아니다.
- 함정: "아무나 2명"으로 바꾸면(count 2 + 코드오너 해제) 필요 인원이 오히려 **1명→2명으로 늘어난다.** 목표가 "사람 덜 필요하게"면 방향이 반대. 룰셋을 바꾸기 전에 현재 필요한 인원을 먼저 계산할 것.
- 룰셋은 변경 전 JSON을 안전한 곳(임시 디렉터리 말고)에 백업해 두고, 되돌릴 땐 바꾼 필드만 되돌린다. 임시 디렉터리 백업은 세션이 바뀌며 사라졌다.
- **CODEOWNERS는 PR의 base 브랜치(main)에 있는 파일이 기준**이다. develop에서 고쳐 develop→main PR에 태워도 이번 PR의 오너 판정은 바뀌지 않는다 → 변경은 다음 PR부터 적용. 오너로 인정되려면 해당 사람에게 레포 Write 이상 권한 필요. 폴더별 오너는 아래 줄이 우선.
- 급할 때 선택지: 오너 승인 받기 / 관리자 bypass 머지 / 코드오너 옵션 **잠깐 끄고 머지한 직후 즉시 복구**(백업 → 한 필드만 변경 → 머지 → 복구 순서로 진행해 원래 설정과 동일하게 복원).
- 필수 상태 체크가 없는 룰셋이면 실패한 체크(유령 Workers Builds 등)는 머지를 막지 않고 `UNSTABLE`로만 표시된다.

## 룰셋에 관리자 bypass 추가 (JOBIS-FE-V2 PR #179, 2026-12-02 캡처)
- 증상: `develop`→`main` PR #179가 빌드 검사 4개·CodeRabbit을 모두 통과했는데도 머지 불가. 원인은 두 가지가 겹친 것.
  - `Protect Main`이 코드오너 승인을 요구하는데(`* @seungw0o @1408bg`) 받은 승인은 오너가 아닌 사람 것뿐이었다.
  - 룰셋의 bypass 대상이 **아무도 지정돼 있지 않아** 저장소 관리자 권한으로도 넘길 수 없었다. 룰셋은 admin이라고 자동으로 우회되지 않는다.
- 해결: `Protect Main`의 bypass 목록에 **Repository admin**을 추가하되 **PR을 통한 머지에서만** 우회하도록 설정. API로 재확인해 현재 계정의 우회 가능 상태를 확인했다.
- 유지되는 것: 브랜치 삭제 금지, force push 금지, PR 필수. 관리자가 아닌 사람은 여전히 코드오너 승인이 필요하다.
- 우회 권한이 생겨도 PR은 계속 `BLOCKED`로 표시된다. 일반 머지가 막혔다는 뜻이고 관리자는 우회 머지할 수 있다. 실제로 `gh pr merge 179 --admin --merge` 방식으로 안내한 뒤 PR #179를 머지해 `origin/main` 반영까지 확인했다.
- 이 머지로 `main`의 Workers 배포(admin-v2, student-v2)가 실행될 수 있다. 배포 결과는 세션에서 **미확인**.
- 아래 PR #217 때 "`Protect Main`은 PR을 통해서만 우회 가능"했던 것은 이 설정 변경의 결과로 보인다. (Claude 보충, PR 번호 순서에 근거한 추정)

## 관리자 bypass 머지 (JOBIS-FE-V2 PR #217, 2026-12 세션)
- bypass 권한은 **룰셋마다 따로** 있다. 이 저장소의 admin은 `Protect Develop`은 항상, `Protect Main`은 **PR을 통해서만** 우회할 수 있었다. 이미 권한이 있으면 "bypass 등록"을 위해 설정을 바꿀 필요가 없다.
- 막힌 이유: 충돌 없음·체크 전부 성공·리뷰 스레드 없음이어도, 승인자 둘이 모두 코드오너가 아니라서 `REVIEW_REQUIRED`/`BLOCKED`였다.
- 기존 PR 화면: 맨 아래 머지 박스에서 **"Merge without waiting for requirements to be met (bypass rules)"** 체크 후 머지(문구는 조금 다를 수 있음).
- **새 PR 화면(Preview)**에서는 상단 "Merge pull request"가 회색이고 우회 체크박스가 보이지 않았다 → 오른쪽 위 `Preview ▾`로 기존 화면 전환을 안내. 전환 후 체크박스가 나타나는지, 새 화면의 `▾` 메뉴에 bypass 항목이 있는지는 **미확인**.
- CLI 대안: `gh pr merge <번호> --repo <owner>/<repo> --merge --admin`
- `develop`→`main`은 **merge commit**으로 합친다. squash·rebase는 두 브랜치 이력이 갈라진다.
- 우회하면 코드오너 확인 없이 `main`에 반영되고 운영 배포로 이어질 수 있다.

## 기존 브랜치 보호 규칙의 관리자 bypass (JOBIS-FE, 2026-12-04 세션)
룰셋이 아닌 **브랜치 보호 규칙**은 "관리자에게도 규칙 적용"(`enforce_admins`)이 **꺼져 있으면** admin 계정이 조건을 못 채워도 머지할 수 있다. `Team-return/JOBIS-FE`(V2와 다른 저장소)는 별도 룰셋이 없고, 확인 당시 설정은 아래와 같았다.

| 규칙 | `main` | `develop` |
|---|---|---|
| PR 필요 | O | O |
| 필요한 승인 수 | **0** | 2 |
| 리뷰 대화 resolve 필요 | O | O |
| admin bypass | 가능 | 가능 |
| force push | 허용 | 허용 |

- 웹: "Merge without waiting for requirements to be met (bypass branch protections)" 체크 후 머지. CLI: `gh pr merge <번호> --admin`
- `main`은 승인이 0개라 리뷰 대화만 전부 resolve되면 bypass 없이 머지된다.
- 주의: admin은 PR 없이 `main`에 직접 push할 수 있고 force push도 열려 있어, 실수하면 히스토리가 덮일 수 있다.
- `enforce_admins`를 CI 도입 때 고려하는 이야기는 [[PR-CI-설계-job-분리-e2e-샤딩-훅과-AI-토큰]].

## 같이 알아둘 것
- PR 리뷰 반영·머지는 기본적으로 Assignee 담당. 마지막 푸시자 본인 승인은 `require_last_push_approval` 때문에 승인 수에 안 들어간다.
- 보호된 `develop`은 직접 푸시가 거부(`Changes must be made through a pull request`)되므로 리뷰 반영 커밋은 별도 브랜치+PR로 올린다.
- CodeRabbit이 diff 밖 줄을 지적하면 인라인 스레드가 아니라 리뷰 본문의 "Outside diff range comments"로 달려 **resolve할 스레드가 없다** → PR에 일반 코멘트로 커밋 해시를 남긴다.

## 출처
- Claude Code 세션 자동 캡처 (/data/project/JOBIS-FE-V2) — [[JOBIS-FE-V2/프로젝트-현황]]
- Claude Code 세션 자동 캡처 (/work/code/project/JOBIS-FE-V2) — PR #217 bypass 머지 안내
- Claude Code 세션 자동 캡처 (/work/code/project/JOBIS-FE) — 브랜치 보호 규칙의 admin bypass 확인
- Claude Code 세션 자동 캡처 (/work/code/project/JOBIS-FE-V2) — `Protect Main`에 관리자 bypass 추가 후 PR #179 머지
