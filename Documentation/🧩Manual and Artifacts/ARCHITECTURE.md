# HARDWARE.BareMetal architecture

## Using it

The OS launcher finds the folder through WEB.OsApi's `project_apps()`, which reads `display.json`
for name, icon, description and stage. The folder has no `entry`, no `route` and no page, so it is
filed as a `project` app with `tech: "folder"` at `/repo/PODS/POD.THIN/Softapps/HARDWARE_AND_NETWORK/HARDWARE.BareMetal`.
Opening it from the Launch Pad today shows the folder's contents
(`PODS/POD.THIN/OS/Apps/Project/mount-project-app/mount-project-app.js:13`).

What it is meant to open is the OS Bare Metal window. Open that directly with the address
`#/bare-metal` in the OS shell, from its own desktop tile, or through the Bluetooth launcher entry
(`HARDWARE.Bluetooth/display.json`, `"route": "#/bare-metal"`).

## Parts

| Part | File | What it holds |
| :-- | :-- | :-- |
| Manifest | `display.json` | Name "Bare Metal Hardware Manager", icon, `subGroup` "09b · Bare Metal", an inert `kind`/`app` pair, and the description. |
| Target display | `PODS/POD.THIN/OS/Bare Metal/display.json` | The real display: id `Bare_Metal`, kind `baremetal`. |
| Target mount | `PODS/POD.THIN/OS/Bare Metal/mount-bare-metal/mount-bare-metal.js` | `OS.mountBareMetal`: the microphone strip and the transport racks. |
| Target transports | `PODS/POD.THIN/OS/Bare Metal/transports/list-transports.js` | Gamepad, HID, USB, serial, MIDI and Bluetooth listings. |

## Data flow

1. **Read.** The launcher reads this folder's `display.json` for name, icon, description and stage.
2. **Open (today).** The Launch Pad opens a folder view of this directory.
3. **Open (the Bare Metal window).** The shell's `kind` switch calls `OS.mountBareMetal`
   (`PODS/POD.THIN/OS/Window Manager/render-app-body/render-app-body.js:50`). The window lists the
   microphones through `navigator.mediaDevices` and opens them to meter them; it lists the devices
   this origin already holds through `navigator.getGamepads`, `navigator.hid`, `navigator.usb`,
   `navigator.serial`, Web MIDI and Web Bluetooth, without opening them.
4. **Publish.** The window reads nothing off the bus and publishes nothing; this folder reads,
   computes and publishes nothing at all.
