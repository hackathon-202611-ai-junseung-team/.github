# 협업 가이드

> [← 조직 홈](https://github.com/hackathon-202611-ai-junseung-team) · [아키텍처](docs/ARCHITECTURE.md) · [기능 명세](docs/FEATURES.md) · [로드맵](docs/ROADMAP.md)

## 0. 팀 역할

| 이름 | 역할 | 담당 업무 |
| :--- | :---: | :--- |
| **최용탁** | **Backend** | • 도메인·DB 설계<br>• REST API 구현, 배포 |
| **김채현** | **Backend** | • 외부 API 연동 (지도·숙박·식당·관광지·카페)<br>• 여행지 필터링·경비 계산 로직 |
| **박다운** | **Frontend** | • 지도 UI, 릴스 탐색·저장 화면<br>• 지도 핀 애니메이션 |
| **김준승** | **Frontend** | • 조건 입력·예산 추적·일정 화면<br>• API 연동, 예외 처리 화면 |
| **이기쁨** | **Data / QA** | • 여행지·경비 데이터 수집·정제<br>• 검증 시나리오 작성 및 테스트 |

---

## 작업 흐름

```mermaid
flowchart LR
    A["이슈 생성<br>(템플릿 사용)"] --> B["main에서<br>브랜치 분기"]
    B --> C["커밋<br>(Conventional Commits)"]
    C --> D["PR 생성<br>→ main"]
    D --> E["리뷰 1인 승인<br>(해커톤: 셀프 머지 허용)"]
    E --> F["Squash and Merge<br>(브랜치 자동 삭제)"]
```

## 1. 브랜치 및 커밋 규칙

### 브랜치 전략
- 해커톤이므로 `main`에서 직접 분기합니다.
- **브랜치 이름**: `<prefix>/<작업명>` (소문자, 하이픈 `-` 사용)

| Prefix | 사용 목적 | 예시 |
| :--- | :--- | :--- |
| `feat` | 새로운 기능 | `feat/map-pin-animation`, `feat/ai-itinerary` |
| `fix` | 버그 수정 | `fix/budget-calculation` |
| `docs` | 문서 | `docs/readme` |
| `refactor` | 리팩토링 (기능 변경 없음) | `refactor/trip-service` |
| `chore` | 빌드·설정·패키지 | `chore/update-dependencies` |

---

### 커밋 메시지 규칙

**Conventional Commits**를 따릅니다.

```gitcommit
<type>: <작업 요약 (50자 이내)>

## 변경 이유
- 어떤 문제를 해결하려 했는지

## 변경 내용
- 무엇을 어떻게 바꿨는지

Resolves: #이슈번호 (선택)
```

#### 커밋 타입
- `feat`: 새로운 기능
- `fix`: 버그 수정
- `docs`: 문서
- `refactor`: 리팩토링
- `test`: 테스트
- `chore`: 빌드, 패키지, `.gitignore` 등

---

## 2. PR 규칙

### PR 제목
`[<Type>] <작업 요약>` 형태로 씁니다.
- 예시: `[Feat] 조건 기반 여행지 추천 API 구현`
- 예시: `[Fix] 예산 초과 필터링 오류 수정`

### 리뷰 및 머지
1. **1인 이상 승인** 후 머지합니다. (해커톤에서는 셀프 머지 허용)
2. **Squash and Merge**로 히스토리를 정돈합니다.
3. 머지된 브랜치는 바로 삭제합니다.

---

## 3. 로컬 개발 환경

### 프론트엔드
```bash
npm install
npm run dev
```

### 백엔드
```bash
# 의존성 설치 → DB 마이그레이션 → 서버 실행
# 각 레포 README를 참고하세요
```

---

## 4. 주의
- API 키, 개인정보는 커밋·이슈·PR·스크린샷에 올리지 않습니다.
- `.env`와 실제 데이터 파일은 `.gitignore`로 제외합니다.
- 동행자 속마음(`PREFERENCE`) 데이터는 테스트에서도 가짜 데이터만 사용합니다.
