# Smoke test — HARDWARE.BareMetal

Is `HARDWARE.BareMetal` deployed? Written by `.apk.scripts/smoke.py` from the module's own shape; what each check means is in that script's header.

← [Wiki home](../README.md)

**✅ PASS** — 2/2 checks, since 2026-11-12 00:15 EST

| Check | Target | Result | Detail |
|---|---|---|---|
| pushed | [APK.softapp.HARDWARE.BareMetal](https://github.com/LikeDotAudio/APK.softapp.HARDWARE.BareMetal.git) | ✅ | HEAD is on origin |
| launcher | `tools/check-launcher.py` | ✅ | ok    the tile opens the OS window: route '#/bare-metal' (expected '#/bare-metal') |

Re-run: `python3 .apk.scripts/smoke.py PODS/POD.THIN/Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal`

<!-- smoke:sig f9e08ebd961e since 2026-11-12 00:15 EST -->
