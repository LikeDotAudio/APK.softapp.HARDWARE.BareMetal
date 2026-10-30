# HARDWARE.BareMetal principles

HARDWARE.BareMetal is a launcher entry with no page of its own. It exists so that "Bare Metal
Hardware Manager" appears under the Softapps tree, beside the other hardware entries, and leads to
the OS's Bare Metal window: `PODS/POD.THIN/OS/Bare Metal`, display id `Bare_Metal`, kind
`baremetal`, pipeline stage 09b. That window asks the browser what hardware it has been given —
microphones, gamepads, HID, USB (USB-TMC included), serial ports, MIDI and Bluetooth — and opens the
microphones to prove they answer. The folder holds one file, `display.json`.

## The rules it keeps

1. **A pointer holds no copy of what it points at.** The folder carries only `display.json`; the
   Bare Metal window's code stays in `PODS/POD.THIN/OS/Bare Metal/`.
2. **It is filed at the stage it points at.** `subGroup` "09b · Bare Metal" (`display.json:7`) gives
   it pipeline stage 09b through the subGroup fallback in `place_app`
   (`PODS/POD.THIN/WEB.OsApi/SRC/server.py:3790`), the same stage as the OS display.
3. **Its description names the same six doors the window opens.** `display.json:10` lists
   microphones, game controllers, HID, USB, serial ports and WebMIDI, which is what
   `OS/Bare Metal/transports/list-transports.js` enumerates.

## Where it breaks them

- **The pointer does not point.** The softapp catalogue ignores `kind` and `app` for a folder under
  Softapps (`server.py:2757`); a pointer must carry a `"route"`
  (`server.py:3804`, `PODS/POD.THIN/OS/Window Manager/launch-app/launch-app.js:16`). This
  `display.json` has no `route` and no `entry`, so the catalogue files it as `tech: "folder"` and the
  Launch Pad opens a folder listing
  (`PODS/POD.THIN/OS/Apps/Project/mount-project-app/mount-project-app.js:13`), not the Bare Metal
  window. HARDWARE.Bluetooth reaches the same window correctly with `"route": "#/bare-metal"`.
- **Dead path.** `"app": "APK:OS/Bare Metal/index.html"` (`display.json:9`) names a file that does
  not exist; the Bare Metal window is mounted by `OS.mountBareMetal` from the shell, not served as a
  page.
- **Borrowed id.** `"id": "Bare_Metal"` (`display.json:2`) is the id of the OS display itself
  (`PODS/POD.THIN/OS/Bare Metal/display.json:2`). The catalogue names project apps by path, so it
  does not collide today, but the id says this folder is the display when it is not.
- **Unread keys.** `category` (`display.json:4`), `group` and `kind` are not read by the softapp
  catalogue.
- **The description is a shorter copy.** It paraphrases the OS display's description and omits
  Bluetooth, which the window now also lists.
