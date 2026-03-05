# Architectural Design — Home Screen Feature (AnnaData)

## Scope

This architecture covers the **Home Screen** (plan.md §1), backed by **BR-01: Location-Based Crop Intelligence** and **BR-02: End-to-End Crop Cultivation Guide** from the KrishiSathi requirements.

---

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                                 │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │              React Native Mobile App (Android/iOS)            │  │
│  │  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐  │  │
│  │  │  Map Module  │  │ Summary Card │  │  Season Banner &    │  │  │
│  │  │  (MapLibre / │  │  Component   │  │  Quick Access Bar   │  │  │
│  │  │  Mapbox GL)  │  │              │  │                     │  │  │
│  │  └──────┬───────┘  └──────┬───────┘  └──────────┬──────────┘  │  │
│  │         │                 │                      │             │  │
│  │  ┌──────▼─────────────────▼──────────────────────▼──────────┐  │  │
│  │  │              State Management (Zustand / Redux)           │  │  │
│  │  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐  │  │  │
│  │  │  │ Location     │ │ Crop Reco    │ │ Season/Calendar  │  │  │  │
│  │  │  │ Store        │ │ Store        │ │ Store            │  │  │  │
│  │  │  └──────────────┘ └──────────────┘ └──────────────────┘  │  │  │
│  │  └──────────────────────┬───────────────────────────────────┘  │  │
│  │                         │                                      │  │
│  │  ┌──────────────────────▼───────────────────────────────────┐  │  │
│  │  │              Offline Layer (SQLite + MMKV)               │  │  │
│  │  │  • Cached municipality data    • Crop guides             │  │  │
│  │  │  • GeoJSON tiles (offline map) • Fertilizer schedules    │  │  │
│  │  └──────────────────────┬───────────────────────────────────┘  │  │
│  └─────────────────────────┼─────────────────────────────────────┘  │
└────────────────────────────┼────────────────────────────────────────┘
                             │ REST / GraphQL
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        API GATEWAY (Kong / AWS API Gateway)         │
│                  Auth (JWT) • Rate Limiting • Caching               │
└───────┬───────────────┬────────────────┬────────────────────────────┘
        │               │                │
        ▼               ▼                ▼
┌──────────────┐ ┌──────────────┐ ┌───────────────────┐
│ Geo-Location │ │ Crop Reco    │ │ Crop Cultivation  │
│ Service      │ │ Service      │ │ Guide Service     │
│ (Node.js)    │ │ (Python      │ │ (Node.js)         │
│              │ │  FastAPI)    │ │                   │
│ BR-01        │ │ BR-01        │ │ BR-02             │
└──────┬───────┘ └──────┬───────┘ └───────┬───────────┘
       │                │                  │
       ▼                ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                   │
│  ┌──────────────┐  ┌──────────────────┐  ┌───────────────────────┐  │
│  │ PostgreSQL   │  │ MongoDB          │  │ Redis                 │  │
│  │ (PostGIS)    │  │                  │  │                       │  │
│  │              │  │ • Crop Knowledge │  │ • Session cache       │  │
│  │ • 753 munic. │  │   Base (60+crops)│  │ • Recommendation      │  │
│  │   geo-data   │  │ • Cultivation    │  │   result cache        │  │
│  │ • 77 district│  │   guides (BR-02) │  │ • Weather data cache  │  │
│  │   boundaries │  │ • Pest/disease   │  │ • Season metadata     │  │
│  │ • Elevation  │  │   library        │  │                       │  │
│  │ • Soil maps  │  │ • Fertilizer     │  │                       │  │
│  │ • Weather    │  │   schedules      │  │                       │  │
│  │   history    │  │                  │  │                       │  │
│  └──────────────┘  └──────────────────┘  └───────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Component Architecture (Home Screen)

```
HomeScreen
├── NepalMapView                         ← Interactive map
│   ├── DistrictPolygonLayer             ← 77 district boundaries (GeoJSON)
│   ├── MunicipalityPolygonLayer         ← Rendered on district tap/zoom
│   ├── MapControls                      ← Zoom, reset, GPS button
│   └── GPSLocationDetector              ← Auto-selects nearest municipality
│
├── MunicipalitySummaryCard              ← Slides up on municipality tap
│   ├── MunicipalityHeader               ← Name (NP+EN), type badge, zone badge
│   ├── GeoInfoRow                       ← District, Province, elevation range
│   ├── TopCropsPreview                  ← Top 3 crops for current season (BR-01)
│   │   └── CropChip × 3                ← Photo + name + suitability badge
│   └── CTAButton ("See full guide →")   ← Navigates to MunicipalityPage
│
├── SeasonBanner                         ← Current Nepali month + farming tip
│   ├── NepaliCalendarLabel              ← e.g., "फाल्गुन २०८२ / Falgun"
│   └── SeasonalTip                      ← Context-aware tip for last municipality
│
└── QuickAccessBar                       ← Bottom sticky bar
    ├── PlantDoctorButton
    ├── MarketPricesButton
    └── MyFarmButton
```

---

## 3. Backend Microservices Detail

### 3.1 Geo-Location Service (BR-01)

| Aspect | Detail |
|--------|--------|
| **Responsibility** | Municipality resolution, geo-data lookups, GPS → municipality mapping |
| **Tech** | Node.js + Express, PostGIS spatial queries |
| **Key Endpoints** | See below |

**Endpoints:**

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/districts` | List all 77 districts with boundaries |
| GET | `/api/v1/districts/:id/municipalities` | Municipalities within a district |
| GET | `/api/v1/municipalities/:id` | Full geo-profile of a municipality |
| POST | `/api/v1/geo/resolve` | GPS coordinates → nearest municipality (PostGIS `ST_Contains` / `ST_DWithin`) |

**Data Model (PostGIS):**

`municipalities` table: id, name_np, name_en, type, district_id, province_id, ecological_zone, elevation_min, elevation_max, avg_rainfall, avg_temp_min, avg_temp_max, frost_probability, dominant_soil_type, geometry (MultiPolygon)

---

### 3.2 Crop Recommendation Service (BR-01)

| Aspect | Detail |
|--------|--------|
| **Responsibility** | Compute crop suitability scores for a given municipality + season |
| **Tech** | Python FastAPI |

**Endpoints:**

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/recommendations/:municipality_id?season=current` | Top crops ranked by suitability |
| GET | `/api/v1/recommendations/:municipality_id/:crop_id/score` | Detailed suitability breakdown |

**Suitability Scoring Algorithm (per SR-F02.4):**

```
score = 0.40 × altitude_match + 0.30 × temp_match + 0.20 × rainfall_match + 0.10 × soil_match
```

Each factor normalized to 0–1 using crop tolerance ranges vs municipality data.

**Response Shape:**

```json
{
  "municipality": { "id": 123, "name_np": "...", "name_en": "..." },
  "season": "falgun-chaitra",
  "cash_crops": [
    {
      "crop_id": "cardamom_001",
      "name_np": "अलैंची",
      "name_en": "Large Cardamom",
      "photo_url": "...",
      "suitability": "HIGH",
      "score": 0.87,
      "best_planting_month": "भदौ-असोज",
      "elevation_note": "Best above 1,500m"
    }
  ],
  "food_crops": [ "..." ]
}
```

---

### 3.3 Crop Cultivation Guide Service (BR-02)

| Aspect | Detail |
|--------|--------|
| **Responsibility** | Serve full cultivation roadmap for a crop, adjusted to a municipality's zone/elevation |
| **Tech** | Node.js + Express, MongoDB queries |

**Endpoints:**

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/crops/:crop_id/guide?municipality_id=xxx` | Full cultivation guide |
| GET | `/api/v1/crops/:crop_id/fertilizer-schedule?municipality_id=xxx` | Fertilizer table |
| GET | `/api/v1/crops/:crop_id/pest-calendar?zone=hill` | Pest/disease timeline |

**Guide Structure (MongoDB document):**

```json
{
  "crop_id": "maize_001",
  "name": { "np": "मकै", "en": "Maize", "local": ["Makai"] },
  "category": "cereal",
  "zone_guides": {
    "hill": {
      "elevation_range": [800, 2500],
      "cultivation_steps": [
        {
          "step": 1,
          "name": { "np": "जमिन तयारी", "en": "Land Preparation" },
          "icon": "shovel",
          "timing": { "np_month": "चैत्र-बैशाख", "greg": "Mar-Apr" },
          "instructions": "...",
          "detailed_instructions": "..."
        }
      ],
      "fertilizer_schedule": [
        {
          "application": 1,
          "timing": "At sowing (basal)",
          "fertilizer": "DAP",
          "qty_per_ropani": "2.5 kg",
          "qty_per_bigha": "35 kg",
          "method": "Band placement",
          "organic_alt": "FYM @ 500kg/ropani"
        }
      ],
      "pests": [
        {
          "name": { "np": "माउरो", "en": "Stem Borer" },
          "photo_url": "...",
          "growth_stage": "Vegetative",
          "symptoms": "...",
          "treatment_organic": "...",
          "treatment_chemical": "Chlorantraniliprole 0.4% GR",
          "prevention": "..."
        }
      ],
      "harvesting": {
        "maturity_signs": "...",
        "method": "...",
        "post_harvest": "..."
      },
      "storage": {
        "temp": "...",
        "humidity": "...",
        "duration": "..."
      }
    },
    "terai": {},
    "mountain": {}
  }
}
```

---

## 4. Data Flow — Home Screen User Journey

```
User opens app
       │
       ▼
┌──────────────────┐     Cache hit?     ┌──────────────────┐
│ Load NepalMapView │────── Yes ────────▶│ Render from       │
│ (GeoJSON from    │                     │ SQLite/MMKV cache │
│  offline cache)  │────── No ─────┐    └──────────────────┘
└──────────────────┘               │
                                   ▼
                          GET /districts (GeoJSON)
                                   │
                                   ▼
                          Render district polygons
                                   │
       User taps district          │
       ────────────────────────────┘
       │
       ▼
GET /districts/:id/municipalities
       │
       ▼
Render municipality polygons (zoom in animation)
       │
       User taps municipality
       │
       ▼
┌─────────────────────────────────────────┐
│ Parallel API calls:                     │
│  1. GET /municipalities/:id             │  ← Geo-profile (BR-01)
│  2. GET /recommendations/:id?season=now │  ← Top crops (BR-01)
│  3. GET /season/current?municipality=id │  ← Season tip
└────────────────┬────────────────────────┘
                 │
                 ▼
    Render MunicipalitySummaryCard
    (name, zone, top 3 crops, season tip)
                 │
       User taps "See full guide →"
                 │
                 ▼
    Navigate to MunicipalityPage
                 │
       User taps a crop card
                 │
                 ▼
GET /crops/:crop_id/guide?municipality_id=xxx    ← BR-02
                 │
                 ▼
    Render CropGuidePage
    (cultivation timeline, fertilizer table,
     pest gallery — all zone-adjusted)
```

---

## 5. GPS Auto-Detection Flow

```
User taps "Use my location" 📍
       │
       ▼
React Native Geolocation API
  → { lat, lng, accuracy }
       │
       ▼
POST /geo/resolve  { lat: 27.05, lng: 86.85 }
       │
       ▼
PostGIS Query:
  SELECT * FROM municipalities
  WHERE ST_Contains(geometry, ST_Point(lng, lat, 4326))
  LIMIT 1;
       │
  (fallback if outside any boundary)
  SELECT *, ST_Distance(geometry, ST_Point(lng, lat, 4326)) AS dist
  FROM municipalities
  ORDER BY dist LIMIT 1;
       │
       ▼
Return municipality → auto-zoom map → show summary card
```

---

## 6. Offline Architecture

```
┌─────────────────────────────────────────┐
│           On First Launch / Sync        │
├─────────────────────────────────────────┤
│ Download & store in SQLite:             │
│  • 77 district GeoJSON boundaries       │
│  • 753 municipality geo-profiles        │
│  • Crop knowledge base (60+ crops)      │
│  • Cultivation guides (BR-02)           │
│  • Fertilizer schedules                 │
│  • Pest/disease library with images     │
│  • Nepali seasonal calendar data        │
│                                         │
│ Store in MMKV (key-value, fast):        │
│  • Last selected municipality           │
│  • User preferences / language          │
│  • Cached recommendation results        │
│  • Season metadata                      │
└─────────────────────────────────────────┘
```

| Mode | Behavior |
|------|----------|
| **Offline** | Map renders from local GeoJSON. Municipality card from SQLite. Crop guides from SQLite. Banner: "Offline — data last synced [date]" |
| **Online** | Background sync queue checks for updates. Delta sync: only changed records since `last_sync_ts` |

---

## 7. Key Database Schemas

### PostgreSQL (PostGIS)

```sql
-- Municipalities (753 records) — BR-01 core
CREATE TABLE municipalities (
    id                      SERIAL PRIMARY KEY,
    name_np                 TEXT NOT NULL,          -- नेपाली नाम
    name_en                 TEXT NOT NULL,
    type                    TEXT NOT NULL,          -- gaunpalika / nagarpalika / etc.
    district_id             INT REFERENCES districts(id),
    province_id             INT REFERENCES provinces(id),
    ecological_zone         TEXT NOT NULL,          -- hill / terai / mountain / inner-terai
    elevation_min           INT,                   -- meters
    elevation_max           INT,
    avg_annual_rainfall_mm  FLOAT,
    avg_temp_min            FLOAT,                 -- coldest month avg
    avg_temp_max            FLOAT,                 -- warmest month avg
    frost_probability       FLOAT,                 -- 0.0 to 1.0
    dominant_soil_type      TEXT,
    ward_count              INT,
    geometry                GEOMETRY(MultiPolygon, 4326),  -- PostGIS
    created_at              TIMESTAMPTZ DEFAULT NOW(),
    updated_at              TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_municipalities_geo ON municipalities USING GIST(geometry);
```

```sql
-- Crop suitability mapping — BR-01 scoring
CREATE TABLE crop_municipality_suitability (
    id              SERIAL PRIMARY KEY,
    crop_id         TEXT NOT NULL,
    municipality_id INT REFERENCES municipalities(id),
    season          TEXT NOT NULL,          -- baisakh-jestha, etc.
    altitude_score  FLOAT,                 -- 0-1 (weight: 40%)
    temp_score      FLOAT,                 -- 0-1 (weight: 30%)
    rainfall_score  FLOAT,                 -- 0-1 (weight: 20%)
    soil_score      FLOAT,                 -- 0-1 (weight: 10%)
    total_score     FLOAT GENERATED ALWAYS AS (
        0.40 * altitude_score + 0.30 * temp_score +
        0.20 * rainfall_score + 0.10 * soil_score
    ) STORED,
    suitability     TEXT GENERATED ALWAYS AS (
        CASE
            WHEN (0.40 * altitude_score + 0.30 * temp_score +
                  0.20 * rainfall_score + 0.10 * soil_score) >= 0.7 THEN 'HIGH'
            WHEN (0.40 * altitude_score + 0.30 * temp_score +
                  0.20 * rainfall_score + 0.10 * soil_score) >= 0.4 THEN 'MEDIUM'
            ELSE 'LOW'
        END
    ) STORED,
    UNIQUE(crop_id, municipality_id, season)
);
```

---

## 8. API Contracts Summary

| Endpoint | Method | Service | Maps to |
|----------|--------|---------|---------|
| `/api/v1/districts` | GET | Geo-Location | Map rendering |
| `/api/v1/districts/:id/municipalities` | GET | Geo-Location | District drill-down |
| `/api/v1/municipalities/:id` | GET | Geo-Location | Summary card (BR-01) |
| `/api/v1/geo/resolve` | POST | Geo-Location | GPS → municipality |
| `/api/v1/recommendations/:municipality_id` | GET | Crop Recommendation | Top crops (BR-01) |
| `/api/v1/season/current` | GET | Crop Recommendation | Season banner |
| `/api/v1/crops/:crop_id/guide` | GET | Cultivation Guide | Full guide (BR-02) |
| `/api/v1/crops/:crop_id/fertilizer-schedule` | GET | Cultivation Guide | Fertilizer table (BR-02) |
| `/api/v1/crops/:crop_id/pest-calendar` | GET | Cultivation Guide | Pest/disease (BR-02) |

---

## 9. Tech Stack (Home Screen Specific)

| Layer | Choice | Reason |
|-------|--------|--------|
| Map rendering | **MapLibre GL Native** (React Native) | Free, offline-capable, supports GeoJSON polygons |
| GeoJSON source | **PostGIS** → exported tiles | Municipality & district boundaries |
| State management | **Zustand** | Lightweight, good for React Native |
| Offline DB | **SQLite** (via `expo-sqlite` or `react-native-sqlite-storage`) | Structured query for 753 municipalities + crop data |
| Fast KV cache | **MMKV** (`react-native-mmkv`) | User prefs, last municipality, session data |
| GPS | **`expo-location`** or **`react-native-geolocation`** | Auto-detect municipality |
| Calendar | Custom **Bikram Sambat** utility | Nepali month calculation, no reliable lib exists |
| API layer | **Axios** + **React Query (TanStack Query)** | Caching, retry, background refetch |

---

*Document Version: 1.0 | Feature: Home Screen | Based on: plan.md §1, BR-01, BR-02*
