# Bottom-Up Estimate Summary · Realtime Quiz

Rolled up from [estimate.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/estimate.csv) and [estimate.xlsx](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/estimate.xlsx) (`estimate` and `rollup` sheets, using `SUMIF` formulas). All currency values are in whole USD; hours are taken directly from Lab-05 ([estimates.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/estimates.csv)).

## WBS Roll-Up Table

| WBS | Element | Hours | Cost (USD) | Share |
| :--- | :--- | ---: | ---: | ---: |
| 1.1 | Plan and project management (`A01`–`A02`, `P01`–`P02`) | 248 | 1,660 | 25.7% |
| 1.2 | Foundation and auth (`A03`–`A05`) | 128 | 640 | 9.9% |
| 1.3 | Quiz authoring (`A06`–`A07`) | 96 | 480 | 7.4% |
| 1.4 | Live session core (`A08`–`A14`) | 344 | 1,720 | 26.6% |
| 1.5 | Scoring and results (`A15`–`A16`) | 80 | 400 | 6.2% |
| 1.6 | Testing, deployment and pilot (`A17`–`A22`) | 280 | 1,400 | 21.7% |
| 11 | Non-labour (`N01`–`N03`) | 0 | 160 | 2.5% |
| | **Total** | **1,176** | **6,460** | **100.0%** |

- **Total labour:** 6,300 USD (1,148 student hours × 5 USD/h = 5,740 USD + 28 lecturer hours × 20 USD/h = 560 USD).
- **Total non-labour:** 160 USD (4 × 25 USD VPS = 100 USD + 15 USD domain `gicitc.com` + 45 USD paid tools).
- **Grand total (cost estimate):** **6,460 USD**.
- **WBS attachment note:** Cash items (`N01`–`N03`) are assigned to WBS `11` (*Non-labour*), keeping infrastructure and tool spend separate from labour packages.

## Parametric Cross-Check

Using the Lab-05 Sprint Plan backlog size ([sprint-plan.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/sprint-plan.md)) of **120 story points** across Sprints 1–5 and the given parametric rate of **6 h/point × 5 USD/h**:

- **Parametric estimate (labour only):** `120 points × 6 h/point × 5 USD/h = 3,600 USD`
- **Parametric range (5.4 to 6.8 h/point):** **3,240 to 4,080 USD**

Our total bottom-up **labour** cost is **6,300 USD** (`1,176 h`), which sits above the 3,240–4,080 USD parametric range for **three concrete reasons**: (1) the parametric check prices only the 120 story points of **build/verify work** (`A03`–`A20`), whereas the bottom-up estimate also includes Sprint 0 planning (`A01`–`A02`, 192 h = 960 USD), deployment and the 50-student pilot (`A21`–`A22`, 120 h = 600 USD), user guides (`A18`, 24 h = 120 USD), and project-wide management/stand-ups (`P01`–`P02`, 56 h = 700 USD); (2) isolating just `A03`–`A20` yields `784 h × 5 USD/h = 3,920 USD` (`6.53 h/point`), which falls **squarely inside** the 3,240–4,080 USD parametric range; and (3) `A01`–`A22` are priced at full 8-hour working days (`dur × people × 8`) from Lab-05's PERT table rather than the 75% focus-factor capacity used in sprint planning.

## Basis of Estimate

- **Sources:** Activity list, WBS mapping, and baseline dates from Lab-05 ([activity-list.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/activity-list.csv), [estimates.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/estimates.csv), [baseline.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/baseline.csv)); labour and vendor cash rates from [rates.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/rates.csv).
- **Rate method:** Rates in `estimate.xlsx` are entered directly from `rates.csv` (`5` USD/h for Student developer, `20` USD/h for Lecturer PM, `0` for Cash rows whose cost sits in `NonLabour`). Every row uses live formulas: `Labour = Hours × Rate` and `Total = Labour + NonLabour`.
- **Reconciliation note on Lab-05 hours:** Summing `effort_h` across `A01`–`A22` in [estimates.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/estimates.csv) gives **1,120 h** (the stale `TOTAL` row in that file reads `1,244`, and the starter text in [cost-management-plan.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab06/cost-management-plan.md) cites `576` student hours from the reference template). This estimate uses the verified `SUM(A01:A22)` of **1,120 h** plus **28 h** lecturer supervision (`P01`) and **28 h** student stand-ups (`P02`) = **1,176 h**.
- **Assumptions:**
  - All `A01`–`A22` execution effort is priced at the single student developer rate (`5 USD/h`) and remains constant across all 14 weeks; although `activity-list.csv` lists `PM` as the accountable owner for `A01`, `A02`, `A18`, and `A22`, lecturer effort is captured solely in `P01` (`2 h/wk × 14 wk = 28 h × 20 USD/h = 560 USD`).
  - The VPS is billed 4 times during the 14-week project (`W1`, `W5`, `W9`, `W13`); the domain renewal covers one full year (`W1`); paid tools are a one-off purchase (`W3`).
  - TLS certificates are free (Let's Encrypt) and VPS backups are declined (`0 USD` in `rates.csv`).
- **Exclusions:** Student laptops (already owned) and indirect university costs (lab room, campus Wi-Fi, electricity, GitHub organisation, shared CI minutes, lecturer base salary).
- **Accuracy class:** **Definitive (`−5% / +10%`)**, because WBS work packages, PERT activity hours, and vendor pricing/quotes are all established. Applied to the 6,460 USD total, the definitive range is **6,137 to 7,106 USD**.
