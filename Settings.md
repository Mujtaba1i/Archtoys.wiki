# Settings

Open **Settings** at the bottom of the sidebar. Every change is kept at once, there is nothing to save. Here is every setting, in the order Settings shows them, with what it is at first. FancyZones and Awake's own choices are on their pages, not here.

On GNOME, while the [GNOME helper](Desktop-Support#the-gnome-helper) is off, a card at the top offers it: **Turn on** (it logs you out once), then **Log out** while it waits for you to log in again.

## Home

| Setting | Does | At first |
| --- | --- | --- |
| **Show what each toy does** | Home shows a line about each toy under its name. Off: only the names and how to start them. | Off |

## Captures

Only where a capture can leave the mouse pointer out: KDE Plasma (Wayland) with Archtoys installed from a package (not the AppImage or tarball), and GNOME (Wayland) with the helper.

| Setting | Does | At first |
| --- | --- | --- |
| **Hide the mouse pointer in captures** | The frozen screen is taken without the pointer, for the Color Picker, Text Extractor and the Screen Ruler | On |

## Color Picker

See [Color Picker](Color-Picker).

| Setting | Does | At first |
| --- | --- | --- |
| **Color card** | **Solid** or **Gradient**: how the picked color fills the big card | Solid |
| **Hotkey** | The key that starts a pick. On Wayland your desktop manages it, and **Change** opens its shortcut settings. | `Ctrl+Super+C` |
| **Auto copy** | Copies the first format as soon as you pick | Off |
| **Minimize on pick** | **Hide the window while you pick** | Off |
| **Show color name** | The name on the color card and the shades | On |
| **Formats** | **Choose the formats and their order** with **Customize**. The top one is on the color card. | HEX, RGB, HSL and CMYK |
| **History** | Keeps the last 500 colors. **Clear** keeps only the current one. | |

## Color editor

| Setting | Does | At first |
| --- | --- | --- |
| **Cancel forgets the edit** | **Cancel** throws the edit away. Off: Cancel keeps it, like clicking outside. | On |
| **Keep the edit after a restart** | The editor reopens where you left it | Off |
| **Start fresh when the color changes** | A new pick, a history color or a search result resets the edit | On |

## Text Extractor

See [Text Extractor](Text-Extractor).

| Setting | Does | At first |
| --- | --- | --- |
| **Hotkey** | The key that starts a capture | `Ctrl+Super+T` |
| **After selecting text** | **Show tools**: the toolbar with Copy, Copy as one line, Open and Find font (`Enter` copies). **Copy and close**: the text is copied and the capture closes. | Show tools |
| **Stay minimized** | Minimizes Archtoys for a capture and keeps it minimized afterwards | Off |
| **Line breaks** | **Keep** them (for code and lists) or **Join** them (for paragraphs) | Keep |
| **Engine** | The Tesseract version, and whether a newer one is in your system's packages (checked once a day). **Update** shows when there is one. Before it's on: **Turn on**. | |
| **Languages** | The languages Archtoys downloaded and the room they take. **Delete** removes them, they download again when needed. | |
| **History** | Text only, the last 500. **Clear** deletes it. | |

## Font finder

See [Font finder](Text-Extractor#font-finder).

| Setting | Does | At first |
| --- | --- | --- |
| **Find fonts online** | Downloads fonts from Google Fonts while searching. Off: only the fonts on your computer. | Asked the first time |
| **Downloaded fonts** | How many and how big. **Delete** asks **Delete the downloaded fonts?** first (**Keep** or **Delete**), then later searches download them again. | |
| **Saved pictures** | The pictures of your selections. **Delete** removes them, the fonts found stay. | |

## Screen Ruler

See [Screen Ruler](Screen-Ruler).

| Setting | Does | At first |
| --- | --- | --- |
| **Hotkey** | The key that starts measuring | `Ctrl+Super+M` |
| **Change the tolerance with** | The **Scroll wheel**, or the **− and + buttons** on the toolbar | Scroll wheel |
| **Mode when it opens** | **Last used**, or always **Bounds**, **Spacing**, **Horizontal** or **Vertical** | Last used |
| **Units** | **px**, **cm** or **in**. cm and inches when the screen reports its size. | px |
| **Scaled pixels** | Sizes as apps see them: at 200% a 100 px button measures 100 px. Off: screen pixels, the same button covers 200. | Off |
| **Across screens** | With more than one screen: a measure can go on to the next screen. Off: it stops at the edge of its screen. | Off |
| **History** | Sizes only, the last 500. **Clear** deletes it. | |

## Awake

Only on GNOME with the Caffeine extension installed. See [Awake](Awake).

| Setting | Does | At first |
| --- | --- | --- |
| **Awake in Quick Settings** | Shows Awake's Quick Settings tile next to Caffeine's own | Off |

## Micro-toys

Switching a Micro-toy on or off is on Home. See [Micro-toys](Micro-toys).

| Setting | Does | At first |
| --- | --- | --- |
| **Screenshot to clipboard hotkey** | The key that starts a screenshot | `Ctrl+Super+S` |
| **Image Resizer: a notification when it's done** | How many pictures were resized, and where they were saved | On |

## PowerRename

See [PowerRename](PowerRename).

| Setting | Does | At first |
| --- | --- | --- |
| **In the right-click menu** | PowerRename in Dolphin, Nautilus, Nemo and Thunar (the same switch as on Home) | Off |
| **Remember what I searched and replaced** | The recent searches in the lists of Search for and Replace with | On |
| **How many to remember** | From 1 to 50, the newest first | 10 |
| **Start with the options I used last** | Patterns, case, numbering and the rest. Off: always the defaults. | On |

## App

| Setting | Does | At first |
| --- | --- | --- |
| **Theme** | **Light**, **Dark** or **Desktop** (follows your desktop) | Desktop |
| **Aurora glow** | A soft glow behind the window in the color you picked last | Off |
| **Start on login** | Starts Archtoys in the tray when you log in | Off |
| **Minimize to tray on close** | Closing the window keeps Archtoys running in the tray | On |
| **Reduce motion** | Fewer moving things: the font search shows its best guess instead of changing fonts | Off |
| **Check for updates** | Once a day, after Archtoys starts. **Check now** asks right away. See [Updates](Updates). | On |
| **About Archtoys** | **Open**: the version, credits and licences (see below) | |
| **Buy me a coffee** | **Support** opens the page for a one-time tip | |
| **Report a problem** | **Report** opens a GitHub issue with the app and system details filled in (see [Troubleshooting](Troubleshooting#something-else-is-wrong)) | |

## About

**Settings → About Archtoys → Open** shows the version and licence, what Archtoys is made with, the credits (Tesseract OCR, **Tesseract language data**, whatlang, the color names by David Aerne, PixelKit, Vorssaint, Tiling Shell and Linux-PowerToys, ImageMagick and Slint, each with its website), and **Open-source licences**: every library Archtoys is built from, with its licence. **Back to Settings** goes back.

Settings are kept in `~/.config/archtoys-color-picker/config.json`.
