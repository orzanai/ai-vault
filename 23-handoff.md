# HANDOFF: stop paying your AI to make the same mistake twice

From the reel: *"Stop paying your AI to make the same mistake twice."*

Three hours into a session, the AI starts retrying fixes that already failed. Part of that is **context rot**: Chroma tested 18 models (GPT-4.1, Claude 4, Gemini 2.5, Qwen3 and more) and found that *"model performance consistently degrades with increasing input length."* Then the session hits its limit and compacts: it swaps the history for a summary. The summary keeps what you asked for, but details, like which fixes already failed, can get lost.

The fix works in any AI tool. Before you stop, the AI writes a **HANDOFF** file. A fresh session reads it first.

---

## Step 1: the handoff prompt (any AI)

Paste this at the end of a long session, in Claude, ChatGPT, Codex, Cursor or anything else:

```
Before we stop, write a handoff file called HANDOFF.md (or a single message I can copy, if you can't write files).
Keep it under 60 lines, plain and specific. Use exactly these sections:

## Goal
What we are trying to achieve, in one or two sentences.

## Status
Where things stand: what works, what is broken, the exact error if there is one.

## Files
The files that matter for this task, one line each on why.

## Changed
What we changed in this session and why.

## Failed · DO NOT REPEAT
Every approach that failed. For each one: what we tried, what happened, and why it doesn't work.
Be concrete ("null check in parseConfig(): the bug is upstream, in loadEnv()"), not vague ("tried some fixes").

## Next step
The single next action, specific enough to start without asking me anything.
```

## Step 2: the restart prompt (fresh session)

Open a **new** session (new chat, new thread, or clear the old one) and paste:

```
Read HANDOFF.md first and check the current state of every file it lists.
Don't retry anything under "Failed · DO NOT REPEAT" unless you find new evidence that it can work.
Then continue from the next step, and tell me in one line what you're about to do first.
```

In a chat app without file access, paste the handoff text itself under the restart prompt.

---

## Setup per tool

### Claude Code: make it one command, `/handoff`
Create `.claude/skills/handoff/SKILL.md` in your project (or `~/.claude/skills/handoff/SKILL.md` for every project):

```markdown
---
name: handoff
description: Write HANDOFF.md so a fresh session can pick up this work. Use before /clear, or when a long session keeps retrying fixes that already failed.
disable-model-invocation: true
---

Write HANDOFF.md in the project root (overwrite it if it exists). Keep it under 60 lines, plain and specific.
Use exactly these sections: Goal, Status, Files, Changed, Failed · DO NOT REPEAT (what we tried, what happened, why it fails), Next step.
Then tell me: "HANDOFF.md is ready. Run /clear and paste the restart prompt."
$ARGUMENTS
```

Type `/handoff`, then `/clear`, then paste the restart prompt. `/clear` doesn't delete the old conversation: `/resume` brings it back.

### Codex: let it find the file on its own
Codex reads `AGENTS.md` automatically. Add one line to the `AGENTS.md` in your repo:

```
If HANDOFF.md exists, read it before anything else. Never retry an approach listed under "Failed · DO NOT REPEAT" without new evidence.
```

Use the Step 1 prompt to write the file, then start a new Codex session. It picks the handoff up by itself.

### ChatGPT (and other chat apps)
Paste the Step 1 prompt, copy the handoff it writes, start a **new chat**, and paste the restart prompt with the handoff under it. If you use Projects, you can save the handoff as a project file instead.

---

## When to use it
- The same bug is back for the third or fourth time.
- The AI suggests a fix you already rejected.
- You're stopping for the day and want tomorrow's session to start where you left off.
- The session is close to its limit and you'd rather start clean than compact.

## Honest notes
- Compacting isn't bad. On a short task it's the right call, and in Claude Code or Codex you can steer it (for example `/compact focus on the failed fixes and why`).
- The handoff is only as good as what's in it. Skim the "DO NOT REPEAT" section before you start the new session.
- Rules that apply to every session belong in `CLAUDE.md` / `AGENTS.md`, not in the handoff.
- Add `HANDOFF.md` to `.gitignore` if you don't want it in your repo.

Sources: [Chroma, "Context Rot" (2025)](https://www.trychroma.com/research/context-rot) · [Claude Code commands](https://code.claude.com/docs/en/commands) · [Claude Code skills](https://code.claude.com/docs/en/skills) · Codex CLI docs (`/compact`, `AGENTS.md`).

Follow [@orzan.ai](https://instagram.com/orzan.ai). The next free one drops soon.
