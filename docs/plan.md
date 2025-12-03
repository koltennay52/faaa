# Implementation Plan: Fitness Activity Analytics App (FA³)

---

## 1. Summary & Goal

**Product:** Fitness Activity Analytics App (FA³)

**Goal:** Build a cross-platform fitness analytics application that replicates paywalled Strava-style analytics for users of Garmin, COROS, and Suunto watches—without requiring subscriptions.

**Core Value Proposition:**
- Parse FIT files from multiple watch ecosystems
- Generate interactive activity heatmaps
- Provide race time predictions (5K → Marathon)
- Display cumulative statistics and trends

**Target Users:** Data-driven runners and cross-training athletes (ages 22–45) who want deep insights without vendor lock-in or subscription costs.

---

## 2. Scope Confirmation

### In Scope (V1)

| Feature | Description |
|---------|-------------|
| FIT File Upload & Parsing | Individual and batch uploads; extract GPS, timestamps, pace, distance, HR |
| Strava Import | OAuth-based import of activities from Strava API |
| Heatmap Visualization | Interactive map with frequency-weighted GPS traces |
| Race Prediction Engine | Predict 5K, 10K, Half-Marathon, Marathon times (running only) |
| Cumulative Stats Dashboard | Total distance, time, elevation, activity count with graphs/charts |
| Filtering | By date range and activity type |
| Web-based PWA | Modern, mobile-responsive design with offline support |
| Multi-brand Support | Garmin, COROS, Suunto FIT files |
| Local-first Storage | IndexedDB for client-side persistence; architecture ready for future Postgres |

### Out of Scope (V1)

| Feature | Reason |
|---------|--------|
| GPX file support | FIT-only for V1; consider for V2 |
| Real-time watch sync via vendor APIs | Deferred to V2 |
| Social features (likes, comments, following) | Not aligned with privacy-first approach |
| Training plans / coaching | Out of core analytics focus |
| Advanced physiology metrics (HRV, anaerobic threshold) | Complexity; future consideration |
| Cycling/swimming race predictions | Running predictions only for V1; proven models |
| User accounts / server-side storage | Local-first for V1; Postgres architecture planned for V2 |

---

## 3. User Stories / Acceptance Criteria

### US-1: FIT File Upload
**As a** runner
**I want to** upload my FIT files
**So that** I can visualize and analyze my activities

| Acceptance Criteria |
|---------------------|
| User can upload single FIT file via drag-drop or file picker |
| User can batch upload multiple FIT files (zip supported) |
| System validates file format and displays error for invalid files |
| No file size limit enforced |
| Parsed data is stored locally (IndexedDB) and immediately available |

### US-1b: Strava Import
**As a** runner
**I want to** import my activities from Strava
**So that** I don't have to manually export and upload FIT files

| Acceptance Criteria |
|---------------------|
| User can authenticate with Strava via OAuth |
| System fetches activity list from Strava API |
| User can select which activities to import |
| Imported activities stored locally alongside uploaded FIT data |
| Clear indication of Strava rate limits if encountered |

### US-2: Heatmap Visualization
**As a** runner
**I want to** view an interactive heatmap of my activities
**So that** I can see where I've run/biked/hiked most frequently

| Acceptance Criteria |
|---------------------|
| Heatmap displays all GPS traces overlaid on interactive map |
| Intensity reflects frequency of routes traveled |
| User can filter by date range and activity type |
| Map is zoomable and pannable |
| Renders within 3 seconds for up to 1,000 activities |

### US-3: Race Predictions
**As a** runner
**I want** race time predictions based on my data
**So that** I can set realistic goals

| Acceptance Criteria |
|---------------------|
| System predicts 5K, 10K, Half-Marathon, Marathon times |
| Predictions update automatically as new activities are uploaded |
| Predictions use pace/speed curves and performance modeling |
| Accuracy target: ±5–10% of actual race times |
| Display confidence indicators |

### US-4: Cumulative Statistics
**As a** user
**I want** to see cumulative stats across all activities
**So that** I can track my progress over time

| Acceptance Criteria |
|---------------------|
| Dashboard shows total distance, time, elevation, activity count |
| Charts display trends over selectable time periods |
| Averages (pace, HR, cadence) calculated and displayed |
| Filter by activity type |
| Export summary as PDF/CSV |

### US-5: Activity Categorization
**As a** multi-sport athlete
**I want** activities auto-categorized by type
**So that** I can analyze each sport separately

| Acceptance Criteria |
|---------------------|
| System auto-detects activity type from FIT file metadata |
| User can manually override/correct categorization |
| Categories: Run, Bike, Hike, Swim, Other |

---

## 4. Technical Approach & Architecture Decisions

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     Progressive Web App (PWA)                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │   Upload    │  │   Heatmap   │  │   Dashboard / Stats     │ │
│  │  Component  │  │    View     │  │      & Predictions      │ │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘ │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Client-Side Services (In-Browser)           │   │
│  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌──────────┐ │   │
│  │  │FIT Parser │ │ Heatmap   │ │Prediction │ │  Strava  │ │   │
│  │  │  Service  │ │  Service  │ │  Engine   │ │  Import  │ │   │
│  │  └───────────┘ └───────────┘ └───────────┘ └──────────┘ │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Local Storage (IndexedDB)                   │   │
│  │  ┌───────────────────┐  ┌────────────────────────────┐  │   │
│  │  │   Activities      │  │    User Preferences        │  │   │
│  │  │   GPS Points      │  │    Cached Computations     │  │   │
│  │  └───────────────────┘  └────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ (Future V2)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Optional Backend (V2)                         │
│  ┌─────────────────────┐  ┌─────────────────────────────────┐  │
│  │   Sync Service      │  │      PostgreSQL + PostGIS       │  │
│  │   (Node/Express)    │  │        (Cloud Storage)          │  │
│  └─────────────────────┘  └─────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Frontend** | React + TypeScript | Type safety, component ecosystem |
| **PWA** | Workbox / Service Worker | Offline support, installable |
| **Local Storage** | IndexedDB (via Dexie.js) | Structured local data, large capacity |
| **Mapping** | Leaflet + OpenStreetMap | Open-source, no licensing costs |
| **Heatmap** | Leaflet.heat plugin | Lightweight, customizable |
| **Charts** | Recharts or Chart.js | Flexible, responsive charting |
| **FIT Parsing** | fit-file-parser (npm) | Well-maintained, supports Garmin/COROS/Suunto |
| **Strava API** | OAuth 2.0 + REST | Activity import from Strava |
| **Future Backend** | Node.js + Express | Ready for V2 sync features |
| **Future Database** | PostgreSQL + PostGIS | Geospatial queries, proven scalability |

### Key Architecture Decisions

1. **Local-first architecture:** All processing happens in-browser; no server required for V1
2. **IndexedDB for persistence:** Store activities, GPS points, and computed data locally
3. **PWA with offline support:** Full functionality without internet (except Strava import)
4. **Modular service layer:** Abstract data access to allow future Postgres migration
5. **Repository pattern:** Data layer interfaces designed for easy swap to remote storage in V2
6. **Strava OAuth flow:** Serverless OAuth using PKCE (or minimal proxy for token exchange)

### Race Prediction Model

Use Riegel's formula as baseline with adjustments:
```
T2 = T1 × (D2/D1)^1.06
```
Enhanced by:
- Personal fatigue factor derived from historical data
- Pace-at-HR analysis for aerobic efficiency
- Recent training load weighting

---

## 5. File & Folder Changes Overview

### New Project Structure

```
faaa/
├── docs/
│   ├── runnerprd.md              (existing)
│   └── plan.md                   (this file)
├── src/
│   ├── components/
│   │   ├── Upload/
│   │   │   ├── UploadZone.tsx
│   │   │   └── UploadProgress.tsx
│   │   ├── Heatmap/
│   │   │   ├── HeatmapView.tsx
│   │   │   └── HeatmapFilters.tsx
│   │   ├── Dashboard/
│   │   │   ├── StatsCards.tsx
│   │   │   ├── TrendCharts.tsx
│   │   │   └── ActivityList.tsx
│   │   ├── Predictions/
│   │   │   └── RacePredictions.tsx
│   │   ├── Strava/
│   │   │   ├── StravaConnect.tsx
│   │   │   └── StravaImport.tsx
│   │   └── common/
│   │       ├── Navbar.tsx
│   │       ├── Sidebar.tsx
│   │       └── LoadingSpinner.tsx
│   ├── hooks/
│   │   ├── useActivities.ts
│   │   ├── useHeatmap.ts
│   │   ├── usePredictions.ts
│   │   └── useStrava.ts
│   ├── services/
│   │   ├── fitParser.ts          # FIT file parsing
│   │   ├── heatmapService.ts     # Heatmap generation
│   │   ├── statsService.ts       # Cumulative stats
│   │   ├── predictionService.ts  # Race predictions
│   │   └── stravaService.ts      # Strava API integration
│   ├── data/
│   │   ├── db.ts                 # Dexie.js IndexedDB setup
│   │   ├── repositories/
│   │   │   ├── activityRepository.ts
│   │   │   ├── gpsPointRepository.ts
│   │   │   └── settingsRepository.ts
│   │   └── migrations/           # IndexedDB schema versions
│   │       └── v1.ts
│   ├── types/
│   │   ├── activity.ts
│   │   ├── gpsPoint.ts
│   │   └── prediction.ts
│   ├── utils/
│   │   └── geoUtils.ts
│   ├── App.tsx
│   ├── index.tsx
│   └── service-worker.ts         # PWA service worker
├── public/
│   ├── index.html
│   ├── manifest.json             # PWA manifest
│   └── icons/                    # PWA icons
├── package.json
├── tsconfig.json
├── vite.config.ts                # or CRA config
└── README.md
```

**Future V2 additions (not created in V1):**
```
├── backend/                      # (V2) Node.js sync server
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   └── routes/
│   └── package.json
├── database/                     # (V2) PostgreSQL migrations
│   └── migrations/
└── docker-compose.yml            # (V2) Local dev with Postgres
```

### Files to Create

| File | Purpose |
|------|---------|
| `src/components/*` | React UI components |
| `src/services/*` | Business logic (parsing, predictions, etc.) |
| `src/data/*` | IndexedDB setup and repositories |
| `src/types/*` | TypeScript interfaces |
| `public/manifest.json` | PWA configuration |
| `src/service-worker.ts` | Offline caching logic |

---

## 6. Phased Implementation Plan

### Phase 1: Foundation & Core Parsing

| # | Task | Deliverable |
|---|------|-------------|
| 1.1 | Project scaffolding | React + TypeScript + Vite, PWA configuration |
| 1.2 | IndexedDB setup | Dexie.js schema for activities, GPS points, settings |
| 1.3 | Repository layer | Data access abstraction (ready for future Postgres swap) |
| 1.4 | FIT file parser integration | Client-side service extracting GPS, pace, HR, distance |
| 1.5 | Upload UI component | Drag-drop zone with progress indicator |
| 1.6 | Activity storage | Store parsed activities in IndexedDB |
| 1.7 | Cumulative stats service | Calculate totals (distance, time, elevation) from local data |
| 1.8 | Dashboard UI scaffold | Stats cards displaying cumulative metrics |
| 1.9 | PWA manifest & icons | Installable app configuration |

**Phase 1 Exit Criteria:**
- [ ] User can upload FIT file and see it parsed
- [ ] Data persists in IndexedDB across sessions
- [ ] Cumulative stats displayed on dashboard
- [ ] Unit tests for parser with sample files from Garmin, COROS, Suunto

---

### Phase 2: Heatmap Visualization & Strava Import

| # | Task | Deliverable |
|---|------|-------------|
| 2.1 | GPS data aggregation service | Combine all GPS points from IndexedDB efficiently |
| 2.2 | Heatmap generation algorithm | Frequency-weighted point clustering (client-side) |
| 2.3 | Leaflet map integration | Interactive base map with OpenStreetMap tiles |
| 2.4 | Heatmap layer rendering | Overlay heat intensity on map |
| 2.5 | Filter controls UI | Date range picker, activity type selector |
| 2.6 | Heatmap caching | Cache computed heatmaps in IndexedDB |
| 2.7 | Strava OAuth integration | Connect with Strava account (PKCE flow) |
| 2.8 | Strava activity import | Fetch and store activities from Strava API |
| 2.9 | Performance optimization | Handle 10,000+ activities with Web Workers |

**Phase 2 Exit Criteria:**
- [ ] Interactive heatmap renders in < 3 seconds for 1,000 activities
- [ ] Filters update map in real-time
- [ ] Mobile-responsive map controls
- [ ] User can connect Strava and import activities

---

### Phase 3: Race Prediction Engine (Running Only)

| # | Task | Deliverable |
|---|------|-------------|
| 3.1 | Performance data extraction | Identify best running efforts at various distances |
| 3.2 | Baseline prediction model | Riegel formula implementation (client-side) |
| 3.3 | Model enhancement | Personal fatigue factor, HR-pace correlation |
| 3.4 | Prediction service | Calculate 5K, 10K, HM, Marathon predictions locally |
| 3.5 | Prediction UI component | Display running race predictions with visuals |
| 3.6 | Confidence scoring | Show prediction confidence/range |
| 3.7 | Model validation | Compare predictions to known race results |
| 3.8 | Accuracy iteration | Tune model based on validation results |

**Phase 3 Exit Criteria:**
- [ ] Running predictions within ±10% of actual times for test users
- [ ] Confidence indicators displayed
- [ ] Model documentation complete
- [ ] Clear indication that predictions are for running only

---

### Phase 4: Polish & Beta Launch

| # | Task | Deliverable |
|---|------|-------------|
| 4.1 | Service worker implementation | Full offline support, asset caching |
| 4.2 | UI/UX refinement | Consistent styling, animations, error states |
| 4.3 | Accessibility audit | WCAG 2.1 AA compliance |
| 4.4 | Error handling | Graceful failures, user-friendly messages |
| 4.5 | Export functionality | PDF/CSV export for stats summary |
| 4.6 | Data management | Clear data, export/backup local data |
| 4.7 | Documentation | User guide |
| 4.8 | Static hosting deployment | Deploy PWA to static host (Vercel/Netlify/GitHub Pages) |
| 4.9 | User testing | Recruit 20–50 beta testers |
| 4.10 | Bug fixes | Address issues from beta feedback |
| 4.11 | Production deployment | Launch to production |

**Phase 4 Exit Criteria:**
- [ ] App works fully offline (except Strava import)
- [ ] App installable as PWA on desktop and mobile
- [ ] Beta testers complete core workflows successfully
- [ ] Critical/high-priority bugs resolved
- [ ] Production environment stable

---

## 7. Dependencies & Risks

### External Dependencies

| Dependency | Type | Mitigation |
|------------|------|------------|
| fit-file-parser (npm) | Library | Evaluate alternatives (garmin-fit-sdk); maintain fork if needed |
| Dexie.js | IndexedDB wrapper | Well-maintained; fallback to raw IndexedDB if needed |
| Leaflet / OpenStreetMap | Mapping | Self-host tiles if rate limits hit |
| Strava API | Activity import | Handle rate limits gracefully; cache responses |
| Workbox | PWA/Service Worker | Google-maintained; stable |

### Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| FIT format inconsistencies across brands | Medium | High | Comprehensive test suite with files from all brands; graceful fallbacks |
| IndexedDB storage limits | Low | Medium | Monitor usage; warn users approaching limits; offer export |
| Performance issues with large datasets | Medium | High | Web Workers for heavy computation; pagination; lazy loading |
| Map tile licensing issues | Low | Medium | Use OpenStreetMap (open license); avoid Mapbox for V1 |
| Prediction model inaccuracy | Medium | Medium | Start with proven Riegel formula; iterate with real data |
| Corrupted/invalid FIT files | High | Low | Robust validation; clear error messages; skip invalid files |
| Strava API rate limits | Medium | Medium | Implement backoff; cache aggressively; batch requests |
| Strava OAuth complexity | Medium | Low | Use PKCE flow; consider minimal serverless proxy if needed |
| Browser compatibility | Low | Medium | Target modern browsers; progressive enhancement |

---

## 8. Testing Strategy

### Testing Pyramid

| Level | Coverage | Tools |
|-------|----------|-------|
| **Unit Tests** | 80%+ code coverage | Vitest, React Testing Library |
| **Integration Tests** | IndexedDB operations, service layer | fake-indexeddb, Vitest |
| **E2E Tests** | Critical user flows | Playwright or Cypress |
| **PWA Tests** | Offline functionality, install | Lighthouse, manual testing |
| **Manual QA** | Exploratory testing | Beta testers |

### Test Data Requirements

| Type | Source |
|------|--------|
| Sample FIT files | Collected from Garmin, COROS, Suunto devices |
| Edge case files | Corrupted, empty, missing GPS, very large |
| Synthetic data | Generated for load testing |

### Key Test Scenarios

1. **FIT Parsing**
   - Valid files from each watch brand
   - Corrupted/truncated files
   - Files missing GPS data
   - Very large files (multi-day activities)

2. **Heatmap**
   - Empty dataset (no activities)
   - Single activity
   - 10,000+ activities
   - Filtering combinations

3. **Predictions (Running Only)**
   - Insufficient data (< 5 runs)
   - Only short runs
   - No running activities (only cycling/swimming)
   - Historical accuracy validation

4. **Strava Import**
   - OAuth flow completion
   - Rate limit handling
   - Large activity history (1000+ activities)
   - Duplicate detection (FIT + Strava overlap)

5. **PWA / Offline**
   - Full offline functionality
   - Service worker caching
   - Install prompt behavior
   - Data persistence across sessions

---

## 9. Analytics & Success Metrics

### Product Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Upload Success Rate | ≥ 98% | (Successful parses / Total uploads) × 100 |
| Heatmap Usage | ≥ 70% MAU | % of monthly active users who view heatmap |
| Prediction Accuracy | ±5–10% | Compare predictions to reported race times |
| User Retention (Week 1) | ≥ 40% | Users returning within 7 days of signup |
| Deep Engagement | ≥ 30% | % of users uploading 20+ activities |

### Technical Metrics

| Metric | Target | Alerting Threshold |
|--------|--------|-------------------|
| FIT Parse Time (p95) | < 5s | > 10s |
| Heatmap Render Time | < 3s | > 5s |
| IndexedDB Write Time | < 1s | > 3s |
| PWA Lighthouse Score | > 90 | < 80 |
| JS Bundle Size | < 500KB gzipped | > 750KB |

### Analytics Implementation

- **Event tracking:** PostHog (privacy-friendly, can self-host) or Plausible
- **Error monitoring:** Sentry (client-side)
- **Performance monitoring:** Lighthouse CI, Web Vitals

*Note: Analytics are opt-in to respect local-first privacy principles*

---

## 10. Rollout & Release Plan

### Environments

| Environment | Purpose | URL Pattern |
|-------------|---------|-------------|
| Development | Local dev | localhost:5173 (Vite default) |
| Staging | Pre-prod testing | staging.faaa.app |
| Production | Live users | app.faaa.app |

*Note: Since V1 is a static PWA, hosting is simplified—no backend servers required*

### Rollout Phases

| Phase | Audience | Duration | Goal |
|-------|----------|----------|------|
| **Alpha** | Internal team (5–10) | 2 weeks | Validate core functionality |
| **Closed Beta** | Invited users (50–100) | 4 weeks | Gather feedback, find bugs |
| **Open Beta** | Public signup | 4 weeks | Scale testing, iterate on UX |
| **General Availability** | Everyone | Ongoing | Full launch |

### Feature Flags

Use simple feature flags (localStorage-based or build-time) to control rollout:
- `enable_heatmap`: Toggle heatmap feature
- `enable_predictions`: Toggle race predictions
- `enable_strava`: Toggle Strava import feature

### Rollback Plan

1. All deployments tagged in git
2. One-click rollback via CI/CD pipeline (Vercel/Netlify instant rollback)
3. Feature flags for instant disable without deploy
4. IndexedDB schema versioning for data migrations

---

## 11. Open Questions

All open questions have been resolved:

| # | Question | Decision | Status |
|---|----------|----------|--------|
| 1 | Should we support GPX files in addition to FIT? | **No** - FIT only for V1 | ✅ Resolved |
| 2 | Do we need user accounts, or can this be fully local/anonymous? | **Local-first** with IndexedDB; architecture ready for Postgres in V2 | ✅ Resolved |
| 3 | What's the acceptable file size limit for uploads? | **No limit** - browser handles it | ✅ Resolved |
| 4 | Should predictions include cycling/swimming, or running only? | **Running only** - proven models | ✅ Resolved |
| 5 | Do we need offline/PWA support for V1? | **Yes** - full PWA with offline support | ✅ Resolved |
| 6 | What's our hosting budget and preferred cloud provider? | **Defer** - decide based on needs (static hosting for V1) | ✅ Resolved |
| 7 | Should we include Strava import via API (with user auth) in V1? | **Yes** - include Strava OAuth import | ✅ Resolved |

---

## 12. Next Steps / Approval

### Immediate Next Steps

1. **Review & approve this plan** – Stakeholders confirm scope and approach
2. ~~**Resolve open questions**~~ – ✅ All questions resolved
3. **Set up project infrastructure** – Git repo, CI/CD, project board
4. **Create detailed task tickets** – Break phases into actionable items
5. **Begin Phase 1** – React + Vite scaffolding, IndexedDB setup, FIT parser integration

### Approval Checklist

| Approver | Role | Status |
|----------|------|--------|
| [ ] | Product Owner | Pending |
| [ ] | Engineering Lead | Pending |
| [ ] | UX Lead | Pending |
| [ ] | Stakeholder | Pending |

---

**Document Version:** 1.1
**Created:** December 2024
**Last Updated:** December 2024

### Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | Dec 2024 | Initial plan |
| 1.1 | Dec 2024 | Resolved all open questions; updated architecture to local-first PWA with IndexedDB; added Strava import; updated tech stack |

---

*Ready for review and approval. Please provide feedback or approve to proceed with implementation.*
