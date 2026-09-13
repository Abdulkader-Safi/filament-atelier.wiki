# Filament Atelier

A visual page builder for Laravel, built as a Filament plugin.

A developer defines the sections in code. The client builds pages from them in a full-screen
editor and watches the real page update as they type. The public site stays server-rendered
Blade, multi-language, and fast.

**Current version: v1.0.0.** The public API is named and stable: `Block`, `PageType`,
`AtelierPlugin` and the config keys will not move inside 1.x.

## Start here

| Page | What it covers |
|---|---|
| **[Installation](Installation)** | Getting it onto a project, and the steps that fail silently |
| **[Usage](Usage)** | The editor, page settings, and the day-to-day flow |
| **[Blocks](Blocks)** | Writing your own section types, and the five things that bite |
| **[Page types](Page-types)** | Services, products and anything else with its own sidebar entry and its own fields |
| **[Layouts](Layouts)** | Several shells, picked per page |
| **[Menus](Menus)** 🧪 | Named navigation with drag-and-drop, behind an experimental flag |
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

- A three-pane editor with a live preview that is the real page, drag to reorder sections,
  and a Pages panel for moving between pages without leaving the builder
- Ten blocks: hero, features, logo wall, testimonials, CTA, FAQ, rich text, image, gallery, collection
- Page types: services, products or anything else, each with its own sidebar entry, its own
  custom fields and its own starter sections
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

Header, footer, contact form and raw HTML blocks. Inserting a section anywhere but the end.
A revisions UI. Per-block asset loading and a measured performance budget. Scheduled
publishing. Authoring block types from the panel, which is deliberate rather than pending.

**Experimental: the menu manager.** Named navigation menus, editable from the panel and
rendered on the public site, with drag-and-drop including nesting and un-nesting an item.
It ships off. See **[Menus](Menus)** for how to turn it on and what it does not do yet.
