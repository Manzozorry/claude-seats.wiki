# Configuration

Claude Account works without any configuration. These are all the available
settings.

## Omarchy

Change settings in the Omarchy settings panel, or from the command line:

```bash
omarchy bar set zorry.claude-account <key> <value> --json
```

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `alerts` | boolean | `true` | Send a notification when the active account nears a limit. |
| `alertAt` | integer, 50–100 | `90` | Alert threshold, in percent of a window. This is also the point where meters and the bar icon are highlighted. |

**Examples**

```bash
omarchy bar set zorry.claude-account alertAt 80 --json      # warn earlier
omarchy bar set zorry.claude-account alerts false --json    # no notifications
```

Settings are stored in `~/.config/omarchy/shell.json` and take effect
immediately.

## macOS

The menu reads three environment variables. The simplest way to change one
is to edit its default near the top of `claude-account.5m.py` in your SwiftBar
plugin folder. For example, change the `"90"` in
`os.environ.get("CLAUDE_ACCOUNT_ALERT_AT", "90")` to `"80"`. Re-running the
installer replaces the file, so re-apply your edits after an update.

| Variable | Default | Description |
| --- | --- | --- |
| `CLAUDE_ACCOUNT_ALERT_AT` | `90` | Alert threshold in percent. |
| `CLAUDE_ACCOUNT_ALERTS` | `1` | Set to `0` to turn off notifications. |
| `CLAUDE_ACCOUNT_CLI` | *(auto)* | Path to the `claude-account` CLI, if it isn't in `~/.local/bin`. |

**Refresh interval:** the `5m` in the file name sets how often the menu
refreshes. Rename the file to `claude-account.2m.py`, for example, to refresh
every two minutes. Limits are still requested at most once every two minutes
per account.

## Both platforms

These environment variables affect the CLI, and through it both interfaces:

| Variable | Effect |
| --- | --- |
| `CLAUDE_CONFIG_DIR` | Use a non-default Claude Code configuration directory. This is the same variable Claude Code itself uses. |
| `XDG_DATA_HOME` | Changes where saved accounts are stored (`$XDG_DATA_HOME/claude-accounts`). |
