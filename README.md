# LocalFitLLM

A clean, single-page web app that helps you check which open-weight LLMs will run on your laptop or desktop **before** downloading gigabytes of model weights.

## Features
- **Hardware Profiles:** Grouped GPU presets (NVIDIA GTX 1050 Ti–1660 Ti, RTX 30/40/50 series, AMD Radeon, Apple Silicon, and integrated/CPU-only) plus custom VRAM override.
- **Laptop & Storage Controls:** Form factor (Laptop vs. Desktop), power/thermal modes (Battery Saver, Balanced, Performance), CPU core tiers, RAM selector, and disk space/type warnings (NVMe, SATA SSD, HDD).
- **Smart Suggestions:** Live recommendations showing your best overall model, fastest lightweight pick, ideal quantization, and practical tuning tips.
- **Interactive Model Details:** Click any model to inspect its `Q2_K`–`FP16` compatibility matrix, `2K`–`128K` context slider, stacked memory breakdown (weights vs. KV cache/overhead), and copyable `ollama run` / `llama-cli` commands.
- **Responsive Design:** Automatically adapts between stacked cards on mobile and a full table view on desktop, with Light/Dark mode support.

## Quick Start
No build step or dependencies needed—just open `index.html` in any browser.
