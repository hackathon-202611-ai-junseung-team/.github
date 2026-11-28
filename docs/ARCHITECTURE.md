# 시스템 아키텍처

> [← 조직 홈](https://github.com/hackathon-202611-ai-junseung-team) · [아키텍처](ARCHITECTURE.md) · [기능 명세](FEATURES.md) · [로드맵](ROADMAP.md) · [협업 가이드](../CONTRIBUTING.md)

> **문서 상태**: 구현 기준 설계. 구조나 [기술 스택](#7-기술-스택)이 바뀌면 코드보다 이 문서를 먼저 갱신합니다.

## 목차
1. [한눈에 보기](#1-한눈에-보기)
2. [설계 원칙](#2-설계-원칙)
3. [사용자와 권한](#3-사용자와-권한)
4. [모듈 구성](#4-모듈-구성)
5. [시스템 구성도](#5-시스템-구성도)
6. [데이터 모델](#6-데이터-모델)
7. [기술 스택](#7-기술-스택)
8. [보안 및 데이터 관리](#8-보안-및-데이터-관리)
9. [전제 (가정)](#9-전제-가정)

---

## 1. 한눈에 보기

사용자가 예산·출발지·기간·인원을 입력하면, 서버는 거리·비용 조건을 충족하는 여행지를 필터링하고 릴스 메타데이터와 묶어 반환합니다.
사용자가 여행지를 선택하고 동행자 속마음을 제출하면 AI가 저장 장소·예산·선호를 반영해 최종 일정을 생성하고 공유 링크로 돌려줍니다.

---

## 2. 설계 원칙

모든 설계 결정은 아래 원칙을 따릅니다. 충돌하면 위에 있는 원칙이 우선합니다.

| # | 원칙 | 의미 | 적용 예 |
| :---: | :--- | :--- | :--- |
| 1 | **예산 가시성** | 사용자는 항상 현재 예상 경비와 남은 예산을 볼 수 있어야 한다 | 항목 담기/빼기 시 즉시 재계산 |
| 2 | **단순함** | 지금 필요한 것만 만든다 | MVP 밖 기능은 로드맵으로 |
| 3 | **비공개 선호 보호** | 동행자 속마음은 본인만 보고 AI만 처리한다 | 속마음 입력값은 다른 사용자에게 노출 금지 |
| 4 | **보안 우선** | 민감 정보 암호화, 환경 변수로 키 분리 | API 키·토큰은 코드에 포함 금지 |

---

## 3. 사용자와 권한

```mermaid
flowchart LR
    subgraph U["사용자"]
        A["여행 그룹 생성자"]
        B["동행자 (초대받은 사용자)"]
        C["비회원"]
    end
    subgraph S["접근 범위"]
        A1["여행 조건 설정, 여행지 선택, 일정 확정"]
        B1["속마음 입력, 저장 장소 추가"]
        C1["공유 링크로 최종 일정 열람"]
    end
    A --> A1
    B --> B1
    C --> C1
    A1 -. 포함 .-> B1
```

| 역할 | 할 수 있는 일 | 할 수 없는 일 |
| :--- | :--- | :--- |
| **그룹 생성자** | 조건 설정, 여행지 선택, 일정 확정, 공유 링크 생성 | — |
| **동행자** | 속마음 입력, 릴스 저장, 장소 추가 | 여행지 단독 확정 |
| **비회원** | 공유 링크로 최종 일정 열람 | 편집·저장 작업 전부 |

---

## 4. 모듈 구성

기능 번호는 [FEATURES.md](FEATURES.md)의 번호와 같습니다.

```mermaid
flowchart TB
    subgraph UI["사용자 접점"]
        WEB["웹 프론트엔드"]
    end
    subgraph ENG["처리"]
        A["여행지 추천 · 01"]
        B["릴스 탐색 · 02"]
        C["AI 일정 생성 · 03"]
        D["예산 추적 · 04"]
    end
    DB[("데이터베이스")]
    AI["AI API (일정 생성)"]
    MAP["지도 API"]

    WEB --> A --> DB
    WEB --> B --> DB
    WEB --> C --> AI
    WEB --> D --> DB
    A & B --> MAP
```

| 모듈 | 책임 | 입력 | 출력 | 기능 |
| :--- | :--- | :--- | :--- | :--- |
| 여행지 추천 | 조건 필터링 + 예상 경비 계산 | 예산·출발지·거리·기간·인원 | 조건 충족 지역 목록 + 경비 | 01 |
| 릴스 탐색 | 지역별 릴스 반환 + 저장 관리 | 지역 선택, 저장 액션 | 릴스 카드 목록, 저장 장소 | 02 |
| AI 일정 생성 | 속마음·장소·예산 취합 → AI 호출 | 저장 장소·속마음·남은 예산 | 일차별 코스 + 공유 링크 | 03 |
| 예산 추적 | 담기/빼기 시 잔액 실시간 계산 | 장소 선택 (숙소·식당·관광지·카페) | 예상 총액, 남은 예산 | 04 |

---

## 5. 시스템 구성도

```mermaid
flowchart LR
    U["브라우저<br>웹 프론트엔드"] -->|HTTPS · REST| API["API 서버"]
    API --> DB[("데이터베이스")]
    API --> AI["AI API<br>(일정 생성)"]
    API --> MAP["지도 API<br>(거리·핀)"]
    API --> REEL["릴스 데이터<br>(사전 수집 DB)"]
```

| 구성 요소 | 역할 |
| :--- | :--- |
| API 서버 | 인증·권한 검사, 비즈니스 로직, 외부 API 호출 중계 |
| 데이터베이스 | 여행 그룹·저장 장소·속마음·일정 영구 저장 |
| AI API | 속마음·장소·예산을 받아 여행 코스 텍스트 생성 |
| 지도 API | 거리 계산, 지도 핀 렌더링 |
| 릴스 데이터 | 지역 태그별 릴스 메타데이터 사전 수집 저장소 |

### 핵심 흐름: 여행지 추천

```mermaid
sequenceDiagram
    actor U as 사용자
    participant F as 프론트엔드
    participant A as API 서버
    participant D as DB
    participant M as 지도 API
    U->>F: 조건 입력 (예산·거리·인원·기간)
    F->>A: POST /trips/search
    A->>M: 출발지 반경 거리 계산
    M-->>A: 조건 충족 지역 목록
    A->>D: 지역별 릴스·경비 데이터 조회
    D-->>A: 여행지 목록
    A-->>F: 여행지 카드 (지역명·릴스·경비)
    F-->>U: 지도 핀 애니메이션 + 카드 표시
```

---

## 6. 데이터 모델

```mermaid
erDiagram
    TRIP_GROUP ||--o{ MEMBER : "참여"
    TRIP_GROUP ||--o{ SAVED_PLACE : "저장 장소"
    TRIP_GROUP ||--|| ITINERARY : "최종 일정"
    MEMBER ||--o{ PREFERENCE : "속마음"
    REGION ||--o{ PLACE : "장소"

    TRIP_GROUP {
        uuid id PK
        string title "여행 제목"
        int budget "총예산 (원)"
        string origin "출발지"
        int max_distance_km "최대 이동 거리"
        date depart_at "출발일"
        date return_at "귀환일"
        int headcount "인원"
        string selected_region "선택 여행지"
        timestamp created_at
    }
    MEMBER {
        uuid id PK
        uuid group_id FK
        string nickname
        boolean is_owner
    }
    SAVED_PLACE {
        uuid id PK
        uuid group_id FK
        string name "장소명"
        string region "지역"
        float lat
        float lng
        string reel_url "원본 릴스 URL"
    }
    PLACE {
        uuid id PK
        uuid region_id FK
        string name "장소명"
        string type "accommodation | restaurant | attraction | cafe"
        int price_per_unit "단가 (원)"
        string unit "박 | 인"
        string image_url "이미지 URL (선택)"
        float lat
        float lng
    }
    PREFERENCE {
        uuid id PK
        uuid member_id FK
        string must_do "꼭 하고 싶은 것"
        string avoid "피하고 싶은 것"
    }
    ITINERARY {
        uuid id PK
        uuid group_id FK
        json course "일차별 코스 JSON"
        int estimated_total "예상 총경비"
        string share_token "공유 링크 토큰"
        timestamp created_at
    }
```

---

## 7. 기술 스택

| 영역 | 스택 | 고른 이유 |
| :--- | :--- | :--- |
| 프론트엔드 | (예: React + TypeScript) | |
| 백엔드 | (예: Spring Boot / FastAPI) | |
| 데이터베이스 | (예: PostgreSQL) | |
| 지도 | (예: Kakao Maps API) | |
| AI | (예: Claude API / OpenAI API) | |
| 배포 | (예: Vercel + AWS / Railway) | |

---

## 8. 보안 및 데이터 관리

| 영역 | 규칙 |
| :--- | :--- |
| 접근 제어 | 그룹 멤버 여부를 서버에서 검사. 범위 밖 요청은 403 |
| 속마음 보호 | `PREFERENCE` 조회 API는 본인 것만 반환; AI 호출 시 취합 후 즉시 파기 |
| 민감 정보 | API 키·토큰은 환경 변수로 코드와 분리 |
| 개발 | 실제 개인정보는 저장소에 올리지 않음. 테스트는 가짜 데이터 사용 |

---

## 9. 전제 (가정)

| # | 가정 | 영향 받는 부분 |
| :---: | :--- | :--- |
| A1 | 국내 주요 여행지(50개 이상)의 릴스 메타데이터를 해커톤 전에 수집한다 | 02 릴스 탐색 |
| A2 | 교통비·숙박비·식비 평균 단가 데이터를 확보한다 | 01 조건 추천, 04 예산 추적 |
| A3 | 사용할 지도 API와 AI API를 무료 티어 또는 발급받은 키로 쓸 수 있다 | 01, 03 |
| A4 | MVP는 웹 브라우저 기준으로만 동작하면 된다 (모바일 앱 불필요) | 전체 |
