# Requirements: Harness Optimizer MVP

**Defined:** 2026-12-24
**Core Value:** Improve coding-task performance with reusable harness-level strategies, judged against a declared primary metric and protected by non-regression guardrails for success, token use, and elapsed time.

## v1 Requirements

Requirements for the first release. Each maps to at least one roadmap phase.

### TUI and Coding Workflow

- [ ] **UI-01**: The first interface is a customizable Ratatui 0.30.2 + Crossterm 0.29.0 TUI; run state and orchestration remain independent of UI widgets. GUI delivery is deferred.
- [ ] **RUN-01**: Developer can start a coding task against a selected local Git repository from the TUI.
- [ ] **RUN-02**: Developer can see streamed run progress, tool activity, and errors, and can cancel a run.
- [ ] **RUN-03**: Developer can inspect resulting changes while the original checkout and its pre-existing changes remain untouched.
- [ ] **RUN-04**: Developer can run a configured verification command and see its command, exit status, and result separately from the model's completion claim.

### Model Connections

- [ ] **MOD-01**: Developer can connect to a bounded, named set of ACP agents, with supported capabilities and limitations visible.
- [ ] **MOD-02**: Developer can connect to a bounded, named set of direct model APIs, with provider-specific tool and usage behavior represented accurately.
- [ ] **AUTH-01**: Developer can use OAuth for selected providers where supported and can see actionable connection and authentication status; unsupported OAuth is not implied.

### Execution Safety and Traces

- [ ] **SAFE-01**: Every automatic coding run uses a disposable Git worktree so the original checkout and pre-existing changes are preserved.
- [ ] **SAFE-02**: The harness clearly states that a worktree protects the checkout but does not prevent task processes from accessing other host files or the network; it does not claim OS sandboxing.
- [ ] **TRACE-01**: Full run traces are stored locally by default, credentials are never recorded, and raw traces are not uploaded to the strategy service.

### Strategy Optimization and Evaluation

- [ ] **GUIDE-01**: Each strategy candidate is inspectable and versioned, with model/provider and task scope or compatibility range, harness/tool-schema compatibility, provenance, and license metadata.
- [ ] **LEARN-01**: The Rust optimizer uses explicitly selected local run evidence to produce reusable harness-level strategy candidates without changing model weights. The reviewed Harness² and AutoSaddler sources inform the design; the Harness Adapters LoRA method is out of scope.
- [ ] **LEARN-02**: A strategy remains an inactive candidate until repeated benchmark evaluation passes the declared primary-metric threshold and non-regression guardrails; activation is explicit, provenance and evidence remain inspectable, and the user can revert it.
- [ ] **BENCH-01**: Benchmark compares matched guided and no-guidance runs through the same coordinator; selected external coding-harness comparisons are reported separately when conditions are not directly comparable.
- [ ] **BENCH-02**: Benchmark runs use repeatable task/model configurations and report task success, elapsed time, provider-reported token counts or explicit `unknown`, and failures.
- [ ] **BENCH-03**: The primary metric, numeric threshold, and non-regression guardrails are declared after baseline runs and before candidate evaluation; repeated evaluations use clean workspaces and retain failed evidence.

### Package Distribution and Trust

- [ ] **PKG-01**: A minimal self-hostable service supports publishing and fetching versioned strategy packages for reuse by other users without receiving raw traces, credentials, model weights, or repository content. Marketplace and hosted account features are out of scope.
- [ ] **PKG-02**: Before a fetched package can be activated, the client verifies authenticity/trust, license, schema, and exact compatibility, requires local evaluation and explicit user opt-in, and supports pinned rollback; applying a package never executes arbitrary package code or changes tool permissions.

### Capability Staging and Platforms

- [ ] **CAP-01**: Useful Claude Code and Codex capabilities are inventoried and staged as MVP, later, or out of scope; the inventory does not imply unbounded v1 parity.
- [ ] **PLAT-01**: The documented MVP TUI coding workflow is validated on Windows, macOS, and Linux, with platform-specific limitations disclosed.
- [ ] **REUSE-01**: The project reuses suitable maintained libraries/code when they reduce work, verifies license permission before adoption, and defers features or abstractions without a validated MVP need.

## v2 Requirements

Deferred until the TUI workflow, optimizer, and package distribution are validated.

- **UI-02**: Developer can use a GUI or IDE surface in addition to the TUI.
- **AUTO-01**: Developer can use broader search, crawling, research, and general automation.
- **CTRL-01**: Developer can use browser and desktop-control capabilities.
- **SAFE-03**: The harness can provide OS-enforced containment of task processes across supported platforms, if the product later requires protection from hostile code.
- **MOD-03**: Developer can use additional providers beyond the bounded initial provider set.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Model-weight fine-tuning or modification | V1 adaptation is limited to harness-level guidance and strategies. |
| OS sandbox claims for the v1 worktree | A disposable worktree protects the original checkout but does not contain host-file or network access. |
| Hosted user accounts, strategy marketplace, or public leaderboard | The v1 service only needs package publish/fetch; broader product surfaces add scope and trust costs. |
| Universal support for every model/provider | Protocol, authentication, event, and usage capabilities differ; v1 uses a bounded, documented set. |
| Automatic commits, pushes, or PR creation | The developer should review and decide how to integrate task changes. |
| Arbitrary strategy code, hooks, scripts, or tool-permission changes | A strategy is inert declarative guidance, not an execution extension. |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| UI-01, RUN-01, RUN-02, SAFE-01, SAFE-02, TRACE-01, CAP-01 | Phase 1 | Pending |
| RUN-03, RUN-04, MOD-02, AUTH-01 | Phase 2 | Pending |
| MOD-01 | Phase 3 | Pending |
| BENCH-01, BENCH-02, BENCH-03 | Phase 4 | Pending |
| GUIDE-01, LEARN-01, LEARN-02 | Phase 5 | Pending |
| PKG-01, PKG-02 | Phase 6 | Pending |
| PLAT-01, REUSE-01 | Phases 1-7 | Pending |

**Coverage:** 22 v1 requirements; all mapped to one or more roadmap phases.

## Decision Gates

- Confirm the bounded direct-API provider set and ACP agent set during Phases 2 and 3; include OAuth only where supported.
- Choose task set/license, verifier, external comparators, model/config identity, and repeat policy before baseline runs in Phase 4.
- Measure baselines, then declare the primary metric, numeric threshold, and non-regression guardrails before evaluating strategies in Phase 5.
- Define publisher trust/signature policy, package license rules, compatibility rules, and rollback behavior before enabling remote package activation in Phase 6.
- Re-check dependency versions, MSRV, licenses, platform behavior, and package-service threat controls at implementation time.

---
*Requirements defined: 2026-12-24 after research and scope confirmation*
