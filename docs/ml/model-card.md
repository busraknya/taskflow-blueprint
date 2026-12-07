# Model Card: Task Delay Risk

## Current status

**No predictive model is shipped with TaskFlow.** The ML service starts
without a model. The web and Android apps say "no prediction yet" instead of a
risk level.

The first version had a demo model trained on **six hand-written examples**.
It gave wrong results (for example, a task 30 days late was "LOW" risk), and
the screen showed a fixed "85%" for High. I removed it.

## 1. What exactly do we predict?

**Question:** "Will this open task be done by its due date?"

- **Label:** 1 if the task was not done at the due date, 0 if it was.
- If the due date moves later, the label does not change. Otherwise a team
  could "fix" a late task by moving its date.
- We do not predict tasks without a due date, tasks already late, or done tasks.

**Why so strict?** A vague target ("is this task risky?") cannot be measured.
A clear yes/no question can be checked against what really happened.

## 2. Data: task history

Every change to a task (status, due date, assignee, priority, comment) is saved
as an event, in the same database transaction as the change. From this history
we can rebuild what a task looked like on any past day.

**Why?** Each training example must use only what was known on that day. A
table with only the current state would leak the future into training.

## 3. Features (21)

| Group | Examples |
|---|---|
| Time | Hours to due date, task age, hours in current status |
| Progress | Current status, number of status changes, times reopened |
| Plan changes | How many times the due date moved later |
| People | Has an assignee, assignee's open tasks, assignee's late tasks |
| Activity | Comments in the last 7 days, hours since the last change |
| Other | Priority |

- **No free text and no user IDs.** The model should learn patterns, not people.
- **Same code for training and prediction.** The feature list is versioned. If
  the ML service gets a different list, it rejects the request.

## 4. Models

| Model | Role |
|---|---|
| Base rate ("X% of tasks are late") | Baseline 1 |
| Logistic regression on 6 features | Baseline 2 |
| `HistGradientBoostingClassifier` (shallow) + Platt calibration | Candidate |

- **Why gradient boosting?** The data is a small table with mixed features.
  Boosted trees work well here, handle missing values and are fast. It is part
  of scikit-learn, so no extra library is needed.
- **Why baselines?** A model is useful only if it beats something simple.
- **Why calibration?** Without it, "0.7" does not mean "70% chance".

## 5. Train and test: split by time

- The **last 30 days** are the test period. Training uses only tasks whose
  result was known before that period.
- A part of the training period is kept for calibration and for choosing the
  Low / Medium / High thresholds. Thresholds are never chosen on test data.
- One task never appears in two sets.

**Why not a random split?** Real use is always "learn from the past, predict
the future". A random split mixes the two and makes results look too good.

## 6. Reasons for each prediction

Each Medium or High prediction shows up to 3 reasons, for example
"Assignee has 14 other open tasks".

**How:** for each feature, put the team's typical (median) value in place of
the task's value, and see how much the risk drops. The biggest drops are the
reasons. This explains the model's estimate. It is not a claim about the cause
of a delay.

## 7. Life cycle

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> Collecting: Owner turns training on
    Collecting --> Training: Enough data
    Training --> NoModel: Fails the gate
    Training --> Active: Passes the gate
    NoModel --> Training: 20% more data
    Active --> Training: Monthly retrain
    Active --> Active: Roll back to previous model
    Active --> Off: Owner turns training off
```

- Each workspace has its own model folder. The last 5 good models are kept.
- The service refuses a model from another workspace, or one built with a
  different scikit-learn version.

## 8. Rules for use

- Never show a risk level or percentage that a validated model did not produce.
- Results on synthetic data only show that the software works. They are not
  proof of real-world quality.
- Never use risk output to judge or rate employees.
