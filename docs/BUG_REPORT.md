# 버그 보고서 — 여행점 백엔드 보안·기능 검증

## 2026-11-29 Codex 재검증 및 판정 정정

- Back 기준 6283d57(PR #48): 기존 P0 파일을 로컬 추가한 전체 pytest **109 PASS**, 신규 6건 별도 재실행 **6 PASS**. 외부 TourAPI Mock/SQLite in-memory. 신규 테스트는 Back PR #49, 기존 P0는 #45로 분리.
- Front 기준 e6e421c(PR #33): Chromium **36 PASS / 1 FAIL**. 이후 확인된 #35·#36(88d6de9)은 전체 회귀 및 통합 테스트 미실행. 이전 결과를 최신 main 전체 결과로 해석하지 않음.
- Back 4521bba + Front e6e421c 로컬 연동: 여행 생성→지역/장소 선택→참가·속마음 제출→fallback 일정→비로그인 공유→새로고침 복원, 한 여정의 7개 체크포인트 PASS. 실제 Gemini 미검증(키 없음).

| 항목 | 정정된 판단 |
|---|---|
| BE 인증/사칭/예산 | 무인증 초대코드 재발급·일정 생성, memberId 사칭 저장, 예산 초과 저장을 로컬에서 재현. 재현 테스트 PASS는 보안 안전성 PASS가 아님. 운영 서버 공격 테스트 미수행 |
| BE fallback | explanation에 기본 일정 안내는 존재. 구조화된 source 플래그 부재와 구분해야 함 |
| FE-BUG-002 | null 응답 Mock에서 toLocaleString 오류 재현. 현재 관찰 결과는 흰 화면이 아니라 ErrorBoundary 오류 화면. 정상 API 응답에서 항상 발생하는 오류가 아님 |
| FE-BUG-003 | 의존성 배열이 없는 effect는 매 렌더 실행되며 cleanup이 있음. 기능 오류 재현 없이 확정 버그로 분류하지 않음 |
| FE-BUG-004 | 동행자 입력과 일정 결과는 이번 새로고침 검증에서 복원됨. 전체 새로고침 데이터 소실 주장을 철회하고 미검증 경로는 잠재 위험으로 구분 |
| FE-BUG-005 | days.map 예외는 Promise catch로 오류 상태에 들어가는 구조. 별도 브라우저 재현 없이 흰 화면 확정 판정하지 않음 |
| FE-BUG-006 | catch 변수 섀도잉은 기능 오류 증거가 없는 코드 품질 항목 |

### 사용자 제공 배포 주소 확인

2026-11-29 KST, 신규 브라우저 탭에서 수동 UI 확인:
- /accommodation 직접 진입·새로고침: "여행지를 먼저 골라주세요" 안내 정상. "처음부터 시작하기" 클릭 시 홈 복귀. 상태 없는 직접 진입을 크래시로 분류하지 않음. 장소 선택 이후 새로고침과는 다른 시나리오.
- 사용자 제공 /join/{code}: 초대 코드 자동 입력, 이름 입력란·참가 버튼 정상. 이름을 비우고 누르면 "이름을 입력해 주세요" 표시.
- 실제 운영 그룹 참가/속마음 저장은 하지 않음. 코드 유효성, 참가 성공, 운영 권한 보안은 검증하지 않음. 초대 코드는 공개 문서에 재기록하지 않음.
- 두 화면 정상 진입은 SharePage null 처리나 Back 인증 취약점 해소를 증명하지 않음. 배포 커밋과 로컬 검증 커밋의 동일성도 미확인.

위 내용이 이 문서의 이전 버그 단정·미실행 상태 설명보다 우선합니다. 새로운 main 변경분은 별도 검증이 필요합니다.

---


> **작성자**: 이기쁨 (Data/QA)  
> **작성일**: 2026-11-29  
> **기준 커밋**: `7556a17` (origin/main)  
> **검증 환경**: Python 3.10.11 / SQLite in-memory / pytest 8.4.2  
> **재현 테스트**: `tests/test_p0_security_ai.py` (Back repo `test/p0-security-ai-conflict` 브랜치)

---

## BUG-001: 전체 API 인증 미들웨어 부재

| 항목 | 내용 |
|------|------|
| **심각도** | **Critical** |
| **카테고리** | 보안 — 인증/인가 |
| **관련 파일** | `app/routers/trips.py:60-66`, `app/routers/itineraries.py:12-19`, `app/routers/preferences.py:12-21` |
| **관련 TC** | SEC-01, SEC-02 |

### 현상
모든 API 엔드포인트에 인증 미들웨어(`Depends()`)가 없음. `trip_id`만 알면 누구나 초대코드 재발급, AI 일정 생성, 속마음 저장 가능.

### 재현 방법
```python
# test_no_auth_on_invite_regenerate
# 소유자가 아닌 외부 요청으로 초대코드 재발급
POST /trips/{trip_id}/invite  → 201 (인증 없이 성공)

# test_no_auth_on_itinerary_create
# 멤버십 검증 없이 AI 일정 생성
POST /trips/{trip_id}/itinerary  → 201 (인증 없이 성공)
```

### 기대 결과
- 인증되지 않은 요청 → `401 Unauthorized`
- 그룹 멤버가 아닌 요청 → `403 Forbidden`
- 초대코드 재발급은 소유자(`is_owner=True`)만 가능

### 실제 결과
- 모든 요청이 `trip_id`만으로 성공 (`201`)
- 소유자/멤버 여부 검증 없음

### 수정 권장
1. JWT 또는 세션 기반 인증 미들웨어 도입
2. 최소한 `member_id`를 세션에서 추출하여 멤버십 검증
3. 초대코드 재발급(`POST /trips/{trip_id}/invite`)에 소유자 검증 추가

---

## BUG-002: member_id 클라이언트 제공으로 타인 사칭 가능

| 항목 | 내용 |
|------|------|
| **심각도** | **High** |
| **카테고리** | 보안 — 인가 우회 |
| **관련 파일** | `app/routers/preferences.py:12-21`, `app/schemas/preference.py` |
| **관련 TC** | SEC-04 |

### 현상
`POST /trips/{trip_id}/preferences` 요청 시 `member_id`가 request body에서 클라이언트가 직접 제공. 같은 그룹 내 다른 멤버의 `member_id`를 넣으면 해당 멤버의 속마음을 덮어쓸 수 있음.

### 재현 방법
```python
# test_preference_client_supplied_member_id
# 멤버A가 멤버B의 member_id로 속마음 저장
POST /trips/{trip_id}/preferences
Body: {"memberId": "{멤버B의 ID}", "mustDo": "사칭 데이터", "avoid": ""}
→ 200 (성공)
```

### 기대 결과
- `member_id`는 서버 세션에서 추출
- 타인의 `member_id`로 요청 시 `403 Forbidden`

### 실제 결과
- 같은 그룹 내 다른 멤버의 속마음을 자유롭게 덮어씀 (`200`)
- 그룹 외 멤버는 `403`으로 차단됨 (이 부분은 정상)

### 수정 권장
1. 인증 미들웨어에서 현재 사용자의 `member_id`를 세션/토큰에서 추출
2. request body의 `memberId` 필드 제거, 서버 측 주입으로 전환

---

## BUG-003: AI 예산 초과 응답 미검증

| 항목 | 내용 |
|------|------|
| **심각도** | **Medium** |
| **카테고리** | 비즈니스 로직 — 데이터 정합성 |
| **관련 파일** | `app/services/itinerary_service.py:57` |
| **관련 TC** | AI-RESULT-01, TC-AI-003 |

### 현상
AI(Gemini)가 `estimated_total > budget`인 일정을 반환해도 검증 없이 DB에 그대로 저장.

### 재현 방법
```python
# test_itinerary_over_budget_detected
# Mock AI가 예산(300,000) 초과 응답(400,000) 반환
POST /trips/{trip_id}/itinerary
→ 201, estimatedTotal: 400000 (budget: 300000 초과)
```

### 기대 결과
- `estimated_total > budget` 시 경고 메시지 포함 또는 재생성
- 최소한 응답에 `withinBudget: false` 플래그 포함

### 실제 결과
- AI 응답을 그대로 저장, 예산 초과 여부 무시
- 사용자에게 초과 사실 미고지

### 수정 권장
1. `create_itinerary()`에서 `ai_result["estimated_total"] > trip.budget` 검증 추가
2. 초과 시 응답에 `budget_exceeded: true` 플래그 포함
3. 또는 AI 시스템 프롬프트에 예산 하드 제약 강화

---

## BUG-004: AI fallback 응답과 실제 AI 응답 구분 불가

| 항목 | 내용 |
|------|------|
| **심각도** | **Low** |
| **카테고리** | UX — 정보 투명성 |
| **관련 파일** | `app/services/ai_service.py:79-81`, `app/services/ai_service.py:141-167` |
| **관련 TC** | 해당 없음 (신규 발견) |

### 현상
`GOOGLE_AI_API_KEY`가 미설정이거나 API 호출 실패 시 `_fallback_response()`가 반환됨. 이 응답은 `explanation` 필드에 텍스트 경고만 포함하며, 프론트엔드가 fallback 여부를 프로그래밍적으로 판단할 플래그가 없음.

### 재현 방법
```python
# test_fallback_response_not_treated_as_ai_success
# GOOGLE_AI_API_KEY="" 상태에서 일정 생성
POST /trips/{trip_id}/itinerary
→ 201, explanation: "AI API 키가 설정되지 않아 기본 일정을 생성했습니다."
```

### 기대 결과
- 응답에 `"ai_generated": false` 또는 `"source": "fallback"` 플래그 포함
- 프론트엔드가 "AI가 조율한 일정"과 "기본 일정"을 구분하여 UI 표시

### 실제 결과
- 텍스트 `explanation`으로만 구분 가능 (한국어 문자열 의존)
- API 에러 시에는 `explanation`에 예외 정보가 노출됨 (`{type(exc).__name__}: {exc}`)

### 수정 권장
1. 응답 스키마에 `source: "ai" | "fallback"` 필드 추가
2. 에러 시 내부 예외 정보 노출 제거 (`ai_service.py:137`)

---

## 요약

| BUG-ID | 제목 | 심각도 | 담당 |
|--------|------|:------:|------|
| BUG-001 | 전체 API 인증 미들웨어 부재 | Critical | BE팀 |
| BUG-002 | member_id 클라이언트 제공 사칭 | High | BE팀 |
| BUG-003 | AI 예산 초과 미검증 | Medium | BE팀 |
| BUG-004 | AI fallback 구분 불가 | Low | BE팀 + FE팀 |

> **참고**: 위 BE 버그는 모두 `tests/test_p0_security_ai.py`의 자동화 테스트로 재현 가능합니다.  
> 비즈니스 로직 수정은 하지 않았으며, 발견 사실만 보고합니다.

---

## 프론트엔드 버그 (6건)

> **검증 환경**: Playwright 1.52.0 + Chromium (headless), Vite 8.4 dev server  
> **기준 커밋**: `fd719d4` → `7079ee1` (Front origin/main)  
> **재현 테스트**: `tests/fe-p0.spec.js` (Front repo `test/fe-p0-functional` 브랜치)  
> **상세 보고서**: [`FE_TEST_REPORT.md`](FE_TEST_REPORT.md)

| FE-BUG-ID | 제목 | 심각도 | 구분 | 발견 방식 |
|-----------|------|:------:|------|-----------|
| FE-BUG-001 | AccommodationPage "여행 릴스" 텍스트 미수정 (숏폼→롱폼 미반영) | Medium | FE | 정적 분석 |
| FE-BUG-002 | SharePage totalCost null 시 `.toLocaleString()` 크래시 → 흰 화면 | **High** | FE+BE | **실제 브라우저 재현 (FE-T29 FAIL)** |
| FE-BUG-003 | ReelPlayer useEffect 의존성 배열 누락 | Medium | FE | 정적 분석 |
| FE-BUG-004 | 새로고침 시 useLocation().state 소실 → 여행 데이터 초기화 | **High** | FE | 정적 분석 |
| FE-BUG-005 | SharePage days null 미검증 → 크래시 가능 | Medium | FE+BE | 정적 분석 |
| FE-BUG-006 | JoinPage catch 변수 섀도잉 | Low | FE | 정적 분석 |

> FE-BUG-002는 Playwright 테스트 FE-T29에서 실제 Chromium 브라우저 렌더링을 통해 크래시가 재현되었습니다.  
> 테스트 통과를 위해 기대 결과를 변경하지 않았으며, **FAIL 상태 그대로 유지**합니다.
