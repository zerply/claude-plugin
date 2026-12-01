---
name: agency-pitch
description: Run a Zerply agency pitch, a one-time AI visibility scan of a prospect's brand, from start to finish, and turn the results into a pitch summary. Use when an agency user wants to pitch a prospect, scan a prospect's domain, check how AI answers describe a potential client, see open pitches, or prepare for a new business meeting with Zerply data.
---

# Agency pitch

Use the Zerply connector. Run read operations inside its `execute` tool with `await call_tool(name, params)`. Call each operation that changes data as its own connector tool. The `zerply` skill has the full connector rules.

A pitch is a one-day AI visibility scan of a prospect's brand. Each pitch is its own team, so its `id` works as `team_id` in every team operation. Agency owners, admins and managers can create and run pitches. Trial accounts have a pitch limit.

## Check existing pitches

```python
return await call_tool("list_pitches", {})
```

`data` lists open pitches with `pitch_status` and `mention_rate`. `meta.can_create` tells if the agency can add a pitch now. If a pitch for the domain already exists, use it and do not create a second one.

## Run a new pitch

Each step runs in the background on Zerply. Check `get_pitch_status` in a new `execute` call after some time. Do not start a step before the step before it is done. While you wait, tell the user what Zerply is doing.

1. **Confirm the details.** Ask for the prospect's domain and the market country, as a full English name such as `United Kingdom`. The default is `United States`. A brand color in hex is optional. Tell the user that the pitch counts against the agency's pitch quota, and get a yes.
2. **Create the pitch.** Call the `create_pitch` tool with arguments such as `{"domain": "example.com", "country": "United Kingdom"}`. Keep the returned `id`. It is the pitch's `team_id`.
3. **Wait for preparation.** Zerply finds competitors and writes brand guidelines. Call `get_pitch_status` until `preparing` is `false`.
4. **Get prompt ideas.** Call the `suggest_pitch_prompts` tool. Zerply writes up to 30 prompts in a few minutes. These replace all prompts the pitch has now. Call `get_pitch_status` until `suggestions` is `completed`. If it is `failed`, call the `suggest_pitch_prompts` tool again.
5. **Review the prompts (optional).** Read them with `list_team_prompts`. Change them with `add_team_prompts` and `update_team_prompt` if the user asks. The first 30 prompts are free. More prompts use the agency's AI response pool when the pitch runs.
6. **Run the scan.** Confirm with the user, then call the `run_pitch` tool. The pitch needs at least one prompt. A pitch runs once, and its prompts lock after the scan starts. Call `get_pitch_status` until `pitch_status` is `ready` or `failed`. The user also gets an email when the scan finishes.

If the user does not want to wait, stop after any step. Give them the pitch domain, and continue later from `get_pitch_status`.

```python
return await call_tool("get_pitch_status", {"team_id": 456})
```

## Read the results

Set `from_date` to the date in the pitch's `created_at` and `to_date` to today. The default range ends yesterday, so it misses a scan that ran today.

```python
import asyncio
PITCH = 456
DATES = {"from_date": "2026-11-30", "to_date": "2026-12-01"}
vis, prompts = await asyncio.gather(
    call_tool("get_ai_visibility_analytics", {"team_id": PITCH, "group_by": "month", **DATES}),
    call_tool("list_team_prompts", {"team_id": PITCH, "limit": 100}),
)
return {
    "visibility": vis["data"],
    "perception": vis["brand_perception"],
    "prompts": [{k: p[k] for k in ("id", "prompt", "funnel_stage", "total_mentions", "avg_share_of_voice", "positive_sentiment_rate")} for p in prompts["result"]],
}
```

Then read a few answers with `get_llm_responses` (`limit: 5`) for the prompts where competitors win, to quote what AI says. If a Signals report exists for the pitch, read it with `get_latest_signal` in its own `execute` call, because it fails when the plan does not include Signals.

## Write the pitch summary

Write it for a sales meeting. Keep it short and specific:

1. **The headline**: the prospect's mention rate in AI answers against its top competitors, in one sentence.
2. **Competitor table**: mention rate and share of voice for the prospect and each competitor.
3. **Where they are missing**: 3 to 5 buyer questions where competitors appear and the prospect does not.
4. **What AI says about them**: positive sentiment, accuracy problems, and one or two short quotes.
5. **The opportunity**: 3 concrete actions the agency would take, tied to the gaps above.

To convert a pitch to a client or to delete it, the user works in the Zerply app at https://app.zerply.ai.
