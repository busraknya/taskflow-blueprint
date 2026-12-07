# Machine Learning: Delay Risk

| Document | What is inside |
|---|---|
| [Model card](model-card.md) | What the model predicts, data, features, models, reasons |
| [Quality gate](quality-gate.md) | When a model is allowed to go live, and tests of the gate |
| [Jira validation](jira-validation.md) | Results on real public Jira issues |

## In short

- **No ready-made model.** Each team trains its own model on its own server.
- A risk level is shown **only** if the model passes a quality gate.
- Until then, simple **early warnings** help from day one. They are labelled
  "not a prediction".
- On real Jira data, the model beat the baselines in 5 projects, but **the
  gain was not confirmed**, so the gate rejected every model. Nothing
  unconfirmed would have been shown to users.
