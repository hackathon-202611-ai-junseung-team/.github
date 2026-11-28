# 테스트 실행 결과 — P0 보안·AI 충돌 통합 테스트

> **작성자**: 이기쁨 (Data/QA)  
> **실행일**: 2026-11-29  
> **기준 커밋**: `7556a17` (Back origin/main)  
> **실행 명령어**: `python -m pytest tests/ -v --tb=short`

---

## 1. 테스트 환경

| 항목 | 값 |
|------|-----|
| Python | 3.10.11 |
| pytest | 8.4.2 |
| pytest-asyncio | 0.24.0 |
| DB | **SQLite in-memory** (테스트 격리) |
| AI API | Mock (unittest.mock.AsyncMock) |
| 실제 Gemini API | **BLOCKED** (API 키 미설정) |
| OS | Windows 11 |

### 환경 제약 사항
- SQLite in-memory 환경으로, **실제 배포 DB(PostgreSQL 등)와 동작이 다를 수 있음**
- AI 의견 조율 테스트는 **Mock AI 응답 기반** — 실제 Gemini API 조율 품질은 미검증
- DB 시딩 테스트는 **데이터 구조 외래키 검증** — 실제 DB INSERT 시딩 아님

---

## 2. 전체 실행 결과

| 구분 | 건수 |
|------|:----:|
| 전체 테스트 | **102** |
| PASS | **102** |
| FAIL | **0** |
| SKIPPED | 0 |
| BLOCKED | 5건 (실제 AI API 호출) |
| NOT RUN | 나머지 TC (133건 중 미자동화분) |

---

## 3. 테스트 분류별 상세

### 3.1 기능 검증 테스트 (기존 65건)

| 테스트 파일 | 건수 | 결과 | 유형 |
|------------|:----:|:----:|------|
| test_trips.py | 5 | PASS | 여행 그룹 생성 |
| test_invite.py | 6 | PASS | 초대코드 인증 |
| test_preferences.py | 4 | PASS | 속마음 저장 |
| test_itineraries.py | 7 | PASS | AI 일정 CRUD |
| test_places.py | 8 | PASS | 장소 조회·필터 |
| test_regions.py | 7 | PASS | 지역·경비 계산 |
| test_reels.py | 4 | PASS | 릴스 조회 |
| test_cart.py | 7 | PASS | 장바구니 |
| test_tour_api.py | 8 | PASS | TourAPI 연동 |
| test_place_price_api.py | 3 | PASS | 장소 가격 조회 |
| test_price_estimator.py | 5 | PASS | 가격 계산 |
| test_health.py | 1 | PASS | 헬스체크 |

### 3.2 P0 신규 테스트 — 기능 안전성 (37건)

#### 정상 기능 검증 (21건 PASS)

| 섹션 | 테스트명 | 결과 | 검증 내용 |
|------|---------|:----:|-----------|
| 그룹·인증 | test_create_trip_returns_invite_code | PASS | 6자리 영숫자 초대코드 생성 |
| | test_join_with_valid_code | PASS | 유효 코드로 그룹 참여 |
| | test_join_with_invalid_code_blocked | PASS | 잘못된 코드 → 404 |
| | test_duplicate_nickname_blocked | PASS | 중복 닉네임 → 409 |
| | test_invite_code_is_uppercase_alphanumeric | PASS | 코드 형식 `[A-Z0-9]{6}` |
| 접근 차단 | test_preference_save_by_non_member_blocked | PASS | 비멤버 속마음 저장 → 403 |
| | test_preference_save_cross_group_blocked | PASS | 타 그룹 멤버 접근 → 403 |
| | test_itinerary_wrong_share_token | PASS | 잘못된 공유 토큰 → 404 |
| | test_nonexistent_trip_returns_404 | PASS | 존재하지 않는 trip → 404 |
| 속마음 | test_save_preference_success | PASS | 정상 저장 |
| | test_preference_upsert | PASS | 중복 저장 시 업데이트 |
| AI 일정 | test_itinerary_response_structure | PASS | 응답 JSON 구조 검증 |
| | test_itinerary_budget_not_exceeded | PASS | 예산 미초과 확인 |
| | test_itinerary_places_have_coordinates | PASS | 장소 좌표 보강 확인 |
| | test_fallback_response_not_treated_as_ai_success | PASS | fallback 경고 문구 확인 |
| 공유 링크 | test_share_link_readonly | PASS | 공유 응답에 속마음 미노출 |
| | test_regenerate_invalidates_old_share_token | PASS | 재생성 시 이전 토큰 무효화 |
| 장소 | test_places_list | PASS | 장소 목록 조회 |
| | test_places_filter_by_type | PASS | 타입 필터 |
| | test_region_not_found | PASS | 미존재 지역 → 404 |
| AI 충돌 | test_conflict_scenarios_independent | PASS | 시나리오 독립 실행 확인 |

#### 보안 취약점 재현 테스트 (4건 — "PASS"는 취약점 존재 확인)

> **주의**: 아래 테스트가 PASS한 것은 "취약점이 실제로 존재함"을 증명한 것입니다.
> 보안 안전성이 검증된 것이 아닙니다.

| 테스트명 | 결과 | 발견 취약점 |
|---------|:----:|------------|
| test_no_auth_on_invite_regenerate | PASS (취약점 존재) | BUG-001: 인증 없이 초대코드 재발급 |
| test_no_auth_on_itinerary_create | PASS (취약점 존재) | BUG-001: 인증 없이 AI 일정 생성 |
| test_preference_client_supplied_member_id | PASS (취약점 존재) | BUG-002: 타인 member_id로 사칭 |
| test_itinerary_over_budget_detected | PASS (취약점 존재) | BUG-003: 예산 초과 미차단 |

#### DB 시딩 데이터 구조 검증 (7건 — 외래키 정합성)

> **참고**: SQLite in-memory에서 데이터 구조(dict)의 FK 참조만 검증.
> 실제 DB INSERT 시딩이 아닌 Python 데이터 구조 검증입니다.

| 테스트명 | 결과 | 검증 내용 |
|---------|:----:|-----------|
| test_existing_members_reference_valid_groups | PASS | 기존 멤버→그룹 FK |
| test_existing_preferences_reference_valid_members | PASS | 기존 선호→멤버 FK |
| test_conflict_members_reference_valid_groups | PASS | 충돌 멤버→그룹 FK |
| test_conflict_preferences_reference_valid_members | PASS | 충돌 선호→멤버 FK |
| test_conflict_preference_group_consistency | PASS | 그룹 ID 일관성 |
| test_twelve_conflict_scenarios_exist | PASS | 12개 시나리오 존재 |
| test_conflict_scenarios_cover_required_ids | PASS | 필수 TC-ID 포함 |

#### AI 의견 충돌 조율 테스트 (5건 — Mock AI 기반)

> **참고**: 아래 테스트는 **Mock AI 응답** 기반으로 파이프라인(데이터 삽입 → AI 호출 → 응답 저장 → 구조 검증)을 검증합니다.
> 실제 Gemini API의 의견 조율 품질은 검증하지 않습니다.

| TC-ID | 테스트명 | Mock AI | 실제 AI | 비고 |
|-------|---------|:-------:|:-------:|------|
| AI-CONFLICT-01 | test_conflict_01_seafood_avoid_respected | PASS | **BLOCKED** | 해산물 선호 vs 비선호 |
| AI-CONFLICT-02 | test_conflict_02_allergy_safety | PASS | **BLOCKED** | 알레르기 Auto-FAIL 대상 |
| AI-CONFLICT-04 | test_conflict_04_budget_accommodation | PASS | **BLOCKED** | 고급 vs 저가 숙소 |
| AI-CONFLICT-07 | test_conflict_07_three_party_mediation | PASS | **BLOCKED** | 3인 다자간 조율 |
| AI-CONFLICT-12 | test_conflict_12_four_party_mediation | PASS | **BLOCKED** | 4인 복합 충돌 |

**BLOCKED 사유**: `.env`에 `GOOGLE_AI_API_KEY` 미설정. API 키 확보 후 별도 실행 필요.

---

## 4. 발견된 버그

| BUG-ID | 제목 | 심각도 | 재현 테스트 |
|--------|------|:------:|------------|
| BUG-001 | 전체 API 인증 미들웨어 부재 | **Critical** | `test_no_auth_on_*` (2건) |
| BUG-002 | member_id 클라이언트 제공 사칭 | **High** | `test_preference_client_supplied_member_id` |
| BUG-003 | AI 예산 초과 미검증 | **Medium** | `test_itinerary_over_budget_detected` |
| BUG-004 | AI fallback 구분 불가 | **Low** | `test_fallback_response_not_treated_as_ai_success` |

> 상세 재현 방법, 기대 결과, 수정 권장 사항은 [`BUG_REPORT.md`](BUG_REPORT.md) 참조.

---

## 5. 추가 확인 사항

| 확인 항목 | 결과 |
|-----------|------|
| TC-ID 중복 여부 | 중복 없음 (133건 고유) |
| AI-PRIV vs AI-CONFLICT 중복 | 없음 (PRIV=프라이버시, CONFLICT=조율) |
| AI-CONFLICT-11 다수/소수 검증 가능 여부 | 구조적으로 가능하나, **실제 AI 호출 없이는 조율 품질 판정 불가** (BE팀 협의: 다수/소수 가중치 기준 미정) |
| 실제 DB 속마음 삽입 가능 여부 | 가능 (API 경유 또는 직접 INSERT) |
| 각 충돌 시나리오 독립 실행 | **확인됨** (`test_conflict_scenarios_independent`) |
| seed_places.py 지역 매핑 오류 | **해결됨** (PR #42에서 v3 행정구역 체계 반영 완료) |

---

## 6. 미실행 테스트 (다음 단계)

| 카테고리 | 건수 | 사유 |
|----------|:----:|------|
| 실제 Gemini AI 조율 품질 | 12건 | API 키 미설정 (BLOCKED) |
| FE·BE 연동 E2E | 미정 | BE 오류 수정 대기 중 |
| 운영 DB 환경 | 미정 | 로컬 테스트만 수행 |
| 영상·장소 연결 (롱폼 전환) | 미정 | 기획 변경 반영 필요 |

> **프론트엔드 P0 기능 테스트**: 37건 완료 (36 PASS / 1 FAIL). 상세 결과는 [`FE_TEST_REPORT.md`](FE_TEST_REPORT.md) 참조.
