---
tags:
  - orca
  - appimage
  - ubuntu
  - linux
  - fuse
  - 설치
updated: 2026-12-05
---

# Orca IDE 리눅스 설치

Orca는 여러 AI 코딩 에이전트를 git worktree 단위로 병렬 실행하는 IDE(ADE)다. 공식 배포는 **AppImage** 단일 파일인데, Ubuntu 26.04에서는 다운로드해도 **더블클릭으로 열리지 않는다**. 원인은 AppImage type 2가 요구하는 FUSE 2가 최신 우분투에 없기 때문이고, 압축을 풀어 설치하면 root 권한 없이 해결된다.

## 왜 안 열렸나

두 가지가 겹쳤다.

- **실행 권한 없음** — 브라우저로 받은 AppImage는 `+x`가 안 붙어 있다. 이것만으로도 더블클릭이 무반응이다.
- **libfuse2 부재 (진짜 원인)** — 파일 오프셋 8에 매직 바이트 `AI\x02`가 있으면 **AppImage type 2**다. type 2는 실행될 때 자기 자신을 임시로 마운트하는데 여기에 **FUSE 2.x**가 필요하다. Ubuntu 26.04에는 `fuse3`만 설치되어 있고 `libfuse2`는 없다(`libfuse2t64` 패키지가 universe에 있지만 기본 미설치).

```bash
xxd -s 8 -l 4 어떤앱.AppImage      # "AI.." (41 49 02) → type 2
dpkg -l | grep -E 'libfuse2|fuse3'  # fuse3만 있으면 type 2는 그냥 안 열림
```

해결 경로는 두 갈래다.

| 방법 | 장점 | 단점 |
|---|---|---|
| `libfuse2t64` 설치 | AppImage 원본 그대로 사용, **인앱 자동 업데이트 동작** | sudo 필요 |
| 압축 해제 후 설치 | **root 불필요**, FUSE와 무관하게 동작 | 자동 업데이트 불가, 용량 큼 |

여기서는 압축 해제 방식을 택했다.

## 압축 해제 설치 절차

`--appimage-extract`는 FUSE 없이도 동작한다. 이건 Orca뿐 아니라 **모든 type 2 AppImage에 공통으로 쓸 수 있는 우회법**이다.

```bash
chmod +x orca-linux.AppImage
./orca-linux.AppImage --appimage-extract        # → squashfs-root/ (Orca는 약 518MB)
mv squashfs-root ~/.local/opt/orca-ide
```

앱 목록에 등록하려면 아이콘과 `.desktop` 항목을 손으로 넣어줘야 한다. 추출된 트리 안에 이미 다 들어 있다.

- 아이콘: `usr/share/icons/hicolor/{16x16..512x512}/apps/orca-ide.png` → `~/.local/share/icons/hicolor/` 로 복사
- 실행 항목: `~/.local/share/applications/orca-ide.desktop` 작성, `Exec=` 는 추출 폴더의 **`AppRun`** 을 가리킨다 (`AppRun`이 `LD_LIBRARY_PATH` 등 환경을 잡아준다)
- 마무리: `update-desktop-database ~/.local/share/applications`, `gtk-update-icon-cache -f -t ~/.local/share/icons/hicolor`

## ⚠️ `orca` 이름 충돌 — 반드시 `orca-ide`

**우분투에는 `/usr/bin/orca`(GNOME 화면낭독기, screen reader)가 이미 있다.** `~/.local/bin/orca`로 링크를 걸면 PATH 우선순위상 화면낭독기를 가려버린다(접근성 기능 고장).

Orca도 이걸 알고 있어서 **리눅스 빌드는 실행파일 이름 자체를 `orca-ide`로 쓴다.** 앱에 내장된 CLI 런처 스크립트 주석에 이유가 그대로 적혀 있다("avoids Ubuntu GNOME Orca conflict").

```bash
# CLI는 앱 안에 들어 있다. 이 경로를 링크한다.
ln -sf ~/.local/opt/orca-ide/resources/bin/orca-ide ~/.local/bin/orca-ide
which -a orca      # /usr/bin/orca 만 나와야 정상 (화면낭독기)
```

**공식 문서와 번들 스킬은 전부 `orca ...`로 쓰여 있으므로, 리눅스에서는 `orca-ide ...`로 바꿔 읽어야 한다.** (단 Orca 앱 *내부* 터미널에서는 앱이 자체 shim을 PATH에 넣어줄 수 있어 `orca`가 그대로 될 수도 있다.)

## 압축 해제 설치의 한계

- **인앱 자동 업데이트가 동작하지 않는다.** 실행 로그에 `[autoUpdater] APPIMAGE env is not defined, current application is not an AppImage`가 찍힌다. AppImage 런타임이 설정하는 `APPIMAGE` 환경변수가 없어서 업데이터가 갱신 대상 파일을 못 찾는다. 새 버전은 직접 받아 같은 절차로 덮어써야 한다.
- **Wayland 경고** — Electron 앱이라 실행 시 `'--ozone-platform=wayland' is not compatible with Vulkan` 및 vaapi 오류가 뜬다. 실행 자체는 정상이지만, 창이 튀거나 워크스페이스가 끌려가면 `.desktop`의 `Exec=`에 `--ozone-platform=x11`을 붙인다. (Claude Desktop에서 겪은 것과 같은 계열의 문제)
- `.desktop`의 `Exec`에는 `--no-sandbox`가 기본으로 들어간다(공식 AppImage 내장 desktop 파일이 그렇게 되어 있음).

## 사이드바 회색 항목 정리 (2026-12-02)

오래 안 쓴 워크스페이스는 사이드바에서 회색으로 보인다. 정리 방법은 대상에 따라 다르다.

- **워크스페이스(worktree) 삭제** — 로컬 변경 없음, push 완료(원격에 없는 커밋 0)인 것만 지운다. 브랜치와 PR은 남으므로 필요하면 워크스페이스를 다시 열 수 있다. 삭제 후 Orca 목록과 디스크 폴더 양쪽에서 사라졌는지 확인한다.
- **저장소 원래 폴더(예: `develop` 체크아웃)** — 워크스페이스 삭제로는 못 지운다. 사이드바에서 안 보이게 **저장소를 숨겨야** 한다. 폴더와 파일은 그대로이고 `orca-ide repo unhide`로 되돌린다.
- **주의**: 숨긴 저장소도 CLI 목록(`orca-ide` 저장소 목록)에는 계속 나온다. 명령 성공만으로는 부족하고 실제 사이드바에서 사라졌는지 눈으로 확인해야 한다.
- **지우기 전 점검 기준**: 커밋 안 된 파일(→ 필요하면 `git stash`로 보존 후 삭제), push 안 된 커밋, PR 유무, 최근 활동(다른 세션이나 실행 중인 에이전트가 쓰는 중일 수 있음). 해당되면 건드리지 않는다.

## 워크트리가 삭제되지 않을 때 (2026-12-02 세션)

원인에 따라 대응이 다르다. 아래 명령들은 세션에서 **안내만 했고 실행하지 않았다**.

- **저장소 원래 폴더(메인 워크트리)** — Orca에서 항목 옆에 🏠 집 아이콘이 있고 "워크트리 삭제"가 흐리게 비활성화된다. `.git`을 직접 가진 폴더라 지우면 저장소 전체가 사라지므로 git도 Orca도 막는다.
  - 이 폴더에 남은 작업 브랜치만 끝내려면: 커밋이 `origin/develop`에 들어갔는지 확인한 뒤 `git switch --detach origin/develop` → `git branch -d '<브랜치>'`. `develop`은 다른 워크트리가 체크아웃 중이면 바로 옮길 수 없어 detach를 쓴다.
  - 사이드바에서만 없애려면 "Orca에서 프로젝트 제거"(폴더는 디스크에 남음).
- **추적 안 되는 파일이 남음** (예: `.claude/launch.json`) — `--force` 없는 `git worktree remove`는 거부된다. 파일을 확인한 뒤 `git worktree remove --force <경로>`.
- **다른 프로세스가 폴더를 사용 중** — Claude Code 세션이나 셸이 그 안에서 돌고 있으면 먼저 닫는다. Claude Desktop 쪽에서 정리를 막을 가능성도 있다(미확인).
- **잠긴 워크트리** — `~/orca/workspaces/.orca-preparing/<PID>-…`는 Orca가 생성 중에 `orca-create-preparation` 잠금을 건 것이다. `cannot remove a locked working tree`로 거부된다. 생성이 중간에 멈춰 남은 경우가 많다고 추정된다. 먼저 Orca에서 생성을 취소하거나 재시작하고, 그래도 남으면 `git worktree unlock <경로>` → `git worktree remove --force <경로>` → `git worktree prune`.
- 참고: 같은 저장소가 `/data/project/…`와 `/work/code/project/…`처럼 다른 경로로 보여도 같은 폴더면 문제가 아니다.

## 수동 업데이트 사례: 1.4.273 → 1.4.286 (2026-12-02)

- 자동 업데이트가 안 되므로 새 AppImage를 받아 **공식 체크섬과 대조**한 뒤 같은 압축 해제 절차로 덮어 설치했다. 실행 아이콘과 `orca-ide` 링크는 새 버전 폴더를 가리키게 바뀌고, 한글 엔터 대응 설정([[Orca-채팅-UI-엔터-두번-IBus-동기모드]])도 그대로 유지됐다.
- **실행 중인 Orca는 옛 버전 그대로**라 저장 후 `Ctrl+Q`로 완전히 끄고 다시 켜야 적용된다.
- 옛 버전 폴더(1.4.259, 1.4.273)는 열린 터미널이 그 버전으로 돌고 있어 바로 못 지웠다. 터미널이 다 닫힌 뒤 지운다.

## 검증

- 설치본: Orca **1.4.195**, Ubuntu 26.04 LTS, GNOME Wayland에서 실행 확인.
- 앱 내장 CLI `orca-ide --help`로 명령 목록(worktree/terminal/tab/automations/skills 등) 출력되는 것까지 확인.

## 출처

원본 파일 없음 — Claude Code 세션(`/home/yunho`, 2026-09-02~05)에서 직접 설치·검증하며 정리. 공식 문서는 <https://www.onorca.dev/docs>, 저장소는 <https://github.com/stablyai/orca>.

"워크트리가 삭제되지 않을 때" 절: Claude Code 세션 자동 캡처 (/work/code/project/JOBIS-FE-V2).

관련: [[위키-자동-캡처]]
