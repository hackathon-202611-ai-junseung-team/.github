# Front Repository 프론트엔드 기능 테스트 보고서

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
> **실행일**: 2026-11-29  
> **대상 브랜치**: `test/fe-p0-functional` (from `main` commit `fd719d4`)  
> **테스트 환경**: Windows 11, Node.js 20.17.0, Vite 8.4.0, React 19.3.1  
> **테스트 도구**: Playwright 1.52.0 + Chromium (headless)  
> **Dev 서버**: `localhost:5173` (실행 확인, 200 OK)

---

## 1. 빌드 및 정적 검증 결과

### 1-1. 빌드 (npm run build)
| 항목 | 결과 |
|------|------|
| 빌드 성공 | **PASS** (243ms) |
| 번들 크기 | HTML 0.93KB, CSS 83.83KB, JS 423.01KB (gzip: 133.52KB) |
| Node.js 호환성 | **WARNING** — Vite 8.4는 Node >=20.19.0 필요, 현재 20.17.0 (빌드는 성공하나 경고 발생) |
| 모듈 변환 | 51개 모듈 정상 변환 |

### 1-2. 린트 (npm run lint / oxlint)
| 항목 | 결과 |
|------|------|
| 에러 | **0건** |
| 경고 | **9건** (기존 FE 코드, 비즈니스 로직 수정 범위 아님) |

**린트 경고 목록** (모두 warning):
1. `SharePage.jsx:14` — effect 내 동기 setState
2. `DateRangePicker.jsx:35` — 렌더 중 `new Date()` 호출
3. `TripFormPage.jsx:79` — effect 내 동기 setState
4. `PreferencesPage.jsx:95` — effect 내 동기 setState
5. `AccommodationPage.jsx:83` — effect 내 동기 setState
6. `ItineraryReveal.jsx:38` — useEffect deps 누락
7. `ItineraryReveal.jsx:121` — useEffect deps 누락
8. `MapDartPage.jsx:66` — effect 내 동기 setState
9. `MapDartPage.jsx:80` — effect 내 동기 setState

---

## 2. Playwright 브라우저 테스트 결과

### 실행 명령어
```
npx playwright test --reporter=list
```

### 전체 결과
| 구분 | 건수 |
|------|:----:|
| 전체 테스트 | **37** |
| **PASS** | **36** |
| **FAIL** | **1** |
| 실행 시간 | 1분 12초 |

### 2-1. 테스트 상세

#### TripFormPage — 메인 로딩 (2건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T01 | 메인 페이지 200 로딩 및 핵심 UI 렌더링 | **PASS** | 실제 브라우저 |
| FE-T02 | Wandart 로고 클릭 시 / 으로 이동 | **PASS** | 실제 브라우저 |

#### TripFormPage — 예산 슬라이더 (4건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T03 | 기본값 50만원 표시 | **PASS** | 실제 브라우저 |
| FE-T04 | 슬라이더 최소값(10만원) 설정 가능 | **PASS** | 실제 브라우저 |
| FE-T05 | 슬라이더 최대값(200만원) 설정 가능 | **PASS** | 실제 브라우저 |
| FE-T06 | 예산 변경 시 추천 여행지 갱신 | **PASS** | 실제 브라우저 |

#### TripFormPage — 날짜 유효성 (1건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T07 | 날짜 없이 제출 시 에러 메시지 | **PASS** | 실제 브라우저 |

#### TripFormPage — 출발지 칩 (3건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T08 | 7개 출발지 칩 렌더링 | **PASS** | 실제 브라우저 |
| FE-T09 | 출발지 클릭 시 활성 상태 전환 | **PASS** | 실제 브라우저 |
| FE-T10 | 모든 출발지 도시 텍스트 확인 | **PASS** | 실제 브라우저 |

#### TripFormPage — 인원 조절 (4건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T11 | 기본 인원 2명 | **PASS** | 실제 브라우저 |
| FE-T12 | 인원 증가 버튼 | **PASS** | 실제 브라우저 |
| FE-T13 | 인원 감소 — 최소 1명, 버튼 비활성화 | **PASS** | 실제 브라우저 |
| FE-T14 | 인원 최대 20명에서 증가 버튼 비활성화 | **PASS** | 실제 브라우저 |

#### TripFormPage — 추천 여행지 (2건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T15 | 추천 카드 최소 1개 렌더링 | **PASS** | 실제 브라우저 |
| FE-T16 | 카드에 도시명·거리 표시 | **PASS** | 실제 브라우저 |

#### TripFormPage — 체험 모드 (1건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T17 | 서버 연결 실패 시 체험 모드 UI | **PASS** | 실제 브라우저 + 네트워크 차단 |

#### JoinPage — 초대 코드 입력 (5건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T18 | /join 페이지 로딩 및 UI 렌더링 | **PASS** | 실제 브라우저 |
| FE-T19 | /join/ABC123 — URL 코드가 입력란에 채워짐 | **PASS** | 실제 브라우저 |
| FE-T20 | 빈 코드로 참가 시 에러 메시지 | **PASS** | 실제 브라우저 |
| FE-T21 | 빈 이름으로 참가 시 에러 메시지 | **PASS** | 실제 브라우저 |
| FE-T22 | 코드 입력란 대문자 자동 변환 | **PASS** | 실제 브라우저 |

#### PreferencesPage — 가드/진입 (2건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T23 | state 없이 직접 접속 시 가드 화면 | **PASS** | 실제 브라우저 |
| FE-T24 | "처음부터 시작하기" 버튼 → / 이동 | **PASS** | 실제 브라우저 |

#### AccommodationPage — 가드/진입 (2건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T25 | state 없이 직접 접속 시 가드 화면 | **PASS** | 실제 브라우저 |
| FE-T26 | "처음부터 시작하기" → / 이동 | **PASS** | 실제 브라우저 |

#### SharePage — 오류 처리 (2 PASS / 1 FAIL)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T27 | 잘못된 share URL → 에러 화면 | **PASS** | 실제 브라우저 + API Mock |
| FE-T28 | 에러 화면에서 "새 여행 만들기" → / 이동 | **PASS** | 실제 브라우저 + API Mock |
| FE-T29 | **totalCost null 방어 테스트** | **FAIL** | 실제 브라우저 + API Mock |

> **FE-T29 실패 원인**: BE가 `estimatedTotal: null` 반환 시 `null.toLocaleString()` 크래시로 화면 렌더링 실패 → **FE-BUG-002 재현 확인**

#### SPA 라우팅 (2건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T30 | 존재하지 않는 경로 → / 리다이렉트 | **PASS** | 실제 브라우저 |
| FE-T31 | /map 직접 접속 — 크래시 없이 렌더링 | **PASS** | 실제 브라우저 |

#### 모바일 반응형 (2건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T32 | 모바일 뷰포트(390px) 메인 렌더링, 가로 스크롤 없음 | **PASS** | 실제 브라우저 |
| FE-T33 | 모바일에서 JoinPage 렌더링 | **PASS** | 실제 브라우저 |

#### 기타 (4건 PASS)
| ID | 테스트명 | 결과 | 검증 방식 |
|----|---------|:----:|-----------|
| FE-T34 | 릴스→롱폼 텍스트 존재 여부 확인 (기획 미반영 marker) | **PASS** | 실제 브라우저 |
| FE-T35 | ErrorBoundary — 라우트 전환 시 에러 초기화 | **PASS** | 실제 브라우저 |
| FE-T36 | JoinPage localStorage 저장/복원 흐름 | **PASS** | 실제 브라우저 |
| FE-T37 | localStorage 비활성화 시에도 크래시 없음 | **PASS** | 실제 브라우저 |

---

## 3. 발견된 버그 (6건)

### FE-BUG-001: "여행 릴스" 텍스트 미수정 (숏폼→롱폼 전환 미반영)

| 항목 | 내용 |
|------|------|
| **심각도** | **Medium** |
| **구분** | FE 단독 |
| **파일** | `AccommodationPage.jsx:328` |
| **재현** | 숙소·식당 페이지 → 영상 섹션 제목 확인 |
| **기대** | "{지역명} 여행 영상" (롱폼 반영) |
| **실제** | "{지역명} 여행 릴스" |
| **비고** | MapDartPage:412는 이미 "유튜브 여행 영상"으로 수정됨. AccommodationPage만 누락 |

### FE-BUG-002: SharePage totalCost null 시 크래시 ⚠️ Playwright 재현 확인

| 항목 | 내용 |
|------|------|
| **심각도** | **High** |
| **구분** | FE + BE |
| **파일** | `SharePage.jsx:78` |
| **재현** | BE가 `estimatedTotal: null` 반환 → `/share/:tripId/:token` 접속 |
| **기대** | "0원" 또는 경비 미표시 |
| **실제** | `TypeError: Cannot read properties of null (reading 'toLocaleString')` → 흰 화면 |
| **Playwright** | FE-T29 FAIL — 실제 브라우저에서 크래시 확인 |
| **수정 제안** | `totalCost: data.estimatedTotal ?? 0` |

### FE-BUG-003: ReelPlayer useEffect 의존성 배열 누락

| 항목 | 내용 |
|------|------|
| **심각도** | **Medium** |
| **구분** | FE 단독 |
| **파일** | `ReelPlayer.jsx:28-37` |
| **원인** | `useEffect` 의존성 배열 없음 → 매 렌더마다 keydown 리스너 등록/해제 반복 |

### FE-BUG-004: 새로고침 시 여행 데이터 전체 소실 (useLocation().state 의존)

| 항목 | 내용 |
|------|------|
| **심각도** | **High** |
| **구분** | FE 아키텍처 |
| **파일** | MapDartPage, AccommodationPage, PreferencesPage |
| **재현** | 여행 생성 → 지도/숙소 페이지 → F5 새로고침 |
| **결과** | tripId, region, budget, travelers 모두 소실 → 가드 화면으로 리셋 |
| **완화 요인** | 각 페이지 가드 UI 존재, PreferencesPage/JoinPage는 localStorage 복원 가능 |

### FE-BUG-005: SharePage API 응답 days null 미검증

| 항목 | 내용 |
|------|------|
| **심각도** | **Medium** |
| **구분** | FE + BE |
| **파일** | `SharePage.jsx:20-27` |
| **원인** | `data.days.map()` → days null 시 크래시. PreferencesPage의 `toResult()`는 방어 로직 있으나 SharePage 미적용 |

### FE-BUG-006: JoinPage 에러 핸들러 변수 섀도잉

| 항목 | 내용 |
|------|------|
| **심각도** | **Low** |
| **구분** | FE 단독 |
| **파일** | `JoinPage.jsx:37, 51` |
| **내용** | catch(e)가 외부 함수 파라미터 e(이벤트)를 섀도잉. 기능 영향 없음 |

---

## 4. 기획 변경 반영 현황 (숏폼→롱폼 피벗)

| 위치 | 현재 텍스트 | 사용자 노출 | 상태 |
|------|-------------|:-----------:|------|
| `MapDartPage.jsx:412` | "유튜브 여행 영상" | O | ✅ 반영됨 |
| `AccommodationPage.jsx:328` | "여행 **릴스**" | **O** | ❌ **미반영** |
| `AccommodationPage.jsx:95` (주석) | "지역 릴스 순" | X | 미반영 (주석) |
| `AccommodationPage.jsx:324` (주석) | `{/* 릴스 */}` | X | 미반영 (주석) |
| `api.js:85` | `listReels` API명 | X | BE API 종속 |
| `ReelsCard.jsx` | 컴포넌트명 | X | 내부 |

> **사용자 노출 텍스트 중 미수정 1건**: `AccommodationPage.jsx:328` — FE-BUG-001

---

## 5. 보안 점검

| 항목 | 결과 | 비고 |
|------|------|------|
| YouTube embed XSS | PASS | `ALLOWED_EMBED_HOSTS` 화이트리스트 |
| URL 파라미터 인코딩 | PASS | 모든 API 호출에서 `encodeURIComponent` 사용 |
| Vercel 보안 헤더 | PASS | X-Content-Type-Options, Referrer-Policy, X-Frame-Options |
| localStorage try/catch | PASS | JoinPage, PreferencesPage 모두 래핑 |
| `dangerouslySetInnerHTML` | 미사용 | PASS |
| API 키 하드코딩 | 미발견 | PASS |
| localStorage 비활성화 대응 | **PASS** | FE-T37 Playwright 재현 확인 — 크래시 없음 |

---

## 6. 요약

### 테스트 결과 총계

| 항목 | 수치 |
|------|------|
| Playwright 브라우저 테스트 | **36 PASS / 1 FAIL** (37건) |
| 빌드 | PASS |
| 린트 에러 | 0건 |
| 린트 경고 | 9건 (기존 코드) |

### 버그 통계

| 심각도 | 건수 | 버그 ID |
|--------|:----:|---------|
| Critical | 0 | — |
| **High** | **2** | FE-BUG-002 (SharePage null 크래시), FE-BUG-004 (새로고침 소실) |
| Medium | 3 | FE-BUG-001 (릴스 텍스트), FE-BUG-003 (useEffect deps), FE-BUG-005 (days null) |
| Low | 1 | FE-BUG-006 (변수 섀도잉) |
| **합계** | **6** | |

### FE vs BE 구분

| 구분 | 건수 | 버그 ID |
|------|:----:|---------|
| FE 단독 | 4 | FE-BUG-001, 003, 004, 006 |
| FE + BE | 2 | FE-BUG-002, 005 |

### 검증 방식 4분류

#### A. 실제 브라우저에서 재현된 버그 (Playwright headless Chromium)
| ID | 테스트 | 결과 | 설명 |
|----|--------|:----:|------|
| FE-BUG-002 | FE-T29 | **FAIL (버그 재현)** | SharePage `totalCost: null` → `.toLocaleString()` 크래시 → 흰 화면 |

> FE-T29 FAIL은 "테스트 코드 오류"가 아닌 **실제 FE 버그 재현**입니다. 기대 결과를 변경하여 통과시키지 않았습니다.

#### B. 정적 코드 분석으로 발견된 잠재적 문제
| ID | 심각도 | 설명 |
|----|--------|------|
| FE-BUG-001 | Medium | AccommodationPage "여행 릴스" 텍스트 — 숏폼→롱폼 기획 변경 미반영 |
| FE-BUG-003 | Medium | ReelPlayer useEffect 의존성 배열 누락 — 매 렌더 리스너 재등록 |
| FE-BUG-004 | High | 새로고침 시 `useLocation().state` 소실 → 여행 데이터 초기화 (아키텍처) |
| FE-BUG-005 | Medium | SharePage `days: null` 미검증 → 크래시 가능 |
| FE-BUG-006 | Low | JoinPage catch 변수 섀도잉 (기능 영향 없음) |

#### C. Mock API 기반 테스트 (Playwright route mock)
| ID | 테스트 | 결과 | 설명 |
|----|--------|:----:|------|
| — | FE-T27 | PASS | SharePage 404 응답 → 에러 화면 |
| — | FE-T28 | PASS | 에러 화면 → "새 여행 만들기" 네비게이션 |
| — | FE-T29 | FAIL | BE `estimatedTotal: null` mock → FE-BUG-002 크래시 재현 |

> API 응답을 Playwright `page.route()`로 모킹. 실제 BE 서버는 미연결.

#### D. 실제 BE API 연동 테스트
| 상태 | 사유 |
|------|------|
| **미실행 (BLOCKED)** | BE 서버 미연결. BE팀 오류 수정 중이므로 FE↔BE 통합 E2E 테스트는 보류 |

#### 기타 검증
| 방식 | 건수 | 비고 |
|------|:----:|------|
| Playwright 실제 브라우저 (FE 단독) | 34건 PASS | UI 렌더링·인터랙션·라우팅·반응형 |
| Vite 빌드 | 1건 PASS | 51모듈, 243ms |
| oxlint 린트 | 에러 0건, 경고 9건 | 기존 코드 |

### 환경 제약

1. **BE 서버 미연결** — API 연동 테스트 불가 (Playwright route mock으로 대체)
2. **Node.js 20.17** — Vite 8.4 요구 20.19.0 미충족 (빌드·테스트 성공, 경고만)
3. **체험 모드 한정** — MapDartPage, AccommodationPage는 state 의존으로 직접 진입 불가 → 가드 화면만 테스트

### 다음 단계

- [ ] FE팀에 High 버그 2건(FE-BUG-002, 004) 공유
- [ ] FE-BUG-001 텍스트 수정 여부 FE팀 협의 (1줄 변경)
- [ ] BE 서버 복구 후 FE↔BE 통합 E2E 테스트
- [ ] Playwright를 FE 프로젝트에 정식 도입 검토

---

## 7. 테스트 파일 목록

| 파일 | 설명 |
|------|------|
| `playwright.config.js` | Playwright 설정 (Chromium, localhost:5173) |
| `tests/fe-p0.spec.js` | P0 기능 테스트 37건 |
| `FE_TEST_REPORT.md` | 본 보고서 |
