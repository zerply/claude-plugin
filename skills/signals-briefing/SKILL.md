---
name: signals-briefing
description: Read and act on Zerply Signals, the fortnightly AI visibility briefings with a verdict and prioritized recommendations. Summarize the latest report, compare it with earlier reports, track which recommendations are still open, and turn them into a work plan. Use when the user asks for their latest Signals report, fortnightly briefing or AEO report, what changed since the last report, or what to work on next for AI visibility.
---

# Signals briefing

Use the Zerply connector. Run read operations inside its `execute` tool with `await call_tool(name, params)`. Call each operation that changes data as its own connector tool. If you do not know the team yet, call `get_my_teams` and confirm the domain with the user. The `zerply` skill has the full connector rules.

Signals is a report that Zerply writes every two weeks for each team. It has a verdict, the wins since the last report, the gaps, how AI describes the brand, off-page findings, and prioritized recommendations.

## Get the report

Call Signals operations in their own `execute` call. They fail on teams without Signals, and a failure stops the whole script.

```python
TEAM = 123
return await call_tool("get_latest_signal", {"team_id": TEAM})
```

- `null` means the team has no completed report yet.
- `AI Visibility tracking is required for Signals` or `Signals requires a Starter or higher plan` means the team cannot use Signals. Tell the user, and offer the `visibility-report` skill instead.

The report has `period_from`, `period_to`, `verdict_headline`, `verdict_sub`, a `body` and `recommendations`. The `body` can hold `verdict`, `wins_since_last`, `gaps`, `perception`, `offpage`, `still_open` and `recommendations`. Each recommendation has `title`, `priority`, `rationale`, `suggested_actions`, `evidence_refs` and `status`.

For earlier reports, call `get_signals` (metadata, paged) and then `get_signal` with a `signal_id`.

## Summarize it

Keep the summary shorter than the report. Use this order:

1. **Verdict**: the headline and the period, in one or two sentences.
2. **What improved**: the wins since the last report.
3. **What needs work**: the gaps and any accuracy or sentiment problems.
4. **Recommendations**: the high-priority items first. For each, give the title, why it matters in one sentence, and the first action.
5. **Still open**: recommendations from earlier reports that are not done.

Quote numbers as the report gives them. Do not add numbers that the report does not have. If the user wants more detail on a point, get it from the matching operation, for example `get_citation_decay` for a page that loses citations.

## Compare with the last report

When the user asks what changed, read the two latest reports with `get_signals` and `get_signal`. Compare the verdicts, the gaps that closed, the new gaps, and the recommendations whose `status` changed.

## Turn it into a plan

Offer to turn the recommendations into work. Match each one to a workflow in this plugin:

- Content to write or refresh: `blog-publishing` or `landing-pages`
- Pages that lose citations: `citation-decay`
- Topics or questions to track: `prompt-tracking`
- Keyword and topic gaps: `keyword-clusters`

Give the plan as a numbered list with an owner-ready first step for each item. Make changes in Zerply only after the user approves each one.
