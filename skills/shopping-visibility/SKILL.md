---
name: shopping-visibility
description: Analyze how AI shopping answers show an e-commerce brand's products with Zerply. Covers mention rate per catalog category, the brand leaderboard, catalog coverage, the merchants AI sends shoppers to, products that AI never recommends, and the detail for one product. Use when a store or e-commerce user asks which products ChatGPT or other AI assistants recommend, which categories they win or lose, which products are invisible in AI answers, or where AI sends shoppers to buy.
---

# Shopping visibility

Use the Zerply connector. Run read operations inside its `execute` tool with `await call_tool(name, params)`. Call each operation that changes data as its own connector tool. If you do not know the team yet, call `get_my_teams` and confirm the domain with the user. The `zerply` skill has the full connector rules.

These operations work only for teams that Zerply marks as e-commerce stores with a synced catalog, for example from Shopify. If they fail for a team, tell the user that the team is not set up as a store, and use the `visibility-report` skill instead.

Shopping operations default to the last 29 days and end today. Mention rates count the awareness prompts of each category, which do not name the brand.

## 1. Overview

Call `get_shopping_visibility_overview` with `team_id` in its own `execute` call first. It fails on teams that are not stores.

It gives, for each product category, the brand's mention rate with the change against the previous period, and a leaderboard of tracked brands. It also gives catalog coverage, which is how many catalog products AI answers showed, and the merchants AI answers send shoppers to.

## 2. Products

In one `execute` script, run these reads together with `asyncio`:

- `list_catalog_categories`
- `list_catalog_products` with `sort_by` set to `ai_answers`, `sort_order` set to `desc` and `per_page` set to 20, for the products AI answers show most
- `list_catalog_products` with `visibility` set to `not_seen`, `availability` set to `in_stock` and `per_page` set to 50, for in-stock products that AI never shows

To narrow the results:

- Add `category_id` from `list_catalog_categories` to look at one category.
- Use `search` to find a product by title.
- Results are paged with `page` and `per_page` (up to 100).

For one product, call `get_catalog_product_insights` with `product_id`. It gives the mention rate and average position with their change, a trend, the prompts that show the product, and the AI answers it appeared in next to competing products.

## 3. Report

1. **Headline**: catalog coverage and the overall picture for the period.
2. **Categories**: a table of each category with the brand's mention rate, the change and the brand's rank on the leaderboard. Name the categories where the brand wins and where it loses.
3. **Products AI recommends**: the top products by AI answers, with mention rate and average position.
4. **Products AI never shows**: in-stock products with no AI answers, grouped by category. These are the biggest openings.
5. **Where shoppers are sent**: the merchants AI answers link to. Say whether the brand's own store is among them.
6. **Next steps**: concrete actions, such as better product titles and descriptions, buying guides for weak categories (`blog-publishing` skill), or prompts for categories with no tracking (`prompt-tracking` skill).

For overall mention rate and sentiment across all prompts, use the `visibility-report` skill.
