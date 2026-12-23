# Using Archtoys

Each toy has its own hotkey and works from anywhere. Archtoys lives in the tray and can start on login.

## Everywhere in Archtoys

| To                                  | Do                                                                                   |
| ----------------------------------- | ------------------------------------------------------------------------------------ |
| Switch toys, open Settings or About | The sidebar's icons. Click the logo at the top to open all of it, with the names, and again for the icons only. |
| Change a hotkey, the theme, startup | **Settings**, at the bottom of the sidebar (every setting is on the [Settings](Settings) page) |
| Choose light or dark                | **Settings → Theme**: **Light**, **Dark** or **Desktop** (follows your desktop)      |
| Move the window                     | Drag the top of the page, next to its title (handy when your desktop shows no title bar) |
| Start with your desktop             | **Settings → Start on login** (it starts in the tray)                                |
| Keep it running when you close it   | **Settings → Minimize to tray on close** (on at first)                               |
| Fewer moving things                 | **Settings → Reduce motion**                                                         |
| Check for a new version             | **Settings → Check for updates → Check now** (see [Updates](Updates))               |
| See the version, credits and licences | **Settings → About Archtoys → Open**                                               |
| Leave a tip                         | **Settings → Buy me a coffee → Support**                                             |
| Report a problem                    | **Settings → Report a problem**                                                      |

Archtoys opens on the page you used last.

On GNOME (Wayland) Archtoys draws its own window frame: the minimize, maximize and close buttons are at the top right, a double-click on the top maximizes, and you resize it by its edges and corners.

## Home

Home lists every toy with how to start it, and the Micro-toys with their switches. A new toy has a **New** tag next to its name for its first week, or until you first use it. **Settings → Show what each toy does** adds a line about each toy under its name (off at first).

## Hotkeys

| Toy | Hotkey |
| --- | --- |
| [Color Picker](Color-Picker) | `Ctrl+Super+C` |
| [Text Extractor](Text-Extractor) | `Ctrl+Super+T` |
| [Screen Ruler](Screen-Ruler) | `Ctrl+Super+M` |
| [Screenshot to clipboard](Micro-toys#screenshot-to-clipboard) | `Ctrl+Super+S` (once switched on) |
| [FancyZones](FancyZones) | Hold `Shift` while dragging a window (or `Ctrl`, `Alt` or `Super`, your choice, except on KDE Plasma). Once switched on: `Win` + the arrow keys, `Win+Ctrl+1` to `9`, and `Win+Ctrl+Page Down`. |
| [Awake](Awake) | No hotkey: the tray, its page, or its tile in GNOME's Quick Settings (with the [GNOME helper](Desktop-Support#the-gnome-helper)) |

On Wayland your desktop owns the hotkeys: Settings shows the one it really uses, and **Change** opens your desktop's shortcut settings. See [Troubleshooting](Troubleshooting) if one doesn't work.

While you pick a color or measure, the arrow keys move one pixel, and `Shift` + the arrow keys ten pixels. In Text Extractor they move the selection one pixel. `Enter` picks or copies, `Esc` cancels.

## The tray

A left click on the tray icon opens [Awake](Awake)'s panel, with **Open Archtoys** in it. The tray's menu has **Open**, **Extract text**, Awake's choices and **Quit**. The dot on the icon takes the color you picked last.

## From a terminal

| Command | Does |
| --- | --- |
| `archtoys` | Starts Archtoys, or shows it if it's already running (one copy at a time) |
| `archtoys --minimized` | Starts in the tray (`--start-hidden` does the same) |
| `archtoys --pick` | Picks a color |
| `archtoys --extract` | Extracts text |
| `archtoys --measure` | Measures |
| `archtoys --screenshot` | Screenshot to clipboard |
| `archtoys --resize ACTION FILES` | [Image Resizer](Image-Resizer), the way the right-click menu starts it. `ACTION` is `r25`, `r50`, `r150`, `r200`, `fit1920`, `fit1280`, `png`, `jpg`, `webp`, `smaller`, `custom` or `panel` |
| `archtoys --rename FILES` | [PowerRename](PowerRename) on those files, the way the right-click menu starts it |
| `archtoys --update` | Updates Archtoys (`--dry-run` only shows what it would do) |
| `archtoys --version` | Prints the version (`-v` too) |
| `archtoys --extract-file IMAGE` | Reads the text in a picture file and prints it, with its language and how sure it is. No window. |
| `archtoys --find-font IMAGE` | Reads a picture file, finds its font and prints the guesses. No window. |
| `archtoys --check-tesseract` | Says which Tesseract is installed, and whether it's new enough (4.1 or newer) |
| `archtoys --print-install-script` | Prints the commands **Turn on** would run to install Tesseract on your distribution |

`--pick`, `--extract`, `--measure` and `--screenshot` start Archtoys if it isn't running, so they also work as your own desktop shortcuts.

Running `archtoys` from a terminal also prints which picker and hotkey method it's using, and why it fell back if it did.
