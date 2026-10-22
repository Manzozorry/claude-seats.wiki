# Limits and Alerts

## The limits shown

Claude subscriptions have two usage windows. Seats shows both for
every saved account:

| Window | Meaning |
| --- | --- |
| **Session** | A rolling 5-hour allowance. It resets five hours after it started. |
| **Weekly** | A 7-day allowance. |

Some plans also have model-specific windows, for example a weekly limit for one
model. When Anthropic reports these, they appear as extra rows.

The numbers come from the same Anthropic endpoint Claude Code uses for its
`/usage` view. On Omarchy they are read with Omarchy's own parser, so they
always match the built-in Agents widget.

## How current the numbers are

Each account's numbers carry a label showing how current they are:

| Label | Meaning |
| --- | --- |
| `ACTIVE` | The account you're using now. Always live. |
| `LIVE` | Fetched within the last few minutes. |
| `2H AGO` etc. | The account's login has been idle for a while, so these are the last known numbers. |
| `IDLE SIGN-IN EXPIRED` | The login has been idle long enough to expire. Switch to it once to refresh it. |
| `NO DATA` | Never fetched. Switch to the account once. |

**Why idle accounts can go stale:** a login's access token is valid for a
few hours. Claude Code renews the active account's token as you work, but
nothing renews a saved account you aren't using. Seats deliberately
doesn't renew it either: renewing replaces the stored refresh token, and doing
that behind Claude Code's back could leave the saved login unusable.

Stale numbers are still useful. Any window whose reset time has passed shows
as **0%** (`reset`), because that allowance has started over.

### Refresh rate

| | Interval |
| --- | --- |
| Background check | Every 5 minutes |
| Per-account request | At most once every 2 minutes (cached in between) |
| Manual refresh (`R` / **Refresh limits**) | Immediate |

These limits keep requests well within what Anthropic's usage endpoint allows.

## Alerts

When a limit of the **active** account reaches the threshold (90% by default),
Seats sends one notification:

| Omarchy | macOS |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/alert.png" width="420" alt="Limit alert on Omarchy"> | <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/macos-alert.png" width="420" alt="Limit alert on macOS"> |

<sub>The macOS image is rendered from the mockup. Clicking the notification on a Mac needs terminal-notifier.</sub>

- If another saved account has **less** than the threshold used **in the same
  window**, the alert suggests it. Clicking the notification switches to it.
  On macOS this needs `terminal-notifier`.
- If every account is close to its limit, the alert says so and suggests no
  switch.
- Each window alerts **once per reset period**, so you aren't notified again
  every five minutes.
- A limit at 100% is sent as a critical notification.

The threshold and on/off switch are in [Configuration](Configuration).
