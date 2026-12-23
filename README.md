# Gamepad Plugin for eov

[![CI](https://github.com/eosin-platform/eov-gamepad-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/eosin-platform/eov-gamepad-plugin/actions/workflows/ci.yml)
[![Release](https://github.com/eosin-platform/eov-gamepad-plugin/actions/workflows/release.yml/badge.svg)](https://github.com/eosin-platform/eov-gamepad-plugin/actions/workflows/release.yml)
[![License: MIT OR Apache-2.0 OR GPL-3.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0%20OR%20GPL--3.0-0366d6)](https://github.com/eosin-platform/eov-gamepad-plugin#license)

This plugin lets you drive [eov](https://github.com/eosin-platform/eov), the
whole-slide image viewer, with a game controller: pan and zoom the slide,
switch panes and tabs, and step through a series. A settings window, opened
from the toolbar, holds dead zones, speeds, mappings and saved profiles.

Version 1.0 targets eov 1.0 (plugin API 1.0). Release packages (`.eop`) are
built for Linux and Windows on `x86_64` and `arm64`, and for Apple-silicon
macOS; since 1.1.3 there are none for Intel Macs
([eov#15](https://github.com/eosin-platform/eov/issues/15)).

<p align="center">
	<img src="images/gamepad-settings-window.webp" width="768" alt="The gamepad settings window">
</p>

## Installing

From the official catalog:

```bash
eov plugin install gamepad
```

Or from a downloaded package:

```bash
eov plugin install ./gamepad-v1.0.0-linux-x86_64.eop
```

Then restart eov. The plugin adds a **Gamepad** button to the toolbar.

## Using it

Connect a controller by USB or Bluetooth and use it while eov has focus. The
default layout:

| Control | Action |
|---|---|
| Left stick | Pan |
| Right stick up / down | Zoom in / out |
| Right trigger / left trigger | Zoom in / out (pressure sensitive) |
| D-pad left / right | Previous / next pane |
| D-pad up / down | Previous / next tab |
| North button (Y, △) | Show or hide the series bar |
| Left / right shoulder | Previous / next series item |
| South button (A, ✕) | Open the selected series item |
| East button (B, ○) | Fit the slide to the pane |
| Start | Pause or resume controller input |
| Select | Show or hide the settings window |

Every control can be remapped. Sticks and triggers offer pan, zoom and
pointer actions; buttons offer the navigation actions, Fit View, Zoom In or
Out (zooms while held; a tap zooms a step), the settings window and
Enable / Pause.

Motion applies to the focused pane:

- Panning and zooming are relative and scaled by elapsed time, so the speed
  does not depend on how often the controller reports or on the frame rate.
  At speed 1, full deflection pans twice the pane's longer side per second
  and zooms by a factor of 20 per second.
- Sticks use a radial dead zone with rescaling: inside it nothing moves,
  and just outside it motion starts from zero. Diagonals keep their
  direction. The response curve (1 = linear) gives finer control near the
  centre.
- Triggers read from released (0) to fully pressed (1) on every controller,
  whether it reports them as analog buttons or as axes.

### Focus, pausing and system-wide effects

- Controller input only acts while eov has keyboard focus: its main window
  or the gamepad settings window. Using the controller in another
  application does nothing in eov, and with two eov windows open only the
  focused one reacts.
- eov reports focus changes when it draws a frame. When the controller is
  used after a quiet moment, the plugin asks eov for a frame and checks the
  focus before acting, so the first press or stick movement after a pause
  can act about 70 ms late. Continuous use is not delayed.
- **Enable / Pause** (the switch in the window, or Start by default) stops
  every action except Enable / Pause itself. While paused, the status bar
  shows "Gamepad paused".
- Nothing outside eov is touched by default. The *System Pointer* option
  (off by default) lets "Move Pointer" mappings move the system pointer
  while eov has focus. Turning it on asks the system for permission:
  - Wayland: the Remote Desktop portal asks; where the portal supports it,
    the grant is remembered until revoked.
  - X11: no prompt (XTest).
  - macOS: eov needs Accessibility access (System Settings › Privacy &
    Security › Accessibility). This applies to the whole eov process.
  - Windows: no prompt.

  If the permission is declined, the option turns itself off again.

### Settings window

- **Device**: *All controllers* (the default) takes input from every
  connected controller; with several, each stick and trigger follows the
  controller that deflects it most, so drift on an idle pad is not added.
  Choosing one controller ignores the others. Identical controllers are
  listed separately, and the choice is remembered; while the chosen
  controller is disconnected, every controller works.
- **Profiles**: changes are saved automatically. When a profile is
  selected, changes are also saved into that profile (never into another).
  *Save As* stores the current settings under the typed name, *New* stores
  the defaults, *Import* and *Export* read and write profile files (JSON, also
  those of 0.x), and *Delete* removes the selected profile. Replacing or
  deleting a profile asks first. *No profile* keeps the settings but stops
  saving them into a profile.
- **Tuning**: dead zones, pan and zoom speed and the response curve. Drag a
  slider or use the step buttons; double-click a slider to reset it.
- **Mappings**: an action for each stick axis, trigger and button.

## Settings storage

The plugin keeps its settings in eov's per-plugin settings store, written
atomically by eov (`<eov data dir>/plugins/gamepad/settings.json`, for
example `~/.local/share/eov/plugins/gamepad/settings.json` on Linux). Changes
are written shortly after they are made, not on every slider movement.

On the first start of 1.0, settings and profiles saved by 0.x (under
`~/.config/eov/plugins/gamepad/` on Linux) are imported once. The old files
are left untouched. Pointer mappings are kept, but system pointer control
starts off.

## Platform and packaging notes

- **Linux** reads controllers through evdev and udev (`libudev`). udev
  normally gives the logged-in user access to game controllers (the
  `uaccess` tag). If a connected controller is not detected, install a udev
  rule that tags it with `uaccess` (distributions package such rules, for
  example `steam-devices`) and reconnect it; the settings window says when
  this is the likely cause. Adding the user to the `input` group also works,
  but it lets every program of that user read all keyboards and mice.
- **Flatpak**: the sandbox must expose input devices. eov's Flatpak manifest
  needs `--device=input` in `finish-args` (Flatpak 1.15.6 or newer; older
  versions need `--device=all`). Without it the settings window explains how
  to grant access, and a notification does so once when the controller
  subsystem cannot start. Users can grant it themselves:

  ```bash
  flatpak override --user --device=input io.eosin.eov
  ```

  System pointer control uses the Remote Desktop portal, which needs no
  extra permission.
- **macOS** reads controllers through IOKit; controllers normally need no
  permission.
- **Windows** reads controllers through Windows.Gaming.Input, which only
  reports input while eov is in the foreground. It has no input events, so
  gilrs reads the controllers every 8 ms in a thread of its own.

## Building

The crate builds on its own; it needs the `eov-plugin-api` crate of eov at
`../../plugin_api`, which is where it is inside an eov checkout:

```bash
# inside an eov checkout
cargo build --release --manifest-path plugins/gamepad/Cargo.toml
```

Outside eov, check out eov at the release named by
`[package.metadata.eov] ref` in `Cargo.toml` so that its `plugin_api`
directory is two levels up. CI and release builds do exactly that, instead of
building against eov's default branch.

Linux builds need `libudev-dev` and `pkg-config`.

## Packaging

An `.eop` is a tar archive with `plugin.toml`, the library (named after the
plugin id: `libgamepad.so`, `libgamepad.dylib` or `gamepad.dll`), the `ui/`
directory and the translations (`translations/<tag>/LC_MESSAGES/*.po`, not
the `.pot` template):

```bash
cargo build --release
python3 scripts/package_eop.py --output dist/gamepad.eop
```

Without `--library` the script uses the release build for the current
platform; `--library` takes any other build. The archive is reproducible
(sorted entries, fixed owners and modes, `SOURCE_DATE_EPOCH` timestamps).

## Translations

The plugin speaks the language of eov's interface and switches with it.
Its texts are written in English and translated with gettext catalogs, one
per language, in `translations/<tag>/LC_MESSAGES/gamepad.po` (`<tag>` as eov
names the language: `de`, `pt-BR`, `zh-Hant`). A text a catalog lacks is
shown in English. The catalogs are extracted from the sources (`tr!` in
Rust, `@tr` in `ui/gamepad-window.slint`) and updated with
`tools/i18n/i18n.py` of the eov repository.

The window makes room for long translations: buttons and label columns
take the width of their texts, and the profile buttons move onto two rows
in a narrow window. In right-to-left languages (Arabic, Persian, Hebrew)
text starts at the right, while the layout is not mirrored: sliders, step
buttons and switches stay where they are. Slint's combo box draws its text
at the left in every language, so the window draws its own there.

Corrections and new translations are welcome: edit your language's `.po`
file with any gettext editor and open a pull request.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
python3 -m unittest discover -s scripts -p 'test_*.py'
```

The tests need no controller and never touch the home directory:

- the input engine (dead zones, curves, triggers, timing, gating,
  debouncing, several controllers) is a pure state machine with unit tests;
- the plugin runs in `eov_plugin_api::testing::TestHarness` with scripted
  controller input;
- a contract test compiles `ui/gamepad-window.slint` with the Slint version
  eov uses and checks every property the plugin pushes and every callback it
  handles. Building it needs `libfontconfig1-dev` on Linux;
- `tests/translations.rs` runs the plugin with a German catalog and switches
  languages while it runs;
- `src/window_tests.rs` runs the window on Slint's testing backend: what the
  combo boxes show and how they take the keyboard, in both writing
  directions, and when the window reports itself active.

Source layout:

| Path | Contents |
|---|---|
| `src/plugin.rs` | The `Plugin` implementation: events, the settings window, profiles |
| `src/engine.rs` | Input engine: device state, gating, dead zones, motion |
| `src/backend.rs` | Controller input through gilrs (and the scripted test backend) |
| `src/worker.rs` | The input thread: waits for input, checks focus, calls eov |
| `src/config.rs` | Controls, actions, tuning ranges, persisted format, profile names |
| `src/shared.rs` | State shared between the plugin's threads; settings writes |
| `src/ui.rs` | Properties pushed to the settings window |
| `src/pointer.rs` | Opt-in system pointer control |
| `src/environment.rs` | Explanations when controllers cannot be read (Flatpak, permissions) |
| `src/legacy.rs` | One-time import of 0.x settings |
| `ui/gamepad-window.slint` | The settings window |
| `translations/` | Translations: gettext catalogs, one per language |
| `scripts/` | Packaging and release tooling |

The input thread blocks until the controller reports something or a timer is
due; idle, it wakes four times a second to pick up setting changes and stop
requests. While a stick, trigger or zoom button is active it wakes once per
frame. It calls eov's non-blocking host methods directly and never holds a
lock while doing so; the settings window is only updated on eov's UI thread,
and settings are written by a separate thread.

## Releasing

Releases are tag-first. Tag the commit to release with `v<version>` (the
version in `Cargo.toml` and `plugin.toml`), push the tag, then run
`scripts/dispatch-release-workflow.sh <version>`, which runs the release
workflow on that tag. It builds every platform from exactly that commit,
against the eov tag named by `[package.metadata.eov] ref` (push eov's tag
first), publishes the `.eop` files with checksums, and writes `release.toml`
for eov's plugin catalog. Its `[source]` table records the plugin commit,
the eov commit and the tree of eov's `plugin_api`; eov's release takes this
release only if that commit is the one eov's `plugins/gamepad` gitlink pins
and the tree is its own. The release also signs `release.toml` with the
official plugin key (`release.toml.minisig`, from the `release`
environment's secrets) and checks it against the keys eov trusts before
publishing. eov's `docs/releasing.md` has the whole order and the signing
setup.

## Not implemented

Clicking or scrolling with the system pointer, held-button repeat for
navigation actions, button chords, automatic per-controller profiles and
force feedback.

## License

This repository is tri-licensed under:

- MIT
- Apache-2.0
- GPL-3.0

See the license files in this repository for the full text.
