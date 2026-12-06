# Maji Ndogo Water Access — Executive Power BI Dashboard

Interactive multi-page Power BI report analyzing national water infrastructure, shared-tap queue bottlenecks, well contamination, and water-collection safety across Maji Ndogo (~28 million citizens).

Developed as an applied data visualization capstone during the **ALX Data Science Program**, translating complex relational survey data into an executive decision-support dashboard.

*(Companion project to my [Maji Ndogo SQL Analysis] https://github.com/LoneMaster01/maji-ndogo-water-analysis.git, which covers the initial database auditing, forensic corruption analysis, and engineering job prioritization.)*

## Problem Statement

Field teams surveyed tens of thousands of water sources across five provinces (**Akatsi**, **Amanzi**, **Hawassa**, **Kilimani**, and **Sokoto**). Leadership needed a unified, self-service report to answer four operational questions:

1. **Access & Infrastructure:** Which provinces and towns rely most heavily on unsafe or broken water sources?
2. **Queue Burden:** Who bears the brunt of long wait times, and when do queues peak?
3. **Water Quality:** How is chemical vs. biological contamination distributed across wells?
4. **Collector Safety:** Where and when are water collectors most vulnerable to crime?

---

## Data Modeling & Preparation (Power Query & Model View)

Rather than relying on a single flat table, this report integrates multiple fact and dimension tables (`visits`, `location`, `water_source`, `well_pollution`, `queue_composition`, and `water_source_related_crime`) into a **multi-star schema**:

* **Header & Column Cleanup (Power Query):** Promoted malformed headers on `location`, removed redundant index columns (`Column1`) from `queue_composition` and `water_source_related_crime`, and extracted `day_name` and `hour_of_day` columns from timestamps for temporal analysis.
* **Resolving Many-to-Many Relationships:** Linked `water_source_related_crime` (`loc_id`) through `location` (`location_id`) rather than directly to `visits`, avoiding ambiguous many-to-many filtering across 10 years of historical crime records.
* **Filter Propagation:** Configured single-directional filtering on 1-to-many relationships to preserve model integrity, with targeted bi-directional filtering between `visits` and `water_source` so provincial slicers dynamically filter source types.

---

## Dashboard Pages & Key Insights

### Page 1 — National Water Access & Infrastructure
![National Water Access Overview](images/01_water_sources.png)

* **Rural Concentration:** **63.85%** of Maji Ndogo's ~28M population lives in rural areas, increasing repair and logistics complexity.
* **High-Risk Reliance:** Over **17,000 wells** make up **43%** of all water sources, while shared taps and broken home taps carry the heaviest population burden.
* **Town-Level Hotspots:** Towns such as **Harare**, **Amina**, and **Lusaka** account for the highest concentration of water sources requiring intervention.

---

### Page 2 — Shared-Tap Queue Times & Gender Burden
![Shared-Tap Queue Times](images/02_queue_times.png)

* **Disproportionate Gender Burden:** Nationally, **women bear 66%** of total time spent queuing at shared taps (compared to **24% men** and **10% children**).
* **The Amanzi Reversal:** Filtering to **Amanzi** reveals a sharp demographic flip—men make up the majority of shared-tap queues in Amanzi, directly correlating with lower female crime victimization in that province.
* **Weekend Bottlenecks:** Average shared-tap wait times spike to **246 minutes on Saturdays** (nearly triple Sunday's **82 minutes**), with **Kilimani (1.01M mins)** and **Akatsi (0.85M mins)** carrying the highest cumulative wait burden.

---

### Page 3 — Well Contamination & Water Quality
![Well Contamination Analysis](images/03_well_pollution.png)

* **Widespread Contamination:** Out of **17.4K tested wells**, **72% (12.5K)** are unsafe—split between **chemical contamination (41% / 7.1K)** and **biological contamination (31% / 5.4K)**. Only **28% (4.9K)** meet clean water standards.
* **The Akatsi Anomaly:** While **Akatsi** maintains one of the highest shares of clean wells, biological contamination is minimal—meaning nearly all of Akatsi's polluted wells require **chemical treatment (RO filters)** rather than biological (UV) filtration.

---

### Page 4 — Water-Collection Crime & Safety Risk
![Crime Related to Water Collection](images/04_crime_analysis.png)

* **Gender Disparity:** Women account for **64%** of victims in water-collection-related crimes—more than double the risk faced by men—with **harassment** and **sexual assault** representing the most frequent offenses.
* **High-Risk Windows:** Crime incidents surge on **Fridays and Saturdays** and peak late at night around **22:00**, underscoring the safety urgency of reducing queue wait times and expanding nearby water access.

---

## Design & UX Decisions

* **Executive Dark-Mode System:** Built on a `#0D1B2A` canvas with `#1B263B` cards and a semantic 5-color palette (`#2DD4BF` Teal for clean/functional metrics, `#FB7185` Coral for high-risk/peak alerts, `#F59E0B` Amber for secondary warnings, `#3B82F6` Blue, and `#A78BFA` Violet).
* **Interactive Province Pill Slicers:** Replaced repetitive oversized maps with synchronized province pill buttons (`Akatsi`, `Amanzi`, `Hawassa`, `Kilimani`, `Sokoto`) and dynamic KPI cards so decision-makers can compare any province against national benchmarks in one click.

---

## Tools & Skills Demonstrated

* **Power BI Desktop:** Multi-star data modeling, relationship cardinality & cross-filter management, interactive button slicers, dynamic KPI cards, shape maps, and executive visual storytelling.
* **Power Query (M):** Header promotion, schema cleanup, timestamp feature extraction (`day_name`, `hour_of_day`), and data type standardization.

*(Note: This repository covers Phases 1–2 of the visualization build. Phase 3–4 updates—including custom DAX measures, infrastructure repair budgeting, and project completion tracking—will be committed as the next milestone.)*

## Author

**Sheriff Balogun** — Civil Engineer & Data Analyst (ALX Data Science Fellow)  
[LinkedIn](https://www.linkedin.com/in/sheriff-o-balogun) | [SQL Repository] https://github.com/LoneMaster01/maji-ndogo-water-analysis.git
