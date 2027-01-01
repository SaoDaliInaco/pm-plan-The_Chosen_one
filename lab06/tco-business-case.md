# Business Case · Build Realtime Quiz or Subscribe to a SaaS Quiz Tool

All tables below are computed with live formulas in the `tco` sheet of [estimate.xlsx](file:///C:/Users/M/OneDrive/Documents/ITC/Year3_sem1/IT%20Project%20Management/Lab/Lab-groupwork/pm-plan-The_Chosen_one/lab06/estimate.xlsx) using our Task 2 build cost of **6,460 USD** (accuracy class: **Budgetary, −15% / +30%** for the 3-year forecast horizon).

## 1. Total Cost of Ownership, 3 Years

| Option A: build and self-host | Year 1 | Year 2 | Year 3 | 3-Year Total |
| :--- | ---: | ---: | ---: | ---: |
| Development (Task 2 estimate, incl. 4 mo hosting & Y1 domain) | 6,460 | 0 | 0 | 6,460 |
| Hosting (25 USD/mo: 8 mo Y1, 12 mo Y2–Y3) & domain (15 USD/yr from Y2) | 200 | 315 | 315 | 830 |
| Maintenance (student assistant @ 5 USD/h: 40 h, 80 h, 80 h) | 200 | 400 | 400 | 1,000 |
| **Total A (USD)** | **6,860** | **715** | **715** | **8,290** |

| Option B: SaaS, 10 instructor seats | Year 1 | Year 2 | Year 3 | 3-Year Total |
| :--- | ---: | ---: | ---: | ---: |
| Subscription (10 seats × 17 USD/seat/mo × 12 mo) | 2,040 | 2,040 | 2,040 | 6,120 |
| Onboarding & training (20 lecturer h × 20 USD/h) | 400 | 0 | 0 | 400 |
| **Total B (USD)** | **2,440** | **2,040** | **2,040** | **6,520** |

## 2. Cumulative Cost and Chart

| Cumulative TCO (USD) | End of Year 1 | End of Year 2 | End of Year 3 |
| :--- | ---: | ---: | ---: |
| Option A (build and self-host) | 6,860 | 7,575 | 8,290 |
| Option B (SaaS, 10 seats) | 2,440 | 4,480 | 6,520 |
| Net difference (B − A) | −4,420 | −3,095 | −1,770 |

```mermaid
xychart-beta
    title "Cumulative 3-Year TCO (USD): Build (bars) vs. SaaS (line)"
    x-axis ["Year 1", "Year 2", "Year 3"]
    y-axis "USD" 0 --> 9000
    bar [6860, 7575, 8290]
    line [2440, 4480, 6520]
```

**Crossing point:** With the `6,460 USD` build estimate, the cumulative TCO lines **do not cross within the 3-year horizon** — Option A remains **1,770 USD** more expensive than Option B at the end of Year 3 (at the recurring savings rate of `1,325 USD/year`, they would only cross during **Year 5, around month 52**).

## 3. ROI, Payback, and NPV (Step by Step)

**1. Return on Investment (ROI) of building vs. SaaS:**

$$\text{ROI} = \frac{\text{SaaS cost avoided} - \text{TCO of A}}{\text{TCO of A}} = \frac{6,520 - 8,290}{8,290} = \frac{-1,770}{8,290} = -21.4\%$$

**2. Payback period (months):**
- At end of Year 1: A is `6,860 − 2,440 = 4,420 USD` behind B.
- Yearly recurring saving in Year 2 and Year 3: `2,040 − 715 = 1,325 USD/year` (`110.42 USD/month`).
- At end of Year 2: A is `7,575 − 4,480 = 3,095 USD` behind B.
- At end of Year 3: A is `8,290 − 6,520 = 1,770 USD` behind B.
- Remaining gap beyond 36 months: `1,770 / 110.42 = 16.0 months` → **never pays back within 3 years** (theoretical break-even is **~52.0 months**, or ~4.3 years, assuming constant maintenance and seat pricing).

**3. Net Present Value (NPV) at 10% discount rate (net cash flows `B − A`):**
- Year 1 net cash flow: `2,440 − 6,860 = −4,420 USD` → PV = `−4,420 / 1.10¹ = −4,018.18 USD`
- Year 2 net cash flow: `2,040 − 715 = +1,325 USD` → PV = `1,325 / 1.10² = +1,095.04 USD`
- Year 3 net cash flow: `2,040 − 715 = +1,325 USD` → PV = `1,325 / 1.10³ = +995.49 USD`
- **NPV (10%)** = `−4,018 + 1,095 + 995 =` **−1,928 USD**

*(Reference cross-check: if the build cost were the `3,600 USD` reference figure instead of `6,460 USD`, Total A = `5,430 USD`, Total B = `6,520 USD`, **ROI = +20.1%**, **payback = 26.1 months** (~2.1 months into Year 3), and **NPV = +672 USD**.)*

## 4. Sensitivity Analysis

| Scenario | TCO A (3 yr) | TCO B (3 yr) | ROI | Payback | NPV (10%) |
| :--- | ---: | ---: | ---: | :---: | ---: |
| Base case (6,460 build, 10 seats × 17 USD) | 8,290 | 6,520 | −21.4% | Never (> 36 mo, ~52 mo) | −1,928 |
| Low seat price (10 seats × 12 USD/mo) | 8,290 | 4,720 | −43.1% | Never (> 36 mo, ~95 mo) | −3,420 |
| High seat price (10 seats × 25 USD/mo) | 8,290 | 9,400 | **+13.4%** | **30.2 mo** (~6.2 mo into Y3) | **+460** |
| Fewer seats (5 seats × 17 USD/mo) | 8,290 | 3,460 | −58.3% | Never (> 36 mo, ~226 mo) | −4,464 |
| *Reference build (3,600 build, 10 seats × 17 USD)* | *5,430* | *6,520* | *+20.1%* | *26.1 mo (~2.1 mo into Y3)* | *+672* |

**Decisive input:** **SaaS seat count and monthly seat price** (total annual SaaS spend = `seats × price × 12`) single-handedly decide whether building pays back. If the department needs 10 seats at 25 USD/seat/month (or expands beyond 10 instructors), building produces a positive `+13.4%` ROI and pays back in **30 months**; if only 5 seats are needed or a 12 USD/seat education discount applies, SaaS beats building by **3,570 to 4,830 USD** over three years.

## 5. Non-Financial Benefits and Drawbacks

| Factor | Option A: Build and Self-Host | Option B: SaaS Quiz Tool |
| :--- | :--- | :--- |
| **Data ownership & privacy** | Full ownership of student quiz responses on the university VPS; no third-party data residency risk. | Data stored on vendor servers; subject to vendor privacy terms and potential export lock-in. |
| **Export formats** | Custom CSV and PDF exports tailored to ITC grading workflows and LMS import. | Fixed vendor export formats; advanced exports or API access often gated behind higher tiers. |
| **Seat limits** | Unlimited instructors and students with no per-seat licensing fees. | Strict per-seat billing; adding adjunct lecturers or TAs raises recurring cost immediately. |
| **Maintainer after graduation** | **High risk:** student team graduates after Year 1; handover relies on documentation and recruiting new student assistants. | **Low risk:** vendor handles patches, uptime, backups, and security updates continuously. |
| **Learning outcome** | **High educational value:** authentic full-stack project (Spring Boot 4, WebSockets, CI/CD, Docker, load testing) for 4 ITC students. | Minimal engineering learning value; software is consumed as a commodity. |

## 6. Recommendation to the Head of the IT Department

On pure 3-year cash flow using our **6,460 USD** bottom-up build estimate, **building does not pay back within three years** (`ROI = −21.4%`, `NPV = −1,928 USD`, break-even around month 52), because SaaS **seat count and seat price** drive the financial comparison—SaaS is cheaper unless the department needs **10+ seats at ≥ 25 USD/seat/month** or grows beyond Year 3. However, because the **6,300 USD labour portion is notional student/lecturer effort** rather than an external cash invoice (actual project cash outlay is only **160 USD** plus ongoing VPS/domain bills of `315 USD/year`), **I recommend proceeding with Option A (build and self-host)** *provided* two conditions are met: (1) the department confirms a realistic **post-graduation maintenance owner** (student assistant budget + documented Git/Docker handover) before pilot sign-off, and (2) actual future instructor demand is expected to reach **10+ seats or exceed 3 years of use**; if the department only expects 5 instructors and wants zero maintenance risk, **subscribe to the SaaS option** instead.
