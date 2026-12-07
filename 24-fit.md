# FIT: will this model run on my machine? (the two-number cheat sheet)

From the reel: *"Same 20 gig model, but your SSD runs it 100 times slower."*

Two numbers decide whether a local model works for you: **how big it is** and **how fast your memory can feed it**. You can do both in your head before you download anything.

---

## Number 1: size

```
size in GB ≈ parameters (billions) × bits per weight ÷ 8
```

Add **~10–20%** for overhead (runtime, buffers), plus the context cache below.

| Format | Bits per weight | 8B model | 14B | 32B | 70B |
|---|---|---|---|---|---|
| FP16 / BF16 | 16 | 16 GB | 28 GB | 64 GB | 140 GB |
| Q8 | ~8.5 | ~8.5 GB | ~15 GB | ~34 GB | ~75 GB |
| Q6_K | ~6.6 | ~6.6 GB | ~12 GB | ~26 GB | ~58 GB |
| Q5_K_M | ~5.7 | ~5.7 GB | ~10 GB | ~23 GB | ~50 GB |
| **Q4_K_M** | **~4.8** | **~4.9 GB** | **~9 GB** | **~19 GB** | **~42 GB** |

Q4 is the usual sweet spot: about a quarter of FP16, with a small quality loss. Below Q4 (Q3, Q2) quality drops faster, so only go there for very big models.

**The context cache (KV cache) also needs memory**, and it grows with the length of the conversation. Rough figures at FP16:
- 8B-class model: ~1 GB per 8K tokens of context
- 70B-class model: ~2.5 GB per 8K tokens

So a 4.9 GB Q4 8B model with a 32K context wants about 9 GB, not 5.

## Number 2: speed

```
tokens per second ≈ memory bandwidth (GB/s) ÷ GB read per token
```

A normal (dense) model reads **all** of its weights for every token. So the GB read per token is the model size, and the memory the model sits in sets the ceiling. Real speeds land at about 60–80% of this ceiling.

| Where the weights sit | Bandwidth | 20 GB model, best case |
|---|---|---|
| RTX 4090 / 3090 VRAM | ~1,000 GB/s | ~50 tok/s |
| Apple M-series Max (unified) | ~400–550 GB/s | ~20–27 tok/s |
| RTX 4060 VRAM | ~270 GB/s | ~13 tok/s |
| DDR5 RAM, dual channel | ~70–90 GB/s | ~4 tok/s |
| DDR4 RAM, dual channel | ~40–50 GB/s | ~2 tok/s |
| NVMe SSD, Gen4 | ~7 GB/s | ~0.35 tok/s (one token every ~3 s) |
| SATA SSD | ~0.5 GB/s | one token every ~40 s |

**If a model doesn't fully fit in VRAM**, the part that spills into RAM sets the pace, so even a small spill costs a lot of speed. Pick the quant that fits fully on the card when you can.

Below ~5 tok/s, chat feels slow. Below ~1 tok/s, it is only good for background jobs.

## What runs on your machine (Q4, with room for an 8K context)

| Memory you can give the model | Comfortable | Squeezes in |
|---|---|---|
| **8 GB** | 7B–8B | 12B with a short context |
| **16 GB** | 8B–14B | ~20B |
| **24 GB** | ~30B–32B | 32B with a longer context |
| **32 GB** | ~30B–32B with long context | ~40B |
| **64 GB** | ~70B | ~100B (or a bigger MoE) |

"Memory you can give the model":
- **NVIDIA GPU:** your VRAM (fast). System RAM works too, but at RAM speed.
- **Mac with Apple Silicon:** about 65–75% of your unified memory by default.
- **CPU only:** your RAM, minus ~4–6 GB for the OS.

## The exception: mixture-of-experts (MoE) models

MoE models (DeepSeek, GLM, Qwen-MoE, Kimi, Mixtral) are split into many "experts" and use only a few for each token. GLM-5.2 has 744B parameters but uses about 5% per token.

That breaks the speed rule above in your favour. **Only the active part is read per token**, so the speed depends on the *active* size, not the total. It also means a huge MoE model can live mostly on your SSD and still run. That's what colibri does: hot experts on the GPU, the core in RAM, the rest streamed from the SSD on demand. It is slow on a laptop (0.05–0.1 tok/s for 744B) but usable for a big model that sits half on a 24 GB card (the author measured ~41 tok/s on an 84 GB model).

colibri: github.com/JustVugg/colibri

## Check your numbers

**NVIDIA VRAM:**
```sh
nvidia-smi --query-gpu=name,memory.total,memory.used --format=csv
```
**Mac (total unified memory):**
```sh
sysctl hw.memsize | awk '{print $2/1073741824 " GB"}'
```
**Linux RAM:**
```sh
free -g
```
**Or let a tool do the math for your exact hardware:**
- **llmfit** scans your machine and ranks the models that fit (our LOCAL freebie: orzanai.github.io/ai-vault/#local).
- In LM Studio, the model browser marks which quants fit your GPU before you download.

## Rule of thumb, in one line

> **Fit:** params × bits ÷ 8, plus ~20% and the context. **Speed:** bandwidth ÷ GB read per token. Keep it in VRAM if you can.
