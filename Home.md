# Filament Atelier

A visual page builder for Laravel, built as a Filament plugin.

A developer defines the sections in code. The client builds pages from them in a full-screen editor and watches the real page update as they type. The public site stays server-rendered Blade, bilingual, and fast.

**Current version: v0.1.X.** MVP, working and installable. The block contract may still change, which is why it's 0.x.

## Pages

- **[Installation](Installation)**: putting Atelier on a Laravel project, step by step
- **[Usage](Usage)**: the editor, the page settings screen, and writing your own blocks
- **[Layouts](Layouts)**: multiple shells, picked per page
- **[SEO](SEO)**: meta, sitemap, redirects, and putting non-Atelier URLs in the sitemap
- **[Agent quickstart](Agent-quickstart)**: a copy-pasteable brief for an AI coding agent to install and verify it
- **[How it works](How-it-works)**: the data model, and why it is shaped this way

## The idea in one paragraph

A page is stored as a JSON tree of typed blocks and rendered by Blade at request time. A block type is one PHP class plus one Blade view; the class returns a Filament schema, which becomes its settings form. The editor arranges and fills blocks, and the preview renders the real page through the public layout and the public stylesheet, so what you see is what ships.

## Requirements

- PHP 8.3+
- Laravel 12 or 13
- Filament 5
- Tailwind 4 on the front end

## Install

```bash
composer require safi/filament-atelier
```

Then follow **[Installation](Installation)**. Two steps there fail quietly if you skip them, so don't skim it.

## What it is not

- Not a tool for creating block types from the browser. Blocks are code. That's deliberate, and it's what stops a client breaking the design.
- Not a theme or a design system. You write the markup.
- Not multi-tenant. One install, one site.
