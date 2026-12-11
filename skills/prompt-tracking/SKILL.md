---
name: prompt-tracking
description: Manage the prompts that Zerply asks AI answer engines for a team. Add or import prompts with tags, categories, countries and funnel stages, edit prompt text, tag prompts, archive, restore or delete them, write new prompt ideas, and audit the prompt list. Use when the user wants to track new questions in ChatGPT or other AI platforms, import prompts from a CSV, spreadsheet or list, change or tag tracked prompts, free room under the prompt limit, or clean up prompts.
---

# Tracked prompts

Use the Zerply connector. Run read operations inside its `execute` tool with `await call_tool(name, params)`. Call each operation that changes data as its own connector tool. If you do not know the team yet, call `get_my_teams` and confirm the domain with the user. The `zerply` skill has the full connector rules.

A tracked prompt is a question that Zerply asks the AI platforms for a team. Each prompt has a funnel stage:

- **TOFU** (awareness): does not name the brand. Example: "What are the best project management tools for small agencies?" Mention rate and share of voice come from these prompts.
- **MOFU** (consideration): names the brand, often next to competitors. Example: "Is Acme better than Basecamp for agencies?"
- **BOFU** (decision): names the brand with buying intent. Example: "How much does Acme cost per user?"

MOFU and BOFU prompts measure positive sentiment and accuracy, not share of voice.

A team viewer can only read prompts. Confirm the exact prompt text with the user before every write.

## Read the current prompts

```python
TEAM = 123
res = await call_tool("list_team_prompts", {"team_id": TEAM, "limit": 200, "offset": 0})
return [
    {k: p[k] for k in ("id", "prompt", "funnel_stage", "tags", "country", "category", "total_mentions")}
    for p in res["result"]
]
```

Page with `offset` until a page has fewer rows than `limit`. Use `status: "archived"` to list archived prompts.

## Add or import prompts

1. Get the prompts from the user: a list in chat, a pasted table, or a file. For a CSV or spreadsheet, map its columns to `prompt`, `tags`, `category`, `country` and `funnel_stage`. Ask about any column you cannot map.
2. Clean the list. Remove empty rows and exact duplicates. Keep the user's wording. Fix only clear typos, and say which ones you fixed.
3. Show a preview: the number of prompts, the first 10 rows, and the tags, categories, countries and stages used. Ask for a yes.
4. Call the `add_team_prompts` tool with up to 1,000 prompts per call.

Each item is a plain string or an object. Example arguments:

```json
{
  "team_id": 123,
  "prompts": [
    "best crm for small law firms",
    {"prompt": "Is Acme CRM good for law firms?", "tags": ["legal"], "funnel_stage": "MOFU"},
    {"prompt": "best bedsheets for hot sleepers", "country": "United Kingdom"}
  ]
}
```

- `tags`: tag names. Zerply creates the tags the team does not have.
- `category`: a category path. List the levels from broad to narrow, such as Home, then Bedding, then Bedsheets, and put a greater-than sign with a space on each side between two levels. Zerply creates missing categories and adds the last part as a tag. Store teams use categories for product prompts.
- `country`: a full English country name, such as `United Kingdom`. The top-level `country` applies to items that do not set their own. Leave both out to use the team's country.
- `funnel_stage`: `TOFU`, `MOFU` or `BOFU`. Leave it out and Zerply sets it.

5. Report `created_count`, `duplicate_count` and `quota_skipped_count`. Zerply skips a prompt the team already tracks in the same country, and prompts over the prompt limit. Tell the user which prompts were skipped and why. To make room, offer to archive old prompts.

## Write new prompt ideas

When the user asks for prompt ideas:

- Write questions the way a buyer types them into ChatGPT. Use full questions and plain words.
- Keep TOFU prompts free of the brand name and of competitor names.
- Cover the main use cases, audiences and buying criteria. Avoid ten versions of one question.
- Read the current prompts first, so you do not suggest duplicates.
- Show the list with a suggested stage and tags, and add only the prompts the user approves.

## Change prompts

- **Text, stage or country**: `update_team_prompt` with `team_id`, `prompt_id` and only the fields to change. When the text changes, Zerply sets the stage again, unless someone set it by hand before.
- **Tags**: `tag_team_prompts` with `prompt_ids` (up to 1,000), `add_tags` and `remove_tags`. Tags match by name and case does not matter. Removing a tag from a prompt keeps the tag on the team.

Find each `prompt_id` with `list_team_prompts`. Match the user's words to the prompt text, and confirm the match if more than one prompt fits.

## Archive, restore or delete

- **Archive** (`archive_team_prompts`): the prompt stops running and leaves the metrics. Its history stays, and it frees room under the prompt limit. Prefer this.
- **Restore** (`restore_team_prompts`): the prompt runs again and counts toward the limit. If the prompts do not all fit, nothing is restored. The error marks the prompts over the limit.
- **Delete** (`delete_team_prompts`): removes the prompts and all their AI answers for good. Use it only when the user asks to delete. List the exact prompts first and get a clear yes.

If one prompt ID is not found, the whole call changes nothing. Check the IDs with `list_team_prompts` first.

## Audit the prompt list

When the user asks to clean up or improve the prompts, read all active prompts and report:

- Near-duplicates that ask the same question
- TOFU prompts that name the brand, or MOFU and BOFU prompts that do not
- Prompts with a low `volume` level, where demand is small
- Topics with no prompts at all, compared with the team's product and the competitors

Suggest changes as a list. Make each change only after the user approves it.
