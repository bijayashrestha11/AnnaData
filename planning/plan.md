# AnnaData (अन्नदाता) — Feature Plan

**Tagline**: किसानको ज्ञान, किसानको शक्ति — "Farmer's knowledge, farmer's power"

Nepal's farmers need one app that tells them: *what to grow, when to grow it, how to grow it, and what's wrong with it.* AnnaData is that app.

**Location granularity**: All farming information is specific to the **municipality** (नगरपालिका / गाउँपालिका) level — Nepal's 753 local units. Districts are used only for navigation grouping.

---

## Nepal's Administrative Hierarchy (used in the app)

```
Province (7)
  └── District (77)
        └── Municipality / Rural Municipality (753)  ← primary unit of farming data
              └── Ward (user's specific area, optional)
```

Types of local units shown in the app:
- **महानगरपालिका** — Metropolitan City (6)
- **उपमहानगरपालिका** — Sub-metropolitan City (11)
- **नगरपालिका** — Municipality (276)
- **गाउँपालिका** — Rural Municipality (460)  ← most farmers are here

---

## Core Feature Areas

1. Location-Based Crop Advisor (municipality-level)
2. Crop Cultivation Guide
3. Plant Doctor (AI Photo Diagnosis)
4. My Farm Dashboard
5. Market Prices
6. Seasonal Calendar & Alerts

---

## Screen-by-Screen Breakdown

---

### 1. Home Screen

**Purpose**: Entry point — farmer picks their exact municipality and sees what's relevant right now.

**What the user sees**:
- An interactive map of Nepal — starts at district view
- Tapping a district zooms in to show its municipalities
- Tapping a municipality highlights it and shows a quick summary card:
  - Municipality name in Nepali + English (e.g., "Khotehang Gaunpalika")
  - Type badge (गाउँपालिका / नगरपालिका)
  - District and Province
  - Ecological zone (Hill / Terai / Mountain / Inner-Terai)
  - Current season's top 3 recommended crops
  - "See full crop guide →" button
- A "Current Season" banner showing the Nepali month (e.g., *फाल्गुन / Falgun*) and a tip specific to the user's last-selected municipality
- Quick access buttons: Plant Doctor | Market Prices | My Farm
- "Use my location" GPS button → auto-selects the nearest municipality

**User flow**:
> Open app → Map at district level → Tap Khotang district → Zoom into municipalities → Tap "Khotehang Gaunpalika" → See "Maize, Ginger, Potato recommended" → Tap Maize → Full crop guide

---

### 2. District Page  *(navigation layer only)*

**Purpose**: Shows all municipalities within a district. Not a farming info page — just a drill-down step.

**What the user sees**:
- District name (NP + EN), Province
- Total municipalities count
- List / grid of municipalities within the district:
  - Municipality name (NP + EN)
  - Type tag: गाउँपालिका / नगरपालिका
  - Ecological zone badge
  - Elevation range
  - Top 2 crops as preview chips
- Search bar to filter by municipality name
- Tap any municipality → goes to Municipality Page

---

### 3. Municipality Page  *(primary farming info page)*

**Purpose**: All farming information specific to this municipality — elevation, microclimate, suitable crops, local conditions.

**What the user sees**:

**Municipality Header Card**
- Full name in Nepali + English
- Type badge (गाउँपालिका / नगरपालिका / महानगरपालिका)
- District → Province breadcrumb
- Ecological zone badge (color-coded: green=hill, yellow=terai, blue=mountain, orange=inner-terai)
- Elevation range specific to this municipality (e.g., 1,200m – 2,800m)
- Average annual rainfall
- Climate description (e.g., "Temperate, moderate rainfall, cold winters")
- Dominant soil type (e.g., Red loamy soil)
- Number of wards

**Recommended Crops** section
- Filter tabs: All | Cereals | Cash Crops | Vegetables | Fruits | Spices | Medicinal
- Season filter: Current Season | Baisakh–Jestha | Ashadh–Shrawan | Bhadra–Ashwin | Kartik–Mangsir | Poush–Magh | Falgun–Chaitra
- Grid of crop cards, each showing:
  - Crop photo
  - Crop name (Nepali + English)
  - Suitability badge for *this municipality* (High / Medium / Low)
  - "Cash Crop" tag if applicable
  - Best planting season chip (Nepali month name)
  - Elevation suitability note if relevant (e.g., "Best above 1,500m")
- Tap a crop card → goes to Crop Guide page (pre-scoped to this municipality's zone)

**Local Agriculture Notes** (where data is available)
- Known specialty crops of this area (e.g., "Khotang is known for Okhar / Walnut")
- Local market name and distance
- Nearest agriculture service center

---

### 4. Crop Guide Page

**Purpose**: Complete how-to guide for growing one crop, tailored to the municipality's ecological zone and elevation.

**What the user sees** (scrollable sections):

**Overview Card**
- Crop photo (full-width hero image)
- Name in Nepali, English, and local name
- Category: Cereal / Cash Crop / Vegetable / etc.
- Suitable zones, elevation range, water needs, soil type
- Banner: "Showing guide for [Municipality Name] — [Zone] zone"

**Cultivation Calendar** (timeline format)
- Horizontal scrollable timeline of the full crop lifecycle, with timing adjusted to this municipality's zone and elevation
- Each step is a card:
  - Icon (shovel / seedling / water drop / spray / scissors)
  - Step name in Nepali + English
  - Nepali month + Gregorian month
  - Brief instruction (2–3 lines)
- Steps: Land Preparation → Sowing → First Irrigation → First Weeding → Fertilizer 1 → Fertilizer 2 → Pest Check → Harvest
- Tapping a step expands it to full instructions

**Fertilizer Schedule** (table format)
- Table: Application No. | Timing | Fertilizer | Quantity (Ropani*) | Method
- Organic alternative listed for each application
- *Unit auto-switches: Ropani for hill municipalities, Bigha for terai municipalities

**Pest & Disease Guide** (gallery format)
- Photo cards for pests/diseases common in *this zone*
- Each card: symptom photo + pest name (NP + EN) + "what it looks like on your plant"
- Tap → full detail: symptoms description, organic treatment, chemical treatment, preventive measures

**Current Market Price**
- Price per kg in NPR
- Nearest market to this municipality (pre-selected)
- Last updated timestamp

---

### 5. Plant Doctor

**Purpose**: Farmer takes/uploads a photo of a sick plant and gets AI-powered diagnosis contextualised to their municipality.

**What the user sees** (step-by-step flow):

**Step 1 — Upload Photo**
- Large camera button (primary action)
- "Upload from gallery" option
- Tip: "Take a close-up of the affected leaf or stem in daylight"

**Step 2 — Tell us about your plant**
- Municipality selector — searchable (pre-filled from last-used or GPS)
  - Shows: Municipality name → District → Province hierarchy
- Crop selector (with photos)
- Approximate plant age: Seedling (0–3 weeks) | Growing (1–2 months) | Mature | Near harvest

**Step 3 — Diagnosis Result**
- **Health Score**: circular gauge (1–10), color-coded
- **Municipality context used**: small label showing "Analysis based on [Municipality], Hill zone, ~1,800m"
- **Problems Found**: list with confidence level
  - e.g., "Nitrogen Deficiency (High confidence)", "Aphid infestation (Medium confidence)"
- **What to do now** (within 7 days): numbered action steps
- **Treatment**: product names locally available in Nepal, dosage, application method
- **Organic Alternative**: traditional/natural treatment
- **Preventive Steps**: next 30 days
- Language toggle: Nepali ↔ English
- "Save to My Farm" button

---

### 6. My Farm Dashboard

**Purpose**: Farmer tracks their own plots at the ward/municipality level and gets personalized reminders.

**What the user sees**:

**My Plots** section
- Cards for each registered plot:
  - Plot name (e.g., "माथिको खेत", "Upper field")
  - Municipality + Ward number
  - Current crop
  - Days since planting
  - Next upcoming task (e.g., "Apply 2nd fertilizer in 5 days")
- "Add a plot" button:
  - Plot name
  - Province → District → Municipality → Ward (step-by-step selector)
  - Current crop
  - Planting date
  - Plot size (in Ropani or Bigha based on municipality zone)

**Upcoming Tasks** section
- 30-day task timeline across all plots
- Each task: date, plot name, task type (fertilizer / irrigation / pest spray / harvest)
- Mark as done
- Tap → full instructions

**Past Diagnoses** section
- Plant Doctor history: thumbnail + municipality + crop + main finding

---

### 7. Market Prices

**Purpose**: Show crop prices so farmers can decide when and where to sell.

**What the user sees**:
- Search / filter crops
- **Nearest Market** shown based on user's municipality (e.g., Diktel Bazar for Khotang municipalities)
- Price cards per crop:
  - Crop name + photo
  - Price per kg (NPR)
  - Market name + distance
  - Price trend: ↑ up / ↓ down / → stable vs last week
- Municipality filter → shows the nearest local market for any municipality
- Last updated timestamp

---

### 8. Seasonal Calendar

**Purpose**: Nepali farming calendar filtered to the user's municipality zone.

**What the user sees**:
- 12-month horizontal calendar (Nepali months: Baisakh → Chaitra)
- Current month highlighted
- **Zone filter** pre-set to user's municipality's zone (Hill / Terai / Mountain)
- Each month card:
  - Nepali month name + Gregorian equivalent
  - Season label (e.g., "Monsoon", "Winter", "Pre-monsoon")
  - Top activities for this zone this month
  - Crops to sow / harvest / treat

---

### 9. Resources & Schemes

**Purpose**: Reference page for fertilizers, seeds, and government support.

**What the user sees**:
- **Fertilizer Guide**: what each fertilizer does, safe use, where to buy
- **Seed Varieties**: improved varieties available in Nepal per crop
- **Government Schemes**: Krishi Loan, crop insurance, input subsidies — eligibility and how to apply
- **Helpline Numbers**: nearest agriculture service center (filtered by municipality/district), MoALD hotline

---

## Key User Flows

### Flow 1 — New farmer, first visit
> Home → Tap district on map → Zoom to municipalities → Tap their Gaunpalika → See crop recommendations → Pick a crop → Read cultivation guide → Add first plot to My Farm

### Flow 2 — Sick plant emergency
> Home → Plant Doctor → Photo upload → Select municipality (searchable) + crop → Get AI diagnosis contextualised to their elevation/zone → Follow treatment steps

### Flow 3 — Daily use (returning farmer)
> Home → My Farm → "Apply 2nd fertilizer today on माथिको खेत" → Tap for instructions → Mark done

### Flow 4 — Sell decision
> Market Prices → See price at nearest market to my municipality → Compare with next district's market → Decide where to sell

---

## Language & Accessibility

- Default language: **Nepali (Devanagari)**
- Toggle available for English
- All municipality, district, province names shown in both scripts
- Large text, high contrast — designed for outdoor use in sunlight
- Works on low-end Android phones (primary target device)

---

## Offline Capability

- Municipality info, crop guides, cultivation calendars, fertilizer schedules — **all available offline**
- Plant Doctor requires internet (AI)
- Market prices require internet (live data)
- Clear offline/online status indicator in the app

---

## MVP Feature Priority

| Feature | Priority | Notes |
|---------|----------|-------|
| Municipality-level crop recommendations | Must-have | Core value |
| District drill-down map navigation | Must-have | Navigation |
| Crop cultivation guide (zone-adjusted) | Must-have | Core value |
| Fertilizer schedule (Ropani/Bigha auto-unit) | Must-have | Core value |
| Plant Doctor — AI photo diagnosis | Must-have | Key differentiator |
| Pest & disease guide | Must-have | Core value |
| Market prices (nearest market per municipality) | Should-have | Sell-side value |
| My Farm / plot tracker (ward-level) | Should-have | Retention |
| Seasonal calendar (zone-filtered) | Should-have | Reference |
| GPS → auto-detect municipality | Should-have | UX quality |
| Push notification reminders | Nice-to-have | Phase 2 |
| Government schemes | Nice-to-have | Phase 2 |
| Ward-level micro data | Nice-to-have | Phase 3 |
| Voice interface in Nepali | Nice-to-have | Phase 3 |
