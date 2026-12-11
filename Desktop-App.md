# Desktop app

*[Türkçe](Masaustu-Uygulamasi)*

The desktop app (Tauri 2) runs PatchMan's backend on your computer as a local sidecar on SQLite. You don't need a server or an account: everything works offline, and requests and queries reach whatever your computer reaches (localhost, VPN).

## Local and server data

- **Local:** without signing in, your collections, connections and notes are kept on this computer.
- **Server:** add your team's server under **Settings → Remote** (the URL ends in `/api`) and sign in to share with your team. You can sign in later; local work stays.
- Installing a newer PatchMan build over an older one keeps your settings, local data and session.

## Security (macOS)

- Only the app itself can talk to its embedded backend (a per-launch token and a strict origin check).
- Optional **app lock** with Touch ID or your Mac password, on open and after a period of inactivity.
- **Touch ID before every secret is revealed.**
- The key that encrypts your saved secrets is kept in the **macOS Keychain**.

On Windows and Linux (preview builds) there is no app lock or step-up check yet, and the encryption key is kept in a file next to the local database, readable only by your user account.

## Built in

- **Terminal:** several sessions, tabs, detachable windows, shell history and a library of common commands. On macOS opening it asks for Touch ID or your account password.
- **Claude Code terminal** and a local MCP server for AI agents (see [AI agents (MCP)](AI-Agents-MCP)).
- **Menu-bar tray and notifications:** the CR + QA Inbox count and a pending update show in the menu bar and Dock. The count and Inbox notifications keep updating while the window is closed to the menu bar (1.84.0+, macOS 14 or later).
- **Night run** (macOS): an optional scheduled run of your AI agent for the CR + QA review queue (see [CR + QA Hub](CR-QA-Hub)).
- **Plugins:** WebAssembly plugins in a sandbox. Plugin authors can restart the app in developer mode (Touch ID required) to load an unsigned plugin from a folder for one session.
- **Updates** from GitHub Releases (see [Updates](Updates)).

## Building it yourself

See [Desktop app (build from source)](https://github.com/PttemDev/patchman-ui#desktop-app-build-from-source) in the README. If you publish your own builds, use your own updater key and endpoint, and your own bundle identifier.
