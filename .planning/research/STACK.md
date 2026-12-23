# Technology Stack

**Project:** Rust Adaptive Model Harness
**Researched:** 2026-12-23
**Confidence:** MEDIUM

**Scope note:** Package metadata and official documentation were checked on the date above. Versions are point-in-time current stable releases, not a promise to pin forever; lock the selected graph and recheck MSRVs before implementation. Provider coverage, the native OAuth provider/flow, the isolation threat model, benchmark dataset, and user-supplied learning papers are not yet decided. This research therefore recommends infrastructure seams, not a provider-neutral OAuth behavior, a sandbox backend, or a learning algorithm.

## Recommended Stack

Choose a small Rust 2024 application with one TUI, a Tokio run coordinator, the official ACP Rust SDK for stable ACP v1, and provider-specific HTTP adapters built on Reqwest and Serde. The harness needs to preserve provider-specific event, tool, cancellation, and usage details for its benchmark; do not make a generic LLM-agent framework the domain boundary before the first provider matrix is known.

### Core Framework

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Rust | Edition 2024; declare MSRV 1.88 | Cross-platform executable and domain modules | Ratatui 0.30.2, ACP SDK 5.10.0, and keyring 4.2.0 all require Rust 1.88. Set rust-version = "1.88" so CI and contributors get an explicit compatibility contract. If the optional SQLite layer is adopted, raise the floor to 1.89. |
| Ratatui | 0.30.2 | TUI rendering | It is a current cross-platform widget/rendering library and uses Crossterm 0.29 by default. Keep rendering synchronous and keep the event loop, state and I/O in application code. |
| Crossterm | 0.29.0 | Keyboard/resize input and terminal control | It matches Ratatui 0.30.2 and supports the Windows/macOS/Linux terminal requirement. Add it directly only for APIs Ratatui does not expose, such as the optional async EventStream; avoid a second incompatible Crossterm version. |
| Tokio | 1.54.1 | Async run coordination, model streaming, process I/O, timers and cancellation | Long-running HTTPS streams and supervised child processes justify an async runtime here. Enable only needed features (for example macros, runtime, sync, time, process, io-util, and signal); do not choose full by default. The registry lookup returned 1.54.1 as the current release, correcting an earlier 1.55.0 note in the research checkpoint. |
| Reqwest | 0.13.5 | Direct provider HTTPS and streaming | Use one shared client per configured provider/runtime as appropriate, with JSON and streaming enabled and an explicit TLS backend. This keeps the adapter in control of provider wire formats, usage, errors and stream semantics. |
| Serde / serde_json | 1.0.230 / 1.0.157 | Provider payloads, config and versioned run-event serialization | Mature Rust serialization support fits provider-specific request/response types and line-oriented trace records. Avoid forcing ACP and direct API payloads into one lossy conversation type. |
| Agent Client Protocol Rust SDK | 5.10.0 | ACP client/session adapter | Official SDK avoids hand-maintaining JSON-RPC framing, protocol types and session lifecycle. Use stable v1 in V1. The SDK's process feature supplies subprocess launch support; it is separate from stdio. ACP v2 is in Preview and the Rust API remains behind unstable_protocol_v2, so do not make it the compatibility baseline. |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Clap | 4.6.10 | Binary flags and subcommands | Use the derive feature for explicit startup/config/benchmark commands. Keep the TUI workflow in app code, not in the parser. |
| tracing + tracing-subscriber | 0.1.45 + 0.3.24 | Developer diagnostics and structured internal logs | Use bounded, redacted operational logs for debugging. Keep diagnostic logging distinct from the durable run trace; never log credentials or default to storing prompt/source/tool contents. |
| directories | 6.0.0 | Per-application config, state, cache and data locations | Use ProjectDirs for OS-conventional paths on Windows, macOS and Linux instead of hard-coded home-directory paths. |
| keyring | 4.2.0 | OS credential-store access | Use for tokens/API secrets where available: Windows Credential Manager, Apple Keychain and Linux Secret Service are the v4 default-store targets. Surface unavailable/locked Linux Secret Service errors; do not silently downgrade to plaintext. Test the exact default store behavior on supported desktop and headless environments. |
| oauth2 | 5.0.0, conditional | Authorization-code and PKCE primitives for native OAuth | Add only after a required provider and supported flow are selected. Use the system browser and a provider-approved native redirect (commonly loopback) with PKCE. oauth2 5.0.0's built-in Reqwest adapter is for Reqwest 0.12; either implement its AsyncHttpClient contract over the app's Reqwest 0.13, or knowingly accept the second Reqwest version. Verify scopes, callback registration, refresh/device flow and token rules against the chosen provider. OAuth is authentication, not a universal model transport. |
| anyhow + thiserror | 1.0.105 + 2.0.23 | Application error context and typed domain errors | Use anyhow at executable boundaries and thiserror for public/internal error enums if that split proves useful. Keep provider error details available for diagnosis without leaking secrets. |

### Persistence and Evaluation

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| JSON Lines files + a small manifest | Application-defined format | First local run trace and benchmark record | Start with one append-only, versioned event stream per run and a manifest containing task/model/config identity and aggregate metrics. JSONL is inspectable and easy to preserve as source-of-truth evidence; it avoids a database and daemon before query needs exist. Minimize or redact sensitive content, and make any full-content recording explicit and deletable. |
| rusqlite | 0.44.0, deferred | Optional local query/index layer | Add only after repeated trace/report scans are a measured bottleneck. It is MIT-licensed and supports bundled SQLite, but raises the Rust floor to 1.89. Keep trace files as the source of truth if a database becomes useful. |
| Application-owned task manifest and evaluator | No external framework selected | Repeatable baseline/candidate comparisons | Use the same RunCoordinator for interactive, baseline and guided runs. Do not choose a public dataset or an external benchmark wrapper until task licensing, evaluator trust, provider/model identity, baseline and supplied papers are settled. |

### Infrastructure and Isolation

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Cargo, one package initially | Current stable Cargo | Build, dependency lock and tests | Start with one package organized into modules (optionally library plus binary). A workspace adds coordination value only when real separately useful crates or binaries exist. Keep Cargo.lock for repeatable builds. |
| Git worktree or disposable checkout | System Git; no Rust wrapper selected | Protect the developer's current checkout and provide a clean task start | Useful as workspace separation and rollback, not hostile-code containment: subprocesses retain host permissions and linked worktrees share repository internals. Describe that limit honestly. |
| Tokio/std process supervision plus platform-specific process-tree handling | Tokio 1.54.1; OS APIs where required | Run/cancel commands and agent children | Explicitly cancel, kill and await/reap children. Tokio Child handles do not kill on drop by default, and killing one process may leave descendants. Windows Job Objects and Unix process groups need platform-specific treatment. |
| Enforced sandbox backend | Not selected | Contain untrusted task/agent code if the threat model requires it | A worktree, cwd, ACP workspace roots and approval prompts do not prevent host-file or network access. If V1 promises hostile-code containment, choose and verify an enforced backend per OS before automatic execution. |

## Alternatives Considered

| Category | Recommended | Alternative | Why Not / Trade-off |
|----------|-------------|-------------|---------------------|
| TUI | Ratatui 0.30.2 + Crossterm 0.29.0 | Termion or another Ratatui backend | Crossterm is Ratatui's default and has a cross-platform path matching Windows, macOS and Linux. Termion is not the right default for the Windows requirement. |
| ACP | Official agent-client-protocol 5.10.0 SDK, stable v1 | Hand-roll JSON-RPC/protocol types or start on ACP v2 | The SDK owns protocol/session details and explicitly exposes process support. V2 is Preview and its Rust API is feature-gated as unstable; use it only if a required selected agent needs a v2-only capability. |
| Direct API adapters | Reqwest + Serde in separate provider modules | Rig 0.47.2 as the first universal adapter | Rig has broad provider integrations and useful provider-specific knobs, but its verified MSRV is Rust 1.97.1 and its higher-level abstraction may obscure details this harness needs to compare. Begin with only the chosen provider(s); reconsider Rig if breadth materially reduces maintenance and the toolchain/MSRV is acceptable. |
| OAuth transport | Provider-specific auth module using PKCE primitives and selected HTTP client | Treat OAuth as one shared API protocol | Providers differ in registration, scopes, redirects, token refresh, device flow and API access. oauth2 5.0.0's default transport also targets Reqwest 0.12; do not inherit that dependency surprise without checking. |
| Run records | Append-only JSONL + manifest | SQLite from the first run | A single developer needs inspectable, portable evidence before query indexing. Add rusqlite when reporting/query latency or filtering needs justify the dependency and Rust 1.89 floor. |
| Sandbox | No baseline dependency until threat model is explicit; spike candidates later | MXC as an assumed v1 guarantee | MXC 1.3.0 is MIT and documents Windows, Linux and macOS backends, but backend availability/enforcement differs by host and build feature. Official docs say eligible Windows release builds routed to Microsoft collect four Required diagnostic events that request preferences/consent do not disable; a source build can also be configured with an empty telemetry-component path. Treat MXC as a deliberate sandbox/privacy spike, not a silent default. |
| Project layout | One package with module boundaries | Multi-crate workspace immediately | There is one deployable application and no independent package API yet. Split when reuse, compile/test isolation or release boundaries provide concrete value. |

## Installation

A conservative starting manifest is below. Keep optional provider auth and the database out until their implementation decisions are made. The direct Crossterm dependency is present for async EventStream; remove it if using only Ratatui's re-exported default backend APIs.

~~~toml
[package]
edition = "2024"
rust-version = "1.88"

[dependencies]
ratatui = "0.30.2"
crossterm = { version = "0.29.0", features = ["event-stream"] }
tokio = { version = "1.54.1", features = ["macros", "rt-multi-thread", "sync", "time", "process", "io-util", "signal"] }
reqwest = { version = "0.13.5", default-features = false, features = ["json", "stream", "rustls"] }
serde = { version = "1.0.230", features = ["derive"] }
serde_json = "1.0.157"
agent-client-protocol = { version = "5.10.0", features = ["process"] }
directories = "6.0.0"
keyring = "4.2.0"
clap = { version = "4.6.10", features = ["derive"] }
tracing = "0.1.45"
tracing-subscriber = { version = "0.3.24", features = ["env-filter"] }
~~~

If provider selection confirms the standard native authorization-code flow, add oauth2 5.0.0 with an explicitly reviewed HTTP adapter; do not assume the default Reqwest 0.12 adapter is the one desired. Add rusqlite 0.44.0 only if trace queries justify it. Keep ACP v2's unstable feature disabled in the baseline.

## Key Compatibility and Security Decisions

- **Set the Rust floor to 1.88** for Ratatui, ACP and keyring. Optional rusqlite moves it to 1.89; Rig 0.47.2 moves it to 1.97.1 and is therefore intentionally not in the baseline.
- **Keep ACP and direct API adapters semantically distinct.** ACP agents own their session/tool loop; a direct API adapter commonly returns structured tool requests for the harness to execute. Normalize only the event envelope and retain unknown/provider-native details.
- **Treat OAuth as provider-specific authentication.** RFC 8252 recommends an external user-agent for native apps and PKCE for public clients. Redirect URI, scopes, refresh/device-flow behavior and provider approval are not decided by the oauth2 crate.
- **Do not call a worktree a sandbox.** If V1 requires protection against malicious code, enforce and test filesystem, network and process limits on each supported OS before enabling unattended runs.
- **Separate run evidence from operational logging.** Store stable run IDs, event sequence, model/config/task identity, timing, tool outcomes and usage when reported; keep secrets and raw repository/model content out by default.
- **Do not select the learning method here.** The user-provided paper URLs remain a required input; preserve a versioned guidance seam and benchmark baseline without naming an algorithm.

## Sources

All sources below were checked or rechecked for this research date. Confidence for the research-plan websearch provider is MEDIUM even when a claim was cross-checked against official registry and project documentation; project-fit recommendations remain conditional on the unresolved decisions above.

- [Ratatui installation and feature flags](https://ratatui.rs/installation) — versions, default Crossterm backend and compatibility; [Ratatui FAQ](https://ratatui.rs/faq) — application-owned event/state loop. MEDIUM.
- [Ratatui 0.30.2 crates.io metadata](https://crates.io/api/v1/crates/ratatui/0.30.2) and [Crossterm 0.29.0 metadata](https://crates.io/api/v1/crates/crossterm/0.29.0) — exact version, license and published MSRV. MEDIUM.
- [Tokio 1.54.1 metadata](https://crates.io/api/v1/crates/tokio/1.54.1), [Reqwest 0.13.5 metadata](https://crates.io/api/v1/crates/reqwest/0.13.5), [Tokio child-process docs](https://docs.rs/tokio/latest/tokio/process/struct.Child.html) — versions/features and child-drop/cancellation caveat. MEDIUM.
- [Serde 1.0.230 metadata](https://crates.io/api/v1/crates/serde/1.0.230), [serde_json 1.0.157 metadata](https://crates.io/api/v1/crates/serde_json/1.0.157), [Clap 4.6.10 metadata](https://crates.io/api/v1/crates/clap/4.6.10), [tracing 0.1.45 metadata](https://crates.io/api/v1/crates/tracing/0.1.45), and [tracing-subscriber 0.3.24 metadata](https://crates.io/api/v1/crates/tracing-subscriber/0.3.24). MEDIUM.
- [ACP Rust SDK 5.10.0 release](https://github.com/agentclientprotocol/rust-sdk/releases/tag/v5.10.0), [5.10.0 registry metadata](https://crates.io/api/v1/crates/agent-client-protocol/5.10.0), [SDK Cargo features](https://agentclientprotocol.github.io/rust-sdk/features.html), and [ACP v2 Preview announcement](https://agentclientprotocol.com/announcements/acp-v2-preview) — stable v1, Preview v2, feature-gated SDK API, process/stdio distinction and release. MEDIUM.
- [Rig 0.47.2 metadata](https://crates.io/api/v1/crates/rig/0.47.2), [Rig provider integrations](https://rig.rs/docs/integrations/model_providers), and [Rig provider-specific options](https://rig.rs/docs/concepts/provider_clients) — provider breadth and MSRV/license trade-off. MEDIUM.
- [keyring 4.2.0 metadata](https://crates.io/api/v1/crates/keyring/4.2.0) and [keyring feature documentation](https://docs.rs/crate/keyring/latest/features) — default native-store selection and Rust floor. MEDIUM.
- [oauth2 5.0.0 docs](https://docs.rs/oauth2/5.0.0/oauth2/), [oauth2 client features](https://docs.rs/crate/oauth2/5.0.0/features), [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252.html), and [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636.html) — PKCE, HTTP-client integration and native-app guidance. MEDIUM.
- [anyhow 1.0.105 metadata](https://crates.io/api/v1/crates/anyhow/1.0.105) and [thiserror 2.0.23 metadata](https://crates.io/api/v1/crates/thiserror/2.0.23) — error context and typed errors. MEDIUM.
- [directories 6.0.0 crate documentation](https://crates.io/crates/directories/6.0.0) — platform conventions and ProjectDirs. MEDIUM.
- [OpenTelemetry JSON file exporter specification](https://opentelemetry.io/docs/specs/otel/protocol/file-exporter/) and [sensitive-data guidance](https://opentelemetry.io/docs/security/handling-sensitive-data/) — JSON Lines format and collection/redaction responsibility. MEDIUM.
- [rusqlite 0.44.0 metadata](https://crates.io/api/v1/crates/rusqlite/0.44.0) — license and Rust 1.89 MSRV. MEDIUM.
- [Microsoft MXC repository](https://github.com/microsoft/mxc), [MXC 1.3.0 release](https://github.com/microsoft/mxc/releases/tag/v1.3.0), [MXC telemetry guidance](https://github.com/microsoft/mxc/blob/main/docs/telemetry.md), and [Microsoft Execution Containers overview](https://learn.microsoft.com/en-us/windows/apps/develop/mxc) — backend/platform and diagnostic-data caveats. MEDIUM.
- [Git worktree documentation](https://git-scm.com/docs/git-worktree) — linked worktree separation and shared repository internals. MEDIUM.
- [Microsoft Job Objects](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects) and [Tokio process Command](https://docs.rs/tokio/latest/tokio/process/struct.Command.html) — process supervision and platform caveats. MEDIUM.
- [The Rust Book: Cargo workspaces](https://doc.rust-lang.org/book/ch14-03-cargo-workspaces.html) — workspace use as packages grow. MEDIUM.
- Local project requirements: [.planning/PROJECT.md](../PROJECT.md), especially provider, sandbox, benchmark and research-paper decisions still open.

---
*Technology stack research for: Rust Adaptive Model Harness*
*Researched: 2026-12-23*
