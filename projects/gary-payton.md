<p align="center"><img src="../assets/gary-payton.svg" alt="Gary Payton: one message goes to a team of agents, and nothing leaves without a yes" width="100%"></p>

# Gary Payton

**One message in. A finished, checked piece of work out.**

### The question

A single AI chat is brilliant for ten minutes. Then the thread grows, the goal blurs, and it starts to agree with itself. The usual fix is a bigger model. I asked something else: *what if the problem isn't intelligence, but organisation?*

### The insight

Good teams don't work because everyone is a genius. They work because the task is clear, the borders are clear, and somebody is allowed to say "this isn't ready".

So the system is designed like a studio, not like a chatbot.

### The logic

```mermaid
flowchart TB
  M[You speak or type] --> I[Intent<br>what do you really want?]
  I --> D[Director<br>one task, one owner]
  D --> T[Tech]
  D --> C[Content]
  D --> S[Design]
  T & C & S --> K{Critic}
  K -- not ready --> D
  K -- ready --> Y[You say yes]
  K -. lesson .-> L[A new rule]
  L -.-> D
```

1. **Intent.** Speech is messy. Before anything starts, the request is rewritten as a clear task, and you see how it was understood.
2. **One owner.** Each task goes to one role with hard borders. Work that lands on the wrong desk is handed over, not done halfway.
3. **Doubt.** A critic that didn't build it opens the real result and tries to prove it isn't finished. Without its verdict the task can't close.
4. **Yes.** The result waits for you: approve, edit or reject.
5. **Memory.** What broke becomes a rule, and the rule moves into the file that should have prevented it.

### Decisions that shaped it

**Publishing is not an agent.** It is plain code that accepts only what a person approved. An agent can't talk its way past it, because there is nobody there to talk to.

**A promise has to be written down.** If a role names a deadline that isn't recorded, it is stopped and asked to record it. Small rule, large effect on honesty.

**State lives in files, not in a conversation.** Tasks, handovers and lessons are plain text with history. Close everything, open it tomorrow, and the work continues from the same place.

**The model is a part, not the foundation.** The organisation stays the same when the model behind it changes.

**The map can't lie.** A script rebuilds the description of the system from what is really there and fails if the two disagree.

### Where it stands

In use: it is how the work in this lab gets done.

### Next

A watchdog that notices when a role is stuck and says so before anyone has to ask.

[← Back](../README.md)
