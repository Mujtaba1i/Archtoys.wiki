# FancyZones

FancyZones (since v1.0.0) cuts each screen into zones, and a window you drop on a zone fills it. Columns for side-by-side work, a big main zone with a side one for chat, a grid for many small windows: draw the layout once, then drop windows into it.

It is off until you want it: switch on **Use FancyZones** at the top of its page. While it's off, Archtoys leaves your windows alone.

![The FancyZones page: Use FancyZones, your screens with the layout each one uses, the layouts to choose from and How it works](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/fancyzones.png)

## Putting a window in a zone

| To | Do |
| --- | --- |
| Drop a window on a zone | Hold `Shift` while you drag the window. The zones show, the one under the pointer lights up, and letting go puts the window there. |
| Use another layout for just this window | Drag the window to the top of the screen: the **Snap Assistant** opens as a strip hanging from the top (new in v1.2.0) with a few ready layouts. Drop the window on a zone of any of them. |
| Move a window to the next zone | `Win` + the arrow keys (switch it on in **How it works**. Off, they do what your desktop sets.) |
| Put a window in a zone by its number | `Win+Ctrl+1` to `9`, with the same switch as `Win` + the arrow keys |
| Bring up the next window in the same zone | `Win+Ctrl+Page Down` (since v1.2.0). It has its own switch in **How it works**, off at first. |
| Take a window out of a zone | Drag it off the zones and drop it. It gets back the size it had before its first zone, unless you resized it since. |
| Turn the Snap Assistant off | **How it works → Snap Assistant**. Archtoys then shows nothing more while you drag. |
| Hold another key than `Shift` | **How it works → Show the zones while holding → Change**, then press `Ctrl`, `Alt` or `Super`. On KDE Plasma it's always `Shift`. |

| Holding `Shift` while dragging | The Snap Assistant |
| :---: | :---: |
| ![A window dragged with Shift held: the zones show over the screen and the one under the pointer is lit](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/shift-drag.png) | ![The Snap Assistant: a window dragged to the top of the screen, the layouts in a strip there, the zone under the pointer lit and the screen it fills tinted](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/snap-assistant.png) |

## Layouts

Each screen has its own layout. Click a screen in **Your screens**, then a layout under **Layouts for** that screen. **Columns**, **Rows**, **Main + side** and **Grid** are there from the start, and **New layout** makes your own.

| To | Do |
| --- | --- |
| Change a layout | Select it and press **Edit the layout** |
| Make a new one | **New layout**, then edit it |
| Delete a layout | Rest the mouse on it and click the trash. The last layout can't be deleted, and screens that used a deleted layout go back to the first one. |

## The layout editor

The editor covers the screen you're editing, so you see the zones at their real size.

![The layout editor: two zones, the selected one with Split side by side, Split top and bottom and Delete, and the bar at the top with the name, Space between zones, Cancel and Save](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/zones-editor.png)

| To | Do |
| --- | --- |
| Cut a zone in two | Click it, then **Split side by side** or **Split top and bottom** |
| Take a zone out | Click it, then **Delete**. The zone next to it gets its room. |
| Merge two zones | `Shift` + click both |
| Resize zones | Drag the line between them |
| Name the layout | The **Name** field in the bar at the top |
| Leave a gap between windows | **Space between zones**, in px |
| Keep it | **Save**. **Cancel** or `Esc` leaves without saving. |

## On each desktop

- **KDE Plasma (Wayland):** your layouts become KWin's own tiles, so KWin does the dragging: hold `Shift` while dragging, the way KDE always has. On KDE Plasma 6 the Snap Assistant shows while you hold `Shift` (since v1.0.2): a small tab hangs at the top of the screen, drag onto it and the layouts open there. Without `Shift` nothing of Archtoys shows, and KWin's own previews (a window dragged to an edge or the top) work as without it. Plasma 5 doesn't tell apps when `Shift` is held, so there it has none.
- **GNOME:** FancyZones needs the [GNOME helper](Desktop-Support#the-gnome-helper), which follows the drag for Archtoys and takes the `Win` and `Win+Ctrl` keys.
- **X11:** works on any desktop.

`Win+Ctrl+1` to `9` and `Win+Ctrl+Page Down` work on X11, KDE Plasma and GNOME (with the helper).
