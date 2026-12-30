# Rust reference templates

Replace `PROJECT_SLUG`, and `RUST_VERSION` with the current stable release (`rustup check` shows it).

## rust-toolchain.toml

```toml
[toolchain]
channel = "RUST_VERSION"
profile = "minimal"
components = ["rustfmt", "clippy"]
```

## Cargo.toml

```toml
[package]
name = "PROJECT_SLUG"
version = "0.1.0"
edition = "2024"
publish = false

[dependencies]

[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
unwrap_used = "deny"
expect_used = "deny"
dbg_macro = "deny"
todo = "deny"
allow_attributes_without_reason = "deny"
```

In a workspace, put the lints once under `[workspace.lints.rust]` and `[workspace.lints.clippy]`, and
in every member:

```toml
[lints]
workspace = true
```

A member without those two lines gets no lints, and nothing warns about it.

### Crates that need `unsafe`

```toml
[lints.rust]
unsafe_code = "deny"
unsafe_op_in_unsafe_fn = "deny"

[lints.clippy]
undocumented_unsafe_blocks = "deny"
```

At the top of the one module that needs it:

```rust
#![expect(unsafe_code, reason = "calls the native window API")]
```

## clippy.toml

```toml
allow-unwrap-in-tests = true
allow-expect-in-tests = true
```

These cover `#[test]` functions and `#[cfg(test)]` modules. A helper function in `tests/` is outside
both, so it needs its own `#[expect]` with a reason.

## deny.toml

```toml
[graph]
all-features = true

[advisories]
ignore = []

[licenses]
# Extend after reading what `make audit` reports, not in advance.
allow = ["MIT", "Apache-2.0", "Unicode-3.0"]

[licenses.private]
ignore = true

[bans]
multiple-versions = "warn"
wildcards = "deny"
allow-wildcard-paths = true

[sources]
unknown-registry = "deny"
unknown-git = "deny"
```

An ignored advisory carries its reason: `{ id = "RUSTSEC-…", reason = "…" }`.

## Makefile (the crate's own)

```makefile
# ----------------------------- Build ----------------------------- #
.PHONY: build

build:
	@echo ":: build: PROJECT_SLUG"
	cargo build --locked

# ----------------------------- Package Management ----------------------------- #
.PHONY: cargo-add cargo-update cargo-remove

# Usage:
#   make cargo-add PKG=serde
#   make cargo-update            # update all
#   make cargo-update PKG=serde  # update one
#   make cargo-remove PKG=serde
cargo-add:
	cargo add $(PKG)

cargo-update:
	cargo update $(PKG)

cargo-remove:
	cargo remove $(PKG)

# ----------------------------- Code Formatting ----------------------------- #
.PHONY: format lint-fix lint

format:
	@echo ":: format: PROJECT_SLUG"
	cargo fmt --all

lint-fix:
	@echo ":: lint-fix: PROJECT_SLUG"
	cargo clippy --locked --workspace --all-targets --all-features --fix --allow-dirty

lint:
	@echo ":: lint: PROJECT_SLUG"
	cargo fmt --all --check
	cargo clippy --locked --workspace --all-targets --all-features -- -D warnings

# ----------------------------- Testing ----------------------------- #
.PHONY: test test-doc audit check

# Usage:
#   make test
#   make test TEST=name_of_the_test
test:
	@echo ":: test: PROJECT_SLUG"
	cargo nextest run --locked --workspace --all-features $(TEST)

# Only for crates with a library target: cargo fails when there is none.
test-doc:
	@echo ":: test-doc: PROJECT_SLUG"
	cargo test --locked --workspace --all-features --doc

audit:
	@echo ":: audit: PROJECT_SLUG"
	cargo deny check

check: lint test audit
```

Add `test-doc` to `check` when the crate has a library target. Drop `--all-features` (and
`all-features` in `deny.toml`) if the crate has features that exclude each other.

nextest exits with an error when there are no tests at all. That is intended: a crate with no tests
should not report a passing suite.

A long-running service adds `up`, `down`, `restart`, `status` and `logs`: see **Host Processes** in
**makefile-operations**.

### Parent Makefile

```makefile
lint-core:
	$(MAKE) -C core lint
```

## CI job

`rustup toolchain install` is runner setup, so it stays raw in the YAML. Every check goes through `make`.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  rust:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # Runner setup: reads the version from rust-toolchain.toml.
      - name: Install the pinned toolchain
        run: rustup toolchain install

      - name: Cache
        uses: Swatinem/rust-cache@v2

      - name: Install nextest and cargo-deny
        uses: taiki-e/install-action@v2
        with:
          tool: cargo-nextest,cargo-deny

      - name: Check
        run: make check
```

- Pin the third-party actions to a commit SHA where the repo's policy asks for it.
- Code behind `#[cfg(target_os = "…")]` is only compiled on that system. If the crate has any, run
  `lint` and `test` on macOS and Windows runners too; `audit` once is enough.
- New advisories appear without any change in the repo. A scheduled run of `make audit` finds them.

## Local tools

The developer installs them once. On macOS:

```bash
brew install cargo-nextest cargo-deny
```

## AGENTS.md lines

```markdown
- Work on this crate is finished when `make check` passes. Report its real output.
- Do not silence a lint, loosen `deny.toml` or add a dependency without saying why.
```
