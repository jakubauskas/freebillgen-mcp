# FreeBillGen for Grok Build

Connect your FreeBillGen account to the Grok Build Agents Window (formerly Cursor) or the Grok Build terminal. Review overdue balances by currency, check an invoice's payment status, or turn approved hours into a draft for review in FreeBillGen.

## Connect your account

The plugin is free to install. It requires a FreeBillGen account with workspace access. [Check current plans and trial terms](https://freebillgen.com/pricing). A manual PDF from the public generator does not require the connector or a workspace.

### Grok chat

In [Grok connectors](https://grok.com/connectors), choose **Add a custom connector**. Enter **FreeBillGen** as the name and `https://freebillgen.com/mcp/account` as the server URL. Leave headers empty. Choose **Add MCP**, sign in on FreeBillGen and review the requested permissions. An administrator must enable the connector for Grok Business or Enterprise. Chat uses the remote tools. The two packaged skills below are for Grok Build.

### Agents Window or Cursor editor

1. Place the plugin folder at `~/.cursor/plugins/local/freebillgen/`, keeping `.cursor-plugin/plugin.json`, `mcp.json`, `skills/`, and `assets/` together. On Windows this path starts at `%USERPROFILE%\.cursor\plugins\local\freebillgen\`.
2. Run **Developer: Reload Window** or restart the editor. Open **Customize** and find FreeBillGen in Plugins or MCP servers. The server name may appear as `plugin-freebillgen-freebillgen`. Your organization must allow local plugin imports.
3. Enable the server and choose **Connect** when prompted. On `freebillgen.com`, confirm the account, review the callback address and choose the permissions to grant. Current Grok Build clients document a localhost callback or a callback at `www.cursor.com`.
4. Ask “How many FreeBillGen AI credits do I have?” to check the connection. For the two workflows below, select the skill in the chat's command picker.

The connector can also be added by placing the entry from `mcp.json` in your existing `.cursor/mcp.json` or `~/.cursor/mcp.json`. This connector-only setup leaves skills to the plugin or your personal skills directory. Use one FreeBillGen MCP entry per host configuration.

### Grok Build terminal

Load the package for a session with `grok --plugin-dir "/path/to/freebillgen"`. Run `grok plugin validate "/path/to/freebillgen"` to check the layout with your installed version. Open `/plugins` to verify FreeBillGen is available, and `/mcps` to verify the server has loaded and sign in with `i` when prompted.

If the terminal does not discover the bundled server, use its native remote MCP configuration:

```sh
grok mcp add --transport http freebillgen https://freebillgen.com/mcp/account
grok mcp doctor freebillgen
```

Open `/mcps` in a new session and choose the native OAuth flow. To expose the workflows when your terminal build does not load the package, add the two skill folders under `~/.grok/skills/` or add their parent directory to `[skills].paths` in your Grok config.

## Workflows

| Skill | Example |
| --- | --- |
| `/freebillgen-overdue-balances` | “Show my overdue invoice balances by currency and age.” |
| `/freebillgen-draft-from-hours` | “Prepare a draft from these approved hours. Show the amounts before preparing it in FreeBillGen.” |

The overdue review can now show balances and invoice counts by age without downloading individual invoices. It keeps currencies separate, accounts for partial payments and credit notes and leaves amounts that are still current out of the overdue total. For one company, supply its public ID from a trusted source. A company filter narrows the report within your approved account.

Older installations can still use the paginated invoice list for a whole-account review. For a specific client or invoice numbers, request the detail explicitly. [Read the tool and permissions guide](https://freebillgen.com/freebillgen-mcp.md).
The draft workflow shows the amounts and asks you to confirm before calling the proposal tool. FreeBillGen-funded invoice draft preparation uses 1 AI credit per run. FreeBillGen may use a suitable connected AI provider key instead, in which case your provider may charge you. Reminder proposals use zero AI credits.

## Account access

| Access | What FreeBillGen exposes |
| --- | --- |
| Invoice read | Review aging totals, list documents, read an invoice or its status, get a temporary PDF link for a finalized document, and read the AI credit balance |
| Client read | Look up clients and their contact details |
| Work queue read | Read the account's work queue |
| Draft proposals | Prepare an invoice draft or a reminder for your review in FreeBillGen |

Use settings in FreeBillGen to review or revoke access under **Settings → Assistants**. Drafts and reminder proposals wait in FreeBillGen for the account owner. The owner reviews the draft and saves it, or reviews the reminder and sends it. Keep temporary PDF links and personalized results in a private conversation. Only the information required by a workflow should be included in the chat.

## Data and support

FreeBillGen sends the description for each requested invoice draft to Google Gemini or, where configured and suitable, your connected AI provider. A connected assistant can propose up to 20 drafts and reminders per day. Reading account data and preparing reminders do not use FreeBillGen AI credits. FreeBillGen cannot issue an invoice or send a reminder through this connector.

[Privacy](https://freebillgen.com/privacy) · [Terms](https://freebillgen.com/terms) · [Assistant help](https://freebillgen.com/connect-ai-assistant) · [Contact MB Libranet](mailto:info@freebillgen.com)

## License

The plugin configuration, documentation, and skill files are available under the [MIT License](LICENSE). The FreeBillGen logo and branding are reserved. See the [notice](NOTICE).

## References

[FreeBillGen assistant guide](https://freebillgen.com/connect-ai-assistant) · [Grok Build plugins](https://docs.grok.com/build/agents-window/plugins#test-plugins-locally) · [Grok Build MCP](https://docs.grok.com/build/agents-window/help/customization/mcp) · [Grok Build terminal plugins](https://docs.grok.com/build/features/skills-plugins-marketplaces.md) · [Grok Build terminal MCP](https://docs.grok.com/build/features/mcp-servers)
