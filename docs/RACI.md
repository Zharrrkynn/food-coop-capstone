# Individual Responsibilities (RACI / Ownership) — FoodCoop KZ

**Version:** v1.0 draft, 2026-12-15 · Status: **proposal — each member must confirm or change their row before approval**

## 1. Why the roles change

In the pre-defence the roles were Analyst (Akbota), Architect / backend lead (Zharkynay) and UX designer / project manager (Ibraim). In the Capstone course the main work is implementation, so every member now has a technical area, a governance duty and a backup.

## 2. Roles and key artefacts

| Member | Primary area | Key artefacts / tickets | Governance duty | Backup for | CLO |
|---|---|---|---|---|---|
| **Ibraim Karakat** (representative) | Project management, Flutter mobile app, documentation and release | `CHARTER.md`, `MVP.md`, `WORKSPACE.md`; DIP-18…22, DIP-32, DIP-33, DIP-37, DIP-38; MVP-08, MVP-10, MVP-12, MVP-15 | Owns the task list and repository settings; records contribution log; prepares tags and submission package | Akbota (tests, evaluation) | CLO1, CLO3, CLO5 |
| **Zharkynay Mernibek** | Backend lead: pools, share calculator, payments adapter, lifecycle jobs, CI | DIP-24…26, DIP-29…31; MVP-01, 02, 04, 05, 06; ADRs | Final code review on backend PRs; architecture decisions (ADR) | Ibraim (Flutter ↔ API contract, CI) | CLO3, CLO4, CLO5 |
| **Akbota Ospanali** | Backend (auth, catalogue, food-sharing), tests and evaluation, research evidence | DIP-27, DIP-28, DIP-34…36; MVP-03, 07, 09, 11, 13; `docs/02`, `docs/09` | Owns `PRIOR_WORK.md`, evidence quality, test reports and AI log checks | Zharkynay (backend modules) | CLO1, CLO5, CLO6 |

SF-06 asks the share allocation module to be done test-first by Zharkynay and Ibraim; Ibraim pairs on tests T4–T6 in DIP-26.

## 3. RACI matrix (R = does the work, A = accountable, C = consulted, I = informed)

| Deliverable | Ibraim | Zharkynay | Akbota | Lecturer |
|---|---|---|---|---|
| Project Charter and Agreed MVP | **A/R** | C | C | I (approves) |
| Prior-Work Snapshot | C | C | **A/R** | I |
| Repository, branch rules, CI | R | **A/R (CI)** | C | I |
| Task list and backlog | **A/R** | C | C | I |
| Backend: pools, share calculator, payments | C | **A/R** | R (lifecycle part) | I |
| Backend: auth, catalogue, food-sharing | I | C | **A/R** | I |
| Flutter mobile app | **A/R** | C (API contract) | C | I |
| Tests, integration test, evaluation (savings, usability) | R (usability sessions) | C | **A/R** | I |
| Interviews (SF-01) | C | I | **A/R** | I |
| Risk register, effort estimate, sprint plan | **A/R** | C | C | I |
| Documentation, README, release package | **A/R** | C | C | I |
| Contribution log and AI log | **A** (collects) | R (own entries) | R (own entries) | I |

## 4. Continuity rule (if someone is unavailable)

1. The absent person's tickets move to **their backup** within 24 hours; the backup becomes assignee in the task list and writes a one-line note in the ticket.
2. Work in progress stays in its feature branch; the backup continues in the same branch, not a new one, to avoid duplicated work.
3. If the unavailability exceeds 48 hours, the team holds a 15-minute sync and applies the scope-drop order from [MVP.md](MVP.md) §4.
4. Contribution is still recorded per person, so a handoff does not hide who did what.

## 5. Contribution log

Kept in `docs/contribution-log.md` and updated weekly by each member: ticket IDs, PR links, short description, what they can explain in code. The number of commits alone is not evidence of contribution (syllabus). At baseline commit counts were Zharkynay 17, Ibraim 15, Akbota 8, but Akbota's work is mainly research documents, which commit counts do not show.

## 6. Confirmation

| Member | Confirms role and backup | Date |
|---|---|---|
| Ibraim Karakat | | |
| Zharkynay Mernibek | | |
| Akbota Ospanali | | |
