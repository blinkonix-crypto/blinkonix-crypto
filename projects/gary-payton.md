<p align="center"><img src="../assets/gary-payton.svg" alt="Gary Payton: one message goes to a team of agents, and nothing leaves without a yes" width="100%"></p>

# Gary Payton

An orchestrator you talk to in Telegram. Send a text or a voice message, and it turns into tasks, owners, checks and a result.

### The problem

One chat with one model turns into a long thread where research, code and writing get mixed up. Tasks get lost, nobody checks the work, and an agent that can publish on its own will, one day, publish on its own.

### How it is built

```mermaid
flowchart TB
  M[Text or voice message] --> R[Refiner<br>shows how it understood the task]
  R --> D[Director<br>one ticket per task]
  D --> T[Tech]
  D --> C[Content]
  D --> S[Design]
  D --> L[Replies, drafts only]
  T & C & S & L --> K{Critic}
  K -- FAIL, with notes --> D
  K -- PASS --> P[Panel in Telegram<br>approve, edit, reject]
```

| Layer | What it does |
|---|---|
| **Roles** | Six standing roles with hard borders. A task that landed on the wrong desk is handed over, not done "quickly". |
| **Agents** | 21 specialists the bot calls for one job: scouts, writers, judges, a checker. |
| **Skills** | 29 instruction sets, each owned by a role and read in full before it is added. |
| **Task bus** | Tickets, deadlines and handoffs are plain files in git, so work survives a restart or a full context window. |
| **Models** | Runs on Claude Code. Adapters for Gemini, Codex and Grok command-line tools are written and tested against mocks. |

### The hard part

**Keeping the last word human.** Publishing is not an agent. It is ordinary code that accepts only approved drafts, so an agent has nothing to press.

**Not trusting "done".** A ticket can't close without a verdict from a critic that didn't do the work. A hook stops a role that promises a deadline without writing it down.

**Getting better on purpose.** A failure becomes a lesson. The lesson goes into the role, skill, script or test that should have prevented it, and it stays open until such a file exists. A registry script rebuilds the map of the system from what is really there and fails on drift, dead links or anything that looks like a key.

### Status

In use. 659 automated tests pass as of 30 December 2026.

### Next

A watchdog that notices when a role is stuck waiting for a click and says so itself.

[Back to the profile](../README.md)
