## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Project context

- Product name: **Festivals de France**.
- Purpose: help people discover French festivals through useful, accurate and well-structured listings.
- Primary audience: people looking for a festival by date, place, theme or practical need.
- The project is French-first. Write public-facing copy in French unless a route explicitly targets another language.
- Keep the site fast, accessible and server-rendered by default. Add client-side JavaScript only when it provides clear user value.

## Content and SEO

- A festival page must be genuinely useful: clear description, dates (or period), location, category, official link and update status.
- Never invent dates, prices, accessibility details, contacts or editorial claims. Mark missing or unverified data instead.
- Use one unique, descriptive `title`, one meta description and one `h1` per indexable page.
- Build internal links around the taxonomy (festival, category, location and date), not keyword repetition.
- Preserve stable, readable French slugs. Redirect rather than silently replacing published URLs.
- Add structured data only when every required fact is known and maintained.

## Documentation

- Read `docs/` before making a product, content-model or SEO decision.
- Update the relevant document in the same change when a decision, taxonomy or publishing rule evolves.
- Keep documentation short, concrete and in French. Prefer a small edit to a new document when the existing one is sufficient.

## Agent skills

### Issue tracker

Issues and specifications live in GitHub Issues. See `docs/agents/issue-tracker.md`.

### Triage labels

Use the five canonical triage labels. See `docs/agents/triage-labels.md`.

### Domain docs

This is a single-context repository. See `docs/agents/domain.md`.

## Documentation Astro

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
