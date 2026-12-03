# PANEL: turn your old Android into a second screen for your computer (PhoneBox)

From the reel: *"Before you sell your old Android for $20, plug it into your computer."*

PhoneBox is a free, open-source app (MIT license) that turns an old Android phone into a desk panel next to your laptop: PC stats, music, timers, your Claude limit, and Claude Code permission prompts you can answer from the phone. Windows, macOS and Linux. No root, no account, no cloud.

GitHub: **github.com/ersinkoc/phonebox** · live demo: **ersinkoc.github.io/phonebox**

---

## What you need
- An Android phone on **Android 5 or newer** (6+ recommended)
- A Windows, macOS or Linux computer
- For USB: a data cable and USB debugging. For Wi-Fi: neither.

## Step 1: install the desktop agent
Read the script first (it's linked in the README), then run it.

**macOS or Linux** (as your normal user):
```sh
curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash
```

**Windows 10/11** (normal PowerShell):
```powershell
irm https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.ps1 | iex
```

Setup downloads the latest release, checks its checksum and opens the settings page at `http://127.0.0.1:8765`.

**Or let Claude Code do it.** Open Claude Code in any folder and paste:
```
Install PhoneBox from github.com/ersinkoc/phonebox on this computer. Read setup.sh (or setup.ps1 on Windows) and tell me what it does before you run it. Then help me pair my Android phone over USB.
```

## Step 2: connect the phone
- **USB:** on the phone, turn on Developer options → USB debugging, plug in a data cable and accept the prompt. Setup can install the phone app for you.
- **Wi-Fi only:** install the APK from the latest GitHub release. On the settings page, turn on *General → Wi-Fi & Tailscale → Let the phone connect without the USB cable*, save, restart, then choose *Pair a phone over Wi-Fi* and scan the QR code.

The phone app is not in any app store. Only install it from the GitHub releases page.

## Step 3: the 3 pages I'd set up first
In the settings page, open **Pages**, pick a template, drag widgets around, then **Save**.
1. **AI quotas:** your Claude usage, reset time and burn-rate forecast.
2. **Sessions:** your live Claude Code sessions. Turn on permission prompts to tap **Allow** or **Deny** from the phone.
3. **System:** CPU, RAM, disk and network at a glance.

Swipe or use the volume keys to switch pages.

## Honest notes
- **Windows warning:** the release agents aren't code-signed yet, so SmartScreen or your antivirus may warn you. That's expected per the README.
- **USB debugging:** only authorise it on computers you trust.
- **Claude Code itself needs a paid Claude plan.** PhoneBox is free.
- The screens in my reel were recreated with demo data. The real app looks a bit different and has 147 widgets and 30 templates.

Follow [@orzan.ai](https://instagram.com/orzan.ai). The next free one drops tomorrow.
