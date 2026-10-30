# HARDWARE.BareMetal — launcher entry for the Bare Metal window

A launcher entry with no page of its own. It is meant to open the OS Bare Metal window
(`PODS/POD.THIN/OS/Bare Metal`, route `#/bare-metal`), which lists the microphones, gamepads, HID,
USB, serial, MIDI and Bluetooth devices the browser has been given. Its `display.json` has no
`route`, so today the launcher opens a folder view instead; see the principles page.

- [Principles](Documentation/🏛Philosophy/PRINCIPLES.md) — why the entry exists, and why it does not reach its target yet.
- [Architecture](Documentation/🧩Manual and Artifacts/ARCHITECTURE.md) — how it is launched and what the Bare Metal window does.
- [Delivery](Documentation/🌍Publishing/DELIVERY.md) — which image carries it and where it lands.

Remote: https://github.com/LikeDotAudio/APK.softapp.HARDWARE.BareMetal

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 13:06 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
