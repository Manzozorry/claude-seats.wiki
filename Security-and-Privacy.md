# Security and Privacy

Seats handles OAuth tokens that give full access to your Claude
subscriptions. This page sets out exactly what it does with them.

## Summary

| | |
| --- | --- |
| **Where tokens are stored** | Only on your machine: owner-only files (Linux) or the Keychain (macOS). |
| **Where tokens are sent** | Only to `api.anthropic.com`, in the `Authorization` header of the usage request. |
| **Telemetry** | None. |
| **Third-party services** | None. |
| **Dependencies** | Python standard library only. On macOS, the SwiftBar app and optionally terminal-notifier. |

## Storage

**Linux.** Saved accounts live in `~/.local/share/seats/`. The
directory is created with mode `0700`, and every file in it is written with
mode `0600`, so only your user can read them. This is the same protection
Claude Code gives its own `~/.claude/.credentials.json`.

**macOS.** Tokens are stored as generic-password items in your login
Keychain (**Seats: &lt;name&gt;**), next to Claude Code's own
**Claude Code-credentials** item. They are written through `security -i` on
standard input, so tokens never appear in the process list. Only non-secret
account details (email, organization name and IDs) are kept in files.

## macOS Keychain access

Seats reads and updates Claude Code's **Claude Code-credentials** item with
macOS's built-in `/usr/bin/security` tool. Claude Code is expected to access its
item the same way, in which case the item already trusts `security` and macOS
shows **no prompt**. In that case Seats adds no new exposure: any program
running as your user could already ask `security` for the item, exactly as
Claude Code does.

If macOS **does** show a prompt, the item didn't yet trust `security`, and your
choice matters:

| Choice | Effect |
| --- | --- |
| **Allow** | Access this once. Safest, but you may be asked again on later switches or limit checks. |
| **Always Allow** | Adds `security` to the item's access list. No more prompts, but **any program running as your user** can then read the Claude Code login through `security` without being asked. |
| **Deny** | Switching fails. Nothing else changes. |

Seats' own items (**Seats: &lt;name&gt;**) are created by `security`, so they
trust it from the start. That gives them the same protection as the case
above, not the stronger per-app protection the Keychain can offer.

## Threat model

Seats protects your logins against **other users** on the machine and against
**accidental disclosure** (logs, process lists, notifications, the public
repository). It does **not** protect against malware already running as your
own user. Such malware can read Claude Code's own login just as easily, and
no tool that switches logins can prevent that.

## Known risks and limitations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| **More copies of long-lived tokens.** Each saved account holds a refresh token that stays valid until it is used or revoked. | A stolen copy (for example from a backup) gives access to that subscription. | Same file permissions as Claude Code's own login. Keep the folder out of shared backups. Revoke sessions on claude.ai if a device is lost. |
| **`~/.claude.json` is rewritten on every switch.** | If a running Claude Code session writes the file at the same moment, its change (for example a project setting) can be lost. No credentials are exposed. | The write is atomic and takes milliseconds. Switch while no session is running. |
| **A running session can overwrite the switch.** | A session that renews its login after you switch writes its own account back as the active one. | Switch between sessions. The widget always shows the true active account. |
| **The Omarchy collector is imported.** On Omarchy, limits are parsed by importing `/usr/share/omarchy/bin/omarchy-agent-usage-claude`. | That code runs as your user. | It is part of the root-owned Omarchy package and can only be changed by root. |
| **Unrecognised account folders are ignored.** | A folder whose name contains characters other than letters, digits, `.`, `_` and `-` doesn't appear in the widget. | Intended: names are used in shell commands, so only names that need no quoting are allowed. |

## Network

The only network request Seats makes is a `GET` to Anthropic's usage
endpoint (`https://api.anthropic.com/api/oauth/usage`) with the account's
access token. It is made:

- at most once every two minutes per account,
- only for accounts whose access token has not expired.

Logging in is done entirely by Claude Code itself (`claude auth login`).

## What Seats never does

- It never renews (refreshes) tokens. Only Claude Code does that.
- It never sends tokens anywhere except Anthropic.
- It never writes tokens to logs, notifications or the command line.
- It never changes any setting in `~/.claude.json` other than the
  `oauthAccount` block. The file is rewritten as a whole, though (see
  [Known risks](#known-risks-and-limitations)).

## Recommendations

- Treat `~/.local/share/seats/` like `~/.claude/`. Exclude it from
  cloud-synced folders and from backups you share.
- If a device is lost, revoke its sessions from your Claude account settings
  on claude.ai. This invalidates every saved copy.

## Reporting a vulnerability

Please don't open a public issue. Use
[GitHub's private vulnerability reporting](https://github.com/Manzozorry/claude-seats/security/advisories/new)
instead.
