# Domain Pitfalls

**Domain:** Cross-platform Rust coding-agent harness with ACP, direct API and OAuth connections, isolated autonomous runs, trace-informed strategy evaluation, and a coding-task benchmark
**Researched:** 2026-12-23
**Overall confidence:** MEDIUM. Findings on OAuth, protocol behavior, logging, and benchmark design are grounded in current primary documentation. ACP v2 and its TCK remain preview/experimental. A learning method is deliberately not recommended because the user-supplied papers are still pending.

This is a risk map for the stated V1 scope, not a claim that every suggested control is already required or that a particular isolation or learning implementation has been selected.

## Critical Pitfalls

### 1. Treating a separate workspace or Git worktree as a security sandbox

**What goes wrong:** An agent is given a new directory or worktree and is assumed unable to affect anything else. A worktree helps separate checkouts, but Git documents that linked worktrees share repository state and configuration. Neither a worktree nor rollback alone limits what a child process can read, write, execute, or reach over the network.

**Why it happens:** “Isolation” is used for both workspace organization and security enforcement. Approval prompts are also mistaken for enforcement: they decide when to ask, while a sandbox constrains what commands can technically do.

**Consequences:** Autonomous code can access sibling files, ambient credentials, user configuration, network services, or other host resources beyond the intended task. Cleanup and rollback do not undo data disclosure or external side effects.

**Prevention:**
- Specify the threat boundary separately from workspace lifecycle and approval policy.
- Select a real OS/container/VM enforcement mechanism for each supported platform; the mechanism is still an open project decision.
- Give each run a disposable workspace and only the filesystem, process, and network access it needs. Make degraded or unavailable isolation visible; do not silently relabel a worktree as a sandbox.
- Keep user approval as an additional control, not a substitute for the enforcement boundary.

**Detection:** On Windows, macOS, and Linux, test blocked reads and writes outside the workspace, symlink/path escapes, child-process behavior, network access, and access to representative credential locations. Run the tests under the actual backend and OS version used by the harness.

**Confidence:** MEDIUM — Git’s worktree documentation and official agent-security guidance distinguish linked workspaces, sandbox enforcement, and approvals.

### 2. Flattening ACP and direct APIs into a falsely uniform provider contract

**What goes wrong:** A single “chat completion” abstraction loses distinctions in ACP session lifecycle, capability negotiation, streamed updates, tool-call state, cancellation, direct-API stop reasons, and provider errors. The UI or run controller may then report completion while work remains active, mishandle a cancellation, duplicate an action, or retry a non-retryable response.

**Why it happens:** ACP agents and direct model APIs both expose model-driven work, but their wire protocols and lifecycle semantics are not interchangeable. ACP v2 changes lifecycle and update behavior; its current TCK is explicitly incomplete and experimental.

**Consequences:** Provider-specific bugs leak into task execution, traces and benchmark results. Compatibility failures can look like model failures and distort success, time and token metrics.

**Prevention:**
- Define an explicit supported ACP version policy and negotiate/version-gate behavior where needed; do not assume v1 and v2 semantics are identical.
- Normalize only stable concepts at the adapter boundary (for example, text/tool events, task/session state, cancellation outcome, and structured errors). Preserve provider-specific metadata and unknown values.
- Model capabilities explicitly rather than assuming every connection supports the same tools, cancellation, streaming, or usage fields.
- Add contract tests for initialization, session/prompt lifecycle, event ordering, cancellation, errors, and transport hygiene. Use the ACP TCK as a useful probe, not proof of full conformance.

**Detection:** Compare adapter state transitions against protocol fixtures and a real ACP agent; test cancellation during active tool work and partial streams. Flag unrecognized stop reasons, missing usage, and capability-dependent behavior rather than coercing them to success.

**Confidence:** MEDIUM — ACP migration, lifecycle, preview and TCK documentation plus official OpenAI and Anthropic API references.

### 3. Shipping native OAuth with a “secret” embedded in the binary or mishandling tokens

**What goes wrong:** A desktop app embeds a client secret, stores refresh/access tokens in plaintext settings or logs, asks for broader scopes than needed, or cannot recover cleanly after expiry/revocation.

**Why it happens:** Desktop distributions are public clients: a secret shipped to a user’s machine can be extracted. OAuth helpers and token-storage APIs also vary by platform and lifecycle.

**Consequences:** Credential theft can expose model accounts or other user data; stale tokens cause confusing reconnect loops; leaked credentials may persist in traces, crash reports, or backups.

**Prevention:**
- Use authorization-code flow with PKCE and an external/system browser for native OAuth; do not rely on an embedded client secret.
- Store refresh/access tokens in an appropriate OS credential store, request minimum scopes, and handle refresh, revocation, deletion, and reauthorization explicitly.
- Keep direct API keys and OAuth tokens out of command arguments, ordinary config, traces, and diagnostics. Redact before persistence, not only at display time.
- Treat a platform-specific OAuth API as an implementation option, not a portable contract; verify maturity/support before depending on it.

**Detection:** Exercise fresh login, refresh, revoked consent, logout, and app restart. Scan config, logs, trace files, crash output, and test exports for synthetic credential canaries.

**Confidence:** MEDIUM — RFC 8252 and official Microsoft and Google OAuth guidance.

### 4. Capturing sensitive traces by default or promoting trace-derived guidance without validation

**What goes wrong:** Raw prompts, source code, tool arguments/results, environment output, or secrets are retained or exported as ordinary telemetry. The same trace stream is then treated as trustworthy training input and can automatically change future guidance.

**Why it happens:** Traces are useful for debugging and the project’s learning goal, so it is tempting to retain everything. But observability data can contain the same sensitive material as the coding session. This research does not establish that a particular strategy-learning method is effective or safe.

**Consequences:** Local or exported traces can disclose proprietary code or credentials. Unvalidated guidance can repeat a one-off workaround, encode unsafe behavior, or regress unrelated tasks. Those learning risks are design cautions, not a proven empirical conclusion from the unsupplied papers.

**Prevention:**
- Default to metadata-only traces. Make raw-content capture explicit, explain what is retained/exported, and provide retention, deletion, and export controls.
- Redact secrets before writing or exporting; restrict access to trace storage and avoid logging full tool output when a small status/summary is sufficient.
- Keep candidate strategy extraction separate from promotion. Require replay/regression checks and a held-out evaluation (plus human review where appropriate) before changing reusable guidance.
- Do not select or claim efficacy for an automatic learning method until the user’s papers are reviewed.

**Detection:** Use synthetic secrets and private-code markers in test tasks; verify they do not appear in default traces, diagnostics, or exports. Track which trace and validation evidence produced each candidate strategy and which version was promoted.

**Confidence:** MEDIUM for trace sensitivity and data minimization (OWASP/OpenTelemetry and agent telemetry guidance); LOW for claims about the efficacy or failure modes of trace-derived learning (user-supplied papers pending).

### 5. Tuning the harness on the benchmark and reporting an incomparable “win”

**What goes wrong:** The benchmark is used both to invent/tune strategies and to claim improvement; prompts, retries, models, task revisions, or evaluator settings differ between baseline and candidate. A best-of-N result is described as pass@1, or one stochastic run is reported as representative.

**Why it happens:** Public coding tasks are easy to iterate on, and agent scaffolding is part of performance. SWE-rebench explicitly identifies contamination risk, scaffolding variability, ambiguous reporting, and run-to-run variance in public SWE-agent comparisons.

**Consequences:** Reported gains may reflect task familiarity, a stronger model, more retries, different timeouts, or selection of a lucky run—not the harness strategy being tested. The project’s success, token, and elapsed-time targets can each move in different directions.

**Prevention:**
- Freeze and record the task set/revision, repository commit, model/provider identifier (and resolved revision where available), prompts, tools, limits, retry policy, sandbox, evaluator, and environment for each comparison.
- Separate strategy development/tuning tasks from held-out evaluation tasks. Keep an unchanged baseline and give baseline and candidate comparable budgets and environments.
- Report success, token usage, and elapsed time separately; state whether results are pass@1 or pass@N and count retries and their resource use.
- Repeat stochastic runs within the available budget and report the sample count and distribution/uncertainty, not only the best result. Do not imply that a tiny task sample establishes a general improvement.
- Treat a fixed public dataset as potentially contaminated; use a time-based or otherwise held-out set if the chosen benchmark supports it. This is a risk to assess, not a mandate to build a large benchmark for V1.

**Detection:** Re-run a pinned baseline and candidate configuration from clean environments; audit every task/run manifest. Reject comparisons with mismatched model, task, retry, evaluator, or resource settings.

**Confidence:** MEDIUM — SWE-bench’s evaluation-harness documentation supports pinned/containerized evaluation; SWE-rebench describes contamination, scaffolding, reporting, and variance risks. Its claims are benchmark-project guidance, not independent proof that a specific V1 dataset is contaminated.

## Moderate Pitfalls

### 6. Double-counting or inventing token usage and cost

**What goes wrong:** The harness sums nested spans and stream events as separate calls, omits retries, mixes model usage with local tool time, or converts an unavailable provider count into an apparently exact token/cost figure.

**Prevention:** Persist usage as provider-reported per-call/per-attempt data, preserve raw fields, and mark unsupported categories unknown. Distinguish logical task, model call, retry, and tool execution; deduplicate by call identity when aggregating spans. Version any price table and label derived costs as estimates. Keep token use and elapsed time as separate metrics.

**Detection:** Reconcile representative runs against provider responses/billing where available. Test streamed tool calls, retries, cached-input/reasoning fields where exposed, missing usage, and nested trace aggregation.

**Confidence:** MEDIUM — official provider API references expose provider-specific response/usage structures; OpenTelemetry GenAI conventions provide observability guidance. Exact billing semantics remain provider/model-specific.

### 7. Assuming one isolation or OAuth mechanism behaves identically on all three OSes

**What goes wrong:** A backend tested on one developer machine is treated as available and equivalent on Windows, macOS, and Linux. Kernel/runtime support, policy behavior, fallback modes, and native API maturity can differ.

**Prevention:** Maintain a capability matrix by OS and backend, make the active enforcement level visible, and test the actual supported configurations. Fail closed for autonomous execution when the promised isolation cannot be established, or require an explicit and clearly described user choice for a weaker mode. Do not infer cross-platform parity from a common Rust interface.

**Detection:** CI or a documented manual test matrix should include the three host OSes and unsupported/permission-denied cases. Assert that startup reports the active backend and that a failed sandbox setup cannot silently continue as unrestricted execution.

**Confidence:** MEDIUM — official agent-security documentation describes different OS sandbox mechanisms; Linux Landlock documentation and Microsoft’s OAuth documentation illustrate platform-specific capabilities and maturity. The project’s backend choice and support floor remain unresolved.

### 8. Overbuilding a universal agent platform before V1 evidence exists

**What goes wrong:** V1 accumulates an arbitrary provider matrix, generic plugin/runtime system, broad workspace-policy framework, GUI, or automatic learning pipeline before the target providers, sandbox, benchmark, and user-supplied research have settled.

**Why it happens:** Adjacent coding agents demonstrate many capabilities, and a cross-provider abstraction can look more future-proof than a small set of tested paths.

**Consequences:** More protocol combinations and security surface to test; slower vertical delivery; abstractions may encode the wrong common denominator. The required V1 breadth (three connection paths and three OSes) already has substantial integration cost.

**Prevention:** Keep the explicit V1 scope, choose an initial supported provider set, and implement the smallest end-to-end slice for each required connection path. Generalize only after repeated provider needs are demonstrated. Defer GUI, browser/desktop control, search, and unrelated automation as PROJECT.md specifies. Review the supplied papers before designing the learning mechanism. Before reusing code, verify the exact repository and dependency licenses/version; a project’s documentation is not a license grant.

**Detection:** For each proposed abstraction or feature, identify the V1 user path and test that needs it. If it has no current path or evidence, record it as a later decision instead of expanding the implementation surface.

**Confidence:** MEDIUM for the scope and license cautions; the recommendation to apply YAGNI is a project-specific engineering judgment based on the stated V1 constraints.

## Phase-Specific Warnings

| Phase topic | Likely pitfall | Mitigation |
|-------------|---------------|------------|
| Workspace lifecycle and autonomous execution | Worktree/approval mistaken for process isolation | Define the threat boundary; select and adversarially test a real per-OS sandbox before describing runs as isolated |
| ACP and direct API adapters | Lifecycle, cancellation, streaming, or stop semantics silently flattened | Pin supported protocol behavior; use explicit capabilities, raw metadata retention, adapter contract tests, and ACP TCK as partial coverage |
| OAuth and provider credentials | Embedded client secret, broad scopes, plaintext token or trace leakage | PKCE/system browser, least privilege, OS credential storage, redaction, and refresh/revocation tests |
| Trace capture and reuse | Sensitive content retained by default or unreviewed guidance promoted | Metadata-only default, explicit content opt-in, retention/deletion controls, and gated candidate validation |
| Learning approach | Choosing a method from search snippets before the supplied papers arrive | Keep the method undecided; review supplied papers and test candidate guidance on held-out tasks and regression cases |
| Benchmark | Contamination, scaffold drift, or best-run reporting | Pin a run manifest, separate tuning/held-out tasks, match budgets, and report repeated runs and pass@N definition |
| Metrics | Provider usage unavailable or double-counted | Preserve per-call raw usage, unknowns, and attempt IDs; reconcile before aggregating |
| Code reuse and scope | Copying licensed code or cloning adjacent products wholesale | Verify exact-version licenses and dependencies; build only the explicit V1 path |

## Unresolved Questions

- Which concrete sandbox backend and minimum supported OS/kernel versions can meet the V1 isolation promise on Windows, macOS, and Linux?
- Which ACP versions and concrete ACP agents, direct API providers, and OAuth providers are in the first supported set?
- Where do traces live by default, what is the retention/export policy, and which fields may be captured with consent?
- Which user-supplied papers will guide the learning approach? Their URLs and evaluation claims have not yet been reviewed; no method recommendation is made here.
- What benchmark dataset, baseline, model-version policy, run count, and improvement thresholds will be used? No single dataset or threshold is established by this research.

## Sources

Primary documentation and benchmark references used for the findings above:

- ACP, [Migrating from v1 to v2](https://agentclientprotocol.com/protocol/v2/migration) and [Prompt Lifecycle](https://agentclientprotocol.com/protocol/v2/prompt-lifecycle) — **MEDIUM**; ACP v2 remains Preview.
- ACP, [Testing / Test Compatibility Kit](https://agentclientprotocol.com/libraries/testing) — **MEDIUM**; source explicitly says the TCK is experimental and incomplete.
- OpenAI, [Agent approvals & security](https://developers.openai.com/codex/agent-approvals-security.md) — **MEDIUM**; documents sandbox versus approvals, OS-specific mechanisms, and trace-content precautions.
- Linux kernel, [Landlock documentation](https://docs.kernel.org/userspace-api/landlock.html) — **MEDIUM**; use to verify Linux-specific support rather than assume a portable backend.
- Git, [git-worktree documentation](https://git-scm.com/docs/git-worktree) — **MEDIUM**; documents linked worktrees and shared repository state.
- IETF, [RFC 8252: OAuth 2.0 for Native Apps](https://datatracker.ietf.org/doc/html/rfc8252) — **MEDIUM** for the native-app OAuth best-current-practice guidance.
- Microsoft, [Implement OAuth 2.0 in Windows Apps](https://learn.microsoft.com/en-us/windows/apps/develop/security/oauth2) — **MEDIUM**; current page notes its OAuth2Manager prerequisite is an experimental Windows App SDK channel.
- Google, [OAuth 2.0 Best Practices](https://developers.google.com/identity/protocols/oauth2/resources/best-practices) — **MEDIUM** for its guidance on client credentials and secure token storage.
- OWASP, [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — **MEDIUM** for logging/data-minimization guidance.
- OpenTelemetry, [GenAI semantic conventions repository](https://github.com/open-telemetry/semantic-conventions-genai) — **MEDIUM**; conventions are marked Development, so treat them as evolving.
- OpenAI, [Function calling](https://developers.openai.com/api/docs/guides/function-calling) and [Responses API create reference](https://developers.openai.com/api/reference/resources/responses/methods/create) — **MEDIUM** for API/tool-call shape.
- Anthropic, [Tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [Streaming Messages](https://platform.claude.com/docs/en/build-with-claude/streaming), and [Stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons) — **MEDIUM** for provider-specific tool, stream, and completion semantics.
- SWE-bench, [Evaluation Harness Reference](https://raw.githubusercontent.com/SWE-bench/SWE-bench/main/docs/reference/harness.md) and [FAQ](https://raw.githubusercontent.com/SWE-bench/SWE-bench/main/docs/faq.md) — **MEDIUM** for containerized evaluation structure.
- SWE-rebench, [About and benchmarking limitations](https://swe-rebench.com/about) — **MEDIUM**; useful project-authored discussion of contamination, scaffolding variability, reporting, and run variance, not independent validation of every claim.
- Adjacent project repositories reviewed for patterns/licensing context: [Goose](https://github.com/block/goose), [OpenAI Codex](https://github.com/openai/codex), [Aider](https://github.com/Aider-AI/aider), and [OpenHands](https://github.com/All-Hands-AI/OpenHands) — **MEDIUM** for public project patterns only; verify licenses at the exact version before reuse.

Search surfaced papers proposing trace-derived skills, but those search results were not treated as a vetted evidence base and are not used to choose a learning method.
