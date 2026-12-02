---
tags: [claude-code, git, 설정]
updated: 2026-11-28
---
# Claude Code AI 표기(Co-Authored-By) 끄기

Claude Code가 커밋에 붙이는 `Co-Authored-By` 줄과 PR 본문의 `Generated with Claude Code` 줄은 저장소의 `.claude/settings.json`에서 `attribution`으로 끈다. 파일을 git에 올리면 그 저장소에서 Claude Code를 쓰는 팀원 전원에게 같은 설정이 적용된다.

## 설정
```json
{
  "attribution": { "commit": "", "pr": "", "sessionUrl": false },
  "includeCoAuthoredBy": false
}
```
- `commit`·`pr`을 빈 문자열로 두면 해당 표기가 사라진다. 설정 직후 세션의 커밋·PR 표기 지침이 "표기 줄 넣지 않음"으로 바뀌는 것으로 적용 확인.
- **`sessionUrl: false`가 따로 필요하다.** 기본값 `true`라 웹·Remote Control 세션에서는 `Claude-Session:` 트레일러와 PR 본문 세션 링크가 계속 붙는다(CodeRabbit 지적으로 발견, Claude Code 2.1.292에서 확인).
- 예전 버전은 `attribution: false` 한 줄 형식을 거부하므로 **객체 형식**으로 쓴다. `includeCoAuthoredBy: false`는 구버전용.
- 이 설정은 Claude Code만 읽는다. Codex 등 다른 도구는 `AGENTS.md`/규칙 문서에 "표기 줄 금지"를 문장으로 적어야 한다.
- 개인 메모리에 "표기 넣지 않음"을 적어도 리마인더 지침이 표기를 붙이라고 하면 충돌하므로, 설정으로 끄는 쪽이 확실하다.

## CodeRabbit 요약 블록 (2026-11-28)
- 커밋·PR 본문에서 AI 문구를 빼도, 저장소의 CodeRabbit 봇이 PR 본문에 "Summary by CodeRabbit" 블록(coderabbit.ai 링크)을 자동으로 덧붙일 수 있다(bium-be #99). AI 흔적을 모두 없애려면 본문을 따로 편집해야 한다.
- 출처: Claude Code 세션 자동 캡처 (/home/yunho/orca/workspaces/bium-be/tilapia)

## 전역 적용과 열려 있는 세션 (2026-12-02)
- 저장소별이 아니라 **전역 `~/.claude/settings.json`**에 같은 `attribution` 설정을 넣으면 터미널·Desktop·서브에이전트가 모두 따른다. 프로젝트 설정이 덮어쓰는지 확인 필요(ToyVillage Admin FE는 이미 꺼져 있었음).
- 보강으로 전역 CLAUDE.md에 "커밋·PR에 AI 표시 금지" 절을 두어 서브에이전트·팀 일꾼에도 적용하고, 일꾼에게 커밋을 맡길 때 브리프에 규칙을 적게 함. 메모리에도 기록.
- 이미 올라간 커밋·PR은 그대로이고 앞으로 만드는 것부터 적용. 설정을 바꾸기 **전에 시작한 세션**은 반영 여부가 불확실 → 그 세션에서 "AI 서명 빼고"라고 말하거나 새 세션으로 연다.
- **세션 간 알림은 권한 모드가 다르면 수신 세션이 붙잡아 두고**(사용자 승인 대기), 승인 없이 만료되면 전달되지 않는다. 재전송해도 또 붙잡히므로 "전달됨"으로 보고하면 안 된다.

## 관련
- [[ToyVillage-Admin-FE/팀-작업-규칙-하네스-문서]] — 이 설정을 적용한 사례

## 출처
- Claude Code 세션 자동 캡처 (/data/project/ToyVillage-Admin-FE) — 2026-10-07
