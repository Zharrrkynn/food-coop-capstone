# Agreed MVP — FoodCoop KZ (Capstone iteration)

**Version:** v1.0 draft, 2026-12-15 · **Charter:** [CHARTER.md](CHARTER.md) · **Requirements:** `docs/06-requirements.md` (IDs FR-xx / NFR-xx)

**Idea in one sentence:** a family opens the mobile app, joins a purchase pool for a wholesale product, pays its exact share by QR (sandbox), and when the pool is full and paid, the supplier receives one combined order.

The MVP is a **subset** of the diploma scope. It is sized for about 300 h of team independent study plus contact hours, with Should items as a buffer. Priorities follow MoSCoW as in `docs/06-requirements.md` §3.

## 1. MVP list

| ID | Feature | Priority | Requirements | Definition of Done | Owner | Target |
|---|---|---|---|---|---|---|
| MVP-01 | Project foundation: Spring Boot 3 skeleton, Gradle, PostgreSQL + PostGIS in Docker Compose, Flyway, CI (build, tests, coverage) | Must | NFR-11 | `docker compose up` starts backend and DB; CI runs on every PR and is green on `main` | Zharkynay | Week 2 |
| MVP-02 | Share Calculator: exact split by `BigDecimal`, rounding remainder to organiser | Must | FR-12, NFR-07 | Tests T1, T2, T4, T6 pass (T5 with MVP-13); shares sum to supplier total with 0 ₸ difference; coverage ≥80% for the module | Zharkynay | Week 4 |
| MVP-03 | Catalogue API with seed data: supplier product, wholesale price, minimum order quantity, category search, SSFP flag | Must | FR-06, FR-08 | Products created via REST and returned by search; OpenAPI page shows endpoints; seed script loads ≥10 products | Akbota | Week 4 |
| MVP-04 | Pools API: create pool, join with quantity, list pools near a district/point | Must | FR-09, FR-10 (list), FR-11 | Pool created with status COLLECTING; join refused above remaining quantity (T6); nearby list uses PostGIS radius | Zharkynay | Week 5 |
| MVP-05 | Payments: `PaymentProvider` interface, Kaspi sandbox or stub implementation, QR per share, idempotent webhook | Must | FR-17, FR-18, NFR-06 | Each participant gets a QR with amount = share; same callback sent twice changes status once (automated test) | Zharkynay | Week 5 |
| MVP-06 | Pool lifecycle: auto-close when target quantity is paid, cancel and refund at deadline (Quartz), one combined supplier order | Must | FR-13, FR-14, FR-19, FR-21 | Test T3 passes; order is created only for a closed pool with all shares paid; job survives application restart | Zharkynay, Akbota | Week 6 |
| MVP-07 | Authentication: phone login with one-time code (dev stub), JWT with expiry, district/building in profile | Must | FR-01 (simplified), FR-03, NFR-04 | Login returns JWT; 3 wrong codes block for 5 minutes; protected endpoints return 401 without token; real Firebase SMS is Could | Akbota | Week 4 |
| MVP-08 | Flutter app core flow: registration, pool list, pool details with share cost, join, payment QR | Must | FR-10, FR-11, FR-17; prototype scenarios 1–2 | On an emulator, a new user registers, joins a pool and sees the QR within 3 minutes; screens match `docs/prototype` | Ibraim | Week 5 demo, Week 7 final |
| MVP-09 | Tests and evaluation evidence: integration scenario A+B in CI, usability test, savings protocol and 3 fixed baskets, 5 additional interviews | Must | NFR-02, NFR-08, O1–O3; SF-01, SF-03 | Integration test passes in CI; protocol in `docs/09` §9.4 written before first measurement; interview notes in `docs/02` | Akbota | Weeks 3–8 |
| MVP-10 | Reproducible deployment and documentation: README setup/run/test, `config/.env.example`, tagged release | Must | CLO5 | A teammate follows README on a clean machine and gets a running system; no secrets in repo | Ibraim | Week 9 |
| MVP-11 | Food-sharing backend: retailer listing with photo, expiry date, storage conditions; reservation; automatic expiry | Should | FR-24, FR-25 | Listing without photo/expiry/storage rejected; T7 passes (reservation returns to stock after window) | Akbota | Week 7 |
| MVP-12 | Flutter reservation flow (near-expiry list, reserve, pick-up code) | Should | FR-25; prototype scenario 3 | Reservation visible in app; expired reservation disappears | Ibraim | Week 8 |
| MVP-13 | Social status and discount: application with document, administrator approval via API, discount in share calculation | Should | FR-04, FR-34, NFR-05 | T5 passes; documents downloadable only by Administrator (others get 403) | Akbota | Week 7 |
| MVP-14 | Minimal supplier web portal (React): list incoming combined orders, change status | Should | FR-28 | Supplier sees orders for own pools and sets Confirmed/Delivered | any | Week 8 |
| MVP-15 | Kazakh/Russian localisation of implemented Flutter screens | Should | NFR-01, O4 | 0 untranslated strings on implemented screens | Ibraim | Week 9 |
| MVP-16 | 2GIS map of pools and pick-up points, pick-up QR hand-over, tiered prices, savings display, supplier rating | Could | FR-10 (map), FR-23, FR-07, FR-35, FR-37 | Only if all Must items are Done | — | — |
| MVP-17 | Demand forecast, auto-grouping of pools, organiser rating, sales statistics, home delivery, push notifications via FCM, real SMS | Won't (this iteration) | FR-30, FR-16, FR-36, FR-29, FR-38, FR-13 (push part) | Deferred, see rationale below | — | Diploma later stages |
| MVP-18 | eGov/TSA integration, real payments, alcohol/tobacco/medicines, multi-city | Won't (out of project) | FR-05 | Out of scope in the diploma proposal | — | — |

> **Priority change to confirm with the supervisor.** In `docs/06-requirements.md` FR-04 (social status) is *Must*. In this course MVP it is *Should* (MVP-13) because it needs document storage, an administrator flow and a legal check (NFR-05) that do not belong to the core purchase scenario. If the supervisor requires it as Must, MVP-14 and MVP-15 are dropped first.

## 2. Why the rest is deferred

- **Core first.** The project promise is "pool → exact shares → payment → one order". Everything that does not make this scenario work or measurable is a later stage.
- **Notifications, map, ratings** improve comfort but are not needed to prove O1–O3; status changes are visible in the app instead of push.
- **Forecast** is a separate offline Python job that does not affect the purchase flow (AD-8 in `docs/07`).
- **Home delivery** contradicts the diploma scope (in-house delivery is out of scope); two of three respondents preferred it, so it is tracked as a risk (R2) and kept as an optional supplier service for later.
- **Risk of adding v2 features now:** the team has no code yet; each extra feature delays the first working end-to-end demo and the CI/test evidence that carry most of the points.

## 3. Demo scenario (what must work at MTR in Week 5)

1. Supplier product exists (seed data).
2. A user logs in with phone and a one-time code and chooses a district.
3. Organiser creates a pool (target 50 kg flour).
4. Two other users join with different quantities; each sees an exact share.
5. A sandbox payment callback marks shares as Paid; fill progress updates.
6. At full and paid, the pool closes and one supplier order is created (at least through API/Swagger at MTR; with the app by ETR).

## 4. Scope change rules

- Scope changes only by PR to this file, approved by two team members and noted in the PR description (which item moves, why, what is dropped instead).
- Scope freeze for Must items after MTR (Week 5); only dropping or splitting is allowed afterwards.
- Order of dropping when time runs out: MVP-15 → MVP-14 → MVP-12 → MVP-11 → MVP-13. Must items are never traded for Should items.
