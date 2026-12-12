# Focus Widgets for Omarchy

A Pomodoro timer for the Omarchy top bar, with a desktop clock, calendar, focus totals, daily quote, and photo slideshow.

[Omarchy Marketplace](https://plugins.omarchy.org/plugin.html?id=io.github.officiallycarbine.focus-widgets) · [Installation](#1-install-focus-widgets) · [First focus session](#2-run-a-focus-session)

![Omarchy desktop with the Pomodoro settings panel open beside the desktop clock, calendar, focus totals, and daily quote](preview.webp)

## Screenshot gallery

| Pomodoro settings | Clock and calendar | Focus totals |
| --- | --- | --- |
| [![Pomodoro panel with timer controls, durations, rain volume, and alarm settings](screenshots/panel.png)](screenshots/panel.png) | [![Desktop clock above a monthly calendar with today highlighted](screenshots/desktop.png)](screenshots/desktop.png) | [![Desktop cards showing focus time today and this month](screenshots/focus-totals.png)](screenshots/focus-totals.png) |

[![Two views of the desktop photo frame showing different sample pictures](screenshots/photo-slideshow.webp)](screenshots/photo-slideshow.webp)

[View the full desktop with the timer panel closed](screenshots/overview.webp).

## 1. Install Focus Widgets

### Install with Omarchy

If you installed an earlier version with the ZIP installer, disable its two plugins first using the commands in [step 6](#6-turn-the-widgets-off). The combined plugin uses your existing settings and focus totals.

```bash
omarchy plugin add https://github.com/OfficiallyCarbine/omarchy-focus-widgets.git --enable
```

If the desktop cards are missing after installation, enable the plugin from Omarchy's plugin settings. Create a `Slideshow` folder inside Downloads if you want to use the photo card.

### Install from a ZIP for the restore launcher


Use a running Omarchy desktop with Quickshell plugin support. The bundle was prepared for Omarchy 4.5.0-3. Installation runs as your regular user.

1. On the GitHub repository page, choose **Code → Download ZIP**.
2. Extract the ZIP, open the extracted folder, and open a terminal there.
3. Run the installer. This installs the widgets and adds **Restore Focus Widgets** to your app launcher.

   ```bash
   bash install.sh
   ```

4. Look for the timer near the clock in the top bar. Switch to an empty workspace to see the desktop clock, calendar, focus totals, and quote of the day.

### Optional shared top-bar layout

Run the installer with the shared layout option if you want the glassy top bar shown in the screenshots.

```bash
bash install.sh --bar-layout
```

This arranges the clock, timer, and other widgets and can enable Omarchy's weather widget, which fetches forecasts online. The installer backs up your shell settings as `shell.json.focus-widgets.*` in the Omarchy config folder. Keep the backup path printed during this step if you want to restore your previous layout.

## 2. Run a focus session

1. Hover over the timer to open **Pomodoro settings**.
2. Use **Focus duration** and **Break duration** to choose your times. Try 10 minutes of focus and 2 minutes of break for your first session.
3. Set **Pomodoros per set** to the number of focus sessions you want to complete.
4. Click **Start** and begin working. Use **Pause** and **Resume** to take an interruption, or **Reset** to return the timer to the full duration for that phase.
5. When the focus timer ends, click **Start** to begin your break. If you want to move to the next phase and start it immediately, use **Skip**.
6. After a break, click **Start** to begin the next focus session. The desktop cards show how much time you've focused today and this month.

## 3. Set up rain and the end alarm

1. Hover over the timer and turn on **Rain during focus**.
2. Adjust **Rain volume** and start a focus session to hear it. Rain playback uses `mpv`.
3. Turn on **End alarm** if you want a chime when the timer finishes. The chime uses `paplay`.

To use rain playback, save your own audio file as `~/.config/omarchy/pomodoro-rain.m4a` before turning it on. If you set `XDG_CONFIG_HOME`, use its `omarchy` folder. The plugin reads the local file during focus sessions.

## 4. Add photos to your desktop

1. In your file manager, open **Downloads → Slideshow**. Create this folder if it does not exist.
2. Copy a few JPG, PNG, or WebP images into it.
3. Go to an empty workspace and look below **Quote of the day**. With multiple pictures, the frame changes every eight seconds. Rotation pauses while an app window is open on that workspace.

## 5. Restore missing widgets

1. Press **Super + Space** to open the app launcher.
2. Search for **Restore Focus Widgets** and press **Enter**.
3. Check for the timer near the clock and the cards on an empty workspace.

The launcher works offline. It re-enables both widgets and can reinstall a missing widget folder from the local copy created at setup. It preserves installed widget versions, timer history, photos, and the existing bar layout. If the launcher itself is missing, rerun the installer from the extracted folder.

If the whole Omarchy bar is hidden, run `omarchy toggle bar off` to show it. Then check for the timer again.

## 6. Turn the widgets off

If you installed with `omarchy plugin add`, disable or remove the combined plugin:

```bash
omarchy plugin disable io.github.officiallycarbine.focus-widgets
omarchy plugin remove io.github.officiallycarbine.focus-widgets
```

If you installed from a ZIP, run these commands in your Omarchy session. You can disable either widget on its own.

```bash
omarchy plugin disable local.pomodoro
omarchy plugin disable local.desktop-widgets
```

You can turn them back on with **Restore Focus Widgets**. If you applied the shared bar layout and want to revert it, use the `shell.json.focus-widgets.*` backup printed when you applied that layout. Save your current `shell.json` before replacing it with the backup, since it may contain settings you've changed since then.

The original plugin code is available under the [MIT License](LICENSE).
