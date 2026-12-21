<p align="center"><img src="logo.svg" width="96" alt="PageForge logo"></p>

# PageForge for Windows

PageForge keeps the app you're using fast. Apps you haven't touched in a while lend their RAM to the one in front of you, and background apps that fill the processor give way to it. It sits next to the clock, starts with Windows and runs on your own PC, with no account and no cloud.

## Download

**[Download PageForge 1.16.2 for Windows (.msi, 9 MB)](https://github.com/mirazihsan21-web/PageForge-for-Windows/releases/latest/download/PageForge-1.16.2-win64.msi)**

The installer is not signed yet. Windows may show *"Windows protected your PC"*: click **More info**, then **Run anyway**. On PCs with Smart App Control switched on, Windows blocks unsigned installers completely; PageForge will be in the Microsoft Store later.

SHA-256: `bf00150731e688d75417238e4fb8d3f4fcdb3c7822b3fdaa9471c88ea6754096`

## What it does

- **Idle apps lend their RAM.** When less than 40% of RAM is free, the app you haven't used for longest gives its memory up, then the next. Nothing closes and nothing is lost.
- **Busy apps give way.** When the processor is 85% full or more, a background app that takes a large share gets a priority just below normal, and returns to full speed the moment you go to it.
- **Come back, and it's ready.** Switching back to an app loads its memory ahead.
- **Left alone:** the app in front, apps used in the last 5 minutes, apps playing sound, full-screen games and films, programs run as administrator, parts of Windows, and any app you untick.

For developers, PageForge also includes a Redis-compatible cache that runs as a Windows service and compresses cold values instead of deleting them.

## Measured

On a 16 GB Windows 11 laptop with test programs, the slowest 1% of the steps of the app in use:

| Situation | Windows alone | With PageForge |
|---|---|---|
| Another program suddenly takes all the free RAM | 4.3 ms | 0.09 ms |
| Another app fills every processor core (multi-process apps, like browsers) | 14–16 ms | 3–4 ms |

Results on other PCs will differ. With plenty of free RAM and processor to spare, there is little to win.

## Requirements

Windows 11, 64-bit (tested). Windows 10, 64-bit, should work but has not been tested yet.

Copyright © 2026 PageForge. All rights reserved.
