# PowerRename

PowerRename (since v1.1.0) renames many files at once from your file manager's right-click menu, with a preview of every new name before anything changes. It's a [Micro-toy](Micro-toys).

Switch it on, on Home (or **Settings → PowerRename → In the right-click menu**), and **PowerRename** shows in the right-click menu of Dolphin, Thunar, Nemo and Nautilus (under **Scripts**), for files and folders. Turning it off takes the entries away again.

![PowerRename: what to look for and what to put instead on the left, the preview of every new name on the right](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/powerrename.png)

## Renaming

1. Select the files or folders and right-click **PowerRename**.
2. Click **Search for**: **Patterns and variables** opens, with the codes beside the fields. Type what to look for, and in **Replace with** what to put there, then **Done**. The preview on the right shows every new name as you type, with the changed part in color.
3. Untick a file in the preview to leave it out.
4. Press **Rename** (or `Enter`).

The options under the fields:

- **Use patterns (regular expressions)**: Search for is a pattern (a regular expression). `\d` is a digit, `.*` anything, `( )` a group you put back with `$1`. Patterns match English letters and digits only: `\d` and `\w` don't match other alphabets, and ignoring case works for English letters. A plain search, without patterns, works in every language. A pattern that can't work says why under the field, in orange: "Not a pattern: ..."
- **Match all occurrences**: every place in a name, not only the first.
- **Case sensitive**: `IMG` and `img` count as different.
- **Number the files**: the counter codes below work in Replace with.
- **Name only**, **Extension only** or **Both**: which part of the name changes.
- **Letters**: as they are, `abc`, `ABC`, `Abc def` or `Abc Def`.
- **Files**, **Folders** and **Subfolders** (the files inside the selected folders, off at first).

### Keys

| Key | Does |
| --- | --- |
| `Enter` | Renames |
| `Tab`, `Shift+Tab` | Go from **Search for** to **Replace with** and back |
| `Esc` | In a field, leaves it (the text stays). Again, closes PowerRename. It also closes an open list or Patterns and variables first. |
| `Shift` held | **Rename N anyway** (see [Problems](#problems)) |

## S.P.R: what your names share

S.P.R (Smart Pattern Recognition) looks at the selected names and finds what they share: a word they start with, a date, a word they all have. When you haven't typed anything yet, it fills **Search for** with the best one (a small star next to the field says so) and the preview opens on **Renamed**. Type your own and it steps aside.

The arrow in **Search for** lists the others under **Found in your names**, each with how many names have it. Click one to use it. S.P.R only ever fills Search for, never Replace with.

## The preview

The tabs over the preview: **All** shows every file, **Renamed** only the ones that change, and **Problems** appears when a name can't be used.

## Dates, numbers and the camera

**Patterns and variables** lists every code in three groups: **Patterns**, **Date and time** and **Counter and more**. Resting the mouse on the **i** beside **Replace with** shows two examples (`$YYYY-$MM-$DD`, **The date each photo was taken**, and `${start=1,padding=3}`, a number for each file) and **All patterns and variables**, which opens the full list. Click a code to put it in the field. **Save preset** keeps both fields with a name of your own: type the **Name**, then **Save** (the ✕ beside it is **Don't save**). **Done** keeps what you typed, **Cancel** puts both fields back as they were.

| Code | Gives |
| --- | --- |
| `$YYYY`, `$YY` | The year: 2026, 26 |
| `$MM`, `$MMM`, `$MMMM` | The month: 08, Aug, August |
| `$DD`, `$DDD`, `$DDDD` | The day: 14, Fri, Friday |
| `$hh`, `$mm`, `$ss`, `$fff` | The hour, minute, second and milliseconds |
| `${}` | A number for each file, in the list's order: 1, 2, 3 |
| `${start=10}` | Counting from 10: 10, 11, 12 |
| `${increment=5}` | Counting in fives: 1, 6, 11 |
| `${padding=3}` | With zeros in front: 001, 002, 003 |
| `${rstringalnum=8}` | 8 random letters and digits |
| `${rstringdigit=4}` | 4 random digits |
| `${ruuidv4}` | A unique ID |
| `$CAMERA_MODEL` | The camera or phone a photo was taken with |
| `$WIDTH`, `$HEIGHT` | A picture's size |

A photo uses the date it was taken, any other file the date it was made. The counter's settings go together in one code: `${start=1,padding=3}` gives 001, 002, 003.

For example, Search for `IMG_` and Replace with `$YYYY-$MM-$DD ` turns `IMG_2041.jpg` into `2026-08-12 2041.jpg`.

**Patterns** (in Search for, with patterns on): `.` any one character, `*` none or more of the last, `+` one or more of the last, `\d` a digit, `\w` a letter or digit, `\s` a space, `[abc]` one of a, b, c, `^` and `$` the start and the end, `( )` a group, and `$1` the first group, in Replace with.

## Another picture format

Give a picture another format's extension (`photo.png` to `photo.jpg`) and PowerRename converts it with ImageMagick, the way [Image Resizer](Image-Resizer) does. A note under the preview says what that means:

- a picture made a JPG loses its see-through parts (they turn white)
- an animated GIF or WebP keeps only its first frame
- JPG, WebP, HEIC and AVIF lose a little quality

Converting needs ImageMagick: when it isn't installed, those files are in **Problems**, and turning on Image Resizer installs it. **Undo** puts the original picture back.

## Problems

A name that can't be used is never renamed over anything. The **Problems** tab opens by itself when there is one, and says why:

- two files would get the same new name
- a file with that name is already there
- the name has a `/`, is empty, or is too long
- the folder can't be changed (read-only)

While there is a problem, **Rename** waits. Hold `Shift` and it turns red, **Rename N anyway**: it renames every file without a problem, and leaves the ones with a problem as they were. `Shift+Enter` does the same.

## Saved and recent

The arrow in **Search for** and **Replace with** opens your saved presets and what you searched and replaced last. Click one to use it again. **Edit** (**Rename or delete saved searches**) renames or deletes the saved ones.

## Undo

After a rename, a window says how many files were renamed and where. **Undo** puts every name back as it was. **Show in Files** opens the folder in your file manager with the renamed files selected.

## Settings

**Settings → PowerRename**:

- **In the right-click menu**: the same switch as on Home.
- **Remember what I searched and replaced** (on at first): the recent lists under the arrows.
- **How many to remember**: from 1 to 50, 10 at first.
- **Start with the options I used last** (on at first): off, PowerRename always starts with the defaults.

From a terminal, `archtoys --rename FILES` opens PowerRename on those files, the way the right-click menu does.
