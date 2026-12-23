# Project Research Summary

**Project:** Rust Adaptive Model Harness
**Domain:** Cross-platform, local Rust TUI harness for individual developers to run coding tasks through ACP agents and direct model APIs, with provider-specific OAuth, isolated workspaces, and measurable harness-level adaptation
**Researched:** 2026-12-23
**Confidence:** MEDIUM

## Executive Summary

This is a local coding-agent harness, not a new general-purpose chatbot or a universal provider abstraction. Established implementations point toward a responsive TUI around a run coordinator, bounded adapter integrations, an explicit tool/workspace policy boundary, and inspectable run records. The central architectural decision is to keep **ACP and direct APIs distinct**: ACP is an agent/session protocol in which the connected agent commonly owns its tool loop; a direct model API returns provider-shaped turns/tool requests and the harness commonly owns execution. **OAuth is an authentication flow, not a third equivalent transport**; its scopes, redirects, refresh rules, and relationship to ACP-agent authentication are provider-specific. Normalize the event envelope and capability reporting, not away these differences. ([ARCHITECTURE.md](ARCHITECTURE.md); [STACK.md](STACK.md))

Recommended implementation: one Rust 2024 package (MSRV 1.88 initially), Ratatui/Crossterm, Tokio, the official ACP Rust SDK on stable v1, and separate Reqwest/Serde direct-provider adapters for a deliberately bounded first provider matrix. Use a fake-backed vertical slice to settle run lifecycle, event/capability types, cancellation, workspace and policy boundaries, and metadata-first JSONL traces before adding live integrations. Use a native credential store for secrets; add OAuth plumbing only for a selected, verified provider flow. Keep SQLite, broad frameworks, plugins, and other scope-expanding dependencies deferred. ([STACK.md](STACK.md); [ARCHITECTURE.md](ARCHITECTURE.md))

The principal risk is an unsafe or misleading meaning of “isolated”: worktrees separate routine edits from the active checkout, and approval prompts express policy, but neither is an OS sandbox. Define whether V1 promises checkout protection or hostile-code containment before enabling unattended execution; if it promises the latter, select and adversarially verify an enforced backend on every supported OS. Other gating risks are provider incompatibility, credential/trace leakage, and invalid benchmark claims. Instrument a matched no-guidance baseline before learning; report success, tokens, and elapsed time separately and require evidence of improvement in all three. The user’s learning-paper URLs are still pending: retain a versioned, inspectable guidance seam and benchmark now, but leave the learning method explicitly undecided until those papers are reviewed. No model-weight updates are in scope. ([PITFALLS.md](PITFALLS.md); [FEATURES.md](FEATURES.md); [.planning/PROJECT.md](../PROJECT.md))

## Key Findings

### Recommended Stack

Start with one package and explicit module boundaries, not a multi-crate workspace. The package/version recommendations below are point-in-time research values from 2026-12-23; lock the dependency graph and re-check compatibility/MSRV at implementation time.

**Core technologies:**
- **Rust 2024, MSRV 1.88:** meets the cited Ratatui, ACP SDK, and keyring floors; optional rusqlite would raise the floor to 1.89.
- **Ratatui 0.30.2 + Crossterm 0.29.0:** cross-platform TUI rendering/input; keep render synchronous and application state/event handling in the harness.
- **Tokio 1.54.1:** async coordination for provider streams, subprocess I/O, cancellation, and timers; enable only required features.
- **Reqwest 0.13.5 + Serde 1.0.230 / serde_json 1.0.157:** provider-specific direct API requests, streams, payloads, and versioned trace serialization. Avoid a generic abstraction that erases provider tool/usage semantics.
- **agent-client-protocol 5.10.0:** official ACP SDK, stable v1 baseline. ACP v2 is Preview/draft and the Rust interface is behind an unstable feature; do not make it the V1 compatibility baseline without a specific agent need.
- **Clap 4.6.10, tracing 0.1.45 / tracing-subscriber 0.3.24, directories 6.0.0, keyring 4.2.0:** CLI/config, redacted diagnostics, OS-specific data directories, and native credential storage. Linux secret-service availability/lock errors need explicit handling.
- **oauth2 5.0.0, conditional:** add only after provider and flow selection. Its built-in Reqwest adapter targets Reqwest 0.12, so review the adapter boundary before combining it with Reqwest 0.13. OAuth is not a universal transport, nor does direct-provider OAuth necessarily authenticate ACP agents.
- **Versioned per-run JSONL + manifest:** first source of truth for event sequence, task/model/config/guidance identity, outcomes, timing, and provider-reported usage. Minimize/redact content by default. Add rusqlite only if repeated queries become a measured bottleneck; keep trace files authoritative.

### Expected Features

**Must have (table stakes):**
- Select a local repository and coding task; expose a bounded, named set of supported connections and actionable auth/connection status.
- Responsive streamed TUI with current run/tool state, errors, bounded output, interrupt/cancel, and clear unsupported capabilities.
- Automatic task execution in a per-run workspace with protection for existing developer changes, a visible risk policy, reviewable diff/export, and configured verification results. Do not claim the workspace or approval prompt contains host access.
- Cross-platform core workflow (Windows, macOS, Linux), checked against actual OS behavior rather than inferred from a shared interface.
- Local structured run evidence and resource metrics; token values absent from a provider must remain **unknown**, not fabricated. Keep raw prompts/source/tool content off by default.

**Should have (competitive and central to the project):**
- Versioned, inspectable runtime tool-use guidance independent of model weights.
- A small paired benchmark using the same coordinator for no-guidance baseline and guided runs, matched on task/model/settings/verification and fresh starting workspace. Report task success, token use, and elapsed time independently, with retries/sample counts/failure categories and artifacts sufficient to inspect comparisons.
- One **paper-informed, reversible harness-level learning method** evaluated against baseline. This is a V1 requirement in project scope, but method selection is blocked on the user’s paper URLs. Candidate trace-derived guidance must not be automatically promoted without provenance and validation.
- Capability-aware comparisons across the selected ACP, direct API, and OAuth-backed configurations; do not claim parity where event visibility, cancellation, permissions, or usage differs.

**Defer (v2+ or until validation):**
- GUI/IDE, browser or desktop control, search/crawling/research, and general automation.
- Arbitrary MCP/plugin marketplace, multi-agent swarms, hosted/remote execution, and universal provider coverage/fallback.
- Large repository indexing/RAG, SQLite-first persistence, automatic commits/pushes, and opaque online/model-weight updates. Expand only when evidence justifies the added surface.

### Architecture Approach

Use one local process with a TUI shell, a provider-neutral **run coordinator**, edge adapters, one policy/tool gateway, per-run workspace/process management, a versioned local trace sink, and an independent benchmark controller/evaluator. Interactive and benchmark runs must use the same coordinator. Keep the TUI presentation-only and single-writer; send commands and sequenced events across bounded channels. Direct-API tool calls flow through the coordinator-owned tool loop and policy gateway. ACP has its own session initialization, negotiated capabilities, updates, permission responses, cancellation, and process lifecycle; its connected agent may execute tools itself. Route both to a loss-aware run-event envelope and preserve provider-native metadata/unknowns. OAuth credentials go through an auth broker and OS credential store only to the relevant adapter.

**Major components:**
1. **TUI + app state** — input/actions, streamed run/tool/approval/benchmark display; no network or process I/O in drawing.
2. **Run coordinator** — shared run lifecycle, budgets, policy, guidance snapshot, cancellation, backend selection, and terminal outcome for interactive and benchmark execution.
3. **Backend adapters** — separate ACP session adapter and one module per selected direct API provider; expose capabilities and preserve raw/provider-specific details.
4. **Auth broker + secret store** — provider-specific OAuth/API credential handling; no credentials in command args, ordinary config, logs, or traces.
5. **Tool gateway + workspace/process supervisor** — validate requests and paths at point of use, apply policy/approval, bound outputs, run/terminate/reap children, and report the actual enforcement level.
6. **Trace sink + strategy seam** — metadata-first, append-only event data and versioned guidance/provenance; learning logic remains pending paper review.
7. **Benchmark controller + evaluator** — clean task reset, matched runs, separate grading boundary, reproducible report and per-run artifacts.

### Critical Pitfalls

1. **Calling a worktree/approval flow a sandbox** — state the threat model; use a disposable checkout for rollback, but select/test actual filesystem, network, and process enforcement on each OS if hostile-code containment is required. A sandbox setup failure must not silently fall back to unrestricted execution.
2. **Flattening ACP into a direct model API** — distinct state machines and tool ownership, explicit version/capability contracts, adapter tests for event order/errors/cancel, and provider-native metadata. ACP permission requests are not enforcement.
3. **Leaking native-app credentials** — system browser + PKCE for public native OAuth where provider-supported; least scopes; OS credential store; test refresh, revocation, logout, restart, and credential-canary leakage. Do not embed a client secret.
4. **Recording sensitive traces or promoting unvalidated guidance** — metadata/minimal summaries by default, explicit content opt-in and retention/deletion, redact before persistence, and keep candidate extraction separate from promotion with provenance and regression/held-out evaluation.
5. **Claiming a benchmark win from incomparable runs** — pin task/source/model/tool/guidance/evaluator/limits/environment, start each arm clean, separate tuning from held-out evaluation, repeat stochastic runs, state pass@N/retry policy, and report success/tokens/time independently. Never turn missing provider usage into exact counts.

Also test usage accounting per call/attempt to avoid double-counting retries or nested events. Exact usage semantics remain provider-specific. ([PITFALLS.md](PITFALLS.md))

## Implications for Roadmap

Based on dependencies across the four files, suggested phase structure:

### Phase 1: Contracts, threat model, and fake-backed vertical slice
**Rationale:** Adapter, policy, trace, and benchmark work depends on honest boundaries. Resolve whether “isolated” means protection from edits to the active checkout or hostile-code containment, and define the first provider/agent candidates before building abstractions.  
**Delivers:** Rust/TUI skeleton; RunSpec, loss-aware RunEvent, capabilities, permission/usage (unknown supported), lifecycle/budget/cancel contracts; fake backend; metadata-first versioned trace/manifest; a disposable workspace and policy design. No claim of OS containment and no unattended untrusted-code execution until the safety gate is met.  
**Addresses:** TUI, run observability, local records, cross-platform foundations.  
**Avoids:** ACP/API flattening; premature universal abstractions; misleading isolation claims.

### Phase 2: Safe direct-API coding slice and selected provider authentication
**Rationale:** A direct API proves the harness-owned model/tool loop and provides the first end-to-end path for tool guidance, verification, and baseline instrumentation. OAuth belongs here only if the selected provider requires/supports it.  
**Delivers:** One named direct API adapter; provider-specific stream/usage/error handling; bounded coding tools through the common policy gateway; OAuth PKCE/system-browser flow where applicable and native secret storage; workspace/process lifecycle, diff, configured check result, and an early no-guidance baseline trace. Add a genuine OS sandbox before any hostile-code promise; otherwise label the narrower workspace guarantee.  
**Uses:** Reqwest/Serde, Tokio, keyring, JSONL/manifest, coordinator and workspace boundaries.  
**Addresses:** Direct API + OAuth requirements, coding workflow, safe change review, runtime guidance seam.  
**Avoids:** Credential leakage, stale/ambiguous usage, and treating a worktree or prompt as containment.

### Phase 3: ACP v1 session integration
**Rationale:** ACP is a separate protocol and agent-owned execution path, so implementing it as a distinct adapter after the coordinator contracts are exercised reduces the chance of a false common denominator.  
**Delivers:** Official SDK stable-v1 client/session lifecycle, stdio/process hygiene, capability negotiation, streamed updates, permission flow, cancellation and cleanup against at least one selected ACP agent; UI/trace displays unsupported fields honestly.  
**Uses:** agent-client-protocol 5.10.0 stable v1; shared run event envelope, auth broker only for ACP-advertised/agent-supported auth.  
**Addresses:** ACP V1 connection requirement and comparable-but-not-identical run visibility.  
**Avoids:** Assuming direct-provider OAuth applies to an ACP agent, or assuming ACP roots/permission callbacks sandbox its subprocess.

### Phase 4: Reproducible benchmark and baseline gate
**Rationale:** Learning claims are uninterpretable without a stable runner, task reset, evaluator, and matched baseline. The benchmark must test the same path a developer uses.  
**Delivers:** Small licensed/controlled task set and verifier (to be chosen); fresh workspaces per attempt; same coordinator for guidance-off baseline and guided condition; pinned manifests/cache keys; repeated runs and reports for task success, tokens, elapsed time, retries, and failures. Define sample counts, pass@N and meaningful improvement thresholds before reading a “win.” Keep any non-comparable/missing usage visibly unknown.  
**Addresses:** Paired baseline-versus-guided benchmark and all three project success metrics.  
**Avoids:** Tuning/evaluation leakage, stale cache reuse, model/scaffold drift, cherry-picked best runs, and invented token values.

### Phase 5: Cross-platform safety and adapter hardening
**Rationale:** Platform and provider differences affect actual safety and measurement; a shared Rust interface does not establish equivalent behavior.  
**Delivers:** Windows/macOS/Linux validation for terminal restoration, OAuth callback/storage, paths/symlinks, process-tree cancel/reap, workspace cleanup, stream/error handling, and the selected isolation backend. Adversarially test forbidden filesystem/network access if containment is promised; expose unsupported/degraded states and fail closed where required.  
**Addresses:** Cross-platform release gate, risky-action policy, reliable cancellation and comparable adapter behavior.  
**Avoids:** Silent fallback to weaker execution or false parity claims.

### Phase 6: Paper-informed harness-level learning
**Rationale:** Research-paper review is a genuine method-selection dependency, not a reason to delay instrumentation or baseline work.  
**Delivers:** After the user supplies URLs and claims are reviewed, the smallest paper-supported Rust method for producing versioned runtime guidance from traces; a candidate/promotion/revert workflow with provenance; held-out and regression evaluation against the frozen baseline. Keep model weights unchanged.  
**Addresses:** Trace-informed strategy learning and runtime tool-use guidance.  
**Avoids:** Inventing a method from search snippets, overfitting traces, silent prompt/permission rewrites, or claiming efficacy without controlled results.

### Phase Ordering Rationale

- The event/capability contract and run boundary precede live adapters; the direct API and ACP remain separate behind that contract.
- A direct API can establish the first harness-owned tool loop and preliminary baseline; full benchmark claims wait until task reset, evaluator, comparisons, and all required adapter behavior are explicit.
- Trace schema and privacy controls come before learning; benchmark and held-out gates come before strategy promotion.
- The safety gate is a prerequisite to unattended execution. If V1 requires hostile-code containment, research and implementation of an enforced backend must move before the live autonomous slice.
- Apply YAGNI: one package, a bounded provider set, no SQLite until query need, no plugin/GUI/broad automation scope.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 1/2:** Threat model and enforceable sandbox options across Windows/macOS/Linux; provider matrix, hosted vs local tool behavior, OAuth scopes/redirect/refresh rules, and exact native credential-store behavior.
- **Phase 3:** Selected ACP agent compatibility, stable-v1 support, authentication methods, cancellation behavior, and current SDK/TCK status. ACP v2 is not a default.
- **Phase 4:** Dataset/task licensing, evaluator trust, baseline identity, run count, model/version drift, pass@N and thresholds, and comparable token accounting.
- **Phase 6:** **Mandatory user-paper review** before choosing the learning method, trace fields, and evaluation protocol. Do not invent paper-backed conclusions.

Phases with standard patterns (skip research-phase unless a selected integration creates a new question):
- **Phase 1 TUI/event-loop and JSONL scaffolding:** Established Ratatui/Tokio/application-owned-state and append-only serialization patterns, once boundaries are decided.
- **Basic diff display and configured test/check reporting in Phase 2:** Conventional local developer workflow; research only if the chosen verifier/sandbox adds special constraints.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Official project docs and registry metadata support the point-in-time versions and compatibility claims; provider selection, auth flow, sandbox, and dependency graph still need validation. |
| Features | MEDIUM | Product documentation from several coding agents converges on visible execution, permissions, diffs, verification, and traces; this is a reasoned category baseline, not user research or comparative-performance evidence. |
| Architecture | MEDIUM | Protocol/API/security documentation supports the boundaries; exact agents/providers, threat model, benchmark and trace/learning needs are unresolved. |
| Pitfalls | MEDIUM overall; LOW for learning efficacy claims | Primary documentation supports safety, auth, protocol, privacy and evaluation cautions. The papers are absent, so learning-method efficacy and failure claims cannot be verified. |

**Overall confidence:** MEDIUM. The integration architecture and safety cautions are well-supported as engineering guidance, but no research here demonstrates that the eventual harness improves task success, token use, or elapsed time.

### Gaps to Address

- **User paper URLs and claims:** Obtain and review before specifying any learning method; record unresolved or non-matching claims rather than assuming efficacy.
- **Provider/auth matrix:** Name initial direct API provider(s), OAuth flow(s), ACP agent(s), model identity/version handling, and adapter capabilities. OAuth is provider-specific auth, not a universal ACP/API path.
- **Isolation promise:** Decide workspace separation vs hostile-code containment; document allowed filesystem/network/process access and minimum OS/runtime support. Worktrees/approval prompts alone are not sandboxes.
- **Benchmark contract:** Choose task set/license, verifier, baseline (same harness with guidance disabled is recommended), model revision, run counts, retries, thresholds, and treatment of unavailable token counts. Improvement in each of the three metrics remains an empirical target, not a finding.
- **Privacy and trace policy:** Decide storage location, default metadata, optional raw-content capture, retention/deletion/export, and any learning-required fields.
- **Compatibility drift:** Re-check crate versions/MSRVs, ACP v1/v2 maturity, OAuth and provider docs, OS sandbox support, and exact reuse licenses at implementation time.

## Sources

The summaries below preserve the evidence trail. The detailed research files contain the complete source inventories, version links, and source-specific notes.

### Primary documentation and standards
- [ACP Rust SDK v5.10.0 release](https://github.com/agentclientprotocol/rust-sdk/releases/tag/v5.10.0), [SDK features](https://agentclientprotocol.github.io/rust-sdk/features.html), and [ACP v2 Preview announcement](https://agentclientprotocol.com/announcements/acp-v2-preview) — protocol baseline and version maturity ([STACK.md](STACK.md), [ARCHITECTURE.md](ARCHITECTURE.md)).
- [ACP security](https://agentclientprotocol.com/protocol/v2/security), [session setup/workspace-root security](https://agentclientprotocol.com/protocol/v2/session-setup), [authentication](https://agentclientprotocol.com/protocol/v2/authentication), and [testing/TCK](https://agentclientprotocol.com/libraries/testing) — permission, workspace, auth, and conformance caveats ([ARCHITECTURE.md](ARCHITECTURE.md), [PITFALLS.md](PITFALLS.md)).
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling.md) and [Anthropic tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works) — provider-specific direct API tool loops and semantics ([ARCHITECTURE.md](ARCHITECTURE.md), [PITFALLS.md](PITFALLS.md)).
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252.html) and [RFC 7636: PKCE](https://www.rfc-editor.org/rfc/rfc7636.html) — native OAuth guidance ([STACK.md](STACK.md), [ARCHITECTURE.md](ARCHITECTURE.md), [PITFALLS.md](PITFALLS.md)).
- [Git worktree docs](https://git-scm.com/docs/git-worktree), [Microsoft Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects), and [Linux Landlock](https://docs.kernel.org/userspace-api/landlock.html) — workspace/process boundary caveats and OS-specific enforcement ([STACK.md](STACK.md), [PITFALLS.md](PITFALLS.md)).
- [OpenTelemetry sensitive-data guidance](https://opentelemetry.io/docs/security/handling-sensitive-data/) and [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — data minimization/redaction responsibilities ([STACK.md](STACK.md), [PITFALLS.md](PITFALLS.md)).
- [Ratatui FAQ](https://ratatui.rs/faq), [Tokio child-process docs](https://docs.rs/tokio/latest/tokio/process/struct.Child.html), [keyring 4.2.0 docs](https://docs.rs/keyring/4.2.0/keyring/), and cited crates.io metadata — UI/runtime/credential-store patterns and point-in-time stack compatibility ([STACK.md](STACK.md)).

### Product and benchmark documentation (pattern evidence, not comparative proof)
- [Goose ACP/permissions](https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/managing-tools/goose-permissions.md), [Codex approvals and security](https://developers.openai.com/codex/agent-approvals-security), [Aider lint/test workflow](https://aider.chat/docs/usage/lint-test.html), and [OpenHands architecture/workspaces](https://docs.openhands.dev/openhands/usage/agent-canvas/architecture) — adjacent product patterns and safety distinctions ([FEATURES.md](FEATURES.md)); verify exact-version licenses before reuse.
- [SWE-bench evaluation harness](https://www.swebench.com/SWE-bench/reference/harness/) and [SWE-rebench limitations](https://swe-rebench.com/about) — task isolation/reporting and benchmark contamination/variance risks; project-authored benchmark guidance, not independent proof of this harness’s performance ([FEATURES.md](FEATURES.md), [PITFALLS.md](PITFALLS.md)).
- [Project requirements and unresolved decisions](../PROJECT.md) — local source of V1 scope and explicit open choices.

---
*Research completed: 2026-12-23*
*Ready for roadmap: yes, with the listed safety, provider, benchmark, and paper-review gates*