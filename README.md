<div align="center">

<img src="assets/readme/icon.png" alt="MAJ" width="96" />

# MAJ

**Screen · Console · Network · Clicks. One recording, fully local.**

A free bug recorder for software teams. Reproduce the bug once and hand over the
video together with everything a developer needs to fix it.

[![Latest release](https://img.shields.io/github/v/release/LeandroDettmer/maj-releases?label=release&color=ffc23d&labelColor=0d1117)](https://github.com/LeandroDettmer/maj-releases/releases/latest)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20·%20Windows%20·%20Linux-2d2d30?labelColor=0d1117)](#%EF%B8%8F-install)
[![Chrome extension](https://img.shields.io/chrome-web-store/v/oepajcecemgmbffailjhjkjcijgakgjk?label=Chrome&color=2d2d30&labelColor=0d1117)](https://chromewebstore.google.com/detail/oepajcecemgmbffailjhjkjcijgakgjk)
[![npm](https://img.shields.io/npm/v/maj-mcp?label=MCP&color=2d2d30&labelColor=0d1117)](https://www.npmjs.com/package/maj-mcp)

<a href="https://github.com/LeandroDettmer/maj-releases/releases/latest"><img src="https://img.shields.io/badge/⬇%20Download-latest%20release-ffc23d?style=for-the-badge&labelColor=0d1117" alt="Download the latest release" /></a>
&nbsp;
<a href="https://chromewebstore.google.com/detail/oepajcecemgmbffailjhjkjcijgakgjk"><img src="https://img.shields.io/badge/＋%20Add%20to-Chrome-2d2d30?style=for-the-badge&labelColor=0d1117" alt="Add the extension to Chrome" /></a>

[Releases](https://github.com/LeandroDettmer/maj-releases/releases) · [Privacy](PRIVACY.md) · [Report an issue](https://github.com/LeandroDettmer/maj-releases/issues)

<br />

<img src="assets/readme/viewer.gif" alt="MAJ viewer: a failed checkout on video, with its console errors and the failed request beside it" width="900" />

</div>

<br />

## Why MAJ

|  |  |
|---|---|
| 🎯 **The whole bug, once** | Video, console, network and clicks on the same timeline. No more "can you send me the console?" |
| 🔒 **Local-first** | Recordings stay on your computer until you export or share them. No account needed to record. |
| 🕶️ **Secrets masked** | Passwords, tokens, cookies and card numbers in the captured data are masked before anything is saved. |
| 🤖 **Ready for AI agents** | Claude Code, Cursor and other MCP clients can read a recording and look for the cause. |
| 📦 **One file** | Everything fits in a `.maj` file that opens offline in MAJ. |

<br />

## 🎬 Record

Press `⌘⇧Y` (`Ctrl+Shift+Y` on Windows and Linux), choose a screen, a window or a
region, and reproduce the bug. System audio and your microphone can go along, and so
can your camera on macOS and Windows. On Linux, the system's own picker offers screens
and windows.

<table>
<tr>
<td width="50%" valign="top">

**Browser extension**

Adds the tab's console, network requests, clicks and navigation to the recording.
Without the desktop app it still records the tab and gives you a `.maj` file.

<img src="assets/readme/extension-popup.png" alt="MAJ extension popup, ready to record the tab" width="100%" />

</td>
<td width="50%" valign="top">

**Markers**

Mark the exact moment something goes wrong. It shows up on the timeline, so nobody
has to hunt for it in the video.

<img src="assets/readme/extension-recording.png" alt="MAJ extension while recording" width="100%" />

</td>
</tr>
</table>

**Instant Replay** keeps the last 2 minutes in memory. When a bug shows up out of
nowhere, save what just happened. If you don't, it is discarded.

<br />

## 🔎 Review

Click an error and the video jumps to the moment it happened.

<table>
<tr>
<td width="50%" valign="top">

**Console**

Logs, warnings, uncaught errors and stack traces, filtered by level or text.

<img src="assets/readme/viewer-console.png" alt="Console errors next to the video" width="100%" />

</td>
<td width="50%" valign="top">

**Network**

Method, status, timing, headers, payload and response of each request, with secrets
already masked.

<img src="assets/readme/viewer-network.png" alt="A failed request with its masked payload" width="100%" />

</td>
</tr>
</table>

Then export the `.maj` file, or only the video as MP4.

<br />

## 🔌 MCP server

`maj-mcp` lets an AI coding agent read your recordings: console errors, failed
requests, what you clicked and frames of the video. It only reads files on your
computer and uploads nothing.

With MAJ Desktop, open **Settings › AI agents (MCP)** and copy the ready-made config.
Without it, you need Node.js 18 or newer:

**Claude Code**

```sh
claude mcp add maj -- npx -y maj-mcp
```

**Cursor** (`~/.cursor/mcp.json`) or a project `.mcp.json`:

```json
{
  "mcpServers": {
    "maj": { "command": "npx", "args": ["-y", "maj-mcp"] }
  }
}
```

Then ask: *"Look at my latest MAJ recording and find out why the order failed."*

Without the desktop app, give the agent the absolute path of a `.maj` file. Video
frames need `ffmpeg` on your `PATH`. The standalone binaries are attached to each
[release](https://github.com/LeandroDettmer/maj-releases/releases/latest).

<br />

## ⬇️ Install

| Platform | File in the [latest release](https://github.com/LeandroDettmer/maj-releases/releases/latest) |
|---|---|
| **macOS 13+** (Apple Silicon and Intel) | `MAJ_<version>_universal.dmg` |
| **Windows 10/11** (x64) | `MAJ_<version>_x64-setup.exe` |
| **Linux** (x64) | `MAJ_<version>_amd64.AppImage`, or `.deb` (does not update itself) |
| **Chrome** | [MAJ on the Chrome Web Store](https://chromewebstore.google.com/detail/oepajcecemgmbffailjhjkjcijgakgjk) |

MAJ checks for updates when it opens and offers to install them. macOS is the most
tested platform. Recording on Windows and Linux is newer, so please
[report](https://github.com/LeandroDettmer/maj-releases/issues) anything odd.

### First launch

The builds are not signed by Apple or Microsoft yet, so the system warns you once.

- **macOS:** run `xattr -dr com.apple.quarantine /Applications/MAJ.app`, or allow MAJ
  in **System Settings › Privacy & Security**.
- **Windows:** in the SmartScreen window, click **More info → Run anyway**.

<details>
<summary><b>Troubleshooting</b></summary>

<br />

| Issue | Fix |
|---|---|
| No console or network in the recording | Install the extension and check that its popup says "Connected to MAJ Desktop" |
| macOS does not let MAJ record the screen | Allow MAJ in System Settings › Privacy & Security › Screen & System Audio Recording, then reopen it |
| Linux does not show the screen picker | Install `xdg-desktop-portal` with the backend for your desktop, and PipeWire |
| The agent does not see the MAJ tools | Restart Claude Code or Cursor after changing the MCP config |
| The agent cannot get video frames | Install `ffmpeg` and restart the MCP server |

</details>

<br />

## 🔒 Privacy

MAJ captures only while a recording or Instant Replay is on. There are no analytics
and no ads. Masking follows patterns and does not cover the video itself, so review a
recording before you share it. Details in the [privacy policy](PRIVACY.md).

## License

MAJ is free to use, but it is not open source. This repository only hosts the
releases and contains no source code. All rights reserved. The `maj-mcp` npm package
is published under Apache-2.0.

<br />

---

<div align="center">

**[Download](https://github.com/LeandroDettmer/maj-releases/releases/latest)** · **[Chrome extension](https://chromewebstore.google.com/detail/oepajcecemgmbffailjhjkjcijgakgjk)** · **[Privacy](PRIVACY.md)** · **[Issues](https://github.com/LeandroDettmer/maj-releases/issues)**

<sub>Built with Rust, Tauri 2 and React · Local-first · Free</sub>

</div>
