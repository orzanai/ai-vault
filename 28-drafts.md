# DRAFTS: turn off Claude-drafted feedback in Claude Code

From the reel: *"Before your next Claude Code session, flip this 1 setting."*

Since version 2.1.238, Claude Code can write feedback reports to Anthropic for you. It uses a tool called `SendFeedback`, and it drafts a report when:

- a tool or command keeps failing,
- it can't help with something you asked for,
- you point out a mistake it made, or it notices one,
- you ask it to file feedback.

The draft shows up as a card above your prompt. Anthropic's docs say **nothing is sent until you send it yourself**. The drafts are saved on your machine in `~/.claude/feedback/drafts/`.

Below are the three ways to change this. Pick the one that fits you.

## 1. Just you: turn it off for good (30 seconds)

1. In Claude Code, type `/config`.
2. Find **Claude-drafted feedback**.
3. Set it to `off`.

This saves `"feedbackDrafts": "off"` in your user settings (`~/.claude/settings.json`). Claude can no longer write drafts. The row stays in `/config`, so you can turn it back on later.

Or write it in the file yourself:

```json
{
  "feedbackDrafts": "off"
}
```

Want the drafts but not the cards? Use `"quiet"` instead. Claude still drafts, but you only see a count in the prompt footer, and you read them in `/feedback`.

| Value | What happens |
|---|---|
| `"notify"` | The default. A card appears above your prompt for each draft, up to 3 per session. |
| `"quiet"` | Drafts are saved with no card. Only a count shows in the footer. |
| `"off"` | Claude Code removes the tool. No drafts at all. |

Note: Claude Code ignores this key in project and local settings. It has to be in your **user** settings (or your company's managed settings).

## 2. One session only

Start Claude Code with the variable set:

```bash
CLAUDE_CODE_SEND_FEEDBACK=0 claude
```

Drafting is off for that session only. Your saved setting stays as it is.

## 3. Your whole team (admins)

Put `feedbackDrafts` in your **managed settings**. A managed value wins over each person's own setting, and their `/config` row shows your value.

```json
{
  "feedbackDrafts": "off"
}
```

## Check what is already queued

Run `/feedback` with nothing after it. You see every draft from all your sessions, including ones you dismissed. For each one you can edit it, send it, or discard it.

- **Send feedback, report only** leaves the conversation out.
- Discarding deletes the draft from your machine.
- Drafts you leave alone expire after 30 days. The queue holds 10 at most, and the oldest goes first.

When you send a draft, it includes your title and details, your Claude Code version, OS and model, and the session ID. The conversation is only included if you choose to attach it on the review screen. Sending from the card never includes it.

## Where it is already off

You don't need to do anything in these cases. The tool is left out of:

- `claude -p` runs and Agent SDK sessions,
- cloud sessions,
- sessions on Amazon Bedrock, Google Cloud or Microsoft Foundry, or through an LLM gateway with its own key,
- sessions where `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` or `DISABLE_FEEDBACK_COMMAND=1` is set,
- organizations with Zero Data Retention or the HIPAA setup.

## A note on tokens

A Hacker News thread claimed the drafts burn your tokens. One commenter said a draft uses only a tiny number of tokens, but nobody in the thread measured it. We don't have a number either, so we're not putting one here.

Sources: [Claude Code docs, SendFeedback tool behavior](https://code.claude.com/docs/en/tools-reference#sendfeedback-tool-behavior) · [feedbackDrafts setting](https://code.claude.com/docs/en/settings-reference#feedbackdrafts) · [Week 35 release notes](https://code.claude.com/docs/en/whats-new/2026-w35). Checked 2026-12-09.
