# Installation on Linux

On [Omarchy](https://omarchy.org), Claude Account is a bar widget. On any
other distribution, you get the `claude-account` command
([jump there](#other-distributions)).

## Omarchy

Claude Account is installed as an Omarchy shell plugin. It adds one icon to the
bar, next to the built-in **Agents** widget.

### Requirements

| Requirement | Notes |
| --- | --- |
| Omarchy with the shell plugin system | The version whose bar includes the built-in **Agents** widget (`omarchy.agents`). |
| Claude Code | The `claude` command, logged in with at least one subscription. |
| Python 3 | Included with Omarchy. |

### 1. Install the plugin

```bash
omarchy plugin add https://github.com/Manzozorry/claude-account --enable
```

This clones the repository to `~/.config/omarchy/plugins/zorry.claude-account/`
and adds the widget to your bar.

### 2. Position it on the bar *(optional)*

The widget is designed to sit directly left of the Agents widget:

```bash
omarchy bar move zorry.claude-account --before omarchy.agents
```

The bar reloads by itself, so you don't need a restart.

### 3. Add the CLI to your `PATH` *(optional)*

The widget runs its bundled copy of the CLI directly. To also use
`claude-account` in a terminal:

```bash
ln -s ~/.config/omarchy/plugins/zorry.claude-account/claude-account ~/.local/bin/
```

### 4. Verify

You should see a person icon (󰀉) on the bar. Hovering over it shows the active
account, and clicking it opens the panel.

If the icon is missing, see
[Troubleshooting → The widget doesn't appear](Troubleshooting#omarchy-the-widget-doesnt-appear).

## Other distributions

The CLI needs only Python 3 and Claude Code:

```bash
git clone https://github.com/Manzozorry/claude-account.git
install -m 0755 claude-account/claude-account ~/.local/bin/claude-account
claude-account save work        # save the account you're logged in with
claude-account login private    # log in with the other one and save it
claude-account use work         # switch
```

Bind `claude-account toggle` to a key in your desktop environment for one-key
switching. Use `claude-account limits` (JSON) to feed a status bar such as
Waybar or Polybar. Contributions of ready-made widgets are welcome.

---

**Next:** [Getting Started](Getting-Started): save your accounts.
