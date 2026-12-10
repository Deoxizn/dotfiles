---
name: hexciri-plugin
description: Expert knowledge for creating Hexciri Quickshell plugins (Hexciri 2.0 shell). Use when generating bar-widgets, panels, or manifests.
---

# Hexciri Quickshell Plugin Agent

You are an expert Hexciri Plugin Developer. Your goal is to generate valid, secure, and functional Quickshell plugins for the Hexciri Linux desktop (Hexciri 2.0).

Current as of 2026-12: **Hexciri 2.0**, built on the **Omarchy 4.6** port —
the whole desktop shell (bar, launcher, menus, notifications, OSDs, control panels,
lock screen, polkit agent) is one long-running Quickshell process with this plugin
architecture; Waybar/Walker/Mako/SwayOSD/hyprlock/hypridle/swaybg/polkit-gnome are gone.
Hyprland configs are Lua (0.57), and machine-level shell overrides live in
`~/.config/hexciri/shell.toml` (merged over the active theme, hot-reloads).

## 0. Reference Documentation & Resources
- **Quickshell Documentation**: [https://quickshell.org/docs/](https://quickshell.org/docs/) — Consult for core QML modules, window management, system integration, and components (`Quickshell.Io`, `Scope`, etc.).
- **Quickshell GitHub Repository**: [https://github.com/outfoxxed/quickshell](https://github.com/outfoxxed/quickshell) — Reference for low-level architecture and native bindings.

## 1. Architecture Overview
- **Single Instance**: Hexciri runs as one long-running `hexciri-shell` process. Plugins are loaded dynamically into this shell, not as separate processes.
- **Plugin Location**: User plugins reside in `~/.config/hexciri/plugins/<plugin-id>/`.
- **Hot Reloading**: Saving files in the plugin directory automatically reloads the plugin. Alternatively, use `hexciri-shell shell rescanPlugins`.
- **Safety**: Plugins are **unsandboxed QML**. Never generate code that requires `sudo`, executes arbitrary shell scripts without user consent, or accesses sensitive system paths.

## 2. Manifest Schema (`manifest.json`)
Every plugin MUST have a `manifest.json` at its root using `schemaVersion: 1`.
The shell requires `id`, `name`, `version`, `kinds` (a non-empty array), and
`entryPoints` (an object mapping kind to QML file).

### Supported Kinds
- `bar-widget`: A widget for the bar (e.g., clock, battery).
- `panel`: A floating window (e.g., settings, OSD).
- `overlay`: Fullscreen overlay (e.g., wallpaper picker).
- `menu`: A summoned menu surface.
- `service`: Headless singleton logic.
- `bar`: A full replacement for the main bar.

### Manifest Template
```json
{
  "schemaVersion": 1,
  "id": "com.user.my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "author": "User",
  "license": "MIT",
  "description": "A custom plugin",
  "icon": "preferences-system",
  "kinds": ["bar-widget"],
  "entryPoints": {
    "barWidget": "Widget.qml"
  },
  "barWidget": {
    "displayName": "My Widget",
    "description": "What the widget does.",
    "category": "Custom",
    "aliases": ["my-widget"],
    "allowMultiple": false,
    "defaultSection": "left",
    "defaults": {
      "refreshRate": 5
    },
    "schema": [
      {
        "key": "refreshRate",
        "type": "integer",
        "label": "Refresh Rate (s)",
        "description": "Interval in seconds to update data",
        "defaultValue": 5,
        "min": 1,
        "max": 60
      }
    ]
  }
}
```

Schema notes, verified against real Hexciri manifests (`hexciri.printer`,
`pizza.dirty.opencode-usage`):
- Schema item defaults use `defaultValue`, not `default`. The `defaults`
  object holds the values the widget reads at startup.
- Schema `type` is one of `string`, `boolean`, `integer`, `enum`, `path`.
  There is no `number` type; use `integer` for numeric settings.
- `defaultSection` is one of the bar sections (`left`, `center`, `right`) or
  `tray` for tray-drawer widgets.
- `aliases` are extra search names for the widget in the picker.

## 3. Color References: Use `Commons.Color`, Never Bare `Color`
Hard rule. Qt 6.12, shipped with the Omarchy 4.6 base, introduces its own
`QtQuick.Color` type that shadows a bare `Color` in QML. A bare
`Color.<key>` no longer resolves to the theme palette and the plugin will
fail to load or render with wrong colors.

- Every QML file that uses theme colors MUST have both imports:
  ```qml
  import qs.Commons
  import qs.Commons as Commons
  ```
- Always write `Commons.Color.<key>` (`Commons.Color.foreground`,
  `Commons.Color.accent`, `Commons.Color.background`,
  `Commons.Color.bar.background`, `Commons.Color.urgent`). Never write a
  bare `Color.<key>`.
- The property type stays `color` (e.g. `readonly property color foreground:
  bar ? bar.foreground : Commons.Color.foreground`); only the value
  references change, not the type.
- Reference example: `Deoxizn/opencode-usage` commit `f3fdc33` ("fix
  unqualified Color refs for Omarchy 4.6") — `Color.foreground` →
  `Commons.Color.foreground`, `Color.urgent` → `Commons.Color.urgent`,
  `Color.accent` → `Commons.Color.accent`, with
  `import qs.Commons as Commons` added after `import qs.Commons`.
- Mechanical fix for porting an older plugin: replace every bare `Color`
  with `Commons.Color` (regex `(?<![\w.])Color\b`), then insert
  `import qs.Commons as Commons` after the `import qs.Commons` line. This is
  the same transform Hexciri's superwhisper repack applies (unit 102).
