# RavenStack — SaaS Customer Churn Analysis

Exploratory and diagnostic analysis of customer churn for **RavenStack**, a (simulated)
B2B SaaS company. The goal was not to predict churn but to explain it: **who** churns,
**through which acquisition channels**, and **why** and to translate those findings
into actions the business can take before a public launch.

**Stack:** Python (pandas) · SQL (SQLite) · Google BigQuery · Power BI (DAX)

---

## Executive summary

Churn at RavenStack is not uniform as it concentrates sharply by **acquisition channel**
and by **customer segment**, which makes it addressable rather than diffuse.

- **Event-sourced customers churn at ~30.2%, roughly 2× the ~14.6% rate of
  partner-sourced customers.** Event signups are only ~19.2% of the customer base but
  account for ~26.4% of all churn.
- **Partner referral is the healthiest channel** (lowest churn, most efficient growth)
  and is the clearest candidate to scale.
- **The highest-risk pocket is an intersection, not a single attribute:** DevTools-industry
  accounts acquired through the event channel churn well above any single-factor group.
- **Churn is roughly flat across plan tiers**, so pricing/packaging is not the primary
  lever but acquisition quality and post-signup experience are.
- Churn reasons point to a **post-signup support/onboarding gap** for event-acquired
  customers rather than a product-fit problem.

**Headline recommendation:** before public launch, either fix post-signup
qualification and onboarding specifically for event-acquired customers, or rebalance
acquisition spend toward the partner channel.

---

## Business questions

1. What is the overall churn rate, and how is it distributed?
2. Which acquisition channels and customer segments drive disproportionate churn?
3. When do customers churn, and for what stated reasons?
4. Does the support experience (volume, response time, satisfaction, escalation)
   correlate with churn?
5. Which findings are reliable enough to act on, and which are limited by data quality?

---

## Dataset

Five related tables describing accounts, their subscriptions, churn events, product
usage, and support history:

| Table | Grain | Key fields |
|---|---|---|
| `accounts` | one row per account | `account_id`, `signup_date`, `churn_flag`, `referral_source`, `plan_tier`, `industry`, `country`, `billing_frequency` |
| `subscriptions` | one row per subscription | `account_id`, `start_date`, `end_date`, `churn_flag` |
| `churn_events` | one row per churn/reactivation event | `account_id`, `churn_date`, `is_reactivation`, `reason_code`, `refund_amount_usd` |
| `feature_usage` | usage records | `account_id`, feature-level activity |
| `support_tickets` | one row per ticket | `account_id`, response time, satisfaction, escalation |

Observation cutoff for all time-based logic: **2024-12-31**.

---

## Approach

1. **Load & model** — CSVs loaded into pandas and written to a local SQLite database so
   the analysis could be driven in SQL.
2. **Benchmark** — overall churn and reactivation rates as a baseline.
3. **Segment** — churn broken out by acquisition channel, plan tier, trial status,
   industry, country, and billing frequency, plus two-factor intersections (e.g.
   industry × channel) to locate concentrated risk.
4. **Diagnose "when & why"** — time-to-churn by plan tier and churn-reason analysis,
   including refund exposure by reason.
5. **Support experience** — ticket volume, response time, satisfaction, and escalation
   examined against churn.
6. **Productionize for BI** — cleaned, enriched tables (`accounts_enriched`,
   `churn_events_first`, `latest_subscriptions`, `feature_usage_summary`) pushed to
   BigQuery to serve a Power BI dashboard.

---

## Key findings

**Acquisition channel is the dominant lever.**

| Channel | Churn rate | Share of customers | Share of churn |
|---|---|---|---|
| Event | ~30.2% | ~19.2% | ~26.4% |
| Partner | ~14.6% | ~17.8% | ~11.8% |

The single most actionable finding is that event-acquired customers churn at roughly twice the partner rate and are heavily
over-represented in total churn.

**Risk concentrates at intersections.** The highest-risk group is DevTools accounts
acquired via events suggesting that segment × channel interactions surface risk that
neither factor shows on its own.

**Geography varies widely.** Country-level churn ranges from ~12.5% (AU) to ~32.0% (DE),
suggesting region-specific onboarding or expectation gaps worth a closer look.

**Reasons point to onboarding, not product fit.** Churn reasons for event customers
cluster around post-signup support rather than missing features; the "unknown" reason
category also carries the highest average refund exposure, flagging a data-capture gap.

---

## Data quality & limitations

Stated up front, because they shape how much weight each finding can carry:

- **Multi-subscription structure.** 390 of 500 accounts have more than one subscription
  row, so a single authoritative subscription per account can't be cleanly attributed.
  As a result the **annual-vs-monthly billing finding** (annual ~24.2% vs monthly ~19.2%)
  is reported as *directionally interesting but structurally unreliable* — validating it
  would require a cleaned, one-subscription-per-account model.
- **`churn_flag` / `churn_events` gap.** A small number of accounts are flagged as
  churned but have no matching `churn_events` row. These are explicitly excluded from
  time-to-churn logic rather than silently imputed.
- **Reactivations & duplicate IDs.** Reactivation events and a few duplicate
  `account_id`s were identified and handled so churn is measured on first churn
  (`is_reactivation = 0`).
- **Simulated data.** RavenStack is a sample dataset; findings demonstrate analytical
  method and are not real customer outcomes.

*A cohort-retention analysis was scoped and later removed from this project after a
right-censoring issue was identified in the retention curves; the churn-driver findings
above are independent of tenure and unaffected.*

---

## Repository structure

```
├── churn_analysis.ipynb          # main analysis notebook
├── data/
│   ├── ravenstack_accounts.csv
│   ├── ravenstack_subscriptions.csv
│   ├── ravenstack_churn_events.csv
│   ├── ravenstack_feature_usage.csv
│   └── ravenstack_support_tickets.csv
├── dashboard/                     # Power BI file / screenshots
└── README.md
```

*(Adjust paths to match your repo — the notebook currently reads the CSVs from the
working directory.)*

## Reproducing the analysis

```bash
pip install pandas
jupyter notebook churn_analysis.ipynb
```

Run top to bottom. The notebook builds a local SQLite database (`churn_analysis.db`)
from the CSVs and runs the analysis in SQL. The final section uploads enriched tables to
BigQuery for the Power BI dashboard and requires your own Google Cloud project
credentials (`PROJECT_ID`, `BQ_PREFIX`); skip that section to run the analysis locally.

## Dashboard

Power BI dashboard covering channel churn, segment risk, and support drivers:
**[Dashboard](https://app.powerbi.com/groups/me/reports/e71711a7-5e3a-485d-a60b-63c633f3a353/ReportSection?experience=power-bi)**

---
## Licensing & attribution
 
This project uses the **RavenStack** dataset, which is fully synthetic and distributed
under a permissive MIT-like license. It may be used or remixed for learning, research,
or portfolio purposes.
 
**Dataset credit: River @ Rivalytics.**
 
The analysis, code, and written findings in this repository are my own work.

---

**Author:** Nimisha Jadav — Data Analyst
