# Quality Gate: When a Model May Go Live

A new model becomes active only if **all** of these checks pass:

| # | Check | Why |
|---|---|---|
| 1 | It beats the better baseline (and the current model) by at least **0.02 PR-AUC**, and the **bootstrap 95% interval** confirms the gain. | With a few hundred test tasks, a small gain can be luck. |
| 2 | Its probabilities are **calibrated**: Brier score better than the base rate, calibration error **ECE ≤ 0.15**. | A "70%" must mean about 70%. |
| 3 | Its predictions are **not all the same**. | A model that always says "Low" is useless. |
| 4 | **Shuffle test:** trained on shuffled labels, the same pipeline must be no better than chance (10 runs). | If it still "learns", something is leaking. |
| 5 | **Leak test:** no single feature may explain a near-perfect score. | A too-good score usually means a bug. |

If a model fails, the old state stays. Every run is saved, also rejected ones.

**Why PR-AUC?** Late tasks are often the smaller group. Accuracy can look
high even when the model finds no late tasks. PR-AUC focuses on finding them.

## How much data is enough?

I tested the gate on synthetic data, 10 runs per case:

| Case | Result |
|---|---|
| Pure noise (nothing to learn) | Never promoted (0 of 10) |
| A planted leaking feature | Always rejected (10 of 10) |
| Real signal, about 140 test tasks | Promoted 2 of 10 |
| Real signal, about 270 test tasks | Promoted 9 of 10 |
| Real signal, about 390 test tasks | Promoted 10 of 10 |

So a workspace needs about **250 tasks with a known result in the last 30
days** before training starts. Other readiness rules: at least 300 labelled
tasks, 90 days of history, and at least 3 assignees or projects.

**Important:** this only shows that the pipeline behaves as designed. It says
nothing about accuracy on real teams.

## Tests of the gate

The ML test suite checks both sides: a real signal **is** learned and
promoted, and noise or a leaking feature **is** rejected. Other tests check
that a new model must beat the current one, that rollback works, and that one
workspace can never use another workspace's model.
