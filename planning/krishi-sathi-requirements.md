# 🌾 KrishiSathi (कृषि साथी)
### *Your Smart Farming Companion for Nepal*
**Version:** 1.0 | **Type:** Mobile & Web Application | **Target Market:** Nepal

---

## EXECUTIVE SUMMARY

**KrishiSathi** (meaning "Agriculture Companion" in Nepali) is an AI-powered, location-aware smart farming platform designed exclusively for Nepal's diverse agro-ecological zones. It bridges the knowledge gap between modern agricultural science and Nepal's smallholder farmers by providing hyper-local crop recommendations, real-time cultivation guidance, AI-based plant health diagnostics, and market intelligence — in Nepali and local dialects.

---

# PART I — BUSINESS REQUIREMENTS (BRD)

---

## 1. Business Objectives

| # | Objective | Success Metric |
|---|-----------|----------------|
| BO-01 | Increase crop yield for smallholder farmers across all 77 districts of Nepal | 20% yield improvement within 2 years of adoption |
| BO-02 | Reduce post-harvest losses due to pest/disease mismanagement | 30% reduction in crop loss among active users |
| BO-03 | Provide location-specific crop intelligence for all 3 ecological zones (Terai, Hills, Himalaya) | 100% district coverage at launch |
| BO-04 | Enable farmers to make data-driven decisions on crop selection and market timing | 50% of users report improved income within 1 crop cycle |
| BO-05 | Become the primary digital agriculture extension service for Nepal's government and NGOs | Partnership with at least 3 provincial agriculture offices by Year 1 |

---

## 2. Business Context & Problem Statement

Nepal has approximately **5.5 million farming households**, contributing ~25% of GDP. Despite this, farmers face:

- **Knowledge Isolation:** Most farmers rely on generational knowledge, unaware of modern, district-specific cultivation techniques.
- **Climatic Diversity Ignored:** Nepal spans from 60m (Terai) to 8,000m+ (Himalaya) altitude — crop suitability varies drastically even within the same district.
- **Delayed Disease Detection:** Pest and disease outbreaks go undiagnosed until significant damage occurs.
- **Poor Market Timing:** Farmers sell at harvest when prices are lowest, lacking forward market intelligence.
- **Extension Worker Shortage:** Nepal has 1 extension worker per ~1,500 farming households — far below the recommended ratio.

**KrishiSathi** digitizes and scales agricultural extension services, making expert-level guidance accessible to every farmer with a smartphone.

---

## 3. Stakeholders

| Stakeholder | Role | Interest |
|---|---|---|
| Smallholder Farmers | Primary End Users | Crop guidance, income improvement |
| Commercial Farmers | Secondary End Users | Market data, bulk advisory |
| Ministry of Agriculture & Livestock (MoALD) | Government Partner | Policy support, data sharing |
| Provincial Agriculture Offices (7 Provinces) | Data Partners | Local crop calendars, extension support |
| Nepal Agriculture Research Council (NARC) | Technical Partner | Validated agronomic data |
| Agro-input Companies | Business Partners / Advertisers | Fertilizer, seed, pesticide recommendations |
| Cooperatives & Farmers' Groups | Distribution Partners | Group advisory, bulk pricing |
| NGOs (HELVETAS, LI-BIRD, etc.) | Implementation Partners | Rural outreach |
| Financial Institutions | Partners | Crop insurance, agri-loans |

---

## 4. Business Scope

### 4.1 In Scope
- All **77 districts** of Nepal across **7 provinces**
- All major **agro-ecological zones**: Terai (Plains), Siwalik Hills, Mid Hills, High Hills, High Himalaya
- **Food crops**: Rice, Wheat, Maize, Millet, Barley, Buckwheat
- **Cash crops**: Cardamom, Ginger, Tea, Coffee, Turmeric, Lemon, Apple, Kiwi, Tomato, Potato, Onion, Garlic, Vegetables
- **Seasonal calendars**: Baisakh–Ashadh (Barkhe), Shrawan–Kartik (Kharif), Mangsir–Falgun (Rabi), Chaitra–Baisakh (Zaid)
- **Multilingual support**: Nepali, Maithili, Bhojpuri, Tamang, Newari (Phase 2)

### 4.2 Out of Scope (Version 1.0)
- Livestock management (Planned for v2.0)
- Aquaculture / fisheries
- Export logistics and customs advisory
- Direct e-commerce/marketplace (Planned for v2.0)

---

## 5. Core Business Requirements

### BR-01: Location-Based Crop Intelligence
The system shall provide tailored crop recommendations for every district of Nepal, considering:
- District-level agro-ecological classification
- Elevation and terrain type
- Historical and real-time weather patterns
- Current season and Nepali calendar month
- Soil type profiles (based on NARC soil maps)

**Example:** A farmer in **Khotang District** (Mid-Hill, ~1,200–2,800m) shall receive recommendations for:
- *Cash crops:* Large Cardamom, Ginger, Turmeric, Kiwi, Apple, Broccoli
- *Food crops:* Maize, Millet, Wheat, Potato
- *Season-specific:* Maize planting in Baisakh–Jestha (April–May), Cardamom transplanting post-monsoon in Bhadra–Aswin

---

### BR-02: End-to-End Crop Cultivation Guide
For every recommended crop, the system shall provide a complete cultivation roadmap:

- **Land Preparation:** Tillage method, soil testing guidance, organic matter incorporation
- **Seed Selection:** Recommended varieties (NARC-approved and local landraces), seed treatment
- **Planting Calendar:** Exact planting windows by district and altitude band
- **Irrigation Schedule:** Water requirement by crop growth stage
- **Fertilizer Management:**
  - Type of fertilizer (Urea, DAP, Potash, micronutrients, organic)
  - Dose per ropani/bigha/hectare
  - Timing (basal, top-dress 1, top-dress 2)
  - Organic alternatives (compost, vermi-compost ratios)
- **Weed Management:** Identification, manual and chemical control
- **Pest & Disease Calendar:** Likely threats by growth stage and how to prevent them
- **Harvesting Guide:** Signs of maturity, harvesting method, post-harvest handling
- **Storage Recommendations:** Temperature, humidity, storage duration

---

### BR-03: AI Plant Health Diagnostics
The system shall allow farmers to upload photos of their crops and receive:
- Instant identification of disease, pest infestation, or nutrient deficiency
- Severity assessment (mild / moderate / severe)
- Recommended corrective action (organic or chemical, with dosage)
- Named pesticides/fungicides available in Nepal, with generic alternatives
- A follow-up check-in reminder after 7 days

---

### BR-04: Seasonal Notifications & Alerts
The system shall proactively push alerts to farmers based on:
- Upcoming optimal planting windows for their registered location
- Weather warnings (frost alerts for Khotang and hill farmers, flood alerts for Terai farmers)
- Pest outbreak alerts reported in their district or neighboring districts
- Fertilizer application reminders tied to crop growth stage
- Market price alerts when commodity prices cross a user-defined threshold

---

### BR-05: District-Level Farmer Community Forum
The system shall host a location-tagged discussion forum where:
- Farmers within the same district/VDC can share problems and solutions
- Verified agricultural extension officers can post and respond
- Success stories from local farmers are highlighted
- A Q&A section is moderated for accuracy

---

### BR-06: Market Price Intelligence
The system shall display:
- Daily commodity prices from major markets (Kalimati, Biratnagar, Pokhara, Dhangadhi markets)
- Price trends for the past 30/60/90 days
- Recommended selling windows based on historical seasonal price patterns
- Nearest collection center/cooperative and their contact information

---

### BR-07: Offline Functionality
Given Nepal's limited internet connectivity in rural and mountain regions, the system shall:
- Allow full offline access to downloaded district crop guides
- Cache AI diagnostic results locally when offline
- Sync data when connectivity is restored
- Function with SMS-based fallback for feature phones (Phase 2)

---

### BR-08: Multi-Language Support
The system shall support:
- **Phase 1:** Nepali (Devanagari script) and English
- **Phase 2:** Maithili, Bhojpuri, Tamang, Newari, Limbu

---

## 6. Additional Features (Proposed for v2.0 and Beyond)

| Feature | Description | Business Value |
|---|---|---|
| **Drone/Satellite Field Analysis** | Integration with satellite NDVI data to assess field health remotely | Precision farming for commercial growers |
| **Agri-Finance Module** | Connect farmers with crop insurance (AIBL), agri-loans (ADB, ADBL) directly in-app | Financial inclusion |
| **Input Marketplace** | Order seeds, fertilizers, tools from verified agro-vets with home delivery | Revenue stream + input quality control |
| **Harvest Marketplace** | Sell produce directly to buyers, restaurants, and exporters | Better price realization for farmers |
| **Weather Station Integration** | Partner with DHM (Dept. of Hydrology & Meteorology) for hyper-local forecasts | More accurate advisory |
| **Livestock Advisory Module** | Vaccination schedules, disease diagnosis for cattle, goat, poultry | Expand user base |
| **Voice Assistant (IVR)** | Nepali-language voice-based interaction for low-literacy farmers | Deeper rural penetration |
| **Cooperative Management Tool** | Bulk advisory, collective selling tools for farmer cooperatives | Institutional adoption |
| **Carbon Credit Tracker** | Track and certify sustainable farming practices for carbon credit schemes | New revenue stream for farmers |
| **Government Subsidy Alerts** | Real-time notifications on MoALD subsidy programs, registration deadlines | High perceived value |
| **Crop Insurance Integration** | Photo-based damage assessment linked to insurance claim filing | Financial security for farmers |
| **Agri-Tourism Module** | Highlight agri-tourism potential of districts (e.g., tea gardens, apple orchards) | Rural economy diversification |

---

# PART II — SYSTEM REQUIREMENTS (SRD)

---

## 1. System Architecture Overview

KrishiSathi shall be built as a **cloud-native, API-first** platform with:

- **Mobile App:** Android (primary) & iOS — built in React Native
- **Web Portal:** Progressive Web App (PWA) for web access and admin panel
- **Backend:** Microservices architecture (Node.js / Python FastAPI)
- **AI/ML Layer:** Python-based, hosted on cloud (AWS/Azure or NepCloud)
- **Database:** PostgreSQL (relational) + MongoDB (crop knowledge base) + Redis (caching)
- **CDN:** Cloudfront or equivalent for fast asset delivery across Nepal

---

## 2. Functional System Requirements

### SR-F01: User Management
- FSR-F01.1: Users shall register via mobile number (OTP-verified), Google, or Facebook login
- FSR-F01.2: User profile shall capture: Name, Province, District, VDC/Municipality, Ward No., Primary language, Farm size (ropani/bigha), Primary crops grown
- FSR-F01.3: The system shall support three user roles: **Farmer**, **Extension Officer**, **Admin**
- FSR-F01.4: Extension officers shall be verified through government ID integration or manual admin approval

### SR-F02: Location & Geo-Intelligence Engine
- SR-F02.1: The system shall maintain a geo-database of all 77 districts with: elevation bands, agro-ecological zone, rainfall pattern, average temperature range (min/max by month), frost occurrence probability, soil type classification
- SR-F02.2: GPS shall be used to auto-detect district and elevation; manual override shall be supported
- SR-F02.3: The crop recommendation engine shall return the top 5 recommended cash crops and top 5 food crops ranked by suitability score for the detected location and current season
- SR-F02.4: Suitability scoring shall be based on: altitude match (40%), temperature match (30%), rainfall adequacy (20%), soil type match (10%)

### SR-F03: Crop Knowledge Base
- SR-F03.1: The knowledge base shall contain structured data for a minimum of **60 crops** covering all districts
- SR-F03.2: Each crop record shall contain: crop name (Nepali + English + local name), growing zones, planting calendar (by district), complete cultivation guide (30+ steps), fertilizer schedule, pest/disease library with images, harvesting guide
- SR-F03.3: The knowledge base shall be versioned and updatable by Admin and verified Extension Officers
- SR-F03.4: NARC-published crop varieties and MoALD seasonal calendars shall be the primary data sources

### SR-F04: AI Plant Diagnostic System
- SR-F04.1: The system shall accept images in JPG, PNG, HEIC format (max 10MB)
- SR-F04.2: The AI model shall identify from a minimum of **50 plant diseases and 30 pest types** common in Nepal
- SR-F04.3: Diagnostic confidence score shall be displayed; results below 60% confidence shall prompt "Consult an expert"
- SR-F04.4: Each diagnosis shall return: disease/pest name, description, severity level, recommended treatment (organic + chemical), medicine names available in Nepal
- SR-F04.5: Diagnosis history shall be stored per user for review and tracking
- SR-F04.6: The AI model shall be retrained quarterly with new field data collected through user submissions

### SR-F05: Push Notification Engine
- SR-F05.1: Notifications shall be delivered via FCM (Firebase Cloud Messaging) for mobile and email for web
- SR-F05.2: Notification triggers shall include: planting window opening (7 days before), fertilizer schedule reminder, weather alert (frost, drought, flood), market price alert, pest outbreak in district
- SR-F05.3: Users shall be able to configure notification preferences (type, frequency, quiet hours)
- SR-F05.4: SMS fallback shall be implemented for users without internet at time of notification

### SR-F06: Market Price Module
- SR-F06.1: The system shall integrate with the **Kalimati Fruits and Vegetable Market MIS API** and provincial market data feeds
- SR-F06.2: Prices shall be updated daily at 08:00 NPT
- SR-F06.3: Price history charts shall display 30, 60, 90-day trends
- SR-F06.4: The nearest market distance shall be calculated from the user's registered location

### SR-F07: Community Forum
- SR-F07.1: Posts shall be tagged with: district, crop type, problem category
- SR-F07.2: Verified Extension Officers' responses shall be visually distinguished with a badge
- SR-F07.3: Harmful, spam, or misleading posts shall be auto-flagged by NLP content moderation
- SR-F07.4: Forum posts shall be searchable by district, crop, and keyword

### SR-F08: Offline Mode
- SR-F08.1: All downloaded crop guides shall be available offline using local device storage
- SR-F08.2: The app shall detect connectivity status and display appropriate UI indicators
- SR-F08.3: Data sync shall occur automatically upon reconnection using a background sync queue
- SR-F08.4: Core features available offline: Crop guides, saved diagnoses, cultivation calendar, saved market prices (last synced)

---

## 3. Non-Functional System Requirements

### SR-NF01: Performance
- App load time shall not exceed **3 seconds** on a 3G connection
- AI diagnostic response shall be returned within **5 seconds** of image upload
- The system shall support **50,000 concurrent users** without performance degradation
- API response time shall be under **500ms** for 95th percentile requests

### SR-NF02: Availability & Reliability
- System uptime: **99.5%** (allowing ~44 hours downtime/year)
- Data backup: **daily automated backups** with 30-day retention
- Disaster recovery: **RTO ≤ 4 hours**, **RPO ≤ 24 hours**

### SR-NF03: Security
- All data transmission shall be encrypted via **TLS 1.3**
- User passwords shall be hashed using **bcrypt (cost factor 12)**
- API authentication via **JWT tokens** with 24-hour expiry
- OWASP Top 10 vulnerabilities shall be addressed before production launch
- PII data (name, phone, location) shall be stored encrypted at rest
- Compliance with **Nepal's Privacy Act 2075** (2018)

### SR-NF04: Scalability
- Architecture shall support horizontal scaling via containerization (**Docker + Kubernetes**)
- Database shall support sharding for future growth beyond 1 million users
- CDN shall be used for all static assets and crop guide media

### SR-NF05: Usability
- UI/UX shall be designed for users with **low digital literacy** (large icons, minimal text, visual-first design)
- All critical actions shall be completable in **3 taps or fewer**
- Accessibility: support for **screen readers**, font size adjustment, high contrast mode
- User interface language shall default to **Nepali (Devanagari)**

### SR-NF06: Localization
- All dates shall be displayed in **Bikram Sambat (BS)** calendar with Gregorian equivalent
- Units shall support both **metric (kg/hectare)** and **traditional Nepali (muri/ropani/pathi)**
- Currency displayed in **NPR (Nepalese Rupee)**

---

## 4. Integration Requirements

| Integration | Purpose | Method |
|---|---|---|
| DHM (Dept. of Hydrology & Meteorology) | Live weather data by district | REST API |
| Kalimati Market MIS | Daily commodity prices | REST API / Web Scrape |
| Google Maps / OpenStreetMap | Location services, nearest market | SDK |
| Firebase Cloud Messaging | Push notifications | SDK |
| NARC Databases | Crop variety data | Manual import + API (Phase 2) |
| MoALD Subsidy Portal | Subsidy information | Web Scrape / API |
| Nepal Telecom / Ncell | SMS fallback notifications | SMS Gateway API |

---

## 5. Data Requirements

- **Crop Knowledge Base:** Min. 60 crops × 30+ attributes = ~5,000 structured records
- **District Agro-data:** 77 districts × 15 geo-climatic attributes = ~1,155 records
- **Disease/Pest Library:** Min. 80 entries with images, symptoms, and treatment
- **Market Price History:** Rolling 2-year price data for 40+ commodities across 10 markets
- **User Data Retention:** Active user data retained indefinitely; inactive (>2 years) data anonymized

---

## 6. Technology Stack Summary

| Layer | Technology |
|---|---|
| Mobile App | React Native (Android + iOS) |
| Web App / PWA | React.js + Next.js |
| Backend API | Node.js (Express) + Python FastAPI |
| AI/ML Engine | Python (TensorFlow / PyTorch) + OpenAI Vision API |
| Database | PostgreSQL + MongoDB + Redis |
| Cloud Hosting | AWS (or NepCloud for data sovereignty) |
| DevOps | Docker, Kubernetes, GitHub Actions CI/CD |
| Analytics | Mixpanel + custom dashboards (Metabase) |
| Monitoring | Sentry (errors) + Prometheus + Grafana |

---

## 7. Compliance & Regulatory Requirements

- Comply with **Nepal's Electronic Transactions Act 2063 (2006)**
- Comply with **Nepal's Privacy Act 2075 (2018)** for user data
- Agricultural recommendations must align with **MoALD and NARC approved guidelines**
- Pesticide recommendations must only include **DOA (Department of Agriculture) registered pesticides**
- App to be registered with **Nepal Government's Digital Nepal Framework**

---

*Document Version: 1.0 | Prepared for: KrishiSathi Product Team | Date: 2082 Falgun (March 2026)*
