---
name: zerply
description: Work with the user's Zerply workspace through the Zerply connector. Use for any request about Zerply data or Zerply actions, such as brand visibility in ChatGPT, Claude, Gemini, Perplexity, Copilot, Google AI Overviews or AI Mode, mention rate, share of voice, competitors, AI crawler traffic, Google Search Console queries, clicks and rankings, ads in AI answers, tracked prompts, agency pitches, citation decay, Signals reports, keyword clusters, e-commerce catalog visibility, Foundry blogs and landing pages, or problems with the Zerply connection.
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

The Operations section at the end of this skill lists every operation with its main parameters. Use `get_schema` for the exact parameter types of a read operation. A write tool shows its own parameters.

For example, a script that lists the user's teams calls `get_my_teams` and returns its `result`.

### Rules for execute scripts

- Only `call_tool` is in scope. The `json` and `asyncio` modules work. The script has no file system, network or shell.
- The sandbox runs a subset of Python. Merge dicts with `{**a, **b}`. The dict union operator fails.
- The script has no clock, so it cannot read today's date. Work out dates from today's date in the conversation and pass them as `YYYY-MM-DD` strings. Leave dates out to get the defaults.
- An operation that returns a list or a string comes back wrapped as `{"result": value}`. An operation that returns an object comes back as that object, often with a `data` key. Read the wrapper before you read the fields.
- An operation error stops the whole script. `try` and `except` do not catch it. Put a call that can fail in its own `execute` call, such as a call with an ID you are not sure of, or a Signals call. Then a failure does not lose the reads before it.
- Run reads that do not depend on each other at the same time with the `gather` function of `asyncio`.
- Return only what you need. Answers, blog bodies and landing page files are large. Filter, count and slice in the script before you return.

For example, to compare two weeks, one script can call `get_ai_visibility_analytics` twice at the same time, once for each week, and return the `data` of both.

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
- In Search Console data, `ctr` goes from 0 to 1, so `0.035` means 3.5%. A lower `position` is better. Google leaves out rare queries, so pass `dimensions: []` for totals. The newest 2 to 3 days are usually missing.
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

- `Unauthorized: Session is missing or expired`: the user must sign in again. In Claude Code, they sign in to the `zerply` server again from the list of MCP servers. In Claude apps, they open the Zerply plugin and connect the Zerply connector again. The user can see and remove connected apps in the Zerply app.
- `You do not have access to team_id`: call `get_my_teams` again and use an ID from it.
- Empty AI traffic, or `is_connected` false: the team has not connected Cloudflare in Zerply.
- `AI Visibility tracking is required for Signals` or `Signals requires a Starter or higher plan`: the team cannot use Signals. Call Signals operations in their own `execute` call so this error does not stop other reads.
- `get_latest_signal` returns null: the first report is not ready yet.
- Search traffic or `query_search_console` with `connected` false: the team has not connected Google Search Console, or has not picked a property. The user does this in Zerply under Settings → Integrations.
- Shopping operations fail on teams that are not e-commerce stores.
- Never show OAuth tokens, client secrets or passwords.

## Operations

Run read operations inside `execute`. "Write" marks an operation that changes data. Each write is its own connector tool: call it directly, not from `execute`. Dates are `YYYY-MM-DD`.

### Teams and platforms

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_my_teams` | none | Teams the user can open: `team_id`, `domain`, `has_brand_guidelines`, `is_pitch`, `pitch_status`. Call first. |
| `list_available_answer_engines` | none | AI platforms with `id` and `name` (chatgpt, claude, gemini, perplexity, google_ai_overviews, google_ai_mode, copilot). Use `id` as `answer_engine_id`. |

### AI visibility

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_ai_visibility_analytics` | `team_id`, `from_date`, `to_date`, `group_by` (`day`, `week`, `month`), `prompt_id`, `answer_engine_id`, `brand_filter`, `competitor_filter`, `is_competitor`, `funnel_stages` | `data` has one key per brand domain. Each holds one row per period with `mention_rate`, `citation_rate`, `avg_share_of_voice`, `total_mention_count`, `is_competitor`. `brand_perception` has `positive_sentiment_rate` and accuracy counts. `prompt_counts` gives prompts per funnel stage. TOFU only by default. |
| `list_team_prompts` | `team_id`, `status` (`active`, `archived`), `limit`, `offset` | Prompts with `id`, `prompt`, `funnel_stage`, `total_mentions`, `avg_share_of_voice`, `positive_sentiment_rate`, accuracy counts, `volume`, `tags`, `country`, `category`. |
| `get_llm_responses` | `team_id`, `answer_engine_id`, `prompt_id`, `web_search_triggered`, `from_date`, `to_date`, `limit`, `offset` | Stored AI answers. Each has a `citations` list. `is_cited` true means the answer cites the page. Paged. |
| `get_ai_traffic_analytics` | `team_id`, `from_date`, `to_date`, `bot_name`, `category` (`ai_crawler`, `ai_assistant`, `ai_search`), `operator` | AI crawler visits from Cloudflare: `timeseries`, `crawler_breakdown`, `operator_breakdown`, `top_paths`, `referrals`. Needs the Cloudflare integration. |
| `get_ads` | `team_id`, `from_date`, `to_date`, `answer_engine_id`, `prompt_id`, `is_competitor_ads` | Sponsored ads seen in AI answers to tracked prompts, by occurrence count. |
| `get_ad_detail` | `team_id`, `ad_creative_id`, `from_date`, `to_date` | One ad: counts per platform, share of placements, top prompts, matching answers. |

### Google Search Console

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `query_search_console` | `team_id`, `start_date`, `end_date`, `dimensions` (`query`, `page`, `country`, `device`, `date`, `searchAppearance`), `filters` (list of `dimension`, `operator`, `expression`), `search_type`, `row_limit` (max 1000), `start_row` | Clicks, impressions, `ctr` and `position` for the whole connected property. Groups by query by default. Countries are 3-letter codes such as `usa`. `has_more` tells if another page exists. |

### Citations

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_citation_decay` | `team_id`, `scope` (`all`, `owned`), `answer_engine_id`, `brand_names`, `weeks` (8 to 104), `sort_by`, `sort_dir`, `page`, `per_page` (max 100) | Cited URLs with `weekly_citations`, `rise_days`, `peak_citations`, `half_life_days`, `days_to_half`, `status` (`rising`, `at_peak`, `decaying`, `decayed`, `insufficient_data`). `summary` has `median_half_life_days`, `past_peak_count`, `due_soon_count`. `sort_by` takes `total_citations`, `peak_citations`, `rise_days`, `half_life_days`, `days_to_half`, `first_cited`, `last_cited`. |
| `get_citation_displacement` | `team_id`, `url`, `weeks`, `answer_engine_id` | URLs that gained citations on the same prompts after `url` peaked. |

### Prompts

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `add_team_prompts` (write) | `team_id`, `prompts` (up to 1,000), `country` | Each prompt is a string or `{prompt, tags, category, country, funnel_stage}`. Returns `created_count`, `duplicate_count`, `quota_skipped_count`. |
| `update_team_prompt` (write) | `team_id`, `prompt_id`, `prompt`, `funnel_stage` (`TOFU`, `MOFU`, `BOFU`), `country` | Send only the fields to change. |
| `tag_team_prompts` (write) | `team_id`, `prompt_ids`, `add_tags`, `remove_tags` | Tags match by name, any case. Missing tags are created. |
| `archive_team_prompts` (write) | `team_id`, `prompt_ids` | Stops prompts and frees room under the limit. Keeps history. |
| `restore_team_prompts` (write) | `team_id`, `prompt_ids` | Fails for all if any prompt goes over the limit. |
| `delete_team_prompts` (write) | `team_id`, `prompt_ids` | Deletes prompts and all their answers for good. |

### Agency pitches

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `list_pitches` | none | Open pitches with `pitch_status` and `mention_rate`. `can_create` in `meta` tells if a new pitch is allowed. |
| `create_pitch` (write) | `domain`, `country` (full English name), `brand_color` | Returns the pitch `id`, which is its `team_id`. Uses the pitch quota. |
| `get_pitch_status` | `team_id` | `preparing`, `suggestions` (`idle`, `running`, `completed`, `failed`), `prompt_count`, `pitch_status` (`draft`, `running`, `ready`, `failed`). |
| `suggest_pitch_prompts` (write) | `team_id` | Writes up to 30 prompts in the background. Replaces all current prompts. |
| `run_pitch` (write) | `team_id` | Starts the one-time scan. Prompts lock after it runs. |

### Blogs

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_blogs` | `team_id` | Metadata only: title, slug, description, author, status. |
| `get_blog` | `team_id`, `blog_id` | Full article body and metadata. |
| `create_blank_blog` (write) | `team_id`, `visibility` (`private`, `team`) | Starts an unpublished draft. |
| `update_blog_meta` (write) | `team_id`, `blog_id`, `topic`, `slug`, `meta_title`, `meta_description`, `visibility`, `author_id`, `category_id`, `published_at`, `updated_at`, `faqs`, `redirect_old_slug` | `faqs` is a list of `{question, answer}`. A live blog is refreshed. |
| `update_blog_content` (write) | `team_id`, `blog_id`, `blog_content` | Replaces the whole body. Markdown, with images as Markdown images. |
| `update_blog_featured_image` (write) | `team_id`, `blog_id`, `featured_image_url`, `featured_image_alt` | Alt text up to 255 characters. |
| `get_blog_search_traffic` | `team_id`, `blog_id` | Search Console clicks and impressions for the last 90 days. |
| `publish_blog` (write) | `team_id`, `blog_id` | Puts the blog on the public site. |
| `unpublish_blog` (write) | `team_id`, `blog_id` | Takes it off the site and keeps the draft. |
| `delete_blog` (write) | `team_id`, `blog_id` | Permanent. |

### Landing pages

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_landing_page_rules` | none | Rules for React and Tailwind landing pages. Read once before you write a page. |
| `get_landing_pages` | `team_id` | Title, slug and status of each page. |
| `get_landing_page` | `team_id`, `landing_page_id` | Source files of the latest version. |
| `get_foundry_slots` | `team_id` | Lead form and CTA IDs for the LeadForm, Gate and Cta components. |
| `build_landing_page` | `team_id`, `files` | Builds without saving. Returns `ok`, `errors`, `warnings` and desktop and mobile `screenshots`. |
| `save_landing_page` (write) | `team_id`, `files`, `message`, `landing_page_id`, `title` | Saves a new version. Leave `landing_page_id` empty and pass `title` to create a page. The live page does not change. |
| `get_landing_page_versions` | `team_id`, `landing_page_id` | Saved versions, newest first. |
| `restore_landing_page_version` (write) | `team_id`, `landing_page_id`, `version_id` | Makes an older version the latest. The live page does not change. |
| `update_landing_page_meta` (write) | `team_id`, `landing_page_id`, `slug`, `meta_title`, `meta_description`, `og_image_url`, `og_image_alt`, `visibility`, `redirect_old_slug` | A live page is refreshed. |
| `get_landing_page_search_traffic` | `team_id`, `landing_page_id` | Search Console clicks and impressions for the last 90 days. |
| `publish_landing_page` (write) | `team_id`, `landing_page_id` | Puts the latest version live. Only when the user asks. |
| `unpublish_landing_page` (write) | `team_id`, `landing_page_id` | Takes the page off the site. |
| `delete_landing_page` (write) | `team_id`, `landing_page_id` | Permanent. |

### Foundry site

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_website_publishing_settings` | `team_id` | Site name, branding, navigation, paths and search indexing. |

### Signals

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_latest_signal` | `team_id` | Latest completed fortnightly report with body and recommendations. |
| `get_signals` | `team_id`, `page`, `per_page` (max 50) | Report list: period, status, verdict. |
| `get_signal` | `team_id`, `signal_id` | One full report. |

### Keywords

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_keyword_clusters` | `team_id` | Reports with `report_id`, `title`, `seed_keywords`, `location_name`, `total_keywords`, `status`. |
| `get_keyword_cluster_details` | `team_id`, `report_id` | Clusters and keywords of one report. |

### Shopping (e-commerce teams only)

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_shopping_visibility_overview` | `team_id`, `from_date`, `to_date`, `answer_engine_id`, `prompt_id` | Mention rate per catalog category with change, brand leaderboard, catalog coverage, merchants AI answers send shoppers to. |
| `list_catalog_categories` | `team_id` | Categories with product counts. |
| `list_catalog_products` | `team_id`, `category_id`, `search`, `availability`, `visibility` (`seen`, `not_seen`), `sort_by`, `sort_order`, `page`, `per_page`, `prompt_id`, dates | Products with AI answer count, mention rate, average position, last seen. |
| `get_catalog_product_insights` | `team_id`, `product_id`, `granularity`, dates | Trend, prompts that show the product, answers with competing products. |
