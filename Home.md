Go do something else while Claude works. [Claude Code](https://claude.com/claude-code) tells you when it's **done**, when it **needs your approval**, and, if you like, when it's **waiting for you**. You get a desktop notification, a chime, and optionally a push to your phone.

![clawd-notify while you're away: a long turn ends with a desktop notification, a chime and a push to the phone; then a deploy waits on approval, and the desktop and the phone say so](https://raw.githubusercontent.com/itsomidho/clawd-notify/main/docs/notify.gif)

- **Done:** only for turns that ran a while (30 s by default), so quick answers you watched don't ping you. The notification shows the first line of Claude's answer and how long it took. A turn you stopped with Esc, or a subagent finishing, stays quiet.
- **Needs approval:** a permission dialog is waiting. This one also pushes to your phone, at high priority.
- **Waiting for input** (off by default): Claude has been sitting at the prompt for a while.
- **Two chimes,** one for "done" and one for "needs you", so you can tell them apart without looking.

## In this wiki

- [Installation](https://github.com/itsomidho/clawd-notify/wiki/Installation): install, update, uninstall, and install problems
- [Usage](https://github.com/itsomidho/clawd-notify/wiki/Usage): what it shows and how to use it
- [Settings](https://github.com/itsomidho/clawd-notify/wiki/Settings): every option
- [Troubleshooting](https://github.com/itsomidho/clawd-notify/wiki/Troubleshooting): when something does not look right
- [Development](https://github.com/itsomidho/clawd-notify/wiki/Development): tests, working copies and releases
- [Changelog](https://github.com/itsomidho/clawd-notify/wiki/Changelog): every release

## The clawd family

| Plugin | |
|---|---|
| [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar/wiki/) | A framed status bar under the prompt: context, usage limits with reset times, git state, MR/PR pipeline status, and Clawd frying an egg while Claude works |
| [clawd-tasks](https://github.com/itsomidho/clawd-tasks/wiki/) | A live task board: Claude's plan, and under each task the steps it took, how long it ran, the files it changed and the agents it started |
| [clawd-guard](https://github.com/itsomidho/clawd-guard/wiki/) | A safety net: stops risky shell commands, writes to secret files and leaked keys before they run |
| [clawd-notify](https://github.com/itsomidho/clawd-notify/wiki/) | Tells you when Claude is done or needs you: a desktop notification, a chime, and optionally a push to your phone |
| [clawd-git](https://github.com/itsomidho/clawd-git/wiki/) | A live git panel beside the conversation: the file tree, changes, colored diffs and the commit graph; marks what Claude changed, stages, commits and asks Claude to review |
| [clawd-logs](https://github.com/itsomidho/clawd-logs/wiki/) | Watches your project's error logs (WordPress debug.log, nginx, any log file): new errors show above the prompt, grouped, with a Fix button, and Claude hears about the ones its own work caused |
| [clawd-debug](https://github.com/itsomidho/clawd-debug/wiki/) | A step debugger beside the conversation: set a breakpoint, let Claude run your code with test data, and step line by line while every variable and line value shows |
| [clawd-rtl](https://github.com/itsomidho/clawd-rtl/wiki/) | Persian, Arabic and Hebrew in the conversation read right to left: Claude's replies and your prompts start on the right of the chat column, with side panels left in place |
