# Schedule variance report

Status date: **Fri 20 Nov 2026 (end of Week 8 / Day 40)**
Baseline: **v1.0 (`M1`, approved `9 Oct 2026`)**

## Activity Variance Table

Negative variance (`-`) = behind baseline (late); positive variance (`+`) = ahead of baseline (early).

| id | Activity | Base finish | Actual / forecast finish | Var (d) | Status | Cause / downstream effect |
|---|---|---|---|---:|---|---|
| `A05` | Auth & JWT (`S3` levelled) | `2026-11-03` | `2026-10-30` actual | `+2` | done | Clean JWT library reuse; non-critical (`TF=16 d`), so no CP pull-in |
| `A10` | Open/close & timer | `2026-11-11` | `2026-11-17` actual | `-4` | done | Concurrency/timer race fixes; `A11` kept its `SS+8` start (`2026-11-13`) |
| `A15` | Scoring & leaderboard | `2026-11-19` | `2026-11-25` forecast | `-4` | active | Delayed by `A10` (`FS`); absorbed within `7 d` float (`3 d` float left) |
| `A16` | Results & CSV export | `2026-11-25` | `2026-12-01` forecast | `-4` | planned | Pushed by `A15`; still finishes `3 d` before `A17` (`2026-12-07` -> `2026-12-10`) |
| `A11` | WS STOMP client | `2026-11-25` | `2026-11-30` forecast | `-3` | active | `S3` ill for 3 working days in Week 8 (critical path slip `-3 d`) |
| `A13` | Host console page | `2026-12-04` | `2026-12-09` forecast | `-3` | planned | Merge node waits for `A11` (`-3 d`; `A05` early finish does not help) |
| `A14` | Student play page | `2026-12-04` | `2026-12-09` forecast | `-3` | planned | Parallel critical branch pushed `-3 d` by `A11` |
| `A17` | Integration & E2E tests | `2026-12-14` | `2026-12-17` forecast | `-3` | planned | Pushed `-3 d` by `A13`/`A14` merge |
| `A18` | Host & student guide (`FF`) | `2026-12-14` | `2026-12-17` forecast | `-3` | planned | Finishes with `A17` (`FF`); remains non-critical |
| `A19` | 100-student load test | `2026-12-15` | `2026-12-18` forecast | `-3` | planned | Pushed `-3 d` by `A13`/`A14` (`TF = 1 d` ahead of `A20`) |
| `A20` | Fix defects & security (`FS-2`) | `2026-12-16` | `2026-12-21` forecast | `-3` | planned | Pushed `-3 d` by `A17` (`FS-2`) |
| `A21` | Deploy on VPS | `2026-12-21` | `2026-12-24` forecast | `-3` | planned | Active pre-pilot work finishes Day 64 (`Thu 24 Dec`) instead of Day 61 |
| `A22` | Run pilot (50 students) | `2026-12-31` | `2026-12-31` (using reserve) / `2027-01-05` (unmitigated) | `0` / `-3` | planned | Consumes `3 d` of `5 d` reserve to keep Week 14 dates (`29–31 Dec`) |

## Critical Path Forecast, Reserve Status, and PERT Probability
- **Net effect at the `A13`/`A14` merge point:** `A05` (`+2 d`) does not shorten the path because `A13` and `A14` are governed by `A11`. Although `A10` finished `4 d` late, `A11` (`SS+8`) had already started on `2026-11-13`, so the net critical-path slip at Week 8 is **`-3 working days`** (driven by `S3`'s 3-day illness on `A11`).
- **Critical path duration forecast:** Active pre-pilot work shifts from **64 d** (`2026-12-21`) to **67 d** (`2026-12-24`). Including the full 5-day reserve, total duration would reach **72 d** (`2027-01-05`), breaching the `Fri 1 Jan 2027` (Day 70) pilot deadline.
- **Schedule reserve:** `5 d` baseline (`2026-12-22` – `2026-12-28`). Holding `A22 Pilot` on `2026-12-29` – `2026-12-31` consumes **`3 d` of reserve** (`2026-12-22` – `2026-12-24`), leaving **`2 d` of reserve** (`2026-12-25` and `2026-12-28`).
- **Updated PERT probability of finishing pilot by `Fri 1 Jan` (Day 70):**
  - Remaining critical-chain variance (`A11, A13/A14, A17, A20, A21, A22`): $\sum \text{var} = 2.25 + 0.69 + 1.00 + 0.44 + 0.25 + 0.25 = 4.88 \Rightarrow \sigma_{\text{rem}} = 2.21\text{ d}$ (versus Task 3 full-path $\sigma_{\text{path}} = 3.01\text{ d}$).
  - **If full 5 d reserve is kept untouched (`72 d` forecast):** $Z = (70 - 72) / 2.21 = -0.91 \Rightarrow \mathbf{P \approx 18\%}$ (`25%` using $\sigma = 3.01\text{ d}$).
  - **After consuming 3 d of reserve (`69 d` forecast, `2 d` reserve left):** $Z = (70 - 69) / 2.21 = +0.45 \Rightarrow \mathbf{P \approx 67\%}$ (`63%` using $\sigma = 3.01\text{ d}$).
  - **If 2 d are also recovered via fast-tracking (`67 d` forecast):** $Z = (70 - 67) / 2.21 = +1.36 \Rightarrow \mathbf{P \approx 91\%}$.

## Re-Planning Proposal (Decision Needed by **Mon 23 Nov 2026**)
Because the `-3 d` critical-path variance exceeds the `> 2 d` control threshold, the PM recommends combining options 1–3 below rather than re-baselining now:
1. **Authorize use of `3 d` from the PM schedule reserve** (leaving `2 d` reserve intact) so `A22 Pilot` stays in Week 14 (`2026-12-29` – `2026-12-31`).
2. **Fast-track `A14` / `A13` integration (`FS-2 d` overlap with `A17`):** start E2E test scaffolding (`A17`) 2 days before `A13`/`A14` complete once STOMP event contracts stabilize, recovering `2 d` of schedule margin (`4 d` reserve restored).
3. **Trim non-essential media/stretch stories from `A19` load-test scope** so `S2` keeps `A19` strictly on core 100-student quiz flow (`p95 < 500 ms`) without risking `A21`.
4. **Hold Option 4 (formal re-baseline via sponsor CR) in reserve:** trigger only if `A11` or `A13`/`A14` slips by more than `2` additional days at the Week 9 status check.
