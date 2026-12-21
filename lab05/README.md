# Lab-05: Schedule Planning, Levelling, and Control · Realtime Quiz

Baseline schedule, PERT/CPM analysis, resource levelling, sprint mapping, release burnup, variance control, and schedule management plan for the 14-week Realtime Quiz project (`2026-09-28` to `2026-12-31`).

## Files

| File | What it contains (one line) |
|---|---|
| [lab05/activity-list.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/activity-list.csv) | 22-activity WBS task list (`A01`–`A22`) with predecessors, relationship types, lags/leads, and owners |
| [lab05/milestones.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/milestones.csv) | Four project milestones (`M1`–`M4`) with verification criteria and target weeks |
| [lab05/check.py](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/check.py) | Validation script checking activity count, single start/end, unknown predecessors, and cycles |
| [lab05/estimates.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/estimates.csv) | Three-point PERT estimates (`O`, `M`, `P`), `E`, `sigma`, variance, rounded durations, and effort hours |
| [lab05/network.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/network.md) | Mermaid AoN precedence diagram showing `A01`–`A22`, `VPS` dependency, and all lag/lead links |
| [lab05/cpm-table.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/cpm-table.csv) | Forward/backward pass CPM table (`ES`, `EF`, `LS`, `LF`, `TF`, `FF`, critical flag) |
| [lab05/critical-path.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/critical-path.md) | Path length analysis, PERT completion probability to Day 70/65, and compression options |
| [lab05/gantt.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/gantt.md) | Mermaid Gantt baseline v1.0 (`excludes weekends`, summary sections, critical path, milestones, 5 d reserve) |
| [lab05/gantt.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/gantt.png) | Rendered baseline Gantt chart with dependency arrows, diamonds, critical bars, reserve, and Week 14 pilot |
| [lab05/histogram-before.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/histogram-before.png) | Resource usage histogram before levelling showing red `S1`, `S2`, and `S3` over-allocations |
| [lab05/histogram-after.png](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/histogram-after.png) | Resource usage histogram after levelling with zero over-allocations (`<= 100%` students, `<= 10%` lecturer) |
| [lab05/levelling-notes.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/levelling-notes.md) | Resource levelling decisions, float/end-date impacts, and CPM cross-check against Tasks 2–3 |
| [lab05/sprint-plan.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/sprint-plan.md) | Activity-to-sprint mapping (`S0`–`S5` + pilot), 120-point capacity check, and velocity forecast range |
| [lab05/burnup.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/burnup.md) | Mermaid `xychart-beta` release burnup (`S0`–`S6`), velocity calculation (`22.0`), and descoping analysis |
| [lab05/baseline.csv](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/baseline.csv) | Locked Baseline v1.0 dates (`id`, `baseline_start`, `baseline_finish`, `baseline_duration`, `critical`) |
| [lab05/variance-report.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/variance-report.md) | Week 8 (`2026-11-20`) simulated slip variance table, reserve/PERT update, and re-planning proposal |
| [lab05/schedule-management-plan.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/schedule-management-plan.md) | Schedule governance rules: hybrid method, tools, calendar, PERT estimating, reserve, thresholds, and CR rule |
| [lab05/README.md](file:///N:/School/Y3S1/IT_Project_Manager/pm-plan-The_Chosen_one/lab05/README.md) | Index of Lab-05 deliverables, reused upstream inputs, and baseline change log |

## Inputs Reused

| Input | Version / tag |
|---|---|
| `lab04/wbs.csv` | `v1.1`, tag `scope-v1.1` |
| `lab03/tailoring-decision-record.md` | `v1.0` (`lab-03`) |
| `lab03/scrum-setup.md` | `v1.0` (`lab-03`) |
| `lab03/project-profile.md` | `v1.0` (`lab-03`) |
| `lab02/moscow-list.md` | `v1.0` (`lab-02`) |
| `lab01/project-charter.md` | `v1.0` (`lab-01`) |

## Change Log

| Date | Version | Change |
|---|---|---|
| `2026-12-15` | `v0.1` | Task 1 activity list, milestones, and `check.py` added |
| `2026-12-15` | `v0.2` | Tasks 2 & 3 PERT estimates, AoN network, CPM table, and critical path analysis added |
| `2026-12-16` | `v1.0` | schedule baseline v1.0 added; MVP milestone moved to week 10; reserve of 5 days before the pilot |
