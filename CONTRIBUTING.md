# Contributing to rato

Issues, experiments, and pull requests are welcome — especially measured ones.

## Ground rules

- **Numbers over opinions.** Performance claims need a method: hardware,
  driver/ROCm version, weight format, prompt set, and before→after medians.
  Interleave controls when you measure.
- **Log failures too.** A PR that documents a dead end with data is valuable.
- **Stability gates speed.** A faster configuration that fails the long-context
  retrieval check does not count.

## Working on the code

Nothing to build yet — the crate is a scaffold until Phase 0 lands. When it
does: `cargo fmt`, `cargo clippy -- -D warnings`, and `cargo test` must pass.

## Agents welcome

This repo is developed with agent assistance. The vendored skill under
`.agents/skills/` is the optimization playbook; follow it when doing
performance work, and keep `AGENTS.md` current if conventions change.
