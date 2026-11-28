---
name: setup-rust-deep-modules
description: Set up a Cargo workspace so each crate is a deep module, enforced by one `cargo xtask check` in hooks and CI.
disable-model-invocation: true
---

# Setup Rust Deep Modules

Make every crate in this workspace a **deep module**: a lot of behaviour behind a small interface. The compiler already keeps private modules private. This skill adds the rest (workspace lints, an `xtask` crate of checks, a template crate, docs, hook and CI wiring), then proves each check **bites**.

For the vocabulary (deep module, interface, seam, depth), call the Skill tool with "codebase-design" and use its language throughout.

## The shape this enforces

```
Cargo.toml              ← workspace: lints, layer table
rust-toolchain.toml     ← pinned stable
clippy.toml
.cargo/config.toml      ← `cargo xtask` alias
xtask/                  ← the checks (layer "tooling")
crates/
  README.md             ← the rules, for humans and agents
  <name>/
    Cargo.toml          ← [package.metadata.layer] name = "<layer>"
    INTERFACE.md        ← generated, committed: the crate's pub items
    src/lib.rs          ← entry point: `mod x;` + `pub use x::{A, b};`
    src/x.rs            ← private implementation
    tests/*.rs          ← tests, public API only
```

The rules, all run by `cargo xtask check`:

1. **Deep crates.** Implementation modules are private (`mod x;`). `lib.rs` re-exports the interface by name, or a few interface-only `pub mod`s hold it (for example `ports` for traits): several small entry points, not a barrel. A glob re-export (`pub use x::*`) fails `check-reexports`. `unreachable_pub` makes `pub` mean "part of the interface", so code shared inside a crate is `pub(crate)`.
2. **Tests in `tests/`**, against the public API. Test code under `src/` fails `check-unit-tests`.
3. **No module cycles, no orphan files** inside a crate: `check-modules`, built on [cargo-modules](https://github.com/regexident/cargo-modules).
4. **Layering between crates.** Each crate names its layer. The workspace's layer table lists which layers and which external crates each layer may depend on: `check-layers`. It reads normal and build dependencies, so tests may use any dev-dependency. Cargo itself forbids cycles between crates.
5. **Types banned per layer.** A layer's `disallowed-types` (for example `serde_json::Value` in a domain layer) reach Clippy through a `clippy.toml` that `cargo xtask clippy-config` generates in each of its crates; `check-clippy-config` fails when one is stale.
6. **A fresh interface page.** Each library commits `INTERFACE.md`, its `pub` items: `check-interface`, rewritten by `cargo xtask interface`.
7. **Rustdoc is the only comment, and only on the interface.** Under `src/`, a `//` or `/* */` comment fails `check-comments`. `missing_docs` requires rustdoc on every public item and a `//!` on every crate, each `tests/*.rs` included. `check-docs` fails rustdoc on any item that isn't `pub`.
8. **Names spelled out.** The rustc case lints are `forbid`, `min_ident_chars` rejects one-letter names, and `check-names` fails any word of a declared identifier that is on the workspace's `denied-abbreviations` list.
9. **No panics outside tests.** `unwrap_used`, `expect_used`, `panic`, `indexing_slicing`, `unreachable`, `todo` and `unimplemented` are denied. `clippy.toml` allows the first four inside `#[test]` functions and `#[cfg(test)]` modules, so a helper in `tests/` that needs them goes in a `#[cfg(test)] mod`.
10. **Exceptions carry a reason.** `allow_attributes` and `allow_attributes_without_reason` leave `#[expect(lint, reason = "...")]` as the only way to silence a lint.
11. **The rest of `[workspace.lints]`**: `unsafe_code` forbidden, Clippy's default groups denied, `pedantic` warned with a short named allow-list, all run by `clippy -D warnings`.

The layer table and the abbreviation list are the repo's configuration. The template ships stubs.

## Steps

**Merge** is the rule for every file this skill writes: when the repo already has the file, add the template's entries to it, keep everything already there, and tell the user what you added. Copy a template whole only when the file doesn't exist.

### 1. Detect the environment

Find, for each item, a path or "none":

- **Workspace**: the root `Cargo.toml` and its `[workspace]`. A single-package crate is a branch to stop on: ask the user whether to convert it into a workspace.
- **Crates root**: the folder the `members` globs point at, else `crates/`. Confirm with the user if the repo has a different obvious convention.
- **Existing config**: `[workspace.lints]`, `rust-toolchain.toml`, `clippy.toml`, `.cargo/config.toml`, `xtask/`.
- **Layers**: a doc that defines this repo's layers or which crates may depend on which (an ADR, an architecture doc).
- **Naming**: a coding-standards doc that lists abbreviations to avoid.
- **Hooks**: `lefthook.yml` (or `lefthook.yaml`, `.lefthook.yml`), another hook manager (`.husky/`, `.pre-commit-config.yaml`), or none.
- **CI**: the `.github/workflows/*.yml` that runs the repo's other checks, or none.
- **Formatters**: whatever formats YAML, Markdown or TOML here (Prettier, taplo, dprint).
- **Agent instructions**: `CLAUDE.md`, else `AGENTS.md`, else none.

**Done when:** every item above has a path or "none".

### 2. Install cargo-modules

Run `cargo install cargo-modules` if `cargo modules --version` fails.

**Done when:** `cargo modules --version` prints a version.

### 3. Configure the workspace

Merge these templates, all in [`templates/`](./templates/):

- [`workspace.Cargo.toml`](./templates/workspace.Cargo.toml) into the root `Cargo.toml`, comments included: they document the layer table and the lint allow-list.
- [`rust-toolchain.toml`](./templates/rust-toolchain.toml), with `STABLE_VERSION` set to the current stable release as `major.minor.patch` (`rustc +stable --version`).
- [`clippy.toml`](./templates/clippy.toml).
- [`cargo-config.toml`](./templates/cargo-config.toml) into `.cargo/config.toml`.

Fill the layer table from the layers doc, and `denied-abbreviations` from the naming doc. Where step 1 found none, keep the stub and tell the user to replace it. Then, in every existing member, set `edition.workspace = true`, add `[lints] workspace = true`, and add `[package.metadata.layer]` with its layer (`lib` from the stub when there's no layers doc).

Then ask the user whether to add `absolute_paths = "warn"` to `[workspace.lints.clippy]`. cargo-modules sees `use` declarations and signatures, not paths inside function bodies, so a cycle made only of `crate::a::f()` calls in bodies passes `check-modules`. That lint closes the gap by moving such paths into `use` declarations.

**Done when:** `cargo metadata --no-deps` succeeds, every member inherits the workspace lints and names a layer in the table, and the user has answered about `absolute_paths`.

### 4. Scaffold the xtask

Copy [`templates/xtask/`](./templates/xtask/) to `xtask/` at the workspace root, then run `cargo xtask clippy-config`.

**Done when:** `cargo xtask help` lists the tasks and `cargo xtask check-clippy-config` passes.

### 5. Scaffold the example crate

Copy [`templates/example/`](./templates/example/) to `<crates-root>/example/`. If the layer table has no `lib` layer, set the example's `[package.metadata.layer]` to the lowest layer in it. Then run `cargo xtask interface` to write its `INTERFACE.md`. Tell the user it is a starter template to copy or delete.

**Done when:** `cargo test -p example` passes and `<crates-root>/example/INTERFACE.md` lists `struct Greeting` and `fn greet` under `mod greeting (private)`.

### 6. Bring the existing crates in line

Run `cargo xtask check`. A workspace with code will fail. Fix the mechanical failures:

- `cargo fmt` and Clippy's suggested fixes.
- Visibility: `pub` → `pub(crate)` for items outside the interface.
- Exceptions: `#[allow(lint)]` → `#[expect(lint, reason = "...")]`, with the reason the code gives.
- Panics: `unwrap`, `expect` and indexing → `?`, `get` or a returned error.
- Plain comments and rustdoc on private items: fold what they say into a name or into the rustdoc of the public item they explain, else delete them.

A cycle through `lib.rs` usually means a module uses a type defined in `lib.rs`, which re-exports from that module. Move the type into its own module. Hand everything that changes behaviour or needs a decision to the user as a list, such as unit tests that reach into private code, a layer edge the table forbids, renaming a public item that uses a denied abbreviation, or a comment that carries information with no public item to hold it. Then run `cargo xtask interface`.

**Done when:** `cargo xtask check` passes, or every failure is either fixed or on the user's list with what it needs.

### 7. Wire it into hooks and CI

- **lefthook**: merge [`templates/lefthook.yml`](./templates/lefthook.yml) into the existing `pre-commit` hook. It holds only the fast checks; everything else runs in CI. With another hook manager, give the user those commands to add themselves. With none, the hook step ends here: tell the user, and leave hook tooling to them.
- **CI**: add the job in [`templates/ci-job.yml`](./templates/ci-job.yml) to the workflow that runs the repo's other checks. With no workflow at all, create `.github/workflows/ci.yml` from [`templates/ci.yml`](./templates/ci.yml).
- Run the repo's formatters on every file you touched.

**Done when:** the hook config runs the fast checks, the workflow runs `cargo xtask check`, both pass the repo's formatters, and `lefthook validate` passes where lefthook is installed.

### 8. Document the convention

Copy [`templates/crates.README.md`](./templates/crates.README.md) to `<crates-root>/README.md`, adjusting paths if the crates root isn't `crates/`. Then add this pointer to the agent-instructions file (create `AGENTS.md` if there is none):

```markdown
Crates are deep modules: read [crates/README.md](crates/README.md) before adding a crate, a dependency between crates, a test, or a `pub` item.
```

**Done when:** `<crates-root>/README.md` exists and the agent-instructions file carries the pointer.

### 9. Prove the rules bite

A check that passes on a violation is worthless. For each row: run the check and see it **pass**, **plant** the violation and see it **fail** with the message shown, revert the plant, and see it **pass** again. For the `clippy` row, the check is `cargo clippy --workspace --all-targets -- -D warnings`. Plant in the example crate. Revert by undoing exactly the edits you made: the working tree may hold the user's uncommitted work.

| Check                      | Plant                                                                                                                                                                                                                                                   | Expected failure                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `check-modules` (cycle)    | add `mod alpha;` and `mod beta;` to `example/src/lib.rs`, with `alpha.rs`: `pub(crate) struct Alpha; pub(crate) fn takes_beta(_: &crate::beta::Beta) {}` and `beta.rs`: `pub(crate) struct Beta; pub(crate) fn takes_alpha(_: &crate::alpha::Alpha) {}` | `module cycle: example::alpha -> example::beta -> example::alpha` |
| `check-modules` (orphan)   | create `example/src/stray.rs` with no `mod stray;`                                                                                                                                                                                                      | `orphan files` naming `stray.rs`                                  |
| `check-layers`             | add `serde = "1"` to `example`'s `[dependencies]` (the stub's `lib` layer allows no external crates)                                                                                                                                                    | `uses external crate serde`                                       |
| `check-layers` (edge)      | copy `example/` to `<crates-root>/other/`, rename the package to `other`, and add `other = { path = "../other" }` to `example`'s `[dependencies]` (`lib` may not depend on `lib`)                                                                       | `depends on other (lib)`                                          |
| `check-reexports`          | change the `pub use` in `lib.rs` to `pub use greeting::*;`                                                                                                                                                                                              | `glob re-exports` naming the line                                 |
| `check-unit-tests`         | append `#[cfg(test)] mod t {}` to `example/src/greeting.rs`                                                                                                                                                                                             | `test code under src/` naming the line                            |
| `check-comments`           | append `// a note` to `example/src/greeting.rs`                                                                                                                                                                                                         | `plain comments under src/` naming the line                       |
| `check-names`              | rename `who` to `tmp_who` in `greeting.rs` (with the repo's list, use a word from it)                                                                                                                                                                   | `` `tmp_who` uses tmp ``                                          |
| `check-docs`               | append `/// Shouts.` and `fn shout() {}` to `greeting.rs`                                                                                                                                                                                               | `rustdoc on items that aren't pub` naming `fn shout`              |
| `check-clippy-config`      | add `"std::collections::LinkedList"` to the example layer's `disallowed-types`                                                                                                                                                                          | `stale generated clippy.toml` naming `example/clippy.toml`        |
| `clippy` (disallowed type) | with that entry, run `cargo xtask clippy-config`, then append `/// Counts.` and `pub fn count() -> usize { std::collections::LinkedList::<u8>::new().len() }` to `greeting.rs` and `count` to the `pub use` in `lib.rs`                                 | `use of a disallowed type`                                        |
| `check-interface`          | add `pub fn wave() {}` to `greeting.rs` and `wave` to the `pub use` in `lib.rs`, leaving `INTERFACE.md` as it is                                                                                                                                        | `stale interface pages` naming `example/INTERFACE.md`             |

With a layer table other than the stub, plant an external crate the example's layer doesn't allow, and give `other` a layer the example's layer may not depend on.

**Done when:** every row has shown pass, fail, pass, and `git status` shows no file from any plant, generated `clippy.toml` included. A plant that passes means the check is wired wrong: fix it, then rerun the row.
