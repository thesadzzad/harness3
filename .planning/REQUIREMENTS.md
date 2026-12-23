# Requirements: Rust Adaptive Model Harness

**Defined:** 2026-12-23  
**Core Value:** Help models complete coding tasks with a higher success rate, fewer tokens, and less elapsed time by teaching and adapting harness-level tool-use strategies.

## v1 Requirements

Requirements for the first release. Each maps to one roadmap phase.

### TUI Coding Workflow

- [ ] **RUN-01**: Developer can start a coding task against a selected local Git repository from the TUI.
- [ ] **RUN-02**: Developer can see streamed run progress, tool activity, and errors, and can cancel a run.
- [ ] **RUN-03**: Developer can inspect the resulting diff, while the original checkout and its pre-existing changes remain untouched.
- [ ] **RUN-04**: Developer can run a configured verification command and see the command, exit status, and result separately from the model's completion claim.

### Model Connections

- [ ] **MOD-01**: Developer can connect to an initial, documented set of ACP agents, with supported capabilities and limitations visible.
- [ ] **MOD-02**: Developer can connect to an initial, documented set of direct model APIs, with provider-specific tool and usage behavior represented accurately.
- [ ] **AUTH-01**: Developer can use OAuth for selected providers where supported and can see actionable connection and authentication status.

### Execution Safety

- [ ] **SAFE-01**: Each automatic coding run uses a disposable Git worktree so the original checkout and pre-existing changes are preserved.
- [ ] **SAFE-02**: The harness clearly tells developers that a worktree protects the checkout but does not prevent task processes from accessing other host files or the network; it does not claim OS sandboxing.

### Trace-Guided Learning

- [ ] **TRACE-01**: The harness records full run traces locally by default, does not upload them, and never records credential values.
- [ ] **GUIDE-01**: The harness gives each connected model inspectable, versioned runtime guidance on using available tools.
- [ ] **LEARN-01**: The harness uses execution traces and user-supplied research papers to implement a Rust, harness-level method that produces reusable tool-use strategies without changing model weights.
- [ ] **LEARN-02**: A learned strategy remains a candidate until benchmark-gated; activated strategies retain provenance and can be reverted.

### Benchmark and Evaluation

- [ ] **BENCH-01**: Developer can compare guided runs with the same harness running without learned guidance and with selected external coding harnesses; external comparisons are reported separately when not directly comparable.
- [ ] **BENCH-02**: Benchmark runs use repeatable task and model configurations and report task success, elapsed time, token counts when supplied by the provider, and failures; unavailable token counts are reported as unknown.
- [ ] **BENCH-03**: Numeric improvement thresholds are set after baseline runs and before strategy evaluation; a strategy is promoted only if repeated evaluation meets the thresholds for task success, token use, and elapsed time.

### Cross-Platform Support

- [ ] **PLAT-01**: The first-release TUI coding workflow is supported on Windows, macOS, and Linux, with platform-specific limitations disclosed.

## v2 Requirements

Deferred until the TUI coding workflow and learning benchmark are validated.

### Interfaces and Additional Domains

- **UI-01**: Developer can use a GUI or IDE surface in addition to the TUI.
- **AUTO-01**: Developer can use broader search, crawling, research, and general automation capabilities.
- **CTRL-01**: Developer can use browser and desktop-control capabilities.

### Future Safety and Integrations

- **SAFE-03**: The harness can provide OS-enforced containment of task processes across supported platforms, if the product later requires protection from hostile code.
- **MOD-03**: Developer can use additional model providers beyond the bounded initial provider set.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Model-weight fine-tuning or modification | V1 learning is limited to harness-level guidance and strategies. |
| OS sandbox claims for the v1 worktree | A disposable worktree protects the original checkout but does not contain host-file or network access. |
| Universal support for every model/provider | Protocol, authentication, event, and usage capabilities differ; v1 uses a bounded, documented set. |
| Automatic commits, pushes, or PR creation | The developer should review and decide how to integrate task changes. |

## Traceability

Which phases cover which requirements. Filled during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| RUN-01 | Phase 1 | Pending |
| RUN-02 | Phase 1 | Pending |
| RUN-03 | Phase 2 | Pending |
| RUN-04 | Phase 2 | Pending |
| MOD-01 | Phase 3 | Pending |
| MOD-02 | Phase 2 | Pending |
| AUTH-01 | Phase 2 | Pending |
| SAFE-01 | Phase 1 | Pending |
| SAFE-02 | Phase 1 | Pending |
| TRACE-01 | Phase 1 | Pending |
| GUIDE-01 | Phase 2 | Pending |
| LEARN-01 | Phase 6 | Pending |
| LEARN-02 | Phase 6 | Pending |
| BENCH-01 | Phase 4 | Pending |
| BENCH-02 | Phase 4 | Pending |
| BENCH-03 | Phase 4 | Pending |
| PLAT-01 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 17 total
- Mapped to phases: 17
- Unmapped: 0 ✓

---
*Requirements defined: 2026-12-23*
*Last updated: 2026-12-23 after roadmap creation*
