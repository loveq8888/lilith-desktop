# Lilith · 婣渊

When you stop typing, she stops too. Bring the pointer closer and see where she looks.

**Windows x64** · [Download the EXE](https://github.com/loveq8888/lilith-desktop/releases/latest/download/Lilith-0.7.0-win-x64.exe) · [Release notes and checksum](https://github.com/loveq8888/lilith-desktop/releases/latest) · [中文](README.md)

![Lilith follows the pointer, casts a moon spell and goes for a walk](media/lilith.gif)

*Rendered by the app with simulated input. The interface is in Chinese.*

### First steps

1. Save the EXE in a writable folder. Quit any earlier copy from the tray, then double-click the file. Lilith appears near the bottom right of your primary screen.
2. Move the pointer, then hold Ctrl and tap S. Watch her look up and press the matching blank keys. Drag her with the left mouse button.
3. Right-click her and choose 看动作 → 月光闪现 to preview the spell. Enable 中键魔法闪现 and middle-click an empty spot in a regular window to visit it. Middle-click Lilith to go home. The app does not consume the original click, so avoid browser tabs.

![Neutral, curious and amused](media/glance.png)

### Controls and updates

Double-click her tray icon to bring her home. If input stops, check 暂停跟随 (pause) and try 键鼠状态 → 重连键鼠 (reconnect). Right-click and select 退出 to quit.

检查更新 checks this repository for a stable release. Confirm to download it, verify its size, SHA-256 and version, then restart. Previous copies stay in place. To roll back, quit the new copy and open an older one. Remove the EXE and optional lilith.ini file to uninstall. No service or automatic startup is installed.

The portable app is unsigned and targets Windows x64 with .NET Framework 4.8. Check the source and follow Windows security guidance. A checksum verifies file integrity but cannot authenticate the publisher. Other operating systems and all combinations of display scaling have not been tested.

### Privacy and limitations

While running, Lilith uses background key positions, key presses and releases, pointer location and mouse button states to animate locally. She does not save or transmit typed content. Window interactions use bounds and foreground status without reading window contents. Speech uses the local Windows voice engine. Only manual update checks and downloads contact GitHub. Saving an outfit writes two preferences and a date to lilith.ini beside the app.

The main keyboard is supported. Numpad coverage is incomplete. Each hand favors one target when pressing several keys. Animation timing and interactions may vary across apps.

[Report a problem](https://github.com/loveq8888/lilith-desktop/issues) with your version, scaling and steps to reproduce. Redact personal details from screenshots.

This is a distribution repository. Source code is private. No permission to reuse the character artwork or other assets is granted.
