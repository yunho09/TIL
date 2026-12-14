---
tags: [gnome, dock, chrome, wayland, desktop-file]
updated: 2026-12-15
---

# Chrome 독 아이콘 분리 — 창 클래스(app_id) 불일치

Chrome이 켜져 있는데 독에 고정한 아이콘에는 실행 표시가 없는 문제. 떠 있던 Chrome이 고정 런처(`google-chrome`)와 다른 이름(`com.google.Chrome`)으로 실행된 것이 로그에 남아 있었다. 런처 파일을 고치지 않고 **Chrome을 완전히 끈 뒤 독의 아이콘으로 다시 켜서** 해결됐다 (원인은 로그 정황이며 확정은 아님).

## 증상
- Chrome 창은 떠 있는데 독의 Chrome 아이콘에 실행 점이 없어 꺼진 것처럼 보인다.

## 원인 (추정)
- 11월 22일 Chrome 업데이트로 `com.google.Chrome.desktop` 항목이 새로 설치됐다.
- 로그상 문제의 Chrome은 `com.google.Chrome` 이름으로, 이전에 독에서 켠 Chrome은 `google-chrome` 이름으로 실행돼 있었다.
- 독은 이름이 다른 창을 고정 아이콘의 창으로 보지 않고 별개 앱으로 취급한다.

## 해결
- Chrome을 완전히 종료 → **독의 Chrome 아이콘을 눌러** 다시 실행.
- 다시 생기면 Chrome을 무엇으로 켰는지(독, 링크 클릭, 다른 앱)를 확인한다.

## 효과 없던 시도 (되돌림)
- `google-chrome.desktop`의 `StartupWMClass`를 `com.google.Chrome`으로 변경 → 새 아이콘이 따로 생김.
- `com.google.Chrome.desktop`을 만들어 독 고정을 교체 → 증상 그대로.
- 교훈: 런처를 바꾸기 전에 **로그에서 실제 창 클래스를 먼저 확인**한다.

## 관련
- [[독-실행-점-사라짐-런처-수정-직후-재실행]] — 비슷한 증상의 다른 원인(런처 수정과 재실행이 같은 초)

## 출처
- Claude Code 세션 자동 캡처 (/home/yunho), 2026-12-15
