# 🔍 Architecture audit — HARDWARE.BareMetal (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A Launch Pad *place* for the OS's Bare Metal window — no code, no manifest; the tile is generated from the OS display that names this folder. Tracked content: `README.md` plus the wiki (12 files, all docs). Sampled: everything tracked, plus the OS display it depends on and the walker that reads it.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| `PODS/POD.THIN/OS/Bare Metal/display.json` | its `"launcher": "APK:Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal"` names this folder | Conformist (OS display is the one source) |
| WEB.OsApi `launcher_mirrors()` / `walk_project()` (`SRC/server.py`) | walks this folder, finds no `display.json`, uses the mirrored OS display as manifest with `route: #/bare-metal` | Customer–Supplier (OsApi supplies the tile) |
| WEB.Frontend-Assets `build_os_manifests.py` → `OS/system/project-apps.json` | snapshot of the walk | Customer–Supplier |
| OS window `baremetal` / topic `APK.audio/Gui/Display/Bare_Metal` | opened by the OS Window Manager, not by this repo | none from here |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code, no file references out; the only link is a path suffix owned by the OS display. |
| Boundary Integrity | 3 | Nothing to wrap — no third-party code or protocol. |
| Duplication Control | 3 | The duplicate `display.json` was removed (commit `a1f5dec`); one source now. |
| Testing & Contracts | 3 | `tools/check-launcher.py` checks that exactly one OS display's `launcher` names this folder, no copy of the manifest is here, and the snapshot tile opens `#/bare-metal`. |
| Change management | 3 | History explains the move (README, `bda906f`/`a1f5dec`); the README names the folder path as a published contract that moves only with the OS display, and the check fails when they part. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — one source of truth.** [README.md](../../README.md) records that the folder's own `display.json` drifted from `OS/Bare Metal/display.json` and was dropped (LOOSE-softapps-12-softapp-folders). The tile now comes from the OS display alone. This is the pattern other pure-pointer softapps should copy.
2. **Good — no coupling in code.** `git ls-files` shows only `README.md` and `Documentation/**`; there is no Dockerfile, script, symlink or import.
Findings 3–4 of the first pass (the implicit inverse dependency, the shallow smoke) were delivered — see [🌍Publishing/DELIVERY.md](../%F0%9F%8C%8DPublishing/DELIVERY.md).

## From the SDK/contracts audit
- **PR-04 wiki stale (open).** `wiki.py --check` reports 3 stale INDEX pages here (the uncommitted `Documentation/*/INDEX.md` and `Documentation/README.md` changes in the checkout). Waiting on the coordinator's `.apk.scripts/wiki.py` run, which the remediation rules reserve to the coordinator; nothing else in this repo is needed.
