# DataSay for Claude

This plugin connects Claude to DataSay. It is for DataSay customers.

It has two parts:

- **The DataSay connector**: read-only tools that give the figures of your business from DataSay (sales and P&L, ads, traffic, stock and returns).
- **The investigate skill**: the order of work for questions about problems, possible reasons and actions for each team, for example "where do we lose money" or "which products are running out".

The plugin cannot change data, settings or campaigns.

## Setup (Claude Pro or Max)

1. In Claude, open **Customize > Plugins > Add > Add marketplace** and enter `DataVader-2025/datasay-claude-plugin`. Turn on **Sync automatically** to get new versions.
2. Install the **datasay** plugin.
3. Open the plugin's **Connectors** tab. Add the DataSay connector, then click **Connect** and sign in with your DataSay account.

In Claude Code, install it in one step:

```
/plugin install datasay --marketplace DataVader-2025/datasay-claude-plugin
```

Your DataSay account must have access to the DataSay tools. If the sign-in is refused, ask your DataSay contact.
