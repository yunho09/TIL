---
tags: [claude-code, chrome, gmail, 자동화]
updated: 2026-12-14
---

# Claude in Chrome Gmail 첨부 초안 작성

Claude in Chrome 확장으로 Gmail 임시보관함에 첨부 3개짜리 초안을 만들며 겪은 함정과 요령. 전송은 누르지 않고 초안까지만 만든다. 관련: [[Claude-in-Chrome-웹한글-양식-입력과-디스코드-읽기전용-검색]], [[Figma-Dev-Mode-MCP]].

## 계정부터 확인
- 크롬에 계정이 여러 개면 URL의 `u/0`, `u/1`, `u/2` 슬롯이 각각 다른 계정이다. `u/0`이 쓰려는 계정이라는 보장이 없다.
- 작성 전에 탭 제목의 계정 주소를 확인한다. 학교 계정에 잘못 만든 초안을 지우고 개인 계정에 다시 만든 사례가 있다.

## 입력 요령
- Gmail에서는 **화면 캡처가 시간 초과**되고 요소가 "hidden"으로 잡히는 일이 잦다 → `find`·`get_page_text`·`javascript_tool`로 대신한다.
- 제목 칸은 `form_input`이 동작하지만 본문(contenteditable)에는 안 먹는다 → `javascript_tool`로 넣는다.
- ref 클릭이 반응 없으면 JS 마우스 이벤트를 보낸다.
- `file_upload`는 파일이 있는 **폴더 접근을 먼저 허락**받아야 한다(`request_directory`).
- `browser_batch` 안에 허용되지 않는 `file_upload`가 하나라도 있으면 묶음 전체가 거부돼, 제목·본문이 빈 초안이 남을 수 있다.

## 저장 확인
- 저장한 뒤 목록을 새로고침해 초안과 첨부 개수를 확인하고, 다시 열어 받는 사람·본문을 본다.
- 초안과 이미 보낸 메일의 첨부는 **그 시점의 파일**이다. PDF를 덮어써도 바뀌지 않는다. 보낸 메일은 고칠 수 없으니 새 초안을 만든다.
- 초안이 임시보관함에 없으면 보낸편지함을 먼저 확인한다(이미 발송된 경우).

## 출처
- Claude Code 세션 자동 캡처 (/home/yunho/.config/Claude/scratch-workspaces/68eef3b8-da94-4db5-b563-9565e29705a3/4cebf249-3d72-4a77-a55b-e742194ef06a/scratch-2026-12-01-655b6b)
