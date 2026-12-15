# Precedence network · Realtime Quiz

```mermaid
flowchart LR
  S((Start)) --> A01["A01 Charter<br/>4 d"]
  A01 --> A02["A02 WBS & baseline<br/>5 d"]
  A02 --> A03["A03 Repo & CI<br/>3 d"]
  A03 --> A04["A04 Schema & Flyway<br/>6 d"]

  A04 --> A05["A05 Auth & JWT<br/>7 d"]
  A04 --> A06["A06 Quiz CRUD API<br/>6 d"]
  A04 --> A08["A08 Session state<br/>3 d"]

  A06 -- "SS+3" --> A07["A07 Quiz editor pages<br/>6 d"]
  A08 --> A09["A09 SessionRegistry<br/>5 d"]
  A09 --> A10["A10 Open/close & timer<br/>7 d"]
  A10 -- "SS+8" --> A11["A11 WS STOMP client<br/>9 d"]

  A07 --> A12["A12 App shell & UI<br/>5 d"]
  A05 --> A13["A13 Host console<br/>7 d"]
  A11 --> A13
  A12 --> A13
  A05 --> A14["A14 Student play page<br/>7 d"]
  A11 --> A14

  A10 --> A15["A15 Scoring & leaderboard<br/>6 d"]
  A15 --> A16["A16 Results & CSV export<br/>4 d"]

  A13 --> A17["A17 Integration & E2E tests<br/>6 d"]
  A14 --> A17
  A16 --> A17

  A17 -- "FF" --> A18["A18 Host & student guide<br/>3 d"]
  A13 --> A19["A19 100-student load test<br/>7 d"]
  A14 --> A19
  A16 --> A19
  A17 -- "FS-2" --> A20["A20 Fix defects & security<br/>4 d"]

  VPS[("VPS (external)")] --> A21["A21 Deploy on VPS<br/>3 d"]
  A19 --> A21
  A20 --> A21

  A18 --> A22["A22 Pilot (50 students)<br/>3 d"]
  A21 -- "FS+5" --> A22
  A22 --> Z((End))