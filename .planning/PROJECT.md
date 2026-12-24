# Rust Adaptive Model Harness

## What This Is

A Rust-based, cross-platform coding-agent harness for developers, with a customizable TUI first and a GUI considered later. Its optimizer selects reusable strategies scoped to a model and task, then measures whether they improve coding outcomes, time, or token use; users can share compatible strategy packages without changing model weights.

## Core Value

Help models complete coding tasks with harness-level tool-use strategies. Evaluate each strategy against a declared primary metric while guarding against regressions in task success, token use, and elapsed time.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] **V1**: Developers can run coding tasks through a customizable Rust TUI with streamed progress, cancellation, reviewable changes, and configured verification.
- [ ] **V1**: The harness supports a bounded, named set of ACP agents and direct API providers, with OAuth where a selected provider supports it.
- [ ] **V1**: Automatic runs use disposable Git worktrees to protect the original checkout; the harness clearly discloses that this is not OS-enforced containment of task processes.
- [ ] **V1**: The optimizer produces inspectable, versioned, model- and task-specific strategy packages without changing model weights.
- [ ] **V1**: A server can publish and distribute compatible strategy packages for reuse; full traces remain local by default and credentials are excluded.
- [ ] **V1**: A repeatable benchmark measures task success, token use, and elapsed time against a no-guidance baseline and selected external harnesses.
- [ ] **V1**: Strategy activation is benchmark-gated; declare a primary metric and non-regression guardrails after baselines and before candidate evaluation.
- [ ] **V1**: Research on Google harness2, Microsoft AutoSaddler, and the Hugging Face Harness Adapter informs the optimizer architecture.
- [ ] **V1**: Reuse established libraries and stage parity features from Claude Code and Codex rather than rebuilding or attempting full parity before the MVP is validated.

### Out of Scope

- A GUI in the first release — the TUI is the first interface; a GUI can follow.
- Search, crawling, research, and general automation features — these are planned as later capabilities, not part of the initial coding-task foundation.
- Browser and desktop control — these are later capabilities and would expand the initial execution and safety scope.
- Fine-tuning or changing model weights — v1 learning is limited to harness-level guidance and strategies.
- OS-enforced containment of hostile task processes — v1 protects the original checkout with a disposable worktree but does not claim to restrict host-file or network access.
- Full feature parity with Claude Code or Codex before a benchmark-validated MVP — their capabilities inform the staged feature inventory, not an unbounded first release.

## Context

- The project is intended for individual developers and begins with coding tasks as its benchmark domain.
- The harness and optimizer are Rust-based; prefer an existing customizable Rust UI foundation and libraries over rebuilding them.
- Claude Code and Codex are capability references. Their useful coding-agent features should be inventoried and phased, not copied wholesale without evidence.
- The user supplied https://github.com/google-research/harness2, https://github.com/microsoft/AutoSaddler, and https://huggingface.co/blog/harness-hub/harness-adapter as research inputs for the optimizer and reusable strategy architecture.
- `.swarm/spec.md` is the shared agent coordination brief; this file, REQUIREMENTS.md, and ROADMAP.md remain the GSD project and milestone records.
- The server distributes model- and task-specific strategy packages, not model weights. Compatibility, provenance, package trust, and licensing need to be defined before packages are applied.
- Related projects should be reviewed for useful designs and compatible Rust dependencies. Reuse code only when its license permits it, and follow YAGNI rather than adding features or abstractions without a current need.
- The v1 workspace guarantee is protection of the original checkout, not a security sandbox. Task processes may still access host files or the network.
- Full trace content is stored locally by default and not uploaded; credentials must not be recorded.
- The benchmark includes a same-harness no-guidance baseline and selected external harness comparisons. A primary metric and non-regression guardrails are declared after baselines and before strategy evaluation.
- The v1 TUI uses Ratatui 0.30.2 + Crossterm 0.29.0; Codex CLI is a reference, not the default fork.
- The v1 strategy distribution service is minimal and self-hostable: package publish/fetch only, without marketplace or hosted account features.
- The initial named providers, exact benchmark dataset, trace retention controls, and numeric improvement thresholds remain to be defined.

## Constraints

- **Language**: Implement the harness in Rust — this is a core project constraint.
- **Platforms**: The first TUI release should support Windows, macOS, and Linux.
- **Model connections**: V1 must support a bounded set of ACP agents and direct API providers, plus OAuth where a selected provider supports it. Names are deferred to phase research.
- **Learning boundary**: Improve tool-use guidance and execution strategy at the harness level; do not update model weights.
- **Execution safety**: Automatic coding runs use disposable Git worktrees to protect the original checkout. Do not claim host-file or network containment.
- **Trace privacy**: Keep full run traces local by default and do not upload them; never include credential values.
- **Reuse and scope**: Follow YAGNI. Reuse compatible, license-permitted code or dependencies when they reduce implementation hassle; do not copy code without confirming permission.
- **Evaluation**: Compare with a same-harness no-guidance baseline and selected external harnesses. After baseline runs, declare a primary metric, numeric threshold, and non-regression guardrails before evaluating strategies.
- **Shared strategies**: Keep model weights and raw traces off the strategy server; define compatibility, provenance, trust, and licensing boundaries for distributed packages.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Build the harness in Rust | Rust is a required project constraint and performance is a priority | Confirmed |
| Use a customizable TUI first and defer GUI delivery | Validate the harness foundation before expanding the interface surface | Ratatui 0.30.2 + Crossterm 0.29.0; Codex CLI is a reference, not the default fork |
| Start with coding tasks for individual developers | Gives the first benchmark and user workflow a concrete focus | Confirmed |
| Support bounded ACP and direct API connections; OAuth only where selected providers support it | Model access and auth behavior differ by provider/agent | Confirmed; provider and agent names remain phase gates |
| Learn at the harness level, not by changing model weights | Keeps adaptation in guidance and strategy | Confirmed |
| Use a disposable Git worktree to protect the original checkout | Allows automatic coding runs without claiming host/network containment | Confirmed |
| Store full run traces locally by default; never record credentials or upload raw traces | Enables trace-informed learning while keeping run data local | Confirmed |
| Compare against a same-harness baseline and selected external harnesses | Measures optimizer value internally and provides outside context | Confirmed; benchmark choices remain a phase gate |
| Activate strategies only after declared benchmark gates pass | Prevents unverified guidance from silently becoming active | Primary metric plus non-regression guardrails; values set after baseline runs |
| Distribute versioned model/task strategy packages rather than model weights | Lets users reuse measured guidance while keeping adaptation at the harness layer | Minimal self-hostable package service; no marketplace or hosted accounts |
| Reuse only when YAGNI and licensing permit | Avoid unnecessary reinvention while respecting project licenses | Confirmed |

## Current Milestone: v1.0 Harness Optimizer MVP

**Goal:** Build a Rust coding-agent harness whose model- and task-specific reusable strategy packages measurably improve coding-task outcomes, with safe execution and no model-weight updates.

**Target features:**
- Build the customizable Ratatui/Crossterm TUI around a fake-backed, checkout-protecting run workflow; keep GUI work deferred.
- Integrate a bounded direct API provider and ACP agent as distinct execution paths, with OAuth only where supported.
- Establish a matched no-guidance benchmark baseline, then evaluate local trace-informed strategy candidates against a declared primary metric and non-regression guardrails.
- Distribute compatible, provenance- and license-described packages through a minimal self-hostable service while keeping raw traces, repository content, and credentials local.
- Validate the supported workflow across Windows, macOS, and Linux, and stage Claude Code/Codex capabilities without a parity commitment.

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
*Last updated: 2026-12-24 after milestone v1.0 scoping*
