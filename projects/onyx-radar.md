<p align="center"><img src="../assets/onyx-radar.svg" alt="Onyx Radar: a live feed of posts taking off on X, ranked by momentum" width="100%"></p>

# Onyx Radar

A trend radar for X, with writing help and a simulator attached.

### The problem

By the time a post shows up in everyone's feed, the useful moment to answer it has passed. View counts tell you what was big. They don't tell you what is about to be.

### How it works

- **Radar.** You choose topics. The app reads them through the official X API, checks the same posts again and again, and ranks them by views per hour. Open one to see its growth curve, who else is on the trend and how people react. Criticism gets its own list.
- **Writing help.** A squad of agents with separate jobs (scout, hook writer, rewriter, critic) works towards your own version of the idea.
- **Notch.** A small panel at the edge of the desktop. It opens on hover and shows the radar without switching windows. It only reads, it never posts.
- **Simulator.** Before you post, it estimates views and reactions as a range, and says what the range is based on.

```mermaid
flowchart LR
  T[Topics] --> A[Official X API] --> R[Rank by views per hour]
  R --> W[Why it works] --> Y[Your own version] --> S[Range of outcomes] --> P[You publish]
  R --> N[Desktop notch]
```

### The hard part

**Help that doesn't copy.** Each rewrite is compared with the source. If more than 40% of its four-word sequences match, it is flagged or written again. Without an AI key the app doesn't fake a post: it hands you an outline with gaps, and a text with open gaps can't be published.

**A forecast that doesn't bluff.** The numbers come from a transparent model built on comparable posts, not from a language model. With few comparables, it says its confidence is low.

### Status

In build, version 0.1.0, with more than 60 test files. It runs on your own computer, on Node.js and Express with no build step. Without API keys it works on simulated data, and everything simulated is labelled Demo.

[Back to the profile](../README.md)
