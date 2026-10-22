# CLI Reference

Both interfaces are built on a single command, `claude-account`. You can use
it directly in a terminal, in scripts, or from a key binding.

```
claude-account <command> [arguments]
```

## Commands

### `save [name]`
Saves the current Claude Code login under `name`. Without a name, it asks for
one. Saving under an existing name updates that account.

```bash
claude-account save work
```

### `use <name>`
Switches to a saved account. Before switching, it saves the current account's
latest login back to its own copy (see
[How It Works](How-It-Works#the-switching-sequence)).

```bash
claude-account use private
```

### `toggle`
Switches to the next saved account, in alphabetical order. Useful for a key
binding:

```lua
-- ~/.config/hypr/bindings.lua (Omarchy)
o.bind("SUPER + SHIFT + C", "Switch Claude account", "claude-account toggle")
```

### `login [name]`
Logs in with an account interactively and saves it. It runs
`claude auth login` (which opens a browser), then saves the result. If `name`
is an existing account, its email is pre-filled. If the login fails or is
cancelled, the previous account is restored.

### `list`
Lists the saved accounts. `*` marks the active one.

```
$ claude-account list
  private      you@example.com  (you@example.com's Organization, claude_pro)
* work         you@company.com  (Acme Inc, claude_team)
```

### `limits [--force]`
Prints the rate limits of every saved account as JSON. Results are cached for
two minutes per account, and `--force` bypasses the cache.

```json
{
  "current": "work",
  "accounts": {
    "work": {
      "plan": "Team",
      "live": true,
      "fetchedAtMs": 1792692981616,
      "status": "",
      "limits": [
        { "label": "Session (5-hour)", "percent": 0.42, "resetsAt": "2026-10-22T23:10:00+00:00" },
        { "label": "Weekly (7-day)",   "percent": 0.61, "resetsAt": "2026-10-26T12:00:00+00:00" }
      ]
    }
  }
}
```

`percent` is a fraction (0–1). A window whose reset time has passed has
`"reset": true` and a percent of `0`.

### `status`
Prints the active account and the saved accounts as JSON. The widgets use it.

### `forget <name>`
Deletes a saved account, including its Keychain item on macOS. This doesn't
affect the live login if that account is currently active.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Error, described on stderr (for example an unknown account, not logged in, or a cancelled login) |
| `2` | Unknown command (usage is printed) |
