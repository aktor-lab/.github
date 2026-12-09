<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/hero-org-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/hero-org-light.jpg" />
    <img alt="Aktor Lab — Software that runs AI on your own computer. Every number with a receipt." src="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/hero-org-light.jpg" width="100%" />
  </picture>

  <br /><br />

  <a href="https://aktorlab.com"><img src="https://img.shields.io/badge/aktorlab.com-0A0A0C?style=for-the-badge" alt="aktorlab.com" /></a>
  <a href="https://huggingface.co/aktor-lab"><img src="https://img.shields.io/badge/Hugging_Face-Open_Weights-FF4D00?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" /></a>
  <a href="https://x.com/AktorLab"><img src="https://img.shields.io/badge/@AktorLab-F4F4F6?style=for-the-badge&logo=x&logoColor=0A0A0C" alt="@AktorLab" /></a>
  <a href="https://x.com/lasse_ai"><img src="https://img.shields.io/badge/@lasse__ai-F4F4F6?style=for-the-badge&logo=x&logoColor=0A0A0C" alt="@lasse_ai" /></a>
  <a href="https://x.com/niklaslenz_ai"><img src="https://img.shields.io/badge/@niklaslenz__ai-F4F4F6?style=for-the-badge&logo=x&logoColor=0A0A0C" alt="@niklaslenz_ai" /></a>
  <a href="https://github.com/aktor-lab/aktor-verify"><img src="https://img.shields.io/badge/aktor--verify-Receipts-0A0A0C?style=for-the-badge" alt="aktor-verify" /></a>
</div>

<br />

## Software that runs AI on your own computer.

Local AI quants, tuned inference engines, hardware-specific serving recipes, and reproducible measurements — from **16 GB consumer GPUs** to **RTX PRO 6000** and **DGX Spark**. **Every number links back to a receipt.**

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/ecosystem-flow-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/ecosystem-flow-light.jpg" />
    <img alt="Aktor Lab Stack: 01 Weights (NVFP4 & FITQ) -> 02 Engines (Basalt & TensorFold) -> 03 Receipts (aktor-verify)" src="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/ecosystem-flow-light.jpg" width="100%" />
  </picture>
</p>

---

## Flagship Repositories

| Project | Role | Hardware Target | Start Here |
|---|---|---|---|
| **[`Qwen4-Basalt-NVFP4`](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4)** | Bit-exact greedy parity NVFP4 serving recipes, pinned engine builds & receipts | NVIDIA Blackwell (`sm_120` & `sm_121`) · 16 GB → 96 GB & DGX Spark | [Quick Start](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4#quick-start) · [Weights](https://huggingface.co/aktor-lab/Qwen4-35B-A3B-Basalt-NVFP4) |
| **[`Qwen4-TensorFold-FITQ`](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ)** | Verified FITQ / Trellis quantizations (`3.0`–`6.0 bpw`) + FITQ-6 DFlash2 recipes | NVIDIA Blackwell (`sm_120` & `sm_121`) · RTX PRO 4500/5090/6000 & DGX Spark | [Quick Start](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ#quick-install) · [Weights](https://huggingface.co/aktor-lab) |
| **[`aktor-verify`](https://github.com/aktor-lab/aktor-verify)** | One-command offline verifier writing SHA-256 sealed `receipt.json` & `receipt.png` cards | Any local OpenAI-compatible LLM server | [`uvx` one-liner](https://github.com/aktor-lab/aktor-verify#run-it) |
| **[`basalt`](https://github.com/aktor-lab/basalt)** · **[`TensorFold`](https://github.com/aktor-lab/TensorFold)** | Public inference engine forks carrying our pinned Blackwell kernel branches | CUDA 13.0+ / Metal | [Basalt](https://github.com/aktor-lab/basalt) · [TensorFold](https://github.com/aktor-lab/TensorFold) |

---

## Verified Headline Numbers (`Qwen4-35B-A3B`, Greedy `T=0`, Lossless)

| Hardware Class | Stack | Headline Single-Stream (`c=1`) | Concurrency / Notes | Receipt |
|---|---|---:|---|---|
| **RTX PRO 6000 96 GB** (`sm_120`, stock `600 W`) | Basalt NVFP4 (RC5 + Pack B-Q6K) | **`618.8 tok/s`** prose | `704/704` exact · `c=64` `+6.1%..+7.2%` vs RC4 | [RC5 receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/rtxpro6000-rc5-a012d6df-qualify-20261207/RESULTS.md) |
| **RTX PRO 6000 96 GB** (`sm_120`, stock `600 W`) | TensorFold FITQ `4.00 bpw` + DF2 | **`544.2 tok/s`** code | **`1,535.8 tok/s`** `c=8` code · `26,230 tok/s` 4K prefill | [FITQ receipts](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ/blob/main/RESULTS.md) |
| **RTX 5090 32 GB** (`sm_120`, `450 W` cap) | Basalt NVFP4 (RC3 + Pack B-Q6K) | **`585.3 tok/s`** prose | `896/896` wire + `12/12` HTTP exact | [B-Q6K receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/rtx5090-63b439c9-bq6k-speed-20261208/RESULTS.md) |
| **16 GB Blackwell** (`RTX 5060 Ti`, stock `180 W`) | Basalt NVFP4 (`--mmap-experts`) | **`155.2 / 124.2 tok/s`** server gen | `41.6 / 38.8` HTTP E2E · `48/48` identical | [16 GB receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/rtx5060ti-16gb-repin-ea100a1e-ac2ea854-20261206/RESULTS.md) |
| **DGX Spark GB10 121 GiB** (`sm_121`, `2,200 MHz` cap) | Basalt NVFP4 / TensorFold FITQ | **`128.2`** NVFP4 · **`121.2`** FITQ | `576/576` exact · `12/12` 128K retrieval | [GB10 receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/gb10-rc5-48f559942-qualify-20261207/RESULTS.md) |

<sub>Full clock, power, and per-workload disclosures (prose, code, conv, structured — no composite headlines) are documented inside each repository and linked receipt.</sub>

---

## Principles

- **Measured, not guessed.** Every published number is measured cold on pinned commits and links directly to its receipt. Slower cells and power/clock caps are always disclosed alongside wins.
- **Bit-exact defaults.** Speculative decoding and kernel optimizations ship enabled by default only after passing greedy parity gates; any lossy fast-mode stays strictly opt-in with measured KL divergence.
- **Reproducible by anyone.** Clone a recipe repo, run `./scripts/install.sh`, start the server, and verify your own machine locally with [`aktor-verify`](https://github.com/aktor-lab/aktor-verify).

---

## Team & Enterprise Setup

**Aktor Lab** is run by equal co-authors **Lasse ([`Maxrio9`](https://github.com/Maxrio9) / [@lasse_ai](https://x.com/lasse_ai))** and **Niklas Lenz ([`Nipale-ai`](https://github.com/Nipale-ai) / [@niklaslenz_ai](https://x.com/niklaslenz_ai))**.

- **For developers:** All recipes, receipts, and open weights live here on GitHub and [Hugging Face](https://huggingface.co/aktor-lab).
- **For companies:** We design, benchmark, and deploy private on-premise local AI systems end-to-end. Visit **[aktorlab.com](https://aktorlab.com)** or reach out at `niklas@niklaslenz.de`.
