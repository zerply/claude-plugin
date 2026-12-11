# Zerply operations

Run read operations inside the connector's `execute` tool with `await call_tool(name, params)`, and use `get_schema` for their exact types. "Write" marks an operation that changes data. Each write is its own connector tool: call it directly, not from `execute`. Dates are `YYYY-MM-DD`.

## Teams and platforms

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_my_teams` | none | Teams the user can open: `team_id`, `domain`, `has_brand_guidelines`, `is_pitch`, `pitch_status`. Call first. |
| `list_available_answer_engines` | none | AI platforms with `id` and `name` (chatgpt, claude, gemini, perplexity, google_ai_overviews, google_ai_mode, copilot). Use `id` as `answer_engine_id`. |

## AI visibility

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_ai_visibility_analytics` | `team_id`, `from_date`, `to_date`, `group_by` (`day`, `week`, `month`), `prompt_id`, `answer_engine_id`, `brand_filter`, `competitor_filter`, `is_competitor`, `funnel_stages` | `data` has one key per brand domain. Each holds one row per period with `mention_rate`, `citation_rate`, `avg_share_of_voice`, `total_mention_count`, `is_competitor`. `brand_perception` has `positive_sentiment_rate` and accuracy counts. `prompt_counts` gives prompts per funnel stage. TOFU only by default. |
| `list_team_prompts` | `team_id`, `status` (`active`, `archived`), `limit`, `offset` | Prompts with `id`, `prompt`, `funnel_stage`, `total_mentions`, `avg_share_of_voice`, `positive_sentiment_rate`, accuracy counts, `volume`, `tags`, `country`, `category`. |
| `get_llm_responses` | `team_id`, `answer_engine_id`, `prompt_id`, `web_search_triggered`, `from_date`, `to_date`, `limit`, `offset` | Stored AI answers. Each has a `citations` list. `is_cited` true means the answer cites the page. Paged. |
| `get_ai_traffic_analytics` | `team_id`, `from_date`, `to_date`, `bot_name`, `category` (`ai_crawler`, `ai_assistant`, `ai_search`), `operator` | AI crawler visits from Cloudflare: `timeseries`, `crawler_breakdown`, `operator_breakdown`, `top_paths`, `referrals`. Needs the Cloudflare integration. |
| `get_ads` | `team_id`, `from_date`, `to_date`, `answer_engine_id`, `prompt_id`, `is_competitor_ads` | Sponsored ads seen in AI answers to tracked prompts, by occurrence count. |
| `get_ad_detail` | `team_id`, `ad_creative_id`, `from_date`, `to_date` | One ad: counts per platform, share of placements, top prompts, matching answers. |

## Citations

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_citation_decay` | `team_id`, `scope` (`all`, `owned`), `answer_engine_id`, `brand_names`, `weeks` (8 to 104), `sort_by`, `sort_dir`, `page`, `per_page` (max 100) | Cited URLs with `weekly_citations`, `rise_days`, `peak_citations`, `half_life_days`, `days_to_half`, `status` (`rising`, `at_peak`, `decaying`, `decayed`, `insufficient_data`). `summary` has `median_half_life_days`, `past_peak_count`, `due_soon_count`. `sort_by` takes `total_citations`, `peak_citations`, `rise_days`, `half_life_days`, `days_to_half`, `first_cited`, `last_cited`. |
| `get_citation_displacement` | `team_id`, `url`, `weeks`, `answer_engine_id` | URLs that gained citations on the same prompts after `url` peaked. |

## Prompts

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `add_team_prompts` (write) | `team_id`, `prompts` (up to 1,000), `country` | Each prompt is a string or `{prompt, tags, category, country, funnel_stage}`. Returns `created_count`, `duplicate_count`, `quota_skipped_count`. |
| `update_team_prompt` (write) | `team_id`, `prompt_id`, `prompt`, `funnel_stage` (`TOFU`, `MOFU`, `BOFU`), `country` | Send only the fields to change. |
| `tag_team_prompts` (write) | `team_id`, `prompt_ids`, `add_tags`, `remove_tags` | Tags match by name, any case. Missing tags are created. |
| `archive_team_prompts` (write) | `team_id`, `prompt_ids` | Stops prompts and frees room under the limit. Keeps history. |
| `restore_team_prompts` (write) | `team_id`, `prompt_ids` | Fails for all if any prompt goes over the limit. |
| `delete_team_prompts` (write) | `team_id`, `prompt_ids` | Deletes prompts and all their answers for good. |

## Agency pitches

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `list_pitches` | none | Open pitches with `pitch_status` and `mention_rate`. `meta.can_create` tells if a new pitch is allowed. |
| `create_pitch` (write) | `domain`, `country` (full English name), `brand_color` | Returns the pitch `id`, which is its `team_id`. Uses the pitch quota. |
| `get_pitch_status` | `team_id` | `preparing`, `suggestions` (`idle`, `running`, `completed`, `failed`), `prompt_count`, `pitch_status` (`draft`, `running`, `ready`, `failed`). |
| `suggest_pitch_prompts` (write) | `team_id` | Writes up to 30 prompts in the background. Replaces all current prompts. |
| `run_pitch` (write) | `team_id` | Starts the one-time scan. Prompts lock after it runs. |

## Blogs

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

## Landing pages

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

## Foundry site

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_website_publishing_settings` | `team_id` | Site name, branding, navigation, paths and search indexing. |

## Signals

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_latest_signal` | `team_id` | Latest completed fortnightly report with body and recommendations. |
| `get_signals` | `team_id`, `page`, `per_page` (max 50) | Report list: period, status, verdict. |
| `get_signal` | `team_id`, `signal_id` | One full report. |

## Keywords

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_keyword_clusters` | `team_id` | Reports with `report_id`, `title`, `seed_keywords`, `location_name`, `total_keywords`, `status`. |
| `get_keyword_cluster_details` | `team_id`, `report_id` | Clusters and keywords of one report. |

## Shopping (e-commerce teams only)

| Operation | Main parameters | Notes |
| --- | --- | --- |
| `get_shopping_visibility_overview` | `team_id`, `from_date`, `to_date`, `answer_engine_id`, `prompt_id` | Mention rate per catalog category with change, brand leaderboard, catalog coverage, merchants AI answers send shoppers to. |
| `list_catalog_categories` | `team_id` | Categories with product counts. |
| `list_catalog_products` | `team_id`, `category_id`, `search`, `availability`, `visibility` (`seen`, `not_seen`), `sort_by`, `sort_order`, `page`, `per_page`, `prompt_id`, dates | Products with AI answer count, mention rate, average position, last seen. |
| `get_catalog_product_insights` | `team_id`, `product_id`, `granularity`, dates | Trend, prompts that show the product, answers with competing products. |
