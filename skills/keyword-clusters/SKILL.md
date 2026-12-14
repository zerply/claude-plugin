---
name: keyword-clusters
description: Turn Zerply keyword cluster reports into a content plan. Read the clusters, rank them by search volume and difficulty, group them by topic and search intent, match them to existing blogs and landing pages, and find content gaps. Use when the user asks about their keyword research, keyword clusters, topic clusters, which articles or pages to write next, or how to cover a topic for SEO and AI search.
---

# Keyword clusters

Use the Zerply connector. Run read operations inside its `execute` tool with `await call_tool(name, params)`. Call each operation that changes data as its own connector tool. If you do not know the team yet, call `get_my_teams` and confirm the domain with the user. The `zerply` skill has the full connector rules.

## 1. Pick a report

Call `get_keyword_clusters` with `team_id` inside `execute`, and return its `result` list.

Each report has `report_id`, `title`, `seed_keywords`, `location_name`, `total_keywords`, `status` and `created_at`. Use a report whose `status` is `completed`. If the user did not name one, use the newest and say which one you used. If there are no reports, tell the user to run keyword research in Zerply first.

## 2. Read the clusters and match them to content

In one `execute` script, run these reads together with `asyncio`: `get_keyword_cluster_details` with `team_id` and `report_id`, `get_blogs`, and `get_landing_pages`.

Sort the clusters by `total_search_volume`, highest first, and keep the top 40. For each cluster, return `cluster_name`, `cluster_type`, `keyword_count`, `total_search_volume`, `avg_difficulty` and its first 8 `keywords`. Also return the report's `title`, `seed_keywords`, `location_name` and `total_keywords`, and the title and slug of each blog and landing page.

Each cluster has `cluster_name`, `cluster_type`, `keyword_count`, `total_search_volume`, `avg_difficulty` and its `keywords`. Each keyword has `keyword`, `search_volume`, `difficulty`, `cpc`, `competition` and `main_intent`. Return only the top clusters and a few keywords from each. A report can hold thousands of keywords.

## 3. Build the plan

1. **Group by intent**: use `main_intent` of the keywords, such as informational, commercial or transactional. Informational clusters suit guides. Commercial clusters suit comparisons and best-of pages. Transactional clusters suit landing pages.
2. **Rank**: high volume and low difficulty first. Say what volume and difficulty mean for each pick.
3. **Match existing content**: mark each cluster as covered, partly covered or a gap. Match on titles and slugs of the blogs and landing pages.
4. **Recommend**: for each gap, give the content type (blog or landing page), a working title, the primary keyword, 3 to 5 supporting keywords and the questions to answer.

Present the plan as a table, then the top 5 picks with a short reason for each.

## 4. Next steps

Offer the follow-up work, and do each step only after the user agrees:

- Write the top pick with the `blog-publishing` skill, or build a landing page with the `landing-pages` skill.
- Track the main questions of each cluster as prompts with the `prompt-tracking` skill, so the team can see whether AI answers start to mention the brand.
