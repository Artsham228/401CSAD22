# Copilot instructions

## Project workflow

This repository defines a VS Code Copilot build engineer for a cross-platform Rust `hello` project. Treat `.github/agents/build-engineer.agent.md` as the role and safety policy, `.github/skills/` as task-specific implementation guidance, and `.github/prompts/` as the user-facing workflows. For a full setup, `/init` runs these prompts in order: `/git-init` → `/create-project` → `/create-build` → `/create-actions` → `/check`. Stop on the first failure; report the step and cause. Do not report overall success unless `/check` explicitly returns `PASSED`.

The generated project is split across stages: `project_name=hello` informs the Rust scaffold in `src/`; `Cargo.toml` exposes package `hello` and library crate `hello_lib`; `ci.sh` and `ci.bat` build and test the project, then copy the executable to `dist/`. The workflow listens to `push` and `pull_request` on `develop` and `master`, runs a single matrix job on Ubuntu, Windows, and macOS with `fail-fast: false`, and uploads `dist/` under a runner-specific artifact name.

## Build and test

After the Cargo project has been scaffolded:

```sh
cargo build
cargo test
cargo test basic_addition
```

`cargo test basic_addition` filters the test run to the `basic_addition` integration test. For the release workflow, run `./ci.sh` on Linux/macOS or `ci.bat` on Windows; those scripts are responsible for `cargo build --release`, `cargo test --release`, and copying the platform executable into `dist/`. Keep `ci.yml` limited to invoking those scripts; do not put direct `cargo` or `rustc` commands in its `run` steps.

## Repository-specific conventions

- Keep repository documentation and agent/skill/prompt instructions in Ukrainian; maintain this Copilot instruction file in English. Keep file paths, command names, Rust identifiers, and Cargo package/crate names in English.
- The scaffold library exports `pub fn add(a: i32, b: i32) -> i32`; the binary uses `hello_lib::add` and prints `Hello, World!`.
- When editing skills, include the exact `## Вхід`, `## Вихід`, and `## Перевірки` headings required by `/check`.
- Follow the agent and relevant skill before editing. Inspect each target file first; preserve unrelated content, do not overwrite a conflicting file, and make reruns idempotent.
- Surface command failures and stop dependent steps rather than using success-shaped fallbacks. `/check` is read-only for project files; Cargo checks use `--locked`, with build artifacts limited to `target/`.
- Do not access or expose credentials, publish repository data, delete files, force-push, rewrite Git history, or change branch protection.
