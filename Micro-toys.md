# Micro-toys

Micro-toys (since v0.8.0) are small helpers with no page of their own: a hotkey, or your file manager's right-click menu. Each one is off until you switch it on, on Home, and their settings are together in **Settings → Micro-toys**.

| Micro-toy | What it does | Hotkey |
| --- | --- | --- |
| **Screenshot to clipboard** | Drag over an area of the screen and it's copied as a picture, never saved | `Ctrl+Super+S` |
| **Image Resizer** | Resize and convert pictures from your file manager, many at once | right-click |
| **PowerRename** | Rename many files at once from your file manager, with a preview of every new name | right-click |

![Home: the toys with their hotkeys, and the Micro-toys with their switches](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/home.png)

## Screenshot to clipboard

1. Switch it on, on Home.
2. Press `Ctrl+Super+S` (or run `archtoys --screenshot`).
3. Drag over the area you want. It's on the clipboard as a picture, ready to paste. `Esc` cancels.

The screenshot is never saved to a file.

On GNOME before 48, add the shortcut yourself (see [Desktop support](Desktop-Support)) with the command `archtoys --screenshot`.

## Image Resizer

Since v0.9.0. Switch it on, on Home. The first time, Archtoys installs ImageMagick from your system's packages (it asks for your password, like Text Extractor's Turn on), then adds **Image Resizer** to your file manager's right-click menu. Turning it off takes the menu entries away again.

### In the right-click menu

Select one picture or many, and right-click:

- **Dolphin and Thunar**: an **Image Resizer** submenu with Resize to 25%, 50%, 150% or 200%, Fit in 1920 px or 1280 px, Convert to PNG, JPG or WebP, Make smaller, your presets, and Custom...
- **Nautilus** (under **Scripts**) and **Nemo**: one **Image Resizer...** entry that opens a small panel with the same choices as buttons.

The new pictures are saved next to the originals with `-resized` added (`beach-resized.jpg`). Anything that isn't a picture is skipped, and the summary says so: "12 resized, 1 skipped: notes.txt: not a picture". **Open the folder** shows the new pictures. **Make smaller** brings big pictures down to 2560 px on the long side and saves JPG and WebP at 80% quality.

### Custom...

![Image Resizer's Custom window: size, fit, format, where to save, and what happens to each file](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/image-resizer.png)

- **Size** in pixels, percent, centimeters or inches. The chain keeps the proportions.
- **Fit** keeps all of the picture inside the size, **Fill** fills the size and cuts the edges, **Stretch** fills it and squashes the picture.
- **Format**: keep each picture's own, or PNG, JPG or WebP, with the quality for JPG and WebP. "About 9.6 MB → 2.1 MB" estimates the result before you start.
- **Save to**: next to the originals (the default), a folder you choose, or **Replace originals** (red, it asks once before it overwrites).
- **Metadata**: when a picture has it, a line says so. The **i** lists what **Remove it** removes: the place it was taken (GPS), the camera or phone and its settings, the date and time it was taken, the program that made it and a small preview copy. It keeps which way up the picture is. It's off unless you click it.
- **Save as preset** keeps the setup. Presets show in the right-click menu and in the panel.

Resizing uses Lanczos, through ImageMagick. Pictures turned by the camera are turned first, so they come out the right way up.

## PowerRename

Since v1.1.0. Switch it on, on Home, and **Rename with PowerRename** shows in the right-click menu of Dolphin, Thunar, Nemo and Nautilus (under **Scripts**), for files and folders. Turning it off takes the entries away again.

![PowerRename: what to look for and what to put instead on the left, the preview of every new name on the right](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/powerrename.png)

### Renaming

1. Select the files or folders and right-click **Rename with PowerRename**.
2. Click **Search for**: **Patterns and variables** opens, with the codes beside the fields. Type what to look for, and in **Replace with** what to put there, then **Done**. The preview on the right shows every new name as you type, with the changed part in color.
3. Untick a file in the preview to leave it out.
4. Press **Rename** (or `Enter`).

The options under the fields:

- **Use patterns (regular expressions)**: Search for is a pattern (a regular expression). `\d` is a digit, `.*` anything, `( )` a group you put back with `$1`. Patterns match English letters and digits only: `\d` and `\w` don't match other alphabets, and ignoring case works for English letters. A plain search, without patterns, works in every language.
- **Match all occurrences**: every place in a name, not only the first.
- **Case sensitive**: `IMG` and `img` count as different.
- **Number the files**: the counter codes below work in Replace with.
- **Name only**, **Extension only** or **Both**: which part of the name changes.
- **Letters**: as they are, `abc`, `ABC`, `Abc def` or `Abc Def`.
- **Files**, **Folders** and **Subfolders** (the files inside the selected folders, off at first).

### Dates, numbers and the camera

**Patterns and variables** lists every code (also under the **i** beside the fields, **All patterns and variables**). Click a code to put it in the field. **Save preset** keeps both fields with a name of your own.

- **Date and time**: `$YYYY` `$MM` `$DD` `$hh` `$mm` `$ss` and the names of the month and the day (`$MMM` Aug, `$DDDD` Friday). A photo uses the date it was taken, any other file the date it was made.
- **Counter**: `${}` numbers the files in the list's order: `${start=10}`, `${increment=5}` and `${padding=3}` (001, 002) change how. `${rstringalnum=8}`, `${rstringdigit=4}` and `${ruuidv4}` put in random letters, digits or a unique ID.
- **Photos**: `$CAMERA_MODEL` is the camera or phone, `$WIDTH` and `$HEIGHT` the picture's size.

For example, Search for `IMG_` and Replace with `$YYYY-$MM-$DD ` turns `IMG_2041.jpg` into `2026-08-12 2041.jpg`.

### Problems

A name that can't be used is never renamed over anything. The **Problems** tab opens by itself when there is one, and says why:

- two files would get the same new name
- a file with that name is already there
- the name has a `/`, is empty, or is too long
- the folder can't be changed (read-only)

While there is a problem, **Rename** waits. Hold `Shift` and it turns red, **Rename N anyway**: it renames every file without a problem, and leaves the ones with a problem as they were. `Shift+Enter` does the same.

### Saved and recent

The arrow in **Search for** and **Replace with** opens your saved presets and what you searched and replaced last. Click one to use it again. **Edit** renames or deletes the saved ones. **Settings → PowerRename** sets how many recent searches to remember (10 at first), or turns remembering off, and whether PowerRename starts with the options you used last.

### Undo

After a rename, a window says how many files were renamed and where. **Undo** puts every name back as it was, **Show in Files** opens the folder.

