# Project Charter — FoodCoop KZ

| | |
|---|---|
| **Course** | CP 2026 Capstone Project (CLO1, CLO3) |
| **Project** | Information System for Optimizing Collective Food Purchasing and Redistribution (FoodCoop KZ) |
| **Group** | SE-2428 |
| **Team** | Ibraim Karakat (representative), Zharkynay Mernibek, Akbota Ospanali |
| **Supervisor** | Alibek Orynbek |
| **Repository (course work)** | https://github.com/Zharrrkynn/food-coop-capstone |
| **Baseline repository (diploma, unchanged)** | https://github.com/Karakat177/food-coop-diploma — commit `914ac60` |
| **Version / date** | v1.0 (draft for team approval) / 2026-12-15 |
| **Related files** | [MVP.md](MVP.md) · [PRIOR_WORK.md](PRIOR_WORK.md) · [WORKSPACE.md](WORKSPACE.md) · [RACI.md](RACI.md) |

This charter covers the **Capstone course iteration** (10 weeks) of the approved graduation project. Paths such as `docs/01-proposal.md` refer to the diploma repository; the full diploma scope is described there; this charter fixes the part that will be built, tested and evaluated during the course.

---

## 1. Problem statement

Food takes about 57% of household spending in Kazakhstan (BNS, 2025) against 10–15% in developed countries, and prices of socially significant food products keep rising. Wholesalers and farmers sell cheaper, but their minimum orders (a 50 kg bag of flour, a case of oil) are too large for one low-income or large family to pay for and store. Neighbours who try to buy together organise it manually in messenger groups, with prepayment to one person and disputes over shares. At the same time retailers write off edible food close to its expiry date because there is no convenient redistribution channel.

**Evidence available now:** national statistics and 16 literature sources (`docs/02`, `docs/03`); 5 existing systems compared (`docs/04`); 3 exploratory interviews with urban households (`docs/02`). All three would use the app; two already buy in bulk. **Known weakness:** the sample is small and outside the target group, and suppliers, retailers and building representatives were not interviewed (supervisor point SF-01, still open).

## 2. Stakeholders

| Stakeholder | Interest | Influence | Engagement strategy |
|---|---|---|---|
| Lecturer / supervisor (Alibek Orynbek) | Checks CLO1/CLO3 evidence, scope realism, progress | High | Weekly consultation and demo; PR-based review of charter and MVP |
| Team members (Ibraim, Zharkynay, Akbota) | Deliver the project, each with own accountable deliverables | High | Daily sync in chat; task list as single source of truth; RACI in [RACI.md](RACI.md) |
| Families (large, low-income, TSA recipients) | Buy staple food below retail price without a large upfront payment | Medium | 2 interviews (SF-01); usability test with 5–8 users |
| Pool organiser (building representative, OSI/KSK, active resident) | Collect orders and payments without manual work | Medium | 1 interview (SF-01); organiser flow in the prototype |
| Supplier (farmer, wholesaler) | Sell one large batch as a single order; get paid reliably | Medium | 1 interview (SF-01): minimum orders, delivery to one point |
| Retailer / bakery | Sell near-expiry food instead of writing it off | Low–Medium | 1 interview (SF-01) |
| Platform administrator | Moderate suppliers, verify social status | Low | Covered by requirements; not prioritised in the MVP |
| External services: Kaspi QR, 2GIS, Firebase | Provide payment, maps, notifications | Dependency | Adapter pattern; sandbox/stub if access is unavailable |

## 3. Objectives

**Academic objectives**
- **CLO1.** Define problem, objectives, scope, constraints and measurable success criteria; agree a realistic MVP for 150 hours per student.
- **CLO3.** Set up version control and a task workflow, record the prior-work baseline, assign individual responsibilities with verifiable evidence.
- Prepare the ground for CLO4–CLO6 (requirements, tested secure implementation, evaluation) in later weeks.

**Product objectives** (from the diploma proposal, `docs/01-proposal.md` §1.4)
- **O1.** Reduce the cost of a socially significant food basket for pool participants by at least 15% against the average district retail price.
- **O2.** A new user creates or joins a pool in no more than 3 minutes.
- **O3.** 100% correct share and total calculations in all test scenarios.
- **O4.** Bilingual interface (Kazakh and Russian) for all implemented screens. *Note:* in the MVP this is a Should item (MVP-15). The core purchase scenario is built first; localisation is applied to the screens implemented by Week 9. If time runs out, O4 is reported as a limitation, not as a failed Must item.


## 4. Scope

**In scope for the course iteration** (details and Definition of Done in [MVP.md](MVP.md))
- Backend (Java 21, Spring Boot 3, PostgreSQL + PostGIS): authentication, supplier catalogue, purchase pools, exact share calculation, payments through an adapter (Kaspi sandbox or stub), pool closing/cancellation with refunds, combined supplier order.
- Mobile app (Flutter): registration, pool list, pool details, join, payment QR.
- CI, tests, Docker Compose deployment, reproducible setup, evaluation against O1–O4.
- *Should-have if time allows:* food-sharing module, social status and discount, minimal supplier portal, Kazakh/Russian localisation.

**Out of scope for the course iteration**
- In-house delivery and warehousing; live eGov/TSA integration; real payment processing; alcohol, tobacco and medicines; multi-city launch (as in the diploma proposal).
- Deferred to later diploma stages: demand forecast, auto-grouping of pools, supplier/organiser ratings, home delivery, full web portal, 2GIS map, push notifications (see "Won't / Could" in [MVP.md](MVP.md)).

**Constraints and assumptions**
- 10 weeks, about 100 h independent study + 50 h contact per student, team of 3.
- Payments are sandbox only; if Kaspi sandbox access is not available, a local stub behind the same `PaymentProvider` interface is used.
- Assumption to confirm: all team members are comfortable with Java; Flutter is new to the team (risk R7 in `docs/10`).

## 5. Success criteria (measurable)

| ID | Criterion | How it is measured | Evidence | When |
|---|---|---|---|---|
| SC-1 | Charter and MVP approved | Merged by PR with approval from ≥1 other team member; accepted by the lecturer with 0 unresolved scope comments | Merged PR, lecturer comment in LMS | Week 1 |
| SC-2 | Workspace ready | Capstone repository created for the course (diploma repository stays unchanged as baseline); the course backlog has ≥20 tasks with acceptance criteria; each member has ≥1 merged PR linked to a task ID | Backlog in `WORKSPACE.md`, PR list | End of Week 2 |
| SC-3 | Traceability | 100% of PRs merged after the baseline reference a `DIP-N` ticket; 0 direct pushes to `main` after the baseline | `git log --merges`, PR list | Continuous; checked Week 5 and 10 |
| SC-4 | Baseline verifiable | `PRIOR_WORK.md` names baseline commit `914ac60`, date and inventory; `git diff 914ac60..HEAD` shows only course work | Commit hash (a tag `capstone-baseline` is optional) | Week 1 |
| SC-5 | Share calculation correct (O3) | Unit tests T1–T7 pass (7 of 7); line coverage of the share allocation module ≥80%; sum of shares equals supplier total with 0 ₸ difference | CI report | Week 6 |
| SC-6 | Core flow works end-to-end | Integration scenario "create pool → 3 families join → sandbox QR → pool closes → supplier order created" passes in CI | CI run, demo at MTR (Week 5: partial) and ETR | Week 6–10 |
| SC-7 | Reproducible release | Clean machine: `docker compose up` starts backend and database following README only; tagged release | README, tag, clean-environment check | Week 9 |
| SC-8 | Usability (O2) | Timed test with 5–8 target users: ≥80% create/join a pool in ≤3 minutes; SUS ≥68 | Test log, questionnaire results | Week 8 |
| SC-9 | Savings (O1) | Savings ≥15% on 3 fixed baskets, measured with the protocol agreed before measurement (SF-03) | Filled table `docs/09` §9.4 | Week 8 |

## 6. Top risks at kickoff

Full register: `docs/10-project-management-risks.md`. Risks that matter most for this iteration:

| Risk | Why it matters now | Response |
|---|---|---|
| Scope too large for 150 h per student | The diploma scope has 38 functional requirements; implementation has not started | Strict MVP ([MVP.md](MVP.md)); Should/Could items dropped before Must items; scope freeze after MTR |
| Late start of implementation | `src/` is empty; no commits since 2026-10-24 | Week 2 vertical slice (login → list pools); share calculator test-first |
| Reuse of already assessed pre-defence material | Syllabus: only work done during the course is assessed; reuse needs consent | Document baseline; ask lecturer; produce new/extended artefacts (see [PRIOR_WORK.md](PRIOR_WORK.md) §6) |
| Flutter and Kaspi sandbox unknowns | New technology; sandbox access not guaranteed | Spike in Week 2; stub provider behind the adapter |
| Uneven contribution | Course grades individual understanding | Task ownership, RACI, backup owners, contribution log |

## 7. Approval

| Name | Role | Date | Approval (PR review / signature) |
|---|---|---|---|
| Ibraim Karakat | Team representative | | |
| Zharkynay Mernibek | Team member | | |
| Akbota Ospanali | Team member | | |
| Alibek Orynbek | Lecturer / supervisor | | |

*AI use: see [ai-log.md](ai-log.md).*
