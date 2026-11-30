# Growth Framework: Why Optimizing Acquisition Wasn't Enough

### A complete, integrated growth analytics framework for a Brazilian streaming platform

> *"Our media team optimized acquisition. CAC dropped 22%. New subscribers grew 18%. But the total base stopped growing. Where is the money going?"*  
> — CFO, NowStream, Q3 planning meeting

---

## The Platform

**NowStream** is a fictional Brazilian streaming platform with 800k active subscribers, operating for 4 years, with a mix of national and international content. All data in this repository is synthetic but calibrated to reflect realistic patterns in the Brazilian streaming market.

---

## The Problem

The growth team did everything right on acquisition:

- Reallocated media budget toward lower-CAC channels
- Improved creative performance
- Reduced blended CAC by 22%
- Grew new subscriber volume by 18% YoY

**And yet — the active base did not grow.**

The math behind the stagnation:

```
Net base growth = New subscribers − Churned subscribers

If churn rate stays constant and acquisition volume grows 18%,
but churn was already consuming ~110% of new acquisition...

...the base stays flat regardless of how well you optimize media.
```

This repository documents how NowStream diagnosed this problem and built a framework to solve it — not just the acquisition layer, but the full growth system.

---

## The Framework

```
┌─────────────────────────────────────────────────────────────────┐
│                        GROWTH FRAMEWORK                         │
│                                                                 │
│  00. DIAGNOSE        → Where exactly is value leaking?          │
│                                                                 │
│  01. SEGMENT         → Who are the users worth fighting for?    │
│  02. ACTIVATE        → When does a user truly become a user?    │
│  03. RETAIN          → Who is about to leave — and why?         │
│                                                                 │
│  04. ACQUIRE RIGHT   → Are we buying users who actually stay?   │
│  05. ALLOCATE        → Where should the budget go now?          │
│  06. PRICE           → Are we capturing the value we deliver?   │
│                                                                 │
│  07. EXPERIMENT      → Does the intervention actually work?     │
│  08. DECIDE          → How does signal become decision?         │
│  09. CALIBRATE       → Did the model predict what happened?     │
└─────────────────────────────────────────────────────────────────┘
```

Each chapter answers one business question, produces one decision-ready output, and feeds the next chapter. No chapter is optional — removing one breaks the loop.

The loop closes at Chapter 09: calibration feeds back into Chapter 00's baseline for the next cycle. Every cycle, the models improve. Every cycle, the decisions get sharper.

```
00. Diagnose  →  01. Segment  →  02. Activate  →  03. Churn
        ↑                                              ↓
09. Calibrate  ←  08. Decide  ←  07. Experiment  ←  04. Acquire
                                                      ↓
                                               05. Allocate  →  06. Price
```

---

## What We Found: Executive Summary

| Chapter | Business Question | Key Finding |
|---|---|---|
| 00 | Where is value leaking? | Churn consuming 112% of monthly acquisition volume |
| 01 | Who are the users worth fighting for? | 3 segments: Champions (18%, R$819 LTV), At-Risk (31%, R$337 LTV), Lost (51%, R$122 LTV) |
| 02 | When does a user truly become a user? | ≥3 content items + ≥1 live session by D14 → 76% D60 retention vs 18% |
| 03 | Who is about to leave and why? | 398k subscribers flagged high-risk; top driver: no live content watched in D10–D14 |
| 04 | Are we buying users who actually stay? | 2 of 5 channels have positive iROAS; C (Connected TV, iROAS 3.4) and A (Social Video, iROAS 2.7) drive genuine lift |
| 05 | Where should the budget go now? | Reallocating spend to unsaturated channels (C, E) increases projected LTV by ~18% |
| 06 | Are we capturing the value we deliver? | Universal +25% price → −R$60.9M LTV (At-Risk + Lost elastic); Champions-only +25% → +R$33.9M |
| 07 | Does the retention intervention work? | Personalized live content push at D10 reduces at-risk churn 22%, p=4e-11 → **SCALE** |
| 08 | How does signal become decision? | 3-gate protocol (effect ≥ MDE, p < α, guardrail intact) processed 5 experiments: 3× Scale, 1× Iterate, 1× Kill |
| 09 | Did the model predict what happened? | Predicted 38k churns, actual 41k (+8%); root cause: Channel E new cohorts unmodeled; v2 model reduces gap to <3% |

---

## Quick Start

### Requirements

- Python 3.9+
- Jupyter (`pip install notebook` or use JupyterLab)

### Install dependencies

```bash
pip install pandas numpy scikit-learn matplotlib scipy lifelines
```

### Run a chapter

```bash
cd 03_churn
jupyter notebook churn_forecasting_intervention.ipynb
```

Or execute headlessly:

```bash
jupyter nbconvert --to notebook --execute 03_churn/churn_forecasting_intervention.ipynb \
  --output 03_churn/churn_forecasting_intervention.ipynb
```

### Run all chapters in order

```powershell
$chapters = @(
  "00_problem_statement/business_diagnosis.ipynb",
  "01_segmentation/behavioral_rfm_cohorts.ipynb",
  "02_activation/activation_moment_analysis.ipynb",
  "03_churn/churn_forecasting_intervention.ipynb",
  "04_acquisition/incrementality_geo_lift.ipynb",
  "05_attribution_mmm/mmm_budget_reallocation.ipynb",
  "06_pricing/pricing_elasticity_ltv.ipynb",
  "07_experimentation/ab_test_retention_intervention.ipynb",
  "08_decision_loop/signal_to_decision_protocol.ipynb",
  "09_impact_calibration/predicted_vs_actual.ipynb"
)
foreach ($nb in $chapters) {
  jupyter nbconvert --to notebook --execute $nb --output $nb
}
```

> **Note:** Each chapter generates synthetic data from a fixed random seed (`np.random.seed(42)`), so results are fully reproducible without any external data source.

---

## Cross-Chapter Data Flow

Each chapter exports a CSV that downstream chapters consume. The lineage is:

```
00_problem_statement/
  └── nowstream_monthly_diagnosis.csv
        └──→ (context only — not a direct input to downstream notebooks)

01_segmentation/
  └── nowstream_subscribers_segmented.csv   [800k rows]
        ├──→ 03_churn/churn_forecasting_intervention.ipynb
        └──→ 06_pricing/pricing_elasticity_ltv.ipynb

02_activation/
  └── nowstream_activation_cohorts.csv
        └──→ (activation threshold informs Ch07 experiment design)

03_churn/
  ├── nowstream_churn_scores.csv            [800k rows, with churn_score]
  │     └──→ 09_impact_calibration/predicted_vs_actual.ipynb
  └── nowstream_churn_intervention_list.csv [high-risk flagged subs]
        └──→ 07_experimentation/ab_test_retention_intervention.ipynb

04_acquisition/
  ├── nowstream_channel_iroas.csv
  └── nowstream_geo_lift_data.csv
        └──→ 05_attribution_mmm/mmm_budget_reallocation.ipynb

05_attribution_mmm/
  └── nowstream_mmm_reallocation.csv

06_pricing/
  └── nowstream_pricing_scenarios.csv
        └──→ 07_experimentation (Champions price test design)

07_experimentation/
  └── nowstream_experiment_results.csv
        └──→ 08_decision_loop/signal_to_decision_protocol.ipynb

08_decision_loop/
  └── nowstream_decision_log.csv
        └──→ (informs Ch09 rollout context)

09_impact_calibration/
  ├── nowstream_calibration_summary.csv
  └── nowstream_churn_scores_v2.csv         [updated model for Cycle 2]
        └──→ 00_problem_statement/ (Cycle 2 — feeds back to diagnosis)
```

---

## Repository Structure

```
growth-framework-streaming/
│
├── README.md                               ← you are here
├── docs/
│   └── growth-framework-overview.md        ← executive narrative (no code)
│
├── 00_problem_statement/
│   └── business_diagnosis.ipynb            ← the CFO question, the data answer
│
├── 01_segmentation/
│   └── behavioral_rfm_cohorts.ipynb        ← who stays, who leaves, who converts
│
├── 02_activation/
│   └── activation_moment_analysis.ipynb    ← the moment a user becomes a user
│
├── 03_churn/
│   └── churn_forecasting_intervention.ipynb ← predict, explain, intervene
│
├── 04_acquisition/
│   └── incrementality_geo_lift.ipynb       ← true iROAS vs reported ROAS
│
├── 05_attribution_mmm/
│   └── mmm_budget_reallocation.ipynb       ← saturation curves + optimal allocation
│
├── 06_pricing/
│   └── pricing_elasticity_ltv.ipynb        ← elasticity by segment, pricing opportunity
│
├── 07_experimentation/
│   └── ab_test_retention_intervention.ipynb ← pre-registered test, clean read
│
├── 08_decision_loop/
│   └── signal_to_decision_protocol.ipynb   ← 3-gate decision framework
│
└── 09_impact_calibration/
    └── predicted_vs_actual.ipynb           ← closing the loop
```

---

## How to Navigate This Repository

### If you are a Head or Manager of Growth
Start with this README, then read [`docs/growth-framework-overview.md`](docs/growth-framework-overview.md). It tells the full story without code. Each chapter summary links back to the notebook if you want to go deeper.

### If you are a Data Scientist or Analyst
Open the notebooks in order. Each notebook opens with a business question and closes with a decision-ready output. The code is secondary to the reasoning.

### If you want to replicate this for your own platform
Each notebook documents the data schema expected as input. Replace the synthetic data generation cells with your own data loading and the framework runs end-to-end.

---

## Key Concepts Used

| Concept | Where Applied |
|---|---|
| Cohort analysis + churn-to-acquisition ratio | 00 |
| Behavioral RFM segmentation + KMeans clustering | 01 |
| Activation event identification + logistic regression | 02 |
| Gradient Boosting churn model + probability calibration | 03 |
| Geo-lift / synthetic control / iROAS | 04 |
| Adstock decay + Hill saturation + SLSQP budget optimization | 05 |
| Survival analysis (Kaplan-Meier, Cox PH) + price elasticity | 06 |
| A/B test design + power analysis + pre-registration | 07 |
| 3-gate decision protocol (Scale / Iterate / Kill) | 08 |
| Model calibration + prediction gap decomposition + drift alerting | 09 |

---

## The Core Insight

> Acquisition efficiency is a **necessary but not sufficient** condition for base growth.
>
> A platform that acquires 100k subscribers per month at a perfect CAC, but churns 110k, is not a growth business — it is an expensive treadmill.
>
> The frameworks that matter most are the ones that extend the life of a subscriber after they sign up: activation, retention, and pricing. Acquisition optimization, in isolation, only makes the treadmill faster.

---

## License

MIT — use freely, adapt to your context, cite if useful.

---

*All data in this repository is synthetic. NowStream is a fictional platform. Any resemblance to real companies is coincidental.*
