# Micro-toys

Micro-toys (since v0.8.0) are small helpers that are just a hotkey: no window, no page of their own. Each one is off until you switch it on, on Home, and their settings are together in **Settings → Micro-toys**.

| Micro-toy | What it does | Hotkey |
| --- | --- | --- |
| **Screenshot to clipboard** | Drag over an area of the screen and it's copied as a picture, never saved | `Ctrl+Super+S` |

![Home: the toys with their hotkeys, and the Micro-toys with their switches](https://raw.githubusercontent.com/Mujtaba1i/Archtoys/main/docs/screenshots/home.png)

## Screenshot to clipboard

1. Switch it on, on Home.
2. Press `Ctrl+Super+S` (or run `archtoys --screenshot`).
3. Drag over the area you want. It's on the clipboard as a picture, ready to paste. `Esc` cancels.

The screenshot is never saved to a file.

On GNOME before 48, add the shortcut yourself (see [Desktop support](Desktop-Support)) with the command `archtoys --screenshot`.

## Coming next

Image Resizer joins in v0.9.0: right-click pictures in your file manager to resize or convert them. See the [Roadmap](Roadmap).
