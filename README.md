# Lefer for Codex and Claude Code

**Developer preview · Staging only**

Ask Lefer about delivery alerts, inspect workspace data and propose changes for review.
You need a Lefer staging account. The plugin connects to [Lefer staging](https://fast-terrier-260.convex.site) through WorkOS. Installing the plugin grants no access to workspace data. Lefer Desktop is optional for hosted reads.

## Codex

Run in a terminal with the Codex CLI installed.

```sh
codex plugin marketplace add https://github.com/leferhq/lefer-plugins.git
codex plugin add lefer@lefer-staging
codex mcp login lefer_staging_git
```

In a new chat select **@Lefer** and ask “Do I have any notifications?”

## Claude Code

Run in a terminal with Claude Code installed.

```sh
claude plugin marketplace add https://github.com/leferhq/lefer-plugins.git
claude plugin install lefer@lefer-staging
```

The plugin includes a background skill. For a visible **/lefer** shortcut, ask Claude Code to do the following after installation and each update.

> Find the installed lefer@lefer-staging plugin with claude plugin list --json. Create a personal lefer skill using the installed skills/lefer/SKILL.md. Replace the user-invocable: false line with disable-model-invocation: true and add the argument hint “What would you like Lefer to do?”. Preserve existing custom skills and commands. Ask before replacing a previous copy.

Reload plugins or start a new session. Use **/mcp** to authenticate Lefer through WorkOS. If prompted after sign-in, reconnect. Try **/lefer do I have any notifications?**

## Updates

**Codex**

```sh
codex plugin marketplace upgrade lefer-staging
codex plugin add lefer@lefer-staging
```

**Claude Code**

```sh
claude plugin marketplace update lefer-staging
claude plugin update lefer@lefer-staging
```

Refresh the personal shortcut if you installed it. Restart the client or reload plugins to pick up changes. If you remove the plugin, remove only the personal shortcut you created for Lefer.

## Access

Both clients connect to `https://fast-terrier-260.convex.site/mcp`. Review the account, application and permissions before granting access. Keep credentials out of chat. Workspace permissions still apply and proposals require human review.
