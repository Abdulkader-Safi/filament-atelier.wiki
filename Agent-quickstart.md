# Agent quickstart

A brief for an AI coding agent asked to install Atelier on a project and verify it works. Written to be pasted into a fresh session.

If you are that agent: **read this whole page before running anything.** Two steps fail silently, and you will waste time debugging a symptom whose cause is three steps back.

---

## The brief

> Install `safi/filament-atelier` into this Laravel app and verify it works end to end. The wiki page "Agent quickstart" at https://github.com/Abdulkader-Safi/filament-atelier/wiki/Agent-quickstart has the steps and the traps. Report what you verified, and anything you had to work around.

---

## What this package is

A page builder for Laravel, shipped as a Filament plugin.

- A page is a JSON tree of typed blocks, stored in `atelier_pages`.
- A block type is one PHP class plus one Blade view. The class returns a Filament schema, which becomes its settings form.
- Blocks render through Blade at request time. The public site is server-rendered.
- Editing writes `draft_content`. Publishing copies it to `published_content`. The public route reads published only.
- Multi-language: translatable fields hold a per-locale map inside the same tree. One locale is fine; the count is config.

## Prerequisites

Check these before installing. If any is missing, say so rather than working around it.

- PHP 8.3+
- Laravel 12 or 13
- Filament 5 installed with a panel. If there's no panel, `composer require filament/filament:"^5.0"` then `php artisan filament:install --panels` creates one
- Tailwind 4 with Vite. Without it, blocks render unstyled and step 4 below has nothing to do
- A database that's migrated and reachable

## Install

Published on Packagist, so this is all it takes:

```bash
composer require safi/filament-atelier
php artisan vendor:publish --tag=filament-atelier-config
php artisan vendor:publish --tag=filament-atelier-migrations
php artisan migrate
php artisan storage:link
```

Register in the panel provider. Find it rather than assuming the name:

```bash
grep -rl 'extends PanelProvider' app/Providers
```

```php
use Safi\Atelier\AtelierPlugin;
use Safi\Atelier\Blocks\DefaultBlocks;

->plugins([
    AtelierPlugin::make()->blocks(DefaultBlocks::all()),
])
```

Add to `resources/css/app.css`, then rebuild. `npm run build` is enough; Vite does not need to be running for any of the steps above.

```css
@source '../../vendor/safi/filament-atelier/resources/views/**/*.blade.php';
```

Remove the welcome route from `routes/web.php` if the CMS should own `/`.

If the site has a kind of page with its own fields, such as services or products, add a
page type. One class, and it gets its own sidebar entry:

```php
AtelierPlugin::make()
    ->blocks(DefaultBlocks::all())
    ->pageTypes([\App\PageTypes\ServiceType::class]),
```

The class extends `Safi\Atelier\PageTypes\BasePageType` and needs `type()` and `label()`;
`fields()` returns a plain Filament schema for its custom properties, read back with
`$page->data('key', $locale)`. Full contract on [Page types](Page-types). Do not reach for
a second model and a second table: a typed page is a row in `atelier_pages` and inherits
publishing, revisions, redirects and the sitemap.

Seed something to look at:

```bash
php artisan tinker --execute='(new Safi\Atelier\Database\Seeders\AtelierDemoSeeder)->run();'
```

If the app has no `User` that can reach the panel, Filament denies access outside a `local` environment unless the model implements `FilamentUser`. See trap 5.

## The traps, in the order they'll catch you

**1. The Tailwind `@source` line.** Skip it and every block renders unstyled. There is no error, in the console, the log, or anywhere. If blocks look like unstyled HTML, this is why. Verify by grepping the built CSS for a class only the package uses:

```bash
grep -c 'text-pretty' public/build/assets/app-*.css
```

**2. `storage:link`.** Skip it and every uploaded image is broken, again with no error. Check `public/storage` is a symlink.

**3. A stale `public/hot`.** If Vite was started and killed, `public/hot` survives and `@vite` points the page at a dev server that isn't running, so the preview loads unstyled. Delete `public/hot` or start Vite.

**4. Signed preview URLs and hostnames.** The preview uses relative signatures, so browsing `127.0.0.1` while `APP_URL` says `localhost` is fine. If you see a 403 on `/atelier/preview/...`, it's not this; check the signature is intact.

**5. Panel access in non-local environments.** Filament denies panel access outside `local` unless your `User` implements `FilamentUser`. In a testing environment you get a 403 that looks like a routing problem. If that's what you're seeing:

```php
use Filament\Models\Contracts\FilamentUser;
use Filament\Panel;

class User extends Authenticatable implements FilamentUser
{
    public function canAccessPanel(Panel $panel): bool
    {
        return true;   // gate this properly on a real project
    }
}
```

## Verify it, in this order

Each step depends on the one before, so stop at the first failure rather than pressing on.

```bash
# 1. Routes exist
php artisan route:list | grep -E 'atelier|pages'
```

Expect the preview route, the editor page, the Pages resource and the public page routes.

```bash
# 2. The public page renders, server-side
curl -s http://localhost:8000/ | grep -c 'data-atelier-block'
```

Expect the number of sections, not 0. If it's 0, either no page is published or the welcome route is still winning.

```bash
# 3. Content is in the initial HTML, with no JavaScript
curl -s http://localhost:8000/ | grep -oE '<h1[^>]*>[^<]*'
```

The heading must be in the source, not injected later. This is the whole SEO argument.

```bash
# 4. A draft does not leak
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8000/contact
```

Expect 404. The demo seeder leaves Contact as a draft on purpose.

```bash
# 5. The other locale, with RTL and hreflang
curl -s http://localhost:8000/ar/home | grep -oE '<html[^>]*|hreflang="[a-z]+"'
```

Expect `dir="rtl"`, `lang="ar"`, and hreflang for both locales.

```bash
# 6. SEO tags
curl -s http://localhost:8000/ | grep -oE '<title>[^<]*|<link rel="canonical"[^>]*|og:title[^>]*'
```

**7. The editor, in a browser.** Log into `/admin`, open **Pages**, click a page, then **Edit page content**. Check that:
- The builder is full screen with no Filament sidebar
- The preview shows the real page, styled
- Typing in a field updates the preview within about a second, without saving
- The width switcher changes the iframe width
- Adding, hiding, duplicating and reordering a section all work

**8. Image upload.** Add an Image block, upload a file, and confirm it appears in the preview. Then check it actually landed:

```bash
ls -la storage/app/public/atelier/
```

An empty folder with a field that said "upload complete" means the upload never dehydrated. That was a real bug, fixed in v0.1.0.

## Writing a block, to prove extensibility

The full contract, the shared controls and the five common mistakes are on
**[Blocks](Blocks)**. The minimum to prove the loop works:

The strongest check is that you can add a block without touching the package. One class in `app/Blocks`, one view in `resources/views/blocks`, register the class. See **[Usage](Usage)** for a complete example.

Two things to get right: every field needs `->live(debounce: 400)` or the preview won't update as you type, and images use `Media::upload()` in the schema and `Media::url()` in the view.

Then confirm nothing inside `vendor/safi/filament-atelier` was edited:

```bash
git status vendor/ 2>/dev/null; grep -r 'YourBlock' vendor/safi/ | wc -l   # expect 0
```

## What to report back

- Which of the eight verification steps passed
- Anything you worked around, and why
- Whether the preview felt live while typing, which is the one thing a command can't tell you

## Where things live once installed

| Path | What |
|---|---|
| `config/atelier.php` | Locales, layout, preview debounce and widths, media disk |
| `database/migrations/*_create_atelier_tables.php` | `atelier_pages`, `atelier_page_slugs` |
| `/admin/pages` | Page list and settings |
| `/admin/atelier/{id}` | The builder |
| `/atelier/preview/{page}/{locale}` | Signed preview, always noindex |
| `/{slug}` and `/{locale}/{slug}` | Public pages |

## Known limits

Accurate for v0.2.0. The [changelog](https://github.com/Abdulkader-Safi/filament-atelier/blob/main/CHANGELOG.md)
is the running record.

- **Block types are code only.** Creating them from the panel is not built, and is v2.
- **Reordering is arrow buttons, not drag,** and new sections are added at the end.
- **No `Review` schema.** The testimonials block could produce it and deliberately does not:
  Google ignores reviews a business publishes about itself.
- **No revisions UI.** Snapshots are written on every publish and `restoreRevision()` works
  from code, but there is no screen for browsing them.
- **No header, footer, contact form or raw HTML block** in the shipped set.
- **Translations share the section order with the default locale.** One tree, translated text, by design.
- **Two people editing one page overwrite each other.** The builder autosaves with no
  conflict detection.
- **Not multi-tenant.** One install, one site.

## If something looks wrong

Almost every failure mode here is silent. **[Troubleshooting](Troubleshooting)** lists them
in the order they catch people, starting with unstyled blocks (the Tailwind `@source` line)
and broken images (`storage:link`).
