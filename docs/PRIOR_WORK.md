# Prior-Work Snapshot — FoodCoop KZ

Purpose: fix what existed **before** the Capstone iteration, so that only work done during the course is assessed. All paths like `docs/02-…` and all commit hashes below refer to the **diploma repository**, which is not modified by the course work.

## 1. Snapshot

| Item | Value |
|---|---|
| Snapshot date | 2026-12-15 (confirm against the official course start date) |
| Baseline repository (diploma, unchanged) | https://github.com/Karakat177/food-coop-diploma |
| Repository for course work | https://github.com/Zharrrkynn/food-coop-capstone — contains only work done during the course |
| Baseline branch | `main` |
| **Baseline commit** | **`914ac60`** — "Merge pull request #14 from Karakat177/DIP-3-readme-update" (2026-10-24) |
| Previous submitted version | tag `pre-defense-1` → commit `2e25f1c` (2026-10-24). Only `README.md` changed between this tag and the baseline |
| Total commits at baseline | 40 (Zharkynay Mernibek 17, Ibraim Karakat 15, Akbota Ospanali 8; identities unified by `.mailmap`) |
| Last activity | 2026-10-24 — no commits since |
| Task IDs | `DIP-1`…`DIP-17`, all completed; used in branch names and commit messages |

**Note on tag names.** The submitted PDF and `README.md` refer to tag `prob-period-1`, but the repository has only the tag `pre-defense-1`. The commit hash above is the reliable reference. Optional (ticket DIP-19): create tag `capstone-baseline` on `914ac60` and fix the README link. The diploma repository is not modified by this submission.

**How a reviewer verifies the baseline**

```bash
git clone https://github.com/Karakat177/food-coop-diploma.git
cd food-coop-diploma
git show 914ac60 --stat                 # baseline commit
git ls-tree -r --name-only 914ac60      # files that existed before the course
git log 914ac60..HEAD --oneline         # course work only
git diff --stat 914ac60..HEAD           # what changed during the course
```

## 2. What existed before the course (inventory)

| Area | Path | State at baseline | Treatment in the course |
|---|---|---|---|
| Proposal | `docs/01-proposal.md` | Complete: problem, users, 4 measurable objectives, scope | Baseline; charter refines scope for 10 weeks |
| Evidence of relevance | `docs/02-evidence-of-relevance.md` | 3 exploratory interviews (n=3, outside target group), 11 statistical indicators | Extend with 5 interviews (SF-01) — new work |
| Literature review | `docs/03-literature-review.md` | 16 sources (12 scientific), analysis table, research gap | Baseline for PA1; update only where new evidence is added |
| Existing systems | `docs/04-existing-systems-comparison.md` | 5 systems, 9 criteria, scores | Baseline for PA1 |
| Technology comparison | `docs/05-technology-comparison.md` | 6 weighted decisions, stack chosen (Java/Spring Boot, PostgreSQL+PostGIS, Flutter, React, Quartz, Kaspi adapter) | Baseline; convert into ADRs and justify any change |
| Requirements | `docs/06-requirements.md` | 38 functional (22 Must) and 13 non-functional (7 Must), traceability to use cases and tests | Baseline; MVP picks a subset; add backlog and acceptance-test links |
| Architecture | `docs/07-architecture.md`, `diagrams/` | Context, use cases, component, data model (drafts, v0.3); sources and exports | Baseline; add sequence diagrams for scenarios A and B, C4 views |
| UX prototype | `docs/08-prototype.md`, `docs/prototype/` | 5 mobile mockups (scenarios 1–3); organiser/forecast scenario and web portal not prototyped | Baseline for Flutter work |
| Verification plan | `docs/09-verification-plan.md` | Tests T1–T7, usability test, questionnaire; §9.4 savings table empty | Implement tests; write measurement protocol (SF-03) |
| Project management | `docs/10-project-management-risks.md` | 8 risks (qualitative: likelihood/impact), milestones M1–M8, responsibilities | Add quantitative and financial risk assessment, effort estimate, sprint plan — new work |
| Supervisor feedback | `docs/11-supervisor-feedback.md` | 8 development points SF-01…SF-08, follow-up review planned 2026-10-31 | Close points via PRs |
| README | `README.md` | Aligned with proposal, stack, team, way of working | Add setup/run/test instructions |

## 3. What did **not** exist at baseline

- No source code: `src/main/java/` and `src/test/java/` contain only `.gitkeep`; `config/` contains only `.gitkeep`.
- No automated tests, no CI pipeline (no `.github/workflows`), no Docker Compose file.
- No `.env.example`; `.gitignore` is a stock Java template (does not cover Flutter/React).
- No backlog for implementation milestones M6–M8 (task IDs exist only for DIP-1…DIP-17, all completed).
- No quantitative or financial risk analysis; no effort estimate; no sprint plan.
- No Flutter or React project, no database schema migration.

## 4. Status of supervisor points at baseline

Checked against the repository on 2026-12-15. No closing commit exists after the review of 2026-10-21 except where noted.

| ID | Point | Status at baseline | Evidence |
|---|---|---|---|
| SF-01 | Add 5 interviews with target group, suppliers, retailers, OSI/KSK | Open | `docs/02` still has n=3 |
| SF-02 | "Risks to adoption" subsection for near-expiry food and home delivery | Open: risk R2 exists in `docs/10`, but the subsection it refers to is missing in `docs/02` | grep "Risks to adoption" finds only `docs/10` and `docs/11` |
| SF-03 | Savings measurement protocol | Open | `docs/09` §9.4 is an empty table |
| SF-04 | Unify actor names (Family vs Member) | Mostly done in text and diagram sources; prototype image 01 still shows "Member" | grep over docs and diagrams |
| SF-05 | Fix prototype image paths, reference 5 screens | Done | commit `980a8d4` |
| SF-06 | Start implementation test-first with share allocation | Open | `src/` empty |
| SF-07 | Extend `.gitignore`, add `config/.env.example` | Open | `config/` has only `.gitkeep` |
| SF-08 | Replace author numbers with names in `docs/05–07` | Open | "Student B (241755)" and "241685" remain in `docs/07` |

## 5. Starting risks at kickoff

1. **Time:** about 7 weeks passed since the last commit; the full backend, mobile app and tests remain.
2. **Skills:** Flutter is new to the team; Java/Spring Modulith needs a quick vertical slice to prove the setup.
3. **Evidence gap:** requirements rest partly on assumptions (3 interviews, none from suppliers or target families).
4. **External dependency:** Kaspi sandbox access for students is unconfirmed; fallback is a stub provider.
5. **Process:** the workflow has no explicit Review state; author identities in `docs/05–07` are numbers, not names (SF-08).

## 6. Rules for separating old and new work

- Everything in the diploma repository at or before `914ac60` is **baseline**. Course work is assessed from commits in the Capstone repository, linked to task IDs `DIP-18` and above.
- The pre-defence documents were already assessed in the diploma (probationary period 1). The syllabus requires consent for reusing assessed material. **Action:** the team asks the lecturer (Alibek Orynbek) in Week 1 which parts of `docs/01–10` may serve as the PA1/PA2 baseline, and records the answer here: `Answer: ____ (date)`.
- For PA1/PA2 the team delivers new or extended content: 5 additional interviews, updated comparison where evidence changed, ADRs, quantitative and financial risk register, effort estimate, sprint plan, standards applicability check.

## 6a. Existing research assets that can be reused as sources

- 16 references in `docs/03` with DOIs; 5 systems in `docs/04`; statistics table in `docs/02` §2.2.
- Open question list for suppliers, retailers and OSI/KSK in `docs/06` §7.2 — direct input for the 5 new interviews.
