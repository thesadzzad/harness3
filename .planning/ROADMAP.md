# Roadmap: Rust Adaptive Model Harness

## Overview

This vertical MVP moves from a fake-backed, reviewable TUI run to separate direct-API and ACP adapters, a reproducible benchmark, cross-platform validation, and finally paper-informed harness-level learning. A disposable Git worktree protects the original checkout; it is not OS-enforced containment and does not prevent task processes from accessing other host files or the network. Direct APIs and ACP remain separate adapters, while OAuth is provider-specific authentication. Initial providers and ACP agents, the benchmark task set and external comparators, numeric improvement thresholds, and the learning method remain explicit decision gates.

## Phases

- [ ] **Phase 1: Contracts, Safety Boundary & Fake-Backed Slice** - Exercise the TUI run lifecycle, trace, and checkout-protection boundary with a fake backend.
- [ ] **Phase 2: Direct API Coding Slice & Auth** - Complete and review a real coding task through a named direct API provider.
- [ ] **Phase 3: ACP v1 Agent Integration** - Connect to a separately supported ACP agent and expose its capabilities honestly.
- [ ] **Phase 4: Reproducible Benchmark & Baseline Gate** - Compare matched guided and no-guidance runs and establish evaluation gates.
- [ ] **Phase 5: Cross-Platform Workflow Hardening** - Validate the supported TUI workflow and disclosed limitations on Windows, macOS, and Linux.
- [ ] **Phase 6: Paper-Informed Reversible Learning** - Add a reviewed-paper-informed strategy method with provenance and benchmark-gated activation.

## Phase Details

### Phase 1: Contracts, Safety Boundary & Fake-Backed Slice
**Goal**: Developers can exercise an inspectable coding-run lifecycle against a fake backend without risking the original checkout.
**Mode:** mvp
**Depends on**: Nothing
**Requirements**: RUN-01, RUN-02, SAFE-01, SAFE-02, TRACE-01
**Success Criteria** (what must be TRUE):
  1. Developer can select a local Git repository and start a fake-backed coding task from the TUI.
  2. Developer can see streamed run progress, tool activity, and errors, then cancel a run.
  3. Automatic runs are routed through disposable Git worktrees, and a fake-backed run leaves the original checkout and its pre-existing changes untouched.
  4. Full run traces are stored locally by default, are not uploaded, and contain no credential values.
  5. The TUI clearly states that a worktree protects the original checkout but does not restrict access to other host files or the network, and does not call it OS sandboxing.
**Plans**: TBD
**UI hint**: yes

### Phase 2: Direct API Coding Slice & Auth
**Goal**: Developers can complete and review a coding task through a named direct API provider with its actual tool, usage, and authentication behavior represented accurately.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: RUN-03, RUN-04, MOD-02, AUTH-01, GUIDE-01
**Decision gate**: Select the bounded initial direct-API provider set. Implement OAuth only for providers whose supported flow is selected; keep each provider's tool and usage semantics provider-specific.
**Success Criteria** (what must be TRUE):
  1. Developer can connect to a named direct API provider and see its supported tool behavior and token-usage availability accurately represented.
  2. For selected providers that support OAuth, developer can complete the provider-specific flow and see actionable connection and authentication status; unsupported OAuth is not implied.
  3. Developer can inspect the versioned runtime tool-use guidance supplied to the connected model.
  4. Developer can inspect the resulting changes while the original checkout and its pre-existing changes remain untouched.
  5. Developer can run a configured verification command and see its command, exit status, and result separately from the model's completion claim.
**Plans**: TBD
**UI hint**: yes

### Phase 3: ACP v1 Agent Integration
**Goal**: Developers can connect to an initial ACP agent and understand the capabilities and limitations of its distinct session-based execution path.
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: MOD-01
**Decision gate**: Select and document the bounded initial ACP agent set, including supported stable-v1 capabilities and any agent-specific authentication.
**Success Criteria** (what must be TRUE):
  1. Developer can connect to and start an ACP session with a named initial agent.
  2. The TUI exposes the agent's negotiated capabilities and limitations without presenting ACP as a direct model API.
  3. ACP session updates and unavailable or unknown fields are shown honestly; direct-provider OAuth and tool ownership are not assumed to apply to ACP.
**Plans**: TBD
**UI hint**: yes

### Phase 4: Reproducible Benchmark & Baseline Gate
**Goal**: Developers can compare repeatable coding-task runs and evaluate strategies without overstating incomparable or unavailable measurements.
**Mode:** mvp
**Depends on**: Phase 2, Phase 3
**Requirements**: BENCH-01, BENCH-02, BENCH-03
**Decision gate**: Select the task dataset and license, verifier, external harness comparators, model/config identity, repeat counts, and retry policy. Set numeric improvement thresholds only after baseline runs and before strategy evaluation.
**Success Criteria** (what must be TRUE):
  1. Developer can run matched task/model configurations through the same harness with guidance disabled and enabled, and compare selected external harnesses separately when they are not directly comparable.
  2. Benchmark reports identify each configuration and run outcome, task success, elapsed time, provider-supplied token counts (or `unknown`), and failures.
  3. After baselines are available, developer can set numeric thresholds before strategy evaluation, and repeated evaluations promote a strategy only when task success, token use, and elapsed time all meet their thresholds.
**Plans**: TBD
**UI hint**: yes

### Phase 5: Cross-Platform Workflow Hardening
**Goal**: Developers can use the v1 coding workflow across Windows, macOS, and Linux with platform-specific limitations visible.
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: PLAT-01
**Success Criteria** (what must be TRUE):
  1. Developer can complete the supported TUI coding workflow on Windows, macOS, and Linux with the selected provider and ACP integrations.
  2. The TUI identifies platform-specific limitations or degraded capabilities rather than implying unsupported cross-platform parity.
  3. Cancellation, process cleanup, worktree handling, and terminal restoration behave consistently enough for the documented workflow on each supported OS, with any remaining limits disclosed.
**Plans**: TBD
**UI hint**: yes

### Phase 6: Paper-Informed Reversible Learning
**Goal**: Developers can inspect reusable tool-use strategies derived from traces, grounded in reviewed user-supplied papers and activated only through benchmark evidence.
**Mode:** mvp
**Depends on**: Phase 4, Phase 5
**Requirements**: LEARN-01, LEARN-02
**Research gate**: User-supplied paper URLs must be reviewed and their relevant claims checked before selecting the learning method. If URLs are not available, method selection remains blocked; do not infer or invent a paper-backed method.
**Success Criteria** (what must be TRUE):
  1. The implemented Rust learning method is traceable to reviewed user-supplied papers and produces harness-level guidance without changing model weights.
  2. Trace-derived strategies are inspectable candidates with versioned provenance; the developer can keep them inactive, activate a benchmark-approved strategy, and revert it.
  3. A candidate is promoted only after repeated benchmark evaluation passes the configured gate; candidates that fail remain inactive and their evaluation evidence is inspectable.
**Plans**: TBD
**UI hint**: yes

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Contracts, Safety Boundary & Fake-Backed Slice | 0/TBD | Not started | - |
| 2. Direct API Coding Slice & Auth | 0/TBD | Not started | - |
| 3. ACP v1 Agent Integration | 0/TBD | Not started | - |
| 4. Reproducible Benchmark & Baseline Gate | 0/TBD | Not started | - |
| 5. Cross-Platform Workflow Hardening | 0/TBD | Not started | - |
| 6. Paper-Informed Reversible Learning | 0/TBD | Not started | - |
