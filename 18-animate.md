# ANIMATE: my exact Claude Code setup for animated reels (no After Effects)

From the reel: *"No After Effects, no editor. Claude Code animated everything you're watching."*

Every reel on my page is code. I describe the shot in plain words, Claude Code writes it as a **Remotion** animation (React code that turns into video), renders it, checks the frames for problems and fixes them. My last reel was about 700 lines of code and 1,101 frames, and I never opened an editor.

This is the whole setup: what to install, my 4 prompts, and the check loop that catches overlapping text before you post.

---

## What you need
- **Claude Code** (any paid Claude plan)
- **Node.js** (the current LTS version, from nodejs.org)
- A Mac or Windows laptop. No GPU and no editing software.

## Step 1: set it up (about 5 minutes)
Run these in your terminal, one at a time:

```
npx create-video@latest --yes --blank --no-tailwind my-reels
```
That makes a blank Remotion project and installs everything it needs. Then:

```
cd my-reels
npx skills add remotion-dev/skills
```

That last line installs **Remotion's official skills**, so Claude knows how Remotion really works instead of guessing.

**Optional but worth it:** 900+ ready-made animated pieces (captions, transitions, text effects). Open Claude Code in the folder and type:

```
/plugin install remocn --marketplace Remocn/remocn
```

**Optional, for sound effects:** earshot makes whooshes, hits and clicks from a description in words.

```
pip install "earshot @ git+https://github.com/Leonxlnx/earshot"
```

Then start Claude Code in the `my-reels` folder (`claude`).

---

## Prompt 1: your style, set once
Every reel looks like it belongs to the same page because Claude reads this file first. Change the brackets.

```
Create STYLE.md for my reels and follow it in every video from now on:
- Format: 1080x1920, 30 fps, vertical reel.
- Look: [dark navy background, one bright accent color, bold sans-serif text].
- Motion: smooth eased moves, nothing static for more than a second,
  cuts and big moves land on the beat.
- Text: big, high contrast, max 6 words on screen at once.
- Safe zone: nothing important in the top 220px, the bottom 400px,
  or the right 160px (Instagram covers those with buttons and captions).
Keep it short. Show me the file.
```

## Prompt 2: one sentence becomes a shot
This is the line from the reel: every shot starts as one sentence.

```
Using Remotion and my STYLE.md, make a new composition called Shot1, 4 seconds long.
On screen: [a speed gauge whose needle swings from 1x to 10x, the number
slams in big when it lands].
Animate it with springs and easing, not linear moves. Add a small camera push-in.
Then open it in Remotion Studio (npx remotion studio) so I can watch it.
```

Change the bracket to anything you can picture: a counter racing to 4,161, a phone screen filling with notifications, a timeline building itself. Ask for changes in plain words ("slower", "bigger number", "make the needle overshoot and settle").

## Prompt 3: the check loop (the part that saves you)
This is what "it renders all the frames and checks them" means. Claude looks at its own frames like a viewer would.

```
Check Shot1 before I render it:
1. Render a still every 0.5 seconds with `npx remotion still Shot1 out/check-<n>.png --frame=<n>`.
2. Open each image and look at it. List every problem: text overlapping other text,
   anything cut off at the edges, text inside the safe zone from STYLE.md,
   text that's hard to read, frames where nothing moves.
3. Fix each problem in the code, then render the stills again and check them again.
4. Repeat until a full pass finds nothing. Tell me what you fixed.
```

## Prompt 4: put it on the beat
If you already know the song you'll add in Instagram:

```
My music is [110] BPM and the drop hits at [5.8] seconds.
Move every cut and every big motion in this video onto a beat
(one beat = 60 / BPM seconds), and make the biggest moment land on the drop.
Keep the video silent: I'll add the music in Instagram.
```

Don't know the BPM? Search the song name + "BPM", or tap along in any free BPM tapper.

## Render it
```
npx remotion render Shot1 out/shot1.mp4
```
Join shots into one reel by asking: *"Make a composition called Reel that plays Shot1, Shot2 and Shot3 back to back with a quick whip transition between them."*

---

## Honest notes
- **Your first reel takes longer.** Expect a few hours while you and Claude learn your style. Once STYLE.md is good, I make one reel a day.
- **You're still the director.** Claude writes and fixes the code, but you decide what looks good. Watch every version and say what's off in plain words.
- **Remotion's license:** free for individuals and companies of up to 3 people. Bigger companies need a paid company license (remotion.dev/license).
- **Voice and captions:** record your voice on your phone, drop the file in the `public` folder and ask Claude to add it with captions synced to your words.
- **Always read what it changed** if something looks off. Ask it to explain the code in plain words.

Follow [@orzan.ai](https://instagram.com/orzan.ai). The next free one drops tomorrow.
