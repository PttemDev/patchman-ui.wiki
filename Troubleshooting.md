# Troubleshooting

*[Türkçe](Sorun-Giderme)*

## Updates

**macOS: "Cross-device link (os error 18)" while updating**
The app was on a different disk or volume than the temporary folder the updater uses. Fixed in **1.79.1**: the update now installs in place. A version older than 1.79.1 can still hit it once while installing the new one. Download the DMG from the [latest release](https://github.com/PttemDev/patchman-ui/releases/latest), drag PatchMan into Applications and replace the old one. Your data stays.

**macOS: "Install PatchMan before updating" or "… can't be installed from where PatchMan is running"**
PatchMan runs from the DMG or from a temporary read-only copy. Drag it into Applications in Finder and open it from there. See [Updates](Updates).

**The app doesn't offer updates**
1.69.x and older can't update themselves; download the current version once by hand. A build you made yourself looks for updates with its own key and endpoint (see [Desktop app](Desktop-App)).

## Installing

**Windows: "Windows protected your PC"**
The preview builds aren't code-signed. Choose **More info → Run anyway**.

**Linux: the AppImage doesn't start**
Make it executable (`chmod +x`) and check that WebKitGTK 4.1 is installed (Ubuntu 22.04 or newer).

**macOS: "PatchMan can't be opened" for a build you made yourself**
An ad-hoc signed build is blocked on first launch: System Settings → Privacy & Security → **Open Anyway**. The official DMG is notarized and doesn't need this.

## Requests and variables

**A `{{variable}}` is sent as plain text**
- The variable must be defined and enabled in the **active** environment. Before sending, PatchMan stops and lists variables that aren't defined.
- A name may contain letters, digits, `_` and `-` (for example `{{merchant-service}}`; dashes work from 1.79.1). A dot (`{{user.name}}`) is not read as a variable, so template text in a body is left alone.

## Server

**Everyone was signed out after a restart**
`JWT_SECRET` changed. Keep it the same across restarts (put it in `.env`).

**Saved connections stopped working / connection pages are missing**
`GITLAB_TOKEN_ENC_KEY` changed, is missing or is invalid. It is the master key for all saved connection secrets; restore the original value. Without a valid key, the connection routes are turned off and the server log says so.

**The desktop app can't reach my server**
Under Settings → Remote, the URL must end in `/api` (for example `http://localhost:8085/api`).

**The web UI loads but nothing works**
The web UI needs a running [patchman-api](https://github.com/PttemDev/patchman-api). Check `VITE_API_URL` (baked in at build time) or the `/api` proxy.

## Still stuck?

Ask in [Slack](https://join.slack.com/t/patchman-workspace/shared_invite/zt-4hjqey19u-~AxNN3qSh51RbOsedKTwdw) or open an [issue](https://github.com/PttemDev/patchman-ui/issues). Include your PatchMan version (Settings → Updates), your operating system, the exact error text and what you did before it.
