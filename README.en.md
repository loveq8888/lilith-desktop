# Lilith · 婣渊

**You were gone for ten seconds. She already put the keyboard back together.**

A tiny companion for your Windows desktop. She types along with you. Pick her up, wait for the mouse to drop, then toss it again just as she reaches for it.

[**Download Lilith 0.8.8 for Windows x64**](https://github.com/loveq8888/lilith-desktop/releases/download/v0.8.8/Lilith-0.8.8-win-x64.exe) · [Release notes and checksums](https://github.com/loveq8888/lilith-desktop/releases/tag/v0.8.8) · [中文](README.md)

![Lilith smashes her keyboard in two, puts it back together and gets straight back to typing](media/fetch.gif)

*What incident? She’s been working this whole time.*

**After the first launch, Lilith starts when you sign in to Windows by default.** Right-click her and uncheck 开机自启动 to turn it off. The app uses Chinese menus and speech.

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

No system service is installed. Before uninstalling or rolling back, uncheck 开机自启动, quit and delete the new EXE. Optional settings are stored in lilith.ini beside the app and %LOCALAPPDATA%\LilithDesktop\reminders.txt. A startup preference marker is kept under HKCU\Software\LilithDesktop.

</details>

The GIF shows a simulated-input sequence rendered in 0.8.7. The same animations ship in 0.8.8. Some poses can jump when lifted, sitting sideways or leaving the desk. Monitor positions follow Windows display settings. Numpad support is partial and some turns still show slight ghosting. [Report an issue](https://github.com/loveq8888/lilith-desktop/issues) with the version and display scaling. Hide private details in screenshots.

Distribution only. Source code is private. No rights to reuse character art or other assets are granted.
