---
tags: [커리어, 인턴, 기업조사, 병특]
updated: 2026-12-10
---

# 인턴 후보 기업 조사법 (병특·DSM 선배·채용 사이트)

인턴 후보 회사의 병특 지정 여부, DSM 선배 재직, 열린 공고를 확인하는 방법이다. 검색 요약만 믿지 말고 **원문 페이지를 직접 열어** 확인한다.

## 병특 지정업체 조회 (병무청)

- 검색 화면: https://work.mma.go.kr/caisBYIS/search/byjjecgeomsaek.do
- 목록: `byjjecgeomsaek.do?menu_id=m_m6&pageIndex=1&eopjong_gbcd=1&eopche_nm=<회사명>`
- 상세: `byjjecgeomsaekView.do?menu_id=m_m6&pageIndex=1&byjjeopche_cd=<코드>&eopjong_gbcd=1`
- 볼 항목: 현역배정인원, 보충역배정인원, 현역복무인원, 보충역복무인원 (**9999 = 제한 없음**)
- 지정업체여도 **현역 배정 0명이면 현역 산업기능요원은 지금 어렵다**
- 법인명으로 검색해야 한다 (예: 키링은 레브잇) (Claude 보충)

## DSM 선배 확인

- 링크드인 학교 페이지 필터: `https://www.linkedin.com/school/daedeok-software-meister-high-school/people/?keywords=<회사명>`
  - 키워드가 프로필 어디에든 맞으므로 **"현재 직장" 숫자**가 더 믿을 만함
- DSM 디스코드 `#커리어` 채널: 선배의 채용 공유 글
- JOBIS 관리자(https://admin-v2.jobis-dsm.kr/?year=2024&page=1): 연도별로 학교에 들어온 회사 확인

## 채용 사이트

- **회사 페이지를 직접 연다**: 검색 요약으로는 열린 공고를 놓칠 수 있음
- JS로 목록을 불러오는 페이지(flex.careers.team, groupby.kr)는 정적 fetch로 안 읽힘 → 브라우저로 연다
- 원티드 검색: `https://www.wanted.co.kr/search?query=<검색어>&tab=position`
- 사람인·잡코리아는 SI·ERP가 많이 섞여 직접 걸러야 함
- 공고에서 확인할 것: **학력 조건**(대졸·학사·초대졸 이상 여부), 기간, 마감, 게시일

## 링크드인에서 담당자 찾기

- 작은 회사는 회사 페이지의 사람 탭이 "관련 회원 0명"일 수 있음 → 사람 검색에서 회사명(영문·한글 둘 다)으로 몇 쪽 넘겨 직접 고른다
- 직책은 프로필에서 다시 확인한다 (대표로 알았던 사람이 COO였던 사례)

## 확인 못 한 것

- 회사별 현장실습 수용 여부
- 미성년자(만 17세) 고용 조건
- 학력 미기재 공고의 고등학생 지원 가능 여부 → 지원 전에 문의

## 관련

- [[겨울-인턴-후보-선별과-추가-공고-2026-12]]

## 출처

- Claude Code 세션 자동 캡처 (2026-12-10)
