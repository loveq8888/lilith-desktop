# Lilith · 婣渊

**She just picked up the keyboard. You threw the mouse again.**

Neither of you is leaving work on time.

[**Download Lilith 0.8.6 for Windows x64 ↗**](https://github.com/loveq8888/lilith-desktop/releases/download/v0.8.6/Lilith-0.8.6-win-x64.exe) · [Release notes and checksum](https://github.com/loveq8888/lilith-desktop/releases/tag/v0.8.6) · [中文](README.md)

![Lilith follows the pointer, casts a spell and sneaks off for a walk](media/lilith.gif)

*Rendered in 0.7.0 with simulated input. The app speaks Chinese.*

Lilith is a tiny goddess who lives on your Windows desktop. She types along with you. When you stop, she studies the keys for a moment before looking up at you.

How the keyboard broke in half while you were getting coffee is a mystery to her, too.

## Three things to try

- **Click another window.** Watch the bottom right corner. She follows with a snap of her fingers. Tap Ctrl three times to give her some space, and three more to bring her along again.
- **Pick her up and wait.** First the mouse slips away. Then the keyboard goes. Put her down and fling the mouse across the floor before she gets to it. Watch her change course.
- **Type as fast as you can.** Stick around after the last word. Give her a moment to catch her breath, then tap her on the head.

![Lilith glances up, tilts her head and smiles](media/glance.png)

## Getting started

Save the EXE in a writable folder and run it. Requires Windows x64 and .NET Framework 4.8. The app is unsigned. Check the source and Windows security prompts.

Right-click Lilith and look for 检查更新 to check for updates. Alternatively, exit the old copy before starting the new one. Keep the previous file to roll back.

Double-click her tray icon to bring her back. For input trouble, try 键鼠状态 → 重连键鼠. Choose 退出 to quit.

<details>
<summary>What can she see?</summary>

The app uses key positions and press/release events, pointer coordinates, mouse buttons, foreground window bounds and monitor work areas in the background. It does not read window text or store or upload what you type. Voice uses local system speech.

It checks GitHub for updates by default and asks before downloading. Disable 新版提醒 under 更新 to turn off reminders. Updates verify size, SHA-256 and version. Checksums do not replace code signing.

No service or automatic startup. Quit and delete the EXE to remove it. Optional settings are stored in lilith.ini beside the app and %LOCALAPPDATA%\LilithDesktop\reminders.txt.

</details>

Monitor positions follow Windows display settings. Numpad support is partial and some turns still show slight ghosting. [Report an issue](https://github.com/loveq8888/lilith-desktop/issues) with the version and display scaling. Hide private details in screenshots.

Distribution only. Source code is private. No rights to reuse character art or other assets are granted.
