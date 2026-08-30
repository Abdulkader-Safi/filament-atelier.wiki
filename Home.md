# Filament Atelier

A visual page builder for Laravel, built as a Filament plugin.

A developer defines the sections in code. The client builds pages from them in a full-screen
editor and watches the real page update as they type. The public site stays server-rendered
Blade, multi-language, and fast.

**Current version: v0.3.2.** Working and installable. The block contract may still change,
which is why it is 0.x.

## Start here

| Page | What it covers |
|---|---|
| **[Installation](Installation)** | Getting it onto a project, and the steps that fail silently |
| **[Usage](Usage)** | The editor, page settings, and the day-to-day flow |
| **[Blocks](Blocks)** | Writing your own section types, and the five things that bite |
| **[Layouts](Layouts)** | Several shells, picked per page |
| **[Design tokens](Design-tokens)** | Colour and type, spacing too, shared by the editor and the site |
| **[Multi-language and RTL](Multi-language-and-RTL)** | Any number of locales in one tree, and mirroring properly |
| **[Publishing](Publishing)** | Drafts, publishing, preview links and revisions |
| **[SEO](SEO)** | Meta and the sitemap. Redirects too, plus URLs Atelier does not own |
| **[Structured data](Structured-data)** | The JSON-LD graph, page types and FAQ, plus your own routes |
| **[Configuration](Configuration)** | Every key in `config/atelier.php` |
| **[Troubleshooting](Troubleshooting)** | Everything that fails quietly, and why |
| **[How it works](How-it-works)** | The data model, and the reasoning behind it |
| **[Agent quickstart](Agent-quickstart)** | A copy-pasteable brief for an AI coding agent |

## The idea in one paragraph

A page is stored as a JSON tree of typed blocks and rendered by Blade at request time. A
block type is one PHP class plus one Blade view; the class returns a Filament schema, which
becomes its settings form. The editor arranges and fills blocks, and the preview renders the
real page through the public layout and the public stylesheet, so what you see is what
ships.

## Requirements

- PHP 8.3 or newer
- Laravel 12 or 13
- Filament 5
- Tailwind 4 on the front end

## Install

```bash
composer require safi/filament-atelier
```

Then follow **[Installation](Installation)**. Three steps there fail quietly if you skip
them, so do not skim it.

## What ships today

- A three-pane editor with a live preview that is the real page
- Nine blocks: hero, features, logo wall, testimonials, CTA, FAQ, rich text, image, gallery
- Shared background and spacing controls a block opts into
- Design tokens read by both the editor and the front end
- Multiple layouts, picked per page
- Any number of locales on every page, LTR or RTL, with `dir`, hreflang and a per-locale font stack
- Draft and published as separate columns, revision snapshots, signed preview links
- Per-locale SEO fields, a sitemap, `robots.txt`, per-page noindex, and 301s on slug changes
- JSON-LD on every page, generated from blocks or typed per page

## What it is not

- **Not a tool for creating block types from the browser.** Blocks are code. That is
  deliberate, and it is what stops a client breaking the design.
- **Not a theme or a design system.** You write the markup.
- **Not multi-tenant.** One install, one site.

## Not built yet

Header, footer, contact form and raw HTML blocks. Drag to reorder, and inserting a
section anywhere but the end. A revisions UI. Per-block asset loading and a measured
performance budget. Scheduled publishing.

**Coming soon: a menu manager.** Named navigation menus (primary, footer, sidebar, as many as
you register), editable from the panel and rendered on the public site. On a branch, not in
a release, and now behind its own flag too: off by default, `config('atelier.experimental')`
or `AtelierPlugin::make()->experimental(['menus' => true])` turns it on, and turning it off
pulls the Menus page's route out of the panel entirely, not just its sidebar link. As of
30 Aug 2026: locations live in `config('atelier.menus')` next to `locales`;
the editor is a compact list, drag to reorder including dragging a top-level item into
another one's children or back out, smoothed after the browser's native drag API made
dragging feel laggy; editing opens a themed modal, not an inline form; hide an
item without deleting it, the same eye toggle the page editor already has for blocks, hiding
a parent hides its children too; add a custom link or pick an existing page (its title and
URL copied in, not retyped, and safe if that page is later deleted); a URL is per-locale
now, `/home` and
`/ar/home`, not one URL shared across languages. On the front end, call
`Menu::treeFor('primary')` from a normal view in your own app, the way
`example/resources/views/partials/nav.blade.php` does, RTL-safe, current page marked. See
**[Configuration](Configuration#menus)**. What's left is a header or footer block that
calls it, instead of a developer wiring their own
layout by hand.
