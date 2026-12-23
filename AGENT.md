# Agent Instructions

## Working in this repository

- Inspect nearby files and existing conventions before making changes.
- Keep changes focused on the requested task; avoid unrelated refactors and formatting churn.
- Prefer small, readable changes over abstractions that are not yet needed.
- Add or update tests when behavior changes, and run the repository-defined checks relevant to the change.
- Do not claim a check passed unless you actually ran it.

## Codebase cleanliness

- Reuse and improve existing modules before adding new files, parallel implementations, or dependencies.
- Keep each file and function focused; split code only when it improves clarity or matches established project structure.
- Remove obsolete code and temporary artifacts created by your task, but do not delete unfamiliar files or user work.
- Do not commit build output, caches, local settings, logs, or scratch files; use `.gitignore` for machine-local artifacts.
- Keep generated files out of changes unless the project explicitly tracks them; update their source of truth instead.
- Keep comments and documentation accurate; remove stale guidance when changing the behavior it describes.
- Avoid placeholder code, unexplained TODOs, commented-out code, and duplicate documentation.
- Follow the repository's formatter, lint, naming, and test conventions; do not introduce broad formatting-only diffs.
- Add dependencies only when existing project tools cannot reasonably meet the need, and keep dependency changes minimal.
- Before finishing, review the changed-file list and diff for accidental files, redundant code, secrets, and unrelated edits.

## Git hygiene

- Before starting work, inspect `git status` and fetch the latest remote refs (for example, `git fetch --prune`). Preserve any existing user changes.
- Create a short-lived branch for each task, based on the up-to-date project base branch. Use names such as `feat/<topic>`, `fix/<topic>`, `docs/<topic>`, or `chore/<topic>`.
- Keep changes and commits focused: make at least one commit for each completed task, and split unrelated changes into separate commits.
- Use clear Conventional Commit subjects, such as `feat: add account settings`, `fix: handle empty input`, or `docs: clarify setup`.
- Before committing, run the relevant project checks and review `git diff` for unintended changes.
- Stage only intended files; inspect `git diff --cached` before committing.
- Push task branches for review; do not push directly to `main` unless the user explicitly requests it.
- Do not commit secrets, local environment files, dependency caches, build output, or machine-specific AI-tool state.
- Track generated files only when they are intentionally part of the project's source of truth.
- Avoid unrelated binary files and whitespace-only changes.
- After the task is complete and verified, push its branch to the remote. If pushing is blocked by missing credentials or remote setup, report that clearly.
- Do not rewrite shared history or force-push unless explicitly requested. Do not merge a branch unless asked.

## Local tooling

- Local IDE and AI-assistant configuration is ignored by `.gitignore`.
- Keep shared project guidance in the repository root, not in ignored local tool folders.
