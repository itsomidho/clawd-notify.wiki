Under `/config` → clawd-notify:

| Setting | Default | |
|---|---|---|
| Only turns longer than (seconds) | 30 | The shortest turn that notifies "done" |
| When Claude needs approval | on | |
| When Claude waits for input | off | |
| Desktop notification | auto | `auto`: your terminal's notifications (iTerm2, kitty, Ghostty), or the system's where it has none (`notify-send` on Linux, `osascript` on macOS). `terminal`, `system` or `off` to pick one |
| Sound | chime | `none` to turn it off. Played with `afplay` on macOS and `paplay`, `pw-play` or `aplay` on Linux |
| Phone push URL | (none) | An [ntfy](https://ntfy.sh) topic URL, stored in your local `settings.json` |
| Phone: only turns longer than (seconds) | 120 | Approval requests always push |

### Your phone

1. Install the ntfy app ([Android](https://play.google.com/store/apps/details?id=io.heckel.ntfy), [iOS](https://apps.apple.com/app/ntfy/id1625396347)).
2. Subscribe to a topic with a long, random name. Anyone who knows the name can read it, so treat it like a password: `claude-7f3k9q2m8x`, not `claude`.
3. Set the phone push URL to `https://ntfy.sh/claude-7f3k9q2m8x` (or your own ntfy server), then run `/notify test`.

## Every option

As `clawd-notify` declares them; set them in `/plugin` (or `/config`), or from a shell with `claude plugin configure clawd-notify@itsomidho`.

| Setting | Key | Default | What it does |
|---|---|---|---|
| Only turns longer than (seconds) | `minSeconds` | `30` | Notify that Claude is done only when the turn ran at least this long, so quick answers you watched don't ping you. |
| When Claude needs approval | `onPermission` | `true` | Notify when Claude is waiting on a permission dialog. |
| When Claude waits for input | `onIdle` | `false` | Notify when Claude has been waiting for your next prompt for a while. |
| Desktop notification | `desktop` | `auto` | auto: your terminal's notifications, falling back to the system's (notify-send, osascript). terminal: the terminal's only. system: the system's only. off: none. One of: `auto`, `terminal`, `system`, `off`. |
| Sound | `sound` | `chime` | A short chime when Claude is done, a different one when it needs you. One of: `chime`, `none`. |
| Phone push URL | `phoneUrl` |  | An ntfy topic URL (https://ntfy.sh/<a-long-random-topic>, or your own ntfy server) to push to your phone. Empty: no phone push. |
| Phone: only turns longer than (seconds) | `phoneMinSeconds` | `120` | Push 'done' to your phone only for turns at least this long. Approval requests always push. |
