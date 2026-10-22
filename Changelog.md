# Changelog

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
