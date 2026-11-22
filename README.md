<p align="center">
  <img src="assets/banner.png" alt="rato" width="760">
</p>

<h3 align="center">rato</h3>

<p align="center">
  A fast local runtime for <b>Inkling&nbsp;2&nbsp;Mini</b>, tuned for AMD RDNA&nbsp;4 (Radeon RX&nbsp;9070&nbsp;XT).<br>
  <a href="https://github.com/RusticStack/rato/issues">Issues</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

---

## What is rato?

`rato` is an open-source inference runtime with one job: serve
[Inkling&nbsp;2&nbsp;Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
— Thinking Machines Lab's 26.4B-parameter looped-MoE multimodal model — as fast
as the hardware honestly allows on a single Radeon RX 9070 XT.

Inkling 2 Mini ships as a ~20&nbsp;GB checkpoint in mixed NVFP4/MXFP8. The card
has 16&nbsp;GB of GDDR6 at ~640&nbsp;GB/s, so rato targets ~4-bit weights that fit
in VRAM with headroom for KV cache, then hill-climbs decode speed, prefill,
TTFT, and startup time from there.

## Method

Every speedup claim in this repo is measured, never estimated. The workflow —
vendored here under `.agents/skills/inference-optimisation/` — comes from the
[inference-optimisation](https://github.com/sybil-solutions/inference-optimisation-skill)
agent skill:

1. Compute the theoretical ceiling (bandwidth ÷ bytes/token).
2. Change one thing at a time.
3. Measure against interleaved controls.
4. Log every result, including the failures.
5. Gate on full-context stability, not just speed.

See [docs/ROADMAP.md](docs/ROADMAP.md) for where that stands today.

## Status

Early scaffolding. There is no serving code yet — see the roadmap for the bring-up plan.

## For agentic contributors

The inference-optimisation skill is vendored in `.agents/skills/` so any
SKILL.md-compatible agent (Antigravity, Claude Code, Forge, Devin, …) picks it
up automatically inside this repo. Repo-level agent notes live in
[AGENTS.md](AGENTS.md).

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT) at your option. Inkling 2 Mini itself is Apache-2.0
by Thinking Machines Lab; this project is not affiliated with or endorsed by
Thinking Machines.

<sub>`rato` is Portuguese for "rat". Small, quick, and fits anywhere — like a
26B model in 16 GB of VRAM.</sub>
