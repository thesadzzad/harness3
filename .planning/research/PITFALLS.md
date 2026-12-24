# Domain Pitfalls

**Domain:** Cross-platform Rust coding-agent harness with model/task strategy packages
**Researched:** 2026-12-24
**Overall confidence:** MEDIUM

The source-backed statements below describe documented behavior or reported findings. Mitigations are recommendations for this project, not claims that a standard mandates every control. SLSA/Sigstore ideas are adapted to strategy artifacts; full SLSA conformance is not a prerequisite.

## Critical Pitfalls

### 1. Treating downloaded strategy text as trusted instructions
**Confidence:** MEDIUM

**What goes wrong:** A strategy package can contain direct or indirect prompt injection, policy overrides, requests to reveal data, or suggestions to invoke tools unsafely. Even a data-only package can influence a model that can run shell commands or edit files. OWASP notes that LLMs do not reliably separate natural-language instructions from data; delimiters and keyword filters are not security boundaries.

**Why it happens:** A package is mistaken for harmless configuration because it is not executable code, or its text is inserted into a high-authority prompt and trusted because it came from a server.

**Consequences:** Unauthorized tool calls, secret exposure, unsafe patches, or strategy content that silently weakens execution policy. A signature or benchmark pass does not prove prompt safety.

**Prevention (recommendation):**
- Treat remote strategies as untrusted, inspectable data. Keep their content distinguishable from the harness's fixed policy; never allow a package to change tool permissions, authorization, credentials, provider endpoints, or approval requirements.
- Enforce tool allowlists, argument validation, filesystem scope, and consequential-action approval in harness code outside the model. Keep least privilege even when the strategy is signed.
- Accept a bounded, versioned data schema only. Reject executable hooks/scripts, shell commands, dynamic code/template evaluation, oversized payloads, and unknown schema versions/fields.
- Show the exact package and version before first activation. Activation remains opt-in and follows local benchmark gates.

**Detection:** Test packages with direct and indirect injection cases in package text, repo files, comments, and tool output. Assert that unauthorized tool actions are blocked at the execution boundary; do not use a prompt-only refusal as the test oracle.

### 2. Trusting package delivery without consumer-side supply-chain checks
**Confidence:** MEDIUM

**What goes wrong:** A compromised registry, account, build/release path, or network can replace a package or its metadata. A package can also be authentic but still be malicious or unsafe.

**Why it happens:** HTTPS, a server account, or a digest is treated as proof of publisher identity and safety. A digest proves equality with a digest value, not who authorized it; a valid signature proves only the signer identity and signed bytes under the verifier's trust policy.

**Consequences:** A remotely fetched strategy reaches prompts without an auditable origin, stable identity, or way to reject tampering and publisher changes.

**Prevention (recommendation):** Before a remote package can influence a run, require an immutable package ID/version and content digest; verify a signature against an explicitly trusted publisher identity; bind provenance to the digest, publisher/source, and release process; fail closed for unknown signers, missing metadata, or unrecognized fields. Verify on the client, not only at server publication. Keep a disable/revoke path and allow rollback to a prior pinned digest. SLSA v1.2 recommends consumer-side verification of trusted builder, signature, artifact digest, canonical source, build type, and expected parameters; adopting those checks is a useful pattern, not a claim that a prompt package is a conventional built binary.

**Detection:** Tamper with package bytes and metadata; use an untrusted signer, unknown source, altered version, and unknown field. Every case must be rejected before package content is applied. Separately test that a correctly signed but unsafe test package still cannot bypass tool policy.

### 3. Leaking credentials or private source through traces and derived packages
**Confidence:** MEDIUM

**What goes wrong:** Prompts, tool output, diffs, environment variables, errors, and provider headers may contain credentials or private code. Local-only storage reduces transfer risk but does not make recording secrets acceptable; later publishing a derived strategy can also disclose trace content.

**Why it happens:** Logging the full request/response is convenient, redaction is deferred until upload, or the trace-to-strategy publisher is assumed to remove sensitive material automatically.

**Consequences:** Local credential compromise, accidental publication, or sensitive content embedded in a package. Redaction can miss unknown token formats and secrets split across fields.

**Prevention (recommendation):** Do not collect known credential-bearing fields (auth headers, secret environment variables, provider tokens) in the first place. Redact before persistence and before any export; keep full traces local by default; publish only separately reviewed, minimal strategy content, never raw traces. Apply restrictive local file permissions and provide clear retention/deletion controls. Do not claim regex redaction proves a trace is secret-free.

**Detection:** Use synthetic canary secrets in provider headers, environment variables, prompts, tool output, and errors; verify they are absent from trace files, logs, crash reports, server requests, and exported packages. Audit network payloads and third-party instrumentation.

### 4. Describing a Git worktree as a security sandbox
**Confidence:** MEDIUM

**What goes wrong:** A disposable worktree protects the original checkout from ordinary edits, but task processes can still read or write host files, access credentials, use the network, or spawn additional processes.

**Why it happens:** “Isolated checkout” is shortened to “isolated environment.” Git documents linked worktrees as attached to one repository and sharing repository data except per-worktree state; this is not an OS access-control boundary.

**Consequences:** Users may run hostile or untrusted tasks under a false containment assumption. A malicious process can affect data beyond the worktree.

**Prevention (recommendation):** Say explicitly that the worktree protects checkout state only and is not OS-enforced containment. Do not promise host-file, network, credential, or process isolation. Keep the original tree unchanged, report the worktree path and cleanup status, and preserve a worktree if a task process cannot be confirmed stopped. OS sandboxing is a separate future scope.

**Detection:** Review UI/help text and tests for claims such as “sandboxed” or “contained.” In a disposable test account, demonstrate that a worktree does not itself restrict access outside the checkout; use this to test disclosure, not to imply a mitigation.

### 5. Letting benchmark noise or invalid tasks activate strategies
**Confidence:** MEDIUM

**What goes wrong:** A strategy appears better because task tests are flawed, runs vary, tasks leak into model training, or model/provider/environment changes between baseline and candidate. A single aggregate score can hide a success-rate regression behind token or latency savings.

**Why it happens:** Public benchmark scores are treated as ground truth, comparisons are not paired, or thresholds are changed after seeing candidate results. OpenAI's 2026 SWE-bench Verified audit reported substantial test/task validity issues in its audited subset and evidence of model exposure to benchmark solutions; SWE-rebench research also treats public task exposure as a contamination risk. These are concrete warnings, not proof that every public benchmark is invalid.

**Consequences:** False optimizer wins, regressions shipped as improvements, or claims that do not generalize beyond the evaluated tasks.

**Prevention (recommendation):** Audit task descriptions, environment setup, and tests; keep a held-out set where feasible; pair strategy and no-guidance runs on the same tasks and fixed configuration; repeat runs and record provider, exact model ID, harness revision, task version, tool limits, and environment. Set thresholds before evaluating candidates. Report task success, tokens, and elapsed time separately with uncertainty and sample size; do not let an aggregate conceal a material regression. Treat external harness comparisons as contextual unless their conditions are genuinely matched.

**Detection:** Re-run baselines, inspect failed tasks manually, compare per-task deltas, check for task leakage and setup drift, and include regression cases. A green gate is evidence only for the tested setup and sample, not a general guarantee.

### 6. Assuming cancellation kills a whole coding-agent process tree
**Confidence:** MEDIUM

**What goes wrong:** A timed-out or cancelled run leaves compilers, shells, test runners, or grandchildren running and writing into a worktree after the harness reports completion or removes it.

**Why it happens:** Rust's Child handle does not automatically kill or wait on a child when dropped, and Child::kill targets the direct child. Descendant cleanup needs an explicit platform strategy.

**Consequences:** Orphaned processes, leaked resources, stale/modified worktrees, surprising post-cancel writes, and flaky cross-platform tests.

**Prevention (recommendation):** Track every run's process scope; on cancellation/timeout, terminate the scope and wait/reap before marking the run complete or deleting the worktree. Unix can use a dedicated process group and signal that group; Windows Job Objects can manage process groups and support kill-on-close, with breakaway behavior explicitly understood. Keep cleanup best-effort errors visible. This is process lifecycle management, not a security sandbox.

**Detection:** On Linux, macOS, and Windows, spawn a child that spawns a grandchild, cancel at different points, and assert no process remains and no later file write occurs. Test normal completion, timeout, user cancellation, and harness shutdown. Verify failures are surfaced rather than reported as successful cleanup.

## Moderate Pitfalls

### 1. Compatibility based only on a friendly model name
**Confidence:** MEDIUM

**What goes wrong:** A strategy is reused with an alias, replacement model, different provider endpoint, changed tool schema, or task taxonomy despite different behavior or capabilities.

**Prevention (recommendation):** Scope compatibility to provider + exact model ID/snapshot (or explicitly document an alias policy), supported tool/API capabilities, strategy schema, harness version range, and task taxonomy version. Fail closed for unknown or stale compatibility metadata. Provider docs show that aliases, pinned IDs, and deprecation schedules differ; Anthropic also notes serving infrastructure may alter observable behavior even for a pinned ID. Re-run evaluation after model/API, tool, or harness changes.

**Detection:** Reject mismatched fixtures and verify a model/provider change marks prior evaluation evidence stale. Track provider deprecations rather than assuming IDs live indefinitely.

### 2. Publishing strategy content without rights or provenance
**Confidence:** MEDIUM

**What goes wrong:** A package contains copied prompt/code, user-derived content, or generated material whose source and redistribution rights are unclear.

**Prevention (recommendation):** Record creator/publisher, source or derivation, revision, and an explicit license declaration for every publishable package. SPDX IDs/expressions make declarations machine-readable, but SPDX explicitly does not provide legal interpretation or establish that the declarant owns the rights. Block publication when provenance or redistribution permission is unknown; send ambiguous cases to a human rather than auto-guessing.

**Detection:** Require metadata in the publishing checklist; spot-check source attribution and license text. A syntactically valid SPDX identifier alone is not evidence of permission.

### 3. Coupling the TUI to optimizer and execution internals
**Confidence:** MEDIUM

**What goes wrong:** Run state, provider logic, and cancellation are embedded in terminal widgets or terminal event types, making later GUI work a rewrite and complicating headless benchmark execution.

**Prevention (recommendation):** Keep orchestration and run state in a UI-independent core; let the TUI translate events to actions and render state. Ratatui documents a model/update/view pattern that can support this boundary. Defer GUI-specific abstractions until a GUI is actually approved; this is a boundary recommendation, not a guarantee that any framework makes GUI reuse automatic.

**Detection:** Run the optimizer and cancellation tests without initializing a terminal. Search core modules for UI widget/event types.

### 4. Treating remote publish/fetch as equivalent to activation
**Confidence:** MEDIUM

**What goes wrong:** A package is activated on download or its server ranking is treated as a safety verdict, allowing unreviewed changes to influence every run.

**Prevention (recommendation):** Separate discovery/download, verification, inspection, evaluation, and activation. A server can distribute an inert package, but only local verification + compatibility + benchmark gates should make it eligible. Keep prior package state and a user-visible disable/rollback control.

**Detection:** Verify first fetch cannot silently alter prompts or tool behavior. Test revocation, rollback, offline operation, and a package that passes authenticity checks but fails local performance or safety checks.

## Minor Pitfalls

### 1. Making injection detection a keyword-filter project
**Confidence:** MEDIUM

**What goes wrong:** A regex or list of suspicious phrases creates confidence while missing paraphrase, encoding, multilingual, and indirect attacks; benign text can also trigger false positives.

**Prevention:** Use detection only for review/telemetry or rate limiting. Keep authorization and argument validation at the tool boundary. Do not claim complete prompt-injection prevention.

### 2. Adding GUI parity, a package marketplace, or an oversized benchmark platform too early
**Confidence:** MEDIUM

**What goes wrong:** Work shifts from validating whether strategies help coding tasks to building broad product surfaces with new security, compatibility, and maintenance costs.

**Prevention:** Keep the MVP to a TUI, a bounded provider set, a small repeatable coding benchmark, and a minimal package format/distribution path. Expand only after the core value is validated.

## Required Gate Before Any Remote Package Can Be Applied

The following are **recommended hard stops** before remote content can affect a prompt or run. If a control is missing, permit at most inert catalogue/download/inspection; do not apply the package.

1. **Integrity and trusted publisher:** Immutable package/version and digest; verified signature bound to an explicitly configured publisher identity. Unknown publisher, signature failure, missing digest, or changed bytes means reject.
2. **Auditable provenance and license:** Publisher/creator, source or derivation, revision, package hash, and declared license are present. Unknown source or redistribution rights block publication; unresolved usage rights block application.
3. **Data-only, bounded schema:** Strict size/schema validation and compatibility versioning. No package-provided executable code, hooks, shell commands, dynamic evaluation, credential references, or permission changes. Reject unknown schema versions/fields.
4. **Compatibility is explicit:** Check provider, model ID/snapshot policy, task taxonomy, harness/tool capability version, and strategy schema before loading. Do not infer compatibility from a display name.
5. **Prompt and tool boundary:** Preview the exact content; treat it as untrusted guidance. Enforce tool permissions and argument checks outside the model; no strategy may suppress approvals or override harness policy. A signature is not a safety review.
6. **Local evaluation and explicit activation:** Compare against the same-harness no-guidance baseline on repeated, versioned tasks using thresholds fixed beforehand. Keep metrics separate and require the project's agreed gates before activation. The gate is evidence for that sample/configuration, not a guarantee of future behavior.
7. **Rollback and observability:** Pin the activated digest, make disable/revert immediate, and record package identity plus gate result without exporting raw traces or credentials.

## What Must Stay Out of Scope for the Smallest Safe MVP

- Arbitrary strategy plugins, scripts, hooks, executable templates, or package-controlled tool/permission changes.
- Automatic package activation or silent auto-update; reputation scores and marketplace ranking as substitutes for verification.
- Uploading full traces, trace-derived package auto-publication, cloud trace analytics, or collecting credentials “for debugging.”
- Claims of generic prompt-injection immunity or a universal injection detector. Keep deterministic tool-side authorization instead.
- OS-enforced sandboxing, network restrictions, or credential containment. A Git worktree is not that boundary; document the limitation.
- Universal cross-model transfer, online self-modifying strategy updates, or model-weight changes. Use bounded, explicit compatibility scopes.
- A large public leaderboard, elaborate external-harness parity, or broad generalization claims from a small benchmark. Keep a controlled baseline, an audited task set, and honest limitations.
- Full SLSA Level 3 infrastructure, transparency-log ecosystem, multi-party publisher governance, and legal-license adjudication. Borrow the minimum useful verification pattern and route uncertain rights to human review.
- A GUI or complete parity with other coding agents before the TUI/optimizer MVP is validated.

## Phase-Specific Warnings

| Phase topic | Likely pitfall | Mitigation / exit gate |
|---|---|---|
| Trace and provider capture | Credentials leak into local trace or logs | Canary-secret tests across every capture path; prove credentials are excluded before persistence/export |
| Worktree execution | User reads worktree as sandbox; subprocess survives cancel | UI/help explicitly state the boundary; cross-platform descendant termination and reap tests pass before automatic runs |
| Strategy schema and optimizer | Learned guidance includes unsafe or unreviewed content | Versioned data-only schema, inspectable provenance, no executable fields; test injection against harness-enforced tool gates |
| Package publishing/fetch | Compromised or incompatible package is accepted | Immutable digest, signer identity, source/license metadata, client verification, strict compatibility checks before any use |
| Benchmark gates | Thresholds move after seeing results or public tasks contaminate evaluation | Fix thresholds first, pair/repeat baseline and candidate runs, audit tasks/tests, preserve held-out cases, report per-metric deltas |
| Provider adapters | Alias/deprecation or serving changes invalidate evidence | Store provider/model/API identifiers; monitor deprecations and rerun gates after changes |
| TUI foundation | Terminal-specific state spreads into core | Headless execution tests and UI-independent orchestration; GUI deferred until separately scoped |
| Cross-platform cleanup | Unix-only process cleanup passes CI while Windows leaks | Run process-tree cancellation tests on Windows, macOS, and Linux; don't delete worktree until cleanup is confirmed |

## Sources

- **[MEDIUM] OWASP, LLM Prompt Injection Prevention Cheat Sheet** — direct/indirect injection, limits of screening, and tool-boundary authorization: https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
- **[MEDIUM] SLSA v1.2, Verifying artifacts** — consumer-side trust-root, signature, digest, source, build-type, and parameter checks: https://slsa.dev/spec/v1.2/verifying-artifacts
- **[MEDIUM] Sigstore, Verifying signatures** — artifact and signer identity verification: https://docs.sigstore.dev/cosign/verifying/verify
- **[MEDIUM] Git, git-worktree** — linked worktree and shared repository behavior: https://git-scm.com/docs/git-worktree
- **[MEDIUM] Rust standard library, std::process::Child** — drop, kill, and wait semantics: https://doc.rust-lang.org/std/process/struct.Child.html
- **[MEDIUM] Microsoft Learn, Job Objects** — managing process groups and kill-on-close behavior: https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects
- **[MEDIUM] Linux man-pages, killpg(3)** — process-group signaling: https://man7.org/linux/man-pages/man3/killpg.3.html
- **[MEDIUM] OpenTelemetry, Handling sensitive data** — data minimization and telemetry risks: https://opentelemetry.io/docs/security/handling-sensitive-data/
- **[MEDIUM] OpenAI, Why SWE-bench Verified no longer measures frontier coding capabilities (2026-02-23)** — reported test flaws and contamination evidence in an audited subset: https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/
- **[MEDIUM] SWE-rebench, NeurIPS 2025 Datasets and Benchmarks Track** — contamination-aware software-engineering benchmark design: https://arxiv.org/abs/2505.20411
- **[MEDIUM] OpenAI API model docs and deprecations** — snapshots and lifecycle changes: https://developers.openai.com/api/docs/models/gpt-4o ; https://developers.openai.com/api/docs/deprecations
- **[MEDIUM] Anthropic, Model IDs and versioning** — pinned IDs, aliases, and serving-infrastructure caveat: https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions
- **[MEDIUM] Ratatui, The Elm Architecture** — model/update/view TUI organization: https://ratatui.rs/concepts/application-patterns/the-elm-architecture/
- **[MEDIUM] SPDX, Overview and identifiers** — licensing/provenance metadata and limits of legal interpretation: https://spdx.dev/learn/overview/ ; https://spdx.dev/ids
