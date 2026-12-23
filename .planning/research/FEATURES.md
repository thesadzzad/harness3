# Feature Research

**Domain:** Local coding-agent harness for individual developers (Rust, cross-platform TUI)
**Researched:** 2026-12-23
**Confidence:** MEDIUM

## Feature Landscape

The established coding-agent pattern is a developer-selected repository and task, model access, file/command tools, visible execution, some permission boundary, and a way to inspect or verify edits. Goose, Codex CLI, Aider, and OpenHands document these patterns in different combinations; SWE-agent documents detailed traces and repeatable evaluation rather than a polished daily-development UX.[1–8] The sources are product documentation, not a representative user study, so the “table stakes” below are a reasoned baseline for this product category—not a measured market consensus.

For this product, the defensible point of difference is not breadth of tools. It is runtime, provider-independent tool-use guidance whose value is tested against a same-model baseline on success, tokens, and time. Trace capture and benchmark plumbing are needed to support that claim. The specific paper-informed learning method cannot be selected from this research: the user-supplied paper URLs are still pending, and search-discovered claims about trace learning are not treated as settled evidence.

Complexity estimates are relative to a greenfield Rust application that must work on Windows, macOS, and Linux. HIGH marks meaningful platform, security, or provider-compatibility risk, not merely a large amount of code.

### Table Stakes (Users Expect These)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Start a coding task against a selected local repository | A coding harness must give the agent enough project context to read and change code. Aider exposes explicit file/context workflows and a repository map; Goose and Codex provide agent coding workflows.[1, 3, 5] | MEDIUM | V1 needs a clear working directory, task prompt, and a small set of dependable file/search/command operations. Avoid building a repository indexer or semantic search system until benchmark evidence shows native repository exploration is insufficient. |
| Working model connections and clear auth status | A harness is unusable if model setup, credentials, or connection failures are opaque. V1 also explicitly requires ACP, direct API, and OAuth paths.[9] | HIGH | Define a short, named provider support matrix rather than promising “any provider.” Show connection type, selected model, auth health, and actionable errors. OAuth, provider rate limits, and token-usage availability vary by adapter. |
| Responsive TUI with streamed progress and tool activity | Users need to distinguish a live run from a stalled one and understand what the agent is doing. Goose’s ACP example streams message chunks, tool calls, status updates, and permission requests; OpenHands likewise documents event streaming.[1, 2, 6] | MEDIUM | Normalize provider events into one UI model. Show current step, tool, duration, and errors; support interrupt/cancel. Keep long tool output inspectable without flooding the terminal. |
| Safe automatic execution inside a per-run workspace | Coding agents need to edit and run commands without risking unrelated working files. Codex separates workspace sandbox policy from approvals; OpenHands describes different host, container, and VM trust boundaries.[3, 6] | HIGH | Start each task in a disposable worktree or equivalent isolated checkout and preserve the developer’s pre-existing dirty state. Show the final diff and provide a safe way to export/apply it. A worktree is a rollback/isolation aid, **not** an OS security sandbox: subprocesses may still reach host files, credentials, or network unless separately constrained. |
| Explicit risky-action policy and honest safety states | Automatic operation still needs visible boundaries. Codex distinguishes approval policy from what a sandbox technically prevents; Goose explicitly warns that an ACP permission callback is not itself a sandbox.[2, 3] | HIGH | Give a readable policy for writes, shell commands, network, and paths outside the run workspace. Do not silently treat ACP permission prompts or an isolated Git checkout as enforcement. If an OS-level control is unavailable on a platform, disclose the limitation and require an explicit opt-in for broader access. |
| Inspect changes and verify task results | Developers must be able to judge whether work is useful and whether it passed checks. Aider documents diff/undo and lint/test workflows; SWE-bench evaluates patches with repository tests and keeps per-instance reports and logs.[5, 8] | MEDIUM | V1 should show changed files/diff, test command, exit status, and concise output. Run only known/configured verification commands; do not imply that a green command proves correctness. Avoid automatic commits, pushes, or overwriting the original checkout. |
| Useful local run records and resource visibility | Reproducibility and debugging require more than a final answer. SWE-agent records trajectories, configuration, and logs; Codex documents opt-in structured telemetry.[3, 7] | MEDIUM | Persist a run ID, adapter/model/config, timestamps, status, tool-call metadata, errors, and token counts when supplied. Keep records local by default, avoid remote telemetry, and redact or omit prompt/tool contents unless the user opts to retain them. |
| Cross-platform core workflow | Windows, macOS, and Linux support is an explicit V1 constraint, and process, filesystem, authentication, terminal, and sandbox behavior differ by OS.[3, 9] | HIGH | Treat the platform matrix as a release gate for the core run, interrupt, diff, and workspace flows. Do not claim equal sandbox guarantees across platforms without testing enforcement on each one. |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Runtime tool-use guidance that is independent of model weights | The core value is to make different connected agents use the harness’s tools more effectively, rather than building another general coding chatbot.[9] | HIGH | V1 should make guidance explicit, inspectable, versioned, and scoped to available tools/task context. Keep it separate from provider-specific prompt behavior. Guidance should help with practical tool selection, batching, and recovery, but its content and method must wait for the user’s paper URLs and validation. |
| Trace-informed strategy learning with a validation gate | Useful traces can turn one-off successes and failures into reusable harness-level guidance. Existing agent/evaluation projects establish trace capture, inspection, and replay as practical patterns; they do not establish one universally correct learning algorithm.[7, 8] | HIGH | This is a V1 differentiator, not merely future instrumentation: after the user’s papers are reviewed, implement the smallest supported learning method in Rust and evaluate it against baseline. This ecosystem research cannot select that method. Do **not** let an unverified trace automatically rewrite prompts, tools, permissions, or active strategy; retain provenance and an easy disable/revert path. |
| A paired, repeatable baseline-versus-guided benchmark | A measurable comparison directly tests the product promise instead of relying on subjective “smarter” claims.[8, 9] | HIGH | Use the same task, model/provider, settings, initial repository state, and verification procedure for baseline and guided runs; vary guidance deliberately. The primary baseline should be this same harness with guidance disabled; report any external-agent baseline separately. Report task success, input/output tokens where available, and elapsed time per run and in aggregate. Preserve configs, task IDs, logs, diffs, and failure categories. |
| Explainable efficiency feedback from runs | Knowing where tokens/time went helps a solo developer decide whether a strategy is worth keeping and distinguishes quality gains from cost or latency regressions. | MEDIUM | Show per-run and per-task measurements alongside tool/error counts. Mark missing or incomparable token metadata as unavailable rather than estimating it. Keep benchmark evidence separate from UI claims: model aliases, provider-side changes, stochasticity, and environment variance can confound comparisons. |
| Comparable execution across ACP, direct API, and OAuth-backed agents | Users can test harness-level guidance without being locked to one model vendor or auth route, a project-specific advantage beyond a single-provider assistant.[1, 3, 9] | HIGH | Normalize task lifecycle, events, cancellation, safety policy, and measurements behind adapters, but publish a capability matrix. ACP-connected agents may own their own tools and permissions; do not imply that every adapter offers identical observability or host enforcement. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Unbounded “YOLO” execution as the default | Fewer prompts feel faster and more autonomous. | Full host and network access can expose credentials or destroy unrelated work; approval settings do not themselves enforce a boundary.[2, 3, 6] | Default to a disposable task workspace and explicit, inspectable risk policy. Require explicit opt-in for any broader access and label enforcement limitations accurately. |
| Arbitrary MCP/plugin marketplace in V1 | Existing agents advertise MCP and extensible tools, which appears to promise quick breadth.[1, 6] | Third-party tools expand the trust boundary, authentication surface, prompt-injection exposure, and cross-platform compatibility burden before the core benchmark is proven. | Build only the minimum coding operations needed for the benchmark. Keep an internal adapter seam; reconsider external tools after a concrete coding use case and policy model exist. |
| GUI, browser/desktop control, search/crawl/research, and general automation | These are visible capabilities in broader agent platforms. | They are explicitly later scope and dilute the coding-task safety and evaluation work.[9] | Ship a focused TUI for repository tasks. Add another surface or task domain only after the coding foundation validates. |
| Multi-agent delegation, parallel swarms, and hosted/remote execution | Parallel work and remote sandboxes can increase throughput. | They multiply orchestration, isolation, cost attribution, and debugging variables; they are not required to test a single-agent harness-level guidance hypothesis. | First measure one isolated run reliably. Revisit parallelism only when a demonstrated bottleneck justifies it. |
| Automatically generated and immediately activated strategies | “Learning from traces” sounds more compelling when it is fully automatic. | A strategy can overfit a small trace set, encode task-specific artifacts, or reduce success while appearing plausible. Research URLs and the method are not yet available for review. | Keep traces inspectable; generate or edit candidates only behind a benchmark/evaluation gate and user-visible provenance. |
| Automatic commits, pushes, or PR creation | These seem like convenient completion actions. | They can alter shared history or publish unfinished changes, and complicate baseline measurement and rollback. | Return a diff and verification report from an isolated workspace; let the developer choose how to integrate it. |
| Universal provider coverage and automatic cross-provider fallback | “Works with every model” sounds like a strong compatibility promise. | OAuth availability, provider protocols, event streams, permissions, and usage metadata are not uniform. Silent fallback also invalidates controlled comparisons. | Support a deliberately bounded set of providers for each required connection path, expose adapter capabilities, and make every fallback explicit. |
| Model-weight updates or opaque online reinforcement learning | It may appear to offer deeper adaptation than prompt/tool guidance. | It violates the project’s harness-level learning boundary, introduces model/data lifecycle risk, and is not necessary for the v1 hypothesis.[9] | Keep learned state in inspectable harness-level guidance and strategy records; never modify model weights in V1. |
| Large-scale code indexing/RAG before measured need | Repository search can reduce navigation cost. | Indexing adds storage, invalidation, privacy, and token/context behavior to validate; existing agent workflows already navigate repositories.[5] | Begin with normal file/search tools and lightweight repository context. Add indexing only if the benchmark shows a repeatable gap. |

## Feature Dependencies

```text
ACP / direct API / OAuth adapters
    └──> normalized run + capability/event model
             ├──> streamed TUI, cancellation, local run record
             └──> common tool-use guidance injection

task + clean snapshot / disposable workspace + risk policy
    └──> automatic coding run
             ├──> diff review + configured verification
             └──> structured trace + resource measurements

fixed task set + repeatable reset + baseline mode
    └──> baseline/guided benchmark
             └──> evaluate and promote/reject a strategy candidate
```

### Dependency Notes

- **Adapters require a normalized event and capability model:** token counts, cancellation, permission requests, and tool details can differ. Preserve “unsupported/unavailable” rather than fabricating parity.
- **Safe run setup precedes autonomous execution:** snapshot the repository and protect pre-existing changes before the agent can write. A separate checkout limits accidental edits, but does not constrain arbitrary subprocess access to the host.
- **Trace persistence precedes learning:** capture enough structured data to compare runs, with privacy-aware content retention. Traces that omit model/config/task identity are weak evidence for strategy changes.
- **Benchmarking depends on reset and verification:** run baseline and guided conditions from equivalent clean states; assign unique run IDs/cache keys; distinguish harness/infrastructure errors from unsuccessful task solutions. SWE-bench explicitly warns that result caches keyed only by run and instance can reuse stale results.[8]
- **Learning depends on benchmark evidence and supplied papers:** no method-specific strategy extractor or promotion rule is recommended here. The user’s research URLs are a blocking input for method selection, not a reason to defer trace/benchmark instrumentation.

## MVP Definition

### Launch With (v1)

- [ ] A cross-platform TUI for selecting a repository, entering a coding task, and connecting through the required ACP, direct API, and OAuth paths for a clearly named initial provider set.[9]
- [ ] A normalized, observable run loop with streamed progress, tool activity, errors, cancellation, and bounded execution; show adapter limitations instead of hiding them.
- [ ] Automatic runs in a disposable task workspace, protection for pre-existing developer changes, explicit risky-action policy, and a reviewable diff/export path. Treat OS sandboxing as a separate enforcement property, not as synonymous with a worktree or ACP permission prompt.
- [ ] Configured verification (at least the task’s test/check command), with its command, exit status, and result shown separately from the model’s claim that the task is done.
- [ ] Local structured run traces and measurements: task/model/config identity, timing, tool outcomes, and token counts when the provider supplies them. Sensitive prompt/output retention should be minimized and controllable.
- [ ] A small fixed benchmark comparing a no-guidance baseline with the guided harness under matched task/model/settings and fresh workspace states; report task success, tokens, elapsed time, and failures, with artifacts for inspection.
- [ ] A user-visible, versioned runtime-guidance mechanism plus one paper-informed harness-level learning method implemented in Rust and evaluated against baseline. **The learning method is a V1 requirement, but its selection is blocked until the user-provided papers are reviewed; the benchmark must be able to falsify the proposed strategy.**

### Add After Validation (v1.x)

- [ ] Full pause/resume and deterministic replay across adapters, if common session semantics can be supported without misleading users about provider-owned state.
- [ ] Broader per-platform OS-enforced process/filesystem/network sandboxing, after a platform-specific enforcement and threat-model review. V1 must retain its workspace boundary and accurately disclose what it does not enforce.
- [ ] More provider adapters and richer token/cost normalization, triggered by users’ actual provider needs and adapters that expose comparable telemetry.
- [ ] Broader or more autonomous strategy-candidate generation/promotion beyond the one validated V1 method, only if the supplied research and controlled evaluation support it; add regression/rollback controls first.
- [ ] Configurable lint/test loops and richer run comparison after the minimal benchmark and review workflow is stable.

### Future Consideration (v2+)

- [ ] GUI or IDE surfaces — defer until the TUI and core run semantics validate.[9]
- [ ] Search, crawling, research, browser/desktop control, and general automation — separate product domains with materially broader tool and safety requirements.[9]
- [ ] Arbitrary MCP/plugin marketplace, subagents, parallel orchestration, remote execution, team administration, and hosted services — add only when a validated use case outweighs their operational and trust-boundary costs.

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Named ACP/API/OAuth connection paths with a bounded initial provider matrix | HIGH | HIGH | P1 |
| Isolated task workspace, risk policy, and diff review | HIGH | HIGH | P1 |
| Streamed TUI run state and cancellation | HIGH | MEDIUM | P1 |
| Task verification and local run record/trace | HIGH | MEDIUM | P1 |
| Matched baseline-versus-guided benchmark (success, tokens, elapsed time) | HIGH | HIGH | P1 |
| Inspectable harness-level runtime guidance | HIGH | MEDIUM | P1 |
| One paper-informed trace-to-strategy learning method, evaluated and reversible | HIGH | HIGH | P1 (method/source gate) |
| Generic MCP/plugin marketplace and multi-agent execution | MEDIUM | HIGH | P3 |
| GUI, browser/desktop control, general automation | LOW for V1 | HIGH | P3 |

**Priority key:**
- P1: Must have for launch
- P2: Should have after method and evidence gates are met
- P3: Future consideration

## Gaps for Requirements Definition

- The user-supplied research-paper URLs are pending. Resolve and review them before choosing the learning/extraction method; current feature research supports instrumentation and evaluation gates, not a specific paper-driven algorithm.
- The benchmark dataset, task verifier, same-model baseline details, run count, and meaningful improvement thresholds remain undecided. Public benchmark contamination and provider/model revision drift also need consideration.
- The exact initial provider list for ACP, direct API, and OAuth is unspecified. Confirm which connections expose comparable tool events, cancellation, and input/output token counts.
- The isolation threat model is not yet defined. Decide what V1 must prevent on each OS (especially host-file and network access) versus what it only isolates for rollback; test both allowed and blocked actions before making security claims.

## Competitor Feature Analysis

| Feature pattern | Evidence from existing projects | Our V1 approach |
|-----------------|---------------------------------|-----------------|
| Streaming and protocol-backed agent integration | Goose (Rust, Apache-2.0) documents ACP as streaming responses, tool activity, and permission requests.[1, 2] | ACP is one required connection path, but normalize events with direct API and OAuth paths; permission callbacks are not the sandbox. |
| Permissions and workspace boundaries | Codex CLI (Rust, Apache-2.0) documents OS sandboxing and separate approval policy; OpenHands (MIT core) documents host/container/VM workspace boundaries.[3, 6] | Build a disposable workspace and explicit policy first; describe technical enforcement per platform and adapter rather than claiming universal sandbox equivalence. |
| Git review and verification | Aider (Apache-2.0) documents diff/undo and lint/test loops.[5] | Show task diffs and check results without committing, pushing, or replacing developer changes automatically. |
| Trace and benchmark artifacts | SWE-agent (MIT) documents trajectory/config/log capture and replay, but its current docs say it is superseded by mini-SWE-agent and in maintenance-only mode.[7] SWE-bench documents containerized test evaluation, per-instance reports/logs, and cache behavior.[8] | Reuse the design lesson—make runs inspectable and evaluation repeatable—not code or a benchmark dataset by default. Treat SWE-agent as a trace-format example, not a current product recommendation. |
| Reusable tools and recipes | Goose (Apache-2.0) and OpenHands (MIT core) document extensions/MCP or reusable agent capabilities.[1, 6] | Keep V1’s tool surface narrow and coding-focused; defer arbitrary third-party tools until the safety and benchmark value is demonstrated. |

License labels above refer to the cited open-source repositories/core only. They are not blanket permission to copy code or assume hosted services and every dependency have the same terms. Verify the exact version, license files, and transitive dependencies before reuse. The primary sources show product features, not comparative performance or user-preference data.

## Sources

1. Goose repository README (Rust oi-kit/goose, ACP, providers; Apache-2.0 project license): https://github.com/aaif-goose/goose/blob/main/README.md
2. Goose permission modes, tool permissions, and ACP integration (project code Apache-2.0; the ACP docs note permission callbacks are not a sandbox): https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/managing-tools/goose-permissions.md, https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/managing-tools/tool-permissions.md, and https://github.com/aaif-goose/goose/blob/main/documentation/docs/oi-kit/acp/index.md
3. OpenAI Codex agent approvals and security (official docs): https://developers.openai.com/codex/agent-approvals-security
4. OpenAI Codex Rust CLI repository (Apache-2.0; CLI README documents exec, sandbox, and session behavior): https://github.com/openai/codex and https://github.com/openai/codex/blob/main/codex-rs/README.md
5. Aider Git integration and lint/test docs (repository Apache-2.0; license file): https://aider.chat/docs/git.html, https://aider.chat/docs/usage/lint-test.html, https://github.com/Aider-AI/aider/blob/main/LICENSE.txt
6. OpenHands architecture/workspace and conversation docs (MIT core repository; docs distinguish host/container/cloud execution boundaries): https://docs.openhands.dev/openhands/usage/agent-canvas/architecture and https://docs.openhands.dev/openhands/usage/agent-canvas/conversations ; repository/license: https://github.com/OpenHands/OpenHands
7. SWE-agent output files and trajectories (MIT repository; docs note project is now maintenance-only and recommend mini-SWE-agent): https://swe-agent.com/latest/usage/trajectories and https://github.com/SWE-agent/SWE-agent
8. SWE-bench official evaluation guide: https://www.swebench.com/SWE-bench/guides/evaluation
9. Project vision and constraints: `.planning/PROJECT.md` (local project context; not an external source).

---
*Feature research for: Rust-based LLM coding-agent harness*
*Researched: 2026-12-23*
