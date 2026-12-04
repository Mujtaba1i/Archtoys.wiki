# Using Archtoys

Each toy has its own hotkey and works from anywhere. Archtoys lives in the tray and can start on login.

## Everywhere in Archtoys

| To                                  | Do                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| Switch toys, open Settings or About | The sidebar's icons. Click the logo at the top to open all of it, with the names, and again for the icons only. |
| Change a hotkey, the theme, startup | **Settings**, at the bottom of the sidebar                                           |
| Move the window                     | Drag the top of the page, next to its title (handy when your desktop shows no title bar) |
| Start with your desktop             | **Settings → Start on login** (it starts in the tray)                                |
| Keep it running when you close it   | **Settings → Minimize to tray on close**                                             |
| Check for a new version             | **Settings → Check for updates → Check now** (see [Updates](Updates))               |
| Report a problem                    | **Settings → Report a problem**                                                      |

## Hotkeys

| Toy | Hotkey |
| --- | --- |
| [Color Picker](Color-Picker) | `Ctrl+Super+C` |
| [Text Extractor](Text-Extractor) | `Ctrl+Super+T` |
| [Screen Ruler](Screen-Ruler) | `Ctrl+Super+M` |
| [Screenshot to clipboard](Micro-toys) | `Ctrl+Super+S` (once switched on) |
| [FancyZones](FancyZones) | `Shift` while dragging a window, and `Win` + the arrow keys (once switched on) |

On Wayland your desktop owns the hotkeys: Settings shows the one it really uses, and **Change** opens your desktop's shortcut settings. See [Troubleshooting](Troubleshooting) if one doesn't work.

## From a terminal

| Command | Does |
| --- | --- |
| `archtoys` | Starts Archtoys, or shows it if it's already running (one copy at a time) |
| `archtoys --minimized` | Starts in the tray |
| `archtoys --pick` | Picks a color |
| `archtoys --extract` | Extracts text |
| `archtoys --measure` | Measures |
| `archtoys --screenshot` | Screenshot to clipboard |
| `archtoys --resize ACTION FILES` | Image Resizer, the way the right-click menu starts it. `ACTION` is `r25`, `r50`, `r150`, `r200`, `fit1920`, `fit1280`, `png`, `jpg`, `webp`, `smaller`, `custom` or `panel` |
| `archtoys --update` | Updates Archtoys (`--dry-run` only shows what it would do) |
| `archtoys --version` | Prints the version |

`--pick`, `--extract`, `--measure` and `--screenshot` start Archtoys if it isn't running, so they also work as your own desktop shortcuts.

Running `archtoys` from a terminal also prints which picker and hotkey method it's using, and why it fell back if it did.
