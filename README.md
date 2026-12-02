# DataSay for Claude

This plugin connects Claude to DataSay. It is for DataSay customers.

It has two parts:

- **The DataSay connector**: read-only tools that give the figures of your business from DataSay (sales and P&L, ads, traffic, stock and returns).
- **The investigate skill**: the order of work for questions about problems, possible reasons and actions for each team, for example "where do we lose money" or "which products are running out".

The plugin cannot change data, settings or campaigns.

## Setup (Claude Pro or Max)

The step-by-step guide with screenshots is in [INSTALL.md](INSTALL.md). In short:

1. In the Claude desktop app, open **Plugins > Add > Add marketplace > Add from a repository**, enter `DataVader-2025/datasay-claude-plugin` and click **Sync**.
2. Install the **Datasay** plugin.
3. On the plugin page, under **Connectors**, click **Connect** next to **datasay** and sign in with your DataSay account.

In Claude Code:

```
/plugin marketplace add DataVader-2025/datasay-claude-plugin
/plugin install datasay@datasay
```

Your DataSay account must have access to the DataSay tools. If the sign-in is refused, ask your DataSay contact.
