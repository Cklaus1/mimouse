# Changelog

All notable changes to MiMouse. Versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - Unreleased

First MiMouse release. MiMouse is originally forked from [Lan Mouse](https://github.com/feschber/lan-mouse) 0.11.0 (commit `0d2190e7`) and is developed independently from it. The input protocol is unchanged, so MiMouse and Lan Mouse 0.11 peers can share input. Features marked *MiMouse peers* need MiMouse on both sides.

### Removed

- The GTK frontend. MiMouse is a single background binary configured by `config.toml` and `mimouse cli`.

### Added

- Clipboard sharing over TLS on the MiMouse TCP port: text, HTML, images, and copied files up to `max_file_size` (default 100 MiB) in total. Linux through the xdg-desktop-portal Clipboard interface, plus Windows. Secrets marked by password managers are not shared. *MiMouse peers.*
- Pairing with a 6-digit code (`mimouse cli pair <host> --position <side>` on one machine, `mimouse cli pair --accept` on the other). `mimouse cli discover` lists tailnet machines that answer on the MiMouse port.
- `mimouse cli doctor`: checks the service, the config, key file permissions, the firewall, and each client's reachability and trust, and prints a fix for each failure. `--json` gives machine-readable output.
- `mimouse cli config [--json]`: shows each key's effective value and where it comes from (flag, file, default or CLI), plus changes on disk that wait for a restart.
- `mimouse cli watch`, and `--json` output and non-zero exit codes for every CLI command.
- Machine hotkeys (`hotkey` per client, `local_hotkey`) and `mimouse cli focus <id>`.
- Control returns to the local machine on a Ctrl double-tap.
- Per-client edge ranges (`range = [start, end]`).
- The pointer enters the other machine at the point where it left. *MiMouse peers.*
- Connections to active clients are made at startup and retried with a 1 to 30 s backoff. Control returns when the controlled machine disappears, and the keys it held are released.
- Notifications on each switch of control, on portal approval waits, and on connection attempts from unknown certificates. While it controls another machine, the controlling machine doesn't idle or lock.
- GNOME: `mimouse cli list` shows `awaiting_approval` while a portal dialog waits. With xdg-desktop-portal-gnome 51 or later the InputCapture grant is remembered.
- `audit.jsonl`: every state-changing CLI or IPC request is logged, rotated at 10 MiB.
- Config validation: invalid ranges, duplicate or conflicting hotkeys, `port = 0`, `max_file_size = 0` and a non-HTTPS `telemetry_endpoint` are rejected and the error names the client. An invalid file is never overwritten. MiMouse keeps running on `config.toml.last-good`.
- Config write-backs edit `config.toml` in place, keeping comments, key order and unknown keys. A save merges with changes made to the file in the meantime.
- Agent control: AI agents take screenshots and drive the pointer, keys, typed text and clipboard of this machine or a client, through `mimouse mcp` (MCP over stdio) or `mimouse cli agent`. Denied unless granted per requester and scope (`mimouse cli agent grant`, `[agent]` in `config.toml`); one session per machine, announced when it starts and ends, ended at once when a person uses the machine, and every request is audited. *MiMouse peers.*
- Opt-in telemetry, off by default: `mimouse cli telemetry on|off|status|show`. See the README for what is sent.
- Packages: `.deb` and `.rpm` (with a systemd user unit and a firewalld service), a Windows `.exe` with version information, and Scoop, winget and Homebrew manifests.
- `docs/adding-a-backend.md`: how to add a capture, emulation or clipboard backend, with the contract suite each kind must pass.

### Fixed

- Windows: the UDP listener no longer dies on `WSAECONNRESET` ([lan-mouse#262](https://github.com/feschber/lan-mouse/issues/262)).
- macOS: modifier shortcuts ([lan-mouse#450](https://github.com/feschber/lan-mouse/issues/450)) and scroll direction ([lan-mouse#481](https://github.com/feschber/lan-mouse/issues/481)).
- Weak networks ([lan-mouse#307](https://github.com/feschber/lan-mouse/issues/307)): undecodable datagrams are skipped, and short bursts of packet loss no longer drop the connection.
- Keys and modifiers are released on every way control can end, including disconnects ([lan-mouse#205](https://github.com/feschber/lan-mouse/issues/205)).
- wlroots (sway, Hyprland): the virtual keyboard no longer loops on keymap uploads, and an empty (`NO_KEYMAP`) keymap no longer ends the connection.
- wlroots: a key-up or button-up is no longer dropped when the compositor falls behind, which left the key held and auto-repeating. A compositor that reads nothing for 1 s makes the backend restart.
- With no `emulation_backend` configured, a wlroots compositor whose seat has no keyboard yet no longer falls back to X11 emulation on Xwayland, which never moved the Wayland cursor. Emulation retries wlroots until a keyboard appears.
- Windows: logoff and shutdown stop the service cleanly, releasing held keys on the controlled machine. A process that uses user32 never gets the console logoff/shutdown events.
- Malformed datagrams, DTLS certificate chains and IPC requests are rejected instead of panicking. Event streams of a destroyed capture are dropped. Windows drops input that `SendInput` refuses instead of retrying it forever.
- Clipboard: updates arrive in order, the newest wins, and file names are de-duplicated after Windows sanitizing.
- GNOME: clipboard sharing no longer stops for good when the portal refuses a new session for a while (mutter: `Session creation inhibited`); it retries every 10 s. Only a denied dialog still needs a service restart.
- Windows: clipboard monitoring that fails is restarted every 10 s instead of leaving local copies unshared until the service restarts.
- GNOME (Wayland): with no `emulation_backend` configured, emulation no longer falls back to X11 on Xwayland when the portal refuses it (e.g. while the screen is locked). GNOME's Xwayland asked to share the desktop again and again for it; emulation now retries libei until the desktop accepts.
- GNOME: stopping the service no longer hangs while the input capture dialog is waiting for approval.
- Input the capture backend still held when control returned is no longer sent to the peer after it was released.
- Linux: the service no longer aborts with a core dump when it stops (a portal connection dropped after the event loop had ended).
- Two people can work on the two machines at once: moving back across the edge while another machine controls this one only gives control back to it. Before, this machine then captured its own mouse and keyboard and sent them to the other machine, so the person at it lost control and the two machines took control from each other on each crossing. Input from the other machine that arrives after it was told to leave is dropped.
- GNOME (Wayland): input emulation no longer stops for good when mutter is slow to read input for a moment (`io error: Resource temporarily unavailable (os error 11)`, then "emulation is disabled on the target device" on the controlling machine until `mimouse cli enable-emulation`). MiMouse now waits up to 1 s for mutter, and if it still reads nothing, reconnects emulation by itself.

### Security

- The certificate key `mimouse.pem` is owner-only (0600, or an owner-only DACL on Windows), and looser permissions are repaired at startup.
- The Windows control channel is a per-user named pipe with an owner-only DACL. The CLI refuses a pipe owned by another user.
- Each client's server certificate is pinned. Revoking a key closes that peer's input and clipboard connections.
- DTLS handshakes time out, and the number of connections and buffered datagrams is capped. The `tailscale` and firewall tools run by `doctor`, `discover` and `pair` time out and are killed.
