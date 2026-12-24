# Architecture Research

**Domain:** Rust local model-agnostic coding-agent harness (TUI, ACP and direct API connections, OAuth, isolated runs, traces, benchmarks, and benchmark-gated strategy packages)
**Researched:** 2026-12-23; optimizer sources verified and architecture updated 2026-12-24
**Confidence:** MEDIUM (HIGH for source-verified external findings)

**Confidence note:** Current official ACP, Rust SDK, provider API, Rust, security, and the three confirmed optimizer source documents support the factual claims below. The architecture **recommendation** remains medium confidence because the target providers, benchmark suite, threat model, and numeric promotion gates are not yet decided; no optimizer result is evidence for this project's performance. The learning mechanism is **undecided** pending this project's own baseline and benchmark gates. The current official ACP Rust SDK documents stable v1 and draft v2 behind an unstable feature; verify protocol maturity again when implementation starts.

## Standard Architecture

### System Overview

Use one local Rust process with a TUI shell, a run coordinator, explicit backend adapters, a policy-checked workspace/tool boundary, an append-only local trace sink, and small strategy, optimizer, benchmark, and catalog boundaries. Do not build a generic plugin or evolution platform. Keep benchmark orchestration outside the interactive UI, but have both invoke the same run coordinator so a benchmarked run is the same core execution path the user runs manually.

```text
┌──────────────────────────────────────────────────────────────────┐
│ TUI shell                                                        │
│ Input/actions → UI state/rendering ← run events/approval prompts │
└─────────────────────────────┬────────────────────────────────────┘
                              │ commands / bounded event channel
┌─────────────────────────────▼────────────────────────────────────┐
│ Run coordinator                                                  │
│ lifecycle · budgets · cancellation · policy · guidance snapshot  │
└──────────────┬──────────────────────┬────────────────────────────┘
               │                      │
      ┌────────▼────────┐    ┌────────▼───────────┐
      │ Backend adapter │    │ Tool gateway       │
      │ ACP client OR   │    │ schema validation  │
      │ direct API      │    │ approval + dispatch│
      └────────┬────────┘    └────────┬───────────┘
               │                      │
               │              ┌───────▼──────────────────┐
               │              │ Workspace + process      │
               │              │ supervisor / policy       │
               │              └──────────────────────────┘
               │
┌──────────────▼───────────────────────────────────────────────────┐
│ Normalized run-event stream → trace sink + UI                    │
│ Full local traces / metrics; credential values excluded           │
└──────────────────────────────────────────────────────────────────┘

Credentials → Auth broker → selected adapter only

Local trace/manifest evidence (explicitly selected) → Optimizer
   → inert, versioned strategy candidate → local benchmark gate
Benchmark controller → clean task/workspace → Run coordinator
                    → separate evaluator → result manifest/report

Catalog/client ↔ small strategy server (packages only: store/publish/fetch)
   → client verifies digest/signature/trust, license, schema, exact
     compatibility, and local evaluation before opt-in activation
```

The key architectural distinction is that **ACP is an agent-client protocol, not a raw model API**. ACP agents commonly run as subprocesses, own their agent/tool loop, and report session and tool-call updates to the client. For harness-owned coding tools in a direct model API, the harness sends model turns, receives structured tool requests, executes approved tools, and returns tool results. Providers may also offer hosted tools; decide explicitly whether those are in scope rather than treating them as equivalent to local workspace tools. OpenAI and Anthropic document client-executed tool loops, but use provider-specific message and event shapes. Keep these semantics separate behind a shared run-event envelope; do not force both into one falsely uniform “chat completion” interface. [ACP Overview](https://agentclientprotocol.com/protocol/v2/overview), [ACP Transports](https://agentclientprotocol.com/protocol/v2/transports), [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling.md), [Anthropic Tool Use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)

The v2 ACP site documentation is useful for understanding current protocol direction, but the official Rust SDK marks v2 as draft/unstable while stable v1 is available. Build against stable v1 for the V1 ACP path unless a compatibility review establishes that a required agent needs v2. The official SDK already supplies client roles, protocol types, and optional subprocess support; prefer that over reimplementing JSON-RPC and session lifecycle. [SDK API](https://docs.rs/agent-client-protocol/latest/agent_client_protocol/), [official SDK repository](https://github.com/agentclientprotocol/rust-sdk)

### Component Responsibilities

| Component | Responsibility | Boundary / implementation guidance |
|---|---|---|
| TUI shell | Collect user actions; render run, tool, approval, and benchmark state. | Ratatui is a rendering library; the app owns the event loop and state. Keep provider/network/process waits out of drawing code. Send commands to a worker and render events as they arrive. |
| Run coordinator | Own one run's state machine, limits, cancellation, backend selection, approval flow, and outcome. | It is the common entry point for interactive and benchmark runs. It should not know provider wire formats or contain TUI widgets. |
| ACP adapter | Start/connect to a configured agent, initialize and negotiate capabilities, create a session in the run workspace, forward prompts and updates, answer permission requests, and explicitly close/cancel the session before process cleanup. | ACP agent execution remains agent-owned. The adapter can display/request approval but cannot assume the agent obeys it or is sandboxed; disconnecting alone may not stop agent work. |
| Direct API adapters | Convert a normalized request into one provider's API call/stream and convert responses into model-turn and tool-call events. | One adapter per selected provider; preserve raw/provider-specific IDs, usage, finish reasons, and capability details where useful. The coordinator owns the direct-API tool loop. |
| Auth broker + secret store | Complete provider or ACP login flows and provide short-lived credentials to the relevant adapter. | OAuth is a credential flow, not a transport. Keep secrets out of run specs, tool arguments, child-process command lines, trace events, and ordinary config files. |
| Tool gateway | Validate tool identity and input, consult policy, collect approval when required, execute, bound output, and return a structured result. | Direct API tool calls pass through this gateway. ACP permission requests are presented through the same UI/policy vocabulary but remain requests about agent-owned execution. |
| Workspace manager + process supervisor | Create and clean a per-run working directory; launch commands with explicit cwd/env; stream output; enforce timeouts/cancellation; record exit status. | A worktree/copy separates project files from the user's active checkout but is not a security sandbox. Make the strength of the execution boundary explicit. |
| Trace sink | Persist sequenced, versioned run events and measurement metadata locally. | Default to metadata and summaries. Full prompts, source text, tool input/output, paths, and model responses may be sensitive; capture them only under an explicit opt-in. |
| Strategy package / guidance seam | Define an inert, versioned, data-only declarative guidance package scoped to exact model/provider, task, harness tool schema, and compatibility range; carry digest, provenance, license, and optional aggregate evidence. | Snapshot the active package for each run and record its version/hash in the manifest. No package code, hooks, tool-permission changes, trace bodies, repository content, or credentials. |
| Optimizer | Derive candidate guidance only from explicitly selected local evidence (metadata-first traces/manifests) and produce inspectable, versioned candidates. | Keep candidate generation isolated from evaluator truth: no benchmark ground truth, grading results, or held-out task answers in the generation input. The learning mechanism remains undecided pending project-specific baseline/benchmark gates; this is a boundary, not an algorithm choice. |
| Catalog / package client | Verify fetched packages on the client (digest/signature under trust policy, declared license, schema, exact compatibility) and manage opt-in activation with pinned rollback. | Downloading or inspecting a package never alters a run. Require local matched evaluation and explicit user opt-in before activation; keep a pinned prior digest for rollback. |
| Strategy server | Store, publish, and fetch versioned strategy packages only. | Minimal self-hostable service with no marketplace/account system, raw traces, credentials, model weights, or package execution. Server-side acceptance is not a trust or safety verdict. |
| Benchmark controller/evaluator | Create clean task instances, invoke matched baseline/candidate runs through the same coordinator, evaluate results, and report metrics. | Keep task reset and grading independent from the TUI, trace store, and candidate generation. Declare numeric thresholds after baseline runs and before strategy evaluation; retain failed evidence for inspection. |

### Recommended Project Structure

Start with **one Cargo package** (a library plus a binary, or one binary with clearly bounded modules). Do not create a multi-crate workspace just to mirror every diagram box. Cargo workspaces are useful when related packages grow and are developed together; this project does not yet have independently released components or multiple applications. Split only when a boundary has real reuse, dependency, or test-isolation value. [The Rust Book: Cargo Workspaces](https://doc.rust-lang.org/book/ch14-03-cargo-workspaces.html)

```text
src/
├── main.rs                 # bootstrap, config, terminal lifecycle
├── app/                    # UI state, actions, event mapping
├── ui/                     # Ratatui views/widgets; no run I/O
├── run/                    # RunSpec, RunCoordinator, lifecycle, budgets
├── backend/
│   ├── mod.rs              # adapter selection and shared event envelope
│   ├── acp.rs              # ACP client/session adapter
│   └── direct/             # only selected provider adapters
├── auth/                   # OAuth flow, secret-store interface
├── tools/                  # tool schemas, validation, policy, dispatch
├── workspace/              # run directories, process supervision, cleanup
├── trace/                  # versioned event schema and local writer
├── strategy/               # inert package schema, compatibility, provenance, lifecycle
├── optimizer/              # local candidate generation from explicitly selected evidence
├── benchmark/              # task source, clean runner, evaluator, report
└── catalog/                 # package lookup, fetch, verify, opt-in activate, rollback
```

Keep domain types independent of UI and provider SDK types. Add a crate boundary later if, for example, the run engine becomes a separately tested/reused library or a platform sandbox implementation requires a strict dependency boundary.

## Architectural Patterns

### 1. Ports and adapters, with ACP and direct APIs kept semantically distinct

**What:** Define small domain contracts such as `RunSpec`, `RunEvent`, `Usage`, `ToolRequest`, `PermissionRequest`, and backend identity/capabilities. Keep the ACP protocol client and each direct provider client at the edge. A common event envelope can carry run ID, sequence, timestamp, backend/model identity, and an event kind; include an optional provider-native payload only where needed for accurate replay or diagnostics.

**When to use:** From the first end-to-end run, because ACP and direct APIs have different ownership of tools, sessions, and authentication.

**Trade-offs:** A small normalization layer enables one TUI, trace, and benchmark path. Over-normalization erases provider tool semantics, token accounting, cancellation behavior, and ACP permission/session details. Preserve unknown or provider-native details rather than promising identical behavior.

### 2. Event-driven TUI, single-writer UI state

**What:** Keep one owner for render state. The UI converts input into commands and receives run events through a channel; the coordinator/backend workers handle network and process I/O. Ratatui's FAQ explicitly leaves event loop and state to the application and notes Tokio is useful only when the surrounding application needs async work. Here long-running API streams and child processes justify an async worker, not async rendering. [Ratatui FAQ](https://ratatui.rs/faq)

**Trade-offs:** The channel decouples slow model work from terminal responsiveness and allows deterministic UI tests. Use bounded queues or output limits so a noisy terminal/tool cannot grow memory without limit.

### 3. Versioned append-only trace events

**What:** Assign each event a run ID, monotonic sequence, timestamp, schema version, and event kind. Store full run traces locally by default, exclude credential values before persistence, and write a manifest with backend/model identity, guidance version, task/revision hash, run limits, and final metrics. Keep trace bodies and repository content out of any strategy package or server request.

**When to use:** Start the schema and metrics before adaptation, so baseline and candidate runs have comparable evidence.

**Trade-offs:** An append-only format is easy to inspect and migrate and avoids a database before there is query pressure. It is not a secret-safe store by itself: minimize, redact, provide retention/deletion, and do not export traces by default. OpenTelemetry likewise assigns data sensitivity decisions to the implementer and recommends collecting only necessary attributes. [OpenTelemetry: Handling Sensitive Data](https://opentelemetry.io/docs/security/handling-sensitive-data/)

### 4. One execution boundary, declared honestly

**What:** Every run gets a `Workspace` identity and a single policy/process gateway. Direct-API file tools resolve and check paths against the run root at the time of use; direct commands run with a deliberate cwd, argument vector, filtered environment, limits, and approval policy. ACP receives the run's absolute cwd and capability-supported roots, but the ACP agent may execute commands itself.

**Trade-offs:** A per-run Git worktree or temporary clone prevents routine edits from landing in the user's active checkout, but Git documents shared refs/configuration across linked worktrees. ACP says roots constrain shell commands only when an actual sandbox enforces them. This is workspace separation, not hostile-code containment. [Git worktree](https://git-scm.com/docs/git-worktree), [ACP workspace-root security](https://agentclientprotocol.com/protocol/v2/session-setup#workspace-root-security), [ACP security](https://agentclientprotocol.com/protocol/v2/security)

## Data Flow

### Interactive Run

1. The user selects a backend, model/agent, task, and workspace policy. The coordinator creates a run ID and a fresh workspace. The manifest records non-secret configuration and the source revision/hash.
2. The coordinator snapshots the selected runtime guidance profile and its version/hash. For direct API execution, it also resolves the tool schemas and capability set. For ACP, it launches the configured agent and performs protocol initialization/capability negotiation before session setup.
3. The direct adapter sends a model turn. Structured tool requests return to the coordinator; the tool gateway validates them, asks for approval when policy requires it, and dispatches the approved action to the workspace/process boundary. Tool results return to the adapter for the next model turn. Provider usage and finish/error semantics are retained when reported.
4. The ACP adapter sends a session prompt and forwards ordered session updates, tool-call updates, permission requests, usage, and terminal status. ACP's client permission response is not a substitute for OS sandbox enforcement.
5. A single run-event stream feeds the UI and trace writer. The trace writer applies redaction/minimization before persistence; the UI can show live output without requiring the trace to retain it.
6. On completion, cancellation, timeout, or error, the coordinator terminates and reaps children, finalizes the manifest/metrics, and removes or retains the workspace according to user policy.

For native OAuth, the auth broker opens the system browser and uses a supported redirect plus PKCE; RFC 8252 is the IETF best current practice for native apps and RFC 7636 defines PKCE for public clients. The resulting token is retrieved from OS credential storage and injected only into the adapter that needs it. ACP has its own advertised authentication methods (including agent-handled and terminal methods); do not assume a direct-provider OAuth flow can authenticate every ACP agent. [RFC 8252](https://datatracker.ietf.org/doc/html/rfc8252), [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636), [ACP Authentication](https://agentclientprotocol.com/protocol/v2/authentication), [Rust keyring](https://docs.rs/keyring/latest/keyring/v1/)

### Benchmark Run

The benchmark controller selects a task and immutable starting revision, then creates separate clean workspaces for baseline and candidate. It starts each through the same `RunCoordinator` with a recorded configuration, bounded parallelism, timeout, and task-specific evaluator. The evaluator runs tests/grade logic in its own controlled execution boundary and emits task-level results. The reporter aggregates pass rate, elapsed time, and token use while retaining per-run evidence.

Record both `run_id` and a hash of task, source revision, model/agent version, prompts/guidance, tool schema, budget, and evaluator configuration. Do not reuse mutable candidate state between repetitions. SWE-bench's harness illustrates layered instance/environment setup and separate patch/testing/grading/reporting; its documentation also warns that its result cache keys by run and instance ID, not prediction diff, so a new candidate needs a new run identity. Do not inherit its Docker requirement or cache design blindly. [SWE-bench Harness Reference](https://www.swebench.com/SWE-bench/reference/harness/)

### Strategy Candidate and Distribution Lifecycle

1. The run coordinator writes the local trace and non-secret run manifest. The optimizer consumes only explicitly selected local evidence; it does not upload traces or receive evaluator truth or held-out answers.
2. Candidate generation produces a declarative guidance package, not executable code. The package has an immutable content digest, version, provider/model scope, task taxonomy, harness/tool-schema compatibility, provenance, declared license, and optional user-approved aggregate evaluation evidence.
3. A separate evaluator runs baseline and candidate configurations through the same coordinator on clean, matched workspaces. Keep task success, elapsed time, and provider-reported token counts (or `unknown`) separate. After baseline runs and before candidate evaluation, declare a primary metric and non-regression guardrails for the others; a failed or incomplete gate keeps the package inactive.
4. A small server stores, publishes, and fetches packages only. It does not receive raw traces, repository content, credentials, or model weights, and it never executes packages.
5. The client verifies package digest and signature under an explicit trust policy, schema, provenance/license, and exact model/provider/task/harness compatibility. Fetching is not activation. After local evaluation and explicit user opt-in, pin the package digest and retain an immediate disable/rollback path.

The three supplied sources inform parts of this lifecycle but do not define a shared package protocol:

| Source | Source-backed mechanism | Project implication |
|---|---|---|
| [Harness²](https://github.com/google-research/harness2) and its [paper](https://arxiv.org/abs/2610.14224) | Two-level recursion; task-level Propose–Probe–Compose with contrastive probes and no ground-truth feedback; harness-level recursion carries experience forward. The code models editable harness files as `Tree = dict[str, str]`, uses `SurfaceSpec` for allowed paths/validators, and `BenchmarkAdapter` for tasks, execution, trajectories, deliverables, validation, and scoring. | Reuse the ideas of a bounded editable surface and explicit validators. Do not copy recursive search into the MVP without evidence. Its reported results apply to its named benchmarks/configurations only. |
| [AutoSaddler](https://github.com/microsoft/AutoSaddler) | The [V1 paper](https://arxiv.org/abs/2608.23041) describes failure-trace diagnosis, structured patches, matched before/after training-batch evaluation, then development-set candidate selection. The current [V2 repository architecture](https://github.com/microsoft/AutoSaddler/blob/main/docs/v2-architecture.md) is distinct: content-addressed immutable candidates; typed `Candidate`, `Case`, `Observation`, `Evaluation`, and `ArtifactRef` records; split-aware evaluation; append-only events. | Prefer immutable candidate identity, matched evaluation, explicit data splits, and auditable event records. Do not conflate the V1 paper's experiments with the V2 repository design. |
| Hugging Face [Harness Adapters](https://huggingface.co/blog/harness-hub/harness-adapters) | LoRA weight adapters trained with GRPO/AsyncGRPO and task verifiers; `safeagents` checks tool calls during training. The [at-scale article](https://huggingface.co/blog/harness-adapters-at-scale) cautions that cross-harness scores are not directly comparable. The user-supplied singular URL returns 404; the current article path is plural. | Treat this as a contrast, not a design to adopt: weight adaptation is outside scope. No reported result establishes this project's performance. |

**Minimal recommendation:** keep the Rust harness and optimizer in one local Cargo package with small `strategy`, `optimizer`, `benchmark`, and `catalog` modules around the existing run coordinator. Defer recursive search, a general plugin system, automated community activation, and an evolution graph. A signature establishes origin under a trust policy, not safety or quality; tool permissions remain enforced outside model guidance.

### Security and Data-Flow Boundaries

| Data / action | Allowed path | Must not cross |
|---|---|---|
| API key, OAuth access/refresh token | Auth broker / OS secret store → selected HTTP client in memory. | Trace files, run manifest, TUI logs, command-line arguments, or workspace files. |
| OAuth authorization code | Browser → short-lived callback handler bound to the initiated flow/state/PKCE verifier. | General model prompt, trace payload, or other local listener. |
| Workspace source and generated code | User-selected task/workspace → explicit provider request/tool operation → that run's workspace. | Unrequested sibling projects, home/config directories, or benchmark tasks. A path check alone is not a process sandbox. |
| Model/tool output | Provider/ACP adapter → coordinator → policy-checked tool gateway and UI. | Direct execution from untrusted text; shell interpolation; terminal control sequences rendered unsanitized. |
| Trace | Local trace sink; full traces stay on device by default, with credential values excluded. | Credentials, raw trace upload, or implicit inclusion of trace/source content in published packages. |
| Child process | Explicit executable + argument list + cwd + environment policy + timeout/cancel supervisor. | Inherited secrets and unbounded lifetime/output. Tokio's child handle does not kill a process by default when dropped; use explicit cancellation and wait/reap. |

ACP's current security guidance treats agent-authored paths, commands, tool output, and URIs as untrusted; it warns that ACP itself does not sandbox the agent. A permission prompt informs and authorizes user-visible actions but cannot constrain an agent that ignores the protocol. Sanitize terminal control sequences and reveal bidirectional/zero-width characters in commands and paths; render agent-authored Markdown as untrusted content, and do not fetch links or execute active content without user action. Show the full command/path at approvals. Explicit session close and process-tree cleanup are separate responsibilities because an agent may continue work after a connection ends. [ACP Security](https://agentclientprotocol.com/protocol/v2/security), [ACP Session Setup](https://agentclientprotocol.com/protocol/v2/session-setup), [ACP Tool Calls](https://agentclientprotocol.com/protocol/v2/tool-calls)

## Suggested Build Order

1. **Lock the confirmed workspace boundary and contracts.** A disposable worktree protects the active checkout; it is not hostile-code containment. Define `RunSpec`, typed event envelope, backend identity/capabilities, permission request, usage fields (including “unknown”), trace version, and manifest. Do not model a learning algorithm yet.
2. **Build a fake-backed vertical slice.** Implement TUI command/event flow, run lifecycle, cancel/timeout, local workspace creation/cleanup, a minimal tool registry, approval prompt, and sanitized trace output using deterministic fake model events. This tests the safety and event boundaries without a live provider.
3. **Add one direct API path and its required auth.** Choose one provider only after the user confirms target/provider access. The direct path proves that the harness owns the tool loop and can snapshot guidance. Keep provider-specific parsing in that adapter; route all tool calls through the common gateway. Introduce the native OAuth/secret-store path with this provider if its supported auth flow requires it; do not invent a provider-neutral OAuth behavior.
4. **Measure a non-adaptive baseline early.** Freeze a task/config/model identity and record pass outcome, elapsed time, and provider-reported usage where available. Mark estimated token counts as estimates; keep unavailable fields unknown. Make a fresh workspace and unique manifest for every baseline/candidate attempt. Declare the primary metric and non-regression guardrails only after baseline measurement and before candidate evaluation.
5. **Add stable ACP v1 support.** Use the official Rust SDK if its current API and license fit. Implement process lifecycle, capability negotiation, session events, auth methods, permissions, and cancellation separately from the direct-API loop. Keep a compatibility test against at least one selected ACP agent; exact agent coverage is still undecided.
6. **Complete benchmark isolation and reporting.** Add task loading, deterministic starting revisions, reset/cleanup, evaluator integration, bounded concurrency, and comparisons. If untrusted task code must be contained, make an enforced sandbox backend a prerequisite rather than calling a worktree a sandbox.
7. **Only after a reliable baseline implement the smallest evidence-informed optimizer.** Harness² and AutoSaddler inform bounded candidates, provenance, and matched evaluation; the Hugging Face LoRA path is out of scope. Select a strategy-generation method only when the project's task set and evaluation gates can test it. Keep the baseline path and recorded profile/version so the effect can be isolated.
8. **Run platform hardening on Windows, macOS, and Linux.** Validate terminal restoration, OAuth callbacks, secure storage availability, process-tree cancellation, path handling, and workspace cleanup on each target. Tokio has Unix process-group support; Windows exposes Job Objects as a process-group management mechanism, so do not assume one portable child-kill call cleans up descendants. [Tokio Command](https://docs.rs/tokio/latest/tokio/process/struct.Command.html), [Microsoft Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects)

If the threat model includes malicious or prompt-injected code that must not access files or network outside the run, move sandbox selection and cross-platform proof ahead of automated execution; ordinary process cwd, workspace-root metadata, and approval UI are insufficient containment.

## Scaling Considerations

This is a local single-developer tool, so scale by workload rather than user count.

| Workload | Recommended adjustment |
|---|---|
| One interactive run | One process, one coordinator, one active workspace, bounded event channel, per-run trace file. No daemon, message broker, or service database. |
| Small benchmark batches | Bounded concurrency; one fresh workspace per attempt; immutable task/setup cache only when the cache key includes exact source and environment identity. Limit disk use and clean old workspaces. |
| Large trace history | Keep trace events append-only. Add a small local index (for example SQLite) only when repeated report scans become a measured bottleneck; retain raw trace files as the source of truth. |
| Parallel model/provider runs | Separate run IDs, workspaces, credentials references, and output paths. Coordinate rate limits and memory/disk budgets explicitly; do not share mutable agent sessions. |

## Anti-Patterns

### Treating ACP as another completion endpoint

**What people do:** Force ACP sessions, direct model turns, and OAuth into one provider interface that assumes the harness owns every tool call.

**Why it is wrong:** ACP agents own their sessions and may execute tools themselves; raw APIs commonly return structured tool requests for the application to execute. Auth in ACP is negotiated by the agent; OAuth for a direct API is a separate provider-specific flow.

**Do this instead:** Use distinct ACP-session and direct-model adapters with shared, loss-aware run events and an explicit auth broker.

### Calling a worktree a sandbox

**What people do:** Launch a coding agent in a new Git worktree and claim that it cannot access the rest of the machine.

**Why it is wrong:** Git worktrees share repository internals, and process permissions remain those of the harness user. ACP explicitly says workspace roots constrain shell commands only when a sandbox enforces them.

**Do this instead:** Describe the worktree as workspace isolation. Add an enforced OS/container sandbox only after selecting a threat model and testing required filesystem, network, and process-tree limits on all supported OSes.

### Letting presentation or adapters own policy

**What people do:** Put approval logic in TUI widgets or let each provider adapter execute tools with its own safety checks.

**Why it is wrong:** UI and provider-specific paths drift, and benchmark/headless runs may skip protections.

**Do this instead:** Route direct tool calls through one coordinator-owned policy gateway. Use UI only to display/collect a decision; persist the exact approved operation and scope.

### Publishing raw traces or credentials for future learning

**What people do:** Upload local traces, repository text, tool arguments/results, paths, or credentials to the strategy server “in case the optimizer needs them.”

**Why it is wrong:** Traces can contain secrets, proprietary source, and personal paths; distribution does not require transferring them.

**Do this instead:** Keep full run traces local by default, exclude credential values before persistence, and publish only separately reviewed, minimal strategy packages with provenance and licensing metadata.

### Building adaptation before a reliable baseline

**What people do:** Add a strategy/learning layer before task reset, measurement, and a reproducible baseline exist.

**Why it is wrong:** The harness cannot separate a strategy effect from provider/model/task/environment differences.

**Do this instead:** Ship the same-runner baseline and benchmark manifest first; then choose the smallest source-informed candidate-generation method that can pass the project's own evaluation.

## Integration Points

### External Services and Runtime Interfaces

| Service / interface | Integration pattern | Notes |
|---|---|---|
| ACP agent | Local subprocess over newline-delimited JSON-RPC stdio; initialize/capability negotiate, then session lifecycle. | ACP currently recommends stdio where possible. Current official Rust SDK supports stable v1; its v2 API is draft/unstable. Keep agent stderr separate from protocol stdout. |
| Direct model APIs | Provider-specific HTTPS client and stream parser. | Tool schemas, streaming, usage, cancellation, and auth differ. Preserve differences; no provider coverage was selected in project context. |
| OAuth | Native app browser flow plus provider callback/token exchange. | RFC 8252 recommends an external user-agent; public native clients cannot keep an embedded client secret. Provider support for loopback redirect and PKCE must be verified. |
| OS credential store | Small `SecretStore` interface over native stores. | `keyring` documents Keychain on macOS, Credential Manager on Windows, and Secret Service on Unix. Test Linux desktop/headless and locked-store behavior. |
| Local process execution | Tokio/std process boundary with explicit spawn configuration and supervision. | Tokio child drop does not cancel by default; stronger process-tree cleanup is OS-specific. On Windows, Job Objects manage groups of processes. |
| Benchmark evaluator | Local task/test runner, optionally backed by a container or OS sandbox. | Do not require Docker until dataset and reproducibility needs justify its install/runtime burden. Evaluation code is also untrusted task code. |

### Internal Boundaries

| Boundary | Communication | Contract |
|---|---|---|
| TUI ↔ coordinator | Commands and sequenced run events over channels. | TUI owns presentation only; coordinator owns run lifecycle/policy. |
| Coordinator ↔ ACP adapter | Session start/prompt/cancel/permission responses and ACP-derived run events. | Capability-gated protocol operations; preserve session identity and ordered updates. |
| Coordinator ↔ direct adapter | Model-turn request and normalized response/tool events. | Adapter handles HTTP/protocol parsing; coordinator owns tool loop, budgets, and policy. |
| Coordinator ↔ tool gateway | Typed tool request → approval/policy → typed result. | Validate schema and target before execution; no implicit shell string construction. |
| Tool gateway ↔ workspace/process supervisor | Workspace-rooted file/process operations and bounded output. | Enforce root at point of use; close/reap children; distinguish workspace separation from sandboxing. |
| Coordinator → trace sink | Sanitized, versioned event stream and run manifest. | No credential object or raw secrets in serializable domain types. |
| Benchmark controller → coordinator/evaluator | Reproducible run config and clean task workspace; separate score result. | Same runner for baseline/candidate; evaluator state is not shared with candidate execution. |
| Auth broker → adapter | Short-lived credential handle/value in memory. | Avoid credential values in logs, traces, manifest, process args, or broad child environment. |

## Unresolved Decisions

- **Provider and ACP coverage:** exact direct API providers, compatible ACP agents, model identity/version behavior, and which agent exposes harness-controllable runtime guidance.
- **Authentication semantics:** which provider OAuth flow(s) are required, scopes/callback support, token refresh behavior, and whether OAuth is required for ACP agents or only direct APIs.
- **Isolation extension:** V1 promises checkout protection, not hostile-code containment. Any later OS sandbox requires a separate threat model, allowed network/filesystem/process capabilities, and supported runtime review on Windows/macOS/Linux.
- **Benchmark contract:** dataset and task licenses, baseline identity, evaluator/test trust, repeated-run policy, task count, warm-cache rules, and token accounting when providers do not report comparable usage.
- **Learning design:** exact candidate-generation method, which local trace fields it needs, how to avoid leakage between candidate generation and evaluation, and how strategies generalize across exact model/provider identities. The reviewed sources inform the design but do not select a project method.
- **Trace policy:** local storage location, retention and deletion controls, default content capture level, and whether users may export traces.

## Sources

- [Google Research Harness² repository](https://github.com/google-research/harness2), [Harness² paper](https://arxiv.org/abs/2610.14224), and [core spec/tree/context modules](https://github.com/google-research/harness2/tree/main/harness2/core) — bounded editable harness surfaces, recursive propose/probe/compose, and benchmark adapter contracts.
- [Microsoft AutoSaddler repository](https://github.com/microsoft/AutoSaddler), [V1 paper](https://arxiv.org/abs/2608.23041), and [V2 architecture](https://github.com/microsoft/AutoSaddler/blob/main/docs/v2-architecture.md) — distinguish paper experiments from the current immutable-candidate/evaluation design.
- Hugging Face [Harness Adapters](https://huggingface.co/blog/harness-hub/harness-adapters) and [at scale](https://huggingface.co/blog/harness-adapters-at-scale) — LoRA weight-adapter contrast; singular user-supplied URL returns 404.
- [ACP Overview (v2)](https://agentclientprotocol.com/protocol/v2/overview) — client/agent roles, session messages, permission and cancellation model.
- [ACP Transports](https://agentclientprotocol.com/protocol/v2/transports) — stdio subprocess and JSON-RPC framing.
- [ACP Session Setup](https://agentclientprotocol.com/protocol/v2/session-setup) — workspace roots, cwd, capability use, and explicit note that roots constrain shell commands only when a sandbox enforces them.
- [ACP Security Considerations](https://agentclientprotocol.com/protocol/v2/security) and [Tool Calls](https://agentclientprotocol.com/protocol/v2/tool-calls) — trust model, client permissions, tool/status events, command approvals.
- [ACP Authentication](https://agentclientprotocol.com/protocol/v2/authentication) — ACP-specific auth negotiation and terminal launch safety.
- [Official ACP Rust SDK](https://github.com/agentclientprotocol/rust-sdk) and [docs.rs API](https://docs.rs/agent-client-protocol/latest/agent_client_protocol/) — stable v1, draft v2 feature status, native process support (current docs report crate 5.10.0).
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling.md) and [Anthropic How Tool Use Works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works) — direct API client-side tool loop examples and provider-specific contracts.
- [RFC 8252: OAuth 2.0 for Native Apps](https://datatracker.ietf.org/doc/html/rfc8252) and [RFC 7636: PKCE](https://www.rfc-editor.org/rfc/rfc7636) — native OAuth security guidance.
- [Rust keyring 4.2.0 docs](https://docs.rs/keyring/latest/keyring/v1/) — documented platform credential-store backends.
- [Tokio process `Command`](https://docs.rs/tokio/latest/tokio/process/struct.Command.html) and [`Child`](https://docs.rs/tokio/latest/tokio/process/struct.Child.html) — child I/O, environment/cwd configuration, cancellation, and cleanup caveats.
- [Microsoft Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) — Windows process-group management and termination.
- [Git worktree documentation](https://git-scm.com/docs/git-worktree) — separate working directories and shared repository data/configuration.
- [Ratatui FAQ](https://ratatui.rs/faq) — application-owned event loop/state and async guidance.
- [OpenTelemetry Handling Sensitive Data](https://opentelemetry.io/docs/security/handling-sensitive-data/) — data minimization and redaction responsibilities.
- [SWE-bench Evaluation Harness Reference](https://www.swebench.com/SWE-bench/reference/harness/) — layered task environment, evaluation and result-cache behavior.
- [The Rust Book: Cargo Workspaces](https://doc.rust-lang.org/book/ch14-03-cargo-workspaces.html) — when multi-package organization becomes useful.

---
*Architecture research for: Harness Optimizer MVP*
*Researched: 2026-12-24*
