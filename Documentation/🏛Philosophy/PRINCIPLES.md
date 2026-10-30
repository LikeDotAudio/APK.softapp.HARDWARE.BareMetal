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
4. **A pointer points by route.** `"route": "#/bare-metal"` (`display.json:9`) is what `place_app`
   carries and the Launch Pad opens (`PODS/POD.THIN/OS/Window Manager/launch-app/launch-app.js`);
   an `app` would have to name a page, and the Bare Metal window is mounted by the shell, not served
   as one.

## Where it breaks them

- **Borrowed id.** `"id": "Bare_Metal"` (`display.json:2`) is the id of the OS display itself
  (`PODS/POD.THIN/OS/Bare Metal/display.json:2`). The catalogue names project apps by path, so it
  does not collide today, but the id says this folder is the display when it is not.
- **Unread keys.** `category` (`display.json:4`), `group` and `kind` are not read by the softapp
  catalogue.
- **The description is a shorter copy.** It paraphrases the OS display's description and omits
  Bluetooth, which the window now also lists.
