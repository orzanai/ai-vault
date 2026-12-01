# LIMIT: make your $20 Claude plan last (Sonnet works, Opus advises)

From the reel: *"Your $20 Claude plan keeps hitting the limit? Try this."*

When Opus does every job (reading files, fixing typos, renaming things), your usage burns fast. Claude Code can split the work: **Sonnet does the work, and Opus sits next to it as an advisor**. Sonnet can call Opus at the hard moments, like making a plan, an error that keeps coming back, or a final check.

---

## Step 1: the two commands
Inside Claude Code:

```
/model sonnet
/advisor opus
```

You'll see the advisor set to Opus. It's saved for your next sessions too.

- Turn it off: `/advisor off`
- Use it for one session only (doesn't change your saved setting): `claude --advisor opus`
- Rule: the advisor has to be as strong as the main model or stronger. Sonnet with an Opus advisor works. Opus with a Sonnet advisor doesn't.

Official docs: code.claude.com/docs/en/advisor. Anthropic marks the feature as experimental, so it may change.

## Step 2: check your usage
```
/usage
```
It shows what you've used, including advisor calls. Check it before and after a big task so you learn what your work really costs.

## Step 3: habits that save the most
- **`/clear` when you switch tasks.** A fresh conversation is cheaper than dragging an old one along.
- **`/compact` in long sessions.** It summarises the conversation so every new message re-reads less.
- **Give it the file names.** "Fix the bug in `cart.py`" is cheaper than "find the bug somewhere".
- **Cheap helpers for searching.** Make a subagent file in `.claude/agents/` with `model: haiku` in its header, and send big "search the codebase" jobs to it.

## My real test
I gave Claude Code the same two coding jobs both ways and compared the cost Claude Code reports for each run (API-equivalent cost, not plan %):

| Job | Opus alone | Sonnet + Opus advisor |
|---|---|---|
| Small: fix 4 bugs, add a receipt + CLI + tests | $0.52 (avg of 2) | $0.29 (avg of 4), **−45%** |
| Hard: a spreadsheet engine, 21 tricky tests, several files | $0.74 | $0.46, **−38%** |

Every run passed every test.

## Honest notes
- **The advisor isn't free.** Each time Sonnet asks Opus, Opus reads the whole conversation. In my runs Sonnet finished on its own and never needed to call it. When I forced one call on a small job, that one call cost more than doing the whole job with Opus. So **don't tell Claude to ask the advisor all the time.** Let Sonnet decide.
- **When to use Opus alone:** very hard design decisions, a bug Sonnet has failed on several times, or work where you want the strongest model on every step.
- **Small test:** 2 jobs, 9 runs. Your results will vary by task.

Follow [@orzan.ai](https://instagram.com/orzan.ai). The next free one drops tomorrow.
