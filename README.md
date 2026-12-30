# VaultNow

See where your stablecoins went last month. The monthly report shows incoming payments, outgoing payments and net flow for USDT and USDC separately. Review spending by category and see which payments still need a category. VaultNow transaction totals exclude internal transfers.

## Connect for read-only access

Use a [VaultNow account](https://app.vaultnow.co/login?signup=1) with transaction history and permission to connect AI agents. Enable the plugin and connect VaultNow through Claude. Check the company and leave **Propose actions** unchecked during authorization. In VaultNow, open **Settings → AI agents** and verify read-only access before running the report. If an existing connection allows proposals, revoke it and reconnect for reading only.

The plugin points to the [VaultNow remote MCP service](https://vaultnow.co/connect-ai-agents). Your authorization controls access. Claude receives the financial data it reads. The plugin contains no executable scripts and does not create a separate data store.

## Run a report

In Claude Code, use `/vaultnow:monthly-report` or ask:

> Show last month's USDT and USDC cash flow by token and highlight uncategorized spending.

The report covers the records your role can see. Missing data and incomplete periods are flagged. The report stays in the conversation.
