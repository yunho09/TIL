---
tags: [bash, readline, ssh, 터미널]
updated: 2026-12-05
---
# bash 붙여넣기 흰배경 강조와 겹쳐 보이는 화면

서버 셸에서 붙여넣기가 "깨지고 겹쳐" 보이던 화면은 **정상 동작이 겹쳐 보인 것**으로 판단했다. 흰 배경은 서버의 bash가 방금 붙여넣은 글자를 강조하는 표시다. 비대화형 SSH 접속이 실패해(exit 255) **스크린샷만 근거로 한 판단**이고, 해결 여부는 확인되지 않았다.

## 화면 읽는 법
- **윗줄**: 이미 실행된 명령. `K=$(...)`처럼 변수에 담기만 하는 명령은 **아무것도 출력하지 않아** 바로 아래에 새 프롬프트가 뜬다.
- **아랫줄**: 같은 명령을 다시 붙여넣고 아직 Enter를 치지 않은 상태로 보였다.
- **흰 배경**: 글자 깨짐이나 선택이 아니라 붙여넣은 부분 강조

## 확인
- 아랫줄에서 `Ctrl+C` 후 `echo ${#K}` 실행. 키 값은 노출하지 않고 길이만 본다.
- 0보다 크면 첫 번째 붙여넣기는 제대로 실행된 것

## 강조 끄기
- 현재 접속에서만
  ```bash
  bind 'set enable-active-region off'
  ```
- 접속할 때마다 적용 (서버에서 한 번만 실행). 첫 줄 `$include`는 기존 시스템 키 설정 유지용
  ```bash
  printf '$include /etc/inputrc\nset enable-active-region off\n' >> ~/.inputrc
  ```

## 다른 문제로 봐야 하는 경우
- 한 번만 붙여넣었는데 두 줄이 생기거나, 글자가 실제로 서로 덮어써질 때
- 그때 확인할 것: 붙여넣은 방법(`Ctrl+Shift+V`, `Super+V` 목록, 마우스), tmux 안이었는지

## 관련
- 첫 명령 앞에 `^[[200~`가 붙어 깨지는 것은 별개 증상(bracketed paste): [[Vite-SPA-nginx-정적-서빙과-try_files-캐시]]
- [[클립보드-Super+V-선택-즉시-붙여넣기와-Ghostty-Shift+Insert]]

## 출처
- Claude Code 세션 자동 캡처 (/home/yunho/.claude/projects/-home-yunho/memory), 2026-12-05
