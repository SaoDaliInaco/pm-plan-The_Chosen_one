# Cost management plan · Realtime Quiz

## 1. Cost categories and rates

Source of truth: `rates.csv`. Labour rates are notional (nobody is paid them); cash rates are real bills.

| Resource | Kind | Rate | Unit | Basis | Source |
|---|---|---:|---|---|---|
| Student developer (x4) | Labour | 5 | USD per hour | notional internal rate (same for all four) | course convention 2026-09 |
| Lecturer (PM) | Labour | 20 | USD per hour | notional internal rate | course convention 2026-09 |
| Linode Shared 4 GB VPS | Cash | 25 | USD per month | billed monthly (4 bills in the project) | linode.com pricing 2026-09-26 |
| Domain gicitc.com | Cash | 15 | USD per year | renewal each October | registrar invoice 2025-10 |
| Paid tools (icon set + load test credit) | Cash | 45 | USD one-off | sponsor approved | quote 2026-09-20 |
| TLS certificate (Let's Encrypt) | Cash | 0 | USD per year | free certificate | Lab-06 starter 2026-12-27 |
| VPS backups | Cash | 0 | USD per month | declined (list price 5 USD per month) | akamai.com/cloud/pricing/backups 2026-12-27 |

### Cost type matrix

| | Fixed | Variable |
|---|---|---|
| **Direct** | Domain: 15 USD/year<br>Paid tools: 45 USD one-off | Student hours: 576 h × 5 = 2,880 USD<br>Lecturer supervision: 28 h × 20 = 560 USD<br>VPS: 4 months × 25 = 100 USD |
| **Indirect** | Lab room<br>GitHub organisation<br>Lecturer's base salary | Campus Wi-Fi and electricity<br>Shared CI minutes |

Direct = exists only because of this project. Indirect = shared with other courses, so no amount is charged here (see exclusions). Variable = grows with hours or months used.

- **Sunk cost at the MVP checkpoint (week 7):** about 1,950 USD (about 1,900 USD of hours + 2 VPS bills × 25 = 50 USD). It is spent whether we continue or stop, so it must not affect the MVP decision; only the remaining cost and the value of the remaining scope count.
- **Opportunity cost of 576 student hours:** 2,880 USD of effort (576 h × 5 USD), which could have built the mobile client (a Could feature) instead. It should affect decisions: the chosen scope must be worth more than that alternative.

## 2. Units and accuracy

- Currency: USD, whole numbers. Hours: one decimal at most. Weeks: 1 to 14. Every total is a formula.
- Accuracy classes:

| Class | Range | Used for |
|---|---|---|
| ROM (rough order of magnitude) | −50 / +100 % | Lab-01 charter figure (about 3,000 USD); parametric check in Task 2 |
| Budgetary | −15 / +30 % | 3-year TCO and ROI in Task 5, because it forecasts beyond the project |
| Definitive | −5 / +10 % | Bottom-up estimate (Task 2) and the cost baseline built from it (Task 3) |

- **This estimate (Task 2) is definitive class**, because the WBS activities, PERT hours and vendor prices or quotes all exist.
- Assumptions:
  - Workload is 576.0 student hours and 28.0 lecturer hours (2 h per week × 14 weeks), from Lab-05.
  - One rate applies to all four students, and rates stay constant for the 14 weeks.
  - The VPS is billed 4 times during the project; the domain is charged for one full year.
  - VPS backups are declined, so recovery relies on the Git repository; quiz data on the server is not covered.
- Exclusions:
  - Laptops: students already own them, so the project causes no extra spending.
  - Indirect costs (lab room, Wi-Fi, electricity, GitHub organisation, shared CI minutes, lecturer's base salary): the university pays them with or without this project and has no agreed way to allocate a share to it.

## 3. Estimating approach

- **Primary method (Task 2):** **Bottom-up estimating** across every WBS activity (`A01`–`A22` from Lab-05), recurring management/stand-up lines (`P01`–`P02`), and direct non-labour items (`N01`–`N03`), priced from `rates.csv`. All totals use live formulas in `estimate.xlsx` (`estimate` and `rollup` sheets with `SUMIF`).
- **Cross-check method (Task 2):** **Parametric estimating** against the Lab-05 sprint backlog (`120 story points × 6 h/point × 5 USD/h = 3,600 USD`, range `3,240–4,080 USD`). Isolating build/verify work (`A03`–`A20`) gives `784 h × 5 = 3,920 USD` (`6.53 h/point`), confirming alignment inside the parametric band.
- **Accuracy classes used in this plan:**
  - **ROM (`−50% / +100%`):** Lab-01 charter figure (`about 3,000 USD`) and early feasibility screening.
  - **Budgetary (`−15% / +30%`):** 3-year TCO, ROI, and NPV business case (`tco-business-case.md`).
  - **Definitive (`−5% / +10%`):** Task 2 bottom-up estimate (`6,460 USD`, definitive range `6,137–7,106 USD`) and Task 3 cost baseline (`6,710 USD`).

## 4. Baseline and reserves

| Component | Amount (USD) | Basis | Owner | Release Rule |
| :--- | ---: | :--- | :--- | :--- |
| Cost estimate (`BAC`) | 6,460 | `SUM(estimate.csv)` (`6,300` labour + `160` non-labour) | Project team | Time-phased W1–W14 in `cost-baseline.csv` |
| Contingency reserve | 250 | `SUM(EMV R1:R5)` (`100 + 30 + 60 + 20 + 40`) | **PM** | Released via change log when an identified risk occurs |
| **Cost baseline** | **6,710** | `BAC + contingency` | Sponsor & PM | Measured weekly via EVM; changes require CCB |
| Management reserve | 671 | `ROUND(6,710 × 0.10, 0)` | **Sponsor** | Formal written request for unknown-unknowns only |
| **Project budget** | **7,381** | `Cost baseline + management reserve` | Head of IT / Sponsor | Total authorized funding envelope |

- **Funding tranches (cash-flow checked so `Cumulative PV <= Released Funding` every week):**
  1. **Tranche 1 — `2,600 USD` (Week 0 / kick-off):** Triggered by signed Project Charter (`A01`–`A02`). Covers W1–W5 (`min headroom = 154 USD` at W5).
  2. **Tranche 2 — `2,500 USD` (End of Week 5, cumulative `5,100 USD`):** Triggered by Sprint 2 checkpoint (Auth/JWT & Quiz CRUD API green). Covers W6–W10 (`min headroom = 265 USD` at W10).
  3. **Tranche 3 — `2,281 USD` (End of Week 10, cumulative `7,381 USD`):** Triggered by MVP demo passed (`M2`, host + student E2E live). Covers W11–W14 plus remaining reserves (`921 USD` total reserve headroom).

## 5. Measurement and reporting

- **Earned value (EV) rules by WBS element (tracked in `estimate.xlsx` → `ev-detail`):**

| WBS Element | EV Rule |
| :--- | :--- |
| 1 Project management | Level of effort (LOE): `EV = PV` of the element |
| 2 Setup and CI | `0/100` (earned only when done) |
| 3 Accounts and security | `0/100` (earned only when done) |
| 4 Quiz authoring | `50/50` (50% on start, 50% on completion) |
| 5 Live session core | `50/50` (50% on start, 50% on completion) |
| 6 Scoring and leaderboard | Percent complete = share of test suites green (4 suites) |
| 7 Analytics and export | Weighted milestones: `4 × 25%` (results API, page, CSV, PDF) |
| 8, 9, 10 Remaining WBS | `0/100` (earned only when done) |
| 11 Non-labour | Earned when paid (`VPS` bills, domain renewal, paid tools) |

- **Reporting cadence:** Weekly EVM update in `evm.csv` every Friday at the end of the week; formal sponsor status report (`evm-status.md` in slide-23 format with `SPI`/`CPI` trend chart and 3-formula `EAC` forecast) issued at major checkpoints (Week 4, Week 8, and any week in `amber` or `red`).
- **Performance thresholds:**
  - **Index measures (`SPI`, `CPI`):** `green >= 0.95` | `amber 0.85 to 0.95` | `red < 0.85`.
  - **Variance measures (`SV`, `CV`):** `green >= 0` | `red < 0`.
  - **Forecast (`EAC`):** `green <= 6,710 USD` (cost baseline) | `red > 6,710 USD`.
  - **`TCPI`:** `green <= CPI + 0.10` | `red > CPI + 0.10`.
- **Audience:** Prepared by the **PM (Lecturer)** and student leads; distributed to the **Sponsor (Head of IT)**, **Project Team (4 students)**, and **CCB**.

## 6. Change control

- **Approval thresholds:**
  - **Up to `100 USD` from contingency reserve:** **PM** approves directly when an identified risk (`R1`–`R5`) materialises, and records the release in the change log.
  - **Over `100 USD`, any management reserve draw, or any change to the cost baseline (`6,710 USD`) or scope/schedule baseline:** Requires **Change Control Board (CCB)** approval (**Sponsor + PM**).
- **Mandatory change process:**
  1. Every change request is submitted in writing with a unique ID (e.g., `CR-09`), description, and reason.
  2. The team prepares a **cost, schedule, and risk impact estimate** (using `rates.csv` and `estimate.csv`) before any decision is made.
  3. The approving authority (**PM** or **CCB**) records approve/reject/defer with rationale and effective date.
  4. Approved changes are entered into the **change log**, reflected in the updated baseline/version tag, and communicated to the team and sponsor before work begins.
