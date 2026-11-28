# 여행점 ✈️
> 예산과 거리를 입력하면 릴스로 국내 여행지를 고르는 여행 플래너

![여행점 한눈에 보기](https://raw.githubusercontent.com/hackathon-202611-ai-junseung-team/.github/main/docs/images/overview.svg)

## 왜 만드나

여행지를 고를 때 블로그 검색과 SNS 탐색, 비용 계산을 각자 따로 하다 보면 정작 "우리가 갈 수 있는 곳"을 찾기가 어렵습니다.
여행점은 출발지·예산·날짜·이동 거리를 한 번만 입력하면, 조건을 충족하는 지역의 릴스와 예상 경비를 한 화면에서 보여줍니다.
지도에 핀이 하나씩 찍히는 과정에서 선택지를 발견하고, 릴스를 보며 "여기 가고 싶다"를 직접 고르는 경험으로 바꿉니다.

## 핵심 기능

| # | 기능 | 한 줄 요약 |
| :---: | :--- | :--- |
| 01 | 조건 기반 여행지 추천 | 예산·거리·기간을 충족하는 국내 여행지를 지도 핀으로 발견 |
| 02 | 릴��로 여행지 선택 | 각 지역 릴스와 예상 경비를 함께 보고 가고 싶은 여행지를 고름 |
| 03 | AI 일정 자동 생성 | 저장 장소·동행자 속마음·남은 예산을 반영해 최종 코스 제안 |

## 서비스 흐름

| 단계 | 사용자가 하는 일 |
| :---: | :--- |
| 1 | 총예산·출발일·출발지·최대 이동 거리·인원 입력 |
| 2 | 지도에 핀이 찍히는 여행지 릴스 + 예상 경비 탐색 |
| 3 | 마음에 드는 릴스 저장 → 여행지 선택 |
| 4 | 선택 지역에서 장소(숙소·식당·관광지·카페) 담으며 남은 예산 확인 |
| 5 | 동행자 속마음(비공개) 입력 → AI가 최종 일정·공유 링크 생성 |

## 문서

| 문서 | 내용 |
| :--- | :--- |
| [아키텍처](https://github.com/hackathon-202611-ai-junseung-team/.github/blob/main/docs/ARCHITECTURE.md) | 설계 원칙, 시스템 구성도, 데이터 모델, 기술 스택 |
| [기능 명세](https://github.com/hackathon-202611-ai-junseung-team/.github/blob/main/docs/FEATURES.md) | 기능별 목적·입출력·완료 기준 |
| [로드맵](https://github.com/hackathon-202611-ai-junseung-team/.github/blob/main/docs/ROADMAP.md) | 단계별 구현 계획과 검증 시나리오 |
| [협업 가이드](https://github.com/hackathon-202611-ai-junseung-team/.github/blob/main/CONTRIBUTING.md) | 브랜치·커밋·PR 규칙, 로컬 개발 환경 |

## 레포지토리

| 레포 | 설명 |
| :--- | :--- |
| [Front](https://github.com/hackathon-202611-ai-junseung-team/Front) | 웹 프론트엔드 |
| [Back](https://github.com/hackathon-202611-ai-junseung-team/Back) | API 서버 |

## 팀

| 이름 | 역할 | 주요 담당 |
| :--- | :--- | :--- |
| **최용탁** | **Backend** | 도메인 설계, REST API, 배포 |
| **김채현** | **Backend** | DB 설계, 외부 API 연동 (지도·숙박·식당·관광지·카페) |
| **박다운** | **Frontend** | 지도 UI, 릴스 탐색 화면 구현 |
| **김준승** | **Frontend** | 조건 입력·일정 화면, API 연동 |
| **이기쁨** | **Data / QA** | 여행지·경비 데이터 수집, 검증 시나리오 |

상세 역할은 [협업 가이드](https://github.com/hackathon-202611-ai-junseung-team/.github/blob/main/CONTRIBUTING.md#0-팀-역할)를 참고하세요.

**기술 스택**: 프론트엔드 · 백엔드 · DB · 지도 API · AI API ([상세](https://github.com/hackathon-202611-ai-junseung-team/.github/blob/main/docs/ARCHITECTURE.md#7-기술-스택))
