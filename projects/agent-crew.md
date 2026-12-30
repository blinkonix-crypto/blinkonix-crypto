<p align="center"><img src="../assets/agent-crew.svg" alt="Agent crew: one message in, a team of agents at work" width="100%"></p>

# Agent crew

A team of AI agents you talk to in Telegram, as if it were one person who happens to be very well staffed.

### The problem

One chat with one model turns into a long thread where research, planning and writing get mixed up. And an agent that can publish on its own will, one day, publish on its own.

### How it works

You send a text or a voice message. An orchestrator takes it and splits the work:

- the **scout** looks for fresh topics and brings sources,
- the **director** turns them into a dated plan for the week,
- the **writer** drafts posts, threads and long reads.

The chat shows who is working on what. Drafts come back with three choices: approve, edit, reject. A control panel inside Telegram shows the same drafts, the plan and the task journal.

### The hard part

**Keeping the last word human.** Publishing is not an agent. It is ordinary code that accepts only approved drafts, so an agent has nothing to press.

**Understanding the task before doing it.** For longer messages the crew first shows how it understood the request, and waits for you to run, correct or cancel it.

### Status

Built and covered by automated tests: 271 at the last count in the project history. The agents run on Claude Code. Adapters for Gemini, Codex and Grok command-line tools are written from their documentation, but our notes don't yet record a run on a live account.

### Next

Real writing samples for the writer, which still works from a temporary style guide.

[Back to the lab](../README.md)
