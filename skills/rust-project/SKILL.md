---
name: rust-project
description: Sets up and hardens Rust crates and workspaces with Cargo, rustfmt, Clippy, cargo-nextest, cargo-deny, a pinned toolchain, strict lints, a Makefile and CI. Use when creating a Rust CLI, library, service or native core (Tauri, Electron, agent), when adding linting, tests, dependency checks or CI to an existing crate, when reviewing Rust written by an AI agent, or when the project-scaffold orchestrator selects Rust.
---

# Rust Project

## When to use

- A new Rust crate or workspace: CLI, library, background agent, HTTP service.
- The native core of a desktop app.
- An existing crate that lacks lints, dependency checks, or a single command that runs every check.

## Stack

| Tool | Purpose | Equivalent |
|------|---------|------------|
| rustup + `rust-toolchain.toml` | Pinned Rust version | `uv python` |
| Cargo | Packages, build, scripts | uv / bun |
| rustfmt | Formatting | ruff format / Biome |
| Clippy | Linting | ruff check / Biome |
| cargo-nextest | Test runner. Does **not** run doctests: `cargo test --doc` does | pytest / bun test |
| cargo-deny | Vulnerabilities, licenses, banned and unknown sources | pip-audit |

Add only when there is a use for it:

| Tool | When |
|------|------|
| proptest | Parsers, permission rules, anything with a wide input space |
| insta | Output that is long to assert by hand (snapshots) |
| bacon | Re-running checks on save, on the developer's machine |

## Directory layout

```
PROJECT_ROOT/            # or the crate's folder inside a larger repo
├── Cargo.toml           # package + [lints]
├── Cargo.lock           # committed
├── rust-toolchain.toml  # exact version
├── clippy.toml
├── deny.toml
├── Makefile
├── src/
└── tests/               # integration tests; unit tests live beside the code
```

## Workflow

1. **Look at what exists.** In an existing crate add only what is missing, and keep its choices.
2. **Pin the toolchain** to the current stable release, checked at the time, not remembered.
3. **Add** the lints, `clippy.toml` and `deny.toml` from [reference.md](reference.md).
4. **Add** the Makefile targets below. Apply **makefile-operations** for naming.
5. **Add** CI through **github-actions**, calling only `make` targets.
6. **Write** the rule in the repo's `AGENTS.md`: work on this crate is finished when `make check` passes.
7. **Run** `make check` and report its real output.

On an existing crate the strict lints can surface a lot of old findings. Count them first and show
the user the number. Do not mix a large cleanup into a feature branch.

## Makefile targets

Bare verbs in the crate's own Makefile; a parent only forwards (`lint-core: $(MAKE) -C core lint`).

| Target | Runs |
|--------|------|
| `build` | `cargo build --locked` |
| `format` | `cargo fmt` |
| `lint` | format check + Clippy with warnings as errors |
| `lint-fix` | Clippy's automatic fixes |
| `test` | nextest. Filter with `TEST=` |
| `test-doc` | doctests, for crates with a library target |
| `audit` | cargo-deny |
| `check` | `lint` + `test` + `audit`: the one command for people, agents and CI |

`--locked` makes a stale `Cargo.lock` fail instead of being rewritten silently.

## Rules for code written by an agent

Compiling proves memory and type safety. It does not prove that the logic, the permissions or the
input validation are right, so those need tests.

1. **No `unsafe`.** Forbid it by lint. A crate that calls native APIs cannot use `forbid`: use `deny`,
   allow it only in the module that needs it, and write a `// SAFETY:` comment on each block.
2. **No `unwrap` or `expect` in production code.** They panic. Return errors: `thiserror` in
   libraries, `anyhow` in applications. Both are fine in tests.
3. **Never silence a lint without a written reason.** Prefer `#[expect(lint, reason = "…")]` to
   `#[allow]`: it warns once the exception is no longer needed.
4. **Check every new dependency before adding it.** That it exists, that it is the intended crate and
   not a similar name, that it is maintained, and that the standard library does not already cover it.
   Build scripts and procedural macros run code on the machine at compile time.
5. **Question `clone()` and `Arc<Mutex<_>>`** added only to satisfy the borrow checker. They often
   mean the ownership of the data was not decided.
6. **Small steps:** write the test, implement, run `make check`, review the diff.

## Agent must NOT do without asking

- Install global tools (`cargo install`, `brew install`) or change the default toolchain
- `cargo publish`
- Loosen a lint, or add an ignore to `deny.toml`, to make a check pass

## Integration with sibling skills

| Skill | When |
|-------|------|
| makefile-operations | Target naming, aggregates, parent forwards |
| github-actions | The workflow that calls `make check` |
| env-secrets | `.envrc` and the canonical `.gitignore` (`target/`) |
| ci-cd | Caching, own runners, slow builds |
| dockerization-template | Postgres for a service. It has no Rust image template: the crate runs on the host |

## Additional resources

- Config files, Makefile and CI job: [reference.md](reference.md)
