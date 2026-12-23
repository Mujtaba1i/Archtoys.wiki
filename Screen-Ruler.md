# Screen Ruler

Measure anything on screen, the way it looks: a button, the gap between two boxes, a line of text. Press `Ctrl+Super+M` (or **Measure**) and the screen freezes with a small toolbar at the top. The edges are where the color changes.

|                                 Its page                                 |                                Measuring                                 |
| :-------------------------------------------------------------------: | :-----------------------------------------------------------------: |
| ![The Screen Ruler's page: the Measure button, the four modes, the latest measurement drawn to scale and the history](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/ruler-page.png) | ![The Screen Ruler measuring the space around the cursor: lines reach to the edges each way, with the size next to them](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/ruler.png) |

## Modes

| Mode           | Measures                                                         | Key      |
| -------------- | ---------------------------------------------------------------- | -------- |
| **Bounds**     | A box you drag                                                   | `Ctrl+1` |
| **Spacing**    | From the cursor to the edges, across and up and down             | `Ctrl+2` |
| **Horizontal** | From the cursor to the edges, across only                        | `Ctrl+3` |
| **Vertical**   | From the cursor to the edges, up and down only                   | `Ctrl+4` |

## How to

| To                                  | Do                                                                                                   |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Copy the size                       | Click, or `Enter`. In Bounds, drag a box, then `Enter`, `Ctrl+C` or **Copy**.                        |
| Measure several boxes               | `Shift`-click keeps the box on the screen, then drag the next one. **Copy all** copies them all (3 at most). |
| Move one pixel                      | The arrow keys (ten pixels with `Shift`). In Bounds they move the box.                               |
| Fix a box in Bounds                 | Drag inside it to move it, or a corner or an edge to resize it. `Ctrl` + the arrow keys make it one pixel bigger or smaller (ten with `Shift`). |
| Change how much a color must differ to be an edge | The scroll wheel, or the − and + buttons (**Settings → Change the tolerance with**). The `+` (or `=`) and `-` keys work either way. |
| Always open in one mode             | **Settings → Mode when it opens**: **Last used** (at first), **Bounds**, **Spacing**, **Horizontal** or **Vertical** |
| Measure in cm or inches             | **Settings → Units**, when your screen reports its size (most monitors do, some projectors don't)   |
| Measure the way apps see sizes      | **Settings → Scaled pixels** (since v1.2.0, off at first). On a screen scaled to 200%, a 100 px button then measures 100 px instead of the 200 screen pixels it covers. |
| Measure across screens              | A measure stops at the edge of the screen it's on, so it's never bigger than that screen. With more than one screen, **Settings → Across screens** lets it go on to the next one (never bigger than your screens added up). |
| Cancel                              | `Esc`                                                                                                |
| See older measurements              | The history on its page (sizes only, the last 500, never the screen). Click one to draw it again, with its real size on this screen ("≈ 9.5 × 2.5 cm on this screen") when the screen reports it. Delete one, or all with **Clear all** (or **Settings → Screen Ruler → History → Clear**). |
| Measure from a terminal             | `archtoys --measure` (starts Archtoys if it isn't running)                                          |

## Credits

The Screen Ruler is inspired by the ruler in [PixelKit](https://github.com/Kuucheen/PixelKit) by Kuucheen (MIT).
