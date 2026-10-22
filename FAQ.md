# FAQ

### Does this get around Claude's usage limits?
No. Each subscription keeps its own limits, exactly as if you logged in and out
by hand. Claude Account only makes switching and comparing faster. Using
several accounts must comply with Anthropic's terms and your employer's
policies, and some organizations don't allow their seats to be used for
personal work, or the other way round.

### Why doesn't my running session switch?
Claude Code reads its login when a session starts and keeps it in memory.
Switching changes the login that **new** sessions read, but it can't change a
session that is already running. Start a new session to use the new account.

### Can I use both accounts at the same time?
Not with switching, since there is one active login. To run sessions on
different accounts side by side, give each account its own configuration
directory with Claude Code's `CLAUDE_CONFIG_DIR` (for example
`CLAUDE_CONFIG_DIR=~/.claude-work claude`). That is a separate setup and
doesn't use this tool.

### Is it safe? Where do my tokens go?
They stay on your machine and are sent only to Anthropic. See
[Security and Privacy](Security-and-Privacy).

### Does switching log me out of the other account?
No. The other account's login is saved and stays valid. Switching back is
instant and doesn't require logging in again.

### Why shouldn't I use `/logout`?
`/logout` can revoke the login on Anthropic's side, which also invalidates the
copy Claude Account saved. To change accounts, switch. To fix a broken login,
use **Log in again**.

### How many accounts can I save?
As many as you like. On Omarchy the buttons share the panel width, so short
names work best beyond three or four accounts.

### Does it work with API keys or the Anthropic Console?
No. It is designed for Claude subscription logins (Pro, Max, Team,
Enterprise), which use OAuth tokens. API-key setups can already switch with
the `ANTHROPIC_API_KEY` environment variable.

### Does it work on other Linux desktops?
The `claude-account` CLI works on any Linux distribution. The graphical widget
requires Omarchy's shell. Contributions for other bars (Waybar, for example)
are welcome.

### Why are idle accounts' numbers sometimes old?
See [Limits and Alerts → How current the numbers are](Limits-and-Alerts#how-current-the-numbers-are).
