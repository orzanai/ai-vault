# CLEAN: find the gigabytes your AI and coding tools left on your disk

From the reel: *"I let Claude clean my Mac. It found 191 GB I didn't know I had."*

My Mac's storage panel said coding tools used 6.63 GB. One prompt in Claude Code found the rest: 156 GB of AI models I had tried once, plus old project files and simulators that no longer run. Storage went from 716 GB used to 512 GB. The scan took 4 minutes and deleted nothing until I picked.

## 1. The prompt (Mac)

Open a terminal, start Claude Code in a folder you trust, and paste:

```
Find out what is using space on my Mac. Look in hidden folders too, like ~/.cache, ~/Library/Caches, ~/Library/Developer, ~/.ollama and package manager caches. Group everything by the app or tool that left it there, with the size of each. Then tell me which ones are safe to remove and what I would lose. Do not delete anything until I pick.
```

It works with any coding agent that can run shell commands. The last sentence is the important one: keep it.

## 2. The prompt (Windows)

```
Find out what is using space on my PC. Look in hidden folders too, like %USERPROFILE%\.cache, %USERPROFILE%\.ollama, %LOCALAPPDATA%, %APPDATA% and package manager caches. Group everything by the app or tool that left it there, with the size of each. Then tell me which ones are safe to remove and what I would lose. Do not delete anything until I pick.
```

## 3. Where the space usually hides

Check these yourself first if you want a quick look. Sizes are from my Mac; yours will differ.

| Tool | Mac / Linux | Windows | On my Mac |
|---|---|---|---|
| Hugging Face models | `~/.cache/huggingface/hub` | `%USERPROFILE%\.cache\huggingface\hub` | 127 GB |
| LM Studio models | `~/.lmstudio/models` (older installs: `~/.cache/lm-studio/models`) | `%USERPROFILE%\.lmstudio\models` | 15 GB |
| Ollama models | `~/.ollama/models` | `%USERPROFILE%\.ollama\models` | 14 GB |
| Old iOS simulators (Mac only) | `~/Library/Developer/CoreSimulator/Devices` | – | 3.1 GB |
| Xcode build files (Mac only) | `~/Library/Developer/Xcode/DerivedData` | – | – |
| `node_modules` in old projects | inside each project folder | inside each project folder | about 11 GB |
| npm cache | `~/.npm/_cacache` | `%LOCALAPPDATA%\npm-cache` | – |
| pip cache | `~/Library/Caches/pip` (Linux: `~/.cache/pip`) | `%LOCALAPPDATA%\pip\Cache` | – |
| Docker images and volumes | run `docker system df` | run `docker system df` | – |

To see one folder's size on Mac or Linux: `du -sh ~/.cache/huggingface/hub`

## 4. Pick by what you would lose

| Pile | What you lose | My call |
|---|---|---|
| AI models you tried once | Nothing but the download time. You can pull any model again. | Deleted |
| Simulators that no longer run | Nothing. | Deleted |
| `node_modules` in old projects | A reinstall (`npm install`) the next time you open the project. | Deleted |
| Package manager caches | Slower first install next time. | Your choice |
| Chat history and agent logs | The history itself. It does not come back. | Kept |
| Anything with unsaved work | The work. | Kept |

## 5. Two things I learned the hard way

- **It deleted `node_modules` in every project, including ones I was using that day.** I had to run `npm install` again in three of them. Tell it which projects are active before you pick.
- **macOS and Claude count differently.** Claude measured 191 GB freed; the storage panel showed 204 GB less. The two are measured in different ways, so don't expect your totals to match either.

## Safer removal commands

Use the tool's own command when it has one, instead of deleting folders by hand:

```
ollama list            # then: ollama rm <model>
huggingface-cli scan-cache    # then: huggingface-cli delete-cache
xcrun simctl delete unavailable
docker system prune
npm cache clean --force
```

Measured on my own Mac on 2026-12-10 with Claude Code. Your numbers will differ.
