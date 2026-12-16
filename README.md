# LoomSurf downloads

[LoomSurf](https://loomsurf.com) is a desktop meeting assistant. It transcribes your meetings live, drafts answers from the meeting and your connected tools, and writes the summary afterwards.

This repository only holds the installers. The source code isn't here.

| Platform | Download |
|----------|----------|
| macOS (Apple Silicon and Intel) | [LoomSurf-mac.dmg](https://github.com/prosenjit07/loomsurf-releases/releases/latest/download/LoomSurf-mac.dmg) |
| Windows 10/11 | [LoomSurf-Setup.exe](https://github.com/prosenjit07/loomsurf-releases/releases/latest/download/LoomSurf-Setup.exe) |
| Linux (x64) | [LoomSurf-linux.AppImage](https://github.com/prosenjit07/loomsurf-releases/releases/latest/download/LoomSurf-linux.AppImage) |

## First launch

The builds aren't code-signed yet, so your computer asks once before opening LoomSurf.

- **macOS:** open the .dmg and drag LoomSurf to Applications. Open it once, then go to System Settings → Privacy & Security and click **Open Anyway**.
- **Windows:** if SmartScreen says "Windows protected your PC", click **More info** → **Run anyway**.
- **Linux:** run `chmod +x LoomSurf-linux.AppImage`, then start it. Ubuntu 22.04 and later need `sudo apt install libfuse2`.

Sign in with the Google account you use on [loomsurf.com](https://loomsurf.com).
