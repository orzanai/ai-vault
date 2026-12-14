# GPU: use the 24 GB NVIDIA GPU in your Google AI Pro plan

From the reel: *"Your $20 Gemini plan is hiding a 24-gig NVIDIA GPU."*

Google AI Pro ($19.99 a month) includes **200 Google Colab compute units every month**. Those units pay for cloud GPUs, and they expire after 90 days. This page shows how to spend them on an L4 with 24 GB of VRAM.

Checked on December 14, 2026.

## Which GPU to pick

| GPU | VRAM | Units per hour | Hours from 200 units |
|---|---|---|---|
| T4 | 16 GB | about 1.15 | about 170 |
| **L4** | **24 GB** | **about 1.94** | **about 100** |
| G4 (RTX PRO 6000) | 96 GB | about 10.05 | about 20 |

The rates were measured by a user, so check yours with `colab usage`. Google changes GPU availability during the day, and an L4 can be busy. The G4 is limited, and some AI Pro accounts don't get it.

## Way 1: in the browser (2 minutes)

1. Open [colab.research.google.com](https://colab.research.google.com) with the Google account that has your plan.
2. Go to **Runtime → Change runtime type**.
3. Pick **L4 GPU** and save.
4. Run `!nvidia-smi` in a cell. You should see about 23,000 MiB of memory.

## Way 2: from your terminal

This is Google's official Colab CLI. It works on **macOS and Linux** (not on Windows yet) and needs Python 3.12 or newer.

```bash
uv tool install google-colab-cli
colab new -s gpu-box --gpu L4
colab ssh -s gpu-box -- nvidia-smi
```

The first run asks you to sign in with Google.

## Give the GPU to your coding agent

Paste this into Claude Code, Codex or any agent that can run terminal commands:

```text
You have a cloud GPU through the `colab` CLI. The session is called gpu-box and it has an NVIDIA L4 with 24 GB of VRAM.

- Run Python on it:   colab exec -s gpu-box -f script.py
- Install packages:   colab install -s gpu-box torch transformers peft trl datasets
- Copy results back:  colab download -s gpu-box REMOTE LOCAL
- Check my balance:   colab usage

Rules: run anything that needs a GPU there, never on my laptop. Download the results before you stop the session, because the machine is deleted. When the job is done, run `colab stop -s gpu-box` and tell me how many units it used.
```

## Don't burn your units

- The GPU costs units while the session is open, even when nothing runs. **Always finish with `colab stop -s gpu-box`.**
- For one script, use `colab run --gpu L4 train.py`. It starts the machine, runs the file and shuts down by itself.
- Save checkpoints to Google Drive (`colab drivemount`). A runtime can be cut off.
- Free trials of the plan may not include the Colab units.

## Sources

- Colab CLI: [pypi.org/project/google-colab-cli](https://pypi.org/project/google-colab-cli/)
- Measured unit rates: [flaviocopes.com/google-colab](https://flaviocopes.com/google-colab/)
- Colab questions and limits: [research.google.com/colaboratory/faq.html](https://research.google.com/colaboratory/faq.html)
