# Using the Widget

## Omarchy

<img src="https://raw.githubusercontent.com/wiki/Manzozorry/omarchy-claude-account/images/panel-work.png" width="420" align="right" alt="The Claude Account panel">

Click the person icon on the bar to open the panel. From top to bottom:

1. **Header**: the active account, with its email and organization (or plan, for personal accounts).
2. **Account buttons**: one per saved account. The highlighted one is active. **+ Add** logs in with a new account.
3. **Notice**: shown only when something needs attention, for example an unsaved login or a failed switch.
4. **Active account limits**: session and weekly usage, each with a meter and a reset countdown.
5. **Other accounts**: a compact table per account. The label on the right shows how current the numbers are (`LIVE`, `2H AGO`, …). Click a table to switch to that account.

The bar icon is highlighted when any of the active account's limits is above the
[alert threshold](Limits-and-Alerts#alerts).

<br clear="right">

### Mouse

| Target | Action | Result |
| --- | --- | --- |
| Bar icon | Click | Open or close the panel |
| Bar icon | Middle-click | Switch to the next account without opening the panel |
| Bar icon | Hover | Show the active account |
| Account button | Click | Switch to that account |
| Account button | Right-click | Log in to that account again |
| **+ Add** | Click | Log in with another account and save it |
| Another account's limits | Click | Switch to that account |

### Keyboard (while the panel is open)

| Key | Action |
| --- | --- |
| `←` `→` | Move between account buttons and **+ Add** |
| `Enter` | Switch to the selected account, or start **+ Add** |
| `R` | Fetch fresh limits now |
| `Tab` / `Shift+Tab` | Move to the next or previous bar panel |
| `Esc` | Close |

### Command line control

The panel can be opened from scripts or key bindings:

```bash
qs ipc -c /usr/share/omarchy/shell call zorry.claude-account toggle   # or open / close
claude-account toggle                                                 # switch without the panel
```

## macOS

The menu-bar item shows the active account's name. When a limit is above the
alert threshold, it turns red and changes icon.

| Menu section | Contents |
| --- | --- |
| Header | Active account, email, organization or plan |
| **Switch account** | One entry per account (✓ = active). Each has a submenu with the email and **Log in again…** |
| **+ Add account…** | Opens Terminal to log in with another account |
| Limits | One block per account: the active one in full with reset times, the others compact. Click a block to switch |
| **Refresh limits** | Fetch fresh numbers now |

---

**Next:** [Limits and Alerts](Limits-and-Alerts)
