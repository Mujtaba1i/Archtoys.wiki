# Awake

Awake (since v0.9.0) keeps your computer from going to sleep for as long as you choose: while something big downloads, a video renders, or you read without touching the mouse. The idea comes from [Vorssaint](https://github.com/vorssaint/vorssaint-utils).

## Keeping it awake

![Awake page: Awake on for 30 minutes with the time left in a ring and Stop, the lengths from 15m to 8h, infinity and Until, Add or take time, and Keep the screen on](https://raw.githubusercontent.com/wiki/Mujtaba1i/Archtoys/images/awake.png)

Open **Awake** from the sidebar, from its row on Home, or with a click on the tray icon (a small panel opens over the tray). Then pick how long:

- **15m, 30m, 1h, 2h, 4h, 8h**: that long from now.
- **∞**: until you turn it off.
- **Until...**: until a time of day. **Keep awake until** asks for the **Hour** and **Minute**, then **Start**. The time follows your system's clock, with AM and PM only if your system uses them.

Clicking the length that's running again stops it, and so does **Stop**. While it runs:

- the ring around the cup shows the time left: full when it starts, empty when time is up
- **−15m, +15m, +30m, +1h** (under **Add or take time**) take or add time
- Home shows how long is left next to Awake

When time is up you get a notification: "Time's up. Awake stopped. Your computer can sleep again."

## The screen

**Keep the screen on** is on at first: the screen stays on and the computer stays awake. Turn it off when only the computer must stay awake (a download, music) and the screen may still turn off and lock as usual.

## From the tray

A click on the tray icon opens Awake's panel next to the mouse: the same lengths, adding time, the screen switch and **Open Archtoys**. Esc or a click elsewhere closes it. Where the desktop can't open the panel, the tray's menu has **Keep awake** with the same choices, **Add 15 minutes** and **Stop keeping awake**.

## In GNOME's Quick Settings

With the [GNOME helper](Desktop-Support#the-gnome-helper), Awake has its own tile in GNOME's Quick Settings (since v1.2.0), while Archtoys runs. Turning the tile on keeps the computer awake until you turn it off, turning it off stops Awake.

If the Caffeine extension is installed, it has its own tile, so Awake's is hidden. **Settings → Awake → Awake in Quick Settings** shows it anyway (this setting is there only when Caffeine is installed).

## When the desktop says no

If your desktop doesn't let Archtoys keep the computer awake, a red card on Awake's page says so. **Settings → Report a problem** then includes why, so please report it.

## How it works

Archtoys asks the desktop (its Inhibit portal) not to sleep, and where there's no portal, the system itself (logind). When Awake stops, or Archtoys quits, the computer sleeps as usual again. Awake has no hotkey: start it from its page, the tray or the Quick Settings tile.
