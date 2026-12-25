# Contracts — HARDWARE.BareMetal

← [Repo README](../../README.md)

| Contract | Detail | Kept at |
|---|---|---|
| Folder path | `APK:Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal` is named by the `launcher` of `PODS/POD.THIN/OS/Bare Metal/display.json` | `tools/check-launcher.py:53` |
| No manifest here | the folder has no `display.json` | `tools/check-launcher.py:55` |
| Tile | the Launch Pad snapshot `OS/system/project-apps.json` has this tile with the name and icon of the display | `tools/check-launcher.py:70` |
| Route | `#/bare-metal`, from the display id `Bare_Metal` | `tools/check-launcher.py:59` |
| Window topic | `APK.audio/Gui/Display/Bare_Metal`, owned by the OS display | OS display |

## Command line

`python3 tools/check-launcher.py`: exit 0 if all checks pass or if there is no monorepo, else exit 1.

## Reader of the contract

`launcher_mirrors()` and `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC`. The generated tile has `route: #/bare-metal`.

## Audit coverage

Read in full: `tools/check-launcher.py`, `README.md`. These are the only files outside `Documentation/`.
