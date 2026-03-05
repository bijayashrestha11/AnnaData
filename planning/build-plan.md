# AnnaData Demo MVP — Build Plan

## Context

AnnaData is a Nepal farming app that tells farmers what to grow, when, and how — scoped to their exact municipality (753 local units). The project has complete planning docs, data files (municipalities CSV, crops CSV, coffee guide JSON), but **zero application code**. The user wants a **demo-first build** — full app skeleton with sample data, real data added later.

**Map source**: [localboundries.oknp.org](https://localboundries.oknp.org/) — provides GeoJSON for provinces (7), districts (77), municipalities (753) under CC BY 4.0.

---

## Monorepo Structure

```
AnnaData/
├── planning/                          # Existing docs (keep as-is)
├── data/                              # Existing CSVs + JSON (keep as-is)
├── cultivation_guides/                # Existing coffee.json (keep as-is)
│
├── packages/
│   ├── mobile/                        # React Native (Expo) app
│   │   ├── app/                       # Expo Router (file-based routing)
│   │   │   ├── (tabs)/               # Tab layout (Home, My Farm, Market, Calendar)
│   │   │   ├── district/[id].tsx
│   │   │   ├── municipality/[id].tsx
│   │   │   ├── crop/[id].tsx
│   │   │   ├── plant-doctor/
│   │   │   └── resources.tsx
│   │   ├── components/                # Map, cards, guides, UI primitives
│   │   ├── stores/                    # Zustand (location, crop, season)
│   │   ├── services/                  # API client (Axios)
│   │   ├── hooks/                     # TanStack Query hooks
│   │   ├── constants/                 # Colors, Nepali months, zones
│   │   └── assets/geojson/            # Simplified district + municipality GeoJSON
│   │
│   ├── geo-service/                   # Node.js + Express + PostGIS (BR-01)
│   │   ├── src/routes/                # districts, municipalities, geoResolve
│   │   ├── src/db/                    # PostgreSQL connection
│   │   └── seed/                      # Seed scripts + init SQL
│   │
│   ├── guide-service/                 # Node.js + Express + MongoDB (BR-02)
│   │   ├── src/routes/                # guides, fertilizerSchedule, pestCalendar
│   │   ├── src/db/                    # MongoDB connection
│   │   └── seed/                      # Load coffee.json + stubs
│   │
│   └── shared/                        # Shared types + Bikram Sambat utility
│
├── services/
│   └── crop-recommendation/           # Python FastAPI (BR-01 scoring)
│       ├── app/routes/                # recommendations, season
│       ├── app/models/                # Pydantic schemas, scoring algorithm
│       └── seed/                      # Seed suitability scores
│
├── docker/
│   ├── docker-compose.yml             # PostGIS + MongoDB + Redis + 3 services
│   ├── postgres/init.sql              # Schema + PostGIS extension
│   └── mongo/init-mongo.js
│
├── scripts/
│   ├── seed-all.sh
│   └── prepare-geojson.sh            # Download from oknp.org + simplify
│
├── pnpm-workspace.yaml
├── .env.example
└── .gitignore
```

---

## Demo Scope: What's Real vs Mocked

| Feature | Real | Mocked | Notes |
|---------|------|--------|-------|
| Nepal map (district + municipality polygons) | YES | — | GeoJSON from oknp.org, simplified with mapshaper |
| District → municipality drill-down | YES | — | Core navigation |
| Municipality geo-profile | YES | — | Data from nepal_municipalities_with_crops.csv |
| Crop recommendation scoring | YES | — | Suitability formula seeded for demo subset |
| Coffee cultivation guide (full) | YES | — | coffee.json already complete |
| Other crop guides | — | Basic stub | "Full guide coming soon" |
| Plant Doctor AI | — | Hardcoded JSON | Shows the UI flow with a canned diagnosis |
| Market Prices | — | Static JSON | ~10 crops × 3 markets |
| Seasonal Calendar | Partial | Static per-zone data | 12 months hardcoded |
| My Farm Dashboard | Partial | Local state only | Add plot + mock tasks |
| GPS auto-detect | — | Dropdown search | Full PostGIS resolve deferred |
| Auth | — | Basic email/pw (local) | No OTP, no social login |
| Offline mode | — | Skipped | Online-only for demo |

**Demo data subset**: ~8 municipalities from different zones, ~10 crops, 1 full guide (coffee).

---

## Build Phases

### Phase 0: Project Scaffolding (Days 1–2)

**Goal**: Everything compiles, Docker runs, blank app loads.

1. **Init monorepo**
   - `pnpm init` at root, create `pnpm-workspace.yaml`
   - `.gitignore`, `.env.example`, initial git commit

2. **Scaffold Expo app**
   ```
   npx create-expo-app packages/mobile --template tabs
   ```
   - Install: `@maplibre/maplibre-react-native`, `expo-location`, `expo-image-picker`, `expo-router`, `@tanstack/react-query`, `zustand`, `axios`, `react-native-mmkv`
   - Run `npx expo prebuild` (MapLibre needs native build, can't use Expo Go)

3. **Scaffold Node.js services**
   - `packages/geo-service`: Express + TypeScript + pg (node-postgres) + cors + pino
   - `packages/guide-service`: Express + TypeScript + mongoose + cors + pino
   - `packages/shared`: Shared TypeScript types + nepaliCalendar utility

4. **Scaffold Python service**
   - `services/crop-recommendation`: FastAPI + uvicorn + asyncpg + pydantic

5. **Docker Compose**
   - `postgis/postgis:16-3.4` on :5432
   - `mongo:7` on :27017
   - `redis:7-alpine` on :6379
   - Init scripts for schema + PostGIS extension

6. **Verify**: `docker compose up` starts DBs. Each service returns `/health`. Expo app shows blank screen on emulator/device.

**Files created**: ~30 scaffold files (package.json, tsconfig, Dockerfiles, docker-compose, init SQL)

---

### Phase 1: Map + Geo-Service (Days 3–5)

**Goal**: Nepal map renders with 77 district polygons. Tapping a district shows its municipalities.

1. **Prepare GeoJSON**
   - Download from `localboundries.oknp.org`:
     - `district.geojson` (77 districts)
     - `municipality.geojson` (753 municipalities)
   - Simplify with mapshaper: `npx mapshaper district.geojson -simplify 20% keep-shapes -o nepal-districts.json`
   - Municipality: simplify to ~10% (file is large)
   - Place in `packages/mobile/assets/geojson/`

2. **NepalMapView component**
   - MapLibre GL Native with free tile source (OpenFreeMap or MapTiler free tier)
   - Load district GeoJSON as `ShapeSource` + `FillLayer` + `LineLayer`
   - Color-code by province
   - Camera centered on Nepal: `[84.1, 28.3]` zoom ~6
   - `onPress` → identify district → animate zoom to bounding box

3. **Municipality layer**
   - On district tap, filter municipality GeoJSON to that district
   - Render municipality polygons within the zoomed district
   - `onPress` municipality → show summary card (Phase 2)

4. **Geo-Service endpoints**
   - `GET /api/v1/districts` — list all 77 (name, province, id)
   - `GET /api/v1/districts/:id/municipalities` — municipalities in a district
   - `GET /api/v1/municipalities/:id` — full geo-profile

5. **Seed PostGIS**
   - Load 77 districts from `district.geojson` properties
   - Load 753 municipalities from `nepal_municipalities_with_crops.csv` (climate/elevation data) + geometry from `municipality.geojson`
   - Match by name between CSV and GeoJSON

**Key files**:
- `packages/mobile/components/map/NepalMapView.tsx`
- `packages/mobile/components/map/DistrictLayer.tsx`
- `packages/mobile/components/map/MunicipalityLayer.tsx`
- `packages/geo-service/src/routes/districts.ts`
- `packages/geo-service/src/routes/municipalities.ts`
- `packages/geo-service/seed/seed-districts.ts`
- `docker/postgres/init.sql`

---

### Phase 2: Municipality Page + Crop Recommendations (Days 6–9)

**Goal**: Tap municipality → summary card with top crops → full municipality page with recommendations.

1. **MunicipalitySummaryCard** (bottom sheet)
   - Name (EN), type badge, district → province, zone badge, elevation
   - Top 3 crops for current season
   - "See full guide →" CTA

2. **Municipality Page** (full screen via Expo Router)
   - Header card: all geo-profile data
   - Recommended Crops section with filter tabs (All | Cereals | Cash Crops | Vegetables | Fruits)
   - Crop cards: name, suitability badge (HIGH/MED/LOW), season chip

3. **Crop Recommendation Service (FastAPI)**
   - `GET /api/v1/recommendations/:municipality_id?season=current`
   - Suitability formula: `0.40×altitude + 0.30×temp + 0.20×rainfall + 0.10×soil`
   - Returns ranked crops with scores
   - `GET /api/v1/season/current` — current Nepali month + season info

4. **Seed suitability data**
   - For demo: pre-compute scores for all municipalities × 10 demo crops
   - Insert into `crop_municipality_suitability` table

5. **Season Banner** on Home Screen
   - Bikram Sambat utility: `getCurrentNepaliDate()` → "फाल्गुन २०८२"
   - Zone-specific farming tip for the current month

6. **Zustand stores**
   - `locationStore`: selectedDistrict, selectedMunicipality
   - `cropStore`: recommendations per municipality
   - `seasonStore`: current Nepali month/season

**Key files**:
- `packages/mobile/components/cards/MunicipalitySummaryCard.tsx`
- `packages/mobile/app/municipality/[id].tsx`
- `packages/mobile/components/cards/CropCard.tsx`
- `packages/mobile/components/cards/SeasonBanner.tsx`
- `services/crop-recommendation/app/routes/recommendations.py`
- `services/crop-recommendation/app/models/scoring.py`
- `packages/shared/utils/nepaliCalendar.ts`

---

### Phase 3: Crop Guide Page (Days 10–13)

**Goal**: Coffee guide renders with all steps, fertilizer table, pest gallery. Other crops show stubs.

1. **Guide Service endpoints**
   - `GET /api/v1/crops/:crop_id/guide?municipality_id=xxx` — full guide (zone-adjusted)
   - `GET /api/v1/crops/:crop_id/fertilizer-schedule?municipality_id=xxx`
   - `GET /api/v1/crops/:crop_id/pest-calendar?zone=hill`

2. **Seed MongoDB**
   - Load `cultivation_guides/coffee.json` into `crop_guides` collection
   - Create 9 minimal stubs for other demo crops (name, category, basic calendar only)

3. **Crop Guide Page UI**
   - **Overview Card**: crop names, category, zone suitability, municipality context banner
   - **CultivationTimeline**: horizontal scrollable step cards (icon, name, timing, instruction), tap to expand
   - **FertilizerTable**: columns — Application, Timing, Fertilizer, Qty/Ropani, Qty/Bigha, Method, Organic Alt. Auto-switch unit by zone.
   - **PestGallery**: card grid with pest name, severity, risk period, tap for treatment details
   - **"Coming Soon"** state for non-coffee crops

4. **Navigation**: Municipality crop card → Crop Guide with `municipality_id` + `crop_id` params

**Key files**:
- `packages/mobile/app/crop/[id].tsx`
- `packages/mobile/components/guides/CultivationTimeline.tsx`
- `packages/mobile/components/guides/FertilizerTable.tsx`
- `packages/mobile/components/guides/PestGallery.tsx`
- `packages/guide-service/src/routes/guides.ts`
- `packages/guide-service/seed/seed-guides.ts`

---

### Phase 4: Remaining Screens — Mocked (Days 14–16)

**Goal**: All 9 screens exist and are navigable.

1. **Plant Doctor (mocked AI)**
   - Step 1: Photo picker (`expo-image-picker`)
   - Step 2: Municipality selector + crop selector + plant age
   - Step 3: 2-second fake loading → hardcoded diagnosis JSON (health score gauge, problems list, treatments, organic alternatives)

2. **Market Prices (static)**
   - Static JSON: ~10 crops × 3 markets (Kalimati, Biratnagar, Dhangadhi)
   - Price cards with crop name, NPR/kg, trend arrow
   - Search/filter by crop name

3. **Seasonal Calendar (static)**
   - 12-month horizontal scroll (Baisakh → Chaitra)
   - Zone filter tabs (Hill / Terai / Mountain)
   - Month cards: name, Gregorian equivalent, season label, top activities

4. **My Farm Dashboard (local state)**
   - Add Plot form: name, municipality, crop, planting date, plot size
   - Persisted to MMKV
   - Plot cards + mock upcoming tasks based on crop calendar
   - Mark task as done

5. **Resources & Schemes (static)**
   - Scrollable page: Fertilizer Guide, Seed Varieties, Government Schemes, Helplines
   - Hardcoded content

**Key files**:
- `packages/mobile/app/plant-doctor/index.tsx` + `result.tsx`
- `packages/mobile/app/(tabs)/market.tsx`
- `packages/mobile/app/(tabs)/calendar.tsx`
- `packages/mobile/app/(tabs)/my-farm.tsx`
- `packages/mobile/app/resources.tsx`

---

### Phase 5: Navigation, Polish & Demo-Ready (Days 17–20)

**Goal**: Complete, polished, demo-ready app.

1. **Tab navigation** (Expo Router)
   - Bottom tabs: Home (map), My Farm, Market, Calendar
   - Stack navigation within each tab for drill-down

2. **District Page** (list view)
   - Browse all 77 districts grouped by province
   - Search bar, tap → municipality list

3. **Basic Auth** (local only)
   - Email/password stored in MMKV, no backend
   - Profile screen with municipality preference

4. **UI Polish**
   - Green primary + earth tone palette
   - Zone badge colors (green=hill, yellow=terai, blue=mountain, orange=inner-terai)
   - Loading skeletons, empty states, error states with retry
   - Large touch targets (48×48 min)

5. **Quick Access Bar** on Home Screen
   - Plant Doctor, Market Prices, My Farm buttons (bottom sticky)

6. **End-to-end flow testing**
   - Flow 1: Map → Chitwan → Bharatpur → Rice → Crop Guide
   - Flow 2: Plant Doctor → photo → municipality + crop → diagnosis
   - Flow 3: My Farm → add plot → see tasks
   - Flow 4: Market → search Tomato → see prices

---

## Tech Stack Summary

| Layer | Tool |
|-------|------|
| Mobile | React Native (Expo SDK 52+), Expo Router |
| Map | MapLibre GL Native + GeoJSON from oknp.org |
| State | Zustand + TanStack Query |
| Backend 1 | Node.js + Express + TypeScript (geo-service, guide-service) |
| Backend 2 | Python FastAPI (crop-recommendation) |
| DB | PostgreSQL/PostGIS + MongoDB + Redis |
| Containers | Docker Compose (WSL2 native Docker Engine) |
| GeoJSON source | localboundries.oknp.org (CC BY 4.0) |

---

## Verification

After each phase, verify:
- **Phase 0**: `docker compose up` → 3 DBs healthy. `pnpm dev` → 3 services return `/health`. Expo app loads on device/emulator.
- **Phase 1**: Map shows 77 colored districts. Tap Chitwan → zoom → see municipality polygons.
- **Phase 2**: Tap Bharatpur → summary card with top 3 crops. Navigate to municipality page → see 10 crops sorted by suitability.
- **Phase 3**: Tap Coffee → full 32-step guide with timeline, fertilizer table, pest gallery. Tap Rice → "coming soon" stub.
- **Phase 4**: Plant Doctor flow completes with mock result. Market shows prices. Calendar shows 12 months. My Farm saves a plot.
- **Phase 5**: All tab navigation works. All 4 user flows complete end-to-end without crashes.

---

## Critical Existing Files

| File | Used In | Purpose |
|------|---------|---------|
| `data/nepal_municipalities_with_crops.csv` | Phase 1–2 | Primary seed for PostGIS (745 municipalities with lat, lng, altitude, climate, soil, crops) |
| `cultivation_guides/coffee.json` | Phase 3 | Complete 35KB guide → seeds MongoDB |
| `data/nepal_crops.csv` | Phase 2 | 107 crops with categories, zones, seasons → seeds crops table |
| `planning/home-screen-architecture.md` | All phases | API endpoints, schemas, scoring formula, component tree |
| `planning/plan.md` | All phases | Screen specs, UI elements, user flows |
