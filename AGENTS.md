# Agent notes

- **Skill**: `.agents/skills/inference-optimisation/` is the performance
  playbook (vendored from sybil-solutions/inference-optimisation-skill, MIT).
  Use it for any speed work: ceiling first, one change at a time, interleaved
  controls, log everything, gate on long-context stability.
- **Verify**: `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`.
- **Hardware**: dev target is an AMD RX 9070 XT (`gfx1201`). Do not claim
  benchmark numbers that were not measured on the named hardware.
- **Data**: benchmark runs, logs, and notes go under `bench/` (git-ignored
  raw output is fine; commit the summary tables).
- **Commits**: concise message focused on why; never commit model weights,
  keys, or secrets.
