# Cost Baseline and Funding Plan · Realtime Quiz

Time-phased from [estimate.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/estimate.csv) across Weeks 1–14 of the Lab-05 baseline schedule (`2026-09-28` to `2026-12-31`). Supporting formulas live in [cost-baseline.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/cost-baseline.csv) and the `cost-baseline` and `reserves` sheets of [estimate.xlsx](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/estimate.xlsx).

## 1. Reserves Table (EMV Analysis)

| ID | Risk | Probability ($P$) | Cost Impact | Impact (USD) | EMV = $P \times$ Impact (USD) |
| :--- | :--- | :---: | :--- | ---: | ---: |
| **R1** | Spring Boot 4 and Security 7 learning curve | 50% | 40 student hours × 5 USD | 200 | 100 |
| **R2** | WebSocket blocked by campus proxy; SockJS fallback | 30% | 20 student hours × 5 USD | 100 | 30 |
| **R3** | Load test with 100 simulated students fails; rework | 40% | 30 student hours × 5 USD | 150 | 60 |
| **R4** | VPS resized to 8 GB for pilot | 40% | 2 months × 25 USD extra | 50 | 20 |
| **R5** | Student leaves team; lecturer covers critical work | 20% | 10 lecturer hours × 20 USD | 200 | 40 |
| | **Contingency reserve (sum of EMVs)** | | | | **250** |

## 2. Cost Baseline and Project Budget

| Line Item | Amount (USD) | Calculation | Owner & Release Rule |
| :--- | ---: | :--- | :--- |
| Cost estimate | 6,460 | Sum of Task 2 bottom-up estimate (`estimate.csv`) | Project team baseline estimate |
| Contingency reserve | 250 | `SUM(EMV R1:R5)` | **PM** — released through the **change log** when an identified risk occurs |
| **Cost baseline (BAC + contingency)** | **6,710** | `6,460 + 250` | Approved baseline measured in Task 4 EVM |
| Management reserve | 671 | `ROUND(6,710 × 0.10, 0)` (10% of baseline) | **Sponsor** — released only on formal written request for unknown-unknowns |
| **Project budget** | **7,381** | `6,710 + 671` | Total authorized funding envelope |

*Note on EVM measurement:* In Task 4, earned value (EV) and planned value (PV) are tracked against the time-phased activity estimate (**6,460 USD** cumulative at Week 14); contingency (`250 USD`) sits inside the **cost baseline (`6,710 USD`)** and management reserve (`671 USD`) sits outside it.

## 3. Funding Tranches and Cash-Flow Check

Tying Tranche 2 strictly to the Week 10 MVP demo (`M2`) would require holding **5,000 USD** at kick-off because cumulative PV already reaches **4,835 USD** at Week 10 (and **3,580 USD** at Week 7). To keep tranches balanced while guaranteeing cumulative PV never exceeds released funding in any week, Tranche 2 is placed at the **end of Week 5 (Sprint 2 checkpoint — auth, JWT, and Quiz CRUD API complete)**:

| Tranche | Trigger / Milestone | Release Week | Amount (USD) | Cumulative Released (USD) |
| :--- | :--- | :---: | ---: | ---: |
| **Tranche 1** | Kick-off & Charter signed (`A01`–`A02`, `M1` prep) | Week 0 (before W1) | 2,600 | 2,600 |
| **Tranche 2** | Sprint 2 checkpoint (Auth/JWT & Quiz CRUD API green) | End of Week 5 | 2,500 | 5,100 |
| **Tranche 3** | MVP demo passed (`M2`, host + student E2E live) | End of Week 10 | 2,281 | **7,381** |
| | **Total funding** | | **7,381** | |

### Week-by-Week Coverage Check (`Cumulative PV ≤ Released Funding`)

| Week | Weekly PV (USD) | Cumulative PV (USD) | Released Funding (USD) | Headroom (USD) | Status |
| :---: | ---: | ---: | ---: | ---: | :---: |
| W1 | 650 | 650 | 2,600 | 1,950 | OK |
| W2 | 510 | 1,160 | 2,600 | 1,440 | OK |
| W3 | 275 | 1,435 | 2,600 | 1,165 | OK |
| W4 | 443 | 1,878 | 2,600 | 722 | OK |
| W5 | 568 | 2,446 | 2,600 | 154 | OK |
| W6 | 604 | 3,050 | 5,100 | 2,050 | OK |
| W7 | 530 | 3,580 | 5,100 | 1,520 | OK |
| W8 | 370 | 3,950 | 5,100 | 1,150 | OK |
| W9 | 555 | 4,505 | 5,100 | 595 | OK |
| W10 | 330 | 4,835 | 5,100 | 265 | OK |
| W11 | 450 | 5,285 | 7,381 | 2,096 | OK |
| W12 | 510 | 5,795 | 7,381 | 1,586 | OK |
| W13 | 135 | 5,930 | 7,381 | 1,451 | OK |
| W14 | 530 | 6,460 | 7,381 | 921 | OK |

*Every week remains strictly below released funding (`min headroom = 154 USD` at W5), and the final `921 USD` headroom equals Contingency (`250 USD`) + Management Reserve (`671 USD`).*

## 4. Cost Baseline S-Curve

Bars show **Cumulative PV** (`W1`–`W14`, ending at the Task 2 estimate of **6,460 USD**); the line shows the **Cost Baseline** (**6,710 USD**, estimate + 250 USD contingency) so the reserve gap is visible across all 14 weeks. Rendered PNG: [s-curve.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/s-curve.png).

```mermaid
xychart-beta
    title "Realtime Quiz Cost Baseline S-Curve (USD)"
    x-axis ["W1", "W2", "W3", "W4", "W5", "W6", "W7", "W8", "W9", "W10", "W11", "W12", "W13", "W14"]
    y-axis "Cumulative USD" 0 --> 7000
    bar [650, 1160, 1435, 1878, 2446, 3050, 3580, 3950, 4505, 4835, 5285, 5795, 5930, 6460]
    line [6710, 6710, 6710, 6710, 6710, 6710, 6710, 6710, 6710, 6710, 6710, 6710, 6710, 6710]
```
