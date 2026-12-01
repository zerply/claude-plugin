# Zerply for Claude

![Zerply](.claude-plugin/icon.png)

Zerply shows how ChatGPT, Claude, Gemini, Perplexity, Copilot and Google AI answers talk about your brand. This plugin brings your Zerply workspace into Claude. Ask for an AI visibility report, find pages that AI answers cite less and less, manage the prompts Zerply tracks, run an agency pitch scan, or write and publish blogs and landing pages on your Foundry site.

The plugin has two parts:

- **The Zerply connector.** A remote MCP server at `https://api.zerply.ai/mcp`, hosted by Zerply. It gives Claude your live workspace data after you sign in with OAuth.
- **Skills.** Instructions that teach Claude how to use the connector well: which data to read, how to read the numbers, and when to ask you before it changes anything.

The plugin runs no code on your computer. It has no hooks, scripts or local servers.

## What you can ask

| Skill | Example request |
| --- | --- |
| `visibility-report` | "How did our mention rate in AI answers change this month, and how do we compare with competitors?" |
| `citation-decay` | "Which of our pages are losing citations in ChatGPT, and what replaced them?" |
| `prompt-tracking` | "Add these 20 prompts with the tag 'pricing' and set the funnel stage of each." |
| `agency-pitch` | "Create a pitch for acme.com in the United Kingdom, run the scan and summarize it for my meeting." |
| `blog-publishing` | "Refresh our CRM guide with this year's prices and publish it when I approve." |
| `landing-pages` | "Build an ROI calculator landing page with our demo form." |
| `signals-briefing` | "Summarize our latest Signals report and turn it into a plan." |
| `keyword-clusters` | "Which topics from our keyword research should we write about next?" |
| `shopping-visibility` | "Which of our products do AI assistants never recommend?" |
| `foundry-css` | "Write custom CSS so our Foundry blog matches our main site." |
| `zerply` | Connection rules and the full list of operations. Claude loads it for any Zerply request. |

In Claude Code, you can also run a skill as a command, for example `/zerply:visibility-report`.

## Requirements

- A Zerply account with at least one workspace. Start at https://zerply.ai.
- A Claude plan that supports plugins, or Claude Code.

## Install

**Claude apps (web, desktop and Cowork).** Add Zerply from the plugin directory. Then open the plugin, connect the Zerply connector, and sign in to Zerply in the browser window that opens.

**Claude Code.** Add this repository as a marketplace and install the plugin:

```bash
claude plugin marketplace add zerply/claude-plugin
claude plugin install zerply@zerply
```

Start a session, run `/mcp`, select `zerply` and sign in to Zerply.

**Check the connection.** Ask Claude: "List my Zerply workspaces." If the answer shows your real domains, the plugin works.

## How the connector works

Claude reads your data through three connector tools. `search` finds Zerply read operations, and `get_schema` shows their parameters. `execute` runs a short Python script that Claude writes. The script runs in a sandbox on Zerply's servers, not on your computer. It can only call Zerply read operations for your account. It has no file system, network or shell access.

Each action that changes data, such as publishing a blog or adding prompts, is its own connector tool. Claude apps can ask you to approve each of these calls.

## Data and privacy

What the plugin sends:

- Claude sends requests to Zerply at `api.zerply.ai` only. A request holds the operation name and its parameters, such as a team ID, a date range, prompt text, or blog and landing page content that you asked Claude to write. Requests through `execute` also hold the script that Claude wrote.
- The plugin sends no data to any other service. It stores nothing on your computer.

What Claude receives:

- The results of the operations that Claude calls. These can include AI visibility metrics, stored AI answers, tracked prompts, citation data, Signals reports, keyword research, catalog data, and your blogs and landing pages. The results become part of your Claude conversation.

Access and control:

- You sign in to Zerply with OAuth. Claude never receives your Zerply password.
- Claude can only reach the teams your Zerply account can open. A viewer role can only read.
- Access tokens expire after 7 days and refresh tokens after 90 days. You can revoke access at any time at https://app.zerply.ai/mcp.
- Some operations change data: publishing, unpublishing and deleting content, and adding, archiving or deleting prompts. The skills tell Claude to ask you first. Claude's own permission prompts also apply.

Zerply's [privacy policy](https://zerply.ai/privacy-policy/) and [terms of service](https://zerply.ai/terms-of-service/) cover all data that Zerply handles.

## Support

- MCP setup guide: https://zerply.ai/docs/mcp/
- Issues: https://github.com/zerply/claude-plugin/issues
- Email: hello@zerply.ai

## License

[MIT](LICENSE)
