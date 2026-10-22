# Using the Widget

## Omarchy

<img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/panel-work.png" width="420" align="right" alt="The Seats panel">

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
qs ipc -c /usr/share/omarchy/shell call zorry.seats toggle   # or open / close
seats toggle                                                 # switch without the panel
```

## macOS

| Light | Dark |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/macos-menu-light.png" width="420" alt="Seats menu, light appearance"> | <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/macos-menu-dark.png" width="420" alt="Seats menu, dark appearance"> |

The menu-bar item shows the active account's name. When a limit is above the
alert threshold, it turns red and changes icon.

| Menu section | Contents |
| --- | --- |
| Header | Active account, email, organization or plan |
| **Switch account** | One entry per account (✓ = active). Each has a submenu with the email and **Log in again…** |
| **+ Add account…** | Opens Terminal to log in with another account |
| Limits | One block per account: the active one in full with reset times, the others compact. Click a block to switch |
| **Refresh limits** | Fetch fresh numbers now |

Hover over an account to see its email and **Log in again…**:

<img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/macos-submenu.png" width="460" alt="Account submenu with email and Log in again">

When a limit passes the alert threshold, the menu-bar item turns red and gets a
warning badge (see [Limits and Alerts](Limits-and-Alerts#alerts)).

<sub>macOS previews are rendered from a mockup that follows the plugin's exact menu items. On a real Mac, macOS draws the menu natively.</sub>

---

**Next:** [Limits and Alerts](Limits-and-Alerts)
