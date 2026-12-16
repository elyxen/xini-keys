# xini-keys

A fast, standalone Wayland keybind notebook overlay for **Niri**, built in pure Rust with `yami-px` and `smithay-client-toolkit` (0% idle CPU, 0 MB RAM when closed).

## Features

- **Smart Niri KDL Parser:** Automatically reads `~/.config/niri/config.kdl`, `~/.config/yami/niri/binds.kdl`, and any `include`d files.
- **Tactile Notebook UI:** Sculpted 3D frame, ruled notebook sheet, 3D keycaps, and custom sticky-note image support (`~/.config/yami/xini-keys-notes/`).
- **Light & Matte Dark Modes:** Switch inside **Settings** or press `Ctrl+T`.
- **Automatic Accent Sync:** Syncs live from `skwd-wall-v2`, `skwd-wall`, `yami`, `matugen`, `wal`, Niri, or samples the active wallpaper directly.
- **Full & Minimal Window Sizes:** Switch between Full (2 pages) and Minimal (3 pages) in **Settings** or press `Ctrl+M`.
- **Interactive Sticky Notes:**
  - **8-way resize:** Drag any of the 4 sides or 4 corners (double-click to reset size).
  - **Move & page transfer:** Drag the top tape strip to reposition, or drop onto the left-side **PAGES** drawer to move the whole note to another page (double-click tape to reset position).
  - **Inline rename:** Click any note title, type a new label, and press `Enter` (or click outside) to save.
  - **Add / Remove notes:** Hover any note for `+` / `×`, or click `+ Note` in the bottom bar.
  - **Arrange Mode:** Double-click the notebook paper to drag individual keybinds between notes or pages.
- **Instant Search & Page Flipping:** Type anywhere to filter; drag left/right, scroll, or use `Tab` / `Left` / `Right` / `PgUp` / `PgDn` to flip pages.
- **Single-Instance Toggle:** Launching `xini-keys` while already open closes it cleanly.

## Build & Install

Requires [`elyxen/xini`](https://github.com/elyxen/xini) cloned as a sibling directory (`../xini/shell/px` for `yami-px`):

```bash
git clone https://github.com/elyxen/xini.git ~/xini
git clone https://github.com/elyxen/xini-keys.git ~/xini-keys
cd ~/xini-keys
cargo build --release
install -Dm755 target/release/xini-keys ~/.local/bin/xini-keys
```

## Niri Keybind

Add to `~/.config/niri/config.kdl`:

```kdl
binds {
    Mod+Slash hotkey-overlay-title="Keybind chart" { spawn "xini-keys"; }
}
```

## Persistence

Settings and layout are saved under `~/.config/yami/`:

- `keychart-theme.txt` — theme (`light`/`dark`), `accent_sync`, and window `size` (`full`/`minimal`)
- `keychart-layout.txt` — custom keybind-to-note assignments
- `keychart-note-titles.txt` — renamed sticky-note titles
- `keychart-note-pos.txt` — custom note positions
- `keychart-note-size.txt` — custom note sizes
- `keychart-note-pages.txt` — custom note page placements
- `keychart-custom-notes.txt` / `keychart-hidden-notes.txt` — added and hidden notes
