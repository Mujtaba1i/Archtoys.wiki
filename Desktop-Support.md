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
| [Awake](Awake)                         |          ✅          | ✅ and a Quick Settings tile with the [helper](#the-gnome-helper) |        ✅         |
| [Screenshot to clipboard](Micro-toys#screenshot-to-clipboard) |          ✅          |                     ✅                      |        ✅         |
| [Image Resizer](Image-Resizer)         |          ✅⁴         |                     ✅⁴                     |        ✅⁴        |
| [PowerRename](PowerRename)             |          ✅⁴         |                     ✅⁴                     |        ✅⁴        |

¹ Ubuntu enables it by default. On other GNOME setups, install _AppIndicator and KStatusNotifierItem Support_.<br>
² GNOME before 48 (including Ubuntu 22.04 and 24.04) can't register a global hotkey. Add your own in **Settings → Keyboard → Keyboard Shortcuts → Custom Shortcuts**, with the command `archtoys --pick`.<br>
³ If the desktop's screenshot doesn't line up with your monitors, Archtoys uses the desktop's own picker instead (same color, no magnifier). Please report it if that happens.<br>
⁴ In the right-click menu of Dolphin, Thunar, Nemo and Nautilus (under **Scripts**).

On GNOME before 48, add Text Extractor's and the Screen Ruler's shortcuts the same way, with `archtoys --extract` and `archtoys --measure` (and Screenshot to clipboard's with `archtoys --screenshot`).

## The GNOME helper

On GNOME, Archtoys offers its helper the first time it starts: a small GNOME extension that lets it do there what it does on KDE Plasma.

![Archtoys on GNOME the first time: a card offers the helper, with Turn on and log out, and Not now](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/gnome-helper.png)

- Captures can leave the mouse pointer out (**Settings → Captures → Hide the mouse pointer in captures**, on at first).
- The window comes back where you left it, and fades out while you pick.
- The tray icon shows without the AppIndicator extension (and when an AppIndicator host runs, the helper leaves the icon to it, so there are never two).
- [FancyZones](FancyZones) follows the window you drag, and gets the `Win` + arrow keys, `Win+Ctrl+1` to `9` and `Win+Ctrl+Page Down`.
- [Awake](Awake) gets its own tile in Quick Settings.

**Turn on and log out** installs it in your user folder (`~/.local/share/gnome-shell/extensions`) and opens GNOME's own log out dialog (it asks first, so save your work). GNOME starts the helper when you log in again. **Not now** keeps Archtoys running with fewer features. Archtoys keeps it up to date. Only Archtoys can use it. It's offered on GNOME 46 and newer, and it's at the top of **Settings** while it's off: **Turn on**, then **Log out** while it waits for you to log in again. Its ideas come from domferr's [Tiling Shell](https://github.com/domferr/tilingshell) and [Linux-PowerToys](https://github.com/domferr/Linux-PowerToys), written for Archtoys with no code copied.

## The mouse pointer in captures

The Color Picker, Text Extractor and the Screen Ruler work on one screenshot. Where Archtoys can take it without the mouse pointer, **Settings → Captures → Hide the mouse pointer in captures** does (on at first):

- **KDE Plasma (Wayland):** through KWin, with Archtoys installed from a package (not the AppImage or tarball, which KWin doesn't allow).
- **GNOME (Wayland):** with the helper.
- **X11:** captures never have the pointer, so there is no switch.

## How picking works on Wayland

Wayland doesn't let apps watch the screen, which is good for your privacy. So when you start picking, Archtoys asks your desktop for **one screenshot** and shows it fullscreen while you choose. That's why moving content like videos pauses during a pick. The screenshot is deleted from disk as soon as it has been loaded, and nothing is ever saved.

Text Extractor and the Screen Ruler work the same way, on X11 too: one screenshot, deleted once loaded. They keep only the text they read or the sizes they measured (in their history), and nothing leaves your computer.

## Tested on

Every change is tested by CI on X11, KDE Plasma 5 and KDE Plasma 6 (Wayland), and GNOME 46 (Wayland with and without the helper, and X11), with the app used like a person would: clicks, keys, the clipboard, Settings and the toys. On openSUSE Tumbleweed and Leap 16, CI checks Text Extractor's Turn on and the openSUSE package.
