# Troubleshooting

## Text Extractor can't be turned on

**Turn on** needs your password (your desktop asks for it in its own window) and your distribution's package manager. If you closed the password window, press **Turn on** again. On a distribution Archtoys doesn't know, or a read-only one, install the package `tesseract` (often `tesseract-ocr`) yourself and press **Check again**. Archtoys needs Tesseract 4.1 or newer.

## My desktop asks for permission the first time

That's expected on Wayland. Archtoys asks your desktop for permission to take a screenshot (for picking) and to register a shortcut (for the hotkey). Allow both once.

## The hotkey doesn't work on Wayland

On Wayland, the hotkey belongs to your desktop's shortcut system (the GlobalShortcuts portal): the first time, your desktop asks you to confirm it. After that, Archtoys' settings show the shortcut your desktop actually uses, with a **Change in System Settings** button (on KDE: **System Settings → Keyboard → Shortcuts → Archtoys**). Older desktops without that portal use a fallback that only works while an X11 app has focus.

To force the fallback, start Archtoys with:

```bash
ARCHTOYS_HOTKEY_BACKEND=x11 archtoys
```

On GNOME before 48 there is no shortcut portal: add your own shortcuts (see [Desktop support](Desktop-Support)).

## No magnifier on Wayland with several monitors

The freeze frame shows one screenshot across all your monitors. If your desktop's screenshot doesn't line up with the monitors (an unusual layout or scaling), Archtoys falls back to the desktop's built-in color picker: it still picks the right color, but without the live preview. Run `archtoys` from a terminal to see why, and please **Report a problem** with that line.

To choose the way of picking yourself, start Archtoys with `ARCHTOYS_PICKER`:

```bash
ARCHTOYS_PICKER=system archtoys   # Wayland: the desktop's own picker (no magnifier)
ARCHTOYS_PICKER=freeze archtoys   # the freeze frame, on X11 too
```

## The GNOME helper says "Extensions are turned off"

GNOME's extensions are switched off as a whole, so the helper can't start. Open the **Extensions** app, turn **Extensions** on at the top, then log out and in again.

## The update didn't work

The dialog says why. The usual reasons:

- **The password wasn't given:** press **Update** again.
- **"isn't in your package source yet":** Fedora's and the AUR's builds can come a little after the release. Try again later.
- **No internet:** the check and the update need GitHub.

**Release page** always works: download the new version from there. See [Updates](Updates).

## Image Resizer or PowerRename isn't in the right-click menu

- Check it's on, on Home (Micro-toys). PowerRename's switch is also in **Settings → PowerRename → In the right-click menu**.
- **Thunar** reads its menu when it starts: close every Thunar window (or run `thunar -q`) and open it again.
- **Nautilus** puts it under **Scripts**.
- **Dolphin** needs the file to be allowed to run: Archtoys sets that, but if you copied it yourself, run `chmod +x ~/.local/share/kio/servicemenus/archtoys-image-resizer.desktop` (for PowerRename, `archtoys-powerrename.desktop`).
- Turning it off and on again writes the menu entries again.

## Where Archtoys keeps its settings

In `~/.config/archtoys-color-picker/config.json`. A setting in it that makes no sense goes back to its default on its own, the others stay. Delete the file (with Archtoys closed) to start over with every default. Every setting is explained in [Settings](Settings).

## Something else is wrong

Open **Settings** and click **Report a problem**. It opens a new GitHub issue with your version, how it was installed, your distro, desktop and the picker and hotkey methods already filled in, so you only describe what's broken. Archtoys sends nothing itself, and no file paths, user names or colors are included.

Running `archtoys` from a terminal also prints which picker and hotkey method it's using, and why it fell back if it did.
