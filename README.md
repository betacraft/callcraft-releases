# CallCraft Releases

Release artifacts and auto-update manifests for [CallCraft](https://github.com/betacraft/callcraft) (source is private).

## Download

Grab the latest installer from the [Releases](https://github.com/betacraft/callcraft-releases/releases/latest) page:

- **macOS (Apple Silicon):** `CallCraft_<version>_aarch64.dmg`
- **Windows (x64):** `CallCraft_<version>_x64-setup.exe`

Installed apps check this repo automatically and update themselves in-app.

## Notes

- The macOS build is not yet notarized — on first launch you may need to right-click → Open, or allow it under System Settings → Privacy & Security.
- The Windows installer is not yet code-signed — SmartScreen may warn on first run (More info → Run anyway).
- `latest.json` on each release is the Tauri updater manifest; update packages are signed and verified by the app before installing.
