# Image Resizer

Image Resizer (since v0.9.0) resizes, converts, rotates and flips pictures from your file manager's right-click menu, many at once. It's a [Micro-toy](Micro-toys).

Switch it on, on Home. The first time, Archtoys installs ImageMagick from your system's packages (it asks for your password, like Text Extractor's Turn on), then adds **Image Resizer** to your file manager's right-click menu. Turning it off takes the menu entries away again.

## In the right-click menu

Select one picture or many, and right-click:

- **Dolphin and Thunar**: an **Image Resizer** submenu with Resize to 25%, 50%, 150% or 200%, Fit in 1920 px or 1280 px, Convert to PNG, JPG or WebP, Make smaller, your presets, and Custom...
- **Nautilus** (under **Scripts**) and **Nemo**: one **Image Resizer...** entry that opens a small panel with the same choices as buttons, your presets under **My presets**.

The new pictures are saved next to the originals with `-resized` added (`beach-resized.jpg`). **Make smaller** brings big pictures down to 2560 px on the long side and saves JPG and WebP at 80% quality.

## While it works, and after

When it takes more than a second, a window shows how far along it is ("Resizing 7 of 12") with the picture it's on. **Stop** (or closing the window) stops after the current picture.

When it's done, a notification says how many were resized and where they were saved: "12 resized, 1 skipped", with why for the skipped ones ("notes.txt: not a picture") and how much smaller they got. Anything that isn't a picture is skipped. You can turn the notification off in **Settings → Micro-toys → Image Resizer: a notification when it's done** (on at first). When nothing could be resized, it tells you anyway.

If ImageMagick was removed, a notification says so: turn Image Resizer on again in Archtoys (Home, Micro-toys) and it installs it.

## Custom...

![Image Resizer's Custom window: size and fit, Rotate or flip with a preview of each picture, format, where to save, and the size before and after](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/image-resizer.png)

- **Size** in pixels, percent, centimeters or inches. The chain keeps the proportions.
- **Fit** keeps all of the picture inside the size, **Fill** fills the size and cuts the edges, **Stretch** fills it and squashes the picture.
- **Turn**: switch on **Rotate or flip**, then **Rotate left**, **Rotate right**, **Flip sideways** or **Flip upside down**. A preview shows the picture turned. With several pictures, click one in the row under the preview to turn just that one (a mark shows which are turned), or keep **Same turn for all N pictures** on. Nothing changes until you press Resize.
- **Format**: keep each picture's own, or PNG, JPG or WebP, with the quality for JPG and WebP. "About 9.6 MB → 2.1 MB" estimates the result before you start.
- **Save to**: next to the originals (the default), a folder you choose, or **Replace originals** (red, it asks once before it overwrites).
- **Metadata**: when a picture has it, a line says so. The **i** lists what **Remove it** removes: the place it was taken (GPS), the camera or phone and its settings, the date and time it was taken, the program that made it and a small preview copy. It keeps which way up the picture is. It's off unless you click it.

## Presets

**Save as preset** keeps the setup with a name. Presets show in the right-click menu and in the panel (**My presets**). To delete one, open the preset list at the top of Custom..., rest the mouse on it and click the trash.

## How it resizes

Resizing uses Lanczos, through ImageMagick. Pictures turned by the camera are turned first, so they come out the right way up.

From a terminal, `archtoys --resize ACTION FILES` does what the right-click menu does (see [Using Archtoys](Using-Archtoys#from-a-terminal)).
