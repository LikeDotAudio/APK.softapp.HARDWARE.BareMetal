# 🔩 Bare Metal (`HARDWARE.BareMetal`)

> **Type**: Softapp launcher place — this README and its wiki, no manifest and no code.
> **The window**: OS display `Bare_Metal` — [`PODS/POD.THIN/OS/Bare Metal/display.json`](../../../OS/Bare%20Metal/display.json)

The Launch Pad shows a **Bare Metal** tile in this folder. The tile is **generated from the OS display**, not described here: `PODS/POD.THIN/OS/Bare Metal/display.json` says `"launcher": "APK:Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal"`, and the walker (`launcher_mirrors()` / `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py`) takes that display's name, icon, description, group and stage as this folder's manifest, with `"route": "#/bare-metal"`. Opening the tile opens the OS window (`OS/Window Manager/launch-app`), which frames the OS's own `baremetal` window.

Until 2026-10-30 this folder carried its own `display.json`, a copy of the OS display with the same id and topic; the two drifted, so the copy went (LOOSE-softapps-12-softapp-folders). It and the README that described it are at commit `bda906f`.

## Change it

Edit `PODS/POD.THIN/OS/Bare Metal/display.json` — the one source — then regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/build_os_manifests.py`). Moving this folder means changing that display's `launcher`.

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.HARDWARE.BareMetal.git` — a submodule of the monorepo.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 13:06 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).
