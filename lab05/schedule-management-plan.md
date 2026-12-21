# Schedule Management Plan · Realtime Quiz (Task 5)

## 1. Scheduling Method
The project uses a **hybrid scheduling method** matching the Lab-03 tailoring decision:
- **Predictive master schedule (CPM):** Activity-on-Node network (`A01`–`A22`) with explicit dependencies (`FS`, `SS+3`, `SS+8`, `FF`, `FS-2`, `FS+5`), milestone gates (`M1`–`M4`), and critical path monitoring.
- **Agile iteration cadence (Scrum):** Two-week sprints (`S1`–`S4` build, `S5` hardening) tracked with story points, capacity checks (`24 pts/sprint`), and a release burnup chart.

## 2. Tool and File
- **Master schedule source:** [activity-list.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/activity-list.csv) and [gantt.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/gantt.md) (Mermaid fallback for ProjectLibre `schedule.pod`), rendered to [gantt.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/gantt.png).
- **Approved baseline ruler:** [baseline.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/baseline.csv) (Baseline v1.0, locked at `M1`).
- **Agile tracking artifacts:** [sprint-plan.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/sprint-plan.md) and [burnup.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/burnup.md).

## 3. Units and Calendar
- **Time units:** Working days (`d`) for CPM/Gantt durations (`8 h/day`); story points (`pts`, `5 h/pt` at `75%` focus) for sprint planning.
- **Working calendar:** Standard Monday–Friday, `08:00–17:00` (`8 h/day`), starting **Mon 28 Sep 2026 (Week 1)** and finishing **Thu 31 Dec 2026 (Week 14)**.
- **Holidays / non-working days:** Weekends are excluded; no mid-semester institute holidays fall inside the baseline calendar (`M4` lands inside `28 Dec 2026 – 1 Jan 2027`). Any institute-declared closure during execution is absorbed via the PM reserve or escalated if it exceeds threshold.

## 4. Estimating Approach
- **Durations (CPM):** Three-point PERT estimates (`Optimistic O`, `Most Likely M`, `Pessimistic P`) with $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$, and integer working days rounded from $E$.
- **Who estimates:** The whole 4-student team (`S1`–`S4`) plus the PM during `A02` estimating sessions; activity owners validate technical edge cases (e.g., JWT, STOMP reconnect, concurrency load).
- **Backlog effort (Agile):** Fibonacci story points (`<= 8 pts` per story) estimated via Planning Poker against the `5 h/pt` team benchmark.

## 5. Reserve Policy
- **Sizing:** A visible **5-working-day schedule reserve** (`FS+5 d` between `A21` VPS deploy and `A22` Pilot) was sized from roughly $1.65\,\sigma_{\text{path}}$ ($\approx 5\text{ d}$ on $\sigma_{\text{path}} \approx 3.01\text{ d}$) to absorb integration, proxy, or illness delays before the fixed Week 14 pilot.
- **Ownership:** Owned and released solely by the **Project Manager** (not hidden as activity padding). Individual task estimates remain honest expected values; any draw on the reserve is logged in the weekly variance report.

## 6. Control Thresholds
- **Green (`0 to 1 d` CP variance, or float remaining on non-critical tasks):** Managed within the team by the Scrum Master / activity owner.
- **Amber (`2 d` CP variance, or `>= 50%` of task float consumed):** PM triggers corrective action (fast-tracking, pairing, or `Could` descoping) and logs a status alert.
- **Red (`> 2 d` CP variance, any milestone `M1`–`M4` slip, or `> 2 d` of PM reserve requested):** Escalated to the **Sponsor (Head of IT Department)** within **1 week** (next weekly review or Monday decision point) with re-planning options.

## 7. Reporting Cadence
- **Weekly status check:** Every **Friday 17:00** (e.g., `Fri 20 Nov 2026`, end of Week 8) comparing actual/forecast finish dates against [baseline.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/baseline.csv), reporting reserve consumed/remaining, and flagging threshold breaches.
- **Bi-weekly sprint review & burnup update:** End of each 2-week sprint (`Wks 4, 6, 8, 10, 12`) alongside Lab-03 stage gates (`G1`–`G4`).

## 8. Rule for Changing the Baseline
- **Baseline freeze:** Once approved at `M1`, `baseline.csv` (`v1.0`) is **never overwritten** to hide schedule slips.
- **Change control:** Any change to milestone dates, total duration beyond the 5-day reserve, or Must-scope commitments requires a formal **Change Request (CR)** evaluated through **Lab-04's Integrated Change Control** process and approved by the **Sponsor** before issuing `baseline v1.1`.
