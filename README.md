# Grace Glove — VU Glove Builder Guide

Client offboarding documentation for Grace Glove. It covers the VU glove builder
as installed across all the stores, not one store. Built to the same pattern as
[oc-ramps-guide](https://github.com/NINE15Team/oc-ramps-guide).

Everything is in one file, `index.html` (styles and scripts included), so the docs
are easy to update and publish.

## Publishing

Push to `main` and let GitHub Pages rebuild. Settings → Pages → deploy from `main`, root.

## Password

The guide is behind a simple password gate. To change the password, open the
page, run `cyrb53('new password')` in the browser console, and put the result in
`PASSWORD_HASH` in `index.html`. The gate is intentionally light and meant to
prevent casual browsing.

The password itself is shared with the client directly, not stored in this repo.

> The gate is intentionally light — it keeps the guide out of casual view and
> out of search engines, but the content is in the HTML source. Never put
> credentials, API keys, tokens or webhook URLs in this file.

The unlock is remembered under the localStorage key `gg-docs-unlocked`.
This key is deliberately different from the OC Ramps guide's `oc-docs-unlocked`,
because both sites share the `nine15team.github.io` origin and would otherwise
unlock each other.

## Adding a page

Copy an `<article class="doc">` block, give it a unique `id` (letters, digits and
hyphens only) and a `data-group`. The sidebar, search index, "On this page" rail
and prev/next pager are all built from those article blocks at runtime — there is
nothing else to update.

Groups currently in use, in sidebar order:

1. `Start here`
2. `Glove builder`
3. `Stores`

## Content conventions

| Markup | Use |
|---|---|
| `<p class="lede">` | One-paragraph intro under the `<h1>` |
| `<ol class="steps">` | Numbered click-by-click instructions |
| `<span class="ui">` | A Shopify Admin path or button, e.g. `Online Store → Themes` |
| `<div class="callout">` | A note; add `tip` or `warn` for the other two styles |
| `<div class="cards">` | Grid of links to other pages |
| `<div class="table-wrap"><table>` | Any table (gives it a border and horizontal scroll) |
| `<code>` | File names, handles, IDs, URLs |

## Brand

Leather tan `#9f8561` / `#d1ba98` accents, Oswald headings, Montserrat body.

## Source of the facts

Written 4 December 2026 from:

- the live theme files of every store on the Nine15 dev dashboard (read-only)
- the `VU Customizer` section schema for the builder settings
- the ClickUp **Grace Glove** folder for open items

Keep the guide generic: anything true for only one store belongs in its row on
the "Store by store" page.

Items that could not be confirmed are marked *Confirm* in the guide.
