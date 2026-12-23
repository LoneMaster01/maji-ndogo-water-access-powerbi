# Maji Ndogo Water Access — Executive Power BI Dashboard

Interactive multi-page Power BI report analyzing national water infrastructure, shared-tap queue bottlenecks, well contamination, water-collection safety, **$146.7M capital upgrade budgeting**, **provincial drill-through allocation**, and **4-year public execution & vendor cost forensics** across Maji Ndogo (~28 million citizens).

Developed as an applied data visualization capstone during the **ALX Data Science Program**, translating complex relational survey data into an executive decision-support dashboard.

*(Companion project to my [Maji Ndogo SQL Analysis](https://github.com/LoneMaster01/maji-ndogo-water-analysis.git), which covers the initial database auditing, forensic corruption analysis, and engineering job prioritization.)*

---

## Problem Statement

Field teams surveyed tens of thousands of water sources across five provinces (**Akatsi**, **Amanzi**, **Hawassa**, **Kilimani**, and **Sokoto**). Leadership needed a unified, self-service report to answer seven operational, financial, and accountability questions:

1. **Access & Infrastructure:** Which provinces and towns rely most heavily on unsafe or broken water sources?
2. **Queue Burden:** Who bears the brunt of long wait times, and when do queues peak?
3. **Water Quality:** How is chemical vs. biological contamination distributed across wells?
4. **Collector Safety:** Where and when are water collectors most vulnerable to crime?
5. **Capital Planning:** How much funding is required to deliver universal basic water access, and how does the cost split across rural vs. urban areas and improvement types?
6. **Provincial Allocation:** How should provincial leaders allocate budgets across individual towns and infrastructure repairs?
7. **Execution Transparency & Cost Forensics:** Are contractors delivering on time and on budget, and where can costs be reduced without penalizing teams working in harsh rural terrain?

---

## Data Modeling & Preparation (Power Query & Model View)

Rather than relying on a single flat table, this report integrates multiple fact and dimension tables (`visits`, `location`, `water_source`, `well_pollution`, `queue_composition`, `water_source_related_crime`, `infrastructure_cost`, `project_progress`, and `vendors`) into a **multi-star schema**:

- **Header & Column Cleanup (Power Query):** Promoted malformed headers on `location`, removed redundant index columns (`Column1`) from `queue_composition` and `water_source_related_crime`, and extracted `day_name` and `hour_of_day` columns from timestamps for temporal analysis.
- **Resolving Many-to-Many Relationships:** Linked `water_source_related_crime` (`loc_id`) through `location` (`location_id`) rather than directly to `visits`, avoiding ambiguous many-to-many filtering across 10 years of historical crime records.
- **Filter Propagation:** Configured single-directional filtering on 1-to-many relationships to preserve model integrity, with targeted bi-directional filtering between `visits` and `water_source` so provincial slicers dynamically filter source types.
- **Phase 4 Schema Refresh & Optimization:** Pruned unused legacy columns/tables (`queue_composition`, `water_source_related_crime`) for performance, introduced `vendors` and `date_started` / `date_of_completion` tracking, and updated town-level matching (`CONTAINSSTRING(..., "Rural")`) after rural regions were appended with province names.

### Key DAX Architecture (Phases 3–4)

- **Rural Cost Adjustment (+50%):** Accounted for higher logistics, fuel, and transport costs in rural regions via `Rural_adjusted_cost = infrastructure_cost[unit_cost_USD] * 1.5`.
- **UN-Aligned Basic Water Access Classification:** Built a calculated queue-time aggregation (`Average_queue_time`) per `source_id`, classifying every source as **`Basic Access`** (clean wells, `tap_in_home`, or `shared_tap` with average queue `< 30 min`) vs. **`Below Basic Access`**.
- **Improvement Aggregation:** Consolidated `Install 1–8 taps nearby` into `Install public tap(s)*` and shortened `Diagnose local infrastructure` to `Repair Infrastructure` via `Aggregated_improvements` for cleaner executive charts.
- **Solving Town-Level Filter Leakage (`ISFILTERED` + `TREATAS`):** Because `project_progress` only contains sources requiring upgrades (connected 1-to-1 bi-directionally to `water_source`), slicing by `date_of_completion` or `town` initially wiped out already-clean baseline sources—returning `0.92%` for Serowe on Day 1 and `9087.10%` in Year 1. Updating both `[population_with_basic_access]` and `[total_population]` with `ISFILTERED('project_progress'[town])`, `ALL('project_progress')`, and `TREATAS(SelectedTowns, 'location'[town_name])` ensured local drill-downs dynamically compare against each town's true total population (e.g., **56.72%** for Serowe on Day 1) without losing the **33.59%** / **47.83%** / **100.00%** national benchmarks.
- **Cumulative Spend & Budget KPIs:** Built running-total measures (`cumulative_cost` and `cumulative_budget`) filtering out blank completion dates (`NOT(ISBLANK(...))`) and configured the KPI visual trend axis to **Low is good** so budget overruns immediately flag red.

---

## Dashboard Pages & Key Insights

### Phase 1–2: Survey Diagnostics & Risk Analysis

#### Page 1 — National Water Access & Infrastructure
![National Water Access Overview](images/01_water_sources.png)

- **Rural Concentration:** **63.85%** of Maji Ndogo's ~28M population lives in rural areas, increasing repair and logistics complexity.
- **High-Risk Reliance:** Over **17,000 wells** make up **43%** of all water sources, while shared taps and broken home taps carry the heaviest population burden.
- **Town-Level Hotspots:** Towns such as **Harare**, **Amina**, and **Lusaka** account for the highest concentration of water sources requiring intervention.

---

#### Page 2 — Shared-Tap Queue Times & Gender Burden
![Shared-Tap Queue Times](images/02_queue_times.png)

- **Disproportionate Gender Burden:** Nationally, **women bear 66%** of total time spent queuing at shared taps (compared to **24% men** and **10% children**).
- **The Amanzi Reversal:** Filtering to **Amanzi** reveals a sharp demographic flip—men make up the majority of shared-tap queues in Amanzi, directly correlating with lower female crime victimization in that province.
- **Weekend Bottlenecks:** Average shared-tap wait times spike to **246 minutes on Saturdays** (nearly triple Sunday's **82 minutes**), with **Kilimani (1.01M mins)** and **Akatsi (0.85M mins)** carrying the highest cumulative wait burden.

---

#### Page 3 — Well Contamination & Water Quality
![Well Contamination Analysis](images/03_well_pollution.png)

- **Widespread Contamination:** Out of **17.4K tested wells**, **72% (12.5K)** are unsafe—split between **chemical contamination (41% / 7.1K)** and **biological contamination (31% / 5.4K)**. Only **28% (4.9K)** meet clean water standards.
- **The Akatsi Anomaly:** While **Akatsi** maintains one of the highest shares of clean wells, biological contamination is minimal—meaning nearly all of Akatsi's polluted wells require **chemical treatment (RO filters)** rather than biological (UV) filtration.

---

#### Page 4 — Water-Collection Crime & Safety Risk
![Crime Related to Water Collection](images/04_crime_analysis.png)

- **Gender Disparity:** Women account for **64%** of victims in water-collection-related crimes—more than double the risk faced by men—with **harassment** and **sexual assault** representing the most frequent offenses.
- **High-Risk Windows:** Crime incidents surge on **Fridays and Saturdays** and peak late at night around **22:00**, underscoring the safety urgency of reducing queue wait times and expanding nearby water access.

---

### Phase 3: Capital Budget Planning & Provincial Drill-Throughs

#### Page 5 — National Survey & Budget Overview

Interactive **Province** and **Improvements** bookmark toggle buttons allow leadership to switch between regional funding allocation and intervention-level costs without crowding the canvas.

![National Survey and Budget Overview — Province View](images/05_national_overview.png)

![National Survey and Budget Overview — Improvements View](images/05b_national_improvements.png)

- **Current Basic Water Access:** **34%** (UN-aligned baseline)
- **Total Upgrade Budget Required:** **$146.7M** across **25,398** planned upgrades serving **27.628M** citizens *(the Improvements view summarizes the 18.359M citizens directly linked to active upgrade projects)*
- **Projected Access Improvement:** **+66%** toward universal basic water access

| Improvement Type | Planned Upgrades (Qty) | Allocated Budget (USD) |
| :--- | :---: | :---: |
| Install public tap(s)* | 3,696 | $43.0M |
| Install RO filter | 7,093 | $40.0M |
| Drill well | 3,379 | $38.9M |
| Install UV and RO filter | 5,374 | $22.3M |
| Repair Infrastructure | 5,856 | $2.6M |
| **Total** | **25,398** | **$146.7M** |

*\*Aggregated across 1–8 public tap installations.*

---

#### Page 6 — Provincial Drill-Through Allocation

Each province features a dedicated drill-through page with a back-navigation button, town-level **Cost per Citizen**, improvement breakdown, budget donut chart, rural vs. urban spending split, and a custom **Provincial Diagnostic Note**.

| Province | Basic Access | Total Budget | Projects (Qty) | Cost / Citizen | Rural vs. Urban Budget |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Sokoto** | 31% | **$40.2M** | 5,603 | $6.95 | $32.1M Rural / $8.1M Urban |
| **Kilimani** | 28% | **$39.2M** | 6,700 | $5.96 | $28.3M Rural / $10.9M Urban |
| **Akatsi** | 37% | **$31.4M** | 4,963 | $5.23 | $27.5M Rural / $3.9M Urban |
| **Hawassa** | 30% | **$22.6M** | 4,384 | $5.87 | $17.9M Rural / $4.6M Urban |
| **Amanzi** | 41% | **$13.4M** | 3,748 | $2.47 | $6.6M Rural / $6.8M Urban |

**Sokoto — Highest Budget & Rural Drilling Concentration**  
Sokoto carries the largest upgrade budget (**$40.2M** across 5,603 projects) with **80%** concentrated in rural areas (**$32.1M**), driven by deep well drilling (**$19.8M**) and RO filtration (**$7.1M**).  
![Sokoto Provincial Drill-Through](images/06a_provincial_sokoto.png)

**Kilimani — Largest Population & Highest Project Volume**  
Kilimani serves the largest population (**6.58M**) and requires the highest project volume (**6,700** upgrades; **$39.2M**), balancing urban tap expansions with rural filtration.  
![Kilimani Provincial Drill-Through](images/06b_provincial_kilimani.png)

**Akatsi — Rural Tap & Contaminated Well Priority**  
Akatsi requires **$31.4M** across 4,963 upgrades, heavily concentrated in rural communities (**$27.5M**) reliant on shared taps and chemically contaminated wells.  
![Akatsi Provincial Drill-Through](images/06c_provincial_akatsi.png)

**Hawassa — High Per-Capita Access Gains**  
Hawassa requires **$22.6M** across 4,384 projects, where targeted public tap installations (**$6.2M**) and infrastructure repairs drive strong per-capita access gains.  
![Hawassa Provincial Drill-Through](images/06d_provincial_hawassa.png)

**Amanzi — Lowest Budget & Urban Infrastructure Focus**  
Amanzi has the lowest budget requirement (**$13.4M** across 3,748 projects) and a high urban share (**$6.8M** urban vs. **$6.6M** rural), making broken home-tap infrastructure repair the top priority (**2,048** repairs).  
![Amanzi Provincial Drill-Through](images/06e_provincial_amanzi.png)

---

### Phase 4: Public Transparency, Execution Tracking & Vendor Forensics

Designed as a **reusable, refresh-ready tracking system** using three linked `.pbix` snapshots (`public_dashboard_day1.pbix`, `public_dashboard_year1.pbix`, and `public_dashboard_year4_final.pbix`)—updating seamlessly from Day 1 through Year 1 and project completion without rebuilding visuals.

#### 4-Year Execution Summary (Day 1 → Year 1 → Year 4 Final)

| Metric | Day 1 (`1/1/2023`) | Year 1 (`1/3/2024`) | Year 4 Final (`12/7/2027`) |
| :--- | :---: | :---: | :---: |
| **Basic Water Access** | 33.59% | 47.83% | **100.00%** |
| **Project Complete** | 0% (29 jobs) | 22% (5,488 jobs) | **100% (25,398 jobs)** |
| **Citizens Helped** | 11K | 3.94M | **18.36M** |
| **Sources Remaining** | 25,369 | 19,910 | **0** |
| **Actual Spend vs. Budget** | $131.91K / $128.45K | $33.79M / $30.52M | **$154.49M / $146.74M** |
| **Overrun Rate (%)** | +2.70% | +10.69% | **+5.29%** *(cut in half)* |
| **Avg Job Duration** | — | 5.2 days | **4.7 days** *(-0.5 days)* |
| **Rural / Urban Avg Cost** | — | $8,719 / $4,742 (1.84x) | **$7,314 / $3,966 (1.84x)** |

---

#### Day 1 Launch Checkpoint (`12/31/2022` – `1/1/2023`)

![Day 1 National Execution Overview](images/07_day1_execution_overview.png)

- **Early Budget Warning on Day 1:** With less than **0.12%** of projects complete (**29** sources), spending already exceeded budget by **2.7%** (**$131.91K** actual vs. **$128.45K** budget).
- **Heavy Early Concentration:** **$129.51K** (**98.2%**) of Day 1 expenditure went into `Install RO filter`, with **Sokoto ($46.81K)** and **Akatsi ($44.95K)** absorbing **~70%** of initial spending.

**Town-Level Validation — Serowe (Hawassa) Drill-Down**  
Validating the `ISFILTERED` + `TREATAS` DAX fix: selecting **Serowe** isolates its **1** completed job (**1%** of 129 sources, **$384.20** vs. **$350** budget, **940** citizens helped) while retaining its existing baseline water access to show **56.72%** local basic access (compared to Serowe's own population, not the national denominator).  
![Day 1 Serowe Town Drill-Down Check](images/07b_day1_serowe_check.png)

---

#### Year 1 Checkpoint & Forensic Diagnosis (`12/31/2022` – `1/3/2024`)

![Year 1 National Execution Overview](images/08a_year1_execution_overview.png)

![Year 1 Contractor Cost Variance & Overrun Audit](images/08b_year1_vendor_forensics.png)

![Year 1 Cost Drivers & Rural/Urban Analysis](images/08c_year1_cost_drivers.png)

- **Systemic Year 1 Overrun:** Basic water access surged from **33.59%** to **47.83%** (**3.94M** citizens helped, **22%** complete), but cumulative spending climbed to **$33.79M** vs. **$30.52M** budget (**+$3.26M / +10.69%** overrun—nearly **4x** Day 1's rate).
- **Why Raw Vendor Rankings Mislead:** **`ERI893`** appeared #3 in total dollar overrun (**+$115.29K**), yet completed **192 jobs**—the highest volume among top teams—at just **+9.53%** variance. By contrast, **`OW290`** completed **47 fewer jobs (145)** with nearly the same overrun (**+$113.16K / +16.34%**).
- **The Rural & Duration Multipliers:** Rural jobs averaged **$8,719** vs. **$4,742** urban (**1.84x**, above the budgeted **1.5x** multiplier). Longer jobs drove costs sharply upward—from **$4,956** (`1–7 days`) to **$17,389** (`22+ days`, **>3.5x** baseline)—revealing travel distance between projects as the actionable lever for contractors.

---

#### Year 4 Final Update — *"Did It Work?"* (`12/31/2022` – `12/7/2027`)

![Year 4 Final National Execution Overview](images/09a_year4_execution_overview.png)

![Year 4 Final Contractor Cost Variance & Overrun Audit](images/09b_year4_vendor_forensics.png)

![Year 4 Final Cost Drivers & Rural/Urban Analysis](images/09c_year4_cost_drivers.png)

- **Universal Basic Water Access Achieved:** All **25,398** upgrades completed (**0** remaining), helping **18.36M** citizens and lifting Maji Ndogo to **100.00%** basic water access.
- **Overrun Rate Cut in Half:** Contractor travel-optimization guidance lowered average job duration from **5.2** to **4.7 days**, cutting the national overrun rate from **+10.69%** down to **+5.29%** (**$154.49M** actual vs. **$146.74M** budget; **+$7.76M** net overrun).
- **Provincial Turnaround vs. Sokoto Terrain:** Every province reduced its overrun rate dramatically—**Akatsi** fell from **+10.66% → +2.16%**, **Kilimani** from **+8.34% → +2.79%**, and **Hawassa** from **+9.21% → +3.02%**. Only **Sokoto** remained double-digit (**+11.70%**, down from **+14.05%**), confirming its road/logistics burden was underestimated in the original budget.
- **Vendor Context Validated:** Expanding **`MBS605`** proves **219 of their 225 jobs** were in harsh rural **Sokoto** (and 6 in Kilimani) at **+7.30%** variance, while **`ERI893`** finished **604 jobs** at **+9.49%**—demonstrating why context-aware analytics prevented firing top-performing teams.
- **Structural Rural Ratio Confirmed:** Both rural (**$8,719 → $7,314**) and urban (**$4,742 → $3,966**) job averages dropped sharply, while the rural/urban ratio held steady at exactly **1.84x**.

---

## Design & UX Decisions

- **Executive Dark-Mode System:** Built on a `#0D1B2A` canvas with `#1B263B` / `#132238` cards and a semantic 5-color palette (`#2DD4BF` Teal for clean/completed metrics, `#FB7185` Coral for overruns/high-risk alerts, `#F59E0B` Amber for secondary warnings, `#3B82F6` Blue, and `#A78BFA` Violet).
- **Interactive Navigation & Bookmarks:** Synchronized province pill buttons (`Akatsi`, `Amanzi`, `Hawassa`, `Kilimani`, `Sokoto`), a **Province / Improvements** bookmark toggle, and drill-through navigation with one-click back buttons across all five provinces.
- **Diagnostic Storytelling:** Added concise **Provincial Diagnostic Note** callouts, **Actual vs. Budget** KPI indicators (`Low is good`), and duration-bucket visuals so executives grasp the root cause in seconds without hunting through raw tables.

---

## Tools & Skills Demonstrated

- **Power BI Desktop:** Multi-star data modeling, relationship cardinality & cross-filter management, interactive button slicers, bookmark toggles, drill-through pages, dynamic KPI cards, shape maps, and executive visual storytelling.
- **DAX:** Filter-context engineering (`ISFILTERED`, `TREATAS`, `ALLEXCEPT`, `ALL`), conditional UN access classification (`IF`, `AND`, `CONTAINSSTRING`), cumulative time-intelligence measures (`cumulative_cost`, `cumulative_budget`), and dynamic formatting (`FORMAT`).
- **Power Query (M):** Header promotion, schema cleanup, data-source migration across incremental snapshots, timestamp feature extraction (`day_name`, `hour_of_day`), and model optimization.

---

## Author

**Sheriff Balogun** — Civil Engineer & Data Analyst (ALX Data Science Fellow)  
[LinkedIn](https://www.linkedin.com/in/sheriff-o-balogun) | [SQL Repository](https://github.com/LoneMaster01/maji-ndogo-water-analysis.git)

Note: Raw ALX dataset files and .pbix workbooks are omitted to respect program data-sharing guidelines; all modeling, DAX logic, and visual outputs are documented above.
