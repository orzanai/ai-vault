# SKILLS: make Claude Code actually read the skills you use

From the reel: *"Everyone's installing hundreds of Claude skills. Nobody checks how many Claude actually reads."*

Claude Code puts a listing of every skill's name and description into context on every turn. That listing has a budget: 1% of the model's context window. When your skills don't fit, Claude Code keeps every name but drops descriptions, starting with the skills you invoke least. A skill with no description is one Claude almost never picks on its own, because the description is what it matches your request against.

On my setup, Claude fully read 64 of 244 skills. The other 180 were listed by name only.

## 1. Check yours (2 minutes)

Run these at the Claude Code prompt:

```
/context
```

The Skills row shows the listing's size after the budget is applied, so it matches what the model actually receives. If it sits right at 1% of your context window, you are over budget and descriptions are being dropped.

```
/doctor
```

Shows an estimate of the listing's context cost and its biggest contributors.

```
/skill-doctor
```

Shows what each skill costs and how often you actually invoke it, and flags skills that have never been used. Start with the ones that cost the most.

## 2. Your budget by context size

| Context window | 1% listing budget |
|---|---|
| 200K tokens | about 2,000 tokens |
| 1M tokens | about 10,000 tokens |

On a 200K model the budget fills five times faster, so the trim below matters even more.

## 3. Set rarely used skills to name-only

Add `skillOverrides` to your settings (`~/.claude/settings.json` for all projects, or `.claude/settings.local.json` for one). Each key is a skill name:

```json
{
  "skillOverrides": {
    "csv-clean": "name-only",
    "sql-review": "name-only",
    "old-experiment": "off"
  }
}
```

Replace the names with your own skills from `/skill-doctor`. The four values:

| Value | Listed to Claude | In `/` menu |
|---|---|---|
| `"on"` | Name and description | Yes |
| `"name-only"` | Name only | Yes |
| `"user-invocable-only"` | Hidden | Yes |
| `"off"` | Hidden | Hidden |

A skill not in `skillOverrides` counts as `"on"`. You can also set these without editing JSON: open `/skills`, highlight a skill, press `Space` to cycle its state, then `Esc` to save.

Name-only skills still work when you call them yourself with `/skill-name`. They just stop competing for description space.

### Settings for a 200K context

Keep about 20 skills `"on"`: the ones you want Claude to pick by itself every week. Set everything you only call by hand to `"user-invocable-only"`, and the rest to `"name-only"` or `"off"`.

### Settings for a 1M context

You can keep more `"on"`, but the cut still starts once the listing passes 1%. Use `/context` after each change and stop when the Skills row drops below the budget.

## 4. One catch: plugin skills

`skillOverrides` does not apply to skills that come from a plugin. To cut those, disable or uninstall the plugin from the `/plugin` menu.

## 5. Other levers

- **Raise the budget:** set `skillListingBudgetFraction` in settings, for example `0.02` for 2%. It costs that much context on every turn.
- **Shorten descriptions at the source:** put the key use case first. Each entry is capped at 1,536 characters no matter the budget.

The rule I ended with: 20 sharp skills beat 200 blurry ones.

## Sources

- Claude Code docs, Skills: "Skill descriptions are cut short" and "Override skill visibility from settings" (code.claude.com/docs/en/skills)
- Measured on my own setup with `/context` on 2026-12-15. Your numbers will differ.
