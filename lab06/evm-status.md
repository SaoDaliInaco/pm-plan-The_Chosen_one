# Earned Value Status Reports · Realtime Quiz

Earned value analysis at **Week 4** and **Week 8** using the Task 3 cumulative planned value (`PV`) from [cost-baseline.csv](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/cost-baseline.csv), the given cumulative `EV` and `AC` totals in [evm.csv](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/evm.csv), and element-level work-ups in the `ev-detail` sheet of [estimate.xlsx](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/estimate.xlsx).

**Thresholds (index measures):** `green` >= 0.95 | `amber` 0.85 to 0.95 | `red` < 0.85. Variance measures: `green` >= 0 | `red` < 0. Forecast measure (`EAC`): compared against the **Cost Baseline** (`6,710 USD` = `6,460 USD` BAC + `250 USD` contingency). `TCPI`: `green` <= CPI + 0.10 | `red` > CPI + 0.10.

> **Baseline reconciliation note:** Our Task 2 bottom-up estimate (`BAC`) is **6,460 USD** (cost baseline **6,710 USD** with 250 USD contingency), because Lab-05's PERT table prices `A01`–`A22` at full 8-hour working days (`1,120 h`) plus `56 h` PM/stand-ups and `160 USD` non-labour. The supplied weekly EV/AC totals (`EV = 885 / 2,000`, `AC = 985 / 2,300`) and WBS progress table come from the **3,600 USD reference baseline** (PV = `1,000` at W4, `2,400` at W8). Both sets of numbers are reported below so the sponsor sees our exact Task-3 baseline metrics without misreading the scale gap as an execution collapse. In addition, the `ev-detail` Week 8 work-up reproduces `AC = 2,300 USD` exactly and `EV = 1,980 USD` (20 USD below the supplied `2,000 USD` weekly total; WBS 1 LOE = `8/14 x 700 = 400 USD`).

---

## Week 4 Status Report

| Measure | Week 4 (Team Baseline) | Reference Baseline Note | Threshold | Status |
| :--- | :---: | :---: | :---: | :---: |
| BAC | 6,460 USD | 3,600 USD | — | — |
| PV · EV · AC | 1,878 · 885 · 985 | 1,000 · 885 · 985 | — | — |
| SV · CV | −993 · −100 | −115 · −100 | >= 0 | red · red |
| SPI · CPI | 0.47 · 0.90 | 0.89 · 0.90 | amber 0.85–0.95 | red · amber |
| EAC (1 · 2 · 3) | 6,560 · 7,190 · 14,152 | 3,700 · 4,007 · 4,104 | <= 6,710 baseline | amber · red · red |
| ETC (formula 2) · VAC | 6,205 · −730 | 3,022 · −407 | — | — |
| TCPI to BAC · to EAC (f2) | 1.02 · 0.90 | 1.04 · 0.90 | <= CPI + 0.10 (1.00) | red · green |

**Formula checks (Week 4, `BAC = 6,460`):**
- Formula 1 (`AC + (BAC − EV)`): `985 + (6,460 − 885) = 6,560 USD`
- Formula 2 (`BAC / CPI`): `6,460 / (885 / 985) = 7,190 USD`
- Formula 3 (`AC + (BAC − EV) / (CPI × SPI)`): `985 + 5,575 / (0.8985 × 0.4712) = 14,152 USD`
- `ETC (formula 2) = 7,190 − 985 = 6,205 USD`; `VAC = 6,460 − 7,190 = −730 USD`
- `TCPI to BAC = (6,460 − 885) / (6,460 − 985) = 1.02`; `TCPI to EAC (f2) = (6,460 − 885) / (7,190 − 985) = 0.90`

**Interpretation (Week 4):**

At Week 4 the project has earned **885 USD** of work while spending **985 USD**, leaving a cost overrun of **100 USD** (`CPI = 0.90`, **amber**) and spending roughly **11%** more per unit of value than planned. Against our front-loaded Task 3 baseline (`PV = 1,878 USD`), schedule variance reads **−993 USD** (`SPI = 0.47`, **red**), though most of that gap reflects the scale difference between our `6,460 USD` baseline and the `3,600 USD` progress dataset (on the reference baseline, `SPI = 0.89`, **amber**). Looking at the `ev-detail` work packages, the true Week 4 cost overrun comes from **WBS 4 Quiz authoring** (60 h spent = `300 USD` vs. `240 USD` earned under the 50/50 rule), **WBS 2 Setup and CI** (28 h = `140 USD` vs. `120 USD` budget), and **WBS 3 Accounts and security** (52 h = `260 USD` vs. `240 USD` budget), while **WBS 1 Project management** is running exactly on plan (`200 USD` EV = `200 USD` AC). Early Docker/Spring Boot 4 setup friction and quiz-authoring ramp-up account for the 100 USD variance.

Forecasts for final cost range from **6,560 USD** (Formula 1, if future work returns to budgeted efficiency) to **7,190 USD** (Formula 2, if the current `0.90` CPI persists) and **14,152 USD** (Formula 3, distorted by the cross-baseline `0.47` SPI). I believe **Formula 2 (`EAC = 7,190 USD`, `ETC = 6,205 USD`, `VAC = −730 USD`)** is the most credible estimate because CPI has already slipped for three consecutive weeks (`1.00 → 0.96 → 0.92 → 0.90`) with no corrective change yet applied, and Formula 3 over-penalises the baseline scale mismatch. **Recommended action:** conduct a **Spring Boot 4 / quiz-authoring pair-review and estimate re-check by end of Week 5** to confirm whether the 60 h trend on WBS 4 is one-time ramp-up or recurring risk **R1**; do not release contingency yet until Week 5 data confirms whether `CPI` stabilises above `0.90`.

---

## Week 8 Status Report

| Measure | Week 8 (Team Baseline) | Reference Baseline Note | Threshold | Status |
| :--- | :---: | :---: | :---: | :---: |
| BAC | 6,460 USD | 3,600 USD | — | — |
| PV · EV · AC | 3,950 · 2,000 · 2,300 | 2,400 · 2,000 · 2,300 | — | — |
| SV · CV | −1,950 · −300 | −400 · −300 | >= 0 | red · red |
| SPI · CPI | 0.51 · 0.87 | 0.83 · 0.87 | amber 0.85–0.95 | red · amber |
| EAC (1 · 2 · 3) | 6,760 · 7,429 · 12,430 | 3,900 · 4,140 · 4,508 | <= 6,710 baseline | red · red · red |
| ETC (formula 2) · VAC | 5,129 · −969 | 1,840 · −540 | — | — |
| TCPI to BAC · to EAC (f2) | 1.07 · 0.87 | 1.23 · 0.87 | <= CPI + 0.10 (0.97) | red · green |

**Formula checks (Week 8, `BAC = 6,460`):**
- Formula 1 (`AC + (BAC − EV)`): `2,300 + (6,460 − 2,000) = 6,760 USD`
- Formula 2 (`BAC / CPI`): `6,460 / (2,000 / 2,300) = 7,429 USD`
- Formula 3 (`AC + (BAC − EV) / (CPI × SPI)`): `2,300 + 4,460 / (0.8696 × 0.5063) = 12,430 USD`
- `ETC (formula 2) = 7,429 − 2,300 = 5,129 USD`; `VAC = 6,460 − 7,429 = −969 USD`
- `TCPI to BAC = (6,460 − 2,000) / (6,460 − 2,300) = 1.07`; `TCPI to EAC (f2) = (6,460 − 2,000) / (7,429 − 2,300) = 0.87`

**Interpretation (Week 8):**

By Week 8 the team has earned **2,000 USD** of value against **2,300 USD** spent, widening the cost overrun to **300 USD** (`CPI = 0.87`, **amber**) while the cumulative schedule variance is **−1,950 USD** (`SPI = 0.51`, **red**) against our `3,950 USD` Task 3 PV (on the reference baseline `PV = 2,400 USD`, `SV = −400 USD`, `SPI = 0.83`, **red**). The primary driver in `ev-detail` is **WBS 5 Live session core**, which has consumed **96 h (`480 USD`)** against a `120 h` (`600 USD`) reference budget while only **half earned** (`300 USD` under the 50/50 rule) — a **−180 USD** variance on that single package alone, confirming that **risk R1 (Spring Boot 4 and Security 7 learning curve)** has materialised. **WBS 4 Quiz authoring** also finished **70 USD** over budget (`110 h = 550 USD` vs. `480 USD` EV), and **WBS 6 Scoring and leaderboard** has consumed `50 h` (`250 USD`) for 75% earned (`210 USD`, **−40 USD**). **WBS 1 Project management** (`400 USD` EV = AC) and **WBS 11 Non-labour** (`110 USD` EV = AC) remain on plan, and **WBS 7 Analytics and export** is tracking slightly under cost (`22 h = 110 USD` vs. `120 USD` EV for 2 of 4 milestones).

The forecast range at Week 8 spans **6,760 USD** (Formula 1) to **7,429 USD** (Formula 2) and **12,430 USD** (Formula 3) — all three now **exceed our 6,710 USD cost baseline** (and on the reference baseline the range is `3,900` to `4,508 USD`, all above `3,850 USD`). I believe **Formula 2 (`EAC = 7,429 USD`, `ETC = 5,129 USD`, `VAC = −969 USD`)** is the best forecast because **CPI has declined steadily for six consecutive weeks** (`1.00 → 0.96 → 0.92 → 0.90 → 0.89 → 0.88 → 0.87 → 0.87`) and `TCPI to BAC` (`1.07`, or `1.23` on the reference baseline) exceeds the achievable `CPI + 0.10` (`0.97`) ceiling, making a full recovery to `BAC` without intervention unrealistic. **Recommended action:** convene the **Change Control Board (sponsor + PM) by Week 9** to approve **descoping optional chat** and **releasing R1's 100 USD contingency reserve** to stabilise remaining WBS 5 WebSocket work and bring `EAC` back within the authorized budget envelope.

---

## SPI and CPI Trend (Weeks 1 to 8)

Plotted directly from [evm.csv](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/evm.csv) (`BAC = 6,460 USD`, Task 3 `Cumulative PV` vs. given `EV` and `AC`). First series (bars) = `SPI`; second series (line) = `CPI`.

```mermaid
xychart-beta
    title "SPI and CPI Trend, Weeks 1 to 8 (evm.csv)"
    x-axis ["W1", "W2", "W3", "W4", "W5", "W6", "W7", "W8"]
    y-axis "Index" 0.0 --> 1.15
    bar [0.23, 0.33, 0.45, 0.47, 0.48, 0.48, 0.48, 0.51]
    line [1.00, 0.96, 0.92, 0.90, 0.89, 0.88, 0.87, 0.87]
```

| Week | PV | EV | AC | SV | CV | SPI | CPI | EAC (f2) | ETC (f2) | TCPI (BAC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 650 | 150 | 150 | −500 | 0 | 0.23 | 1.00 | 6,460 | 6,310 | 1.00 |
| 2 | 1,160 | 380 | 395 | −780 | −15 | 0.33 | 0.96 | 6,715 | 6,320 | 1.00 |
| 3 | 1,435 | 640 | 695 | −795 | −55 | 0.45 | 0.92 | 7,015 | 6,320 | 1.01 |
| 4 | 1,878 | 885 | 985 | −993 | −100 | 0.47 | 0.90 | 7,190 | 6,205 | 1.02 |
| 5 | 2,446 | 1,175 | 1,320 | −1,271 | −145 | 0.48 | 0.89 | 7,257 | 5,937 | 1.03 |
| 6 | 3,050 | 1,460 | 1,660 | −1,590 | −200 | 0.48 | 0.88 | 7,345 | 5,685 | 1.04 |
| 7 | 3,580 | 1,720 | 1,980 | −1,860 | −260 | 0.48 | 0.87 | 7,437 | 5,457 | 1.06 |
| 8 | 3,950 | 2,000 | 2,300 | −1,950 | −300 | 0.51 | 0.87 | 7,429 | 5,129 | 1.07 |
