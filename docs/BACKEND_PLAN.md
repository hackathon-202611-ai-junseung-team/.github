# 백엔드 API 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 여행 그룹 생성부터 AI 일정 생성·공유 링크까지, 6개 백엔드 이슈(#1~#6)를 FastAPI + SQLite로 구현한다.

**Architecture:** FastAPI 앱에 SQLAlchemy ORM + SQLite를 사용한다. 도메인별로 router를 나누고, 비즈니스 로직은 service 모듈에, DB 모델은 models에 분리한다. AI API 호출부는 인터페이스만 잡아두고 구체적 provider는 나중에 결정한다.

**Tech Stack:** Python 3.11+, FastAPI, SQLAlchemy (async), SQLite (aiosqlite), Pydantic v2, uvicorn, pytest + httpx (테스트)

## Global Constraints

- Python 3.11 이상
- 의존성: `fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]`, `aiosqlite`, `pydantic>=2.0`, `httpx` (테스트), `pytest`, `pytest-asyncio`
- 모든 ID는 UUID v4
- 한국어 커밋 메시지, Conventional Commits (`feat:`, `fix:`, `test:` 등)
- API 응답은 camelCase JSON (Pydantic alias)
- 환경변수: `DATABASE_URL`, `AI_API_KEY` (나중에)
- 테스트는 SQLite in-memory DB 사용

## 2인 역할 분담

| 담당자 | 태스크 | 이슈 | 핵심 도메인 |
|--------|--------|------|------------|
| **개발자 A** | Task 1, 2, 3 | #1 여행 그룹 생성, #2 여행지 추천, #3 릴스 조회 | 여행 그룹 + 여행지 추천 + 릴스 |
| **개발자 B** | Task 4, 5, 6 | #4 숙소·식당, #5 속마음, #6 AI 일정 | 숙소·식당 + 속마음 + AI 일정 |

> **Phase 0 (공통, 함께 작업):** Task 0은 프로젝트 초기 설정으로 둘 중 한 명이 먼저 하고 push하면 나머지가 pull 받아서 시작한다.

---

## File Structure

```
Back/
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI 앱 생성, 라우터 등록
│   ├── database.py              # SQLAlchemy 엔진, 세션 팩토리
│   ├── models/
│   │   ├── __init__.py
│   │   ├── trip_group.py        # TripGroup, Member 모델
│   │   ├── region.py            # Region, RegionDistance 모델
│   │   ├── reel.py              # Reel 모델
│   │   ├── place.py             # Place (숙소·식당) 모델
│   │   ├── preference.py        # Preference (속마음) 모델
│   │   └── itinerary.py         # Itinerary 모델
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── trip.py              # 요청/응답 Pydantic 스키마
│   │   ├── region.py
│   │   ├── reel.py
│   │   ├── place.py
│   │   ├── preference.py
│   │   └── itinerary.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── trips.py             # POST /trips, GET /trips/{tripId}/regions
│   │   ├── reels.py             # GET .../reels
│   │   ├── places.py            # GET .../places
│   │   ├── preferences.py       # POST .../preferences
│   │   └── itineraries.py       # POST/GET .../itinerary
│   ├── services/
│   │   ├── __init__.py
│   │   ├── trip_service.py      # 여행 그룹 생성 로직
│   │   ├── region_service.py    # 여행지 필터링 + 경비 계산
│   │   ├── reel_service.py      # 릴스 조회
│   │   ├── place_service.py     # 숙소·식당 조회
│   │   ├── preference_service.py # 속마음 저장/조회
│   │   └── itinerary_service.py # AI 일정 생성 + 공유
│   └── seed/
│       ├── __init__.py
│       └── seed_data.py         # 초기 데이터 시딩 스크립트
├── tests/
│   ├── __init__.py
│   ├── conftest.py              # 테스트 DB 세션, 테스트 클라이언트 fixture
│   ├── test_trips.py
│   ├── test_regions.py
│   ├── test_reels.py
│   ├── test_places.py
│   ├── test_preferences.py
│   └── test_itineraries.py
├── requirements.txt
└── .env.example
```

---

## Task 0: 프로젝트 초기 설정 (공통 — 한 명이 작업 후 push)

**Files:**
- Create: `Back/requirements.txt`
- Create: `Back/.env.example`
- Create: `Back/app/__init__.py`
- Create: `Back/app/main.py`
- Create: `Back/app/database.py`
- Create: `Back/app/models/__init__.py`
- Create: `Back/app/schemas/__init__.py`
- Create: `Back/app/routers/__init__.py`
- Create: `Back/app/services/__init__.py`
- Create: `Back/tests/__init__.py`
- Create: `Back/tests/conftest.py`

**Interfaces:**
- Produces: `get_db()` async generator (세션 의존성), `Base` (SQLAlchemy declarative base), `AsyncTestClient` fixture

- [ ] **Step 1: requirements.txt 생성**

```
fastapi==0.115.6
uvicorn[standard]==0.34.0
sqlalchemy[asyncio]==2.0.36
aiosqlite==0.20.0
pydantic==2.10.3
httpx==0.28.1
pytest==8.3.4
pytest-asyncio==0.24.0
```

- [ ] **Step 2: .env.example 생성**

```
DATABASE_URL=sqlite+aiosqlite:///./travel.db
AI_API_KEY=your-api-key-here
```

- [ ] **Step 3: database.py — 엔진 + 세션 팩토리**

```python
# app/database.py
import os
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession
from sqlalchemy.orm import DeclarativeBase

DATABASE_URL = os.getenv("DATABASE_URL", "sqlite+aiosqlite:///./travel.db")

engine = create_async_engine(DATABASE_URL, echo=False)
async_session = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)


class Base(DeclarativeBase):
    pass


async def get_db():
    async with async_session() as session:
        yield session
```

- [ ] **Step 4: main.py — FastAPI 앱 + 라이프사이클**

```python
# app/main.py
from contextlib import asynccontextmanager
from fastapi import FastAPI
from app.database import engine, Base


@asynccontextmanager
async def lifespan(app: FastAPI):
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield


app = FastAPI(title="여행 플래너 API", lifespan=lifespan)


@app.get("/health")
async def health():
    return {"status": "ok"}
```

- [ ] **Step 5: tests/conftest.py — 테스트 DB + 클라이언트 fixture**

```python
# tests/conftest.py
import pytest
import pytest_asyncio
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

from app.database import Base, get_db
from app.main import app

TEST_DATABASE_URL = "sqlite+aiosqlite://"  # in-memory

test_engine = create_async_engine(TEST_DATABASE_URL, echo=False)
TestSession = async_sessionmaker(test_engine, class_=AsyncSession, expire_on_commit=False)


@pytest_asyncio.fixture
async def db_session():
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    async with TestSession() as session:
        yield session
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)


@pytest_asyncio.fixture
async def client(db_session):
    async def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as c:
        yield c
    app.dependency_overrides.clear()
```

- [ ] **Step 6: 빈 __init__.py 파일들 생성**

`app/__init__.py`, `app/models/__init__.py`, `app/schemas/__init__.py`, `app/routers/__init__.py`, `app/services/__init__.py`, `tests/__init__.py` — 모두 빈 파일.

- [ ] **Step 7: 헬스체크 테스트 작성 + 실행**

```python
# tests/test_health.py
import pytest


@pytest.mark.asyncio
async def test_health(client):
    resp = await client.get("/health")
    assert resp.status_code == 200
    assert resp.json() == {"status": "ok"}
```

Run: `cd Back && pip install -r requirements.txt && pytest tests/test_health.py -v`
Expected: PASS

- [ ] **Step 8: 커밋**

```bash
git add .
git commit -m "feat: 프로젝트 초기 설정 — FastAPI + SQLAlchemy + 테스트 구조"
```

---

## Task 1: 여행 그룹 생성 API (개발자 A — 이슈 #1)

**Files:**
- Create: `app/models/trip_group.py`
- Create: `app/schemas/trip.py`
- Create: `app/services/trip_service.py`
- Create: `app/routers/trips.py`
- Modify: `app/main.py` (라우터 등록)
- Create: `tests/test_trips.py`

**Interfaces:**
- Consumes: `Base` (database.py), `get_db` (database.py)
- Produces: `TripGroup` 모델 (id: UUID, budget: int, origin: str, max_distance_km: int, depart_at: date, return_at: date, headcount: int, selected_region: str|None, created_at: datetime), `Member` 모델 (id: UUID, group_id: UUID, nickname: str, is_owner: bool)

- [ ] **Step 1: TripGroup, Member 모델 작성**

```python
# app/models/trip_group.py
import uuid
from datetime import date, datetime
from sqlalchemy import String, Integer, Date, DateTime, Boolean, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base


class TripGroup(Base):
    __tablename__ = "trip_groups"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    title: Mapped[str | None] = mapped_column(String(200), nullable=True)
    budget: Mapped[int] = mapped_column(Integer, nullable=False)
    origin: Mapped[str] = mapped_column(String(100), nullable=False)
    max_distance_km: Mapped[int] = mapped_column(Integer, nullable=False)
    depart_at: Mapped[date] = mapped_column(Date, nullable=False)
    return_at: Mapped[date] = mapped_column(Date, nullable=False)
    headcount: Mapped[int] = mapped_column(Integer, nullable=False)
    selected_region: Mapped[str | None] = mapped_column(String(100), nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    members: Mapped[list["Member"]] = relationship(back_populates="group", cascade="all, delete-orphan")


class Member(Base):
    __tablename__ = "members"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    group_id: Mapped[str] = mapped_column(String(36), ForeignKey("trip_groups.id"), nullable=False)
    nickname: Mapped[str] = mapped_column(String(100), nullable=False)
    is_owner: Mapped[bool] = mapped_column(Boolean, default=False)

    group: Mapped["TripGroup"] = relationship(back_populates="members")
```

- [ ] **Step 2: Pydantic 스키마 작성**

```python
# app/schemas/trip.py
from datetime import date, datetime
from pydantic import BaseModel, Field, field_validator


class TripCreateRequest(BaseModel):
    budget: int = Field(..., gt=0, description="총예산 (원)")
    depart_at: date = Field(..., alias="departAt")
    return_at: date = Field(..., alias="returnAt")
    origin: str = Field(..., min_length=1)
    max_distance_km: int = Field(..., gt=0, alias="maxDistanceKm")
    headcount: int = Field(..., gt=0)

    model_config = {"populate_by_name": True}

    @field_validator("return_at")
    @classmethod
    def return_after_depart(cls, v, info):
        if "depart_at" in info.data and v < info.data["depart_at"]:
            raise ValueError("returnAt must be >= departAt")
        return v


class TripCreateResponse(BaseModel):
    trip_id: str = Field(..., alias="tripId")
    created_at: datetime = Field(..., alias="createdAt")

    model_config = {"populate_by_name": True, "from_attributes": True}
```

- [ ] **Step 3: 서비스 로직 작성**

```python
# app/services/trip_service.py
from sqlalchemy.ext.asyncio import AsyncSession
from app.models.trip_group import TripGroup, Member


async def create_trip(db: AsyncSession, budget: int, origin: str, max_distance_km: int,
                      depart_at, return_at, headcount: int) -> TripGroup:
    group = TripGroup(
        budget=budget,
        origin=origin,
        max_distance_km=max_distance_km,
        depart_at=depart_at,
        return_at=return_at,
        headcount=headcount,
    )
    # 생성자를 첫 번째 멤버로 추가
    owner = Member(nickname="생성자", is_owner=True)
    group.members.append(owner)
    db.add(group)
    await db.commit()
    await db.refresh(group)
    return group
```

- [ ] **Step 4: 라우터 작성**

```python
# app/routers/trips.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.schemas.trip import TripCreateRequest, TripCreateResponse
from app.services.trip_service import create_trip

router = APIRouter(prefix="/trips", tags=["trips"])


@router.post("", status_code=201, response_model=TripCreateResponse)
async def create_trip_endpoint(req: TripCreateRequest, db: AsyncSession = Depends(get_db)):
    group = await create_trip(
        db=db,
        budget=req.budget,
        origin=req.origin,
        max_distance_km=req.max_distance_km,
        depart_at=req.depart_at,
        return_at=req.return_at,
        headcount=req.headcount,
    )
    return TripCreateResponse(trip_id=group.id, created_at=group.created_at)
```

- [ ] **Step 5: main.py에 라우터 등록**

`app/main.py`에 추가:
```python
from app.routers import trips
app.include_router(trips.router)
```

- [ ] **Step 6: 테스트 작성**

```python
# tests/test_trips.py
import pytest


@pytest.mark.asyncio
async def test_create_trip_success(client):
    resp = await client.post("/trips", json={
        "budget": 300000,
        "departAt": "2026-12-06",
        "returnAt": "2026-12-07",
        "origin": "진주",
        "maxDistanceKm": 150,
        "headcount": 2,
    })
    assert resp.status_code == 201
    data = resp.json()
    assert "tripId" in data
    assert "createdAt" in data


@pytest.mark.asyncio
async def test_create_trip_budget_zero(client):
    resp = await client.post("/trips", json={
        "budget": 0,
        "departAt": "2026-12-06",
        "returnAt": "2026-12-07",
        "origin": "진주",
        "maxDistanceKm": 150,
        "headcount": 2,
    })
    assert resp.status_code == 422


@pytest.mark.asyncio
async def test_create_trip_missing_field(client):
    resp = await client.post("/trips", json={
        "budget": 300000,
    })
    assert resp.status_code == 422


@pytest.mark.asyncio
async def test_create_trip_headcount_zero(client):
    resp = await client.post("/trips", json={
        "budget": 300000,
        "departAt": "2026-12-06",
        "returnAt": "2026-12-07",
        "origin": "진주",
        "maxDistanceKm": 150,
        "headcount": 0,
    })
    assert resp.status_code == 422
```

- [ ] **Step 7: 테스트 실행**

Run: `cd Back && pytest tests/test_trips.py -v`
Expected: 4 PASS

- [ ] **Step 8: 커밋**

```bash
git add app/models/trip_group.py app/schemas/trip.py app/services/trip_service.py app/routers/trips.py app/main.py tests/test_trips.py
git commit -m "feat: 여행 그룹 생성 API (POST /trips) — #1"
```

---

## Task 2: 조건 충족 여행지 목록 조회 API (개발자 A — 이슈 #2)

**Files:**
- Create: `app/models/region.py`
- Create: `app/schemas/region.py`
- Create: `app/services/region_service.py`
- Modify: `app/routers/trips.py` (엔드포인트 추가)
- Create: `app/seed/seed_data.py` (지역 + 거리 데이터)
- Create: `app/seed/__init__.py`
- Create: `tests/test_regions.py`

**Interfaces:**
- Consumes: `TripGroup` 모델 (Task 1), `get_db`
- Produces: `Region` 모델 (id: str UUID, name: str, lat: float, lng: float), `RegionDistance` 모델 (origin: str, region_id: str, distance_km: int), `get_regions_for_trip()` → list[RegionResponse]

- [ ] **Step 1: Region, RegionDistance 모델 작성**

```python
# app/models/region.py
import uuid
from sqlalchemy import String, Integer, Float, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column
from app.database import Base


class Region(Base):
    __tablename__ = "regions"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    name: Mapped[str] = mapped_column(String(100), unique=True, nullable=False)
    lat: Mapped[float] = mapped_column(Float, nullable=False)
    lng: Mapped[float] = mapped_column(Float, nullable=False)
    # 평균 단가 (1인 1일 기준, 원)
    avg_transport_per_km: Mapped[int] = mapped_column(Integer, default=150)  # 원/km
    avg_accommodation_per_night: Mapped[int] = mapped_column(Integer, default=50000)
    avg_meal_per_person: Mapped[int] = mapped_column(Integer, default=10000)


class RegionDistance(Base):
    """출발지(도시명) → 여행지 간 거리 (사전 계산 테이블)"""
    __tablename__ = "region_distances"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    origin: Mapped[str] = mapped_column(String(100), nullable=False)
    region_id: Mapped[str] = mapped_column(String(36), ForeignKey("regions.id"), nullable=False)
    distance_km: Mapped[int] = mapped_column(Integer, nullable=False)
```

- [ ] **Step 2: 스키마 작성**

```python
# app/schemas/region.py
from pydantic import BaseModel, Field


class RegionResponse(BaseModel):
    region_id: str = Field(..., alias="regionId")
    name: str
    distance_km: int = Field(..., alias="distanceKm")
    estimated_total: int = Field(..., alias="estimatedTotal")
    within_budget: bool = Field(..., alias="withinBudget")
    lat: float
    lng: float

    model_config = {"populate_by_name": True, "from_attributes": True}


class RegionListResponse(BaseModel):
    regions: list[RegionResponse]
```

- [ ] **Step 3: 경비 계산 서비스 작성**

```python
# app/services/region_service.py
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.trip_group import TripGroup
from app.models.region import Region, RegionDistance


def calculate_estimated_total(
    region: Region, distance_km: int, nights: int, meals_per_day: int, headcount: int
) -> int:
    """여행지 예상 총경비 = (교통비 + 숙박비 + 식비) 전원 합산"""
    transport = distance_km * region.avg_transport_per_km * 2  # 왕복
    accommodation = region.avg_accommodation_per_night * nights
    meals = region.avg_meal_per_person * meals_per_day * (nights + 1) * headcount
    # 교통비, 숙박비는 그룹 전체 기준 (차량/방 1개 가정)
    return transport + accommodation + meals


async def get_regions_for_trip(db: AsyncSession, trip_id: str) -> list[dict]:
    # 여행 그룹 조회
    trip = await db.get(TripGroup, trip_id)
    if trip is None:
        return None  # 404 처리를 라우터에서

    nights = (trip.return_at - trip.depart_at).days
    meals_per_day = 3

    # 출발지 기준 거리 테이블 조회
    stmt = (
        select(Region, RegionDistance.distance_km)
        .join(RegionDistance, Region.id == RegionDistance.region_id)
        .where(RegionDistance.origin == trip.origin)
        .where(RegionDistance.distance_km <= trip.max_distance_km)
    )
    result = await db.execute(stmt)
    rows = result.all()

    regions = []
    for region, distance_km in rows:
        estimated = calculate_estimated_total(region, distance_km, nights, meals_per_day, trip.headcount)
        regions.append({
            "region_id": region.id,
            "name": region.name,
            "distance_km": distance_km,
            "estimated_total": estimated,
            "within_budget": estimated <= trip.budget,
            "lat": region.lat,
            "lng": region.lng,
        })

    return regions
```

- [ ] **Step 4: 라우터에 엔드포인트 추가**

`app/routers/trips.py`에 추가:
```python
from app.schemas.region import RegionListResponse
from app.services.region_service import get_regions_for_trip


@router.get("/{trip_id}/regions", response_model=RegionListResponse)
async def list_regions(trip_id: str, db: AsyncSession = Depends(get_db)):
    regions = await get_regions_for_trip(db, trip_id)
    if regions is None:
        raise HTTPException(status_code=404, detail="Trip not found")
    return RegionListResponse(regions=regions)
```

- [ ] **Step 5: 시드 데이터 스크립트 작성**

```python
# app/seed/seed_data.py
"""
시드 데이터: 주요 국내 여행지 + 출발지별 거리
사용법: python -m app.seed.seed_data
"""
import asyncio
from app.database import engine, async_session, Base
from app.models.region import Region, RegionDistance
from app.models.trip_group import TripGroup, Member  # noqa: 테이블 생성용 import
from app.models.reel import Reel  # noqa
from app.models.place import Place  # noqa
from app.models.preference import Preference  # noqa
from app.models.itinerary import Itinerary  # noqa

REGIONS = [
    {"name": "통영", "lat": 34.854, "lng": 128.433, "avg_transport_per_km": 150, "avg_accommodation_per_night": 60000, "avg_meal_per_person": 10000},
    {"name": "여수", "lat": 34.760, "lng": 127.662, "avg_transport_per_km": 150, "avg_accommodation_per_night": 65000, "avg_meal_per_person": 11000},
    {"name": "경주", "lat": 35.856, "lng": 129.225, "avg_transport_per_km": 140, "avg_accommodation_per_night": 55000, "avg_meal_per_person": 9000},
    {"name": "제주", "lat": 33.499, "lng": 126.531, "avg_transport_per_km": 200, "avg_accommodation_per_night": 80000, "avg_meal_per_person": 12000},
    {"name": "강릉", "lat": 37.751, "lng": 128.876, "avg_transport_per_km": 140, "avg_accommodation_per_night": 60000, "avg_meal_per_person": 10000},
    {"name": "속초", "lat": 38.207, "lng": 128.591, "avg_transport_per_km": 140, "avg_accommodation_per_night": 55000, "avg_meal_per_person": 9500},
    {"name": "전주", "lat": 35.824, "lng": 127.148, "avg_transport_per_km": 130, "avg_accommodation_per_night": 45000, "avg_meal_per_person": 8000},
    {"name": "부산", "lat": 35.179, "lng": 129.075, "avg_transport_per_km": 150, "avg_accommodation_per_night": 70000, "avg_meal_per_person": 11000},
    {"name": "남해", "lat": 34.837, "lng": 127.892, "avg_transport_per_km": 150, "avg_accommodation_per_night": 55000, "avg_meal_per_person": 10000},
    {"name": "담양", "lat": 35.321, "lng": 126.988, "avg_transport_per_km": 130, "avg_accommodation_per_night": 45000, "avg_meal_per_person": 8000},
]

# 진주 기준 각 지역 거리 (km, 대략적)
DISTANCES_FROM_JINJU = {
    "통영": 60, "여수": 120, "경주": 150, "제주": 400,
    "강릉": 350, "속초": 380, "전주": 160, "부산": 100,
    "남해": 50, "담양": 140,
}

# 서울 기준
DISTANCES_FROM_SEOUL = {
    "통영": 350, "여수": 380, "경주": 300, "제주": 500,
    "강릉": 170, "속초": 200, "전주": 230, "부산": 330,
    "남해": 370, "담양": 260,
}

ALL_DISTANCES = {
    "진주": DISTANCES_FROM_JINJU,
    "서울": DISTANCES_FROM_SEOUL,
}


async def seed():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

    async with async_session() as db:
        # 지역 생성
        region_map = {}
        for r in REGIONS:
            region = Region(**r)
            db.add(region)
            region_map[r["name"]] = region
        await db.flush()

        # 거리 데이터 생성
        for origin, distances in ALL_DISTANCES.items():
            for region_name, km in distances.items():
                dist = RegionDistance(
                    origin=origin,
                    region_id=region_map[region_name].id,
                    distance_km=km,
                )
                db.add(dist)

        await db.commit()
        print(f"✅ {len(REGIONS)}개 지역 + 거리 데이터 시딩 완료")


if __name__ == "__main__":
    asyncio.run(seed())
```

- [ ] **Step 6: 경비 계산 단위 테스트 + API 테스트**

```python
# tests/test_regions.py
import pytest
from app.models.region import Region
from app.services.region_service import calculate_estimated_total


class TestEstimatedTotal:
    def test_basic_calculation(self):
        """통영, 60km, 1박, 2인 기준 경비 계산"""
        region = Region(
            name="통영", lat=0, lng=0,
            avg_transport_per_km=150,
            avg_accommodation_per_night=60000,
            avg_meal_per_person=10000,
        )
        # 교통: 60*150*2=18000, 숙박: 60000*1=60000, 식비: 10000*3*2*2=120000
        result = calculate_estimated_total(region, distance_km=60, nights=1, meals_per_day=3, headcount=2)
        assert result == 18000 + 60000 + 120000  # 198000

    def test_zero_nights(self):
        """당일치기 (0박)"""
        region = Region(
            name="남해", lat=0, lng=0,
            avg_transport_per_km=150,
            avg_accommodation_per_night=55000,
            avg_meal_per_person=10000,
        )
        result = calculate_estimated_total(region, distance_km=50, nights=0, meals_per_day=3, headcount=2)
        # 교통: 50*150*2=15000, 숙박: 0, 식비: 10000*3*1*2=60000
        assert result == 15000 + 0 + 60000  # 75000


@pytest.mark.asyncio
async def test_regions_trip_not_found(client):
    resp = await client.get("/trips/nonexistent-id/regions")
    assert resp.status_code == 404


@pytest.mark.asyncio
async def test_regions_empty_result(client):
    """여행 그룹 생성 후 거리 데이터가 없으면 빈 배열"""
    create_resp = await client.post("/trips", json={
        "budget": 300000,
        "departAt": "2026-12-06",
        "returnAt": "2026-12-07",
        "origin": "진주",
        "maxDistanceKm": 150,
        "headcount": 2,
    })
    trip_id = create_resp.json()["tripId"]
    resp = await client.get(f"/trips/{trip_id}/regions")
    assert resp.status_code == 200
    assert resp.json()["regions"] == []
```

- [ ] **Step 7: 테스트 실행**

Run: `cd Back && pytest tests/test_regions.py -v`
Expected: 4 PASS

- [ ] **Step 8: 커밋**

```bash
git add app/models/region.py app/schemas/region.py app/services/region_service.py app/routers/trips.py app/seed/ tests/test_regions.py
git commit -m "feat: 조건 충족 여행지 목록 조회 API (GET /trips/{tripId}/regions) — #2"
```

---

## Task 3: 지역별 릴스 목록 조회 API (개발자 A — 이슈 #3)

**Files:**
- Create: `app/models/reel.py`
- Create: `app/schemas/reel.py`
- Create: `app/services/reel_service.py`
- Create: `app/routers/reels.py`
- Modify: `app/main.py` (라우터 등록)
- Create: `tests/test_reels.py`

**Interfaces:**
- Consumes: `Region` 모델 (Task 2), `get_db`
- Produces: `Reel` 모델 (id: str, region_id: str, title: str, thumbnail_url: str, reel_url: str, place_name: str, lat: float, lng: float)

- [ ] **Step 1: Reel 모델 작성**

```python
# app/models/reel.py
import uuid
from sqlalchemy import String, Float, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column
from app.database import Base


class Reel(Base):
    __tablename__ = "reels"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    region_id: Mapped[str] = mapped_column(String(36), ForeignKey("regions.id"), nullable=False)
    title: Mapped[str] = mapped_column(String(300), nullable=False)
    thumbnail_url: Mapped[str] = mapped_column(String(500), nullable=False)
    reel_url: Mapped[str] = mapped_column(String(500), nullable=False)
    place_name: Mapped[str] = mapped_column(String(200), nullable=False)
    lat: Mapped[float] = mapped_column(Float, nullable=False)
    lng: Mapped[float] = mapped_column(Float, nullable=False)
```

- [ ] **Step 2: 스키마 작성**

```python
# app/schemas/reel.py
from pydantic import BaseModel, Field


class ReelResponse(BaseModel):
    reel_id: str = Field(..., alias="reelId")
    title: str
    thumbnail_url: str = Field(..., alias="thumbnailUrl")
    reel_url: str = Field(..., alias="reelUrl")
    place_name: str = Field(..., alias="placeName")
    lat: float
    lng: float

    model_config = {"populate_by_name": True, "from_attributes": True}


class ReelListResponse(BaseModel):
    reels: list[ReelResponse]
```

- [ ] **Step 3: 서비스 작성**

```python
# app/services/reel_service.py
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.region import Region
from app.models.reel import Reel


async def get_reels_by_region(db: AsyncSession, trip_id: str, region_id: str) -> list[dict] | None:
    # 지역 존재 확인
    region = await db.get(Region, region_id)
    if region is None:
        return None

    stmt = select(Reel).where(Reel.region_id == region_id)
    result = await db.execute(stmt)
    reels = result.scalars().all()

    return [
        {
            "reel_id": r.id,
            "title": r.title,
            "thumbnail_url": r.thumbnail_url,
            "reel_url": r.reel_url,
            "place_name": r.place_name,
            "lat": r.lat,
            "lng": r.lng,
        }
        for r in reels
    ]
```

- [ ] **Step 4: 라우터 작성**

```python
# app/routers/reels.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.schemas.reel import ReelListResponse
from app.services.reel_service import get_reels_by_region

router = APIRouter(prefix="/trips/{trip_id}/regions/{region_id}/reels", tags=["reels"])


@router.get("", response_model=ReelListResponse)
async def list_reels(trip_id: str, region_id: str, db: AsyncSession = Depends(get_db)):
    reels = await get_reels_by_region(db, trip_id, region_id)
    if reels is None:
        raise HTTPException(status_code=404, detail="Region not found")
    return ReelListResponse(reels=reels)
```

- [ ] **Step 5: main.py에 라우터 등록**

```python
from app.routers import reels
app.include_router(reels.router)
```

- [ ] **Step 6: 테스트 작성**

```python
# tests/test_reels.py
import pytest
from app.models.region import Region
from app.models.reel import Reel


@pytest.mark.asyncio
async def test_reels_region_not_found(client):
    resp = await client.get("/trips/any/regions/nonexistent/reels")
    assert resp.status_code == 404


@pytest.mark.asyncio
async def test_reels_empty(client, db_session):
    """릴스가 없는 지역이면 빈 배열"""
    region = Region(name="빈지역", lat=35.0, lng=128.0)
    db_session.add(region)
    await db_session.commit()
    await db_session.refresh(region)

    resp = await client.get(f"/trips/any/regions/{region.id}/reels")
    assert resp.status_code == 200
    assert resp.json()["reels"] == []


@pytest.mark.asyncio
async def test_reels_returns_data(client, db_session):
    """릴스가 있으면 목록 반환"""
    region = Region(name="통영", lat=34.854, lng=128.433)
    db_session.add(region)
    await db_session.flush()

    reel = Reel(
        region_id=region.id,
        title="통영 동피랑 골목 여행",
        thumbnail_url="https://example.com/thumb.jpg",
        reel_url="https://example.com/reel.mp4",
        place_name="동피랑 벽화마을",
        lat=34.843, lng=128.419,
    )
    db_session.add(reel)
    await db_session.commit()

    resp = await client.get(f"/trips/any/regions/{region.id}/reels")
    assert resp.status_code == 200
    data = resp.json()
    assert len(data["reels"]) == 1
    assert data["reels"][0]["placeName"] == "동피랑 벽화마을"
```

- [ ] **Step 7: 테스트 실행**

Run: `cd Back && pytest tests/test_reels.py -v`
Expected: 3 PASS

- [ ] **Step 8: 커밋**

```bash
git add app/models/reel.py app/schemas/reel.py app/services/reel_service.py app/routers/reels.py app/main.py tests/test_reels.py
git commit -m "feat: 지역별 릴스 목록 조회 API — #3"
```

---

## Task 4: 숙소·식당 목록 조회 API (개발자 B — 이슈 #4)

**Files:**
- Create: `app/models/place.py`
- Create: `app/schemas/place.py`
- Create: `app/services/place_service.py`
- Create: `app/routers/places.py`
- Modify: `app/main.py` (라우터 등록)
- Create: `tests/test_places.py`

**Interfaces:**
- Consumes: `Region` 모델 (Task 2), `get_db`
- Produces: `Place` 모델 (id: str, region_id: str, name: str, type: str ["accommodation"|"restaurant"], price_per_unit: int, unit: str, image_url: str|None, lat: float, lng: float)

- [ ] **Step 1: Place 모델 작성**

```python
# app/models/place.py
import uuid
from sqlalchemy import String, Integer, Float, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column
from app.database import Base


class Place(Base):
    __tablename__ = "places"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    region_id: Mapped[str] = mapped_column(String(36), ForeignKey("regions.id"), nullable=False)
    name: Mapped[str] = mapped_column(String(200), nullable=False)
    type: Mapped[str] = mapped_column(String(20), nullable=False)  # "accommodation" or "restaurant"
    price_per_unit: Mapped[int] = mapped_column(Integer, nullable=False)
    unit: Mapped[str] = mapped_column(String(20), nullable=False)  # "박" or "끼"
    image_url: Mapped[str | None] = mapped_column(String(500), nullable=True)
    lat: Mapped[float] = mapped_column(Float, nullable=False)
    lng: Mapped[float] = mapped_column(Float, nullable=False)
```

- [ ] **Step 2: 스키마 작성**

```python
# app/schemas/place.py
from pydantic import BaseModel, Field


class PlaceResponse(BaseModel):
    place_id: str = Field(..., alias="placeId")
    name: str
    type: str
    price_per_unit: int = Field(..., alias="pricePerUnit")
    unit: str
    image_url: str | None = Field(None, alias="imageUrl")
    lat: float
    lng: float

    model_config = {"populate_by_name": True, "from_attributes": True}


class PlaceListResponse(BaseModel):
    places: list[PlaceResponse]
```

- [ ] **Step 3: 서비스 작성**

```python
# app/services/place_service.py
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.region import Region
from app.models.place import Place


async def get_places_by_region(
    db: AsyncSession, region_id: str, place_type: str | None = None
) -> list[dict] | None:
    region = await db.get(Region, region_id)
    if region is None:
        return None

    stmt = select(Place).where(Place.region_id == region_id)
    if place_type:
        stmt = stmt.where(Place.type == place_type)

    result = await db.execute(stmt)
    places = result.scalars().all()

    return [
        {
            "place_id": p.id,
            "name": p.name,
            "type": p.type,
            "price_per_unit": p.price_per_unit,
            "unit": p.unit,
            "image_url": p.image_url,
            "lat": p.lat,
            "lng": p.lng,
        }
        for p in places
    ]
```

- [ ] **Step 4: 라우터 작성**

```python
# app/routers/places.py
from fastapi import APIRouter, Depends, HTTPException, Query
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.schemas.place import PlaceListResponse
from app.services.place_service import get_places_by_region

router = APIRouter(prefix="/trips/{trip_id}/regions/{region_id}/places", tags=["places"])


@router.get("", response_model=PlaceListResponse)
async def list_places(
    trip_id: str,
    region_id: str,
    type: str | None = Query(None, description="accommodation or restaurant"),
    db: AsyncSession = Depends(get_db),
):
    places = await get_places_by_region(db, region_id, place_type=type)
    if places is None:
        raise HTTPException(status_code=404, detail="Region not found")
    return PlaceListResponse(places=places)
```

- [ ] **Step 5: main.py에 라우터 등록**

```python
from app.routers import places
app.include_router(places.router)
```

- [ ] **Step 6: 테스트 작성**

```python
# tests/test_places.py
import pytest
from app.models.region import Region
from app.models.place import Place


@pytest.mark.asyncio
async def test_places_region_not_found(client):
    resp = await client.get("/trips/any/regions/nonexistent/places")
    assert resp.status_code == 404


@pytest.mark.asyncio
async def test_places_all_types(client, db_session):
    """type 파라미터 없으면 전체 반환"""
    region = Region(name="통영", lat=34.854, lng=128.433)
    db_session.add(region)
    await db_session.flush()

    db_session.add(Place(region_id=region.id, name="한옥 게스트", type="accommodation",
                         price_per_unit=60000, unit="박", lat=34.855, lng=128.431))
    db_session.add(Place(region_id=region.id, name="해산물 식당", type="restaurant",
                         price_per_unit=12000, unit="끼", lat=34.856, lng=128.432))
    await db_session.commit()

    resp = await client.get(f"/trips/any/regions/{region.id}/places")
    assert resp.status_code == 200
    assert len(resp.json()["places"]) == 2


@pytest.mark.asyncio
async def test_places_filter_type(client, db_session):
    """type=accommodation이면 숙소만"""
    region = Region(name="여수", lat=34.76, lng=127.66)
    db_session.add(region)
    await db_session.flush()

    db_session.add(Place(region_id=region.id, name="호텔A", type="accommodation",
                         price_per_unit=70000, unit="박", lat=34.76, lng=127.66))
    db_session.add(Place(region_id=region.id, name="식당B", type="restaurant",
                         price_per_unit=9000, unit="끼", lat=34.76, lng=127.66))
    await db_session.commit()

    resp = await client.get(f"/trips/any/regions/{region.id}/places?type=accommodation")
    assert resp.status_code == 200
    places = resp.json()["places"]
    assert len(places) == 1
    assert places[0]["type"] == "accommodation"


@pytest.mark.asyncio
async def test_places_includes_unit(client, db_session):
    """pricePerUnit과 unit 필드가 응답에 포함"""
    region = Region(name="경주", lat=35.85, lng=129.22)
    db_session.add(region)
    await db_session.flush()

    db_session.add(Place(region_id=region.id, name="게스트하우스", type="accommodation",
                         price_per_unit=50000, unit="박", lat=35.85, lng=129.22))
    await db_session.commit()

    resp = await client.get(f"/trips/any/regions/{region.id}/places")
    place = resp.json()["places"][0]
    assert place["pricePerUnit"] == 50000
    assert place["unit"] == "박"
```

- [ ] **Step 7: 테스트 실행**

Run: `cd Back && pytest tests/test_places.py -v`
Expected: 4 PASS

- [ ] **Step 8: 커밋**

```bash
git add app/models/place.py app/schemas/place.py app/services/place_service.py app/routers/places.py app/main.py tests/test_places.py
git commit -m "feat: 숙소·식당 목록 조회 API — #4"
```

---

## Task 5: 동행자 속마음 저장 API (개발자 B — 이슈 #5)

**Files:**
- Create: `app/models/preference.py`
- Create: `app/schemas/preference.py`
- Create: `app/services/preference_service.py`
- Create: `app/routers/preferences.py`
- Modify: `app/main.py` (라우터 등록)
- Create: `tests/test_preferences.py`

**Interfaces:**
- Consumes: `TripGroup`, `Member` 모델 (Task 1), `get_db`
- Produces: `Preference` 모델 (id: str, member_id: str, must_do: str, avoid: str), `save_preference()`, `get_preferences_for_trip()` (내부 전용, Task 6에서 사용)

- [ ] **Step 1: Preference 모델 작성**

```python
# app/models/preference.py
import uuid
from sqlalchemy import String, Text, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column
from app.database import Base


class Preference(Base):
    __tablename__ = "preferences"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    member_id: Mapped[str] = mapped_column(String(36), ForeignKey("members.id"), unique=True, nullable=False)
    must_do: Mapped[str] = mapped_column(Text, nullable=False, default="")
    avoid: Mapped[str] = mapped_column(Text, nullable=False, default="")
```

- [ ] **Step 2: 스키마 작성**

```python
# app/schemas/preference.py
from pydantic import BaseModel, Field


class PreferenceRequest(BaseModel):
    member_id: str = Field(..., alias="memberId")
    must_do: str = Field("", alias="mustDo")
    avoid: str = Field("", alias="avoid")

    model_config = {"populate_by_name": True}


class PreferenceResponse(BaseModel):
    saved: bool
```

- [ ] **Step 3: 서비스 작성**

```python
# app/services/preference_service.py
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.trip_group import TripGroup, Member
from app.models.preference import Preference


async def save_preference(
    db: AsyncSession, trip_id: str, member_id: str, must_do: str, avoid: str
) -> str | None:
    """
    속마음 저장. 반환값:
    - "saved": 성공
    - "trip_not_found": tripId 없음
    - "not_member": 해당 trip 멤버가 아님
    """
    trip = await db.get(TripGroup, trip_id)
    if trip is None:
        return "trip_not_found"

    # 멤버 검증
    stmt = select(Member).where(Member.id == member_id, Member.group_id == trip_id)
    result = await db.execute(stmt)
    member = result.scalar_one_or_none()
    if member is None:
        return "not_member"

    # upsert
    stmt = select(Preference).where(Preference.member_id == member_id)
    result = await db.execute(stmt)
    pref = result.scalar_one_or_none()

    if pref:
        pref.must_do = must_do
        pref.avoid = avoid
    else:
        pref = Preference(member_id=member_id, must_do=must_do, avoid=avoid)
        db.add(pref)

    await db.commit()
    return "saved"


async def get_preferences_for_trip(db: AsyncSession, trip_id: str) -> list[dict]:
    """AI 일정 생성 시 내부에서 호출. 모든 멤버의 속마음 취합."""
    stmt = (
        select(Preference, Member.nickname)
        .join(Member, Preference.member_id == Member.id)
        .where(Member.group_id == trip_id)
    )
    result = await db.execute(stmt)
    rows = result.all()
    return [
        {"nickname": nickname, "must_do": pref.must_do, "avoid": pref.avoid}
        for pref, nickname in rows
    ]
```

- [ ] **Step 4: 라우터 작성**

```python
# app/routers/preferences.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.schemas.preference import PreferenceRequest, PreferenceResponse
from app.services.preference_service import save_preference

router = APIRouter(prefix="/trips/{trip_id}/preferences", tags=["preferences"])


@router.post("", response_model=PreferenceResponse)
async def save_preference_endpoint(
    trip_id: str, req: PreferenceRequest, db: AsyncSession = Depends(get_db)
):
    result = await save_preference(db, trip_id, req.member_id, req.must_do, req.avoid)
    if result == "trip_not_found":
        raise HTTPException(status_code=404, detail="Trip not found")
    if result == "not_member":
        raise HTTPException(status_code=403, detail="Not a member of this trip")
    return PreferenceResponse(saved=True)
```

- [ ] **Step 5: main.py에 라우터 등록**

```python
from app.routers import preferences
app.include_router(preferences.router)
```

- [ ] **Step 6: 테스트 작성**

```python
# tests/test_preferences.py
import pytest
from app.models.trip_group import TripGroup, Member


async def _create_trip_with_member(db_session) -> tuple[str, str]:
    """헬퍼: 여행 그룹 + 멤버 1명 생성, (trip_id, member_id) 반환"""
    group = TripGroup(
        budget=300000, origin="진주", max_distance_km=150,
        depart_at="2026-12-06", return_at="2026-12-07", headcount=2,
    )
    member = Member(nickname="테스터", is_owner=True)
    group.members.append(member)
    db_session.add(group)
    await db_session.commit()
    await db_session.refresh(group)
    await db_session.refresh(member)
    return group.id, member.id


@pytest.mark.asyncio
async def test_save_preference_success(client, db_session):
    trip_id, member_id = await _create_trip_with_member(db_session)
    resp = await client.post(f"/trips/{trip_id}/preferences", json={
        "memberId": member_id,
        "mustDo": "바다 보이는 카페",
        "avoid": "등산",
    })
    assert resp.status_code == 200
    assert resp.json()["saved"] is True


@pytest.mark.asyncio
async def test_save_preference_upsert(client, db_session):
    trip_id, member_id = await _create_trip_with_member(db_session)
    # 첫 번째 저장
    await client.post(f"/trips/{trip_id}/preferences", json={
        "memberId": member_id, "mustDo": "첫 번째", "avoid": "",
    })
    # 두 번째 (덮어쓰기)
    resp = await client.post(f"/trips/{trip_id}/preferences", json={
        "memberId": member_id, "mustDo": "두 번째", "avoid": "등산",
    })
    assert resp.status_code == 200
    assert resp.json()["saved"] is True


@pytest.mark.asyncio
async def test_save_preference_trip_not_found(client):
    resp = await client.post("/trips/nonexistent/preferences", json={
        "memberId": "some-id", "mustDo": "test", "avoid": "",
    })
    assert resp.status_code == 404


@pytest.mark.asyncio
async def test_save_preference_not_member(client, db_session):
    trip_id, _ = await _create_trip_with_member(db_session)
    resp = await client.post(f"/trips/{trip_id}/preferences", json={
        "memberId": "wrong-member-id", "mustDo": "test", "avoid": "",
    })
    assert resp.status_code == 403
```

- [ ] **Step 7: 테스트 실행**

Run: `cd Back && pytest tests/test_preferences.py -v`
Expected: 4 PASS

- [ ] **Step 8: 커밋**

```bash
git add app/models/preference.py app/schemas/preference.py app/services/preference_service.py app/routers/preferences.py app/main.py tests/test_preferences.py
git commit -m "feat: 동행자 속마음 저장 API — #5"
```

---

## Task 6: AI 일정 생성 & 공유 링크 API (개발자 B — 이슈 #6)

**Files:**
- Create: `app/models/itinerary.py`
- Create: `app/schemas/itinerary.py`
- Create: `app/services/itinerary_service.py`
- Create: `app/routers/itineraries.py`
- Modify: `app/main.py` (라우터 등록)
- Create: `tests/test_itineraries.py`

**Interfaces:**
- Consumes: `TripGroup` (Task 1), `get_preferences_for_trip()` (Task 5), `get_db`
- Produces: `Itinerary` 모델 (id: str, group_id: str, course: JSON, estimated_total: int, share_token: str, created_at: datetime)

- [ ] **Step 1: Itinerary 모델 작성**

```python
# app/models/itinerary.py
import uuid
from datetime import datetime
from sqlalchemy import String, Integer, JSON, DateTime, ForeignKey
from sqlalchemy.orm import Mapped, mapped_column
from app.database import Base


class Itinerary(Base):
    __tablename__ = "itineraries"

    id: Mapped[str] = mapped_column(String(36), primary_key=True, default=lambda: str(uuid.uuid4()))
    group_id: Mapped[str] = mapped_column(String(36), ForeignKey("trip_groups.id"), unique=True, nullable=False)
    course: Mapped[dict] = mapped_column(JSON, nullable=False)
    estimated_total: Mapped[int] = mapped_column(Integer, nullable=False, default=0)
    share_token: Mapped[str] = mapped_column(String(36), unique=True, default=lambda: str(uuid.uuid4()))
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)
```

- [ ] **Step 2: 스키마 작성**

```python
# app/schemas/itinerary.py
from pydantic import BaseModel, Field


class PlaceInDay(BaseModel):
    order: int
    name: str
    note: str = ""


class DayPlan(BaseModel):
    day: int
    places: list[PlaceInDay]


class ItineraryCreateResponse(BaseModel):
    itinerary_id: str = Field(..., alias="itineraryId")
    share_url: str = Field(..., alias="shareUrl")
    estimated_total: int = Field(..., alias="estimatedTotal")
    days: list[DayPlan]

    model_config = {"populate_by_name": True, "from_attributes": True}


class ItineraryViewResponse(BaseModel):
    """공유 링크 열람용 (인증 불필요)"""
    estimated_total: int = Field(..., alias="estimatedTotal")
    days: list[DayPlan]

    model_config = {"populate_by_name": True}
```

- [ ] **Step 3: 서비스 작성 (AI 호출부는 스텁)**

```python
# app/services/itinerary_service.py
import uuid
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.trip_group import TripGroup
from app.models.itinerary import Itinerary
from app.models.place import Place
from app.services.preference_service import get_preferences_for_trip


async def _call_ai(places: list[dict], preferences: list[dict], budget: int, nights: int) -> dict:
    """
    AI API 호출 스텁.
    TODO: 실제 AI provider(Claude/OpenAI)로 교체.
    현재는 저장 장소를 일차별로 나누어 반환하는 단순 로직.
    """
    days = []
    places_per_day = max(1, len(places) // max(1, nights + 1))

    for day_num in range(nights + 1):
        start = day_num * places_per_day
        end = start + places_per_day if day_num < nights else len(places)
        day_places = places[start:end]

        days.append({
            "day": day_num + 1,
            "places": [
                {"order": i + 1, "name": p["name"], "note": ""}
                for i, p in enumerate(day_places)
            ],
        })

    # 빈 날짜 방지
    if not days:
        days = [{"day": 1, "places": []}]

    return {"days": days, "estimated_total": budget}


async def create_itinerary(db: AsyncSession, trip_id: str) -> dict | str:
    """
    반환:
    - dict: 성공 (itinerary 데이터)
    - "trip_not_found": tripId 없음
    - "ai_error": AI 호출 실패
    """
    trip = await db.get(TripGroup, trip_id)
    if trip is None:
        return "trip_not_found"

    nights = (trip.return_at - trip.depart_at).days

    # 저장 장소 조회 (선택된 지역 기준)
    stmt = select(Place)
    if trip.selected_region:
        from app.models.region import Region
        region_stmt = select(Region.id).where(Region.name == trip.selected_region)
        region_result = await db.execute(region_stmt)
        region_id = region_result.scalar_one_or_none()
        if region_id:
            stmt = stmt.where(Place.region_id == region_id)

    result = await db.execute(stmt)
    places = [{"name": p.name, "lat": p.lat, "lng": p.lng} for p in result.scalars().all()]

    # 속마음 취합
    preferences = await get_preferences_for_trip(db, trip_id)

    # AI 호출
    try:
        ai_result = await _call_ai(places, preferences, trip.budget, nights)
    except Exception:
        return "ai_error"

    # 일정 저장
    share_token = str(uuid.uuid4())
    itinerary = Itinerary(
        group_id=trip_id,
        course=ai_result["days"],
        estimated_total=ai_result["estimated_total"],
        share_token=share_token,
    )
    db.add(itinerary)
    await db.commit()
    await db.refresh(itinerary)

    return {
        "itinerary_id": itinerary.id,
        "share_url": f"/share/{share_token}",
        "estimated_total": itinerary.estimated_total,
        "days": ai_result["days"],
    }


async def get_itinerary_by_token(db: AsyncSession, trip_id: str, token: str) -> dict | None:
    stmt = select(Itinerary).where(
        Itinerary.group_id == trip_id,
        Itinerary.share_token == token,
    )
    result = await db.execute(stmt)
    itinerary = result.scalar_one_or_none()
    if itinerary is None:
        return None

    return {
        "estimated_total": itinerary.estimated_total,
        "days": itinerary.course,
    }
```

- [ ] **Step 4: 라우터 작성**

```python
# app/routers/itineraries.py
from fastapi import APIRouter, Depends, HTTPException, Query
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.schemas.itinerary import ItineraryCreateResponse, ItineraryViewResponse
from app.services.itinerary_service import create_itinerary, get_itinerary_by_token

router = APIRouter(prefix="/trips/{trip_id}/itinerary", tags=["itinerary"])


@router.post("", status_code=201, response_model=ItineraryCreateResponse)
async def create_itinerary_endpoint(trip_id: str, db: AsyncSession = Depends(get_db)):
    result = await create_itinerary(db, trip_id)
    if result == "trip_not_found":
        raise HTTPException(status_code=404, detail="Trip not found")
    if result == "ai_error":
        raise HTTPException(status_code=503, detail="AI service unavailable, please retry")
    return ItineraryCreateResponse(**result)


@router.get("", response_model=ItineraryViewResponse)
async def view_itinerary(
    trip_id: str,
    token: str = Query(..., description="공유 링크 토큰"),
    db: AsyncSession = Depends(get_db),
):
    result = await get_itinerary_by_token(db, trip_id, token)
    if result is None:
        raise HTTPException(status_code=404, detail="Itinerary not found")
    return ItineraryViewResponse(**result)
```

- [ ] **Step 5: main.py에 라우터 등록**

```python
from app.routers import itineraries
app.include_router(itineraries.router)
```

- [ ] **Step 6: 테스트 작성**

```python
# tests/test_itineraries.py
import pytest
from app.models.trip_group import TripGroup, Member


async def _create_trip(db_session) -> str:
    group = TripGroup(
        budget=300000, origin="진주", max_distance_km=150,
        depart_at="2026-12-06", return_at="2026-12-07", headcount=2,
    )
    member = Member(nickname="테스터", is_owner=True)
    group.members.append(member)
    db_session.add(group)
    await db_session.commit()
    await db_session.refresh(group)
    return group.id


@pytest.mark.asyncio
async def test_create_itinerary_success(client, db_session):
    trip_id = await _create_trip(db_session)
    resp = await client.post(f"/trips/{trip_id}/itinerary")
    assert resp.status_code == 201
    data = resp.json()
    assert "itineraryId" in data
    assert "shareUrl" in data
    assert "estimatedTotal" in data
    assert "days" in data


@pytest.mark.asyncio
async def test_create_itinerary_trip_not_found(client):
    resp = await client.post("/trips/nonexistent/itinerary")
    assert resp.status_code == 404


@pytest.mark.asyncio
async def test_view_itinerary_by_share_token(client, db_session):
    trip_id = await _create_trip(db_session)
    # 일정 생성
    create_resp = await client.post(f"/trips/{trip_id}/itinerary")
    share_url = create_resp.json()["shareUrl"]
    token = share_url.split("/")[-1]

    # 공유 링크로 조회 (인증 불필요)
    view_resp = await client.get(f"/trips/{trip_id}/itinerary?token={token}")
    assert view_resp.status_code == 200
    data = view_resp.json()
    assert "estimatedTotal" in data
    assert "days" in data


@pytest.mark.asyncio
async def test_view_itinerary_wrong_token(client, db_session):
    trip_id = await _create_trip(db_session)
    resp = await client.get(f"/trips/{trip_id}/itinerary?token=wrong-token")
    assert resp.status_code == 404
```

- [ ] **Step 7: 테스트 실행**

Run: `cd Back && pytest tests/test_itineraries.py -v`
Expected: 4 PASS

- [ ] **Step 8: 커밋**

```bash
git add app/models/itinerary.py app/schemas/itinerary.py app/services/itinerary_service.py app/routers/itineraries.py app/main.py tests/test_itineraries.py
git commit -m "feat: AI 일정 생성 & 공유 링크 API — #6"
```

---

## 작업 순서 요약

```
시간   개발자 A                          개발자 B
─────  ──────────────────────────────    ──────────────────────────────
 0h    Task 0: 프로젝트 초기 설정 (공통, 한 명이 push)
       ───────── git pull ─────────────
 1h    Task 1: 여행 그룹 생성 (#1)       Task 4: 숙소·식당 목록 (#4)
       ↓ (B는 A의 TripGroup 모델 필요    ↓ (A의 Region 모델 필요하므로
         → 모델만 먼저 공유하거나           Task 2의 모델 부분을
         B가 모델 파일 직접 참조)           B가 먼저 가져다 쓸 수 있음)
 3h    Task 2: 여행지 추천 (#2)          Task 5: 속마음 저장 (#5)
 5h    Task 3: 릴스 조회 (#3)            Task 6: AI 일정 생성 (#6)
 7h    ───────── 통합 테스트 + 시드 데이터 ─────────
```

> **병렬 작업 팁:** 개발자 B는 Task 0 완료 후 바로 Task 4를 시작할 수 있지만, `Region` 모델이 Task 2에서 만들어진다. 이를 해결하려면:
> 1. 개발자 A가 Task 2의 Step 1(Region 모델)을 먼저 커밋·push하거나
> 2. 개발자 B가 `app/models/region.py`를 복사해서 먼저 사용
>
> 개발자 B의 Task 5(속마음)는 Task 1의 `Member` 모델에 의존하므로, 개발자 A의 Task 1 완료 후 pull 받고 시작한다.
