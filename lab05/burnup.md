# Release burnup (status: end of Sprint 5)

```mermaid
xychart-beta
  title "Realtime Quiz MVP: scope vs done (story points)"
  x-axis [S0, S1, S2, S3, S4, S5, S6]
  y-axis "Story points" 0 --> 150
  line [120, 120, 125, 125, 135, 135, 135]
  line [0, 21, 44, 63, 88, 110, 132]
```

## Velocity & Forecast Analysis
- **Cumulative done per sprint:** `S0 = 0`, `S1 = 21`, `S2 = 44 (+23)`, `S3 = 63 (+19)`, `S4 = 88 (+25)`, `S5 = 110 (+22)`.
- **Average velocity:** `(21 + 23 + 19 + 25 + 22) / 5 = 110 / 5 = 22.0 points / sprint`.
- **Remaining scope after Sprint 5:** `135 - 110 = 25 points`.
- **Sprints still needed:** `25 / 22.0 = 1.14 sprints` (rounds up to **2 sprints** at average velocity).
- **S6 forecast:** `110 + 22 = 132 points` out of `135`.
- **Does it fit before the pilot?** **No** — only one fortnight (`S6`, Weeks 13–14, which also contains VPS deployment and the 50-student pilot) remains. Even if S6 delivers a full `22` points of feature work, `3 points` remain undone (`5 points` if velocity drops to `20`).
- **Descoping decision:** Move at least **3 story points** (conservatively **5 points** at lower velocity `20`, and any remaining non-critical polish from the `+15 pts` added in S2/S4) to **`Could`** and drop them from Release 1.0 so the pilot runs on a frozen, verified build in Week 14.
