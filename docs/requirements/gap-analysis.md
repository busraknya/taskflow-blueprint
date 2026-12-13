# Gap Analysis

After the requirements were written, the real code was read and compared
with them.
This page lists the most important gaps I found in the first check
(17 November 2026) and what happened next.

These findings came from reading the code, not from tests. Each one became a
requirement or a product decision, and was closed only with a test.

| # | Gap: what the code did | Why it mattered | What changed |
|---|---|---|---|
| 1 | The risk model was trained on **six hand-written examples**. The API returned fixed numbers per class, and the screen showed them as a percentage (for example "85%" for High). | Users could believe a fake probability. | The fake model was removed. Now each team trains its own model, and a level is shown only after it passes a quality gate. See [ML](../ml/). |
| 2 | One ML feature counted the assignee's tasks **in all workspaces**. | Wrong predictions, and activity from other workspaces leaked into a feature. | Features are limited to one workspace and are built from task history. |
| 3 | Saving a task **waited for the ML service**, with no clear timeout. | If ML was slow, saving a task was slow. | Risk is now computed in a background job. Saving never waits for ML. |
| 4 | The assignment email could be sent **again on every update**, and user text was put into the email HTML **without escaping**. | Spam and an HTML injection risk. | Email only on a real assignee change; email HTML is escaped. |
| 5 | The web "New task" button was shown to **Viewers**, but the backend refused them. | Confusing errors. The backend check was correct. | The UI now follows the same role rules. The backend stays the real check. |
| 6 | The task detail screen **downloaded the whole task list** to show one task. | Slow with many tasks. | A single-task endpoint was added and used. |
| 7 | A task could be created in a **deleted project**. | Broken data. | Task create checks that the project is active. |
| 8 | Invitations made the person a member **at once**, with no accept step. | No consent, no expiry. | Pending invitation, 7-day expiry, accept or revoke. Later: single-use link. |

## What I learned

- Code that exists is not the same as code that works.
- Some gaps were not bugs. A **product rule was missing** (for example
  `403` vs `404` for strangers). These became recorded decisions.
- A wrong prediction is worse than no prediction. Gap 1 changed the whole ML
  design.
