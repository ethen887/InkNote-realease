# InkNote (InkCopilot) Releases

Binary releases for **InkNote (InkCopilot)** on iPadOS and Android tablets.

- Download packages from [Releases](https://github.com/ethen887/InkNote-realease/releases).
- Mainland China mirror: [Gitee Releases](https://gitee.com/qian-chengfa/ink-note-realease/releases).

## iPadOS (Sideloadly)

### First-time installation
1. Install [Sideloadly](https://sideloadly.io/) on Windows or macOS. On Windows, use the standalone iTunes and iCloud installers from Apple rather than the Microsoft Store versions.
2. Download the latest `.ipa` file from [Releases](https://github.com/ethen887/InkNote-realease/releases).
3. Connect your iPad via USB and tap **Trust** when prompted.
4. Drag the `.ipa` into Sideloadly, enter your Apple ID, and click **Start**.
5. Before launching the app, trust the developer certificate under **Settings > General > VPN & Device Management**, and enable **Developer Mode** under **Settings > Privacy & Security**.

### Upgrading and backups
- Do not uninstall the previous version before upgrading; uninstalling removes all local notes stored in the app sandbox.
- Sign and install the new `.ipa` with the same Apple ID to overwrite in place and keep existing notes.
- Back up important notes before upgrading via the Files app (**On My iPad > Saber**) or the in-app export menu.

## Android Tablets

1. Requires an **ARM64 (`arm64-v8a`)** Android tablet.
2. Download the latest `.apk` from [Releases](https://github.com/ethen887/InkNote-realease/releases).
3. Open the `.apk` on the tablet and allow installation from unknown sources to install or update in place.

## Update Checks

The app checks [Releases](https://github.com/ethen887/InkNote-realease/releases) (with Gitee as primary mirror) for newer versions and shows a notice on the home screen when an update is available. Update prompts are suppressed while writing or viewing the canvas.
