# Security and Privacy

Claude Account handles OAuth tokens that give full access to your Claude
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

**Linux.** Saved accounts live in `~/.local/share/claude-accounts/`. The
directory is created with mode `0700`, and every file in it is written with
mode `0600`, so only your user can read them. This is the same protection
Claude Code gives its own `~/.claude/.credentials.json`.

**macOS.** Tokens are stored as generic-password items in your login
Keychain (**claude-account: &lt;name&gt;**), next to Claude Code's own
**Claude Code-credentials** item. They are written through `security -i` on
standard input, so tokens never appear in the process list. Only non-secret
account details (email, organization name and IDs) are kept in files.

## Network

The only network request Claude Account makes is a `GET` to Anthropic's usage
endpoint (`https://api.anthropic.com/api/oauth/usage`) with the account's
access token. It is made:

- at most once every two minutes per account,
- only for accounts whose access token has not expired.

Logging in is done entirely by Claude Code itself (`claude auth login`).

## What Claude Account never does

- It never renews (refreshes) tokens. Only Claude Code does that.
- It never sends tokens anywhere except Anthropic.
- It never writes tokens to logs, notifications or the command line.
- It never changes `~/.claude.json` beyond the `oauthAccount` block.

## Recommendations

- Treat `~/.local/share/claude-accounts/` like `~/.claude/`. Exclude it from
  cloud-synced folders and from backups you share.
- If a device is lost, revoke its sessions from your Claude account settings
  on claude.ai. This invalidates every saved copy.

## Reporting a vulnerability

Please don't open a public issue. Use
[GitHub's private vulnerability reporting](https://github.com/Manzozorry/omarchy-claude-account/security/advisories/new)
instead.
