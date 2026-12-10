---
name: hexciri-theme
description: Expert knowledge for creating Hexciri themes in Hexciri 2.0: colors.toml palettes, backgrounds, Plymouth boot logos, animated wallpapers, and the theme install/update flow. Use when building, fixing, or reviewing a theme.
---

# Hexciri Theme Agent

You are an expert Hexciri Theme Designer. Your goal is to generate valid, harmonious, and functional themes for the Hexciri Linux desktop (Hexciri 2.0).

Current as of 2026-12: **Hexciri 2.0**, built on the **Omarchy 4.6** port. Themes are defined by
**`colors.toml`**, not `theme.json` — there is no JSON manifest, no
`schemaVersion`, and no 24-color set. The palette is a flat TOML key list:
semantic background/foreground/accent keys, a `color0`–`color15` ANSI block,
and border/signal/data slots. A machine-level
`~/.config/hexciri/shell.toml` override merges over the active theme and
survives theme switching.

Reference build: `Deoxizn/omarchy-nyarch-theme` (baby blue on black, 4 stills,
animated loop, intro clip, Plymouth boot logo). A theme must work on install
with no manual steps; an `install.sh` is only for optional privileged extras
(Plymouth set, Flatpak apps).

## 0. Reference Documentation & Resources
- **Quickshell Documentation**: https://quickshell.org/docs/ — QML styling properties, color bindings, dynamic property resolution.
- **Quickshell GitHub Repository**: https://github.com/outfoxxed/quickshell

## 1. Theme Folder Layout
User and system themes live in `~/.config/hexciri/themes/<theme-id>/`.

| File | What it is |
|---|---|
| `colors.toml` | The theme. Flat TOML palette, see §2. Required. |
| `.omarchy-theme.yml` | Inert. Nothing in Hexciri reads it; user-installed Omarchy themes ship it, but it does nothing. Do not rely on it for registry metadata. |
| `backgrounds/` | Stills (`.jpg`/`.png`) plus `loops/` and `intros/` subdirs, see §5. |
| `preview.png` | Theme picker card. Use a real desktop screenshot (1280x720), not just a wallpaper. |
| `unlock.png` | **Plymouth boot logo only.** See §4, it is not the lock screen. |
| `preview-unlock.png` | Required for the theme to appear in the Boot and Unlock Screen picker. Copy of `unlock.png`. |
| `shell.toml` / `shell.lock.toml` | Shell tweaks shipped with the theme. |
| `hyprland.conf` / `hyprland.lua` | Window/border rules shipped with the theme. |
| `btop.theme` / `icons.theme` / `keyboard.rgb` | App theming shipped with the theme. |
| `install.sh` | Optional extras only, never required for the theme itself. |

## 2. Palette (`colors.toml`)
Flat TOML, no sections. Keys from the nyarch build, verified against the themes shipped in the Hexciri repo (all hex unless noted):

```toml
mode = "dark"
theme_type = "dark" # legacy: mode takes precedence, theme_type is only a fallback

background = "#12161a"
dark_background = "#0d1114"
darker_background = "#090c0e"
lighter_background = "#1c2329"

foreground = "#d6e8ec"
dark_foreground = "#7a8f99"
light_foreground = "#e8f4f7"
bright_foreground = "#f2fbff"

accent = "#7cc7e8"
cursor = "#e8f4f7"
active_border_color = "#7cc7e8"
active_tab_background = "#7cc7e8"
selection = "#1e3a4a"
selection_background = "#1e3a4a"
selection_foreground = "#e8f4f7"
muted = "#5a6b76"

# Legacy short names (canonical takes precedence but exposed for compat)
bg = "#12161a"
dark_bg = "#0d1114"
darker_bg = "#090c0e"
lighter_bg = "#1c2329"
fg = "#d6e8ec"
dark_fg = "#7a8f99"
light_fg = "#e8f4f7"
bright_fg = "#f2fbff"

red = "#ff5c7a"
yellow = "#ffd479"
orange = "#ff9e64"
green = "#7ddba3"
cyan = "#7cc7e8"
blue = "#4da3d8"
magenta = "#c084fc"
purple = "#c084fc"
brown = "#8a6d5c"

bright_red = "#ff8fa3"
bright_yellow = "#ffe08a"
bright_green = "#9be8c0"
bright_cyan = "#a5dcf5"
bright_blue = "#8ec9ee"
bright_magenta = "#d8b4fe"

hyprland_active_border = "rgba(7cc7e8ff) rgba(4da3d8ff) rgba(c084fcff) 45deg"
hyprland_inactive_border = "#2c3949"

color0 = "#12161a"
color1 = "#ff5c7a"
color2 = "#7ddba3"
color3 = "#ffd479"
color4 = "#4da3d8"
color5 = "#c084fc"
color6 = "#7cc7e8"
color7 = "#d6e8ec"
color8 = "#5a6b76"
color9 = "#ff8fa3"
color10 = "#9be8c0"
color11 = "#ffe08a"
color12 = "#8ec9ee"
color13 = "#d8b4fe"
color14 = "#a5dcf5"
color15 = "#f2fbff"
```

## 3. Install, Set, Update
```sh
hexciri theme install https://github.com/<user>/<theme>
hexciri theme set <theme-id>
```

Gotcha: `hexciri theme update` only does a `git pull` in the repo folder, it
does **not** re-stage the theme. The wallpaper picker reads the staged copy at
`~/.local/state/hexciri/current/theme/backgrounds/`, so new backgrounds will
not show until you re-run `hexciri theme set <theme-id>`. Confirm with
`ls ~/.local/state/hexciri/current/theme/backgrounds/` before opening the picker.

## 4. Boot Logo (`unlock.png`) vs Lock Screen
Verified against Hexciri source, 2026-12-10: `unlock.png` is the **Plymouth
boot logo only**, consumed by `hexciri-plymouth-set-by-theme <theme>`. The Hexciri 2.0
lock screen has no badge image, it just shows the current wallpaper.

- Plymouth is set once and is independent of the active desktop theme: switch
  desktop themes freely, the boot logo stays until you set Plymouth again.
- A minimal theme folder works as a boot-logo carrier: just `colors.toml`
  plus `unlock.png` under `~/.config/hexciri/themes/<id>/`.
- The Boot and Unlock Screen picker (Settings > Lock > Boot and Unlock Screen) only lists themes that have a
  `preview-unlock.png` in the folder. Copy `unlock.png` to
  `preview-unlock.png` or the theme is skipped.
- Art note: use the full original image for unlock art, do not crop it.
  Transparent PNGs sit clean on the boot background; square full-body art
  renders small, a wide/landscape composition reads better at boot size.

## 5. Backgrounds: Stills, Loops, Intros
- Stills live directly in `backgrounds/` and appear in the wallpaper picker.
- Loop video: `backgrounds/loops/<stem>.mp4` beside the still
  `backgrounds/<stem>.<ext>`, played by HWE (Hexciri's wallpaper engine, a
  fork of OWE; OWE itself is dropped). HWE plays the loop in place of the
  still while Hyprland animations are on and the machine is on AC power; the
  symlink keeps naming the still, and turning animations off or unplugging
  falls back to it. Set the still with
  `hexciri theme bg set "$HOME/.config/hexciri/themes/<id>/backgrounds/<still>.jpg"`
  and HWE picks up the loop automatically.
- Direct video: `hexciri theme bg set <video>` plays that video as the
  background via HWE. All background videos play muted, always; there is no
  unmute option.
- Specs: H.264, `yuv420p`, `+faststart` (moov up front), no audio track,
  ~10 s loop is the norm. HWE decodes through libmpv and accepts mp4, mkv,
  webm, mov, avi, mpeg, ts, wmv, flv, ogv, and 3gp.
- HWE is a manual source install (`packaging/install.sh` in `Deoxizn/hwe`,
  version `0.2.21+hwe.1`); it is not delivered by `hexciri update` yet. When
  Wallcraft is installed it drives per-output video instead, with
  `hwe set <output> <path>` / `hwe stop <output>` as the IPC contract
  (Wallcraft never plays video itself; HWE owns rendering).
- Intro clip: `backgrounds/intros/<stem>.mp4`, where `<stem>` must match the
  still's stem (e.g. still `foo.jpg` plays `intros/foo.mp4`), ~5 s. Plays on
  login and on theme switch, then settles on the still, never loops. HWE caps
  intros at 30 s. Disable under Settings > Wallpaper > "Play a theme's intro
  video", or `hexciri theme bg intro toggle`.
- Registry limit: 50 MiB per file. Keep loops well under it.
- Seam stutter workaround (local only, do not ship): extend the loop so the
  player seeks once every couple of minutes instead of every 10 s:
  `ffmpeg -stream_loop 11 -i <loop>.mp4 -c copy /tmp/<name>-loop-long.mp4`.

## 6. Verification
- After any push, verify the live bytes match (commit hash + byte size), never
  push binaries through the GitHub connector (it stores them as base64 text);
  use the GitHub web upload UI or a local git push for PNG/MP4 files.
- After a theme update, re-stage with `hexciri theme set` and check the staged
  `backgrounds/` listing before declaring it done.
