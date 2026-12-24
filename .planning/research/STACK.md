# Technology Stack

**Project:** Harness Optimizer MVP
**Researched:** 2026-12-24
**Scope:** Rust TUI foundation and a phase-gated Rust GUI option

## Recommendation

Build the v1 interface with **Ratatui 0.30.2 + Crossterm 0.29.0**. Ratatui is the maintained Rust widget/layout/rendering toolkit; Crossterm supplies cross-platform terminal input and control. Both have permissive MIT licenses, and Ratatui 0.30.2 uses Crossterm 0.29 by default. Start from Ratatui’s official app template rather than inventing terminal setup, drawing, and event-loop plumbing.

Keep task execution and run state independent of Ratatui: expose only the small command/event boundary the MVP needs, and let the TUI render it. That gives the project a straightforward later GUI path without trying to share terminal widgets with a desktop toolkit.

**Codex CLI is a real reusable Rust app baseline.** The official OpenAI repository contains a Rust CLI and full-screen Ratatui TUI; it is not merely a UI crate. It is the strongest executable starting point surveyed and its Apache-2.0 license permits reuse subject to its terms. However, `codex-tui` is deeply tied to many `codex-*` workspace crates, so it is not a neutral drop-in UI library. For this ACP-plus-direct-provider harness, use Codex as a high-value implementation/UX reference, not as the default fork or dependency. Reconsider a fork only if a focused integration spike shows its backend and internal workspace are worth inheriting.

## Recommended Stack

### Core Framework

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Ratatui | 0.30.2 (published 2026-06-19) | TUI rendering, layouts, widgets, styling | MIT; active project, good examples/templates, composable widgets, and flexible app-owned presentation. Its default backend matches the recommended Crossterm version. |
| Crossterm | 0.29.0 (released 2025-04-05) | Terminal events, input, raw mode, alternate screen, terminal operations | MIT; supports Unix and Windows terminals and supplies the event stream and lifecycle functions an interactive app needs. Used by Ratatui’s default backend. |

These are toolkits, **not** a coding agent, provider layer, prompt composer, or approval/worktree workflow. Ratatui styling is code-driven (`Style`, colors, modifiers, widget composition); it does not supply a CSS-like theme engine or user settings UI. A small app-owned palette/config can restyle the interface. Add Ratatui’s optional `serde` feature only if serializing its style types is actually useful; a simple project-owned theme config may be smaller.

### Application Baseline Candidates (separate from UI libraries)

| Candidate | What it is / license / current status | Customization and platforms | Integration cost and recommendation |
|-----------|---------------------------------------|-----------------------------|-------------------------------------|
| **OpenAI Codex CLI** | Full Rust coding-agent CLI with `codex-rs/cli` and `codex-rs/tui`; the TUI crate contains both a library and binary and depends on Ratatui. Repository license: **Apache-2.0**. Official latest release verified: `rust-v0.180.0`, 2026-12-23. | Official CLI docs list macOS, Windows, and Linux. Its TUI supports a theme picker, custom `.tmTheme` files, and configurable conversation width. Strongest maturity and feature head start among the Rust executable candidates. | **Best existing Rust coding-agent app to study or conditionally fork**, but not a plug-in UI toolkit: its TUI imports a large set of OpenAI/Codex-specific workspace crates (API, app-server, model, auth, sandbox, history, and more). High integration and upstream-tracking cost for an ACP-first, multi-provider harness. Apache-2.0 permits reuse; preserve the license and required notices, include any upstream NOTICE if present, add prominent modified-file notices, and audit dependency licenses separately. |
| **AAIF Goose** | Maintained Rust agent/CLI and reusable `oi-kit` Rust runtime. Repository license: **Apache-2.0**. Official latest release verified: `v1.64.0`, 2026-12-17. The oi-kit docs explicitly describe the runtime as alpha. | Goose supports macOS, Windows, and Linux. Its Rust CLI is an agent application, but the current `goose acp` path is an agent backend for a client-owned interface; the `goose-cli` manifest uses Crossterm and line-input tooling, not Ratatui. Its April 2026 architecture post announced a TypeScript TUI over ACP and a plan to retire the old Rust CLI; the repository now marks its experimental ACP TUI deprecated. Recheck upstream before betting on its UI. | Useful as an ACP/backend reference or test agent, not the reusable Rust TUI shell. Reusing oi-kit would also mean adopting an alpha runtime and its agent/provider model, which overlaps this harness’s own core. |
| **OpenCode / pi** | OpenCode is a Bun/TypeScript monorepo; Pi’s official CLI is a Node/TypeScript monorepo. Neither is a Rust application baseline. | UX/capability references whose interaction patterns can inform the MVP workflow inventory. | Do not copy their implementation as the Rust starting point; use the Rust candidates and libraries above. |

### UI Libraries and Later GUI

| Technology | Verified version / license | Role, customization, and support | Decision |
|------------|----------------------------|----------------------------------|----------|
| **Ratatui** | 0.30.2; **MIT** | TUI toolkit. Style, color, and layout are fully app-controlled; supports multiple backends, with Crossterm the default. Official templates and examples reduce setup work. | **Use for v1.** |
| **Crossterm** | 0.29.0; **MIT** | Terminal backend/input library, not a widget system. Raw mode, event input, cursor/screen control and terminal size; Unix and Windows terminals. | **Use for v1** with Ratatui’s matching default backend. Validate actual terminal behavior on all three target OSes. |
| **egui + eframe** | 0.38.1; **MIT OR Apache-2.0** (published 2026-12-15) | egui is the widget library; eframe is its app framework. Native Linux/macOS/Windows and web builds. Colors, spacing, fonts and visuals are customizable through the egui context. The newer widget-theme plugin is experimental; native Linux builds have system-library requirements. | **Preferred GUI candidate after the TUI is validated.** Keep it out of v1. Reuse the Rust application core and event model, not Ratatui widgets. Pin/evaluate a release when the GUI phase is approved because the project remains on 0.x. |
| **Iced** | 0.14.0; **MIT** (released 2025-12-07) | Rust GUI library for Windows/macOS/Linux/web, with built-in and custom themes, async actions, and custom widgets. The official README still calls it experimental. | Viable later alternative, but not preferred over egui/eframe for this milestone. No v1 dependency. |

Do not assume that selecting egui now creates a GUI commitment. A later GUI can present the same run/session model, event stream, cancellation commands, review data, and verification results through a separate view layer. It cannot reuse Ratatui’s terminal layout/rendering code.

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `ratatui/templates` | N/A (template repository) | Initial app/event-loop scaffold | Use the official template when creating the TUI shell; `cargo-generate` is an optional developer-time scaffolding tool, not a runtime dependency. |
| `eframe` | 0.38.1, deferred | Desktop/web app shell for egui | Add only in a GUI phase after the TUI and UI-neutral core have been validated. |

Avoid adding a second terminal backend, a separate theme framework, an elaborate text-editor/widget crate, or GUI dependencies until the MVP has a concrete need that the selected stack cannot meet. Ratatui and Crossterm are enough to begin the required streamed status/tool activity, cancellation, and review flow; richer composer behavior can be added after user validation.

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Executable Rust agent baseline | Ratatui/Crossterm shell with Codex as the primary source reference | Fork Codex CLI | Codex is genuinely reusable source, but its TUI is coupled to a substantial OpenAI-specific workspace. A fork is permitted but adds provider, architecture, and upstream maintenance obligations that conflict with a neutral ACP-plus-provider harness unless a spike proves otherwise. |
| Rust agent runtime reference | Existing project core; Goose as an optional ACP backend/reference | Adopt Goose/oi-kit | Goose is a full Rust agent and supports ACP, but oi-kit is alpha, and Goose’s CLI/UI direction is changing. It is not a maintained Rust Ratatui TUI starter. |
| TUI toolkit | Ratatui | Direct Crossterm drawing or older `tui-rs` | Crossterm handles terminal mechanics but does not provide Ratatui’s widget/layout layer. Ratatui is the maintained continuation; starting on the older `tui-rs` line gives up that maintained path. |
| Terminal backend | Crossterm | Termion / Termwiz / Termina | Crossterm is Ratatui’s default and directly covers the required Windows/macOS/Linux workflow; no backend substitution is justified for v1. |
| Later Rust GUI | egui/eframe | Iced | Iced is capable and MIT-licensed, but upstream still labels it experimental and it is not needed before the TUI validates the shared core. |

## Installation

```bash
# v1 TUI only
cargo add ratatui@0.30.2 crossterm@0.29.0
```

No GUI package is needed for v1. Add `eframe` only after the GUI phase is authorized and the core/UI boundary has been demonstrated.

## Phase Ordering Implications

1. **UI foundation and vertical slice first:** create the Ratatui/Crossterm shell, a small UI-neutral run/event boundary, and a fake-backed run that streams status/tool activity, cancels, and exposes reviewable changes. Establish terminal restoration and Windows/macOS/Linux checks here.
2. **Provider and execution integration next:** connect ACP and direct-provider runs to the same UI event contract. Do not make screens depend on one provider’s native message types or on Codex internals.
3. **Optimizer and distribution after the run contract:** strategy candidates, evidence, compatibility, and package workflows should be core/domain features rendered by the TUI, not TUI-owned behavior.
4. **GUI only after TUI validation:** revisit egui/eframe after the MVP’s task workflow and shared state are stable. No parallel TUI+GUI delivery in v1.

## Sources

Official sources were checked on 2026-12-24. Confidence is **MEDIUM** per the research confidence seam; current release metadata and framework docs were cross-checked, but application architecture and upstream plans can change.

- [OpenAI Codex repository](https://github.com/openai/codex) and [Apache-2.0 license](https://github.com/openai/codex/blob/main/LICENSE) — Rust repository, license.
- [OpenCode repository](https://github.com/anomalyco/opencode), [current package manifest](https://raw.githubusercontent.com/anomalyco/opencode/dev/package.json), and [Pi repository](https://github.com/earendil-works/pi) — official non-Rust UX references.
- [Codex Rust workspace TUI manifest](https://github.com/openai/codex/blob/main/codex-rs/tui/Cargo.toml) and [CLI manifest](https://github.com/openai/codex/blob/main/codex-rs/cli/Cargo.toml) — verifies executable/library split and internal coupling.
- [Codex CLI releases](https://github.com/openai/codex/releases) — current release `rust-v0.180.0` and date.
- [Codex CLI docs](https://developers.openai.com/codex/cli), [CLI customization](https://developers.openai.com/codex/cli-customization), and [Windows support](https://developers.openai.com/codex/windows) — supported platforms and shipped TUI customization.
- [AAIF Goose repository](https://github.com/aaif-goose/goose), [Apache-2.0 license](https://github.com/aaif-goose/goose/blob/main/LICENSE), [CLI crate manifest](https://github.com/aaif-goose/goose/blob/main/crates/goose-cli/Cargo.toml), and [releases](https://github.com/aaif-goose/goose/releases) — code structure, license, and release status.
- [Goose oi-kit docs](https://goose-docs.ai/docs/oi-kit/) and [ACP app guide](https://goose-docs.ai/docs/oi-kit/acp/) — alpha runtime status and client/backend boundary.
- [Goose 2.0 architecture/TUI post](https://goose-docs.ai/blog/2026/04/08/goose-acp-and-new-tui) and [current deprecated TUI notice](https://github.com/aaif-goose/goose/blob/main/ui/text/README.md) — announced ACP/TUI direction and current source status.
- [Ratatui repository](https://github.com/ratatui/ratatui), [official templates](https://github.com/ratatui/templates), [installation/version guidance](https://ratatui.rs/installation/), [API docs](https://docs.rs/ratatui/latest/ratatui/), and [crates.io metadata](https://crates.io/crates/ratatui) — version, license, backend, platform and styling facts.
- [Crossterm repository](https://github.com/crossterm-rs/crossterm), [API docs](https://docs.rs/crossterm/latest/crossterm/), and [crates.io metadata](https://crates.io/crates/crossterm) — version, license, terminal operations and support.
- [egui repository](https://github.com/emilk/egui), [eframe docs](https://docs.rs/eframe/latest/eframe/), and [eframe crate metadata](https://crates.io/crates/eframe) — version, dual license, platforms, and styling.
- [Iced repository](https://github.com/iced-rs/iced), [Iced docs](https://docs.iced.rs/iced/), and [crates.io metadata](https://crates.io/crates/iced) — version, license, platforms, themes, and experimental status.
