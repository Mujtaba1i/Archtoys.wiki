# Desktop support

|                                        | KDE Plasma (Wayland) |               GNOME (Wayland)               | X11 (any desktop) |
| -------------------------------------- | :------------------: | :-----------------------------------------: | :---------------: |
| Picker with live preview and magnifier |   ✅ freeze frame    |               ✅ freeze frame               |      ✅ live      |
| Text Extractor                         |          ✅          |                     ✅                      |        ✅         |
| Screen Ruler                           |          ✅          |                     ✅                      |        ✅         |
| Several monitors                       |          ✅          |                     ✅³                     |        ✅         |
| Global hotkey                          |          ✅          | ✅ GNOME 48+ · ⚠️ older: `archtoys --pick`² |        ✅         |
| Tray icon                              |          ✅          | ✅ with the [helper](#the-gnome-helper) or the AppIndicator extension¹ |        ✅         |
| [FancyZones](FancyZones)               |   ✅ KWin's tiles    |      ✅ with the [helper](#the-gnome-helper)      |        ✅         |

¹ Ubuntu enables it by default. On other GNOME setups, install _AppIndicator and KStatusNotifierItem Support_.<br>
² GNOME before 48 (including Ubuntu 22.04 and 24.04) can't register a global hotkey. Add your own in **Settings → Keyboard → Keyboard Shortcuts → Custom Shortcuts**, with the command `archtoys --pick`.<br>
³ If the desktop's screenshot doesn't line up with your monitors, Archtoys uses the desktop's own picker instead (same color, no magnifier). Please report it if that happens.

On GNOME before 48, add Text Extractor's and the Screen Ruler's shortcuts the same way, with `archtoys --extract` and `archtoys --measure` (and Screenshot to clipboard's with `archtoys --screenshot`).

## The GNOME helper

On GNOME, Archtoys offers its helper the first time it starts: a small GNOME extension that lets it do there what it does on KDE Plasma.

![Archtoys on GNOME the first time: a card offers the helper, with Turn on and Not now](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/gnome-helper.png)

- Captures leave the mouse pointer out.
- The window comes back where you left it, and fades out while you pick.
- The tray icon shows without the AppIndicator extension (and when an AppIndicator host runs, the helper leaves the icon to it, so there are never two).
- [FancyZones](FancyZones) follows the window you drag.

**Turn on** installs it in your user folder (`~/.local/share/gnome-shell/extensions`), and GNOME starts it after you log out once. Archtoys keeps it up to date. Only Archtoys can use it. It's offered on GNOME 46 and newer, and it's in **Settings** while it's off. Its ideas come from domferr's [Tiling Shell](https://github.com/domferr/tilingshell) and [Linux-PowerToys](https://github.com/domferr/Linux-PowerToys), written for Archtoys with no code copied.

## How picking works on Wayland

Wayland doesn't let apps watch the screen, which is good for your privacy. So when you start picking, Archtoys asks your desktop for **one screenshot** and shows it fullscreen while you choose. That's why moving content like videos pauses during a pick. The screenshot is deleted from disk as soon as it has been loaded, and nothing is ever saved.

Text Extractor and the Screen Ruler work the same way, on X11 too: one screenshot, deleted once loaded. They keep only the text they read or the sizes they measured (in their history), and nothing leaves your computer.

## Tested on

Every change is tested by CI on X11, KDE Plasma 5 and KDE Plasma 6 (Wayland), and GNOME 46 (Wayland with and without the helper, and X11), with the app used like a person would: clicks, keys, the clipboard, Settings and the toys.
