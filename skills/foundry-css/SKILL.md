---
name: foundry-css
description: Write custom CSS for a Zerply Foundry site, which serves the team's blog, hub and landing pages on its own domain. Uses Foundry's CSS variables and stable data-foundry selectors. Use when the user wants to restyle their Foundry blog or site, match their brand site's fonts and colors, change the header, footer, article or code block styles, or get CSS for Foundry's Custom CSS setting.
---

# Foundry custom CSS

Foundry serves the team's hub, blog and landing pages on the team's domain. Teams paste custom CSS into **Foundry > Control Panel > Branding > Custom CSS** in Zerply. Your job is to write that CSS. The connector cannot save it, so the user pastes it.

Spec for people: https://zerply.ai/docs/foundry-custom-css/

## Before you write

- Ask for the site to match, the brand colors and the fonts, if the user did not give them.
- If the Zerply connector is available, read `get_website_publishing_settings` for the team inside its `execute` tool. It gives the site name, branding, navigation and paths.
- Landing pages are React and Tailwind code with their own styles. To change how one landing page looks, edit its code with the `landing-pages` skill. Custom CSS is for the site frame, the hub and the blog.

## Output rules

- Return only CSS, unless the user asks for an explanation. No JavaScript, HTML or `<link>` tags.
- `@import` and `@font-face` are allowed. `@import` must be the first line.
- Prefer CSS variables on `[data-foundry-tenant]`. Then use `[data-foundry-*]` selectors.
- Never target Tailwind class names such as `px-8`, `text-3xl` or `bg-card`. They can change.
- Avoid `!important`. The reading progress width and the table of contents highlight are set inline at runtime, so they need it.
- After the CSS, tell the user to paste it into Foundry > Control Panel > Branding > Custom CSS and save.

## How Foundry applies it

Custom CSS loads after Foundry's defaults, so a rule with equal specificity wins.

```html
<html data-color-scheme="light|dark">
  <div data-foundry-tenant>
    <header data-foundry-region="header">...</header>
    <main data-foundry-region="main">
      <div data-foundry-page="blog-post">...</div>
    </main>
    <footer data-foundry-region="footer">...</footer>
  </div>
</html>
```

Dark mode overrides: `[data-color-scheme="dark"] [data-foundry-tenant] { ... }`

## Theme variables

Set these on `[data-foundry-tenant]`:

| Variable | Used for |
| --- | --- |
| `--background` | Page surface |
| `--foreground` | Body text |
| `--card`, `--card-foreground` | Cards and the default header |
| `--muted`, `--muted-foreground` | Subtle bands and secondary text |
| `--border`, `--input` | Edges and form borders |
| `--brand-color` | Links and accents |
| `--brand-fill` | Solid buttons with white text |

Foundry tunes `--brand-color` and `--brand-fill` for contrast from the team's brand color. Override them only for a specific hex value.

## Layout variables

| Variable | Default | Used for |
| --- | --- | --- |
| `--foundry-font-sans` | Arial, Helvetica, sans-serif | All text |
| `--foundry-font-mono` | System monospace | Code blocks and inline code |
| `--foundry-header-bg` | `var(--card)` | Sticky header |
| `--foundry-header-border` | `var(--border)` | Header border |
| `--foundry-footer-bg` | `#111827` light, page background dark | Footer surface |
| `--foundry-footer-fg` | `#d1d5db` light, muted text dark | Footer text |
| `--foundry-footer-muted` | `#9ca3af` light, muted text dark | Footer links and copyright |
| `--foundry-footer-heading` | `#ffffff` light, foreground dark | Footer headings |
| `--foundry-footer-border` | `#1f2937` light, border dark | Footer bar |
| `--foundry-footer-logo-filter` | White logo in light, `none` in dark | Footer logo |
| `--foundry-cta-band-bg`, `--foundry-cta-band-fg` | `var(--brand-fill)`, `#ffffff` | CTA band |
| `--foundry-cta-band-button-bg`, `--foundry-cta-band-button-fg` | `#ffffff`, `var(--brand-color)` | CTA band button |
| `--foundry-code-bg`, `--foundry-code-fg`, `--foundry-code-border` | GitHub-like light and dark | Code block surface |
| `--foundry-code-comment`, `-keyword`, `-string`, `-number`, `-function`, `-attr`, `-built-in`, `-tag`, `-literal` | GitHub-like light and dark | Code token colors, all with the `--foundry-code-` prefix |
| `--foundry-inline-code-bg`, `--foundry-inline-code-fg` | Light orange tint | Inline code |
| `--foundry-pros-color`, `--foundry-cons-color` | Green, red | Pros and cons blocks |

In light mode the footer logo turns white so a dark logo shows on the dark footer. Use `--foundry-footer-logo-filter: none` to keep the original logo.

## Pages: `[data-foundry-page]`

| Value | URL |
| --- | --- |
| `hub` | `/{base_path}` |
| `code` | `/{base_path}/{slug}` (landing pages) |
| `blog-index` | `/{base_path}/blog` |
| `blog-all` | `/{base_path}/blog/all` |
| `blog-post` | `/{base_path}/blog/{slug}` |
| `authors` | `/{base_path}/blog/authors` |
| `author` | `/{base_path}/blog/authors/{username}` |

## Header: `[data-foundry-region="header"] [data-foundry-part="..."]`

`inner`, `brand`, `logo`, `site-name`, `nav`, `link`, `cta`, `search`, `search-form`, `menu-button`, `menu`

## Footer: `[data-foundry-region="footer"] [data-foundry-part="..."]`

`inner`, `brand`, `logo`, `site-name`, `description`, `social`, `link-group`, `heading`, `link`, `bar`, `copyright`, `theme`, `credit`

## Hub and blog listings

Sections, `[data-foundry-section="..."]`:

| Value | Where |
| --- | --- |
| `intro` | Hub title and subtitle |
| `latest-articles` | Article grid on the hub and the blog index |
| `pages` | Landing page grid on the hub |
| `empty` | Hub with no content |
| `featured` | Top post on the blog index |
| `category` | A category block on the blog index, with `data-foundry-category="{slug}"` |

Parts: `heading`, `subheading`, `recommended`, `category-pills`, `filters`, `search`, `pagination`, `breadcrumbs`, `profile`

Cards: `[data-foundry-card="blog"]`, `[data-foundry-card="landing"]`, `[data-foundry-card="author"]`

## Blog post: `[data-foundry-page="blog-post"] [data-foundry-part="..."]`

Layout parts: `progress`, `heading`, `byline`, `cover`, `toc`, `body`, `faq`, `faq-item`, `author-card`, `sidebar`, `sidebar-cta`, `related`, `bottom-cta`, `tool-embed`, `preferred-source`

The article is Markdown rendered as HTML inside `[data-foundry-part="body"]`. Inside it:

- Tables are wrapped in `[data-foundry-part="table-wrap"]`.
- Code blocks are `pre[data-foundry-part="code-block"]` with `data-language`. Inline code is `[data-foundry-part="inline-code"]`.
- Callouts are `[data-foundry-part="callout"]` with `callout-title` and `callout-body`.
- Pros and cons are `[data-foundry-part="pros-cons"]` with `pros-cons-column`, `pros-cons-title` and `pros-cons-body`.

CTAs: `[data-foundry-cta="inline"]`, `[data-foundry-cta="sidebar"]` and `[data-foundry-cta="bottom"]`, each with an inner `[data-foundry-part="card"]`.

## Example

```css
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap");

[data-foundry-tenant] {
  --foundry-font-sans: "Inter", sans-serif;
  --foundry-header-bg: #0f172a;
  --foundry-header-border: #1e293b;
}

[data-foundry-region="header"] [data-foundry-part="link"] {
  color: #e2e8f0;
}

[data-foundry-page="blog-post"] [data-foundry-part="body"] {
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.125rem;
}

[data-color-scheme="dark"] [data-foundry-tenant] {
  --foundry-code-bg: #0b1220;
}
```
