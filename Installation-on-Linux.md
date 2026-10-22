# Installation on Linux

On [Omarchy](https://omarchy.org), Seats is a bar widget. On any
other distribution, you get the `seats` command
([jump there](#other-distributions)).

## Omarchy

Seats is installed as an Omarchy shell plugin. It adds one icon to the
bar, next to the built-in **Agents** widget.

### Requirements

| Requirement | Notes |
| --- | --- |
| Omarchy with the shell plugin system | The version whose bar includes the built-in **Agents** widget (`omarchy.agents`). |
| Claude Code | The `claude` command, logged in with at least one subscription. |
| Python 3 | Included with Omarchy. |

### 1. Install the plugin

```bash
omarchy plugin add https://github.com/Manzozorry/claude-seats --enable
```

This clones the repository to `~/.config/omarchy/plugins/zorry.seats/`
and adds the widget to your bar.

### 2. Position it on the bar *(optional)*

The widget is designed to sit directly left of the Agents widget:

```bash
omarchy bar move zorry.seats --before omarchy.agents
```

The bar reloads by itself, so you don't need a restart.

### 3. Add the CLI to your `PATH` *(optional)*

The widget runs its bundled copy of the CLI directly. To also use
`seats` in a terminal:

```bash
ln -s ~/.config/omarchy/plugins/zorry.seats/seats ~/.local/bin/
```

### 4. Verify

You should see a person icon (󰀉) on the bar. Hovering over it shows the active
account, and clicking it opens the panel.

If the icon is missing, see
[Troubleshooting → The widget doesn't appear](Troubleshooting#omarchy-the-widget-doesnt-appear).

## Other distributions

The CLI needs only Python 3 and Claude Code:

```bash
git clone https://github.com/Manzozorry/claude-seats.git
install -m 0755 claude-seats/seats ~/.local/bin/seats
seats save work        # save the account you're logged in with
seats login private    # log in with the other one and save it
seats use work         # switch
```

Bind `seats toggle` to a key in your desktop environment for one-key
switching. Use `seats limits` (JSON) to feed a status bar such as
Waybar or Polybar. Contributions of ready-made widgets are welcome.

---

**Next:** [Getting Started](Getting-Started): save your accounts.
