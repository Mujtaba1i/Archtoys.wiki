# Color Picker

Pick any pixel on any monitor, see it magnified and named, find colors by name, and copy them in the format you need. Hotkey: `Ctrl+Super+C`.

![Archtoys picking a color, with the pixel magnifier next to the cursor](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/picker.png)

## What it does

| | |
| --- | --- |
| **Pixel magnifier**<br>The pixels around your cursor, 16× larger at first, with the one you'll get outlined. The scroll wheel zooms it from 6× to 24×, in steps of 2, and Archtoys remembers it. A middle click goes back to 16×. | **Live preview, on Wayland too**<br>The color follows your mouse. On Wayland, Archtoys picks from one frozen screenshot. |
| **The color card**<br>Your first format, big, on the color itself. Click the value to type a new one. | **[Color search](#color-search)**<br>Press `Ctrl+F` or the search button and type a name, a word like _sky_, or a code like `#FF46A2`. |
| **Your formats, your order**<br>HEX, RGB, HSL, HSV, CMYK, HSLA, OKLCH, OKLab and HWB. The first is on the card, the rest under **Other formats** next to it. Type plain numbers like `255, 70, 162`, and copying gives `rgb(255,70,162)`. | **Color names**<br>The CSS name when there is one ("Hot Pink"), otherwise the closest of ~32,000 ("≈ Barbie Pink"). |
| **Shades and history**<br>Five shades under the card, each with its value and name, and the last 500 colors you picked in the history row. | **Auto copy**<br>Copies the value on the card the moment you click, without opening the window. |
| **Color editor**<br>The pen on the middle shade (**Edit or compare this color**) opens it: drag saturation, brightness and hue, or type in your formats. Nothing changes until you press Use. | **Compare**<br>Under the shades: your color's contrast with white and with black, and whether text reads well on it. Click either one to compare with any color you like, it's remembered. In the editor, put a picked or typed color next to yours (21 : 1 is black on white). |
| **Pixel-precise picking**<br>The arrow keys move the pick one pixel, `Shift` + the arrow keys ten pixels, `Enter` picks. The value next to the cursor is in your first format. | **Every monitor**<br>Pick on any of your monitors, right up to their edges, also with different scaling per monitor. |
| **Light, dark or your desktop's theme**<br>The dot on the tray icon follows your color, and so can a soft glow behind the window (**Settings → Aurora glow**). | **The color card, solid or gradient**<br>**Settings → Color card** chooses how the picked color fills the big card. |

|                                 Light                                 |                                Dark                                 |
| :-------------------------------------------------------------------: | :-----------------------------------------------------------------: |
| ![Archtoys main window, light theme](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/main-light.png) | ![Archtoys main window, dark theme](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/main-dark.png) |

![The color editor with Compare on: the card shows the selected pink under a dark compare color, 5.80 : 1 contrast between them](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/editor.png)

<details>
<summary>Settings, and the Customize formats panel</summary>

![Settings: the Color Picker's settings, with Color card, Hotkey, Auto copy, Minimize on pick, Show color name, Formats and History](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/settings.png)

![The Customize formats panel: every format with its switch and a handle to drag it](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/formats.png)

</details>

## How to

| To                           | Do                                                                                                                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pick a color                 | Click **Pick a color** or press `Ctrl+Super+C`, then left-click (or move with the arrow keys, one pixel at a time or ten with `Shift`, and press `Enter`). The scroll wheel zooms the magnifier. `Esc` or right-click cancels and brings the previous color back. |
| Find a color by name         | Press `Ctrl+F`, or the search button left of the hotkey (see [Color search](#color-search))                                                                          |
| Copy a value                 | Click the copy icon next to it. You get the full form, like `rgb(255,70,162)`.                                                                                        |
| Enter a color by hand        | Click the big value on the card, or a box, type, and press `Enter`. Plain numbers work.                                                                               |
| Choose and reorder formats   | **Settings → Formats → Customize**: switch formats on or off, drag a row by its handle to change the order. The top one is on the color card.                       |
| Use a shade or an old color  | Click it in the shades or the history row                                                                                                                             |
| Edit a color, or compare two | Click the pen on the middle shade. **Compare** splits the card, **Pick** (or your hotkey) picks the second color, **Use** applies. `Esc` closes and keeps your edit.  |
| Compare with another color   | Click white or black in **Compare**, under the shades. The editor opens on it: choose the color, then **Use**. It stays until you change it again.                     |
| Hide Archtoys while you pick | **Settings → Minimize on pick**                                                                                                                                       |
| Hide the color names         | **Settings → Show color name** (on at first): the name on the color card and the shades                                                                             |
| Clear the history            | **Settings → Color Picker → History → Clear**. It keeps only the current color.                                                                                     |
| Pick from a terminal         | `archtoys --pick` (starts Archtoys if it isn't running)                                                                                                               |

## The color editor's settings

**Settings → Color editor** has three switches:

- **Cancel forgets the edit** (on at first): **Cancel** throws the edit away. Off, Cancel keeps it, like clicking outside.
- **Keep the edit after a restart** (off at first): the editor reopens where you left it.
- **Start fresh when the color changes** (on at first): a new pick, a history color or a search result resets the edit.

All of the Color Picker's settings are on the [Settings](Settings#color-picker) page.

## Color search

Press `Ctrl+F` (or the search button) and type. Results appear as you type, as a grid of color cards, with how many colors matched and how long it took. The color card moves down under the results.

![Color search: typing red shows a grid of red colors, with how many matched and how long it took](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/search.png)

| You type                                 | You get                                                                                                                |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `red`, `blue`, `gray`                    | Colors that really _are_ that color, even without the word in their name (Maroon for red). The exact name comes first. |
| `dark red`, `pale blue`                  | The same, only dark or light ones                                                                                      |
| `sky`, `blue sky`                        | Names with those words, in any order                                                                                   |
| `#FF46A2`, `rgb(255,70,162)`, `oklch(…)` | The nearest named colors                                                                                               |
| `pnik`                                   | A typo is fixed only when nothing matches, and the search says so: _Showing results for pink_                          |

Hovering a result shows it on the color card and shows its value in your first format. Click it (or use the arrow keys and `Enter`) to use it. `Esc`, `Ctrl+F` or a click on the color card goes back to your previous color.

Color names come from [meodai/color-names](https://github.com/meodai/color-names) by David Aerne (MIT).
