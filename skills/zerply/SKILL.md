---
name: zerply
description: Work with the user's Zerply workspace through the Zerply connector. Use for any request about Zerply data or Zerply actions, such as brand visibility in ChatGPT, Claude, Gemini, Perplexity, Copilot, Google AI Overviews or AI Mode, mention rate, share of voice, competitors, AI crawler traffic, ads in AI answers, tracked prompts, agency pitches, citation decay, Signals reports, keyword clusters, e-commerce catalog visibility, Foundry blogs and landing pages, or problems with the Zerply connection.
---

# Zerply

Zerply tracks how AI answer engines talk about a brand. It asks each team's tracked prompts on ChatGPT, Claude, Gemini, Perplexity, Copilot, Google AI Overviews and Google AI Mode. It then measures mentions, citations, share of voice, sentiment and accuracy against competitors. Zerply also hosts the team's blog and landing pages on Foundry, its publishing platform.

The Zerply connector gives you the user's live workspace. This skill explains how to call it. The other skills in this plugin explain each workflow.

## How the connector works

The connector reads data through three tools. The 30+ read operations are not separate tools. You run them from a script.

1. `search` finds operations by keyword. Example: `search(query="citation decay")`.
2. `get_schema` gives the parameters of the operations you name. Example: `get_schema(tools=["get_citation_decay"])`.
3. `execute` runs async Python on Zerply's server. Call read operations with `await call_tool(name, params)` and `return` the value you need.

Each operation that changes data is its own connector tool, such as `publish_blog` or `add_team_prompts`. Call it directly with its arguments. `execute` cannot call these operations, and `search` does not list them. The connector marks them as destructive, so the user's app can ask for approval before each call.

`references/operations.md` lists every operation with its main parameters. Read it when you need an operation that you do not know. Use `get_schema` for the exact parameter types of a read operation. A write tool shows its own parameters.

```python
teams = await call_tool("get_my_teams", {})
return teams["result"]
```

### Rules for execute scripts

- Only `call_tool` is in scope. `import json` and `import asyncio` work. The script has no file system, network or shell.
- The sandbox runs a subset of Python. Merge dicts with `{**a, **b}`. The dict union operator fails.
- The script has no clock. `datetime.date.today()` fails. Work out dates from today's date in the conversation and pass them as `YYYY-MM-DD` strings. Leave dates out to get the defaults.
- An operation that returns a list or a string comes back wrapped as `{"result": value}`. An operation that returns an object comes back as that object, often with a `data` key. Read the wrapper before you read the fields.
- An operation error stops the whole script. `try` and `except` do not catch it. Put a call that can fail in its own `execute` call, such as a call with an ID you are not sure of, or a Signals call. Then a failure does not lose the reads before it.
- Run reads that do not depend on each other at the same time with `asyncio.gather`.
- Return only what you need. Answers, blog bodies and landing page files are large. Filter, count and slice in the script before you return.

```python
import asyncio
TEAM = 123
current, previous = await asyncio.gather(
    call_tool("get_ai_visibility_analytics", {"team_id": TEAM, "from_date": "2026-11-23", "to_date": "2026-11-29", "group_by": "week"}),
    call_tool("get_ai_visibility_analytics", {"team_id": TEAM, "from_date": "2026-11-16", "to_date": "2026-11-22", "group_by": "week"}),
)
return {"current": current["data"], "previous": previous["data"]}
```

## Start every session with the team

Almost every operation needs a `team_id`. Never guess it.

1. Call `get_my_teams`. Each team has `team_id`, `domain`, `has_brand_guidelines`, `is_pitch` and `pitch_status`.
2. Agency pitches are teams too. `is_pitch` marks them. Leave them out unless the user asks about a pitch.
3. If the user named a brand or domain, match it to `domain`. If more than one team is left, ask which domain to use. Agencies can have dozens of teams.
4. Use the same team for the rest of the conversation, until the user names another one.

## Read the numbers correctly

- Rates such as `mention_rate`, `citation_rate` and `avg_share_of_voice` are percentages. `12.5` means 12.5%.
- By default, visibility counts only TOFU prompts. These are awareness questions that do not name the brand, so the comparison with competitors is fair. A competitor's numbers also leave out prompts that name that competitor.
- MOFU and BOFU prompts name the brand. For them, `total_mentions` and `avg_share_of_voice` are null. Use `positive_sentiment_rate` and the accuracy counts.
- Describe how AI talks about the brand with two numbers only: positive sentiment and factual accuracy. These are the numbers users see in Zerply. Do not report "stance".
- The default date range is the last 7 days and ends yesterday. Shopping operations default to the last 29 days and end today.
- `group_by` sets the length of each period: `day`, `week` or `month`. It does not split by brand, prompt or platform. Data is always split by brand domain.
- To compare AI platforms, call once for each `answer_engine_id`. Get the IDs from `list_available_answer_engines`. Do not hard-code them.
- With each result, give the team domain, the date range and the filters you used.

## Ask before you change anything

Run read operations freely. Before a write, tell the user what will change and get a clear yes.

- Publish, unpublish and delete operations change the live website or remove data for good. Always confirm, and name the item.
- `update_blog_content` replaces the whole article body. Show the new text or a summary of the changes first.
- Before you change the slug of a live blog or landing page, read its search traffic and ask whether to redirect the old URL.
- Confirm the exact prompt text before you add or change tracked prompts. Prefer archive to delete. Archive keeps the history.
- `create_pitch` and `run_pitch` use the agency's pitch quota. `suggest_pitch_prompts` replaces all prompts of the pitch.
- A team viewer can only read. If a write fails with a viewer error, tell the user that they need an editor role.

## Workflows in this plugin

Load the matching skill for a full workflow:

- `visibility-report`: AI visibility report with competitors, platforms, trends, AI crawler traffic and ads
- `citation-decay`: cited pages that lose citations, what replaced them, and a refresh plan
- `prompt-tracking`: add, import, edit, tag, archive, restore or delete tracked prompts
- `agency-pitch`: run a pitch scan on a prospect and write the pitch summary
- `blog-publishing`: write, edit, publish and unpublish Foundry blogs
- `landing-pages`: build and change Foundry landing pages as React and Tailwind code
- `signals-briefing`: summarize the fortnightly Signals report and plan the work
- `keyword-clusters`: turn keyword cluster reports into a content plan
- `shopping-visibility`: product and category visibility for e-commerce teams
- `foundry-css`: custom CSS for the Foundry site

## When something fails

- `Unauthorized: Session is missing or expired`: the user must sign in again. In Claude Code, they sign in to the `zerply` server again from the list of MCP servers. In Claude apps, they open the Zerply plugin and connect the Zerply connector again. Zerply lists linked apps on the MCP page of the Zerply app.
- `You do not have access to team_id`: call `get_my_teams` again and use an ID from it.
- Empty AI traffic, or `is_connected` false: the team has not connected Cloudflare in Zerply.
- `AI Visibility tracking is required for Signals` or `Signals requires a Starter or higher plan`: the team cannot use Signals. Call Signals operations in their own `execute` call so this error does not stop other reads.
- `get_latest_signal` returns null: the first report is not ready yet.
- Search traffic with `connected` false: the team has not connected Google Search Console.
- Shopping operations fail on teams that are not e-commerce stores.
- Never show OAuth tokens, client secrets or passwords.

