<p align="center">
  <img src="assets/icon.png" width="128" alt="Shine app icon">
</p>

<h1 align="center">Shine</h1>
<p align="center"><b>Make your Mac shine.</b><br>
A free, private Mac cleaner that feels like a game. 17 tools, no account, no tracking.</p>

<p align="center">
  <a href="https://github.com/gazly/shine-mac/releases/latest/download/Shine.dmg"><b>⬇️ Download Shine for Mac (free)</b></a><br>
  <sub>macOS 14 Sonoma or later · Apple silicon and Intel · 4 MB</sub>
</p>

<p align="center">
  <img src="assets/screen-home.png" width="760" alt="Shine home screen with Mac Health Score and Run Smart Care button">
</p>

## Install

1. Download **Shine.dmg** and open it.
2. Drag **Shine** onto the **Applications** folder.
3. The first time: open Applications, **right-click Shine → Open**, then click **Open**.
   Shine isn't notarized by Apple yet, so macOS asks once.
   If macOS says the app "is damaged", run this in Terminal, then open it again:
   ```
   xattr -dr com.apple.quarantine /Applications/Shine.app
   ```
4. Follow the welcome screens to give Shine **Full Disk Access** (optional, but some tools see more with it).

## What it does

| | |
|---|---|
| ✨ **Smart Care** | One click runs five checks: junk, developer & AI leftovers, performance, malware and security. |
| 🧹 **Cleanup** | Caches, logs, old temporary files. |
| 🛠 **For developers** | Xcode DerivedData, stale `node_modules`, npm / pip / Homebrew / Gradle caches, and leftovers from AI coding tools (Claude Code, Cursor, VS Code). Local AI models are never ticked by default. |
| 🗺 **Storage Map** | Your home folder as blocks sized by real space, with "What grew" since last time. |
| 📄 **Duplicates & Large Files** | Byte-for-byte duplicates (one copy always stays) and your biggest forgotten files. |
| 📸 **Similar Photos** | Near-identical shots, picked with on-device Vision. Keep the best one. |
| 🧩 **Applications & Extensions** | Uninstall apps with their leftovers, reset an app, review browser extensions and login items. |
| ⚡ **Performance & Maintenance** | Live memory/CPU gauges, startup items, flush DNS, reindex Spotlight, rebuild Launch Services and more. |
| 🛡 **Security & Privacy** | FileVault / Gatekeeper / SIP / Firewall checklist, adware scan, app permissions, browser traces, file shredder. |
| 📊 **Menu bar** | Free space, memory, CPU, battery health and network speed at a glance. |

Plus: a Mac Health Score, XP and levels, a Feature Passport, weekly streaks, badges, ⌘K command bar, and confetti when you finish. 🎉
The game rewards being careful, not deleting more.

<p align="center">
  <img src="assets/screen-smartcare.png" width="380" alt="Smart Care screen">
  <img src="assets/screen-security.png" width="380" alt="Security checklist">
</p>

## Safe by design

- You review everything before anything is removed.
- Removed files go to the **Trash** (malware goes to a quarantine folder), and **Put Back** restores them in one click.
- System folders are on a hard-coded protected list. Duplicates can never remove every copy.
- Add any folder to **Never Touch** and Shine will never scan or move it.

## Private by design

All scans run on your Mac. Shine makes **no network connections**: no analytics, no tracking, no account.

## FAQ

**Is it really free?** Yes.

**Why does macOS warn me when I open it?** Apps from outside the App Store need to be notarized by Apple to open without a prompt. Shine isn't notarized yet, so right-click → Open the first time.

**How do I uninstall Shine?** Quit it from the menu bar icon, then drag it from Applications to the Trash.
