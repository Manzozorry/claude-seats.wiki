# Getting Started

Setup takes about two minutes. You save each account once, and from then on
switching is a single click.

## Step 1: Save the account you're logged in with now

Open the widget (Omarchy) or the menu (macOS) and choose **Save this login**.
A terminal asks for a name. Use something short such as `work` or `private`,
because it becomes the button label.

You can also do this from a terminal:

```bash
claude-account save work
```

## Step 2: Add your other account

Choose **+ Add** (Omarchy) or **+ Add account…** (macOS). A terminal opens and:

1. saves the latest login of your current account, so nothing is lost,
2. asks for a name for the new account,
3. runs `claude auth login`, which opens your browser,
4. saves the new login under that name and makes it the active account.

> **Choose the right account in the browser.** The browser signs you in with
> whichever claude.ai account it is already logged in to. If that is the
> account you have already saved, sign out of claude.ai first, or copy the
> login link into a private window.
>
> If you do log in with an account that's already saved, Claude Account
> notices. It keeps that account's fresh tokens and switches back to the
> account you were using, so nothing is overwritten.

## Step 3: Switch

Click an account to make it active. **New** Claude Code sessions use it
straight away. Sessions that are already running keep the account they
started with (see the [FAQ](FAQ#why-doesnt-my-running-session-switch)).

## Good habits

- **Don't use `/logout`** inside Claude Code to change accounts. It can
  revoke the saved login. Switch instead, or use **Log in again** if a login
  has stopped working.
- **Switch between sessions, not during them.** A session that is still
  running may later save its own login back as the active one.

---

**Next:** [Using the Widget](Using-the-Widget)
