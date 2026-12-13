# User Flows

The most important actions, step by step. GitHub draws these diagrams from
the Mermaid code.

## 1. First day

```mermaid
flowchart LR
    A[Sign up] --> B{Has an invitation?}
    B -- Yes --> C[Open link and join]
    B -- "No, first account<br/>on a new server" --> S[Enter the setup code<br/>from the server's .env]
    S --> D[Create workspace<br/>becomes Owner]
    B -- "No, server already<br/>has accounts" --> X[Refused:<br/>sign-up is by invitation]
    D --> E[Create project]
    C --> F[Board]
    E --> F
    F --> G[Add task]
    G --> H[Early warnings start]
```

## 2. Email invitation

See [docs/diagrams/invitation-flow.md](../diagrams/invitation-flow.md).

## 3. Task update and risk

The user does not wait for the ML service. Risk is computed in the background.

```mermaid
sequenceDiagram
    actor User
    participant API
    participant Queue as Background queue
    participant ML as ML service
    User->>API: Save task (version 4)
    API->>API: Version still 4? Save as 5
    API-->>User: Saved (fast)
    API->>Queue: New risk job
    Queue->>ML: Predict with the team's model
    ML-->>Queue: Risk level + reasons
```

If someone else saved first, the version does not match. The user sees
"This task was updated by someone else".

## 4. Android without internet

```mermaid
flowchart TD
    A[Change task on phone] --> B[Save in local queue]
    B --> C{Online?}
    C -- No --> D[Try again later]
    D --> C
    C -- Yes --> E[Send to server]
    E --> F{Answer}
    F -- OK --> G[Remove from queue]
    F -- Conflict --> H[Mark as conflict<br/>do not overwrite]
```
