<p align="center"><img src="../assets/onyx-radar.svg" alt="Onyx Radar: a live feed of posts taking off on X, ranked by momentum" width="100%"></p>

# Onyx Radar

**See a trend while it is still small.**

### The question

Every feed answers "what is big?" By then the conversation has already happened. The useful question is a different one: *what is about to be big, and do I have anything to say about it?*

### The insight

Size is history. Speed is news.

A post with a modest count that keeps climbing tells you more than a giant that has stopped. So the radar looks at the same post again and again, and ranks it by how fast it moves. An ordinary list becomes a map of what is happening right now.

### The logic

```mermaid
flowchart LR
  T[Your topics] --> S[Speed<br>what is climbing]
  S --> W[Reason<br>why it is climbing]
  W --> V[Voice<br>what you would add]
  V --> R[Range<br>what may happen]
  R --> P[You decide]
```

1. **Speed.** Posts come in through the official X API and are measured over time. Each one gets a curve, not just a number.
2. **Reason.** Who else is on the topic, what people praise, what they argue with. Criticism gets its own list, because that is where the next good post usually hides.
3. **Voice.** Several agents with different jobs work on your version: one searches, one opens, one rewrites, one objects.
4. **Range.** A forecast built on comparable posts. It gives a corridor and shows what the corridor is made of.
5. **You.** Nothing is published until you press the button.

### Decisions that shaped it

**Inspiration has a border.** Each rewrite is compared with its source phrase by phrase. Too close, and it goes back. The point is to join a conversation, not to repeat it.

**The forecast doesn't come from a language model.** A model will always give you a number, and it will always sound sure. Here the number comes from a transparent calculation, and when there is little to compare with, it says so.

**Silence is an answer.** No data is never shown as zero. "We don't know" and "nothing happened" are different news.

**The radar goes where you are.** A small notch at the edge of the desktop opens on hover, says what is climbing in one line and gets out of the way.

### Where it stands

In build. It runs end to end on a personal computer, and anything simulated is labelled as simulated.

[← Back](../README.md)
