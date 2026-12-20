# Changelog

All notable changes to serversHUD are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/); the current version is in [VERSION](VERSION).

## [Unreleased]

## [0.4.1] - 2026-12-20

### Changed
- Rebuilt against HUDKit 0.6.1.

## [0.4.0] - 2026-12-16

### Added
- Commands for MacHUD's search bar and Shortcuts page: Show Dev Servers (`⌃⌥S`), Refresh Dev Servers, Open Localhost Port, and Stop All Dev Servers (with confirmation).

### Changed
- The shortcut that opens serversHUD is now ⌃⌥S, because Wormhole uses ⌃⌥P.
- MacHUD now manages serversHUD's shortcut while running; serversHUD falls back to its default `⌃⌥S` when run standalone (HUDKit contract 0.6).

### Fixed
- The status menu item for Show Dev Servers now displays `⌃⌥S` instead of `⌃⌥P`.

## [0.3.4] - 2026-11-14

### Changed
- Updated shared window handling with HUDKit 0.5.3.

## [0.3.3] - 2026-11-14

### Fixed
- Panels recover onto the current desktop when macOS leaves them on another desktop,
  while keeping keyboard focus in the app you are using.

## [0.3.2] - 2026-10-29

### Fixed
- Rebuilt with HUDKit 0.5.1 so animated hover shows retry desktop recovery when macOS
  still considers the panel open on another desktop or a hide is in progress. Hovering
  keeps focus in the app you are using.

## [0.3.1] - 2026-10-13

### Changed
- The panel's frosted backdrop is now the Mac's own blur of what is behind it under a light
  tint, the same as the rest of the MacHUD family.

### Fixed
- The panel is already frosted when a desktop switch lands, instead of showing opaque for a
  moment first.
- Desktop widgets no longer go missing from a desktop. After a desktop switch, sleep and wake,
  or a display change, a widget the system dropped comes back within a second or two.
- Switching desktops or waking the Mac no longer resets every widget in the middle of the
  switch.

## [0.3.0] - 2026-10-02

### Added
- Running Servers desktop widget (small and medium): the dev server count with a status dot, or
  the first four servers with port, project, framework and uptime; click a row to open it in the
  browser. Needs MacHUD with widget support (HUDKit contract 0.3).
- `servershud widget ...` and `--snapshot-widgets <dir>` (PNGs of the widget from sample data).

### Changed
- Built with HUDKit 0.3.0. While a widget is on the desktop the server list rescans at least every
  5 s even when the panel is hidden.

### Fixed
- `--snapshot` draws the panel only: it no longer starts the control socket under the app's default name (which clashed with the running app), registers the hotkey or adds a second menu bar icon.

## [0.2.0] - 2026-09-29

### Changed
- Built with HUDKit 0.2.0: `hello` reports contract version 0.2.0, and a socket request's
  `args` values that are JSON objects or arrays reach the app as JSON text.

## [0.1.0] - 2026-09-27

### Added
- serversHUDKit: the scan (`lsof -iTCP -sTCP:LISTEN`, one `ps` and one cwd `lsof` for all pids,
  off the main thread), grouped by process; the `system` flag (another user's process or an
  Apple daemon on a short deny list) and the Dev only filter; framework guess from the command
  line (Vite, Next.js, webpack, Rails, Django, Flask, Node, Python, Go); snapshot diff for
  new/stopped servers; kill/open/reveal/copy actions; JSON in the `devops --json servers` shape
  (`{collector, generatedAt, entries: [{name, path, status, details}]}`) with `framework` and
  `dev` added to `details`.
- Menu bar app (no Dock icon) with one hover panel `servers` on HUD glass: framework glyph, port
  chips that open `http://localhost:<port>`, cwd reveal in Finder, uptime, full command line,
  copy URL, Kill (SIGTERM) and two-click Force (SIGKILL), Dev only toggle, search (name, port,
  path, pid, framework), green glow for new servers and a footer naming stopped ones. A 44 pt
  compact tile with a dev server count badge. Rescans every `refreshInterval` s (default 2)
  while visible, every 15 s while hidden.
- Keys: Control-Option-P (global show/hide), Cmd-F, Cmd-R, Esc/Cmd-W.
- MacHUD contract through HUDKit: manifest `machud.json` (app `xyz.machud.servershud`, panel
  `servers`, dock `order` 5), settings schema, the HUDKit verb set, dock slide-out
  (`from=`/`to=`/`anchor=`/`reason=`; a hover show never takes key), `action refresh`, `list`,
  `kill`, `open`, `snapshot`; state events with the badge and first ports as status.
- Settings `refreshInterval`, `devOnly`, `ignore`, stored in `<home>/settings.json`; a saved
  value that does not decode falls back to its own default.
- Menu bar consolidation: while MacHUD runs, serversHUD's menu appears in MacHUD's status menu
  (`menu`, `menu-invoke`) and its own icon hides; `menuBar.consumed` (default `true`) is kept in
  `<home>/menubar.json`.
- App icon and template menu bar icon from the MacHUD family set, with the SF Symbol as fallback.
- `servershud` CLI: every socket verb plus `list`, `kill`, `open`, `watch`; `list`, `kill` and
  `open` scan directly when the app is not running.
- `--snapshot` (with `--snapshot-mode compact`, `--all`, `--search`) for PNG checks, and
  `SERVERSHUD_HOME` / `_SOCKET` / `_NO_HOTKEYS` for isolated test instances.
