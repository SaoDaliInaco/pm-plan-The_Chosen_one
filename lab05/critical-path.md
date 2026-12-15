# Critical path and schedule risk analysis · Realtime Quiz

## Paths from Start to End
| Path (Start ... End) | Length (days) | Note |
|---|---:|---|
| `A01-A02-A03-A04-A08-A09-A10-[SS+8]-A11-A13-A17-A19-A21-[FS+5]-A22` | 69 d | Longest path (64 d before 5d lag) |
| `A01-A02-A03-A04-A08-A09-A10-[SS+8]-A11-A14-A17-A19-A21-[FS+5]-A22` | 69 d | Parallel critical branch (`A14` tied with `A13`) |
| `A01-A02-A03-A04-A08-A09-A10-[SS+8]-A11-A13-A17-[FS-2]-A20-A21-[FS+5]-A22` | 67 d | Near-critical (`A20` starts 2d before `A17` ends) |
| `A01-A02-A03-A04-A08-A09-A10-[SS+8]-A11-A13-A17-[FF]-A18-A22` | 64 d | Finish-to-finish path (`A18` finishes with `A17`) |
| `A01-A02-A03-A04-A06-[SS+3]-A07-A12-A13-A17-A19-A21-[FS+5]-A22` | 67 d | Non-critical (`A06`/`A07`/`A12` have 2d total float) |
| `A01-A02-A03-A04-A08-A09-A10-A15-A16-A17-A19-A21-[FS+5]-A22` | 65 d | Non-critical (`A15`/`A16` have 4d total float) |

## Critical path and project duration
- **Critical path:** `A01 -> A02 -> A03 -> A04 -> A08 -> A09 -> A10 -> A11 -> A13/A14 -> A17 -> A19 -> A21 -> A22` (with `SS+8` on `A10 -> A11` and `FS+5` on `A21 -> A22`).
- **Project duration:** **69 working days** including the 5-day lag/reserve on `A22` (**64 working days** of active work before the 5-day reserve).

## PERT probability of finishing by Day 70 and Day 65
Using unrounded PERT expected durations (`E`) and variances (`var = ((P - O)/6)^2`) along the critical chain:
- Unrounded `E_path` (including `SS+8` on `A10 -> A11` and `+5` lag on `A22`): **65.8 days** (and **62.7 days** for pre-pilot work finishing before `A22`).
- Sum of `var` along the critical activities (`A01, A02, A03, A04, A08, A09, A10, A11, A13, A17, A19, A21, A22`):
  `0.11 + 0.44 + 0.25 + 1.00 + 0.25 + 0.44 + 1.36 + 2.25 + 0.69 + 1.00 + 1.78 + 0.25 + 0.25 = 9.07`
- Standard deviation of the critical path:
  `sigma_path = sqrt(9.07) = 3.01 days`

### Probability by Day 70 (end of week 14)
- `Z = (70 - 65.8) / 3.01 = 1.40`
- From the standard normal table, `P(Z <= 1.40) ≈ 92%`.

### Probability by Day 65 (latest start for the week-14 pilot)
- Using pre-pilot expected completion `E_pre_pilot = 62.7 days` and `sigma_path = 3.01 days`:
- `Z = (65 - 62.7) / 3.01 = 0.76`
- From the standard normal table, `P(Z <= 0.76) ≈ 78%`.

## Shortening the schedule (if needed)
While active work (64 days) fits inside week 14, the 5-day `FS+5` lag pushes the final finish to day 69 (inside day 70). If we need extra margin before day 65:
1. Convert the 5-day lag on `A22` into an explicit managed reserve and trim 2–3 days of lag if pre-pilot testing finishes early.
2. Fast-track `A10 -> A11` from `SS+8` to `SS+6` once the STOMP payload contract is agreed (watching for rework risk).
3. Add parallel support on `A11` (WebSocket client) or `A19` (load test) if latency tuning slips.