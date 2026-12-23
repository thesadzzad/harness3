# Rust Adaptive Model Harness

## What This Is

A Rust-based, cross-platform harness for individual developers to run coding tasks with different AI models. Its first interface is a TUI; it aims to help models use the harness's tools more effectively, learn reusable strategies from execution traces, and improve coding-task results while reducing token use and elapsed time.

## Core Value

Help models complete coding tasks with a higher success rate, fewer tokens, and less elapsed time by teaching and adapting harness-level tool-use strategies.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] **V1**: Individual developers can run coding tasks in a cross-platform TUI, with streamed progress, cancellation, reviewable changes, and configured verification.
- [ ] **V1**: The harness supports a bounded, named set of ACP agents and direct API providers, with OAuth where a selected provider supports it.
- [ ] **V1**: Automatic runs use disposable Git worktrees to protect the original checkout; the harness clearly discloses that this is not OS-enforced containment of task processes.
- [ ] **V1**: The harness provides inspectable runtime tool-use guidance and learns reversible, harness-level strategies from traces without changing model weights.
- [ ] **V1**: Full run traces are stored locally by default and are not uploaded; credentials are excluded from traces.
- [ ] **V1**: A repeatable coding benchmark compares a no-guidance run with selected external harnesses and reports task success, token use, and elapsed time.
- [ ] **V1**: Learning-strategy activation is benchmark-gated; thresholds are set after baseline runs and before strategy evaluation, with improvement required across all three metrics.
- [ ] **V1**: Research papers supplied by the user inform a learning method implemented in Rust and evaluated through the benchmark.

### Out of Scope

- A GUI in the first release — the TUI is the first interface; a GUI can follow.
- Search, crawling, research, and general automation features — these are planned as later capabilities, not part of the initial coding-task foundation.
- Browser and desktop control — these are later capabilities and would expand the initial execution and safety scope.
- Fine-tuning or changing model weights — v1 learning is limited to harness-level guidance and strategies.
- OS-enforced containment of hostile task processes — v1 protects the original checkout with a disposable worktree but does not claim to restrict host-file or network access.

## Context

- The project is intended for individual developers and begins with coding tasks as its benchmark domain.
- The user wants the harness built from scratch in Rust, with performance as a priority.
- The user plans to provide research-paper URLs. Those sources should inform which learning method is selected; the method and benchmark dataset remain to be determined from research.
- Related projects should be reviewed for useful designs and compatible Rust dependencies. Reuse code only when its license permits it, and follow YAGNI rather than adding features or abstractions without a current need.
- The v1 workspace guarantee is protection of the original checkout, not a security sandbox. Task processes may still access host files or the network.
- Full trace content is stored locally by default and not uploaded; credentials must not be recorded.
- The benchmark includes a same-harness no-guidance baseline and selected external harness comparisons. Improvement thresholds are set after baseline runs and before strategy evaluation.
- The initial named providers, exact benchmark dataset, trace retention controls, and numeric improvement thresholds remain to be defined.

## Constraints

- **Language**: Implement the harness in Rust — this is a core project constraint.
- **Platforms**: The first TUI release should support Windows, macOS, and Linux.
- **Model connections**: V1 must support a bounded set of ACP agents and direct API providers, plus OAuth where a selected provider supports it. Names are deferred to phase research.
- **Learning boundary**: Improve tool-use guidance and execution strategy at the harness level; do not update model weights.
- **Execution safety**: Automatic coding runs use disposable Git worktrees to protect the original checkout. Do not claim host-file or network containment.
- **Trace privacy**: Keep full run traces local by default and do not upload them; never include credential values.
- **Reuse and scope**: Follow YAGNI. Reuse compatible, license-permitted code or dependencies when they reduce implementation hassle; do not copy code without confirming permission.
- **Evaluation**: Compare with a same-harness no-guidance baseline and selected external harnesses. Set numeric thresholds after baseline runs and before evaluating strategies; require improvement in task success, token use, and elapsed time.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Build the harness in Rust | Rust is a required project constraint and performance is a priority | — Pending |
| Start with a TUI; add a GUI later | Validate the harness foundation before expanding the interface surface | — Pending |
| Start with coding tasks for individual developers | Gives the first benchmark and user workflow a concrete focus | — Pending |
| Support ACP, direct API, and OAuth connections in v1 | The user wants model access through all three paths | — Pending |
| Learn at the harness level, not by changing model weights | Keeps adaptation in guidance and strategy so it can work across model connections | — Pending |
| Use a disposable Git worktree to protect the original checkout | Allows automatic coding runs while making clear this is not host/network containment | — Pending |
| Store full run traces locally by default, without uploading them | Enables trace-informed learning while keeping run data local | — Pending |
| Compare against a same-harness baseline and selected external harnesses | Measures the learning value internally and provides outside context | — Pending |
| Activate learned strategies only after benchmark gates pass | Prevents unverified trace-derived guidance from silently becoming active | — Pending |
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
*Last updated: 2026-12-23 after requirements scoping*
