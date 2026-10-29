Every release of clawd-notify, newest first, as published on [GitHub](https://github.com/itsomidho/clawd-notify/releases).

## v0.1.3 · 2026-10-28

- A plugin icon, and a workflow that tags and releases each version bump on main.

## v0.1.2 · 2026-10-18

- **`/notify test` says when the desktop hides notifications**: it checks the notification server's own Do Not Disturb (GNOME, Cinnamon, MATE, Xfce, dunst, mako, SwayNC, and the spec's Inhibited flag for KDE and others), a missing server, and macOS Focus; on Windows it says what it cannot check.

## v0.1.1 · 2026-10-18

- **Falls back to gdbus when notify-send fails**: notify-send breaks inside AppImage terminals (such as Pane) that put an older libnotify first on the library path.
- `/notify test` lists the reason each channel failed.
- The phone URL is an ordinary setting, editable in `/config`.

## v0.1.0 · 2026-10-18

- First release: Claude Code tells you when it's **done**, when it **needs your approval**, and optionally when it's **waiting for you**.
- A desktop notification, a chime (one for "done", one for "needs you"), and an optional push to your phone through ntfy.
- **Done** only for turns that ran a while (30 s by default), with the first line of Claude's answer and how long it took; a turn you stopped or a subagent finishing stays quiet.
- `/notify test` tries every channel.
