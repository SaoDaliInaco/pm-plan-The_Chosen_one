# Sprint Plan · Realtime Quiz (Task 5)

Mapping of all 22 schedule activities (`A01`–`A22`) into the Lab-03 hybrid life cycle (`Sprint 0` inception, four 2-week build sprints `S1`–`S4`, hardening `Sprint 5`, and the `Weeks 13–14` pilot fortnight).

## Sprint Capacity Formula
- **Raw team capacity per 2-week sprint:** `4 students × 10 working days × 4 h/day = 160 h`
- **Effective focus factor (`75%`):** `160 h × 0.75 = 120 h`
- **Effort conversion (`5 h / story point`):** `120 h / 5 h = 24 story points / sprint` (`120 points` across Sprints 1–5)

## Sprint Mapping Table

| Sprint | Weeks & Dates | Sprint Goal | Activities (with Task 3 `ES` day) | Story Points | Capacity Check (`<= 24 pts` target) |
|---|---|---|---|---:|---|
| **Sprint 0** | Wks 1–2 (`2026-09-28` – `2026-10-09`) | Approve charter, WBS, and schedule baseline v1.0 (`M1`) | `A01` (`ES=0`), `A02` (`ES=4`) | 0 | Predictive planning phase (`192 h` baseline setup; `M1` gate) |
| **Sprint 1** | Wks 3–4 (`2026-10-12` – `2026-10-23`) | Stand up CI/Docker, database schema, and session state machine | `A03` (`ES=9`), `A04` (`ES=12`), `A08` (`ES=18`) | 22 | `22 × 5 h = 110 h <= 120 h` focus (`91.7%` load — fits) |
| **Sprint 2** | Wks 5–6 (`2026-10-26` – `2026-11-06`) | Deliver auth/JWT, quiz CRUD API, quiz editor UI, and join-by-code | `A05` (`ES=18`), `A06` (`ES=18`), `A07` (`ES=21`), `A09` (`ES=21`) | 26 | `26 × 5 h = 130 h` (`+10 h` stretch vs `120 h`, absorbed by `S3` early start on `A05`) |
| **Sprint 3** | Wks 7–8 (`2026-11-09` – `2026-11-20`) | Implement live question timer, STOMP WS client, app shell, and scoring | `A10` (`ES=26`), `A11` (`ES=34`), `A12` (`ES=27`), `A15` (`ES=33`) | 26 | `26 × 5 h = 130 h` (`+10 h` stretch; `A11` completes early Wk 9) |
| **Sprint 4** | Wks 9–10 (`2026-11-23` – `2026-12-04`) | Deliver host console, student play view, CSV export, and MVP demo (`M2`) | `A13` (`ES=43`), `A14` (`ES=43`), `A16` (`ES=39`) | 24 | `24 × 5 h = 120 h == 120 h` focus (`100%` load — fits) |
| **Sprint 5** | Wks 11–12 (`2026-12-07` – `2026-12-18`) | Complete E2E tests, 100-student load test, defect fixes, and user guides | `A17` (`ES=50`), `A18` (`ES=53`), `A19` (`ES=50`), `A20` (`ES=54`) | 22 | `22 × 5 h = 110 h <= 120 h` focus (`91.7%` load — fits) |
| **Pilot fortnight** | Wks 13–14 (`2026-12-21` – `2027-01-01`) | Deploy to VPS (`M3`), protect 5-day reserve, and run 50-student pilot (`M4`) | `A21` (`ES=58`), `Reserve 5 d`, `A22` (`ES=66`) | 0 | Predictive verification & live pilot (`120 h` operational window + reserve) |
| **Total (S1–S5)** | **Wks 3–12 (10 weeks)** | **All 18 build/verify activities (`A03`–`A20`) mapped once** | **18 build + 4 plan/pilot = 22 total** | **120** | **`120 × 5 h = 600 h == 5 × 120 h` total focus capacity** |

## Release Forecast & MVP Milestone (`M2`) Check
- **Velocity range forecast (for 120 points across Sprints 1–5):**
  - At **25 points/sprint:** `120 / 25 = 4.8` $\rightarrow$ **5 sprints** needed, completing at the end of **Sprint 5 (Week 12, `2026-12-18`)**, leaving Weeks 13–14 open for deployment, reserve, and pilot.
  - At **20 points/sprint:** `120 / 20 = 6.0` $\rightarrow$ **6 sprints** needed, completing at the end of **Sprint 6 (Week 14, `2027-01-01`)**, consuming the pilot fortnight.
  - **Forecast range:** **5 to 6 sprints (Weeks 12 to 14)**.
- **Does the MVP milestone (`M2`) in Week 10 hold?**
  - Sprints 1–4 total **98 story points** (`A03`–`A16`), leaving 22 points of integration/load testing and hardening for Sprint 5.
  - At **25 pts/sprint**, 4 sprints deliver `4 × 25 = 100 pts >= 98 pts`, so **yes, `M2` holds in Week 10** (`2026-12-04`).
  - At **20 pts/sprint**, 4 sprints deliver only `4 × 20 = 80 pts` (`18 pts` short of `98`), so **`M2` only holds in Week 10 if** average velocity stays at or above `24.5 pts/sprint` (or if non-MVP polish/leaderboard enhancements in `A15`/`A16` are deferred to Sprint 5).
