# Requirements

I set the main requirements and the structure. A first version of the code
already existed when I did the detailed analysis with an AI agent. Then that
code was checked against the requirements, and the changes followed them.

| Document | What is inside |
|---|---|
| [Workflows](workflows.md) | The 12 main workflows of the product |
| [Roles and permissions](roles-and-permissions.md) | Who can do what, and the rules behind it |
| [Requirements list](requirements-list.md) | What the system must do, and how well |
| [Acceptance scenarios](acceptance-scenarios.md) | 23 end-to-end scenarios with the expected result |
| [Gap analysis](gap-analysis.md) | What the code really did versus what the requirements asked |
| [User flows](user-flows.md) | The most important flows as diagrams |
| [Backlog](backlog.md) | What is done and what is left |

## How I used these documents

1. **Write the requirement before the change.** Each requirement has an ID and a result
   you can test. Example: "a viewer creates a task → `403`".
2. **Check the real code.** Each requirement gets a status: *in code*,
   *partial*, *not verified* or *missing*. Code that exists is not the same as
   code that works.
3. **Write down open product decisions.** If the expected behaviour is not
   clear, it becomes a decision, not a guess.
4. **Small change, small branch.** One problem per change.
5. **Tests for the normal case, the error case and the security case.**
6. **Record the evidence.** Test result, CI run and commit.
7. **Close the item only after it is checked**, with an automated test where possible.
