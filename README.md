# gnome-portal-bridge

A first-party Rust bridge that makes Anthropic's Computer Use tooling work on
**GNOME under Wayland**. Paired with `claude-desktop-extra`, it replaces the
fragile shell-out chain the JS executor uses on GNOME today with a single
bundled binary, and adds best-effort window enumeration that GNOME otherwise
lacks.

It is the GNOME sibling of [`kwin-portal-bridge`](https://github.com/mosi0815/kwin-portal-bridge)
(KDE/Wayland) and [`x11-bridge`](https://github.com/patrickjaja/x11-bridge)
(X11 / XWayland), and speaks the **same kebab-case CLI + JSON contract**, so the
Claude Desktop executor can pick a backend per session without changing how it
parses results.

## Status: experimental

This talks to GNOME through the XDG desktop portal (**RemoteDesktop +
ScreenCast** via PipeWire) for input and screen capture, plus GNOME's public
D-Bus APIs (`org.gnome.Mutter.DisplayConfig` for monitors,
`org.gnome.Shell.Introspect` for windows). The portal runtime paths cannot be
exercised on a non-GNOME machine, so treat the capture/input paths as unverified
until run on a real GNOME Wayland session (see `scripts/manual-test-gnome.md`).

## What it replaces

| Concern | Old (shell-out) | New (this bridge) |
|---|---|---|
| Input | `ydotool` (+`ydotoold`, else x11-bridge over XWayland) | portal RemoteDesktop `notify_*` |
| Screenshot | 4-tier cascade (below) | one portal ScreenCast PipeWire frame recorded after the request -> JPEG |
| Windows | *(none on GNOME)* | `org.gnome.Shell.Introspect` (best-effort) |
| Screens | *(Electron only)* | `org.gnome.Mutter.DisplayConfig` |

The screenshot cascade in `js/cu_linux_executor.js` this replaces, in order:
(1) an inline `python3`+GStreamer script driving the ScreenCast portal
(persisting a token at `~/.config/Claude/pipewire-restore-token`) with a
`pipewiresrc ! videoconvert ! pngenc` pipeline; (2) `gnome-screenshot` +
ImageMagick `convert -crop`; (3) `gdbus` -> `org.gnome.Shell.Screenshot`;
(4) the portal path again on first run without a token. This bridge collapses
all four into a single persisted-token portal capture. It keeps its **own**
restore-token store (`$XDG_STATE_HOME/gnome-portal-bridge/`) separate from the
legacy python path's token file.

## Requirements

- A **GNOME Wayland** session (GNOME 42+; persistence needs 46+).
- `xdg-desktop-portal` + `xdg-desktop-portal-gnome` and **PipeWire** running.
- XWayland (Mutter starts it on demand) for capture freshness: a capture
  damages one transparent pixel of the monitor through a 1x1 click-through
  X window, so Mutter records a frame after the request (DESIGN.md "Capture
  freshness"). Without it, captures settle on whatever the stream sends.
- For window enumeration: the caller must be on GNOME Shell's Introspect
  allowlist or `org.gnome.mutter unsafe-mode` on. Otherwise `windows` returns
  `[]` (no regression - GNOME has no window list today).

## Consent dialog

The first session shows the portal's "Remote Desktop" consent dialog; leave
"Remember This Selection" on and turn on "Allow Remote Interaction". With
RemoteDesktop portal version 2 (**GNOME 46+**) the grant comes back as a
restore token, persisted under `$XDG_STATE_HOME/gnome-portal-bridge/`, so every
later session - daemon or one-shot - is **dialog-free**. `doctor` reports
`restore_token_present`. On RemoteDesktop v1 (**GNOME <= 45**, no portal
persistence) the dialog appears once per session, which is accepted by design.
Persistence is requested through `RemoteDesktop.SelectDevices` only; the portal
refuses it on `ScreenCast.SelectSources` for a remote-desktop session (see
DESIGN.md).

Select **all monitors** in the dialog. A monitor that was not shared is not
silently replaced by another one: pointer and capture commands on it fail with
`monitor <id> ... is not shared in the portal session` (exit 3), and while a session
daemon runs, `screens` reports `"is_shared": false` for it. To change the
selection, run `gnome-portal-bridge forget-session` (ends the session and
deletes the stored restore token; a plain `session-end` would replay the same
selection), then start again and select all monitors in the dialog.

Clicking GNOME's screen-sharing indicator in the top bar stops the session:
the daemon exits, and input and capture commands exit 5 (`screen sharing was
stopped (the portal session was closed by the user or the desktop)`) without opening a new portal session, until the next
`session-start` (or `session-end` / `forget-session`). `doctor` reports
`"stopped_by_user": true` meanwhile.

## Usage

```sh
# Diagnostics: DE, portal versions, GNOME Shell version, Introspect availability,
# overlay capabilities.
gnome-portal-bridge doctor

# Start a session daemon for a tool-use lock (one consent), then act, then end.
gnome-portal-bridge session-start
gnome-portal-bridge screenshot --display eDP-1
gnome-portal-bridge type --text "hello"
gnome-portal-bridge key-sequence --keys ctrl+s
gnome-portal-bridge pointer-click --x 400 --y 300 --button left --count 1
gnome-portal-bridge session-end
```

Every subcommand except `overlay` is short-lived and prints one JSON object/array on stdout.

`overlay` draws Claude's Computer Use edge indicator, drawn cursor and badge (the shared
[cu-overlay](https://github.com/patrickjaja/cu-overlay) crate, protocol 1 on
stdin / stdout) as click-through XWayland windows, since Mutter has no
layer-shell. It needs XWayland (`doctor` reports
`capabilities.overlay`); the windows are in every portal capture, so the
caller hides them with the protocol's `capture` command around each
`screenshot` / `zoom` and restores only after the capture returned. See
[DESIGN.md](DESIGN.md#overlay).
Without a running daemon, capture and input commands open an ephemeral portal session,
act, and tear down. See [DESIGN.md](DESIGN.md) for the full CLI/JSON contract.

## CLI contract v1

The bridge implements the
[Computer Use bridge CLI contract v1](https://github.com/patrickjaja/claude-desktop-extra/blob/master/docs/computer-use-bridge-contract.md)
shared by every claude-desktop-extra bridge: `doctor` starts with the contract
keys (`contract`, `bridge`, `version`, `backend`, `session_match`,
`backend_reachable`, `restore_token_path`, `session_socket`, ...) and never
opens a portal session; errors exit 1, bad usage 2, a monitor that is not
shared 3, no live portal session 4, the user stopped screen sharing 5;
`session-end` / `forget-session` report `ended` and `daemon`. `tests/contract.rs` checks it. Details in
[DESIGN.md](DESIGN.md#cli-contract-v1).

## Binary resolution (for the JS executor)

The executor resolves the binary from, in order:
`$GNOME_PORTAL_BRIDGE_BIN` -> `globalThis.__cuGnomeBridgeBin` -> the app
`resourcesPath` -> `PATH` (mirroring the x11 bridge's
`X11_BRIDGE_BIN` / `globalThis.__cuX11BridgeBin`).

## Siblings

| Backend | Session | Repo |
|---|---|---|
| `x11-bridge` | X11 / XWayland | pure Rust, static musl |
| `kwin-portal-bridge` | KDE Plasma / Wayland | portal + PipeWire |
| **`gnome-portal-bridge`** | **GNOME / Wayland** | **portal + PipeWire (this repo)** |
| `wlroots-bridge` | Sway / Hyprland / Niri | *in development* (`grim` + `ydotool`) |

## Building

```sh
# Native (needs clang + libpipewire-0.3-dev + pkg-config).
cargo build --release

# Reproducible cross-build (x86_64 + aarch64) mirroring CI, in one Docker run.
./scripts/pipeline-build-local.sh
```

The binary links `libpipewire-0.3` dynamically (glibc-dynamic, not static). The
floor is **glibc 2.39 + PipeWire 1.0.5** (Ubuntu 24.04 noble): `lamco-pipewire`
calls `pw_stream_get_nsec` / `pw_stream_get_time_n` and the extended `pw_time`
fields, which older PipeWire (Ubuntu 22.04's 0.3.48, Debian 12's 0.3.65) neither
compiles against nor provides at runtime - Rust links BIND_NOW, so the binary
fails at startup there. Supported: Ubuntu 24.04+, Fedora 40+, Debian 13+, Arch.
CI builds inside noble and verifies the floor via `objdump`.

## License

MIT. See [LICENSE](LICENSE). The portal/PipeWire engine is the
permissively-licensed (`MIT OR Apache-2.0`) `lamco-portal` and `lamco-pipewire`
crates, used directly.
