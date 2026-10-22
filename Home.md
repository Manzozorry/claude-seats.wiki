<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/preview.png" alt="Seats" width="820">
</p>

<h1 align="center">Seats <sub>for Claude Code</sub></h1>

<p align="center">
  <strong>Switch Claude Code between subscriptions in one click, and see every account's limits side by side.</strong><br>
  For macOS (menu bar) and Linux (<a href="https://omarchy.org">Omarchy</a> bar widget, or the CLI on any distribution).
</p>

<p align="center">
  <a href="Changelog"><img alt="Version" src="https://img.shields.io/badge/version-1.2.0-informational"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux-lightgrey">
  <a href="https://github.com/Manzozorry/claude-seats/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

---

## Overview

Many developers have more than one Claude subscription, typically a **work**
seat (Team or Enterprise) and a **private** Pro or Max plan. Claude Code supports
only one login at a time, so moving between them normally means logging out and
back in, and you can't see how much of each plan's limits you have left.

**Seats** keeps each login saved and lets you switch from the desktop
bar. It shows the rate limits for every saved account and tells you when the
active one is running low.

## Features

| | |
| --- | --- |
| **One-click switching** | Each saved account has a button. New `claude` sessions use the selected account straight away. |
| **Limits for every account** | Session (5-hour) and weekly usage for every account, with reset countdowns, so you can see which one has room left. |
| **Alerts near a limit** | When the active account passes a threshold (90% by default), you get a notification suggesting an account with room. Click it to switch. |
| **Built-in login** | Add or re-authenticate accounts from the widget. A terminal opens, runs `claude auth login`, and saves the result. |
| **Native on each platform** | A standard menu-bar menu on macOS. On Omarchy, a bar widget that matches the built-in *Agents* panel and follows your theme. |
| **Secure storage** | Logins never leave your machine: they are stored in owner-only files on Linux and in the Keychain on macOS. |

## Screenshots

| macOS: menu bar | macOS: alert near a limit |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/macos-menu-light.png" width="400" alt="Seats menu open in the macOS menu bar"> | <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/macos-alert.png" width="400" alt="macOS notification offering to switch accounts"> |

| Omarchy: work account active | Omarchy: alert near a limit |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/panel-work.png" width="400" alt="Panel with the work account active"> | <img src="https://raw.githubusercontent.com/wiki/Manzozorry/claude-seats/images/alert.png" width="400" alt="Limit alert"> |

<sub>macOS previews are rendered from a mockup that follows the plugin's exact menu items. On a real Mac, macOS draws the menu natively.</sub>

## Get started

| | |
| --- | --- |
| 🍎 **macOS** | [Installation on macOS](Installation-on-macOS) |
| 🐧 **Linux** | [Installation on Linux](Installation-on-Linux): Omarchy widget, or the CLI on any distribution |
| 🚀 **After installing** | [Getting Started](Getting-Started): save your accounts |

## Documentation

**Using it**
- [Using the Widget](Using-the-Widget): panel, menu and keyboard controls
- [Limits and Alerts](Limits-and-Alerts): what the numbers mean and when you're notified
- [Configuration](Configuration): every setting on both platforms
- [CLI Reference](CLI-Reference): the `seats` command

**Background**
- [How It Works](How-It-Works): architecture, storage and the switching sequence
- [Security and Privacy](Security-and-Privacy): what is stored, where, and what goes over the network

**Help**
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Updating and Uninstalling](Updating-and-Uninstalling)
- [Changelog](Changelog)

## Compatibility

| Platform | Interface | Credential store | Status |
| --- | --- | --- | --- |
| macOS 12+ | Menu-bar item (SwiftBar) | macOS Keychain | Beta: tested with a simulated Keychain, not yet on a real Mac |
| Linux: Omarchy | Bar widget (Quickshell) | `~/.local/share/seats/` (mode `0600`) | Stable |
| Linux: any distribution | `seats` CLI | `~/.local/share/seats/` (mode `0600`) | Stable, no GUI |

---

<sub>Seats is an independent community project. It is not affiliated with or endorsed by Anthropic or Omarchy.</sub>
