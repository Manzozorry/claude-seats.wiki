# Troubleshooting

Find the symptom below. If nothing here helps, please
[open an issue](https://github.com/Manzozorry/omarchy-claude-account/issues/new)
and include the output of `claude-account list` and your platform. Remove
email addresses if you prefer.

## General

### The widget says "Unsaved login"
You're logged in with an account that hasn't been saved yet. Choose
**Save this login**, or run `claude-account save <name>`.

### An account shows "2H AGO" or "IDLE SIGN-IN EXPIRED"
This is expected for accounts you aren't using: their numbers are the last
known ones. Switch to the account once to get live numbers again. The reason
is explained in
[Limits and Alerts](Limits-and-Alerts#how-current-the-numbers-are).

### My running Claude Code session didn't switch
Sessions keep the account they started with. Start a new session. See the
[FAQ](FAQ#why-doesnt-my-running-session-switch).

### After switching, the old account came back
A Claude Code session that was still running renewed its login and saved it
back as the active one. Close the running sessions and switch again.

### "That login is the same account as …"
The browser logged you in with an account you had already saved. Sign out of
claude.ai in the browser, or use a private window, and choose **+ Add** again.

### A saved account stopped working ("Signed out", or switching leaves Claude Code logged out)
Its saved login has been revoked, for example by `/logout` or by signing out
of all sessions on claude.ai. Right-click the account (Omarchy) or choose
**Log in again…** (macOS) to renew it.

### Limits say "Couldn't fetch limits"
The usage endpoint couldn't be reached, or it limited the number of requests.
The last known numbers stay on screen. The widget tries again on its next
check, or you can press `R` / **Refresh limits** later.

## Omarchy

### Omarchy: the widget doesn't appear
1. Check that it's on the bar:
   `omarchy bar put zorry.claude-account --before omarchy.agents`
2. Restart the shell: `omarchy restart shell`
3. Validate the plugin:
   `omarchy plugin validate ~/.config/omarchy/plugins/zorry.claude-account`

### Omarchy: changes to the plugin files aren't picked up
The shell can keep compiled QML cached. Run `omarchy restart shell`.

### Omarchy: + Add doesn't open a terminal
**+ Add** opens your default terminal with `xdg-terminal-exec`. Check that
`xdg-terminal-exec` opens a terminal, or run `claude-account login` yourself.

## macOS

### macOS: the menu shows "claude-account CLI not found"
Run `./macos/install.sh` again, or set `CLAUDE_ACCOUNT_CLI` to the CLI's path
(see [Configuration](Configuration#macos)).

### macOS: switching fails with a Keychain error
macOS denied `security` access to **Claude Code-credentials**. Open
**Keychain Access**, find **Claude Code-credentials**, and under
**Access Control** add `/usr/bin/security`. Or switch again and choose
**Always Allow** when asked.

### macOS: clicking the alert does nothing
Clickable alerts need `terminal-notifier` (`brew install terminal-notifier`).
Without it, switch from the menu.

### macOS: the menu doesn't refresh
Open SwiftBar's menu and choose **Refresh All**, or check that
`claude-account.5m.py` is executable
(`chmod +x "<plugin folder>/claude-account.5m.py"`).
