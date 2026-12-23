# omarchy-setup

Run `setup.sh` to apply my [Omarchy](https://omarchy.org) settings on a fresh installation. You can run it again later.

The setup script still installs [Flowstate](https://github.com/keegan-sucks/omarchy-flowstate). That project is archived.

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/keegan-sucks/omarchy-setup/main/setup.sh)
```

or

```bash
git clone https://github.com/keegan-sucks/omarchy-setup
./omarchy-setup/setup.sh
```

Run it in a terminal — installing or removing packages (Brave, Chromium,
kdenlive) may prompt for your password.

## What it does

1. **Wallpapers** — downloads [keegan-sucks/wallpaper](https://github.com/keegan-sucks/wallpaper)
   into `~/.config/omarchy/backgrounds/<theme>/`, the standard Omarchy user
   background location, so they show up in the background switcher.
2. **Hide stock wallpapers** — installs a `theme-set` hook so that, for any
   theme you have your own wallpapers for, only yours appear in the switcher.
   Themes you haven't customized keep their stock wallpapers. Fully reversible:
   delete `~/.config/omarchy/hooks/theme-set.d/prune-stock-backgrounds.sh` and
   the next theme switch brings the stock ones back.
3. **Cream light themes** — installs same-slug user theme overlays
   (`themes/<slug>/colors.toml` → `~/.config/omarchy/themes/<slug>/`) that warm
   the stock light backgrounds into a soft cream that's easier on the eyes, and
   re-applies whichever one is the active theme. Currently covers **Rosé Pine**
   (`#faf4ed` → cream) and **Catppuccin Latte** (`#eff1f5` → cream). The rest of
   each palette (foreground, accent, ANSI colors) is left stock. Reversible:
   delete the overlay file and run `omarchy theme set <slug>`.
4. **Opaque top bar** — sets `bar.transparent = false` in `shell.json`. A
   transparent bar renders its icons over the wallpaper, which makes them
   unreadable on light themes; a solid themed background keeps them visible.
5. **Idle timeouts** — screensaver after 5 minutes, lock after 10 (twice the
   Omarchy defaults).
6. **Plugins** — installs
   [Wallpaper Roulette](https://github.com/keegan-sucks/omarchy-wallpaper-roulette)
   (pointed at your wallpapers, rotating every 30 minutes and switching the
   theme to match),
   [Flowstate](https://github.com/keegan-sucks/omarchy-flowstate) (focus timer),
   [AirPods](https://github.com/thisisgm/omarchy-pods),
   [RSS-Feeder](https://github.com/keegan-sucks/rss-feeder) (my fork of
   [rss-reeder](https://github.com/sanjyay/rss-reeder)),
   [Look Up](https://github.com/keegan-sucks/omarchy-lookup) (dictionary popup),
   [MenuVitals](https://github.com/ierror/menuvitals) (system vitals),
   [Leaf Reader](https://github.com/dlpwaters/omarchy-ebook-reader) (ebooks),
   [OmaTasks for Todoist](https://github.com/crmne/omatasks),
   [GitHub](https://github.com/robzolkos/omarchy-github) (notifications inbox),
   and [hyprmoncfg](https://github.com/crmne/omarchy-hyprmoncfg) (monitor
   profiles).
7. **Lock screen wallpaper** — the stock lock screen blurs the wallpaper into a
   flat color. This clones the lock plugin (`omarchy plugin clone omarchy.lock`)
   and drops the blur to a light one, so the current background shows behind
   the password box. Needs `omarchy restart shell` to apply. Reversible:
   `omarchy plugin remove $USER.lock`.
8. **Brave Origin as the browser** — installs
   [Brave Origin](https://brave.com/origin/) (`omarchy install browser
   brave-origin`) and makes it the default for everything Omarchy routes
   through the browser: `omarchy launch browser`, web apps (`--app=` windows),
   the http/https/html handlers, plus `mailto:` and `webcal:`. Any handler in
   `mimeapps.list` still naming Firefox, Chromium, omamail or HEY is pointed at
   Brave Origin. Then removes Firefox, Chromium, kdenlive and moonlight-qt if
   present (nothing else depends on them), the stale omamail launcher, and
   `~/.config/chromium-flags.conf`.
8a. **Brave extensions** — writes an `ExtensionSettings` policy to
   `/etc/brave/policies/managed/omarchy-setup-extensions.json` (needs sudo) so
   Brave installs uBlock Origin, Bitwarden, Raindrop.io, Video Download Helper
   and Monarch Money by itself, including into a fresh profile. They are
   `normal_installed`: you can still disable one from `brave://extensions`, but
   a new profile gets it again. Edit the `BRAVE_EXTENSIONS` list in `setup.sh`
   (Chrome Web Store ids) to change the set. Reversible: delete the policy
   file. Web Store extensions update from Google's CRX endpoint, the same one
   Brave already uses for any store install. Verified on a fresh profile: the
   four Manifest V3 extensions install within about a minute. uBlock Origin is
   Manifest V2 and stays out until `"ExtensionManifestV2Availability": 2` is
   added to the policy file by hand (it re-enables MV2 browser-wide, so the
   script does not do that for you).
8b. **Stock web apps** — removes the stock web-app launchers that only ever get
   opened in a normal browser tab here: Google Contacts, Google Maps, Google
   Messages, Google Photos, HEY, WhatsApp, X, YouTube, Zoom and Basecamp.
   Discord and Tailscale stay. Re-add any of them with `omarchy webapp install`.
8c. **Web-app keybindings** — the stock `SUPER + SHIFT + ...` bindings for
   those sites (and ChatGPT/Grok) would relaunch them as Brave web apps, so
   they are unbound by appending `hl.unbind(...)` lines to
   `~/.config/hypr/bindings.lua`. Core bindings and the other preinstalled app
   bindings (Obsidian, Spotify, Docker, tmux, ...) are untouched. Delete a line
   from that block to get a binding back.
9. **Steam window** — writes `~/.config/hypr/steam.lua` to pin Steam's desktop
   UI scale (Omarchy lets it auto-inflate on the HiDPI laptop panel) and tile
   the main window instead of the stock small floating box. Restart Steam
   afterwards for the new scale to apply; adjust the scale in the file or in
   Steam > Settings > Accessibility.
10. **Screensaver mouse dismiss** — installs and autostarts a small watcher
    that ends the screensaver on mouse movement (stock only exits on a key
    press).
11. **Plain Caps Lock** — Omarchy makes the Caps Lock key the Compose key
    (tap it, then `e` `'` for é) and moves real Caps Lock to pressing both
    Shifts at once. This appends an empty `kb_options` override to
    `~/.config/hypr/input.lua` so Caps Lock just toggles caps again. Delete
    that block to get the stock behaviour back.
12. **Claude Code as the default agent** — writes `claude` to
    `~/.config/omarchy/defaults/agent` so the stock agent launcher (menu +
    keybinding) opens Claude Code. Omarchy ships with no default agent, so
    without this nothing launches. Stock `omarchy-agent` then starts Claude
    in `~/Work` (where the Obsidian vault lives). Reversible: `omarchy
    default agent <name>` or delete the file.
13. **Claude on the Omarchy menu** — stock has no "launch the agent"
    item on the menu or app grid (just the `SUPER + SHIFT + CTRL + A`
    keybinding). Adds a single **Claude** entry to
    `~/.config/omarchy/extensions/omarchy-menu.jsonc` that runs
    `omarchy-agent`, so `SUPER + SPACE` → Claude opens it in `~/Work`.
    Reversible: remove the `claude` key from that file.

AirPods needs a one-time setup of its own — see the plugin's README.

## License

MIT
