# AnnaData — Development Tools & Setup

Opinionated tool choices for building the AnnaData project. Prioritizes free, modern, and developer-friendly tools.

---

## API Testing

| Skip | Use Instead | Why |
|------|-------------|-----|
| Postman | **Bruno** | Stores collections as plain files in your git repo. No cloud account, no login, fully offline. Your API collections live alongside your code. |
| | **Hoppscotch** | If you want a browser-based option. Open source, fast, no bloat. |
| Swagger Editor | **FastAPI auto-docs** | FastAPI generates `/docs` (Swagger UI) and `/redoc` automatically from your Python type hints. Zero config. For Express, use `swagger-jsdoc` + `swagger-ui-express`. |

---

## Database Management

| Skip | Use Instead | Why |
|------|-------------|-----|
| pgAdmin | **Beekeeper Studio** | Modern, clean UI. Works with PostgreSQL, MongoDB, Redis — one tool for all 3 databases. pgAdmin feels like 2005. |
| MongoDB Compass | **Beekeeper Studio** (same tool) | Covers it. Or use the **MongoDB VS Code extension** — stay in your editor. |
| Redis Insight (separate app) | **Another Redis Desktop Manager (ARDM)** | Lighter than Redis Insight. For dev, `redis-cli MONITOR` is often enough. |

---

## Geospatial / Map Tools

### Must Have

| Tool | Purpose |
|------|---------|
| **QGIS** | Load Nepal CBS shapefiles (753 municipalities), inspect, clean, and export to PostGIS. Nothing else does this as well for free. |

### Recommended Additions

| Tool | Purpose |
|------|---------|
| **kepler.gl** | Browser-based geo visualization. Drop municipality GeoJSON in and instantly see it on a map with color coding. Great for verifying suitability scores visually. |
| **felt.com** | Share maps with non-technical teammates. Upload GeoJSON, get a shareable link. |
| **tippecanoe** (CLI by Mapbox) | Convert 753 municipality GeoJSON into vector tiles (`.mbtiles`) for offline MapLibre rendering. Much better than shipping raw GeoJSON to the app. |
| **geojson.io** | Quick browser-based GeoJSON viewer/editor — validate boundaries. |
| **GDAL/OGR** (CLI) | Convert between Shapefile, GeoJSON, KML. Import shapefiles directly into PostGIS: `ogr2ogr -f PostgreSQL PG:dbname=annadata nepal_municipalities.shp` |

---

## Mobile Development

| Skip | Use Instead | Why |
|------|-------------|-----|
| Flipper | **React Native DevTools** (new official tool) | Meta is deprecating Flipper. The new RN architecture uses Chrome DevTools + the new `react-native/dev-tools` package. Ships with React Native 0.76+. |
| React Native Debugger | **React Native DevTools** | Same reason. One fewer tool to install. |
| Detox (E2E testing) | **Maestro** | YAML-based, no flaky setup. Write tests like `tapOn "Khotang District"` → `assertVisible "Municipality list"`. Way simpler than Detox for map-heavy UI. |

### Keep

| Tool | Purpose |
|------|---------|
| **Android Studio** | Android emulator, build tools, ADB debugging. |
| **Expo Go** (app) | Run React Native app on a physical device during development. |

---

## DevOps & Containers

| Skip | Use Instead | Why |
|------|-------------|-----|
| Docker Desktop | **Docker Engine directly on WSL2** | Running on WSL2 — Docker Engine runs natively in Linux. No Docker Desktop needed, no license concerns, faster. |
| Portainer | **lazydocker** | Terminal UI, zero setup. Container logs, status, restart — all in one TUI. For a 3-service + 3-db stack, Portainer is overkill. |

### Keep

| Tool | Purpose |
|------|---------|
| **Docker Compose** | Single `docker compose up` spins up PostGIS + MongoDB + Redis + all 3 services. Non-negotiable. |

---

## Editor Setup

### VS Code + Extensions

| Extension | Purpose |
|-----------|---------|
| **Error Lens** | Shows errors/warnings inline right on the line. Catches issues without hovering. |
| **GitGraph** | Visualize branches. Lighter than GitLens for branch visualization. |
| **MongoDB for VS Code** | Browse MongoDB collections directly in the editor. |
| **PostgreSQL** (ext) | Run SQL queries from editor. |
| **React Native Tools** | Debugging, IntelliSense for RN. |
| **Tailwind CSS IntelliSense** | If using Tailwind/NativeWind for styling. |
| **ESLint** | JS/TS linting. Use flat config (`eslint.config.js`) — skip the old `.eslintrc`. |

### Formatting

| Skip | Use Instead | Why |
|------|-------------|-----|
| Prettier + ESLint (two tools) | **Biome** | Single tool for formatting + linting. 100x faster than Prettier. Still maturing but worth considering. |

---

## Data Preparation

| Skip | Use Instead | Why |
|------|-------------|-----|
| Jupyter Notebook (local) | **Marimo** | Modern Python notebook. Reactive cells (change one, dependents auto-run). Git-friendly — saves as `.py` files, not messy `.ipynb` JSON. Great for prototyping the suitability scoring algorithm. |
| Manual CSV wrangling | **DuckDB** | Run SQL directly on CSV/JSON files without importing to a database. Perfect for cleaning NARC crop data: `SELECT * FROM 'nepal_crops.csv' WHERE zone = 'hill'`. |

---

## Backend Development

| Tool | Purpose |
|------|---------|
| **nodemon** | Auto-restart Node.js server on file changes. |
| **uvicorn** | ASGI server for Python FastAPI. |
| **httpie** (CLI) | Quick API testing from terminal (cleaner than curl). |

---

## Logging (Dev)

| Skip | Use Instead | Why |
|------|-------------|-----|
| Prometheus + Grafana (too early) | **Pino** (Node.js) + **Loguru** (Python) | Structured JSON logging for services. In dev, this is all you need. Add Prometheus later when you deploy. |
| Sentry (too early) | **Console + structured logs** | Don't set up Sentry until you have a staging environment. Overkill for local dev. |

---

## Testing

| Tool | Purpose |
|------|---------|
| **Jest** | Unit testing for Node.js services + React Native components. |
| **Pytest** | Unit testing for Python FastAPI (Crop Recommendation service). |
| **Maestro** | End-to-end testing for React Native. |
| **Supertest** | HTTP assertion library for Express API integration tests. |

---

## Design & Diagramming

| Tool | Purpose |
|------|---------|
| **Figma** | UI/UX design — map screen, summary cards, crop guide layouts. Best in class. |
| **Excalidraw** | Quick architecture sketches and flow diagrams. |
| **tldraw** | Alternative to Excalidraw — slightly better for diagramming flows. |
| **Eraser.io** | Professional architecture diagrams without effort. |

---

## Version Control

| Tool | Purpose |
|------|---------|
| **Git** | Version control. |
| **GitHub** | Repository hosting, Issues, PRs. |
| **GitHub Actions** | CI/CD — run tests, lint, build on every push. |
| **GitGraph** (VS Code ext) | Branch visualization in editor. |

---

## Final Recommended Stack (Summary)

```
Editor:           VS Code + Error Lens + GitGraph + MongoDB ext
API Testing:      Bruno (git-friendly, offline)
API Docs:         FastAPI auto /docs + swagger-jsdoc for Express
Database GUI:     Beekeeper Studio (covers PG + Mongo + Redis)
Geospatial:       QGIS + kepler.gl (visualization) + tippecanoe (tile generation)
Mobile Debug:     React Native DevTools (official)
Mobile E2E Test:  Maestro
Unit Testing:     Jest (Node/RN) + Pytest (Python)
Containers:       Docker Engine (WSL2 native) + Docker Compose + lazydocker
Data Prep:        DuckDB (SQL on CSV) + Marimo (notebooks)
Logging:          Pino (Node) + Loguru (Python)
Design:           Figma + Excalidraw
Version Control:  Git + GitHub + GitHub Actions
```

---

*All tools listed are free or have a sufficient free tier.*
