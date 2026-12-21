# Baseline Schedule · Realtime Quiz (Mermaid Gantt Fallback)

Generated as the schedule fallback (`excludes weekends`, standard Mon–Fri 8 h/day, start `2026-09-28`, baseline v1.0, total duration 69 working days including 5-day visible reserve). Rendered diagram: [gantt.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/gantt.png).

```mermaid
gantt
  title Realtime Quiz · baseline v1.0
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  excludes weekends

  section 1 Plan
  A01 Write and sign charter (PM)               :crit, a01, 2026-09-28, 4d
  A02 WBS and schedule baseline (Team)          :crit, a02, after a01, 5d
  M1 Plan approved (Wk 2)                       :milestone, m1, after a02, 0d

  section 2 Build
  A03 Repo CI and Docker Compose (S2)           :crit, a03, after a02, 3d
  A04 Schema and Flyway migrations (S1)         :crit, a04, after a03, 6d
  A05 Auth and JWT (S3 levelled, 9d)            :a05, after a04, 9d
  A06 Quiz CRUD REST API (S2)                   :a06, after a04, 6d
  A07 Quiz editor pages (S4, SS+3 on A06)       :a07, 2026-10-27, 6d
  A08 Session state machine (S1)                :crit, a08, after a04, 3d
  A09 SessionRegistry and join by code (S1)     :crit, a09, after a08, 5d
  A10 Question open/close and timer (S1)        :crit, a10, after a09, 7d
  A11 WS STOMP client (S3, SS+8 on A10)         :crit, a11, 2026-11-13, 9d
  A12 App shell and shared UI (S4)              :a12, after a07, 5d
  A13 Host console page (S4)                    :crit, a13, after a11, 7d
  A14 Student play page (S3)                    :crit, a14, after a11, 7d
  A15 Scoring and live leaderboard (S2)         :a15, after a10, 6d
  A16 Results view and CSV export (S2)          :a16, after a15, 4d
  M2 MVP session runs E2E (Wk 10)               :milestone, m2, after a13, 0d

  section 3 Verify and pilot
  A17 Integration and E2E tests (S1, S4)        :crit, a17, after a13, 6d
  A18 Host and student guide (PM, FF on A17)    :a18, 2026-12-10, 3d
  A19 100-student load test (S2)                :a19, after a13, 7d
  A20 Fix defects and harden security (S3, FS-2):crit, a20, 2026-12-11, 4d
  A21 Deploy application on VPS (S2)            :crit, a21, after a20, 3d
  M3 Ready for pilot (Wk 13)                    :milestone, m3, after a21, 0d
  Schedule reserve 5 d (FS+5, PM)               :res, after a21, 5d
  A22 Run pilot with 50 students (Team)         :crit, a22, after res, 3d
  M4 Pilot done (Wk 14)                         :milestone, m4, after a22, 0d
```
