# Tablood

![The Tablood panel with sample windows. The selected row is a red stamp.](images/hero.png)

A window switcher for macOS 15 or later on Apple silicon. It lives in the menu bar and is written in
[Blood](https://github.com/anomalyco/blood), with no other code and no dependencies. Its look comes
from [blood-lang.org](https://blood-lang.org/): black ground, OpenMono type and red ink stamps.

## Build and install

Install [Blood](https://github.com/anomalyco/blood) 0.0.23 first. Then:

```sh
./build.sh --install
```

This builds Tablood, copies it to `/Applications` and starts it. Launchers such as Raycast look for
apps there, and do not find a copy that is only in `build/`. To build and not install, run
`./build.sh`.

Tablood needs the Accessibility permission to see the shortcut and to raise windows. macOS asks for it at
the first start.

## Update

Run `./build.sh --install` again. The Accessibility permission stays.

The first build makes a signing certificate for this Mac in `~/Library/Application Support/Tablood`, and
all later builds use it. Keep that folder: if you delete it, the next build makes a new certificate and
you must give the permission again. Do not share it, because a program signed with it can use Tablood's
permission. To sign with your own identity, set `SIGN_ID`.

## Keys

![Hold Option, press Tab, and release.](images/keys.png)

Hold Option and press Tab.

| Key | Result |
|---|---|
| Tab, Down | Next window |
| Shift-Tab, Up | Previous window |
| Release Option, Return, click | Switch |
| Escape | Cancel |

A quick press switches to the previous window and does not show the panel.

## Settings

All settings are in the menu bar menu: shortcut (Option, Command or Control with Tab), one row per
window or per app, panel size, panel delay, which windows to include, and open at login.

## Speed and memory

Measured on an Apple silicon MacBook Air with up to 12 rows, medium size, after the first use:

| | |
|---|---|
| Open the panel and draw it | about 5 ms |
| Move the selection | about 1 ms |
| Memory after use | about 15 MB, most of it AppKit |

The panel waits 0.1 seconds before it shows. To remove the wait, set Show After to No Delay.

## Limits

- macOS lists only the windows on the current Space. An app with windows only on other Spaces, or in
  full screen, gets one row: "no window here". Select it to go to its Space.
- macOS hides key presses from Tablood while a password field has the focus.
- Tablood uses one private function, `_AXUIElementGetWindow`. The Mac App Store does not accept that.

## Code

| File | Contents |
|---|---|
| `model.blood` | Rules with no macOS calls, tested in `model_tests.blood` |
| `switcher.blood` | Keyboard taps, and open, move, switch and cancel |
| `windows.blood` | Finding and raising windows |
| `panel.blood` | The panel and its drawing |
| `menu.blood` | The menu bar item and the settings |
| `state.blood` | State and saved settings |
| `native.blood` | macOS functions |
| `main.blood` | Start, and the functions macOS calls |
| `icon.svg`, `icon.icns` | The app icon, and the same icon in the form macOS needs |
| `fonts/` | [OpenMono](https://github.com/anomalyco/openmono), the font of the panel |

Run `blood test`, `blood check` and `blood lint` after a change.

## License

[MIT](LICENSE). The font has its own license, the [SIL Open Font License 1.1](fonts/OFL.txt).
