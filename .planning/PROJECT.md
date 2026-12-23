# Rust Adaptive Model Harness

## What This Is

A Rust-based, cross-platform harness for individual developers to run coding tasks with different AI models. Its first interface is a TUI; it aims to help models use the harness's tools more effectively, learn reusable strategies from execution traces, and improve coding-task results while reducing token use and elapsed time.

## Core Value

Help models complete coding tasks with a higher success rate, fewer tokens, and less elapsed time by teaching and adapting harness-level tool-use strategies.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] **V1**: An individual developer can use a TUI on Windows, macOS, or Linux to run coding tasks with model connections through ACP, direct APIs, and OAuth.
- [ ] **V1**: The harness can execute coding tasks automatically in an isolated workspace, with safeguards for risky actions.
- [ ] **V1**: The harness teaches models how to use its tools at runtime and learns reusable harness-level strategies from execution traces without changing model weights.
- [ ] **V1**: A repeatable coding-task benchmark compares the harness against a baseline and reports task success, token use, and elapsed time, targeting improvement in all three.
- [ ] **V1**: Research papers supplied by the user inform a learning approach that is implemented in Rust and evaluated through the benchmark.

### Out of Scope

- A GUI in the first release — the TUI is the first interface; a GUI can follow.
- Search, crawling, research, and general automation features — these are planned as later capabilities, not part of the initial coding-task foundation.
- Browser and desktop control — these are later capabilities and would expand the initial execution and safety scope.
- Fine-tuning or changing model weights — v1 learning is limited to harness-level guidance and strategies.

## Context

- The project is intended for individual developers and begins with coding tasks as its benchmark domain.
- The user wants the harness built from scratch in Rust, with performance as a priority.
- The user plans to provide research-paper URLs. Those sources should inform which learning methods are selected; the specific method and benchmark dataset remain to be determined from the research.
- Related projects should be reviewed for useful designs and compatible Rust dependencies. Reuse code only when its license permits it, and follow YAGNI rather than adding features or abstractions without a current need.
- Provider coverage, the exact baseline, benchmark dataset, measurable improvement thresholds, and the mechanism for isolating workspaces still need to be defined.

## Constraints

- **Language**: Implement the harness in Rust — this is a core project constraint.
- **Platforms**: The first TUI release should support Windows, macOS, and Linux.
- **Model connections**: V1 must include ACP, direct API, and OAuth connection paths; exact provider coverage is not yet specified.
- **Learning boundary**: Improve tool-use guidance and execution strategy at the harness level; do not update model weights.
- **Execution safety**: Automatic coding runs must use an isolated workspace and protect against risky actions.
- **Reuse and scope**: Follow YAGNI. Reuse compatible, license-permitted code or dependencies when they reduce implementation hassle; do not copy code without confirming permission.
- **Evaluation**: Measure task success, token use, and elapsed time against a baseline. Improvement thresholds are not yet set.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Build the harness in Rust | Rust is a required project constraint and performance is a priority | — Pending |
| Start with a TUI; add a GUI later | Validate the harness foundation before expanding the interface surface | — Pending |
| Start with coding tasks for individual developers | Gives the first benchmark and user workflow a concrete focus | — Pending |
| Support ACP, direct API, and OAuth connections in v1 | The user wants model access through all three paths | — Pending |
| Learn at the harness level, not by changing model weights | Keeps adaptation in guidance and strategy so it can work across model connections | — Pending |
| Run automatic coding tasks in an isolated workspace | Provides a safety boundary while allowing autonomous execution | — Pending |
| Reuse only when YAGNI and licensing permit | Avoid unnecessary reinvention while respecting project licenses | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-23 after initialization*
