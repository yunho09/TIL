---
tags: [gnome, goa, keyring, 캘린더, 트러블슈팅]
updated: 2026-12-14
---
# GNOME 캘린더 할 일 추가 실패 — 키 모음 자격 정보 (goa-daemon 재시작)

GNOME 캘린더에서 할 일을 추가하면 "키 모음에서 자격 정보를 가져오는데 실패했습니다"가 뜨는 문제. 키 모음은 잠겨 있지 않았고, 오래 켜져 있던 **goa-daemon**(GNOME 온라인 계정 서비스)만 읽지 못하고 있어 그 서비스를 다시 띄워 자격 확인이 성공했다.

## 증상
```
추가 실패: Cannot create calendar object: Failed to call tasks::insert:
Failed to obtain an access token for "내 할 일 목록": 키 모음에서 자격 정보를 가져오는데 실패했습니다
```

## 확인한 것
- 키 모음은 **잠금 해제** 상태였다.
- 같은 구글 계정의 저장된 자격 정보가 **새 프로세스에서는 읽혔다**.
- 12월 5일부터 켜져 있던 `goa-daemon`의 자격 확인(`EnsureCredentials`)만 실패했다.

## 해결
```bash
kill $(pgrep -x goa-daemon)   # 다음 호출 때 D-Bus가 자동으로 다시 실행
```
- 재시작 뒤 자격 확인이 성공했고, **구글 계정 재로그인은 필요 없었다**.
- 그래도 같은 오류가 뜨면 캘린더 앱을 닫았다가 다시 연다.
- 실제 할 일 추가까지는 세션에서 시험하지 않았다 (2026-12-14 기준 미확인).

## 원인 (추정, 미확정)
- `gnome-keyring-daemon`이 `goa-daemon`보다 약 1분 늦게 시작돼, goa가 예전 키 모음 연결을 붙들고 있었던 것으로 보인다.

## 재발하면
- 두 데몬의 시작 시각을 비교한다: `ps -eo pid,lstart,cmd`
- goa-daemon을 재시작한다.
- 재부팅 뒤에 또 생기면 일시 조치로는 부족하다. **시작 순서**를 고쳐야 한다.

## 출처
- Claude Code 세션 자동 캡처 (`/home/yunho/.claude/projects/-home-yunho/memory`)
- 명령어와 확인 항목 일부는 같은 폴더의 메모 `goa-keyring-stale-daemon.md`로 보강
