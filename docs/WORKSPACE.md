# Repository and Task Workflow Setup — FoodCoop KZ

**Version:** v1.0 draft, 2026-12-15 · **Competition track:** B — Engineering Governance & Zero-Defect (recommended; confirm with the lecturer whether tracks are mandatory)

The team already works with branches, pull requests and numbered task IDs (`DIP-N`).

**Status of this document (2026-12-15).** Course work lives in a **new repository** (https://github.com/Zharrrkynn/food-coop-capstone); the diploma repository (https://github.com/Karakat177/food-coop-diploma) stays unchanged and serves as the baseline. Everything described as "current" exists now. Everything marked **(planned)** is a proposal that has not been applied and will be applied only if the lecturer requires it or the team decides to. Task IDs `DIP-1`…`DIP-17` (all completed) already appear in branches and commits; only the backlog for the course iteration (Step 3) is new, and it is kept as the table below.


## Current status (checked 2026-12-15)

| Item | State |
|---|---|
| Repository `Zharrrkynn/food-coop-capstone` | Created (public); documents uploaded in the first commit |
| Task backlog | Done: 25 GitHub issues (#1–#25) with labels for priority, CLO and owner |
| Branch protection on `main` | Done: ruleset `protect-main` (pull request required with 1 approval; deletion and force push blocked) |
| Project board (To Do / In Progress / Review / Done) | In progress: GitHub Project created and filled from the issues |
| Pull request with review | Pending: first pull request waits for a teammate's review |
| Collaborators | Ibraim and Akbota to be added in Settings → Collaborators |
| Contribution log | Starts with the first completed tasks |



## Step 1 — Repository structure and branching rules

**Layout of the diploma repository (baseline `914ac60`, not modified)**: `README.md`, `.mailmap`, `.gitignore`, `docs/01…11`, `docs/prototype/`, `diagrams/source`, `diagrams/export`, `src/main/java`, `src/test/java`, `config/`.

**Layout of the Capstone repository** — at creation it holds `README.md`, `.gitignore` and `docs/` with the six documents; the rest is added during Weeks 1–2:

```
docs/CHARTER.md  docs/MVP.md  docs/PRIOR_WORK.md  docs/WORKSPACE.md  docs/RACI.md  docs/ai-log.md
docs/adr/                 architecture decision records (ADR-001 …)
backend/ (or src/)        Spring Boot application
mobile/                   Flutter application
portal/                   React web portal (Should)
config/.env.example       placeholders only, no secrets
.github/workflows/ci.yml  build, tests, coverage
.github/pull_request_template.md
.github/ISSUE_TEMPLATE/
docker-compose.yml
```

Decide once whether backend code stays in `src/` (current) or moves to `backend/`, then record it in ADR-001.

| Rule | Setting (current: branch, commit and PR conventions in README; protection settings not verified; the rest is **planned**) |
|---|---|
| `main` is protected | Pull request required; ≥1 approval from another team member; status check "CI" must pass; no force push; no direct push, including admins |
| Branch name | `DIP-N-short-name` (as today) |
| Commit message | `DIP-N: imperative summary` (as today); PR title also starts with `DIP-N:` |
| PR template | Linked ticket, what changed, how it was tested, requirement IDs, checklist (tests added, docs updated, no secrets, AI use noted) |
| Review | Author never merges own PR without approval; reviewer checks tests and ticket acceptance criteria |
| Releases | Tag `capstone-baseline` on `914ac60`; later `mtr-week5`, `pa3-week6`, `etr-week10` |
| Secrets | Never in repo; `.env.example` has placeholders; `.gitignore` covers Java, Flutter, React, `.env` |

## Step 2 — Task workflow

Every task has an ID `DIP-N`, an assignee, an expected result, acceptance criteria and a due date (current convention, see README). The workflow for the course iteration:

| State | Meaning |
|---|---|
| To Do (MVP) | Task is in the backlog table below, not started |
| In Progress | One or two tasks per person at a time (WIP limit) |
| Review / QA | Pull request is open; a second member reviews and tests |
| Done | Acceptance criteria met, PR merged, tests pass |

Fields per task: assignee, priority (P1/P2), CLO tag (CLO1/CLO3/CLO4/CLO5/CLO6), MVP ID, requirement IDs, due date. The tool used to track states is the team's choice; no tool change is required.

## Step 3 — Populated backlog (tickets DIP-18 onward)

Each ticket must contain: expected result, acceptance criteria, assignee, due date, CLO tag, MVP ID. Commits and PRs reference the ID, for example `DIP-26: Add share calculator (#12)`.

| Ticket | Summary | Owner | CLO | MVP | Week | Acceptance criteria (short) |
|---|---|---|---|---|---|---|
| DIP-18 | Approve Charter and MVP by PR | Ibraim | CLO1 | — | 1 | Merged with 1 approval; lecturer comment recorded |
| DIP-19 *(optional)* | Tag `capstone-baseline` on `914ac60`; fix README tag link | Ibraim | CLO3 | — | 1 | Tag visible on GitHub; README link works |
| DIP-20 *(optional)* | Branch protection, PR and issue templates | Ibraim | CLO3 | — | 1 | Direct push to `main` is rejected (screenshot) |
| DIP-21 *(optional)* | Track states, WIP limit and fields from Step 2 in the team's task tool | Ibraim | CLO3 | — | 1 | States and fields visible; screenshot |
| DIP-22 | Close SF-07: `.gitignore` + `config/.env.example` | Ibraim | CLO3 | MVP-10 | 1 | Files merged; no real secrets |
| DIP-23 | Close SF-08, SF-02, SF-04 (names, risks to adoption, actor naming in image) | Zharkynay, Akbota | CLO1 | — | 2 | Rows marked Closed with merge hash |
| DIP-24 | Spring Boot skeleton, Gradle, Docker Compose with PostGIS, Flyway | Zharkynay | CLO5 | MVP-01 | 2 | `docker compose up` runs; health endpoint 200 |
| DIP-25 | CI workflow: build, tests, coverage report | Zharkynay | CLO5 | MVP-01 | 2 | Pipeline runs on PR; badge in README |
| DIP-26 | Share Calculator with tests T1–T7 (one subtask per test) | Zharkynay (+Ibraim pairing on tests) | CLO5 | MVP-02 | 4 | Tests pass; coverage ≥80% of module |
| DIP-27 | Auth: phone + one-time code (dev stub), JWT, district/building | Akbota | CLO5 | MVP-07 | 4 | Protected endpoint 401 without token; lockout test |
| DIP-28 | Catalogue API and seed data | Akbota | CLO5 | MVP-03 | 4 | ≥10 seed products; search by category |
| DIP-29 | Pools API: create, join, nearby list | Zharkynay | CLO5 | MVP-04 | 5 | Join above remaining quantity refused |
| DIP-30 | PaymentProvider adapter, Kaspi sandbox/stub, idempotent webhook | Zharkynay | CLO5 | MVP-05 | 5 | Same webhook twice → one payment |
| DIP-31 | Pool lifecycle (Quartz): close, cancel+refund, combined order | Zharkynay, Akbota | CLO5 | MVP-06 | 6 | T3 passes; restart-safe job |
| DIP-32 | Flutter project, registration and role screens | Ibraim | CLO5 | MVP-08 | 4 | App runs on emulator; screen 01 implemented |
| DIP-33 | Flutter pool list, details, join, payment QR | Ibraim | CLO5 | MVP-08 | 5–7 | Screens 02–03 + QR work against the API |
| DIP-34 | Five additional interviews (SF-01) and notes in `docs/02` | Akbota | CLO1 | MVP-09 | 3 | 2 families, 1 supplier, 1 retailer, 1 OSI/KSK; no personal data stored |
| DIP-35 | Savings protocol and 3 fixed baskets (SF-03) | Akbota | CLO6 | MVP-09 | 3 | Protocol merged before first measurement |
| DIP-36 | Integration test: create pool → 3 joins → QR → close → order | Akbota | CLO5 | MVP-09 | 6 | Passes in CI |
| DIP-37 | README setup/run/test; clean-environment check | Ibraim | CLO5 | MVP-10 | 9 | Teammate reproduces setup from README only |
| DIP-38 | Quantitative and financial risk register, effort estimate, sprint plan | Ibraim | CLO3 | — | 3–4 | Probability × cost per risk; owner and response |
| DIP-39 … DIP-43 | Should items: food-sharing backend (MVP-11), reservation screen (MVP-12), social status (MVP-13), supplier portal (MVP-14), localisation (MVP-15) | see [MVP.md](MVP.md) | CLO5 | MVP-11…15 | 7–9 | Created now with `Priority P2`; started only when Must items are on track |

## Step 4 — Checkpoints

| When | Check | Who |
|---|---|---|
| End of Week 1 | Charter/MVP merged; branch protection screenshot; baseline tag exists | Ibraim |
| Mid-sprint (each Wednesday) | `PRIOR_WORK.md` still accurate; blockers in In Progress cleared; WIP limits respected | All, led by Ibraim |
| Week 5 (MTR) | Every PR since baseline references a ticket; no direct pushes (`git log --first-parent main`) | Zharkynay reviews, Ibraim records |
| Week 10 (ETR) | Contribution log complete; peer audit of traceability Charter → ticket → PR → commit | All |

## Track B self-audit checklist

- [ ] Branch protection screenshot attached (no direct pushes, 1 approval, CI required)
- [ ] 100% of PRs after `914ac60` link a `DIP-N` ticket; every ticket links its PR
- [ ] WIP limits followed (visible in the task list)
- [ ] PR template used in all PRs
- [ ] QA checklist run before each merge (tests, docs, secrets)
- [ ] Peer audit done by a teammate other than the PR author

## Known gaps to verify manually

The team must check these in GitHub settings; they could not be verified from the repository history alone: whether `main` is already protected, whether PRs were approved by a second member, and who can bypass protection. Two early commits (`7500d62`, `ae2ff41`) went to `main` before the PR workflow started and are part of the baseline.
