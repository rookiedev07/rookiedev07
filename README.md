# Mujahid Shaikh

ML systems researcher and software engineer building **[Stillfield](https://github.com/rookiedev07/Stillfield)** — a physics-native sequence modeling architecture (**Rylus-1**) designed for constant-memory long-context reasoning.

### Current Focus
- **[Stillfield / Rylus-1](https://github.com/rookiedev07/Stillfield):** 80/20 Selective Hybrid-DCO architecture with custom FP32-state Triton symplectic scan kernels. Outperformed a FLOP-matched dense Transformer baseline across all three checkpoints (`-0.2037` to `-0.0249` nats) while reducing 128K-context state memory by `1,245.9x` (`9.25 MB` vs. `11.52 GB` at 371M scale).
- **Systems & Production Engineering:** Shipped **TRCAC EduVeda** (full-stack college LMS deployed to live staff and students), production `.NET` to `.NET Core` migrations, and client web platforms.

### Stack
`Python` `PyTorch` `Triton` `CUDA` `Linux` `TypeScript` `Node.js` `.NET Core`

### Selected Work
- **[Stillfield](https://github.com/rookiedev07/Stillfield)** — Selective input-gated Hybrid-DCO architecture, Triton symplectic kernels, and FLOP-matched scaling benchmarks.
