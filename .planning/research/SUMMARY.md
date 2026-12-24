# Project Research Summary

**Project:** Harness Optimizer MVP
**Domain:** Cross-platform Rust coding-agent harness with a local optimizer and distributable model/task strategy packages
**Researched:** 2026-12-24
**Confidence:** MEDIUM (high for cited source descriptions; medium for project recommendations)

## Executive Summary

Build a local Rust coding-agent harness with a customizable TUI first, a UI-independent run coordinator, bounded ACP and direct-API adapters, a policy-checked tool/workspace boundary, local run traces, and a repeatable benchmark. The product differentiator is an optimizer that produces inspectable, versioned strategy guidance scoped to a model/provider and task, evaluates candidates against a no-guidance baseline, and can share approved packages without shipping model weights, raw traces, repository content, or credentials.

Keep ACP and direct model APIs distinct: ACP is an agent/session protocol whose connected agent commonly owns its tool loop; a direct model API returns provider-shaped turns/tool requests and the harness commonly owns execution. OAuth is provider-specific authentication, not a third transport. A disposable Git worktree protects the active checkout but is not OS-enforced host or network containment.

For the TUI, research recommends Ratatui 0.30.2 with Crossterm 0.29.0. Codex CLI is a reusable Apache-2.0 Rust/Ratatui application, but is tightly coupled to Codex-specific crates; use it as an implementation and UX reference, not as a neutral base without a focused reuse spike. GUI delivery remains deferred.

The reviewed optimizer sources inform bounded editable surfaces, immutable candidates, matched evaluation, and provenance; they do not establish this project's performance or select its learning algorithm. Keep traces local. Make packages inert data, verify trust/license/compatibility locally, require benchmark evidence and explicit opt-in before activation, and retain rollback. Numeric thresholds, first providers/agents, benchmark tasks, and exact trust policy remain decision gates.

## Key Findings

### Stack and reusable foundations

- **Recommended v1 TUI:** Ratatui 0.30.2 + Crossterm 0.29.0 (MIT). Ratatui supplies customizable widgets/layouts; Crossterm supplies cross-platform terminal input and control. Keep run state and execution independent of terminal widgets.
- **Codex CLI:** a full Rust CLI/TUI and the strongest reusable app baseline researched, under Apache-2.0. Its TUI depends on many Codex-specific workspace crates, so integration and upstream-tracking costs are high for a neutral ACP/multi-provider harness.
- **Goose:** useful ACP/backend reference, but its oi-kit runtime is alpha and its Rust TUI direction is changing; not the recommended UI shell.
- **Later GUI:** egui/eframe is the preferred candidate after the TUI validates the shared run/session model. Do not add GUI dependencies to v1.
- Re-check current versions, MSRV, dependency licenses, and platform behavior when implementation starts. Prefer one Cargo package and only the needed dependencies.

### Claude Code and Codex capability inventory

Official product documentation is evidence that a capability is documented, not evidence that it improves coding outcomes or behaves identically across products and surfaces. The inventory in `FEATURES.md` stages runtime/session handling, tool approvals, project context, extensibility, verification, safety, and background workflows.

- **MVP-shaped:** streamed local run status, tool activity, cancellation, bounded output, explicit capabilities/approval states, project instructions, reviewable diffs, and configured verification.
- **Defer:** broad MCP/plugin marketplaces, hooks, automatic memory, multi-agent delegation, scheduling, remote execution, browser/desktop control, and full product-surface parity until a validated coding workflow needs them.
- Codex local CLI/IDE sandboxing and Claude Code Bash sandboxing have different guarantees. Do not transfer either product's safety claim to this harness; v1 promises worktree checkout protection only.

### Optimizer-source findings

- **Google Harness²** ([paper](https://arxiv.org/abs/2610.14224), [repository](https://github.com/google-research/harness2)): two-level recursion; task-level Propose–Probe–Compose uses contrastive probes without ground-truth feedback, while harness-level recursion carries experience forward. Its code represents editable harness files as `Tree = dict[str, str]`, constrains edits through `SurfaceSpec` allowed paths/validators, and uses `BenchmarkAdapter` for tasks, execution, trajectories, deliverables, validation, and scoring. Reported gains are specific to its benchmarks and setup.
- **Microsoft AutoSaddler** ([paper V1](https://arxiv.org/abs/2608.23041), [repository/V2 architecture](https://github.com/microsoft/AutoSaddler/blob/main/docs/v2-architecture.md)): keep the V1 paper and current V2 repo distinct. V1 describes diagnosing trace failures, structured patches, matched before/after training-batch evaluation, then dev-data selection. V2 documents content-addressed immutable candidates; typed `Candidate`, `Case`, `Observation`, `Evaluation`, and `ArtifactRef` records; split-aware evaluation; and append-only events.
- **Hugging Face Harness Adapters:** the user-supplied singular URL `/harness-adapter` returns 404; the working article is plural, [`/harness-adapters`](https://huggingface.co/blog/harness-hub/harness-adapters). It describes LoRA weight adapters trained with GRPO/AsyncGRPO and task verifiers, plus `safeagents` tool-call checks during training. Weight adaptation is outside this project's no-weight-update boundary. Its cross-harness scores are not directly comparable.

### Minimal architecture recommendation

Use the existing local run coordinator and one Cargo package with small `strategy`, `optimizer`, `benchmark`, and `catalog` boundaries. Both interactive and benchmark execution must use the same coordinator. Keep the TUI presentation-only; preserve provider-native events and usage unknowns; apply tool validation/permissions outside model guidance.

1. Store full run traces locally by default; exclude credential values before persistence. The optimizer consumes only explicitly selected local evidence.
2. Emit declarative, inert packages with immutable digest/version, provider/model and task scope, harness/tool-schema compatibility, provenance, license, and optional aggregate evaluation evidence. No package code, hooks, permission changes, trace bodies, repository content, or credentials.
3. Run baseline and candidate through the same coordinator on clean, matched workspaces. Keep task success, elapsed time, and provider-reported token usage (or `unknown`) distinct. Set thresholds after baselines and before candidate evaluation; failed/incomplete candidates stay inactive.
4. A minimal self-hostable server publishes and fetches packages only, without marketplace or hosted-account features. Fetching is not activation. The client verifies digest/signature under a trust policy, schema, provenance/license, and compatibility; the user opts in after local evaluation; the client pins and can revert the package.
5. A signature establishes origin/integrity under a trust policy, not safety or quality. Treat downloaded guidance as untrusted input and keep policy enforcement outside the model.

Do not build a generic plugin/evolution platform, recursive search, arbitrary package code execution, online auto-activation, or a public benchmark marketplace for v1.

### Critical pitfalls and mitigations

- **Strategy prompt injection / policy weakening:** treat package text as untrusted; package content cannot change tool permissions, approval rules, credentials, or endpoints. Enforce authorization and argument checks in harness code.
- **Package supply chain and licensing:** client-side digest/signature verification, explicit publisher trust, immutable identity, provenance, license, strict schema, exact compatibility checks, local opt-in, and pinned rollback. Unknown or invalid metadata fails closed. A valid signature is not a safety verdict.
- **Trace and source leakage:** do not collect known credential fields; keep full traces local; test synthetic secret canaries across files, logs, crash paths, server requests, and exports. Publish only separately reviewed minimal package content.
- **Misleading isolation:** worktrees do not restrict host-file/network access. Disclose the boundary; do not claim sandboxing.
- **Benchmark false positives:** audit tasks/verifiers, use clean matched runs and held-out data when feasible, repeat, pin task/model/harness/config, declare gates in advance, retain failures, and report success/tokens/time separately. External comparisons are contextual unless genuinely matched.
- **Process cancellation:** terminate/reap process scopes before reporting completion or deleting a worktree; test descendants on each target OS and surface cleanup failures.

## Roadmap Implications

A dependency-aware MVP roadmap should cover these outcomes without promising unbounded Claude Code/Codex parity:

1. **TUI and safe run foundation:** reusable UI decision, UI-neutral contracts, fake-backed start/stream/cancel/review/verify flow, disposable worktree, local trace, and honest safety disclosure.
2. **Bounded real connections:** selected direct API provider(s) and ACP agent(s) behind distinct adapters; provider-specific OAuth only where supported; expose actual capabilities and usage.
3. **Repeatable baseline and evaluator:** same coordinator, clean workspaces, task licensing/verifier, repeat policy, reports, and thresholds declared after baseline and before candidate evaluation.
4. **Local strategy lifecycle:** candidate generation from selected local evidence, inspectable provenance/compatibility, matched benchmark gate, inactive-on-failure, explicit activation, and rollback.
5. **Package distribution:** minimal publish/fetch server plus client trust, license, compatibility, and no-code-execution gates; no raw trace or credential transfer.
6. **Cross-platform release hardening:** validate terminal restoration, cancellation/process cleanup, worktrees, selected integrations, and disclosed degraded states on Windows/macOS/Linux.

Exact phase boundaries and ordering should follow confirmed requirements and implementation dependencies. Provider names, benchmark choices, numeric thresholds, and trust-policy details remain explicit gates rather than research assumptions. Promotion uses a declared primary metric with non-regression guardrails on the remaining metrics; values are set after baseline runs.

## Confidence and Gaps

| Area | Confidence | Notes |
|---|---|---|
| TUI/framework and competitor feature facts | Medium-high | Based on current official project/product docs; version, platform, and surface behavior can change. |
| Optimizer source descriptions | High for the reviewed artifacts | External source claims are not evidence of this project's performance; HF singular URL is invalid. |
| Architecture and safety recommendations | Medium | Sound boundaries are supported, but providers, benchmark, trust policy, and deployment constraints remain open. |
| Strategy-learning efficacy | Unknown | No algorithm selected and no project-specific baseline/evaluation exists. |

Resolve during roadmap/phase planning: first direct provider and ACP agent; benchmark tasks, licenses, evaluator, external comparators, repeats and retry policy; numeric metric gates; server deployment scope; package signing/publisher trust and licensing policy; retention/deletion controls; exact dependency versions/MSRV and platform test matrix.

## Sources

Detailed citations and source notes are in [`STACK.md`](STACK.md), [`FEATURES.md`](FEATURES.md), [`PITFALLS.md`](PITFALLS.md), and [`ARCHITECTURE.md`](ARCHITECTURE.md). Primary optimizer inputs:

- [Google Research Harness²](https://github.com/google-research/harness2) and [paper](https://arxiv.org/abs/2610.14224)
- [Microsoft AutoSaddler](https://github.com/microsoft/AutoSaddler), [V1 paper](https://arxiv.org/abs/2608.23041), and [V2 architecture](https://github.com/microsoft/AutoSaddler/blob/main/docs/v2-architecture.md)
- Hugging Face [Harness Adapters](https://huggingface.co/blog/harness-hub/harness-adapters); supplied singular URL was checked and returns 404.

---
*Research completed: 2026-12-24*
*Ready for requirements/roadmap scoping: yes; implementation choices listed above remain phase-gated.*
