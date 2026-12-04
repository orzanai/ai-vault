# HANDOFF: end a long Claude Code session without losing what failed

From the reel: *"Stop using /compact. Your Claude session needs a handoff file."*

Three hours into a session, Claude starts retrying fixes that already failed. `/compact` frees up context by summarising the conversation, but the Claude Code docs say it plainly: *"detailed instructions from early in the conversation may be lost."* The list of dead ends is exactly that kind of detail.

The fix: before you stop, Claude writes **HANDOFF.md**. Then you `/clear` (a new conversation with empty context) and the fresh session reads the file.

---

## Step 1: install the /handoff skill (one file)

Create `.claude/skills/handoff/SKILL.md` in your project (or `~/.claude/skills/handoff/SKILL.md` to have it in every project) and paste:

```markdown
---
name: handoff
description: Write HANDOFF.md so a fresh session can pick up this work. Use before /clear, or when a long session keeps retrying fixes that already failed.
disable-model-invocation: true
---

Write HANDOFF.md in the project root (overwrite it if it exists). Keep it under 60 lines, plain and specific. Use exactly these sections:

## Goal
What we are trying to achieve, in one or two sentences.

## Status
Where things stand right now: what works, what is broken, the exact error if there is one.

## Files
The files that matter for this task, one line each on why.

## Changed
What we changed in this session and why.

## Failed · DO NOT REPEAT
Every approach that failed. For each one: what we tried, what happened, and why it doesn't work.
Be concrete ("null check in parseConfig(): the bug is upstream, in loadEnv()"), not vague ("tried some fixes").

## Next step
The single next action, specific enough to start without asking me anything.

Then tell me: "HANDOFF.md is ready. Run /clear and paste the restart prompt."
$ARGUMENTS
```

Type `/handoff` and Claude writes the file. You can add a note, for example `/handoff focus on the auth bug`.

## Step 2: clear and restart

```
/clear
```

Then paste the **restart prompt**:

```
Read HANDOFF.md and check the current state of every file it lists.
Don't retry anything under "Failed · DO NOT REPEAT" unless you find new evidence that it can work.
Then continue from the next step, and tell me in one line what you're about to do first.
```

## When to use it
- The same bug is back for the third or fourth time.
- Claude suggests a fix you already rejected.
- You're stopping for the day and want tomorrow's session to start where you left off.
- Context is close to full and you'd rather start clean than compact.

## Honest notes
- `/compact` isn't bad. It's still the right call for continuity on a short task, and you can steer it: `/compact focus on the failed fixes and why` keeps more of what matters.
- `/clear` doesn't delete your old conversation. You can get back to it with `/resume`.
- HANDOFF.md is only as good as what's in it. Skim the "DO NOT REPEAT" section before you clear.
- Rules that should apply to every session belong in `CLAUDE.md`, not in the handoff file.
- Add `HANDOFF.md` to `.gitignore` if you don't want it in your repo.
- Claude Code needs a paid Claude plan.

Sources: Claude Code docs ([commands](https://code.claude.com/docs/en/commands), [how Claude Code works](https://code.claude.com/docs/en/how-claude-code-works), [skills](https://code.claude.com/docs/en/skills)).

Follow [@orzan.ai](https://instagram.com/orzan.ai). The next free one drops soon.
