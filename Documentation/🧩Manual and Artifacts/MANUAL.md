# Bare Metal launcher place — operator manual

← [Repo README](../../README.md)

## Purpose

This folder holds the place of the **Bare Metal** tile in the Launch Pad. It holds no app code and no manifest. The OS display supplies the tile and the window.

## Before you start

- Use this repo inside the APK.audio monorepo.
- You need Python 3 for the check.

## Open the window

1. Open the Launch Pad.
2. Press the **Bare Metal** tile in **HARDWARE_AND_NETWORK**.
3. The OS opens the Bare Metal window.

## Change the tile

1. Edit `PODS/POD.THIN/OS/Bare Metal/display.json`.
2. Run `python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`.
3. Run `python3 tools/check-launcher.py` in this folder.

CAUTION: Do not add a `display.json` in this folder. A copy here drifted from the original before.

WARNING: A rename of this folder breaks the tile. Change the `launcher` value of the OS display in the same change.

## The check

![Output of python3 tools/check-launcher.py](../%F0%9F%93%B8Shots/check-launcher.png)

The picture is the output of `python3 tools/check-launcher.py`. This repo has no screen of its own.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `FAIL exactly one OS display names` | The `launcher` value does not match, or two displays use it | Correct the OS display. |
| `FAIL no display.json of its own` | A manifest was added here | Delete it. |
| `FAIL the Launch Pad snapshot has a tile` | The snapshot is old | Run the build script. |
| `skip: no APK.audio monorepo` | The repo is cloned alone | Run the check in the monorepo. |

## Limits

- The check reads files only. It does not open the window.
