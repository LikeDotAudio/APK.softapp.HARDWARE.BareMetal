# Architecture — HARDWARE.BareMetal

| Piece | Where |
|---|---|
| The window | `PODS/POD.THIN/OS/Bare Metal/display.json` — id `Bare_Metal`, topic `APK.audio/Gui/Display/Bare_Metal` |
| What it opens | the OS's own `baremetal` window |
| This folder's tile | generated: that display's `"launcher": "APK:Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal"`, read by `launcher_mirrors()` and used by `walk_project()` as the manifest of a folder with no `display.json` of its own (`PODS/POD.THIN/WEB.OsApi/SRC/server.py`) |
| Snapshot | `PODS/POD.THIN/OS/system/project-apps.json`, written by `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/build_os_manifests.py` |

The match is on the portal path as a suffix of the walked path, so the same `launcher` finds this folder in a checkout (`PODS/POD.THIN/Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal`) and in the image (`Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal`).
