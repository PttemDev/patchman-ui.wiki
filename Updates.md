# Updates

*[Türkçe](Guncellemeler)*

From **1.70.0**, the desktop app checks the latest GitHub Release about once an hour and in **Settings → Updates**. A new version is downloaded, its signature is checked against the public key built into the app, and it is installed after a restart.

| Platform | Updates itself |
|---|---|
| macOS | Yes, in place where the app is installed. |
| Windows | Yes, for the installer (`setup.exe`) and the MSI. |
| Linux | Yes, for the AppImage and the `.deb`. |

- **1.69.x and older** can't update themselves. Download a current version once by hand.
- Your data (settings, local database, sessions) stays when you update or install a new version over an old one.
- To get notified about new versions on GitHub: **Watch → Custom → Releases** on [patchman-ui](https://github.com/PttemDev/patchman-ui).
- Every release lists its changes on the [Releases page](https://github.com/PttemDev/patchman-ui/releases), and the app shows them under What's new.

## macOS: when the app can't update itself

From 1.79.1, Settings → Updates checks this **before** downloading:

| Message starts with | Why | What to do |
|---|---|---|
| "Install PatchMan before updating to …" | It runs straight from the DMG, which is read-only. | Drag PatchMan.app into Applications, eject the DMG, open PatchMan from Applications and update there. |
| "Version … can't be installed from where PatchMan is running." | macOS runs a temporary read-only copy (App Translocation) because the app wasn't moved to Applications in Finder. | Quit PatchMan, drag it into Applications in Finder, open it from there and check again. |
| "Version … can't be installed next to PatchMan." | The app is on another disk and its folder can't take the update. | Move PatchMan.app to Applications (or a folder you can write to), open it from there and check again. |

The message also shows where the running app is.

An app on another disk or volume (an external drive, a second APFS volume) **does** update in place from 1.79.1.

**Update fails with "Cross-device link (os error 18)"?** That's the bug fixed in 1.79.1; an older version can still hit it once while installing the new one. Download the DMG, drag PatchMan to Applications and replace the old one. Your data stays. See [Troubleshooting](Troubleshooting).
