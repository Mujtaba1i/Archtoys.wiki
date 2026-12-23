# Text Extractor

Copy the text in any part of the screen: a picture, a video, a PDF, an app that won't let you select its text. Press `Ctrl+Super+T` (or **Extract text**), drag over the text, and copy it. You only pick the area: Archtoys finds the language itself.

It is off until you want it: press **Turn on** and Archtoys installs the free [Tesseract](https://github.com/tesseract-ocr/tesseract) engine from your distribution's own packages (Arch, Fedora, openSUSE, Debian, Ubuntu and their families), with your password. **Cancel** stops the install while it runs. It asks for the password even when Tesseract is already there, so the version is one Archtoys works with. On read-only systems (Fedora Silverblue, SteamOS), install `tesseract` the way your system installs software, then press **Check again**.

![Text Extractor capturing a paragraph: the selected area is outlined, each word it read is boxed, and the toolbar under it offers Copy, Copy as one line and Open](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/text-capture.png)

|                                                     Text Extractor                                                      |                                                Opened from the history                                                 |
| :----------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------: |
| ![Text Extractor's page: the Extract text button, the latest text, and the history with each text's language and time](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/text-extractor.png) | ![One history entry opened: the full text, and its language, how sure Archtoys was, the text size and the words](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/text-detail.png) |

## How to

| To                                  | Do                                                                                                   |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Move the box while you drag         | Hold `Shift`                                                                                         |
| Nudge it one pixel                  | The arrow keys (it reads the text again)                                                            |
| Copy                                | `Enter`, or **Copy** on the toolbar. **Copy as one line** joins the lines.                          |
| See it in Archtoys                  | **Open** on the toolbar opens Archtoys on the new history entry                                     |
| Keep or join the line breaks        | **Settings → Line breaks**: **Keep** (at first, for code and lists) or **Join** (for paragraphs)    |
| Find which font it's in             | **Aa Find font** on the toolbar ([Font finder](#font-finder))                                       |
| Cancel                              | `Esc`                                                                                                |
| Copy without the toolbar            | **Settings → After selecting text → Copy and close**                                                 |
| Keep Archtoys out of the way        | **Settings → Stay minimized**                                                                        |
| See or reuse an older text          | Click it in the history (the last 500): its language, how sure Archtoys was, the text size and the words. Delete one, or all with **Clear all** (or **Settings → Text Extractor → History → Clear**). |
| Fix a word it read wrong            | Open the entry in the history and click the text to edit it. **Copy** then copies your fixed text. |
| Find the font of an older text      | Open it in the history and use **What font is this?** under the text (its picture is kept for 30 days) |
| Extract from the tray               | **Extract text** in the tray's menu                                                                  |
| Extract from a terminal             | `archtoys --extract` (starts Archtoys if it isn't running)                                          |

## The engine and its languages

**Settings → Text Extractor → Engine** shows the Tesseract version you have. Once a day Archtoys checks whether your system's packages have a newer one, and when they do, **Update** installs it (with your password, like Turn on).

**Settings → Text Extractor → Languages** lists the languages Archtoys downloaded and the room they take. **Delete** removes them: they download again the next time they're needed.

## Your history is encrypted

The history and its pictures are encrypted on disk, with a key kept in your desktop's keyring (GNOME Keyring or KDE Wallet), which opens when you log in. Without a keyring the history stays in memory, for as long as Archtoys runs.

## Which languages it reads

English, plus every language Tesseract has. Archtoys reads with English and your own languages first (your system language, keyboard layouts and input methods), and when that isn't sure, with one language of every writing system side by side, and keeps the reading it is surest of. Those languages download once, the first time they're needed (about 32 MB), from Tesseract's own [language data](https://github.com/tesseract-ocr/tessdata_fast) on GitHub. Reading the text never needs the internet, and nothing you capture is sent anywhere. Offline, it reads with the languages it already has.

When a reading still isn't sure, Archtoys downloads that language's bigger, more accurate data once (from Tesseract's [best data](https://github.com/tesseract-ocr/tessdata_best)) and reads again. On a slow connection it doesn't wait: you get the quick reading, and the better data is used next time. Faint text (gray on gray, a dimmed label) is made dark on white before it's read, and Georgian, Amharic, Sinhala, Telugu, Kannada, Malayalam, Gujarati, Punjabi and Tibetan are read too. A short line is named by its letters and common words (é and _pour_ say French, ñ and _más_ Spanish), and when nothing gives it away, English.

Tested on 24 languages, from a word to a paragraph, 14 to 64 px, light and dark, bold, colored and compressed: 98% of the text comes back right. English, Spanish, French, German, Portuguese, Italian, Dutch, Turkish, Polish, Indonesian, Russian, Ukrainian, Greek, Arabic, Urdu, Hindi, Bengali, Tamil, Thai, Chinese (simplified and traditional), Japanese and Korean read 93-100% right, Vietnamese and Persian about 94%. Short phrases mixed with English, decorative fonts and very small or blurry text read worse, so check the text before you use it, and please [report](https://github.com/Mujtaba1i/Archtoys/issues) what it gets wrong.

## Font finder

Which font is that? Select the text with Text Extractor and press **Aa Find font**. Archtoys opens on a new history entry and compares your selection with fonts, word by word: it draws the words it read in each font that could match and keeps the ones that look most alike.

![The font finder's answer: the font's name drawn in it and how sure Archtoys is, its size in px and pt, its weight and style, the text and background colors and their contrast, the other guesses, and your selection above the guess](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/font-finder.png)

- **The fonts on your computer first, every time.** That's where most text on your screen comes from, and it needs no download.
- **Google Fonts too, if you turn it on.** The first time, Archtoys asks: **Find the font online?** with **Use only local fonts** or **Turn on**. Yes downloads a list of every Google Fonts family (about 10 MB, once), which picks a dozen that could match, and only those fonts are downloaded (usually 2 to 8 MB the first times, less after) from [Google Fonts on GitHub](https://github.com/google/fonts). Later searches reuse them. The list is updated monthly in [archtoys-font-index](https://github.com/Mujtaba1i/archtoys-font-index) and checked (SHA-256) before it's used.
- **Your selection never leaves your computer.** Only font files are downloaded, and the comparing happens on your computer.
- **The answer:** the font's name drawn in it and how sure Archtoys is, its size in px and pt, weight and style, the text and background colors with their contrast, up to three guesses to switch between (**Guesses, click to try one**), your selection above the guess, and a box to see any text in the guess. **Copy name** copies it, **Search again** reruns it (say, after turning on Google Fonts). While it searches, **Best so far:** shows the font that matches best yet, and **Stop** ends the search. When no font comes close, it says **No font matched well enough** and why.
- **Every entry keeps a picture of your selection** for 30 days, so you can find its font later. After that the entry stays as text, and its font entry says **The picture was deleted**. Past 100 MB the oldest pictures go first.
- **Settings → Font finder:** turn Google Fonts on or off, delete the downloaded fonts, or delete the saved pictures (the fonts found stay). **Settings → Reduce motion** shows the best guess while it searches instead of every font flashing past.

It's a best guess, not a sure answer, and Archtoys says so the first time. Your screen's scaling, its font smoothing and hinting, the text's size, bold or styled text and how much text you select all make it better or worse. Fonts made from the same design (Liberation Sans and Arimo, for example) look the same to it, so the right family is often among the guesses rather than first. Find font is grayed out when the text itself wasn't read surely enough, since it compares the words it read.

## Credits

Text Extractor uses [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) and its [language data](https://github.com/tesseract-ocr/tessdata_fast) (Apache-2.0), installed and downloaded on your computer, not built into Archtoys, and [whatlang](https://github.com/greyblake/whatlang-rs) (MIT) to tell languages apart.
