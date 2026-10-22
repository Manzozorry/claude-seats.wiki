# How It Works

## Architecture

```mermaid
flowchart LR
  subgraph UI[Interfaces]
    O[Omarchy bar widget<br><code>Panel.qml</code>]
    M[macOS menu<br><code>claude-account.5m.py</code>]
  end
  CLI[claude-account CLI]
  subgraph Store[Saved accounts]
    S1[work]
    S2[private]
  end
  subgraph Live[Claude Code login]
    L1["credentials<br>(file or Keychain)"]
    L2["~/.claude.json<br>oauthAccount"]
  end
  API[(Anthropic<br>usage endpoint)]

  O --> CLI
  M --> CLI
  CLI <--> Store
  CLI <--> Live
  CLI --> API
```

The interfaces contain no account logic of their own. Everything goes through
the `claude-account` CLI, which is why the two platforms behave identically.

## What Claude Code stores

A Claude Code login consists of two parts:

| Part | Linux | macOS |
| --- | --- | --- |
| **OAuth tokens**: access token, refresh token, expiry, plan | `~/.claude/.credentials.json` | Keychain item **Claude Code-credentials** |
| **Account details**: account and organization IDs, email, organization name | `oauthAccount` in `~/.claude.json` | same |

## What Claude Account stores

Each saved account is a copy of both parts:

| | Linux | macOS |
| --- | --- | --- |
| Tokens | `~/.local/share/claude-accounts/<name>/credentials.json` | Keychain item **claude-account: &lt;name&gt;** |
| Account details | `~/.local/share/claude-accounts/<name>/account.json` | `~/Library/Application Support/claude-accounts/<name>/account.json` |
| Cached limits | `…/<name>/limits.json` | `…/<name>/limits.json` |

The live login is matched to a saved account by **account ID + organization
ID**. This means the same person in two organizations counts as two accounts.

## The switching sequence

```mermaid
sequenceDiagram
  participant U as You
  participant C as claude-account
  participant L as Live login
  participant S as Saved accounts
  U->>C: use private
  C->>L: read current login (work)
  C->>S: save it as "work"
  Note over C,S: keeps work's latest refresh token
  C->>S: read "private"
  C->>L: write private's tokens and account details
  C-->>U: switched to private
```

The first save matters. **OAuth refresh tokens rotate**: every time Claude
Code renews its access token, it receives a new refresh token and the old one
stops working. The copy made when you first saved an account goes stale within
hours. Writing the live login back on every switch keeps every saved account
usable.

Writes are atomic. Each file is written to a temporary file and then renamed
into place, so an interrupted switch never leaves a half-written login. The
rest of `~/.claude.json` (projects, settings, history) is left untouched.

## Fetching limits

For each account with a valid access token, the CLI requests the usage
endpoint, the same one Claude Code uses for `/usage`. On Omarchy, the response
is parsed by Omarchy's own collector
(`/usr/share/omarchy/bin/omarchy-agent-usage-claude`). Elsewhere a built-in
parser with identical output is used. Results are cached per account for two
minutes.

Idle accounts are never renewed. See
[Limits and Alerts → How current the numbers are](Limits-and-Alerts#how-current-the-numbers-are).

## Repository layout

```
claude-account               the CLI (Python 3, standard library only)
Panel.qml                    Omarchy bar widget
manifest.json                Omarchy plugin manifest
macos/claude-account.5m.py   SwiftBar / xbar menu
macos/install.sh             macOS installer
docs/INSTALL.md              installation guide (mirrors this wiki)
```
