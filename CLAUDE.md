# AnnaData (अन्नदाता) — Project Instructions for Claude

> किसानको ज्ञान, किसानको शक्ति — "Farmer's knowledge, farmer's power"

Nepal's municipality-level smart farming platform. AI-powered crop recommendations, cultivation guides, plant diagnostics, and market intelligence for 753 municipalities across 7 provinces.

---

## Before Every Task

1. **Read `.claude/errors.md`** — check for known pitfalls before writing code.
2. **Update `.claude/errors.md`** — log any new errors with root cause and fix.
3. **Read the relevant planning doc** before implementing any feature.

---

## Project Structure

```
AnnaData/
├── planning/                    # Requirements, feature plans, architecture docs
│   ├── plan.md                  # Screen-by-screen feature breakdown
│   ├── krishi-sathi-requirements.md  # BRD + SRD (BR-01 through BR-08, SR-F01 through SR-F08)
│   ├── home-screen-architecture.md   # Reference architecture (template for others)
│   └── tools.md                 # Agreed development tools
├── data/                        # Raw data (CSV/JSON)
│   ├── nepal_municipalities.csv
│   ├── nepal_municipalities.json
│   ├── nepal_municipalities_with_crops.csv
│   └── nepal_crops.csv
├── cultivation_guides/          # BR-02 crop guides (JSON)
│   ├── CROPS_SUMMARY.md
│   └── coffee.json              # Reference template for all crop guides
├── mobile/                      # React Native (Expo) mobile app
├── services/                    # Backend microservices
│   ├── geo-service/             # Node.js — municipality/district geo data
│   ├── crop-reco-service/       # Python FastAPI — suitability scoring
│   └── cultivation-service/     # Node.js — crop cultivation guides
├── docker-compose.yml
├── .claude/
│   ├── errors.md                # Error log — READ BEFORE CODING, UPDATE AFTER ERRORS
│   └── skills/                  # Claude Code custom skills
└── CLAUDE.md                    # This file
```

---

## Tech Stack

### Mobile (Primary Platform)
| Tech | Version | Purpose |
|------|---------|---------|
| React Native | 0.76+ | Mobile framework (New Architecture) |
| Expo | SDK 52+ | Dev tooling, OTA updates |
| TypeScript | Strict | Type safety |
| expo-router | v4+ | File-based routing |
| Zustand | v5+ | Client state management |
| TanStack Query | v5+ | Server state, caching, offline sync |
| NativeWind | v4+ | Tailwind CSS styling |
| MapLibre GL Native | Latest | Interactive Nepal map |
| expo-sqlite | Latest | Offline structured data |
| react-native-mmkv | v3+ | Fast key-value preferences |
| expo-location | Latest | GPS municipality detection |
| expo-image | Latest | Optimized image loading |
| react-native-reanimated | v3+ | Smooth animations |

### Backend
| Tech | Purpose |
|------|---------|
| Node.js 20 + Express | CRUD services (geo, cultivation, market) |
| Python 3.12 + FastAPI | Computation services (recommendations, AI diagnostics) |
| PostgreSQL 16 + PostGIS 3.4 | Relational data, spatial queries |
| MongoDB 7 | Crop knowledge base, nested documents |
| Redis 7 | Caching, sessions, rate limiting |
| Docker Compose | Local orchestration |
| Pino (Node) / Loguru (Python) | Structured JSON logging |
| Jest / Pytest | Unit testing |

---

## Coding Best Practices

### General
- **TypeScript strict mode** everywhere — no `any` types, no `@ts-ignore`.
- **No dead code** — delete unused imports, variables, functions. Don't comment out code.
- **No premature abstraction** — write it inline first, extract only when you see 3+ duplicates.
- **Error boundaries** — wrap every screen-level component in an error boundary.
- **Fail early, fail loud** — validate at boundaries (API input, user input), trust internal code.

### React Native
- **Functional components only** — no class components.
- **Hooks at the top** — follow Rules of Hooks strictly.
- **Memoize expensive renders** — use `React.memo`, `useMemo`, `useCallback` where profiling shows need, not preemptively.
- **FlatList over ScrollView** — for any list that could exceed 20 items.
- **Avoid inline styles** — use NativeWind classes.
- **Keyboard avoiding** — wrap forms in KeyboardAvoidingView.
- **Accessibility** — every touchable needs `accessibilityLabel`, images need `alt`, min 48px touch targets.

### Node.js / Express
- **Async/await** — no callbacks, no `.then()` chains.
- **Input validation** — use `zod` or `joi` for request body/params validation.
- **Structured logging** — use Pino, never `console.log` in production code.
- **Error handling middleware** — centralized, never try/catch in every route.
- **SQL injection prevention** — always use parameterized queries, never string interpolation.

### Python / FastAPI
- **Pydantic models** for all request/response schemas — never accept raw dicts.
- **Dependency injection** — use FastAPI's `Depends()` for DB connections, auth.
- **Type hints everywhere** — function params, returns, variables.
- **Loguru** for logging — never `print()` in production code.
- **Async where possible** — use `async def` for I/O-bound endpoints.

### Database
- **Migrations over manual DDL** — every schema change is a migration file.
- **PostGIS SRID 4326** — always WGS84 for geometry.
- **Indexes** — GIST for geometry, B-tree for foreign keys and lookup columns.
- **Bilingual columns** — every user-facing text has `_np` and `_en` variants.
- **Timestamps** — `created_at` and `updated_at` on every table.

### API Design
- **RESTful** — `/api/v1/<plural-resource>`
- **Consistent response envelope** — `{ "data": ..., "meta": { ... } }`
- **Consistent error envelope** — `{ "error": { "code": "...", "message": "..." } }`
- **HTTP status codes** — use them correctly (don't return 200 for errors).
- **Municipality context** — most endpoints include municipality_id; response echoes the context used.

---

## Key Domain Rules

- **Municipality is the primary unit** — all farming data is scoped to Nepal's 753 municipalities.
- **Nepali calendar first** — use Bikram Sambat dates as primary, Gregorian as secondary.
- **Unit auto-switch** — Ropani for hill/mountain, Bigha for terai. Based on `ecological_zone`.
- **Bilingual** — Nepali (Devanagari) is default. English toggle available. All data has both.
- **Offline-first** — municipality data, crop guides, calendars must work without internet. Only Plant Doctor AI and live market prices require connectivity.
- **Low-end Android target** — Android 8+, 2GB RAM devices. Minimize bundle, lazy load, compress images.

---

## Best Practice Skills (auto-applied)

These are reference skills Claude reads when writing code — not invoked manually.

| Skill | File | Covers |
|-------|------|--------|
| RN Best Practices | `.claude/skills/rn-best-practices.md` | Lists, memoization, images, state, animations, offline, styling, a11y |
| Node Best Practices | `.claude/skills/node-best-practices.md` | Express structure, validation, error handling, SQL safety, logging |
| FastAPI Best Practices | `.claude/skills/fastapi-best-practices.md` | Pydantic, DI, async, scoring algorithm, testing |
| Database Best Practices | `.claude/skills/database-best-practices.md` | PostGIS, MongoDB schemas, Redis keys, migrations |
