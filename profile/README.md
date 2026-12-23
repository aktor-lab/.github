<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/hero-org-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/hero-org-light.jpg" />
    <img alt="Aktor Lab - Software that runs AI on your own computer. Every number with a receipt." src="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/hero-org-light.jpg" width="100%" />
  </picture>

  <br /><br />

  <a href="https://aktorlab.com"><img src="https://img.shields.io/badge/aktorlab.com-0A0A0C?style=for-the-badge" alt="aktorlab.com" /></a>
  <a href="https://github.com/orgs/aktor-lab/repositories"><img src="https://img.shields.io/github/stars/aktor-lab?style=for-the-badge&color=FF4D00&labelColor=0A0A0C&label=Org_Stars" alt="Aktor Lab Total GitHub Stars" /></a>
  <a href="https://huggingface.co/aktor-lab"><img src="https://img.shields.io/badge/Hugging_Face-Open_Weights-FF4D00?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" /></a>
  <a href="https://x.com/AktorLab"><img src="https://img.shields.io/badge/@AktorLab-F4F4F6?style=for-the-badge&logo=x&logoColor=0A0A0C" alt="@AktorLab" /></a>
  <a href="https://x.com/lasse_ai"><img src="https://img.shields.io/badge/@lasse__ai-F4F4F6?style=for-the-badge&logo=x&logoColor=0A0A0C" alt="@lasse_ai" /></a>
  <a href="https://x.com/niklaslenz_ai"><img src="https://img.shields.io/badge/@niklaslenz__ai-F4F4F6?style=for-the-badge&logo=x&logoColor=0A0A0C" alt="@niklaslenz_ai" /></a>
  <a href="https://github.com/aktor-lab/aktor-verify"><img src="https://img.shields.io/badge/aktor--verify-Receipts-0A0A0C?style=for-the-badge" alt="aktor-verify" /></a>
</div>

<br />

## Software that runs AI on your own computer.

Local AI quants, tuned inference engines, hardware-specific serving recipes, weight diagnostics, and reproducible measurements, from **16 GB consumer GPUs** to **RTX PRO 6000** and **DGX Spark**. **Every number links back to a receipt.**

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/ecosystem-flow-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/ecosystem-flow-light.jpg" />
    <img alt="Aktor Lab stack: Basalt and TensorFold run NVFP4 and FITQ weights, and aktor-verify produces receipts." src="https://raw.githubusercontent.com/aktor-lab/.github/main/assets/ecosystem-flow-light.jpg" width="100%" />
  </picture>
</p>

---

## Repositories (Ordered by Stars)

| Project | Stars | Role | Hardware Target | Start Here |
|---|---:|---|---|---|
| **[`weight-xray`](https://github.com/aktor-lab/weight-xray)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/weight-xray?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/weight-xray) | Find and safely delete dead neurons & run 7-scan weight MRI via HTTP Range without downloading full shards | Zero GPU (CPU-only HTTP Range) | [README](https://github.com/aktor-lab/weight-xray#readme) · [Releases](https://github.com/aktor-lab/weight-xray/releases) |
| **[`Qwen4-TensorFold-FITQ`](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/Qwen4-TensorFold-FITQ?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ) | Verified FITQ / Trellis quantizations (`3.0` to `6.0 bpw`) + FITQ-6 DFlash2 recipes | NVIDIA Blackwell (`sm_120` & `sm_121`) · RTX PRO 4500/5090/6000 & DGX Spark | [Quick Start](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ#quick-install) · [Weights](https://huggingface.co/aktor-lab) |
| **[`Qwen4-Basalt-NVFP4`](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/Qwen4-Basalt-NVFP4?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) | Bit-exact greedy parity NVFP4 serving recipes, pinned engine builds & receipts | NVIDIA Blackwell (`sm_120` & `sm_121`) · 16 GB to 96 GB & DGX Spark | [Quick Start](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4#quick-start) · [Weights](https://huggingface.co/aktor-lab/Qwen4-35B-A3B-Basalt-NVFP4) |
| **[`cuda-xray`](https://github.com/aktor-lab/cuda-xray)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/cuda-xray?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/cuda-xray) | CUDA kernel X-ray: SASS/PTX analysis, CUPTI/nsys profiling, drift-gated ABBA bench & agent skill | NVIDIA Ampere, Ada & Blackwell (`sm_86`, `sm_89`, `sm_120`, `sm_121`) | [README](https://github.com/aktor-lab/cuda-xray#readme) |
| **[`Muse-Glimmer-1.5-30B-Hyperflare`](https://github.com/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare) | Verified EXL3 + DFlash-2 serving recipes (`1M` context) for Meta Muse-Glimmer-1.5-30B on Hyperflare | NVIDIA Blackwell (`sm_120` & `sm_121`) · 16 GB to 96 GB & DGX Spark | [Quick Start](https://github.com/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare#quick-start) · [Weights](https://huggingface.co/collections/aktor-lab/muse-glimmer-15-30b-exl3-6b25c3b6fa481a4771dceb0d) |
| **[`NemoChonk-95B-Basalt`](https://github.com/aktor-lab/NemoChonk-95B-Basalt)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/NemoChonk-95B-Basalt?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/NemoChonk-95B-Basalt) | Verified Mistral NemoChonk-Nano-95B-A7B single `.basalt` pack, EXL3 overlays & Pixtral CUDA vision | NVIDIA Blackwell (`sm_120` & `sm_121`) · RTX PRO 6000 & DGX Spark | [README](https://github.com/aktor-lab/NemoChonk-95B-Basalt#readme) · [Weights](https://huggingface.co/aktor-lab/NemoChonk-Nano-95B-A7B-Basalt) |
| **[`basalt`](https://github.com/aktor-lab/basalt)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/basalt?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/basalt) | Public inference engine fork carrying pinned Blackwell kernel, vision, and MTP branches | NVIDIA Blackwell CUDA 13.0+ (`sm_120` & `sm_121`) | [Repo](https://github.com/aktor-lab/basalt) |
| **[`TensorFold`](https://github.com/aktor-lab/TensorFold)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/TensorFold?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/TensorFold) | Public inference engine fork for Metal and CUDA carrying pinned FITQ / Blackwell branches | CUDA 13.0+ / Apple Metal | [Repo](https://github.com/aktor-lab/TensorFold) |
| **[`tierdeck`](https://github.com/aktor-lab/tierdeck)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/tierdeck?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/tierdeck) | Rank local inference hardware and export phone-friendly tier lists (editable Qwen4-35B-A3B board) | Web / static app | [Repo](https://github.com/aktor-lab/tierdeck) |
| **[`aktor-verify`](https://github.com/aktor-lab/aktor-verify)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/aktor-verify?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/aktor-verify) | One-command offline verifier writing SHA-256 sealed `receipt.json` & `receipt.png` cards | Any local OpenAI-compatible LLM server | [`uvx` one-liner](https://github.com/aktor-lab/aktor-verify#run-it) |
| **[`hyperflare-recipes`](https://github.com/aktor-lab/hyperflare-recipes)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/hyperflare-recipes?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/hyperflare-recipes) | Official Hyperflare model recipes, components, and qualification drivers | NVIDIA Blackwell (`sm_120` & `sm_121`) | [Repo](https://github.com/aktor-lab/hyperflare-recipes) |
| **[`Loyal-6GB`](https://github.com/aktor-lab/Loyal-6GB)** | [![Stars](https://img.shields.io/github/stars/aktor-lab/Loyal-6GB?style=flat-square&label=&color=FF4D00&labelColor=0A0A0C)](https://github.com/aktor-lab/Loyal-6GB) | CUDA patches, converter, and install scripts for running Loyal 6GB with llama.cpp | NVIDIA GPUs (CUDA) | [Repo](https://github.com/aktor-lab/Loyal-6GB) |

<sub>Star badges update live from GitHub. Ordering reflects live star counts on 2026-12-23.</sub>

---

## Verified Headline Numbers

### `Qwen4-35B-A3B` (Greedy `T=0`, Lossless)

| Hardware Class | Stack | Headline Single-Stream (`c=1`) | Concurrency / Notes | Receipt |
|---|---|---:|---|---|
| **RTX PRO 6000 96 GB** (`sm_120`, stock `600 W`) | Basalt NVFP4 (RC5 + Pack B-Q6K) | **`618.8 tok/s`** prose | `704/704` exact · `c=64` `+6.1%..+7.2%` vs RC4 | [RC5 receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/rtxpro6000-rc5-a012d6df-qualify-20261207/RESULTS.md) |
| **RTX PRO 6000 96 GB** (`sm_120`, stock `600 W`) | TensorFold FITQ `4.00 bpw` + DF2 | **`544.2 tok/s`** code | **`1,535.8 tok/s`** `c=8` code · `26,230 tok/s` 4K prefill | [FITQ receipts](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ/blob/main/RESULTS.md) |
| **RTX 5090 32 GB** (`sm_120`, `450 W` cap) | Basalt NVFP4 (RC3 + Pack B-Q6K) | **`585.3 tok/s`** prose | `896/896` wire + `12/12` HTTP exact | [B-Q6K receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/rtx5090-63b439c9-bq6k-speed-20261208/RESULTS.md) |
| **16 GB Blackwell** (`RTX 5060 Ti`, stock `180 W`) | Basalt NVFP4 (`--mmap-experts`) | **`155.2 / 124.2 tok/s`** server gen | `41.6 / 38.8` HTTP E2E · `48/48` identical | [16 GB receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/rtx5060ti-16gb-repin-ea100a1e-ac2ea854-20261206/RESULTS.md) |
| **DGX Spark GB10 121 GiB** (`sm_121`, `2,200 MHz` cap) | Basalt NVFP4 / TensorFold FITQ | **`128.2`** NVFP4 · **`121.2`** FITQ | `576/576` exact · `12/12` 128K retrieval | [GB10 receipt](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4/blob/main/receipts/gb10-rc5-48f559942-qualify-20261207/RESULTS.md) |

### `NemoChonk-Nano-95B-A7B` (Warm 8K, Greedy `T=0`, Calibrated EXL3 Overlays)

| Hardware Class | Stack | Headline Single-Stream (`c=1`) | Concurrency / Notes | Receipt |
|---|---|---:|---|---|
| **RTX PRO 6000 96 GB** (`sm_120`, `600 W`) | Basalt `c71730144` + `t4h4` EXL3 overlay | **`419.5 tok/s`** MTP-3 (`287.7` plain) | `c=16`: `1,567.9` MTP-3 / `1,936.9` plain · 128K needle PASS | [Receipts](https://github.com/aktor-lab/NemoChonk-95B-Basalt/blob/main/receipts/README.md) |
| **DGX Spark GB10 121 GiB** (`sm_121`) | Basalt `ed2958029` + `t4h6` EXL3 overlay | **`108.55 tok/s`** MTP-3 (`71.25` plain) | `+31.42%` vs baseline · Pixtral CUDA vision built-in | [GB10 receipt](https://github.com/aktor-lab/NemoChonk-95B-Basalt/blob/main/receipts/SPARK2_SM121A_REPORT.md) |

<sub>Full clock, power, and per-workload disclosures (prose, code, conv, structured, no composite headlines) are documented inside each repository and linked receipt.</sub>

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
