# Pomodoro Core Plus

**[Open the timer in your browser](https://pomodoro-core-plus.vercel.app)**, with nothing to install.

![A demo of the timer: a focus session charges the core, then the settings panel opens on the right to change the focus length, ticking sound, tick animation and color, and to start a countdown to 17:30](docs/demo.gif)

A Pomodoro timer built as a plasma core. It charges while you focus, cools during breaks and pulses with every second. Use it as a live wallpaper with [Lively Wallpaper](https://github.com/rocksdanister/lively) on Windows, or open it in any modern browser.

This is a modified version of [Pomodoro Core](https://livelywallpaper.net/wallpapers/pomodoro-core/) from the Lively Wallpaper catalog. The original design and code are by its author, credited as "Alice" in the wallpaper's metadata.

<sub>The timers in the recording are sped up.</sub>

## What Plus adds

- **Countdown to a time of day.** Pick a time such as 17:30 in the settings panel and the core charges until then. If that time has already passed today, it counts to tomorrow.
- **Tick animation switch.** Turn off the pulse that happens each second if you want a calmer screen.
- **Longer focus sessions.** Up to 600 minutes instead of 120, with hours shown on long timers.
- **Typed timer lengths in Lively.** The Customise panel takes exact minutes instead of using sliders.
- **Steadier wallpaper drawing.** The timer and core keep updating if the wallpaper host stops sending animation frames.

## All features

- **Focus and break cycle.** Timers run back to back, with an alarm at each change. Focus can be 1 to 600 minutes and breaks 1 to 60.
- **A core that shows your progress.** The outer ring fills, and the core grows brighter and spins faster as a focus session goes on. During a break it winds back down.
- **Ticking sounds.** Clock, car blinker or off, with adjustable volume.
- **Five colors.** Blue, green, purple, orange and red.
- **Reacts to the pointer.** Some of the particles follow your cursor.
- **Remembers your state.** Settings and the current timer are saved locally and restored when the page reloads.
- **Works offline.** Everything, including the fonts, is in one HTML file. It has no dependencies and makes no network requests.

## Getting started

### In a browser

Go to **[pomodoro-core-plus.vercel.app](https://pomodoro-core-plus.vercel.app)**.

To keep your own offline copy instead:

1. [Download the ZIP](https://github.com/4kanksh/pomodoro-core-plus/archive/refs/heads/main.zip) and extract it.
2. Double-click `index.html` in the extracted folder. It opens in your default browser and works offline.

### As a live wallpaper

1. Install [Lively Wallpaper](https://github.com/rocksdanister/lively).
2. Clone the repository and pack the wallpaper files into a zip:

   ```sh
   git clone https://github.com/4kanksh/pomodoro-core-plus.git
   cd pomodoro-core-plus
   git archive --format=zip --output=pomodoro-core-plus.zip HEAD index.html LivelyInfo.json LivelyProperties.json preview.gif thumbnail.jpg
   ```

3. Drag `pomodoro-core-plus.zip` into the Lively window, then select **Pomodoro Core Plus** in your library.

## Controls

| Control | What it does |
| --- | --- |
| **Start / Pause / Resume** | Runs or holds the timer. Clicking the core does the same. |
| **Skip to break / Skip to focus** | Ends the current timer and starts the next one. |
| **End countdown** | Replaces Skip while counting down to a time of day. |
| **Restart** | Returns to a fresh focus session. Click twice to confirm. |
| **Settings** | Opens the panel for timers, sound and color. |

When the alarm rings, click anywhere to stop it. After a focus session or a break, the next timer has already started. After a countdown to a time of day, the timer returns to standby.

## Settings

![The settings panel next to a running focus session](docs/settings.png)

| Setting | Options | Default |
| --- | --- | --- |
| Focus | 1–600 minutes | 25 |
| Break | 1–60 minutes | 5 |
| Ticking | Clock, Blinker, Off | Clock |
| Tick animation | On, Off | On |
| Volume | 0–100 | 50 |
| Color | Blue, Green, Purple, Orange, Red | Blue |

In Lively, you can also change these by right-clicking the running wallpaper in your library and choosing **Customise**. The countdown to a time of day is only in the on-screen panel.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles, embedded fonts and script |
| `LivelyInfo.json` | Wallpaper name, description and tags for Lively |
| `LivelyProperties.json` | The controls shown in Lively's Customise panel |
| `preview.gif`, `thumbnail.jpg` | Library artwork for Lively |
| `docs/` | Images used in this README |

The visuals are drawn on a 2D canvas, and the sounds are synthesized with the Web Audio API.

## Credits and license

Based on [Pomodoro Core](https://livelywallpaper.net/wallpapers/pomodoro-core/), whose metadata lists no license. This repository doesn't grant one either: rights to the original work stay with its author.
