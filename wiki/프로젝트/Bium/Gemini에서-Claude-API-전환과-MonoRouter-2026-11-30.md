---
tags: [Bium, 백엔드, ClaudeAPI, MonoRouter, Spring, 영수증]
updated: 2026-11-30
---

# Bium AI 호출을 Gemini에서 Claude API로 전환 + MonoRouter 연결

레시피 추천·레시피 만들기·영수증 사진 읽기 세 곳을 Gemini에서 `claude-opus-5-5`로 바꿨다(bium-be #153, 머지 전 전체 테스트 540개 통과). 로컬에서는 MonoGPT의 중계 서비스 **MonoRouter**를 거쳐 레시피 호출까지 확인했다.

## 구현 결정과 근거
- 공식 `com.anthropic:anthropic-java:3.14.0` 사용, Gemini 코드와 `GEMINI_*` 환경변수 삭제. 코드는 `global/claude/`.
- **temperature 삭제**: Opus 5.5는 이 값을 받지 않는다.
- **effort 기본 `low`**: 짧은 JSON 작업이고 화면이 결과를 기다린다. Opus 5.5 기본값은 `medium`이고 thinking은 끌 수 없어 명시한다.
- 구조화 출력은 쓰지 않고 시스템 프롬프트로 JSON 하나를 요청, 텍스트 블록만 반환. 기존 파서를 그대로 쓴다.
- 429 → `AI_QUOTA_EXCEEDED`, 그 밖의 API·연결 오류와 거절·`max_tokens` 잘림 → `AI_REQUEST_FAILED`. 로그에 키를 남기지 않는다.
- 연결 5초, 요청 60초, 재시도 1회, `max-tokens` 16000.

## 환경변수
| 이름 | 기본값 | 설명 |
|---|---|---|
| `ANTHROPIC_API_KEY` | (필수) | 없어도 서버는 뜨고 호출 때 실패 |
| `CLAUDE_MODEL` | `claude-opus-5-5` | |
| `CLAUDE_EFFORT` | `low` | |
| `CLAUDE_BASE_URL` | `https://api.anthropic.com` | 중계 주소로 교체 가능 |
| `CLAUDE_REFUSAL_FALLBACK` | `true` | 안전 거절 시 서버가 다른 모델로 재시도(베타). MonoRouter에서는 `false` |

## 게이트웨이용 키 헤더
- 구현 일꾼 보고: Java SDK 3.x의 `apiKey()`는 `Authorization: Bearer`로 보낸다. 그래서 `putHeader`로 `X-Api-Key`에 넣고, `Authorization`이 안 나가는지 테스트했다.

## MonoRouter
- MonoGPT 크레딧으로 OpenAI·Anthropic·Gemini API를 대신 호출하는 중계 서비스. Anthropic 주소는 `https://monogpt.kr/api/monorouter/v1/anthropic`, 경로 `/v1/messages`, `x-api-key` + `anthropic-version` 헤더로 공식 API와 형식이 같아 SDK는 주소만 바꾸면 된다.
- 실제 호출에서 `X-Api-Key`, API 버전 헤더, effort 설정이 모두 통했다. 거절 fallback은 끈 상태라 통과 여부 미확인.
- 키 발급 때 **허용 모델을 좁히고 크레딧 한도를 낮게**(여기선 5,000) 잡는다. 키는 git에 안 올라가는 BE `.env`에만 둔다.
- 주의: 요청 내용(냉장고 재료·영수증 사진)이 MonoGPT 서버를 거치고, 발급 화면상 키는 "민감정보보호 OFF"로 만들어진다.

## 실측 (2026-11-30)
| 호출 | 시간 |
|---|---|
| 레시피 추천(임박 재료 우선) | 39초 |
| 레시피 1개 만들기("김치찌개") | 9초 |
| 레시피 4개 추천(일반) | 38초 |

- 세 번에 538 크레딧(회당 약 150~200).
- 추천이 약 40초 걸리는 것이 남은 문제. 후보는 더 빠른 모델(키 허용 모델도 추가해야 함), 추천 개수 감소, 대기 화면 보강이며 **미결정**.

## 영수증 사진 처리 변화
- Claude API는 **HEIC/HEIF를 받지 않는다** → JPG·PNG·WEBP만 허용.
- 이미지는 base64 기준 5MB(원본 약 3.75MB) 한도. 큰 JPG·PNG는 긴 변 2576px 이하 JPG로 재인코딩, 큰 WEBP는 JDK가 못 읽어 413 `RECEIPT_IMAGE_TOO_LARGE`.
- 미디어 타입은 업로드 Content-Type이 아니라 파일 앞 바이트로 판정.
- FE(#187)는 HEIC를 JPG로 바꾸고 3.5MB 초과 사진을 줄여 보낸다. 브라우저가 HEIC를 못 열면 JPG로 올려 달라고 안내.
- 미확인: 실제 영수증 사진 호출. 재인코딩하면 EXIF 회전이 사라져 사진이 옆으로 누울 수 있다.

## 관련
[[Bium/레시피-추천-API-Gemini-서버-이전-설계]], [[Bium-백엔드-연동-기술-메모]], [[Bium/기능-머지와-UI-가독성-개편-2026-11-30]]

## 출처
- Claude Code 세션 자동 캡처 (/home/yunho/orca/workspaces/bium-fe/fridge2-purchase-cycle)
