# Recovery options · week 9 · CPI 0.80

Status date: **Fri 27 Nov 2026 (end of week 9)**. Prepared for the change control board (CCB: sponsor + PM) on **Mon 30 Nov 2026**. The change request is [CR-09.md](CR-09.md) and the one-page summary is [sponsor-briefing.md](sponsor-briefing.md).

## Status at week 9

`EV` and `AC` are given by the lab. `PV` is the week-9 value in [cost-baseline.csv](cost-baseline.csv). The same row is in [evm.csv](evm.csv) with live formulas.

| PV | EV | AC | SV | CV | SPI | CPI | EAC 1 | EAC 2 | EAC 3 | TCPI (BAC) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 4,505 | 2,240 | 2,800 | −2,265 | −560 | 0.50 | 0.80 | 7,020 | 8,075 | 13,409 | 1.15 |

As in [evm-status.md](evm-status.md), our own baseline comes first and the lab's 3,600 USD reference baseline is shown beside it.

| Measure | Our baseline | Reference baseline | Threshold | Status (ours · reference) |
|---|---:|---:|---|---|
| BAC | 6,460 | 3,600 | — | — |
| Cost baseline · project budget | 6,710 · 7,381 | 3,850 · 4,235 | — | — |
| PV · EV · AC | 4,505 · 2,240 · 2,800 | 2,700 · 2,240 · 2,800 | — | — |
| SV | −2,265 | −460 | ≥ 0 | red · red |
| CV | −560 | −560 | ≥ 0 | red · red |
| SPI | 0.50 | 0.83 | red < 0.85 | red · red |
| CPI | 0.80 | 0.80 | red < 0.85 | red · red |
| EAC 1 = AC + (BAC − EV) | 7,020 | 4,160 | ≤ cost baseline | red · red |
| EAC 2 = BAC / CPI | 8,075 | 4,500 | ≤ cost baseline | red · red |
| EAC 3 = AC + (BAC − EV) / (CPI × SPI) | 13,409 | 4,849 | ≤ cost baseline | red · red |
| ETC (EAC 2 − AC) | 5,275 | 1,700 | — | — |
| VAC (BAC − EAC 2) | −1,615 | −900 | ≥ 0 | red · red |
| TCPI to BAC | 1.15 | 1.70 | ≤ CPI + 0.10 = 0.90 | red · red |
| TCPI to cost baseline | 1.08 | 1.30 | ≤ 0.90 | red · red |

**Formula checks (our baseline):**

- EAC 1: `2,800 + (6,460 − 2,240) = 7,020`
- EAC 2: `6,460 / 0.80 = 8,075`
- EAC 3: `2,800 + 4,220 / (0.80 × 0.4972) = 13,409`
- TCPI to BAC: `4,220 / (6,460 − 2,800) = 1.15`
- TCPI to cost baseline: `4,220 / (6,710 − 2,800) = 1.08`

The lab page prints 4,848 for the reference EAC 3 because it rounds SPI to 0.83 first.

**Reserves left:** contingency `250 − 100 (R1 fired) − 60 (CR-07, Khmer font) = 90 USD`. The management reserve of `671 USD` is untouched.

**What the numbers say:**

- The original budget cannot be recovered. Finishing inside 6,710 USD needs an efficiency of 1.08 on all remaining work, and we have achieved 0.80.
- We use **EAC 2** for every option, because CPI has fallen from 1.00 to 0.80 since week 1 with no real recovery. EAC 1 assumes the problem stops today. EAC 3 is distorted by the baseline mismatch described below.
- Week 9 was the worst week so far: it earned 240 USD for 500 USD spent (0.48). If that continues, every forecast here is too low, so the recommendation includes a checkpoint in week 11.

**Limit of our baseline figures.** The given `EV` and `AC` were measured on the 3,600 USD reference project, while our plan is priced at 6,460 USD. This overstates the work left. An `ETC` of 5,275 USD in five weeks is more than the whole team could work full time (`5 × (160 h × 5 + 2 h × 20) = 4,200 USD`). Our figures are therefore an upper limit, and each option is also checked on the reference baseline.

## Option A: descope the Could features

- **Scope change:** remove three Could features. Hours come from `lab02/features.csv` and the Could rating from `lab02/moscow.md`.

| Feature | Hours | USD (× 5) | Workaround in the pilot |
|---|---:|---:|---|
| F14 Chat during sessions | 40 | 200 | Students raise hands in the room |
| F13 Media in questions | 24 | 120 | Text-only questions |
| F15 Guest join with nickname | 12 | 60 | Students log in with their accounts |
| **Total** | **76** | **380** | |

- F16 (shared question bank) is also a Could feature, but quiz authoring was finished in week 8, so we claim no saving for it.
- **Resources and schedule:** same team, same dates, no overtime.
- **New BAC:** `6,460 − 380 = 6,080 USD`
- **EAC** = new BAC / CPI = `6,080 / 0.80 = 7,600 USD`. Assumption: the remaining work continues at today's efficiency.
- **ETC:** `7,600 − 2,800 = 4,800 USD`
- **TCPI:** `(6,080 − 2,240) / 4,800 = 0.80` to the new target of 7,600; `0.98` to the current cost baseline; `0.84` to the project budget.
- **Pilot in week 14: kept.** Less work remains on the build and test activities before the pilot, so the 2 days of schedule reserve left in `lab05/variance-report.md` are better protected.
- **Main risk:** the saving may be smaller than 76 h. `estimate.csv` has no separate rows for these features, so activity owners must confirm which hours leave `A13`, `A14`, `A17`, `A19` and `A20`.

## Option B: crash with lecturer hours

- **Resource change:** add 10 lecturer hours (`10 × 20 = 200 USD`) on the critical path (`A11`, `A13`, `A14`). Scope is unchanged.
- **BAC:** `6,460 USD` (unchanged)
- **EAC** = BAC / CPI + crash cost = `8,075 + 200 = 8,275 USD`. Assumption: the extra hours buy time, not better efficiency.
- **ETC:** `8,275 − 2,800 = 5,475 USD`
- **TCPI:** `4,220 / 5,475 = 0.77` to the new target of 8,275; `1.08` to the current cost baseline; `0.92` to the project budget.
- **Pilot in week 14: slightly safer.** Ten hours is about one working day, against a slip of 3 days already reported in week 8.
- **Main risk:** the lecturer is planned at 10 % (4 h per week) and supervision already uses 2 h. The extra 10 h would take all five remaining weeks, which is too slow to help the critical path now.

## Option C: accept the overrun, use reserves, re-baseline

- **Change:** none to scope, team or dates. Only the budget moves.
- **BAC:** `6,460 USD` (unchanged)
- **EAC** = BAC / CPI = `8,075 USD`. Assumption: today's efficiency continues.
- **ETC:** `5,275 USD`
- **TCPI:** `4,220 / 5,275 = 0.80` to the new target of 8,075; `1.08` to the current cost baseline; `0.92` to the project budget.
- **Funding:** even after releasing all reserves, `8,075 − 7,381 = 694 USD` is still missing.
- **Pilot in week 14: at risk.** Money alone removes no work, and only 2 days of schedule reserve are left.
- **Main risk:** the sponsor pays the most for reserves and new money, and the cause of the delay remains.

## Comparison and recommendation

| Option | New BAC | EAC | ETC | TCPI to new target | vs budget 7,381 | Scope | Week 14 | Main risk | Verdict |
|---|---:|---:|---:|---:|---:|---|---|---|---|
| A. Descope | 6,080 | 7,600 | 4,800 | 0.80 | 219 over | 3 Could features out | Kept | Saving not confirmed per activity | Recommended, with C |
| B. Crash | 6,460 | 8,275 | 5,475 | 0.77 | 894 over | Full | Slightly safer | Lecturer not available fast enough | Rejected |
| C. Accept | 6,460 | 8,075 | 5,275 | 0.80 | 694 over | Full | At risk | Largest funding gap after B | Rejected alone |
| **A + C** | **6,080** | **7,600** | **4,800** | **0.80** | **219 over, funded by CR-09** | **3 Could features out** | **Kept** | **No reserve left for new risks** | **Recommended** |

**Same options on the reference baseline (budget 4,235):**

| Option | BAC | EAC | vs budget 4,235 |
|---|---:|---:|---:|
| A (76 h out) | 3,220 | 4,025 | 210 under |
| B | 3,600 | 4,700 | 465 over |
| C | 3,600 | 4,500 | 265 over |

The ranking is the same on both baselines. Only the need for new money differs, which is why the 219 USD below is a limit that is released only if needed.

**Recommendation: A + C.** Remove the three Could features, release the remaining reserves (`90 + 671 = 761 USD`), and approve up to `219 USD` more that the sponsor holds until the week-11 checkpoint.

- **Why not A alone:** it lowers the forecast by 475 USD, but 7,600 USD is still above the approved cost baseline, so the work would continue without approved funding.
- **Why not B:** it costs 200 USD more and the lecturer's hours cannot arrive in time to shorten the critical path.
- **Why not C alone:** it needs 694 USD of new money instead of 219 and does nothing to protect the pilot.
- **Why not cut deeper to stay inside 7,381:** that needs about 35 more hours (`219 × 0.80 / 5`), which must come from Should features. Gate G3 in `lab03/governance.md` requires at least 80 % of Should items, and dropping one of our four leaves 75 %.

**Remaining exposure:** risks R2 to R5 still have an expected value of `30 + 60 + 20 + 40 = 150 USD`, and this plan leaves no reserve for them.

**Checkpoint, Fri 11 Dec 2026 (end of week 11):**

| Forecast (EAC 2) at week 11 | Action |
|---|---|
| 7,381 or less | The 219 USD is not used |
| 7,382 to 7,600 | The sponsor releases what is needed, up to 219 USD |
| Above 7,600 | The PM returns to the CCB with a new request |
