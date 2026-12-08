# ICU Bed Optimization on MIMIC-IV

A Business Intelligence course project (VNU University of Engineering and Technology) that analyses ICU admissions, discharges and length of stay (LOS) at a single academic hospital to support **bed and staff planning**. The deliverables are a Power BI dashboard, a constellation-schema data model and a slide deck with insights and recommended actions.

![Dashboard Overview](docs/images/dash_overview.png)

**Author:** Nguyễn Hữu Cảnh

---

## Problem

ICU beds are scarce, while admissions and length of stay (LOS) vary by hour, unit and patient group. When demand rises, patients may wait for a bed. The project asks:

> How should staff and beds be allocated when ICU admissions and discharges change by hour of day and by patient group?

Two goals follow from this:

1. **Staffing schedule:** align staff with the hours when patients enter and leave the ICU.
2. **Bed utilisation:** use ICU beds more effectively across units and patient groups.

## Data

- **Source:** [MIMIC-IV](https://physionet.org/content/mimiciv/) (PhysioNet), Beth Israel Deaconess Medical Center, Boston, 2008–2022.
- **Scope:** 86,918 ICU stays in 7 ICU units: MICU, SICU, TSICU, CVICU, CCU, MICU/SICU and Neuro SICU (77 beds in total).
- **Privacy shift:** dates are shifted randomly per patient; time of day is preserved. Hour-of-day analysis is therefore valid, while calendar-year trends are not.
- **Bed counts:** MIMIC-IV has no per-unit capacity. The total of 77 ICU beds comes from published BIDMC sources; the split across units is the team's estimate.

> **Data are not included in this repository.** MIMIC-IV is credentialed-access data and its data use agreement forbids redistribution, including derived patient-level tables. To reproduce the work, request access on PhysioNet (CITI training + data use agreement).

## Data model

A **constellation (fact constellation) schema**: two fact tables of different grain that share conformed dimensions.

![ICU Data Model - Fact Constellation Schema](docs/images/data_model.png)

| Table | Type | Grain / content |
|---|---|---|
| `fact_icu_stay` | Fact | One row per ICU stay |
| `fact_occupancy_hourly` | Fact | One row per care unit × date × hour (admits, discharges, occupied hours, census) |
| `dim_date`, `dim_hour`, `dim_careunit` | Dimension (shared by both facts) | Calendar, hour of day / shift, unit and bed capacity |
| `dim_patient`, `dim_admission`, `dim_diagnosis` | Dimension (for `fact_icu_stay`) | Patient profile, hospital admission, primary diagnosis |
| `corr_los` | Standalone | Spearman correlation of 24-hour features with LOS (one row per feature) |
| `_Measures` | Standalone | Container table for DAX measures |

`corr_los` and `_Measures` are intentionally left outside the schema relationships: the first is an aggregated result table with no key to join, the second holds no data.

## Dashboard

Power BI report (`dashboard.pbix`, 8 pages): Overview, By hour, Length of stay, Patient flow, Patient profile, Statistical analysis, plus two hidden drill-through pages (diagnosis group detail, unit detail). Requires Power BI Desktop on Windows.

### 1. Overview

![Dashboard Overview](docs/images/dash_overview.png)

### 2. Patient Flow

![Patient Flow](docs/images/dash_patient_flow.png)

### 3. Hourly Capacity and Demand

![Hourly Capacity and Demand](docs/images/dash_hourly.png)

### 4. Length of Stay

![Length of Stay Analysis](docs/images/dash_los.png)

### 5. Patient Profile

![Patient Profile](docs/images/dash_patient_profile.png)

### 6. Statistical Analysis

![Statistical Analysis](docs/images/dash_stats.png)

## Key findings

| Topic | Finding |
|---|---|
| Admission type | 87.5% of stays (76,067) are unscheduled (emergency, urgent, observation); only 12.5% (10,851) could be scheduled. Rescheduling alone cannot relieve the ICU much. |
| Overload risk | Modelling bed demand as $X \sim \text{Poisson}(\lambda)$ with $\lambda = 0.8c$ for a unit of $c$ beds, $P(X > c)$ is about 15.0% for 16 beds and 19.7% for 8 beds. Small units need a larger spare margin to reach the same risk. |
| Time of day | Admissions are lowest at 04:00–07:00 and rise from 08:00. Discharges concentrate in the late afternoon (about 14 thousand at 18:00). On average 62.11 beds are in use across the 7 units at the 12:00 peak. |
| Unit differences | At 12:00 MICU is at about 91% occupancy versus about 70% for CVICU. |
| Long stays | Stays of 7+ days are about 11% of stays but use about 46% of bed-hours. Mean LOS is 3.5 days, median 1.92 days. |
| Risk factors for long stays | Spearman correlation with LOS: lower GCS has the strongest association (verbal ρ = −0.38, eye −0.30, motor −0.26); higher BUN (+0.17) and creatinine (+0.14) are weaker. |

## Recommended actions

- **Hospital management:** cross-train nurses between compatible ICUs (for example MICU and MICU/SICU).
- **Physicians:** from day 1, flag stays with low GCS or high BUN / creatinine and use the list to forecast bed use, so that transfer and discharge meetings can be held in time.
- **Nursing:** complete transfers and discharges that are already ordered before 12:00 to reduce the noon peak, and add nurses in the 14:00–18:00 window.

## Limitations

- Single hospital; results may not generalise.
- Per-unit bed capacity is estimated.
- The Poisson model is a simplification (ignores hourly and seasonal variation).
- Correlations are weak to moderate (|ρ| ≤ 0.38) and show **association, not causation**. GCS verbal score partly reflects intubation. Use them for screening only.

## Repository layout

```text
.
ICU_Operations/
├── docs/
│   └── images/
│       ├── data_model.png
│       ├── dash_overview.png
│       ├── dash_patient_flow.png
│       ├── dash_hourly.png
│       ├── dash_los.png
│       ├── dash_patient_profile.png
│       └── dash_stats.png
├── README.md
├── dashboard.pbix
└── BI Slide.pptx
```

The Power BI file and Parquet tables are not committed because they contain MIMIC-IV derived data.

## Acknowledgements

- Johnson, A. et al. *MIMIC-IV*. PhysioNet.
- Iapichino, G. et al. (2005) on ICU occupancy above 80% and mortality.
- Abuhasira et al. (2022) and the BIDMC Critical Care pages, used for ICU bed counts.
