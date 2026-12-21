# Sponsor Memo: Moving the Pilot Two Weeks Earlier (Open Day, Week 12)

**To:** Head of the IT Department (Project Sponsor)  
**From:** Realtime Quiz Project Team  
**Date:** Mon 12 Oct 2026 (Week 3)  
**Decision Needed By:** Fri 16 Oct 2026  

**Recommendation:** Choose **Option 2 (Reduced Pilot on Open Day, Full Pilot in Week 14)**. Option 1 costs **64 extra hours (640 USD)** at the 10 USD/h tutor rate and still only delivers roughly a **20% PERT probability** of finishing with the 5-day reserve intact by day 60 (Fri 18 Dec).

## 1. Request and Baseline Impact
You requested moving the 50-student pilot from **Week 14 (day 69, Thu 31 Dec)** to **Week 12 (day 60, Fri 18 Dec)** for the department open day with the same scope. That requires cutting **9 working days** off our baseline critical path (`A01-A02-A03-A04-A08-A09-A10-[SS+8]-A11-A13/A14-A17-[FS-2]-A20-A21-[FS+5]-A22`, currently **69 d** including the 5-day reserve).

## 2. Step-by-Step Schedule Compression (`compression.csv`)
| Step | Technique | Activity or Link | Days Saved | Extra Hours | New Duration | Critical Path(s) After Step |
|---:|---|---|---:|---:|---:|---|
| 0 | Baseline | — | — | 0 h | 69 d | `A01-A02-A03-A04-A08-A09-A10-[SS+8]-A11-A13/A14-A17-[FS-2]-A20-A21-[FS+5]-A22` |
| 1 | Fast-track | `A10-A11` (`SS+8 -> SS+4`) | 4 d | 0 h | 65 d | Unchanged (`A11` starts day 30; `A20` drives `A21` by 1 d over `A19`) |
| 2 | Crash | `A11` (10 h/d, `9 -> 7 d`) | 2 d | 20 h | 63 d | Unchanged (`A15-A16` branch now 1 d behind `A13/A14`) |
| 3 | Crash | `A13` + `A14` (10 h/d each, `7 -> 6 d`) | 1 d | 20 h | 62 d | **3-way tie at day 43:** `A11-A13`, `A11-A14`, and `A10-A15-A16` |
| 4 | Crash | `A09` (12 h/d, `5 -> 3 d`, upstream of tie) | 2 d | 24 h | **60 d** | `A01-A02-A03-A04-A08-A09-A10-[SS+4]-A11-A13/A14` and `A10-A15-A16` -> `A17-[FS-2]-A20-A21-[FS+5]-A22` |

- **Total compressed:** **9 d saved** (`69 d -> 60 d`) for **64 extra hours** = **640 USD** (at 10 USD/h tutor rate).
- **Discretionary fast-track risk:** Pulling `A10-A11` from `SS+8` to `SS+4` forces the WebSocket client (`A11`) to build against a STOMP contract that is still changing, risking rework. `A17-A20` already uses `FS-2`, and `A21-A22` (`FS+5`) is a visible reserve rather than padding.

## 3. Schedule Risk: Monte Carlo vs. PERT (`monte-carlo.csv`)
Using the 10-run triangular simulation in `lab05/challenge/monte-carlo.csv` (sampling `A04`, `A09`, `A11`, `A13`, `A14`, `A17`, `A20` across the three tied paths):
- **PERT estimate (compressed path):** `E_path = 62.33 d`, `sigma_path = 2.71 d`, `Z = (60 - 62.33) / 2.71 = -0.86` -> **~19.5%** probability of finishing by day 60 with the full 5-day reserve intact.
- **Monte Carlo (10 runs):** `=SUM(T2:T11)` counts runs finishing on or before day 60 in Excel/Sheets (consistent with the low PERT probability because three parallel paths tie and the `MAX` operator pushes expected completion past the single-path mean).

## 4. Three Options for the Sponsor
| Option | Cost (USD) | Day-60 Probability | Key Risks |
|---|---:|---:|---|
| **1. Accept full pilot in Week 12 (crash + fast-track)** | **640 USD** (64 h @ 10 USD/h) | **~20%** (PERT `Z = -0.86`) | High rework on `A10-A11`, three tied critical paths, little margin if `A11` or `A17` slips, fatigue during exams |
| **2. Reduced pilot on Open Day (20 students), full pilot Week 14** *(Recommended)* | **0 USD** (no extra crashing) | **High for demo** (core flow only) | Open day sees core quiz flow (no CSV export/full load test); full 50-student pilot completes safely in Week 14 |
| **3. Keep Week 14 (baseline schedule)** | **0 USD** | **N/A** (92% by day 70) | Misses the department open day showcase in Week 12 |

## 5. Decision Needed by Fri 16 Oct 2026
Please confirm **Option 1, Option 2 (recommended), or Option 3** by **Fri 16 Oct 2026** so the team can either lock the baseline for Week 14, scope the Week 12 open-day demo, or allocate extra student hours and budget before Sprint 2 starts.
