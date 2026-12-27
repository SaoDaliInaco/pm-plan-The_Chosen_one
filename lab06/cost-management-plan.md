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
