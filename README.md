# Spotlight for DMS

A Raycast-style command palette for [Dux Modular Shell (DMS)](https://github.com/duxlabs-dev/dux-shell) — launch apps, switch windows, search files and clipboard history, calculate, convert units and currencies, search the web, and optionally ask AI.

![Spotlight Screenshot](screenshot.png)

## Requirements

- DMS `>= 2.1.0`
- `python3` (for the local search helper)
- Works across Wayland compositors supported by DMS (Niri, Hyprland, MangoWM, Sway, labwc, Miracle WM)

## Usage

Toggle Spotlight via DMS IPC (bind this to your preferred compositor hotkey):

```bash
dms ipc call dmsSpotlight toggle
```

You can also add the **Spotlight** widget to your DankBar to open it with a click.

### Highlights

- **Apps & windows:** Fuzzy app launcher, window switcher, and frecency-based ranking.
- **Files & clipboard:** Search files (`f:` or path) and clipboard history (`cb:` / `clip`).
- **Utilities:** Inline calculator, unit & currency conversions, and natural-language timers/reminders.
- **Web search:** Bang prefixes (`g`, `ddg`, `kagi`, `yt`, `gh`, `w`, `aw`, `aur`, `pkg`, `so`, `mdn`, `npm`, `crates`, `docker`, `maps`, `tr`, `img`, `hn`).
- **Preview pane & Ask AI:** Optional side preview pane and opt-in AI panel with structured artifacts.

## Credits & License

Ported to Dux Modular Shell from [maajix/omarchy-spotlight](https://github.com/maajix/omarchy-spotlight) by **Max Randhahn**.  
Licensed under the terms of the original [LICENSE](LICENSE).
