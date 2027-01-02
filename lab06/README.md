# Lab-06: Cost Estimation, Budgeting, Earned Value, and Business Case · Realtime Quiz

Cost management plan, rate card, bottom-up estimate, time-phased cost baseline, earned value analysis (Weeks 1–8), 3-year TCO/ROI business case, and change-control rules for the 14-week Realtime Quiz project (`2026-09-28` to `2026-12-31`).

**Budget:** Project budget is **7,381 USD** (`6,460 USD` cost estimate [`BAC`, **definitive class, −5% / +10%**, range `6,137–7,106 USD`] + `250 USD` contingency reserve = **6,710 USD** cost baseline + `671 USD` management reserve), compared with the **Lab-01 charter budget summary figure of about 3,000 USD (ROM, −50% / +100%)**.

## Files

| File | Description |
| :--- | :--- |
| [lab06/rates.csv](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/rates.csv) | Labour (notional) and cash (vendor) rate card used across all Lab-06 calculations |
| [lab06/cost-management-plan.md](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/cost-management-plan.md) | Complete cost management plan (sections 1–6: rates, accuracy, estimating, baseline/reserves, EVM reporting, change control) |
| [lab06/estimate.csv](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/estimate.csv) | Bottom-up activity cost estimate (`A01`–`A22`, `P01`–`P02`, `N01`–`N03`), totalling `6,460 USD` |
| [lab06/estimate-summary.md](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/estimate-summary.md) | WBS roll-up table, parametric cross-check (`120` story points), and basis of estimate |
| [lab06/estimate.xlsx](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/estimate.xlsx) | Workbook with 6 formula-driven sheets: `estimate`, `rollup`, `cost-baseline`, `reserves`, `ev-detail`, and `tco` (named cell `BAC`) |
| [lab06/cost-baseline.csv](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/cost-baseline.csv) | Time-phased W1–W14 planned value (`PV`) schedule totalling `6,460 USD` cumulative |
| [lab06/baseline.md](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/baseline.md) | Reserves table (EMV R1–R5), cost baseline (`6,710 USD`), funding tranches, cash-flow check, and S-curve |
| [lab06/s-curve.png](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/s-curve.png) | Rendered cost baseline S-curve chart (`W1`–`W14`) |
| [lab06/evm.csv](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/evm.csv) | Weekly EVM tracker (Weeks 1–9; row 9 added for the challenge) with Task 3 cumulative `PV`, given `EV`/`AC`, and formulas for `SV`, `CV`, `SPI`, `CPI`, `EAC`, `ETC`, `TCPI` |
| [lab06/evm-status.md](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/evm-status.md) | Week 4 and Week 8 slide-23 EVM status reports, two-paragraph sponsor interpretations, and Mermaid `SPI`/`CPI` trend chart |
| [lab06/tco-business-case.md](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/tco-business-case.md) | 3-year Build vs. SaaS TCO tables, cumulative chart, ROI/payback/NPV at 10%, sensitivity check, non-financial analysis, and recommendation |
| [lab06/CR-09.md](CR-09.md) | Challenge: change request for the revised baseline (`BAC` `6,080 USD`, cost baseline `7,600 USD`), impacts, funding source, and CCB decision needed by `2026-12-01` |
| [lab06/recovery-options.md](recovery-options.md) | Challenge: week-9 status (`CPI 0.80`), three costed recovery options with `EAC`, `ETC`, `TCPI`, comparison, and recommendation (A + C) |
| [lab06/sponsor-briefing.md](sponsor-briefing.md) | Challenge: one-page sponsor briefing with four numbers, `EAC`-per-option chart, and the decision needed |
| [lab06/README.md](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/README.md) | Index of Lab-06 files, upstream inputs reused, updated budget, and change log |

## Inputs Reused

| Input | Version / Tag | Used For |
| :--- | :--- | :--- |
| `lab04/wbs.csv` | `v1.1`, tag `scope-v1.1` | WBS element hierarchy and cost roll-up |
| `lab05/activity-list.csv` | `v1.0` (`lab-05`) | Activity IDs (`A01`–`A22`), owners, and WBS mapping |
| `lab05/estimates.csv` | `v1.0` (`lab-05`) | Three-point PERT effort hours (`SUM(A01:A22) = 1,120 h`) |
| `lab05/baseline.csv` | `v1.0` (`lab-05`) | Locked 14-week schedule dates for time-phasing `PV` |
| `lab05/sprint-plan.md` | `v1.0` (`lab-05`) | `120` story points for parametric cross-check |
| `lab01/project-charter.md` | `v1.0` (`lab-01`) | Initial ROM budget comparison (`about 3,000 USD`) |
| `lab02/features.csv`, `lab02/moscow.md` | `lab-02` branch | Hours and priority of the Could features removed in `CR-09` |
| `lab03/governance.md` | `v1.0` (`lab-03`) | Gate G3 rule (at least 80 % of Should items) |
| `lab05/variance-report.md` | `v1.0` (`lab-05`) | Schedule reserve left (2 days) and critical-path slip |

## Change Log

| Date | Version | What Changed and Why |
| :--- | :--- | :--- |
| `2026-12-27` | `v0.1` | Task 1 setup: added `rates.csv` and sections 1–2 of `cost-management-plan.md`. |
| `2026-12-28` | `v0.2` | Tasks 2 & 3: added bottom-up estimate (`6,460 USD`), `estimate.xlsx`, EMV reserves (`250 USD`), cost baseline (`6,710 USD`), funding tranches, and S-curve. |
| `2027-01-01` | `v1.0` | Tasks 4 & 5: added `ev-detail` and `tco` sheets + `BAC` named cell to `estimate.xlsx`, `evm.csv` (W1–W8), `evm-status.md` (W4/W8 reports + Mermaid chart), `tco-business-case.md` (3-yr TCO, ROI, payback, NPV, sensitivity), sections 3–6 of `cost-management-plan.md`, and `lab06/README.md`. |
| `2027-01-02` | `v1.1` | Challenge: added week 9 to `evm.csv`, plus `recovery-options.md`, `CR-09.md` and `sponsor-briefing.md`. The approved budget (`7,381 USD`) stays unchanged until the CCB decides on `CR-09`. |
