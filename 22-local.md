# LOCAL: check what a local model needs before you download it (llmfit setup)

From the reel: *"4 years as an AI engineer, and I never download a local model without this."*

llmfit is a free, open-source CLI (MIT license, 39K+ stars) by Alex Jones. It reads your RAM, CPU, GPU and VRAM, then scores every model in its catalog on memory fit, speed, quality and context, so you know what will run **before** you pull 40 GB. It runs on macOS, Linux and Windows, and works with Ollama, llama.cpp, MLX, LM Studio and Docker Model Runner.

GitHub: **github.com/AlexsJones/llmfit**

---

## Step 1: install it (pick one)

**macOS / Linux (Homebrew):**
```sh
brew install AlexsJones/llmfit/llmfit
```

**Windows:**
```powershell
winget install --exact --id AlexsJones.llmfit
```

**Anywhere with Python (uv):**
```sh
uv tool install -U llmfit
```

There's also a quick-install script (`curl -fsSL https://llmfit.axjns.dev/install.sh | sh`). Read it first, like any script you pipe into a shell.

## Step 2: run it

```sh
llmfit
```
This opens the interactive view: your hardware at the top, every model ranked below. Press `/` to search, `h` for help.

**The commands I actually use:**
```sh
llmfit fit --perfect -n 5              # the 5 best models that fit comfortably
llmfit info "<model>"                  # one model: fit, quant, context, and what each number assumes
llmfit recommend --use-case coding --limit 3
llmfit --max-context 16384 fit --perfect -n 5   # if you need a long context, plan for it up front
```

## Step 3: let your agent pick the model

```sh
llmfit recommend --json --limit 5
```
The output is JSON made for scripts and agents. In Claude Code, paste:
```
Run `llmfit recommend --json --use-case coding --limit 5` and pick the best local model for this project. Explain the fit, the quant and the context limit, then give me the exact Ollama command to pull it. Don't download anything until I say yes.
```

## What fits on 16, 32 and 64 GB

**Check any size without owning it.** llmfit can pretend your machine has a different amount of memory:
```sh
llmfit --ram=16G fit --perfect -n 5
llmfit --ram=32G fit --perfect -n 5
llmfit --ram=64G fit --perfect -n 5
```
On a Mac (unified memory), `--ram` also sets the GPU memory. On a PC with a graphics card, add `--memory=` for its VRAM, for example `--memory=24G --ram=64G`.

**Rules of thumb** (Q4 quant, normal context; llmfit gives you the exact numbers):

| Memory | Comfortable | Notes |
|---|---|---|
| **16 GB** | models up to ~8B parameters, ~14B tight | 7–8B models are the sweet spot. Close the browser if a 14B swaps. |
| **32 GB** | ~14B easily, ~30–32B at Q4 | Most "coder-32b"-class models fit at Q4 with a moderate context. |
| **64 GB** | ~32B at Q8, ~70B at Q4 (tight) | Long contexts eat memory fast (KV cache), so check `--max-context` first. |

**Two things that catch people:**
- **Context costs memory.** A model that loads fine can crash once the chat gets long. llmfit retries at half context when the full one doesn't fit, so you see your real limit up front.
- **MoE models** (mixture-of-experts) need memory for *all* their weights but run at the speed of their *active* weights. llmfit handles MoE; simple "parameter count × bytes" maths doesn't.

## Honest notes
- **Speeds are estimates** from your memory bandwidth. When llmfit can't estimate something it says `null` instead of guessing. To measure real tokens per second on your machine, run `llmfit bench` against your running provider.
- llmfit doesn't send your data anywhere unless you use a feature that needs the network (model downloads, provider queries, the community leaderboard).
- Claude Code needs a paid Claude plan. llmfit and the local models are free.

Follow [@orzan.ai](https://instagram.com/orzan.ai). The next free one drops soon.
