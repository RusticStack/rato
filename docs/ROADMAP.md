# rato roadmap

Target hardware: **AMD Radeon RX 9070 XT** (RDNA 4, `gfx1201`, 16 GB GDDR6, ~640 GB/s).
Target model: **Inkling 2 Mini** — 24-layer looped sparse-MoE (128 experts, 8 routed/token),
26.4B total / 3.4B active parameters (~5.4B effective with 3 loop passes), hybrid
local+global attention, native multimodal, ~20 GB NVFP4/MXFP8 checkpoint.

Decode-bandwidth ceiling at ~14 GB of 4-bit weights: order of **45 tok/s** per
sequence before KV and activation overhead — the number every optimization is
judged against.

## Phase 0 — Baseline

- [ ] Bring up Inkling 2 Mini on the 9070 XT through an existing engine
      (llama.cpp Vulkan/ROCm or HF Transformers on ROCm PyTorch) to get a
      correctness reference and a first measurable number.
- [ ] Build the measurement harness: fixed prompt sets, interleaved controls,
      tok/s + TTFT + memory logging, full-context stability gate.
- [ ] Pick the weight format: evaluate 4-bit quants (and repacking the NVFP4
      checkpoint) for accuracy vs. VRAM headroom.

## Phase 1 — Decode speed

- [ ] MoE expert dispatch and GEMM shape tuning for gfx1201 (WMMA/rocWMMA paths).
- [ ] Loop-pass fusion: the middle 12 layers run 3× per token — batch/fuse the
      repeated weight reads instead of paying them three times.
- [ ] KV cache layout and quantization; exploit the hybrid local/global
      attention for cache sizing.

## Phase 2 — Speculative decoding

- [ ] Draft model or self-speculative decoding; measure acceptance rate vs.
      draft cost on the looped architecture.

## Phase 3 — Prefill, TTFT, concurrency

- [ ] Prefill throughput at 32K/256K-class contexts.
- [ ] Concurrent decode scheduling under a fixed memory cap.

## Phase 4 — Package

- [ ] Clean, pinned, qualified build + reproducible numbers table (the
      "qualified before published" gate from the skill).
