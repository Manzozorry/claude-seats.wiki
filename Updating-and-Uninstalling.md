# Updating and Uninstalling

## Updating

**Omarchy**

```bash
omarchy plugin update zorry.claude-account
```

**macOS**

```bash
cd omarchy-claude-account   # or clone it again
git pull
./macos/install.sh
```

Updates never touch your saved accounts.

## Uninstalling

Uninstalling removes the program but **keeps your saved accounts** unless you
remove them too (see the last step on each platform).

### Omarchy

```bash
omarchy plugin remove zorry.claude-account
rm -f ~/.local/bin/claude-account          # only if you linked the CLI
```

To also delete the saved accounts:

```bash
rm -r ~/.local/share/claude-accounts
```

### macOS

First delete the saved accounts, which also removes their Keychain items:

```bash
claude-account list                        # see the names
claude-account forget work                 # repeat for each account
```

Then remove the program:

```bash
rm -f ~/.local/bin/claude-account
rm -f "$(defaults read com.ameba.SwiftBar PluginDirectory)/claude-account.5m.py"
rm -rf ~/Library/Application\ Support/claude-accounts
```

If you uninstalled before forgetting the accounts, open **Keychain Access**,
search for `claude-account:` and delete those items.

### Your Claude Code login

Uninstalling doesn't change the login Claude Code is currently using. It stays
logged in with whichever account was active last.
