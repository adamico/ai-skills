# ai-skills

Personal collection of [Claude Code](https://docs.claude.com/en/docs/claude-code) skills.

## Skills

- **[to-issues-gh](to-issues-gh/)** — Break a plan into GitHub issues scoped under an auto-created milestone. Fork of upstream `/to-issues` tailored for the [ralph](https://github.com/adamico/ralph) GitHub backend.
- **[setup-rust-deep-modules](setup-rust-deep-modules/)** — Set up a Cargo workspace so each crate is a deep module: private implementation modules, tests only in `tests/`, no module cycles or orphans, layered crate dependencies, rustdoc as the only comment, spelled-out names, no panics outside tests, and a committed interface page, all behind `cargo xtask check`. Rust counterpart of upstream `setup-ts-deep-modules`.

## Install

Symlink each skill into `~/.claude/skills/`:

```bash
ln -s "$PWD/to-issues-gh" ~/.claude/skills/to-issues-gh
ln -s "$PWD/setup-rust-deep-modules" ~/.claude/skills/setup-rust-deep-modules
```
