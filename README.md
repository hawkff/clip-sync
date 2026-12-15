# clip-sync

clip-sync keeps the Wayland and X11 clipboards in sync on Linux.
Copy in a Wayland app and paste into an X11 app, or the other way around.
Text, images, rich text, and file lists carry over, and so does the middle-click selection.

It's a single Go binary with one connection to each display server.
It doesn't run `wl-copy`, `wl-paste`, or `xclip`.

One example is a virtual machine with a SPICE agent.
The agent shares the X11 clipboard with the remote console, and clip-sync connects that clipboard to your Wayland apps.
You still need the SPICE agent and an X server such as Xwayland.

clip-sync is experimental.

## Requirements

- Linux with a single Wayland seat
- A compositor that supports `ext-data-control-v1` or `wlr-data-control-unstable-v1`
- An X11 server with the XFixes and XC-MISC extensions
- Go 1.27 or newer for `go install`

sway, KWin, Hyprland, niri, labwc, and river support at least one of these
protocols.
Weston and GNOME's Mutter support neither, so clip-sync can't run there.
The integration tests run on sway.

## Install

```sh
go install github.com/hawkff/clip-sync@latest
```

Go puts the binary in `$(go env GOPATH)/bin`, or in `$GOBIN` if you set it.
Prebuilt amd64 and arm64 binaries are on the [releases page](https://github.com/hawkff/clip-sync/releases).

## Usage

Run clip-sync inside your desktop session:

```sh
clip-sync
```

It needs `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, and `DISPLAY` from that session.
It also reads `XAUTHORITY` when the X server requires authentication.
Only one clip-sync can run per Wayland and X11 display pair, and a second one exits with an error.

clip-sync runs in the foreground until you press Ctrl-C or send it SIGTERM.
It exits if either display disconnects or reports a protocol error.
Restart it after the desktop recovers, or use [systemd](#start-at-login).
Content that clip-sync copied to the other side can disappear when it exits.

clip-sync takes three flags:

- `-no-primary` stops clip-sync from syncing the PRIMARY selection.
- `-debug` logs copy and paste events, known formats, and sizes.
  It omits clipboard contents and unknown format names.
- `-version` prints the version and exits.

### Start at login

To start clip-sync at login and restart it after a failure, save this unit as
`~/.config/systemd/user/clip-sync.service`. Adjust `ExecStart` if you installed
the binary elsewhere:

```ini
[Unit]
Description=Wayland and X11 clipboard sync
PartOf=graphical-session.target
After=graphical-session.target

[Service]
ExecStart=%h/go/bin/clip-sync
Restart=on-failure
RestartSec=5

[Install]
WantedBy=graphical-session.target
```

Then run `systemctl --user enable --now clip-sync`.

The unit starts with `graphical-session.target` and needs `WAYLAND_DISPLAY`
and `DISPLAY` in the systemd user environment. If your session sets
`XAUTHORITY` to point to a custom X11 authority file, the unit needs that
variable too. If your session doesn't start the target or export the required
variables, run these commands when the compositor starts:

```sh
systemctl --user import-environment WAYLAND_DISPLAY DISPLAY
if [ -n "${XAUTHORITY:-}" ]; then
    systemctl --user import-environment XAUTHORITY
fi
systemctl --user start clip-sync
```

Without systemd, start clip-sync from the compositor's startup configuration.

## What syncs

At startup, clip-sync fills an empty clipboard from the other side. If both
clipboards have owners, it leaves them alone. After that, it syncs new copies
in either direction.

The clipboard and the middle-click PRIMARY selection sync separately.
PRIMARY needs a compositor with primary selection support.
Run `clip-sync -no-primary` to sync the clipboard only.

clip-sync copies these formats when an app offers them, and leaves other formats on their own side:

- Text. UTF-8 text, line endings, and empty text arrive unchanged.
  Latin-1 `STRING` text from X11 apps becomes UTF-8.
- Rich text as `text/html` and `text/rtf`.
- File lists as `text/uri-list`, plus the GNOME and KDE types that mark a copy or a cut.
- One image, preferring `image/png`, then JPEG, GIF, WebP, and BMP.
- The `x-kde-passwordManagerHint` type that password managers set on a secret.

## Behavior

- Each format can be up to 16 MiB, and large X11 transfers use `INCR`.
  clip-sync drops any transfer that takes longer than 10 seconds, and skips a stalled format so the others still sync.
- Clearing a clipboard clears the other one too, and so does closing the app that owns it.
  clip-sync clears the other side only when it held the same content, so a newer copy there survives.
- A clipboard manager may restore the previous content after a clear or after the owning app closes.
  clip-sync treats that as a new copy and syncs it, so both clipboards end up holding it again.
- If a transfer fails, or an app offers only formats clip-sync doesn't copy, the other clipboard keeps its content.
- clip-sync ignores clipboard entries it created and skips content the other side already has.
  Copies don't loop, even when a clipboard manager re-copies them.
- If you copy again while a slow transfer is running, clip-sync discards the older one.
  Wayland and X11 share no clock, so if both sides change at once, clip-sync compares them.
  When they differ, the copy it sees last wins.
- Some compositors, such as sway, copy between Wayland and their own Xwayland while an X11 window has focus.
  clip-sync then finds the same content on both sides and leaves both alone, so each app keeps its own copy.
  A copy from X11 reaches Wayland 50 ms later, which gives the compositor time to place its copy first.
  While no X11 window has focus, sway holds the X11 clipboard after a Wayland copy but refuses to hand out its content.
  clip-sync then takes the X11 clipboard, so X11 programs such as the SPICE agent can still read the copy.

## Privacy

clip-sync holds clipboard content in memory.
It doesn't keep a history or log clipboard contents.
The `-debug` log includes format names and byte counts.

It syncs copied passwords like any other text.
Any X11 client and any connected SPICE clipboard endpoint can read them.
The `x-kde-passwordManagerHint` type crosses over with the password, so a clipboard manager that honors it skips the entry on both sides.
When a password manager clears the clipboard after a timeout, clip-sync clears the other side too.
A clipboard manager can put the password back, and its history keeps a separate copy that clip-sync doesn't clear.

PRIMARY sync also carries text you select but never copy.
Any X11 client can read that text from the X11 PRIMARY selection.
Use `-no-primary` to stop clip-sync from sharing it. Your compositor or
clipboard manager may still share it.

## License

[MIT](LICENSE)
