# Changelog

## 2.0.0 — 2026-10-22

**Renamed: Claude Account is now Seats for Claude Code.**

| | Before | Now |
| --- | --- | --- |
| Repository | `omarchy-claude-account` → `claude-account` | `claude-seats` (old URLs redirect) |
| Command | `claude-account` | `seats` |
| Omarchy plugin ID | `zorry.claude-account` | `zorry.seats` |
| macOS menu | `claude-account.5m.py` | `seats.5m.py` |
| Saved accounts (Linux) | `~/.local/share/claude-accounts/` | `~/.local/share/seats/` |
| Saved accounts (macOS) | `…/Application Support/claude-accounts/`, Keychain *claude-account: &lt;name&gt;* | `…/Application Support/Seats/`, Keychain *Seats: &lt;name&gt;* |
| macOS settings | `CLAUDE_ACCOUNT_*` | `SEATS_*` |

Saved accounts **move over automatically** the first time `seats` runs, and
Keychain items move the first time each account is used. Nothing needs
re-authenticating. The macOS installer removes the old menu and command.

**Security**
- Account names are now limited to letters, digits, `.`, `_` and `-` (up to
  32 characters). Names end up in terminal commands, SwiftBar actions and
  Keychain service names, and previously a name containing quotes could
  break out of them. Existing folders with other names are ignored.
- The account name is now checked before anything else in `use` and
  `forget`, so a name can never point outside the account folder.
- The macOS docs no longer tell you to click **Always Allow** without
  explaining the trade-off. See
  [Security and Privacy](Security-and-Privacy#macos-keychain-access).

## 1.2.0 — 2026-10-22

**Added**
- macOS version: a SwiftBar menu-bar item with an installer (`macos/install.sh`).
- macOS Keychain support in the CLI, for both the live login and saved accounts.
- A built-in limits parser for systems without Omarchy.
- `claude-account save` asks for a name when none is given. **Save this login** now saves without logging in again.
- Installation guide and this wiki.

**Fixed**
- Limit alerts could repeat because the reset time reported by the API varies by about a second between requests.

## 1.1.0 — 2026-10-22

**Added**
- Limits for every saved account, side by side, with a label showing how current they are.
- Notification when the active account nears a limit, suggesting an account with room. Click it to switch.
- `alerts` and `alertAt` settings.
- **+ Add** button and right-click **Log in again**, which run `claude auth login` in a terminal.
- `claude-account login` and `claude-account limits` commands.

## 1.0.0 — 2026-10-22

- First release: Omarchy bar widget styled like the built-in Agents panel, one-click switching, and the active account's limits.
- `claude-account` CLI with `save`, `use`, `toggle`, `list`, `status` and `forget`.
