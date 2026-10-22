# Installation on macOS

On macOS, Claude Account runs as a menu-bar item through
[SwiftBar](https://swiftbar.app), a free open-source menu-bar app. A single
script installs everything.

> **Beta.** The macOS version has been tested with a simulated Keychain but
> not yet on a real Mac. Please report anything that doesn't work as described
> in an [issue](https://github.com/Manzozorry/omarchy-claude-account/issues).

## Requirements

| Requirement | How to get it |
| --- | --- |
| macOS 12 Monterey or newer | |
| Python 3 | `xcode-select --install` (Xcode command line tools) |
| Claude Code | [claude.com/claude-code](https://claude.com/claude-code) |
| SwiftBar | Installed for you if you have [Homebrew](https://brew.sh); otherwise download it from [swiftbar.app](https://swiftbar.app) |
| terminal-notifier *(optional)* | `brew install terminal-notifier`: makes the limit alert clickable |

## 1. Run the installer

```bash
git clone https://github.com/Manzozorry/omarchy-claude-account.git
cd omarchy-claude-account
./macos/install.sh
```

The installer:

1. copies the CLI to `~/.local/bin/claude-account`,
2. installs SwiftBar with Homebrew if it is missing,
3. sets SwiftBar's plugin folder to
   `~/Library/Application Support/SwiftBar/Plugins`, only if you haven't
   chosen one yet,
4. installs the menu as `claude-account.5m.py` (it refreshes every five
   minutes and after every action),
5. reloads SwiftBar.

You can run it again at any time. It updates the installed files in place and
keeps your saved accounts. Once it has finished you can delete the cloned
folder.

## 2. Allow Keychain access

On macOS, Claude Code keeps its login in the Keychain under
**Claude Code-credentials**. The first time you switch accounts, macOS asks
whether `security` may access that item.

Choose **Always Allow**. Switching works by updating this item, so if you deny
access, switching fails.

## 3. Make the alert clickable *(optional)*

```bash
brew install terminal-notifier
```

With `terminal-notifier` installed, clicking a limit alert switches to the
suggested account. Without it, alerts are plain notifications and you switch
from the menu.

## 4. Verify

A person icon appears in the menu bar. Clicking it opens the menu. Until you
have saved an account, the menu offers **Save this login…**.

---

**Next:** [Getting Started](Getting-Started): save your accounts.
