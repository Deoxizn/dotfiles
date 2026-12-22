---
name: hexciri
description: Build, simulate, and push Hexciri 2.0 changes following the project's unit system, sim discipline, and push rules. Use when working on the Hexciri distro (Deoxizn/hexciri, branch nyx), its units, installer, updater, or dracut/splash modules.
---

# Hexciri

Hexciri 2.0 is a public Linux distro built on EndeavourOS no-DE, Hyprland plus Quickshell only. No Niri, no Noctalia. Live branch is `nyx` in `Deoxizn/hexciri`. `main` stays the CachyOS OG v1 line, never merge nyx into main.

## Hard rules

- **No omarchy-named files, paths, or CLI.** Theme and plugin format stay Omarchy-compatible so Omarchy themes and plugins still load, but nothing in Hexciri is named omarchy.
- **No new units for fixes.** Fold a fix into the owning/original unit. New features get new units. Never make a fix-unit that will need consolidating later.
- **Public project, not a personal build.** The port bar is whether it fires on a plausible Hexciri install, not whether it fires on Devi's machines. Do not hardcode his monitor names, resolutions, refresh rates, or machine-specific paths. Low-memory work matters, most CLUG refurb boxes are under 8 GB RAM.
- **Never create `.hexciri.new` files.** On re-run keep the local file, log that upstream changed, and delete any stale `.hexciri.new`.
- **Updates are unattended after the initial confirmation.** No Y/n prompts anywhere in the pipeline.
- **Re-runs and re-forks must preserve shell settings, theme, shell.json, and user settings.**

## Privileged commands (agents)

When a command needs root: try `sudo -n <cmd>` first. If that fails for password, rerun as `pkexec <cmd>` so the polkit prompt pops for Devi to approve, with a long timeout while the prompt is open. Never run bare sudo, it hangs on a password prompt nobody sees. Never report "needs sudo, run it yourself" without trying pkexec first. Exceptions: yay/AUR builds never run as root, `hexciri pkg aur add` stays user-side; package installs use `pkexec /usr/bin/hexciri-pkg-add <pkgs>`.

## Repo layout

- `v2/install.sh` — base installer. Core packages run before units. Edits to base install.sh are only for things that must exist before Core packages runs (e.g. the hyprgraphics/hyprtoolkit/hyprland-guiutils chain). Everything else goes in units.
- `v2/units/<NNN-slug>/` — one directory per unit, with `unit.toml`, optional `files/`, `hooks/`, `steps/`, `run.sh`. Units must not edit install.sh by exact text, apart from documented base exceptions.
- `v2/lib/unit-lib.sh` — shared unit boilerplate. `v2/lib/unit-meta.py` — metadata handling.
- `v2/patches/apply.sh` — compatibility shim, permanent. Delegates to the units runner, fails loudly if the runner is missing. Do not delete it or `v2/patches/`.
- `MANIFEST` — lists units in order. Verify live HEAD and MANIFEST from GitHub immediately before assigning a unit number and again right before pushing. Parallel workers have collided on unit numbers before.
- `v2/hexciri-update-hexciri` — shared repo sync logic. `hexciri repo-sync` (unit 201) syncs only the repo, no install, no packages, no units, no shell restart.

## Units and the runner

- Unit state is per-unit and hash-based. Fixing an existing unit in place changes its hash and forces re-apply.
- Per-unit incremental runner (rebase): an update applies only units whose content changed or that touch a fork-changed file. Unchanged units are restored from the cached patched tree, byte-identical to a full replay. Changed `anchor_edit` units still force a full replay.
- `steps/` is validated with `bash -n` but nothing executes it. Do not convert live-system work to a `steps/` unit until that mechanism is implemented, or it becomes a silent no-op.
- Install.sh edits for splash units 181 and 183 are carried as Python edit blocks in the units at runtime, not folded into base install.sh.

## Simulation (required before every push)

- Run the units harness / sim and confirm a fresh full replay applies all units with 0 errors, and a rebase no-change run restores byte-identical output.
- Sim must be green before pushing. A sim that is not green means the push does not happen.
- Watch for: relative `FORK_OUT` silently misplacing mirrored files (always pass absolute), `FORK_LOG` same file as stdout corrupting the log, and full sim runs dirtying the staging clone `v2/install.sh` by design (units 181/183 edit it, restore pristine after).

## Pushing

- Push directly to `Deoxizn/hexciri` branch `nyx` once the sim is green.
- Use `github push-files` with a NUL-delimited paths file for large pushes (install.sh hit ~310 KB and argv died with `OSError: [Errno 7] Argument list too long`).
- Push-files cannot delete files, push binaries, or push `.github/workflows` files. Binary files (PDFs, images) need the GitHub web upload UI or a local git push. Verify byte size after any binary push.
- Push-files loses exec bits; pushed files land as mode 644 even when the local copy is executable. Invoke helper scripts through their interpreter, never by direct exec.
- GitHub file pushes: beware base64. If content passes through `get_file_contents` and back into `push_files` without decoding, the repo ends up with a base64 blob that pushes successfully and silently breaks the page. After every push, spot-check that the file starts with expected content.
- Raw GitHub URLs can be stale immediately after push. Verify through the contents API at the commit SHA when exact bytes matter.
- Bulk deletes are done by Devi locally, not through one-commit-per-file GitHub API loops. Stage the file list and hand him the git commands.
- Normal Hexciri delivery has no file attachments. Deliver the commit SHA plus the retry command.

## Working style (Devi)

- Direct, practical, solution-focused. No fluff, no preamble, no restating the question back. No em dashes or double hyphens as dashes. Write human, not polished AI.
- Ship complete runnable code, never fragments. Pair every command with what success looks like (expected output) so he can tell if it worked.
- Never explain basics to him. Personal machines are CachyOS/Arch; do not default to Ubuntu or apt. Never volunteer Windows/macOS solutions to a Linux problem unless he asks.
- Fish for interactive commands, Bash for sysadmin scripts. Fish has no Bash heredocs, uses `$status` rather than `$?`, and must not receive angle-bracket placeholders.
- When iterative edits get tangled, replace the whole file rather than patching further.
- `~/Work` with a capital W is his Hexciri development checkout. He git-pulls before anything, so that local copy stays current. Installed Hexciri tree is `/usr/share/hexciri`. Update checkout is `~/.local/opt/hexciri-nyx`.
- `curl | bash` breaks scripts that read stdin (gum does). Use `bash <(curl -fsSL URL)`; in fish use `bash -c 'bash <(curl -fsSL URL)'`.

## Key facts

- Terminal Kitty, file manager Strata via GitHub, browser Brave Origin. Super+Space apps, Super+Alt+Space menu, Super+Shift+M Spotify.
- Current theme is pastelppuccin, a user theme at `~/.config/hexciri/themes/pastelppuccin`.
- Default updater checks Hexciri itself and Arch repo packages via `checkupdates`. It does not check AUR, mise, or git plugins/themes for the icon; those run in the full update.
- Hexciri Settings is a separate repo, `Deoxizn/hexciri-settings`, plugin id `pizza.dirty.settings`, default branch `master`. Settings UI changes go there, not in `v2/hexciri-settings`.
- Kitten's PC is `daddys-g1sniperz87`, user `brtykttn`, GTX 1080 Ti Pascal. For Pascal, `nvidia-580xx` proprietary is correct, never `nvidia-open`. Framework 13 is `mizzannok`, with a fingerprint reader.
- Known past failures: dracut-install buffer overflow from quickshell and Qt QML `$ORIGIN` RUNPATHs (fixed in units 181/183 by runpath-fix.py rewriting RUNPATH to `/usr/lib` in the initramfs copies); ash shebang in splash scripts breaking dracut (fixed to `#!/bin/sh`); hyprgraphics/hyprtoolkit/hyprland-guiutils dependency chain needing all three in CORE_PKGS in one transaction; stale-kernel boot entries from dracut failing in the pre-transaction removal hook.
- The dracut splash module is `50hexciri-splash` at `/usr/lib/dracut/modules.d/`. It runs sway and the splash QML in the initramfs. Its scripts use `#!/bin/sh`, never `#!/usr/bin/ash`.
