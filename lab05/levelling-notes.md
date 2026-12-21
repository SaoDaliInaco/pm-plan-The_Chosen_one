# Levelling notes · Realtime Quiz (Task 4)

Calendar: Standard Mon–Fri, 8 h/day, project start `2026-09-28`. Resource caps: `S1`–`S4` at `100%`, `Lecturer` at `10%` (PM oversight). Because ProjectLibre is not installed in this environment, the levelled schedule was verified programmatically and captured in [gantt.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/gantt.md), [gantt.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/gantt.png), [histogram-before.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/histogram-before.png), and [histogram-after.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/histogram-after.png).

## Resource Levelling Decisions

| # | Over-allocation | Option chosen | Float impact | End date |
|---|---|---|---|---|
| 1 | `S1` at 200% on days 19–25 (`2026-10-22` to `2026-10-30`): `A05` (Auth & JWT, 7 d) overlaps critical `A08` (3 d) + `A09` (5 d) | Reassign `A05` from `S1` to `S3` (who is idle d10–d34 before `A11`); add 2 d learning-curve buffer (`7 d -> 9 d`, `2026-10-22` to `2026-11-03`) | `18 d -> 16 d` (`LF = d43`) | `2026-12-31` (same) |
| 2 | `S2` & `S3` at 200% on days 51–56 (`2026-12-07` to `2026-12-14`): whole-team `A17` (E2E tests) overlaps `S2` on `A19` (7 d) and `S3` on `A20` (4 d) | Keep `S1` (owner) and free `S4` on `A17` (100% each, `6 d`, matching `estimates.csv` 1–2 tester scope); dedicate `S2` to `A19` and `S3` to `A20` | `0 d` change (`A17` stays `6 d`, critical) | `2026-12-31` (same) |
| 3 | `PM` oversight (`A01`, `A02`, `A18`, `A22`) with `Lecturer` at 10% | Assign `Lecturer` at `10%` across PM governance/review tasks (`A01`, `A02`, `A18`, `A22`); none overlap (`A01` d1–4, `A02` d5–9, `A18` d54–56, `A22` d67–69), so peak stays at `10%` | `0 d` | `2026-12-31` (same) |

Result: all red over-allocation bars in `histogram-before.png` are eliminated in `histogram-after.png`, `A22 Pilot` runs `Tue 2026-12-29` to `Thu 2026-12-31` inside Week 14 (`Mon 2026-12-28` to `Fri 2027-01-01`), and the `FS+5d` reserve (`2026-12-22` to `2026-12-28`) remains intact without any date constraint.

## CPM Cross-Check Against Task 2 & Task 3 (`cpm-table.csv`, `critical-path.md`, `estimates.csv`)

Reconciling the schedule forward/backward pass against [cpm-table.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/cpm-table.csv) and [critical-path.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/critical-path.md) (left untouched per team baseline) revealed the following differences:

- **Schedule finish vs `cpm-table.csv` backward pass:** Both forward passes give **69 working days** (`2026-12-31`), but `cpm-table.csv` sets `LF(A22) = 68` instead of `69`, producing invalid negative floats (`TF = -1`) on `A20`, `A21`, and `A22`.
- **Critical path at the `A17` / `A19` / `A20` merge:**
  - `A17` (`EF = 56`) $\xrightarrow{\text{FS}-2}$ `A20` (`4 d`) gives `A20` `ES = 54, EF = 58`.
  - `A19` (`ES = 50, EF = 57`) finishes 1 day earlier (`TF = 1 d`, non-critical), and does **not** depend on `A17` in [activity-list.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/activity-list.csv).
  - Therefore the true 69-day critical path runs `A01 -> A02 -> A03 -> A04 -> A08 -> A09 -> A10 -> [SS+8] -> A11 -> A13/A14 -> A17 -> [FS-2] -> A20 -> A21 -> [FS+5] -> A22`, whereas `critical-path.md` lists a non-existent `A17-A19` edge and marks `A18`/`A19` as critical.
- **Non-critical floats in `cpm-table.csv`:** Backward pass from `LS(A13/A14) = 43` and `LS(A17) = 50` gives larger floats than `cpm-table.csv` reports: `A05` (`TF = 18 d` unlevelled / `16 d` levelled vs `9 d`), `A06`/`A07`/`A12` (`TF = 11 d` vs `2 d`), `A15`/`A16` (`TF = 7 d` vs `4 d`), and `A18` (`TF = 10 d` per `network.md` `A18 -> A22` `FS+0` vs `0 d`).
- **`estimates.csv` TOTAL row:** Row 24 prints `124` days and `1244` hours, whereas summing `A01`–`A22` yields **116 days** and **1120 effort-hours** (before the +2 d `A05` levelling adjustment).
