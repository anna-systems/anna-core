# anna-core

> Resilient browser automation middleware for enterprise AI agents.

**A.N.N.A. Systems** | Autonomous Native Network Agents

---

## The Problem

Enterprise browser automation breaks constantly.
A single CSS selector change on a vendor's website at 2am
takes down your entire automation pipeline.

## What anna-core Does

anna-core sits **on top of Playwright** and adds:

- **Multi-selector fallback** — define 3 ways to find an element; if one breaks, the next fires instantly
- **Health tracking** — every selector is scored in real time; degrading selectors are flagged before they fail
- **Graceful degradation** — automation never crashes hard; it falls back, logs, and notifies

## Status

?? Active research and development — v0.1 in progress

## Built by

[A.N.N.A. Systems](https://github.com/anna-systems) — engineering the fail-safe future of autonomous enterprise operations.
