<p align="center">
  <img src="assets/banner.svg" alt="ONYX: four letters that turn into a radar" width="100%">
</p>

### Brayant · Onyx Lab · Kraków

I build products with a crew of AI agents: I set the direction, the look and the rules, the crew does the work, and checks stand between "done" and actually done. Layer by layer.

Two things are in the works. The code is private, the pages below show how each one is built.

<p align="center">
  <a href="projects/onyx-radar.md"><img src="assets/onyx-radar.svg" alt="Onyx Radar: trend radar for X. A live feed of posts taking off, ranked by momentum, with a rewrite engine. In build." width="100%"></a>
</p>

**[Onyx Radar](projects/onyx-radar.md)** catches a post on X while it is still climbing. It ranks topics by speed, shows why something works, helps you write your own take and gives an honest range before you publish.

<p align="center">
  <a href="projects/gary-payton.md"><img src="assets/gary-payton.svg" alt="Gary Payton: one message goes to a team of agents, and nothing leaves without a yes" width="100%"></a>
</p>

**[Gary Payton](projects/gary-payton.md)** is the orchestrator behind everything here. One text or voice message in, a team of agents at work, and a person who approves the result.

### How the work moves

```mermaid
flowchart LR
  A[Message<br>text or voice] --> B[Orchestrator<br>splits and assigns]
  B --> C[Tech]
  B --> D[Content]
  B --> E[Design]
  C & D & E --> F{Critic}
  F -- fail --> B
  F -- pass --> G[Person says yes]
  G --> H[Released]
  F -. lesson .-> I[Rules, skills, tests]
  I -.-> B
```

### Under the hood

| | |
|---|---|
| **Crew** | 6 standing roles, 21 specialist agents, 29 skills sorted by role |
| **Checks** | 659 automated tests in the orchestrator, a critic on every task, a scan that keeps keys out of the repository |
| **Memory** | Failures are written down as lessons, and a lesson is closed only when a file enforces it |
| **Stack** | TypeScript, Node.js, Express, Electron, WebGL, Canvas, Telegram Bot API, Claude Code |

### Lab log

<!-- log:start -->
- **2026-12-30** · Gary Payton: roles, skills, tools and lessons now live in one map that checks itself.
- **2026-12-30** · Onyx Lab: a new links page, designed around the same ring of digits, cut into layers.
- **2026-12-29** · Onyx Radar: a post can be compared with its author's usual views.
- **2026-12-07** · Gary Payton: control panel, weekly plan, voice messages and swappable models.
<!-- log:end -->

[Full log](LOG.md)

### Principles

- **A person presses the button.** Agents prepare, people decide.
- **Simulated data says it is simulated.**
- **Official APIs only.**
- **Whoever made it doesn't check it.**

### Contact

Building something close to this, or want to? [Open an issue](https://github.com/blinkonix-crypto/blinkonix-crypto/issues/new). News from the lab: [Telegram](https://t.me/garrypayton), in Russian.
