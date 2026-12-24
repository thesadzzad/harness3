# Feature Landscape: Claude Code and OpenAI Codex

**Domain:** Rust cross-platform coding-agent harness with benchmark-gated strategy packages
**Researched:** 2026-12-24
**Confidence:** MEDIUM

## Scope and Evidence

This inventory maps current official Claude Code and OpenAI Codex documentation to the Harness Optimizer MVP. Product docs are evidence that a capability is documented, not evidence that it improves coding quality, that every surface supports it, or that two products behave identically. “Documented” below means described by current official docs; availability can still vary by client, account, configuration, OS, and release.

The capability references cover runtime, tool access and approvals, project context, extensibility, verification, safety, and workflows. Codex’s local CLI/IDE sandbox is documented as OS-enforced; Claude Code’s optional Bash sandbox is explicitly **not** a security boundary and does not cover all file tools, hooks, or MCP servers. Harness v1 should retain its narrower stated guarantee: disposable worktrees protect the active checkout, not the host from task processes.

The product differentiator is not parity with either assistant. It is an inspectable, versioned, model- and task-scoped strategy package whose activation is gated by matched benchmark evidence, then optionally shared through a server. Competitor documentation is not benchmark evidence for this product.

## Capability Matrix

| Capability | Claude Code (official docs) | OpenAI Codex (official docs) | Harness disposition | Complexity / dependencies |
|---|---|---|---|---|
| Runtime, streams, and sessions | Interactive CLI and IDE/desktop surfaces; non-interactive execution through the Agent SDK; locally saved, resumable sessions. Surface behavior differs. ([overview](https://code.claude.com/docs/en/overview), [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), [sessions](https://code.claude.com/docs/en/sessions)) | Local CLI/TUI supports interactive coding and scripted execution with codex exec; sessions can be resumed. Desktop and IDE are additional, distinct surfaces. ([CLI](https://developers.openai.com/codex/cli), [non-interactive mode](https://developers.openai.com/codex/non-interactive-mode)) | **MVP:** one responsive TUI run loop with streamed status, tool activity, errors, bounded output, and cancellation. Keep adapter capabilities explicit. Defer matching every surface and session UX. | **Medium.** Run lifecycle, adapter events, bounded channels, cancellation. |
| Tools and approval policy | Built-in read/edit/shell and other tools; allow/ask/deny rules and several permission modes. Auto mode is documented when available to a session. ([permissions](https://code.claude.com/docs/en/permissions), [permission modes](https://code.claude.com/docs/en/permission-modes)) | CLI/IDE separate approval policy from sandbox capability; local defaults include workspace-scoped writes and network off, subject to trust/configuration and OS support. ([approvals and security](https://developers.openai.com/codex/agent-approvals-security)) | **MVP:** only benchmark-required coding tools, one auditable policy gateway, clear approval states, and honest unsupported-capability reporting. Do not port broad bypass modes or treat prompts as enforcement. | **High.** Tool schema validation, policy, workspace/process boundary, UI approval flow. |
| Project context and reusable instructions | CLAUDE.md, settings/rules, auto-memory, skills, and subagents provide different scopes and loading behavior. ([memory](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills), [subagents](https://code.claude.com/docs/en/sub-agents)) | Layered AGENTS.md instructions, configuration, skills with progressive disclosure, and custom local agents. ([AGENTS.md](https://developers.openai.com/codex/agent-configuration/agents-md), [skills](https://developers.openai.com/codex/skills), [customization](https://developers.openai.com/codex/customization/overview)) | **MVP:** support a small project-instruction surface and inject a frozen, inspectable strategy version per run. Keep strategy data separate from user instructions. Defer automatic memory and agent-role catalogs until benchmark value is shown. | **Medium.** Run config, context assembly, strategy snapshot and trace identity. |
| Extensions and integration | Skills, MCP, lifecycle hooks, plugins, and subagents are documented extension paths. ([extend overview](https://code.claude.com/docs/en/features-overview), [MCP](https://code.claude.com/docs/en/mcp), [hooks](https://code.claude.com/docs/en/hooks), [plugins](https://code.claude.com/docs/en/plugins)) | Local clients document MCP, skills, hooks, plugins, and custom subagents. Plugin support differs by surface: the IDE extension does not support plugins; Codex CLI and the desktop app do. Hook definitions also have trust and execution limits. ([MCP](https://developers.openai.com/codex/extend/mcp), [hooks](https://developers.openai.com/codex/hooks), [plugins](https://developers.openai.com/codex/plugins), [subagents](https://developers.openai.com/codex/multi-agent)) | **Defer broad third-party extensibility.** Keep an internal adapter/tool seam only. Add a specific MCP/plugin integration only for a validated coding workflow and after its trust policy is defined. | **High** for a marketplace; requires provenance, permissions, auth, compatibility, and execution policy. |
| Verification and review | Agent workflows can invoke project commands and inspect changes; configured checks remain project-specific. ([common workflows](https://code.claude.com/docs/en/common-workflows)) | CLI docs describe a dedicated review workflow for uncommitted changes, commits, or a base branch; it reports findings without modifying the working tree. ([CLI](https://developers.openai.com/codex/cli), [code review](https://learn.chatgpt.com/docs/code-review?surface=cli)) | **MVP:** show the final diff and run only configured checks; report command, exit status, and output separately from the agent’s completion claim. No automatic commit, push, or merge. | **Medium.** Workspace lifecycle, diff collection, configured verifier, run report. |
| Workspace and execution safety | Git worktrees isolate checkouts. Optional Bash sandboxing limits selected shell processes, but Claude’s docs explicitly say it is not a security boundary; built-in file tools, hooks, and MCP can run outside it. ([worktrees](https://code.claude.com/docs/en/worktrees), [sandboxing](https://code.claude.com/docs/en/sandboxing)) | Local CLI/IDE uses OS-level sandbox mechanisms; default policies commonly restrict writes to the workspace and leave command networking off. Sandbox and approvals are separate, configurable controls, and behavior varies by OS and surface. ([approvals and security](https://developers.openai.com/codex/agent-approvals-security), [worktrees](https://developers.openai.com/codex/environments/git-worktrees)) | **MVP:** disposable worktree, preserve pre-existing changes, show actual enforcement status, and disclose that this is not host containment. An OS sandbox is a separate threat-model decision, not an implied worktree feature. | **High.** Git/workspace setup, path checks, process-tree cleanup; stronger containment needs per-OS enforcement and adversarial tests. |
| Background, parallel, and scheduled workflows | Sessions, worktrees, and subagents support continuation and delegated work. The CLI/SDK also enables programmatic runs. ([sessions](https://code.claude.com/docs/en/sessions), [worktrees](https://code.claude.com/docs/en/worktrees), [subagents](https://code.claude.com/docs/en/sub-agents)) | Current local Codex releases document subagents; worktrees are a desktop workflow; scheduled tasks are managed in the desktop app or web, not the CLI/IDE. ([subagents](https://developers.openai.com/codex/multi-agent), [worktrees](https://developers.openai.com/codex/environments/git-worktrees), [scheduled tasks](https://developers.openai.com/codex/automations)) | **Defer** background scheduling, multi-agent delegation, and remote execution. They add concurrency, isolation, cost attribution, and benchmark confounders before a single run is reliable. | **High.** Requires stable single-run lifecycle, workspaces, budgets, and attribution first. |

### Release and Surface Notes

- The cited pages describe currently documented product behavior; they do not establish that every capability is enabled for every account or installation.
- Codex’s current local documentation says subagent workflows are enabled by default. This is a shipped capability reference, not an MVP requirement.
- The Codex plugin documentation marks **Sign in with ChatGPT** for supported partner integrations as a beta rollout. This is distinct from the documented local MCP/plugin mechanisms and is not a reason to build that auth path.
- Claude’s permission docs qualify Auto mode by session availability. Do not make it a required integration or conflate a policy classifier with OS sandbox enforcement.
- Codex desktop scheduled tasks/worktrees, Codex CLI/IDE behavior, Claude desktop/IDE/CLI behavior, and hosted/cloud modes have different boundaries. Avoid parity language unless a specific, tested capability contract warrants it.

## Table Stakes for This Product

| Feature | Why expected | MVP |
|---|---|---|
| Start a coding task in a selected repository through a named supported connection | A coding harness must execute a bounded, reviewable task path; provider setup and failures must be visible. | Yes; choose an explicit initial ACP/direct-API/OAuth matrix. |
| Stream run state, tool activity, errors, and cancellation | Developers need to know whether the run is active, blocked, or failed. | Yes; normalize common events but preserve adapter-specific and unknown fields. |
| Protect the active checkout and expose risk policy | Automatic edits need a clean task workspace and a clear statement of what is and is not contained. | Yes; worktree first, no host-containment claim. |
| Inspect changes and verify with configured commands | Completion should be judged from the diff and check results, not solely from model text. | Yes; checks and outcomes are explicit and repeatable. |
| Local run records and honest metrics | Debugging and strategy evaluation need reproducible identities and measurements. | Yes; metadata-first traces, provider-reported usage only, and local-by-default content. |
| Context instructions and a stable run configuration | The task and harness need repeatable project guidance. | Yes; small instruction surface plus frozen run/strategy identity. |

## Differentiators

| Feature | Value | Complexity | Stage and notes |
|---|---|---|---|
| Versioned model/task-scoped strategy packages | Reuse a measured harness-level tool-use strategy without changing model weights or copying a full agent product. | High | **MVP after schema and benchmark gates.** Strategy inputs must be inspectable and compatible with the chosen backend/tool surface. |
| Matched baseline-versus-guided evaluation | Tests whether guidance changes task success, token use, and elapsed time rather than relying on a plausible prompt or anecdote. | High | **MVP.** Use the same runner, task/model/configuration, fresh workspace, verifier, and budget; report each metric separately and mark unavailable usage as unknown. |
| Publish/fetch packages through a strategy server | Makes validated strategies reusable while leaving user source, credentials, provider sessions, and full traces local. This is a product-specific distribution goal, not established feature parity with Claude Code or Codex. | High | **MVP, after local package evaluation.** Publish only user-approved, versioned packages and required provenance/aggregate evidence; check digest/signature, compatibility, schema, and declared license before opt-in application. Unknown rights or incompatible packages should be rejected. |

Research on Google Research harness2 and Microsoft AutoSaddler offers ideas about bounded harness changes, trace-grounded candidates, provenance, and matched evaluation. Their reported results are specific to their papers, benchmarks, and settings; they are not proof that Harness Optimizer will improve outcomes. The Hugging Face Harness Adapter is a different mechanism—per-model LoRA weight adapters—which is outside this project’s no-weight-update boundary. None of these sources defines a canonical shareable strategy-package protocol, so package semantics and trust rules are this project’s design work.

## Anti-Features

| Do not build for MVP | Why | Do instead |
|---|---|---|
| Full Claude Code/Codex surface parity | Their feature breadth spans multiple clients, execution models, and product services; copying it would dilute the benchmark hypothesis. | Implement the smallest local coding path and only retain features tied to a requirement or measured need. |
| Default unrestricted/bypass execution or “worktree = sandbox” messaging | Approval policy and a separate checkout do not by themselves contain processes or prevent host/network access. | State the actual boundary; require explicit policy and fail closed if a future promised sandbox cannot initialize. |
| Arbitrary plugin/MCP marketplace, multi-agent swarms, browser control, or general automation | Expands tool trust, auth, concurrency, and verification scope before the core run is validated. | Narrow built-in coding tools; add a concrete integration only when supported by a user case and threat review. |
| Automatic import or immediate activation of community strategies | A signed or well-formed package can still be unsafe, incompatible, overfit, or misleading. | Verify origin/integrity and metadata, require explicit opt-in, and gate activation on the project’s own evaluation. |
| Default upload of traces or credentials to the strategy server | Traces can contain proprietary source and secrets; they are not needed to distribute a declarative strategy bundle. | Keep full traces local; never publish credential values; publish only the package and minimal, user-approved evidence. |
| Treating competitor documentation or published paper results as our benchmark | Different models, harnesses, tasks, and protocols make such comparisons non-equivalent. | Use a same-harness no-guidance baseline and separately label any external comparisons. |
| Model-weight updates or opaque online learning | Violates the project’s harness-level learning boundary and makes strategy effects hard to inspect. | Keep v1 adaptation in versioned, reviewable harness-level packages. |

## Feature Dependencies

- Named adapter plus run lifecycle/event contract → streamed TUI, cancellation, and capability reporting.
- Workspace manager plus tool gateway/policy → automatic coding run → diff review and configured verification.
- Minimal local trace/manifest plus provider usage and task identity → repeatable no-guidance baseline.
- Matched benchmark and evaluator → candidate strategy assessment → explicit promotion/revert.
- Versioned package schema, provenance/license checks, digest/signature verification, and compatibility rules → opt-in server publish/fetch.
- User-supplied learning papers → selection of the V1 learning method; do not infer an algorithm from competitor features or benchmark marketing.

## MVP Recommendation

1. **Runtime foundation:** a single TUI run lifecycle, one bounded set of adapters, common event/capability reporting, and cancellation.
2. **Safe reviewable coding slice:** disposable worktree, centralized tool/approval policy, diff export, configured checks, and the explicitly limited workspace safety statement.
3. **Evidence before adaptation:** local metadata-first traces and a matched no-guidance baseline; pin task/model/config/verifier and report success, tokens, and time independently.
4. **Strategy and distribution:** after the learning-paper and evaluation gates, add one inspectable strategy format and validated candidate path; publish/fetch only compatible, provenance-bearing packages, with traces and credentials remaining local.
5. **Defer:** broad MCP/plugin support, custom agent catalogs, parallel delegation, scheduled/remote execution, and extra UI surfaces.

## Sources

### Official competitor documentation
- Claude Code: [overview](https://code.claude.com/docs/en/overview), [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), [sessions](https://code.claude.com/docs/en/sessions), [permissions](https://code.claude.com/docs/en/permissions), [permission modes](https://code.claude.com/docs/en/permission-modes), [sandboxing](https://code.claude.com/docs/en/sandboxing), [memory](https://code.claude.com/docs/en/memory), [skills](https://code.claude.com/docs/en/skills), [subagents](https://code.claude.com/docs/en/sub-agents), [hooks](https://code.claude.com/docs/en/hooks), [MCP](https://code.claude.com/docs/en/mcp), [plugins](https://code.claude.com/docs/en/plugins), [worktrees](https://code.claude.com/docs/en/worktrees), [common workflows](https://code.claude.com/docs/en/common-workflows).
- OpenAI Codex: [CLI](https://developers.openai.com/codex/cli), [non-interactive mode](https://developers.openai.com/codex/non-interactive-mode), [approvals and security](https://developers.openai.com/codex/agent-approvals-security), [AGENTS.md](https://developers.openai.com/codex/agent-configuration/agents-md), [customization](https://developers.openai.com/codex/customization/overview), [skills](https://developers.openai.com/codex/skills), [MCP](https://developers.openai.com/codex/extend/mcp), [hooks](https://developers.openai.com/codex/hooks), [plugins](https://developers.openai.com/codex/plugins), [subagents](https://developers.openai.com/codex/multi-agent), [worktrees](https://developers.openai.com/codex/environments/git-worktrees), [scheduled tasks](https://developers.openai.com/codex/automations), [code review](https://learn.chatgpt.com/docs/code-review?surface=cli).

### Strategy and distribution research
- Google Research, [harness2 repository](https://github.com/google-research/harness2) and [paper](https://arxiv.org/abs/2610.14224) — bounded, iterative harness improvement and evaluation; reported outcomes are scoped to the paper’s named tasks/setups.
- Microsoft, [AutoSaddler repository](https://github.com/microsoft/AutoSaddler), [v2 architecture](https://github.com/microsoft/AutoSaddler/blob/main/docs/v2-architecture.md), and [paper](https://arxiv.org/abs/2608.23041) — provenance and gated candidate evaluation; claims are scoped to the cited experiments.
- Hugging Face, [Harness Adapters](https://huggingface.co/blog/harness-hub/harness-adapters) — LoRA adapter distribution and evaluation reports, not a harness-level strategy package protocol.
- Supply-chain and license metadata references: [SLSA artifact verification](https://slsa.dev/spec/v1.2/verifying-artifacts), [Sigstore verification](https://docs.sigstore.dev/cosign/verifying/verify), and [SPDX overview](https://spdx.dev/learn/overview/) — digest/signature checks support origin and integrity; declared license metadata still requires review and does not prove redistribution rights.
- Local source of product scope: [.planning/PROJECT.md](../PROJECT.md).

---
*Feature research for: Rust Adaptive Model Harness*
*Researched: 2026-12-24*