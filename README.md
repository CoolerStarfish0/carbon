# Carbon for Windows

[**Download Carbon.exe**](https://github.com/CoolerStarfish0/carbon/raw/refs/heads/main/Carbon.exe) · [Setup & controls](https://coolerstarfish0.github.io/carbon/) · [SHA-256](SHA256.txt)

Carbon is a local Windows assistant for Blender, Minecraft Java single-player, and common desktop shortcuts. Its built-in commands run without an AI model.

**0.1.1** improves quick F8 and Esc taps, shows which way you’ll turn before running a sequence, and accounts for time spent processing commands between movement steps.

![Carbon for Windows showing Blender, Minecraft and desktop skills](carbon.png)

## First run

1. Download the single executable on Windows 10 or 11 x64 with .NET Framework 4.8. The early build is unsigned. Review the file and publisher before running it.
2. Open **Carbon.exe** and choose a skill. Clicking an example puts it in the message box. Press Enter to submit.
3. For optional chat, run [Ollama](https://ollama.com/) locally with an installed model, then choose **Settings → Refresh**. Carbon prefers `qwen3.5:2b` when present. There are no automatic model downloads.

## Try it

| Type this | What happens |
|---|---|
| Make a bouncing blue ball in Blender | Creates a new project in Documents → Carbon → Blender. Open the file and press Space. |
| Add a ball in Blender | In an English Blender window, hover over the 3D viewport in Object Mode and press F8. Carbon inserts a mesh via the F3 menu. |
| In Minecraft, walk forward for 3 seconds, turn right, then jump | Review the steps. Switch to an English Java single-player world, close menus, and press F8. |
| Explore in Minecraft for 15 seconds | Walks and tries jumping or turning if the view stops changing. |
| Open Calculator | Asks Windows to open the calculator. |

Blender Studio requires a desktop or portable copy of Blender 4 or 5. Choose **Settings → Locate Blender** if the Microsoft Store build blocks background jobs.

## Keep control

**Esc** stops a task. Switching away interrupts input. Start in a safe area in a backup world. Minecraft controls are experimental, use key and mouse events, and may vary with your setup. Mining and placing can change the world. Carbon does not recognize hazards or play through survival goals. There is no multiplayer mode.

Exploration compares small screen samples in memory. Carbon does not send them to a model. Chat uses the local Ollama endpoint. History is kept on the PC and can be disabled or cleared in Settings.

This repository distributes the desktop build and website. Apple silicon and Intel Mac builds are planned.
