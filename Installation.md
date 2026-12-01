# Installation

*[Türkçe](Kurulum)*

PatchMan comes as a **desktop app** (macOS, Windows, Linux) and as a **web app** you host yourself. The desktop app bundles its own backend, so it works on its own, offline and without an account. To share collections, connections and notes with a team, run a server ([Self-hosting](Self-Hosting)) and sign in to it.

Download from the [latest release](https://github.com/PttemDev/patchman-ui/releases/latest).

## macOS (Apple Silicon)

File: `PatchMan-<version>-aarch64.dmg`. Signed with a Developer ID and notarized by Apple.

1. Open the DMG.
2. **Drag PatchMan into Applications.**
3. Eject the DMG and start PatchMan from Applications (or Launchpad / Spotlight).

> Don't run PatchMan straight from the opened DMG. A disk image is read-only, so the app can't update itself there. Settings → Updates warns you when this is the case.

## Windows 10/11 (x64): preview

Files: `PatchMan-<version>-x64-setup.exe` (installer) or `PatchMan-<version>-x64.msi`.

- The build is not code-signed. SmartScreen shows **"Windows protected your PC"**: choose **More info → Run anyway**.
- It needs WebView2; the installer adds it if it's missing.

## Linux (x64): preview

Files: `PatchMan-<version>-amd64.AppImage` or `PatchMan-<version>-amd64.deb`. Built on Ubuntu 22.04; needs **WebKitGTK 4.1**.

```bash
chmod +x PatchMan-<version>-amd64.AppImage
./PatchMan-<version>-amd64.AppImage
# or
sudo apt install ./PatchMan-<version>-amd64.deb
```

## Windows and Linux are previews

They come from the same source tag as the macOS build, built by GitHub Actions, but have fewer desktop security features:

- no app lock and no Touch ID check before a secret is revealed;
- the key that encrypts your saved secrets is kept in a file next to the local database (readable only by your user account), not in the macOS Keychain.

## Check the download

Every release has a `SHA256SUMS` file:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing     # macOS
sha256sum -c SHA256SUMS --ignore-missing         # Linux, or Git Bash / WSL on Windows
```

## Next

- [Updates](Updates): how the app updates itself.
- [Desktop app](Desktop-App): local backend, signing in to a server, security.
- [Self-hosting](Self-Hosting): run a server for your team.
