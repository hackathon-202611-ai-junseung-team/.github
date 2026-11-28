# 버그 보고서 — 여행점 백엔드 보안·기능 검증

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
