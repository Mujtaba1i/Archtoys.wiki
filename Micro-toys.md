# Micro-toys

Micro-toys (since v0.8.0) are small helpers with no page of their own: a hotkey, or your file manager's right-click menu. Each one is off until you switch it on, on Home. Their settings are in **Settings → Micro-toys**, and PowerRename has its own **Settings → PowerRename** (see [Settings](Settings)).

| Micro-toy | What it does | Hotkey |
| --- | --- | --- |
| **[Screenshot to clipboard](#screenshot-to-clipboard)** | Drag over an area of the screen and it's copied as a picture, never saved | `Ctrl+Super+S` |
| **[Image Resizer](Image-Resizer)** | Resize, convert, rotate and flip pictures from your file manager, many at once | right-click |
| **[PowerRename](PowerRename)** | Rename many files at once from your file manager, with a preview of every new name | right-click |

![Home: the toys with their hotkeys, and the Micro-toys with their switches](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/home.png)

## Screenshot to clipboard

1. Switch it on, on Home.
2. Press `Ctrl+Super+S` (or run `archtoys --screenshot`).
3. Drag over the area you want. It's on the clipboard as a picture, ready to paste. `Esc` cancels.

The screenshot is never saved to a file. Change the hotkey in **Settings → Micro-toys → Screenshot to clipboard hotkey**.

On KDE Plasma 6, switching it on also turns on pictures in Plasma's clipboard history (Klipper), so your screenshots show there too. Archtoys never turns that off again, even when you switch the Micro-toy off.

On GNOME before 48, add the shortcut yourself (see [Desktop support](Desktop-Support)) with the command `archtoys --screenshot`.

## Image Resizer

Resize, convert, rotate and flip pictures from the right-click menu. Everything about it is on its own page: **[Image Resizer](Image-Resizer)**.

## PowerRename

Rename many files at once from the right-click menu, with a live preview and Undo. Everything about it is on its own page: **[PowerRename](PowerRename)**.
