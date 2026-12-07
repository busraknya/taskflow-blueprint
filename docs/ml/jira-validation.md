# Validation on Real Jira Data

I wanted to know: does the pipeline behave well on **real, noisy** data, and
do the early-warning rules really point to late tasks?

## Data

Due-dated issues from four public Jira servers (the sources of the Public Jira
Dataset, Montgomery, Lüders & Maalej, MSR 2022, CC BY 4.0). Downloaded on
2026-11-29.

| Source | Due-dated issues downloaded |
|---|---|
| Apache | 8,780 |
| Atlassian (Jira's own tracker) | 3,499 |
| MariaDB | 568 |
| MongoDB | 439 |
| **Total** | **13,286** |

**9,202** of these issues had a full change history. The pipeline and the
warning rules were run on these 9,202 issues.

**Privacy:** only timestamps, statuses, priorities and counts were kept.
Titles, descriptions and comments were dropped. People were replaced by
salted hashes, and the salt was never stored.

## Method

1. Rebuild each issue's history as TaskFlow task events.
2. Build training rows with the product's own feature and label code. Each
   Jira project is one workspace.
3. Run the **unchanged** training pipeline and quality gate.
4. Measure each early-warning rule: how often tasks end late when the rule
   fires, versus when it does not.

## Results: model

**Readiness:** 354 projects; **none** passes the product's readiness checks.
Open-source projects set due dates rarely.

**Research setting** (more test data allowed, all gate checks unchanged):
13 projects and 4 pooled sources were evaluated. **No model was promoted.**

- In **5 projects** the model's PR-AUC was above both baselines, for example
  **0.88 vs 0.80** (MariaDB MDEV) and 0.95 vs 0.79 (MongoDB SERVER). But the
  gain was **not confirmed** by the bootstrap interval, or calibration failed.
- In 3 projects the model was worse than logistic regression.
- The other projects had too few tasks after the leak-free split.

## Results: early-warning rules

447,955 daily snapshots of 9,202 issues; 71.4% ended late overall.

| Rule | Late when it fires | Otherwise | Decision |
|---|---|---|---|
| Not started, due within 48 h | 86.4% | 71.1% | Kept |
| Unassigned, due within 72 h | 92.6% | 71.2% | Kept |
| No updates for 7 days | 73.8% | 59.2% | Kept |
| In review for 10 days | 79.5% | 71.3% | Threshold raised from 5 to 10 days |
| Due date moved later 2+ times | 67.0% | 71.6% | **Removed** (no link to delays) |
| Assignee has 10+ open tasks | 70.4% | 72.0% | **Removed** (no link, fires too often) |

## What this shows, honestly

- This data is **not like a company team**: 71% of issues ended late, and due
  dates are often only wishes. So these results **do not prove accuracy** for
  a real team. They also do not rule it out.
- The model's gain was **not statistically confirmed**.
- What it **does** show: on real, noisy data the gate refused every model it
  could not confirm. No unverified prediction would have reached users.
- Two rules that "sounded right" had no link to delays. Data, not feeling,
  decided which rules stay.
