# SSD: run a model bigger than your GPU (colibri setup + what fits on 16/32/64 GB)

From the reel: *"This 400 gig model won't fit your 24 gig GPU. Still runs."*

colibri is a free, open-source engine (Apache-2.0, ~55K stars) by JustVugg. It runs mixture-of-experts models that are far bigger than your VRAM. These models use only a small slice of themselves for each token (GLM-5.2: 744B parameters, about 40B active, about 5.4%). So colibri **places** the model instead of loading all of it:

- the dense core (attention, shared experts, embeddings) in **RAM**;
- the hottest experts and dense layers on the **GPU**, if you have one;
- every other expert on your **SSD**, read only when the router asks for it, through a cache that learns which experts your work uses.

GitHub: **github.com/JustVugg/colibri**

**The honest part first.** Where a weight sits changes the speed, not the answer. A model that streams from disk is slow: GLM-5.2 (744B) does 0.05–0.1 tokens a second cold on a 25 GB laptop. The usable sweet spot is a big model that sits half on the card and half in RAM (numbers below).

---

## Step 1: install (one step)

You need 8 GB of RAM at the very least (16+ is better), 22 GB free on disk for the smallest model, and internet. A GPU is optional.

**Windows:** on the GitHub page click **Code → Download ZIP**, unzip, double-click **`START-HERE.bat`**.

**macOS** (Homebrew):
```sh
xcode-select --install
brew install libomp git python
git clone https://github.com/JustVugg/colibri
cd colibri
./start-here.sh
```

**Linux** (Ubuntu / Debian):
```sh
sudo apt install git python3 build-essential
git clone https://github.com/JustVugg/colibri
cd colibri
./start-here.sh
```

It measures your RAM bandwidth, your GPU and your disk, recommends the model that runs best on **your** machine, builds the engine (CUDA or Vulkan if it pays), downloads with resume, and opens the chat in your browser.

## Step 2: see what fits *before* you download

```sh
./start-here.sh --list
```
Every model against your machine, with an estimated speed and why one doesn't fit. Then:
```sh
./start-here.sh --model <id>       # install a specific model
./start-here.sh --dir /path/to/big/ssd   # keep models on another (fast NVMe) disk
```
Keep models on a fast NVMe drive: for the big models, the disk sets the speed. On WSL, keep them on the Linux disk, not `/mnt/c`.

## Step 3: run Claude Code on it, fully local

When colibri starts it prints:
```
Browser:             http://127.0.0.1:8000/
OpenAI base URL:     http://127.0.0.1:8000/v1
Anthropic base URL:  http://127.0.0.1:8000
```
Point Claude Code at it:
```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8000
claude
```
Any OpenAI-compatible app can use the `/v1` address.

**Or let your agent set it up.** Paste this into Claude Code (or any coding agent):
```
Set up colibri on this machine following docs/AI_SETUP.md from https://github.com/JustVugg/colibri. Run the --list step first and show me the top 3 models for my RAM, GPU and disk with their estimated speed. Ask me before you download a model or install any system package.
```
There's also an MCP server (`coli mcp`) with tools to detect hardware, recommend, install, start and stop.

---

## What fits on 16, 32 and 64 GB

All numbers are **measured by colibri's author** (from the README, "D" = i5-13500, 62 GB RAM, RTX PRO 4000 24 GB, two NVMe drives; "A" = CPU-only machine). Your speed will differ: run `--list` for an estimate on your own hardware.

### 16 GB of RAM
| Model | `--model` | Download | Speed |
|---|---|---|---|
| Qwen3-Coder-30B (3-bit experts), code + tools | `qwen3-coder-q3` | 13.8 GB | ~29–30 tok/s on the CPU |
| Inkling-2-Mini (2-bit), chat + pictures + tools | `inkling2-mini-iq2` | 9 GB | ~48 tok/s with CUDA, ~8 on the CPU |
| Qwen3.8-27B (2-bit), for an 8–12 GB card | `qwen38-27b-iq2` | 9 GB | 46–72 tok/s with CUDA |

### 32 GB of RAM
| Model | `--model` | Download | Speed |
|---|---|---|---|
| Qwen3-Coder-30B (4-bit), code + tools | `qwen3-coder` | 17.7 GB | ~124 tok/s with CUDA, ~26 on the CPU |
| Flint 40B MoE (4-bit), text + tools | `flint` | 25 GB | ~88–91 tok/s with CUDA |
| DeepSeek V4 Flash **284B** (streams from SSD) | `deepseek-v4-flash` | 167 GB | ~0.9 tok/s CPU-only, 1.5 with an RTX 5080: a demo, not a daily driver |

### 64 GB of RAM + a 24 GB card (the sweet spot in the reel)
| Model | `--model` | Download | Speed |
|---|---|---|---|
| **Qwen3.8-Flash-Next 125B** (2-bit experts) | `qwen38-flash-next-iq2xs` | 80 GB | **~56 tok/s with CUDA**, half on the card; 7.5–8 on the CPU |
| **Qwen3.8-Flash-Next 125B** (3-bit experts) | `qwen38-flash-next-iq3` | 88 GB (84 GB on disk) | **~41.5 tok/s with CUDA**, half on the card |
| MiMo-V2.6 Flash 309B, vision + tools | `mimo-v2.6-flash` | 172 GB | 2.3–3.4 tok/s on the CPU |

### The giants (for fun, not for work)
| Model | Download | Speed |
|---|---|---|
| GLM-5.2 744B | 429 GB | 0.05–0.1 tok/s cold on a 25 GB laptop · 1.83 on a 128 GB Ryzen AI Max+ 395 |
| Kimi K3 2.8T | 1.56 TB | about 9.4 s per token |

**Rule of thumb:** if you want to *work* with it, pick a model that fits mostly in RAM + VRAM (20+ tok/s). Streaming from SSD makes a 744B model *possible* on your laptop; it doesn't make it fast.

---

*Free from @orzan.ai. Follow for the next one.*
