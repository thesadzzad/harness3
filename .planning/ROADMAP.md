# Roadmap: Harness Optimizer MVP

## Overview

This milestone validates a local Rust coding-agent harness and its central optimizer hypothesis in dependency order: customizable TUI and checkout-safe run foundation; bounded direct-API and ACP integrations; matched benchmark baseline; local strategy generation and gated lifecycle; minimal self-hostable package distribution; then cross-platform release hardening. Strategies are inert guidance, not executable plugins or model weights. Full traces stay local and credentials are never recorded. A disposable Git worktree protects the original checkout but is not host/network containment.

Ratatui 0.30.2 + Crossterm 0.29.0 are the selected TUI foundation; Codex CLI is a reference, not the default fork. Benchmark promotion declares one primary metric plus non-regression guardrails after baselines and before candidate evaluation. The initial providers/agent, benchmark set, metric values, and package trust policy remain explicit decision gates.

## Phases

- [ ] **Phase 1: Customizable TUI & Safe Run Foundation** — Deliver a fake-backed TUI workflow with disposable worktrees, local traces, and accurate safety disclosure.
- [ ] **Phase 2: Direct API Coding & Provider Auth** — Complete and review a coding task through a named direct API provider with provider-specific behavior.
- [ ] **Phase 3: ACP v1 Agent Integration** — Connect to a named ACP agent through its distinct session lifecycle and expose negotiated capabilities.
- [ ] **Phase 4: Repeatable Benchmark & Baseline** — Establish matched no-guidance baselines, repeatable task evaluation, and predeclared metric gates.
- [ ] **Phase 5: Local Optimizer & Strategy Lifecycle** — Generate inspectable candidates from selected local evidence and gate activation on benchmark results.
- [ ] **Phase 6: Minimal Strategy Package Service** — Publish/fetch trusted, compatible strategy packages without distributing traces, credentials, source, or weights.
- [ ] **Phase 7: Cross-Platform Release Hardening** — Validate the documented workflow and disclose limitations on Windows, macOS, and Linux.

## Phase Details

### Phase 1: Customizable TUI & Safe Run Foundation
**Goal**: Developers can exercise a customizable, checkout-safe coding workflow through a TUI without a live provider.
**Mode:** mvp
**Depends on**: Nothing
**Requirements**: UI-01, RUN-01, RUN-02, SAFE-01, SAFE-02, TRACE-01, CAP-01
**Success Criteria** (what must be TRUE):
  1. Ratatui/Crossterm provide the TUI shell, with an app-owned theme/palette path for restyling; run state and orchestration do not depend on TUI widget types.
  2. Developer can choose a local Git repository and start a deterministic fake-backed task, see streamed status/tool activity/errors, and cancel it with terminal state restored.
  3. Every automatic run uses a disposable worktree; fake runs leave original files and pre-existing staged/unstaged changes untouched.
  4. Full traces are stored locally by default, synthetic credential canaries are absent, and no trace or repository content is sent to a server.
  5. User-facing help states that worktrees protect checkout state but do not block host-file or network access and are not an OS sandbox.
  6. The capability inventory classifies the relevant Claude Code and Codex features as MVP, later, or out of scope without promising full parity.
**Plans**: TBD
**UI hint**: yes

### Phase 2: Direct API Coding & Provider Auth
**Goal**: Developers can complete, inspect, and verify a coding task through a named direct API provider with its actual tool, usage, and auth behavior.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: RUN-03, RUN-04, MOD-02, AUTH-01
**Decision gate**: Select the bounded initial direct-API provider set; implement OAuth only for provider-supported flows.
**Success Criteria** (what must be TRUE):
  1. A named direct API provider completes a coding task through a harness-owned tool loop; provider-specific tool, streaming, usage, and failure semantics are represented accurately.
  2. For selected providers that support OAuth, the provider-specific flow works with actionable auth status; unsupported OAuth is not implied and credentials never appear in traces/logs.
  3. Developer can inspect the resulting diff in the run worktree while original checkout state remains untouched.
  4. Developer can run a configured verification command and see its command, exit status, and result separately from the model's completion claim.
**Plans**: TBD
**UI hint**: yes

### Phase 3: ACP v1 Agent Integration
**Goal**: Developers can connect to a named ACP agent and understand its separate session-based execution path.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: MOD-01
**Decision gate**: Select the bounded initial ACP agent set and record stable-v1 support, auth, and capability limits.
**Success Criteria** (what must be TRUE):
  1. Developer can start and close an ACP v1 session with a named initial agent through the protocol's supported transport.
  2. The TUI shows negotiated agent capabilities and limitations without presenting ACP as a direct model API or assuming harness ownership of the agent's tool loop.
  3. Session updates, permission requests, cancellation, process cleanup, and unknown/unavailable usage fields are represented honestly.
  4. ACP roots and permission callbacks are not described as OS sandbox enforcement.
**Plans**: TBD
**UI hint**: yes

### Phase 4: Repeatable Benchmark & Baseline
**Goal**: Developers can compare repeatable task runs through the same coordinator without overstating unavailable or incomparable measurements.
**Mode:** mvp
**Depends on**: Phase 2, Phase 3
**Requirements**: BENCH-01, BENCH-02, BENCH-03
**Decision gate**: Select task set and license, verifier, external comparators, exact model/config identity, warm-cache policy, and repeat/retry rules.
**Success Criteria** (what must be TRUE):
  1. Each benchmark attempt starts from a clean, pinned task/workspace and uses the same run coordinator, model/config, budget, and verifier for matched guided/no-guidance comparisons.
  2. Reports retain per-run and per-task results: success, elapsed time, provider-reported token counts or `unknown`, failures, retries, and configuration identity; incomparable external harness results are labeled separately.
  3. No-guidance baselines are repeated and recorded before strategy evaluation; every attempt has a unique manifest and failed evidence is retained.
  4. After baseline measurement and before evaluating any strategy candidate, the developer records the primary metric, its numeric improvement threshold, and non-regression guardrails for the remaining metrics.
**Plans**: TBD
**UI hint**: yes

### Phase 5: Local Optimizer & Strategy Lifecycle
**Goal**: Developers can inspect and evaluate reusable strategy candidates derived from selected local evidence without changing model weights.
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: GUIDE-01, LEARN-01, LEARN-02
**Research gate**: The source review is complete. Select the smallest project-specific candidate-generation method only after baseline/task evidence can evaluate it; do not treat external reported gains as this project's results.
**Success Criteria** (what must be TRUE):
  1. The Rust optimizer consumes explicitly selected local run evidence and emits an inert, declarative, versioned candidate with provider/model and task scope, tool-schema compatibility, provenance, and license metadata.
  2. Candidate generation does not receive evaluator truth or held-out answers; the package cannot execute code, alter tool permissions, or contain credentials/raw traces/repository content.
  3. Candidate and no-guidance baseline are evaluated through the same coordinator on clean matched workspaces, with at least two repeated evaluations and inspectable retained evidence.
  4. A candidate that fails the declared primary metric or any non-regression guardrail remains inactive; a passing candidate still requires explicit user activation and can be reverted.
**Plans**: TBD
**UI hint**: yes

### Phase 6: Minimal Strategy Package Service
**Goal**: Developers can publish and fetch reusable strategy packages through a minimal self-hostable service without transferring private run data.
**Mode:** mvp
**Depends on**: Phase 5
**Decision gate**: Define trusted publishers/signatures, package licensing rules, compatibility policy, and server deployment/auth boundaries before enabling remote activation.
**Success Criteria** (what must be TRUE):
  1. The service supports publish/fetch round-trips for versioned packages and has no v1 marketplace or hosted-account requirement.
  2. Network payloads contain package artifacts/required metadata only: no raw traces, repository contents, credentials, or model weights.
  3. The client verifies digest/signature under its trust policy, schema, license/provenance, and exact provider/model/task/harness compatibility before activation; unsigned, untrusted, incompatible, malformed, or unlicensed fixtures are rejected.
  4. Fetching never activates a package. Local evaluation and explicit user opt-in are required; activation pins the package digest and rollback restores the prior strategy.
  5. Package application executes no arbitrary package code and cannot grant tool permissions or bypass approvals.
**Plans**: TBD
**UI hint**: yes

### Phase 7: Cross-Platform Release Hardening
**Goal**: Developers can complete the documented v1 workflow on Windows, macOS, and Linux with platform-specific limits visible.
**Mode:** mvp
**Depends on**: Phase 6
**Requirements**: PLAT-01, REUSE-01
**Success Criteria** (what must be TRUE):
  1. The supported TUI workflow, selected direct provider, and selected ACP agent are exercised on Windows, macOS, and Linux; limitations/degraded capabilities are documented instead of implying parity.
  2. Terminal restoration, cancellation and descendant-process cleanup, worktree creation/cleanup, path handling, and auth/store behavior are verified on each target OS; cleanup failures remain visible and do not cause false success.
  3. Adopted dependencies and any reused code have verified license permission and required notices; dependency versions/MSRV are rechecked against supported platforms.
**Plans**: TBD
**UI hint**: yes

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Customizable TUI & Safe Run Foundation | 0/TBD | Not started | - |
| 2. Direct API Coding & Provider Auth | 0/TBD | Not started | - |
| 3. ACP v1 Agent Integration | 0/TBD | Not started | - |
| 4. Repeatable Benchmark & Baseline | 0/TBD | Not started | - |
| 5. Local Optimizer & Strategy Lifecycle | 0/TBD | Not started | - |
| 6. Minimal Strategy Package Service | 0/TBD | Not started | - |
| 7. Cross-Platform Release Hardening | 0/TBD | Not started | - |
