# MAC: Xcode and the iOS Simulator on your Windows PC (WSM setup)

From the reel: *"Before you buy a Mac for iOS, try this free tool."*

**WSM** (Windows Subsystem for macOS) runs a macOS virtual machine in the background and shows each Mac app in its own window on your Windows desktop, with its own taskbar icon. The project lists Xcode workflows and iOS Simulator support. It is free and open source (Apache-2.0): [github.com/mxhm11cr/WSM](https://github.com/mxhm11cr/WSM).

> It is still in development. The developer says hardware and app support vary, so test it before you plan a project around it.

## 1. Check your PC first (2 minutes)

| You need | How to check |
|---|---|
| Windows 10 21H2 or newer, or Windows 11 | Press `Win + R`, type `winver` |
| An Intel or AMD x64 CPU (ARM64 works but is much slower) | Settings → System → About → System type |
| Virtualization on | Task Manager → Performance → CPU → "Virtualization: Enabled" |
| Windows Hypervisor Platform on | Start → "Turn Windows features on or off" → tick **Windows Hypervisor Platform**, then restart |
| About 20 GB free on an SSD, plus room for the download | File Explorer → This PC |

If virtualization says Disabled, turn on Intel VT-x or AMD SVM in your BIOS/UEFI settings.

## 2. Pick your setup by memory

| Your PC's RAM | What to run | Give the macOS runtime (WSM Settings) |
|---|---|---|
| 8 GB | Light Mac apps only. Xcode will be tight. | Leave at least half for Windows |
| 8 to 12 GB | Xcode **without** the iOS Simulator | About 4 GB |
| 16 GB or more | Xcode **with** the iOS Simulator | At least 8 GB, and 6 or more CPU cores |

These numbers come from the WSM project page. Big projects and several simulator devices need more.

## 3. Install (40 to 60 minutes the first time)

1. Download `WSM-Setup-0.2.6.exe` from the [releases page](https://github.com/mxhm11cr/WSM/releases).
2. Run it and pick where to install.
3. Open WSM and follow the setup wizard. It downloads macOS from Apple (the installer does not include it).
4. Add an app from the WSM library, or open a `.dmg`, `.pkg` or `.app` from File Explorer.

The developer estimates 40 to 60 minutes for the first setup on an SSD. A slow drive or an ARM PC can take much longer.

## 4. Get Xcode and the simulator running

1. In WSM Settings, set the memory and CPU from the table above.
2. Install Xcode inside macOS. WSM handles Xcode's first-launch components and license step.
3. Open Xcode, then **Xcode → Open Developer Tool → Simulator**, and pick one iPhone.
4. Keep to one simulator device at a time unless you have more than 16 GB.

Your Windows drives show up inside macOS under `~/Windows`, so you can keep your project on Windows.

## What the developer measured (version 0.2.6)

| | Before | Now |
|---|---|---|
| App window streaming | About 30 fps | About 60 fps |
| Key press to screen | About 200 ms | 31 ms |
| Click to screen | – | About 29 ms |

These are the developer's own measurements, not ours.

## Before you rely on it

- **Apple's licence:** macOS is licensed to run on Apple hardware. Running it on a PC is outside those terms, so read them and decide for yourself, and don't use this for work your company or clients depend on.
- **Shipping to the App Store** still needs an Apple Developer account. Test a full build and upload before you count on this.
- Some apps don't work yet; it depends on the app and your hardware.

Source: [WSM on GitHub](https://github.com/mxhm11cr/WSM). Checked 2026-12-09.
