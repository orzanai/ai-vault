# SLOP: no-slop UI rules for your CLAUDE.md

From the reel: *"Stop shipping AI slop UI."*

Ask an AI for a dashboard and you get the same page every time: a purple gradient, a glowing blob, a pulsing LIVE dot, cards inside cards and an emoji on every heading. The original list of these "UI smells" is by **birep**: [LLM UI Smells & How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb). It reached number one on Hacker News. Below is the short version, plus a block you can paste into your project.

## Why it happens

1. **The model picks the most likely design.** Left alone, it lands on the average of the thousands of template pages it learned from.
2. **Flashy answers were rewarded.** People rating answers quickly picked the ones that looked high-effort at a glance.
3. **Your prompt ends up on the page.** Say "this runs in the browser" and you get "100% client-side processing" in the header.

## The 8 tells

| # | Tell | What to do instead |
|---|---|---|
| 1 | Tiny monospace labels above every heading (`// 01 — SYSTEM STATUS`) | Delete them. The heading already says what the section is. |
| 2 | Your prompt or tech stack printed in the UI ("Built with React + Tailwind") | Read every string as the user. If they don't care, delete it. |
| 3 | LIVE / ACTIVE / VERIFIED badges and pulsing dots on things that never change | Only show a badge for a real, unusual state (error, offline, syncing). |
| 4 | Purple-to-pink gradients and glowing background blobs | Neutral colours plus one accent colour that means something. |
| 5 | Cards inside cards inside cards | Use spacing, dividers and type size to separate things. |
| 6 | An emoji on every heading and button | No emoji in UI. If you need an icon, use one icon set. |
| 7 | Hype copy ("Unleash", "Supercharge", "Elevate") | Plain words that say what the screen does. |
| 8 | The "tasteful" fix: cream background, fancy serif, terracotta accent | Match the look to the product, not to the other trend. |

## Paste this into your CLAUDE.md (or AGENTS.md, .cursorrules)

```
## UI rules: no AI slop
Every visual choice needs a reason: it shows state, shows hierarchy, or points at the next action. If it has no reason, cut it.
- No small monospace "eyebrow" labels or decorative // prefixes above headings.
- Never put implementation details, the tech stack or my instructions into user-facing text.
- Status badges only for non-default states (error, offline, syncing). Nothing pulses unless work is in progress.
- No purple/indigo defaults, no decorative gradients, no glowing blobs. Neutral palette plus one accent colour.
- Don't nest bordered cards. Separate content with spacing, dividers and type size.
- No emoji in headings, buttons or navigation. Use one consistent icon set, only where it adds meaning.
- Copy is plain and literal. Banned words: unleash, supercharge, elevate, empower, seamless, cutting-edge.
- Don't swap one trend for another (cream + serif + terracotta). Match the style to the product and its users.
Before you finish a screen, list every decorative element and the reason it exists. Remove the ones without a reason.
```

## Ship checklist

- [ ] Every animation, gradient and border shows state or hierarchy.
- [ ] No labels that only make it look "technical".
- [ ] Badges only for unusual states.
- [ ] No tech stack or prompt text visible to users.
- [ ] Copy uses plain verbs and nouns.
- [ ] Layout separated by space and type, not by boxes.
- [ ] No emoji in the UI.

Credit: the list, the film-director rule and the checklist come from [birep's gist](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb). This page is a short summary in our own words.
