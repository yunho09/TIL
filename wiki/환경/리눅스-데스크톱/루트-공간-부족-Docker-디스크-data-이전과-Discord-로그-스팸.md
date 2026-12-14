---
tags: [리눅스, 디스크, docker, snap, discord, journald, 로그]
updated: 2026-12-15
---

# 루트 공간 부족: Docker 디스크 /data 이전과 Discord 로그 스팸 차단 (2026-10-23)

루트(`/`) 여유가 하루 사이 19G→6.4G로 줄어 정리했다. "디스크 2개"로 알았지만 실제로는 **SSD 하나를 `/`와 `/data`로 나눠 쓰는 구조**였고, 여유가 큰 `/data`(103G)로 Docker Desktop 디스크를 옮겨 `/` 여유를 **6.4G(94%) → 22G(78%)**로 늘렸다. 이어서 Discord가 만드는 보안 차단 로그 스팸도 막았다.

## Docker Desktop 디스크를 /data로 이전

- 대상: `Docker.raw`(8.8G). 옮긴 위치는 `/data/docker-desktop/Docker.raw`.
- 순서: Docker 종료 → 복사 → **원본과 바이트 단위 동일 확인**(sparse 파일이라 빈 부분이 압축돼 8.8G→6.9G) → 설정에서 새 위치 지정 → 재기동 → 정상 확인 후에야 원본 삭제.
- 확인한 것: 쿠버네티스 노드 Ready·파드 9개 Running·이미지 유지, 옛 디스크를 잡고 있는 프로세스 없음.
- **함정**: Docker를 끄면 자동 재시작 설정(`restart` 정책)이 없는 컨테이너(MySQL·Redis 등)는 같이 멈춘다. 재기동 후 컨테이너 목록을 확인해 직접 다시 켜야 한다(MySQL "ready for connections", Redis `PONG`으로 확인).
- 앞으로 Docker 디스크가 커져도 `/`는 차지 않는다. 이전 정리에서는 이 디스크를 유지하기로 했었다 → [[디스크-정리와-부팅-서비스-최적화-점검]]

## 함께 지운 것

- VS Code 안의 yarn 캐시·휴지통, Homebrew·pkg·electron 캐시, Postman 옛 사본·옛 snap(실사용 `~/.local/opt/Postman`은 무관), Spotify 캐시(재생 시 재다운로드로 처음엔 느림).
- 허락 없이 **손대지 않은 것**: JetBrains 캐시, `~/.wine`, 옛 Claude 세션. (사용자 규칙: 지울 것은 먼저 허락을 받는다.)

## Discord 보안 차단 로그 스팸 (snap system-observe)

- 증상: Discord snap이 프로세스 목록을 읽으려다 AppArmor에 막혀 **차단 경고가 1분에 ~120건** → `kern.log`·`syslog`가 4일에 약 180M씩 증가(누적 ~380M).
- 해결: snap에 원래 정의돼 있던 `system-observe` 인터페이스를 연결 — `pkexec snap connect discord:system-observe`. 실행 중인 Discord에도 즉시 적용(재시작 불필요), 연결 후 75초간 차단 경고 0건.
- 부수 효과: Discord가 실행 중 프로그램 목록을 볼 수 있어 "XX 하는 중" 게임 표시가 동작한다.
- 남은 1건은 별개 종류(스레드 우선순위 변경, 하루 ~3건)라 무시 가능.
- 되돌리기: `pkexec snap disconnect discord:system-observe`.
- 이미 쌓인 로그는 주간 logrotate 때 압축돼 줄어든다.

## 2차 이전: 개발 폴더 심볼릭 링크 + 기본 Docker bind mount (2026-11-15)

루트 여유가 다시 **718MB**까지 줄어 개발 쪽을 `/data`(95GB 여유)로 옮겼다. 결과: 루트 **718MB → 22GB(개발 폴더 이동 후) → 28GB(Docker 이동 후)**, `/data`는 95GB → 63GB.

- **개발 폴더(~21GB → `/data/dev-home`)**: 홈의 `.cache/JetBrains`(3.4G)·`.local/share/JetBrains`(2.2G)·`.npm`(2.8G)·`.vscode`(2.6G)·`.config/Code`(1.4G)·`.yarn`(1.4G)·`.bun`(1.1G)·`.codex`·`.local/lib/node_modules`·`.local/opt/Postman`·`.cache/ms-playwright`·`.cache/pip`·`.cache/pkg`·`.cache/Homebrew`·`.omo`·`.jdks`·`.android` 등. 방식은 "복사 → 검증 → 원본을 **심볼릭 링크로 교체**"라 앱 설정을 바꿀 필요가 없다.
- **기본 Docker(containerd 이미지 3.8G + docker 볼륨·컨테이너 3.1G)**: `/data/containerd`, `/data/docker`로 복사·내용 비교 후 원본 삭제. 원래 경로(`/var/lib/containerd`, `/var/lib/docker`)에는 **`/etc/fstab`의 bind mount 두 줄**로 /data 폴더를 연결 → 재부팅 후에도 유지되고 kind 등 Docker 경로를 쓰는 도구는 설정 변경이 없다. fstab 원본은 `/etc/fstab.bak-20261115`로 백업.
- **부팅 순서 함정**: 재부팅 때 `/data`가 마운트되기 전에 Docker가 먼저 뜨면 **빈 폴더로 시작**할 수 있다. 그래서 마운트 이후에만 Docker가 켜지도록 서비스 드롭인(의존성)을 추가했다.
- 검증: 이미지 10·볼륨 7·컨테이너 5로 이전 전후 개수 동일, kind 노드 Ready, JKYMHS MySQL 볼륨 유지.
- 이전 후 루트 사용처(104GB 중 72GB): 홈 28G(앱 설정 6.6G·`.local` 6.6G·snap 앱 데이터 3.9G·Claude 세션 기록 3.9G), snap 앱 16G, `/usr` 9.4G, 스왑 파일 8G, Homebrew 3.3G, `/opt` 3.1G. 남은 후보: snap 앱·스왑 파일.
- `/data` 쪽 후속 후보: **`/data/docker-desktop`(12GB)** — 10월 24일 이후 안 쓰는 예전 Docker Desktop 디스크(지금은 기본 Docker 사용). `/data`가 부족해지면 가장 먼저 볼 곳.
- 관련: [[Docker-Desktop-쿠버네티스-이미지-손상과-기본-Docker-kind-전환]]

## 3차: 새 200GB 디스크 추가와 /apps·/work 역할 분리 (2026-11-24)

- **역할 분리 결정:** 새 디스크는 **내 작업용**, 기존 `/data` 디스크는 **앱·개발도구용**으로 나눴다. 이름도 `/data`→**`/apps`**, `/data2`→**`/work`**로 바꿨다.
  - `/work`: `code/`(프로젝트·스터디·공모전 등), `files/`(다운로드·사진·문서·비디오). 새 프로젝트는 `/work/code`, 개인 파일은 `/work/files`.
  - `/apps`: Android SDK, 개발도구 캐시(`dev-home`), docker, VM, `.gradle` 같은 큰 도구.
- **이전 절차:** 새 디스크 마운트 지점이 root 소유라 먼저 `chown`으로 내 계정으로 변경 → 이전 대상을 쓰던 서비스(PR Lens 서버 등)는 잠깐 끄기 → 복사 후 원본과 파일 차이 0·개수 일치 확인 → 원본 삭제 → 서비스 재기동·git·Downloads 정상 확인. 옛 경로(`/data/project`, `~/contests`, `~/Downloads`, `~/사진`)에는 **새 위치로 가는 심볼릭 링크**를 남겨 기존 경로·서비스가 그대로 동작하게 했다. 이동 기록은 `/work/move-2026-11-24.log`.
- **공간 변화(약 37GB 이동):** `/data` 여유 11G(93%)→47G(67%), `/` 12G→14G, 새 디스크 여유 148G.
- **200GB를 추가했는데 196G로 보이는 이유:** 파일시스템이 메타데이터용으로 일부를 쓰고, 사용량+남은 공간이 전체보다 조금 모자란 것은 ext4 등의 **root 예약 공간(비상용)** 때문이다. (Claude 보충: ext4 기준 설명)
- **이름 바꾸기(재부팅 후에도 유지):** `/etc/fstab`의 마운트 지점을 새 이름으로 바꾸고(백업 `/etc/fstab.bak-20261124`), 홈의 바로가기(`~/project`, `~/.npm` 등)·하루 알림·PR Lens 설정의 경로도 함께 수정. 옛 `/data`·`/data2`는 새 이름으로 가는 심볼릭 링크로 남김. 도커 bind mount도 새 이름 기준으로 붙는 것까지 확인했으나 **재부팅 후 실제 마운트는 미확인**.
- **파일 앱 사이드바 표시 이름:** "161 GB 볼륨"·"data2"로 뜨던 이름은 fstab 옵션에 **표시용 이름**(x-gvfs-name 계열, Claude 보충)을 넣어 `apps`·`work`로 바꿨다. Windows C드라이브(510GB, NTFS)는 **udev 규칙 `/etc/udev/rules.d/99-windows-name.rules`**로 우분투에서 보이는 이름만 `Windows`로 바꿨고(윈도우 쪽은 무수정), 파일을 지우면 원복된다. 사이드바에 옛 이름이 남으면 파일 앱을 닫았다 다시 연다.
- **결정:** `/`를 200GB로 키우는 것은 하지 않고 현 상태 유지. 나중에 `/`가 다시 차면 크롬 프로필·캐시 같은 큰 것만 `/work`로 빼면 약 15G 확보 가능.

## 4차: 캐시를 /apps로 분산 (2026-11-30)

- 루트 여유 **9.2G → 14G**. `~/.cache/huggingface`(2.7G)·`~/.cache/uv`(0.9G)·`~/.cache/hyperframes`(0.85G)를 `/apps/dev-home/.cache/`로 옮기고, 크기 일치 확인 후 원본 삭제, 원래 자리에 심볼릭 링크.
- **실행 중인 앱의 폴더는 옮기지 않음**(옮기는 중 데이터가 깨질 수 있음): `~/orca/workspaces`(4.7G), `~/.config/google-chrome`(6.5G), `~/.cache/google-chrome`(1.6G), `~/.cache/codex-runtimes`(1.5G), `~/.config/Codex`(0.4G), `~/.claude/projects`(7.7G, 세션이 기록 중).
- 크롬·Orca를 닫고 세션 밖에서 옮기면 약 12G 추가 확보 가능(추정, 미실행).
- sudo가 필요한 후보: `/var` 15G — `journalctl --vacuum-size=200M`, `apt clean`(제안만, 실행 안 함).

## 5차: 캐시·중복 파일 정리 (2026-12-15)

사용자 요청으로 `/`, `/apps`, 다운로드 폴더를 차례로 정리했다.

### `/` (95% → 86%, 여유 5.5G → 15G)
- Chrome 온디바이스 AI 모델·컴포넌트 캐시 약 4.4G(Chrome이 다시 받을 수 있음), Discord·Slack·Spotify 캐시 약 2.5G, 비활성 스냅 3개와 옛 데이터 약 2G, apt 캐시 610M.
- 실행 중인 Chrome·Claude Desktop의 캐시는 건드리지 않았다.

### `/apps` (97% → 74%, 여유 37G)
- **급증 원인:** 하루 전부터 AI 음성(TTS) 모델이 한꺼번에 내려받아져 약 26G 증가. 디스크가 차면서 끊긴 `.incomplete` 7개(약 4.9G)는 쓸 수 없는 조각이라 삭제.
- 현대 공모전이 끝나 `/apps/android`의 AVD 8.8G, `sdk/system-images` 19G, 설치 압축 원본 `dl` 4.1G, `tmp`를 삭제. 에뮬레이터 프로그램·빌드 도구·플랫폼(약 1.3G)은 유지. 에뮬레이터를 다시 만들려면 이미지를 새로 구해야 한다 → [[공모전-2026-11/쉼표-Pleos-에뮬레이터-CLI-설치와-SDK-실측]]

### 중복 파일 (`/work/files/downloads`, `/work` 여유 128G → 131G)
- 내용이 같은 영상·폰트·에셋 231개를 **하드링크**로 합쳐 약 2.8G 확보. 파일 경로는 그대로다. **함정: 한쪽을 제자리 수정하면 다른 쪽도 바뀌므로**, 제출용과 작업용을 따로 고칠 때는 복사해서 쓴다.
- `(1)`·`(2)` 사본은 이름이 아니라 **내용을 비교**해 같은 것만, 원본이 있을 때만 삭제(17개). 이름이 비슷해도 내용이 다른 파일이 있다.
- 압축 파일은 안의 파일이 풀린 폴더에 크기까지 같게 있는지 확인하고 삭제. 다른 곳에 없는 zip은 유지.
- Postman 자동 업데이트가 남긴 옛 백업 폴더·압축 파일(약 750M) 삭제.
- `/data`는 `/apps`로 가는 링크라, `/data/...`와 `/apps/...`가 겹쳐 보여도 **한 벌뿐**이다.

### 남은 후보 (미삭제, 사용 여부 확인 필요)
- AI 음성: `~/tts2` 13G, HuggingFace 캐시 약 12G, `~/melotts` 3.2G.
- Claude Desktop 가상머신 12G(지우면 다시 받음), JetBrains 캐시·데이터 약 7G, Docker 디스크 12G.
- `~/.claude/projects`의 `contests-2026-11` 두 폴더에 같은 세션이 겹침(최대 약 2G). 한쪽에만 있는 세션도 있어 통째로 지우면 안 된다.
- `~/.codex/.tmp` 1.8G(임시 폴더).

## 일반화

- 공간 부족 시 `df`로 파티션 구조부터 본다 — 물리 디스크 수가 아니라 **마운트된 파티션별 여유**가 기준이다.
- 큰 가상 디스크는 "복사 → 바이트 비교 → 새 위치로 기동·검증 → 원본 삭제" 순으로 옮긴다.
- 로그 급증은 `kern.log` 등에서 반복 메시지를 세어(전/후 분당 건수) 원인 앱과 snap 인터페이스 거부(denied)를 찾는다. 관련: [[Discord-영상-로딩-OpenH264-화면공유-뭉개짐]]

## 출처

- Claude Code 세션 자동 캡처 (/home/yunho/.claude/projects/-home-yunho/memory)
- Claude Code 세션 자동 캡처 (/home/yunho, 2026-11-15)
- Claude Code 세션 자동 캡처 (/home/yunho/.claude/projects/-home-yunho/memory, 2026-11-24)
- Claude Code 세션 자동 캡처 (/work/files/downloads, 2026-11-30)
- Claude Code 세션 자동 캡처 (/home/yunho, 2026-12-15)
