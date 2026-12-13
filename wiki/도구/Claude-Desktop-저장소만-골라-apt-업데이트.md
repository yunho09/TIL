---
tags: [claude-desktop, claude-code, apt, ubuntu]
updated: 2026-12-13
---
# Claude Desktop 저장소만 골라 apt 업데이트

우분투에서 apt로 설치한 Claude Desktop은 전체 `apt update` 대신 **`claude-desktop.list` 저장소 하나만** 새로고침해 최신 버전을 확인할 수 있다. Claude Code CLI는 Desktop과 버전이 따로라 각각 확인한다.

## 명령

```bash
pkexec apt-get update \
  -o Dir::Etc::sourcelist=sources.list.d/claude-desktop.list \
  -o Dir::Etc::sourceparts=- \
  -o APT::Get::List-Cleanup=0
apt-cache policy claude-desktop    # 설치 버전과 저장소 최신 버전(Candidate) 비교
```

- `Dir::Etc::sourcelist`: 읽을 목록 파일을 이것 하나로 지정
- `Dir::Etc::sourceparts=-`: `sources.list.d/`의 다른 파일은 읽지 않음
- `APT::Get::List-Cleanup=0`: 이번에 읽지 않은 저장소의 기존 패키지 목록을 지우지 않음
- (Claude 보충) 새 버전이 있으면 `pkexec apt-get install --only-upgrade claude-desktop`. 이번 세션은 이미 최신이라 실행하지 않았다.

## 주의

- 확인이 느려 `pkexec` 인증 창에서 멈춘 것처럼 보일 수 있다. 2026-12-13에는 인증 대기가 아니라 단순히 느린 것이었다.
- (Claude 보충) `apt-get update ... | tail; apt-cache policy ...`처럼 묶어 실행하면 종료 코드는 마지막 명령 것이므로, 종료 코드 0만으로 update 성공을 판단하지 않는다.

## 2026-12-13 확인 결과

- Claude Desktop: 19.9903.1이 저장소 최신 → 변경·재시작 없음
- Claude Code CLI: 2.1.341 → 2.1.346 업데이트

## 관련

- [[GNOME-앱목록-독-정리와-상단바-트레이-아이콘-색-입히기]] — Claude 트레이 아이콘 색 교체를 apt 훅·타이머로 되살리는 설정

## 출처

- Claude Code 세션 자동 캡처 (/home/yunho)
