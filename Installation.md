# Installation

Atelier needs PHP 8.3+, Laravel 12 or 13, Filament 5, and Tailwind 4 on the front end.

Two of these steps fail **silently**. They're marked.

## 1. Install the package

```bash
composer require safi/filament-atelier
```

Until it's on Packagist, add the repository first:

```json
"repositories": [
    { "type": "vcs", "url": "https://github.com/Abdulkader-Safi/filament-atelier" }
]
```

then `composer require safi/filament-atelier:^0.1` (or `dev-main` to track the branch).

## 2. Publish and migrate

```bash
php artisan vendor:publish --tag=filament-atelier-config
php artisan vendor:publish --tag=filament-atelier-migrations
php artisan migrate
php artisan storage:link
```

⚠️ **`storage:link` is not optional.** Uploaded images go to the `public` disk. Without the symlink, every image in the builder and on the live site is a broken image, with no error anywhere to tell you why.

## 3. Register the plugin

In your panel provider, usually `app/Providers/Filament/AdminPanelProvider.php`:

```php
use Safi\Atelier\AtelierPlugin;
use Safi\Atelier\Blocks\DefaultBlocks;

->plugins([
    AtelierPlugin::make()
        ->blocks(DefaultBlocks::all()),
])
```

`DefaultBlocks::all()` is the set Atelier ships: hero, features, rich text, image, gallery, logo wall, testimonials, FAQ, call to action. Pass your own array to cherry-pick, and add your own classes alongside them.

## 4. Point Tailwind at the block views

⚠️ **Required, and it fails silently.** Skip it and every block renders unstyled, with no error in the console, the log, or anywhere else. Tailwind scans source files, and it has no idea your vendor directory exists.

In `resources/css/app.css`:

```css
@source '../../vendor/safi/filament-atelier/resources/views/**/*.blade.php';
```

Then:

```bash
npm run build
```

If you write your own blocks, their views live in your app and Tailwind already scans those.

## 5. Decide what owns `/`

Atelier registers a catch-all for `/{slug}` and `/{locale}/{slug}`. Your app's own routes are matched first, so nothing you already have breaks.

A fresh Laravel app has a welcome route on `/`. Remove it from `routes/web.php` if you want the CMS to own the home page, or the welcome screen keeps winning.

## 6. Configure locales

`config/atelier.php`:

```php
'locales' => [
    'en' => ['label' => 'English', 'dir' => 'ltr'],
    'ar' => ['label' => 'العربية', 'dir' => 'rtl'],
],
```

The **first** locale is the default and lives at `/{slug}`. Every other locale lives at `/{locale}/{slug}`.

**Decide this before you create pages.** Changing it later means migrating the per-locale maps inside every block tree on every page. If the site is English-only, delete the Arabic line now.

## 7. Optional: demo content

```bash
php artisan tinker --execute='(new Safi\Atelier\Database\Seeders\AtelierDemoSeeder)->run();'
```

Creates Home, About and a draft Contact in both languages, so you can see the thing working before you write anything. Delete them once you have real pages.

## Verify it worked

```bash
php artisan route:list | grep atelier
```

You should see the preview route, the editor page and the public page routes.

Then log into `/admin`, open **Pages**, and click a page. You should land on its settings, with an **Edit page content** button that opens the builder full screen.

If the builder loads but the preview iframe is blank or unstyled, check step 4, and check whether a stale `public/hot` file is pointing Vite at a dev server that isn't running.

## Configuration reference

`config/atelier.php`:

| Key | What it does |
|---|---|
| `locales` | Which languages exist. First one is the default and has no URL prefix. |
| `layout` | The Blade layout wrapping rendered blocks. Both the preview and the public page use it. |
| `preview.debounce` | Milliseconds after typing stops before the preview refreshes. |
| `preview.widths` | Pixel widths for the desktop, tablet and mobile switcher. |
| `preview.link_expiry_minutes` | How long a shareable preview link stays valid. |
| `media.disk` | Disk for uploads. Must be public. |
| `media.directory` | Folder within that disk. |
| `revisions.keep` | Snapshots kept per page. |

## Known limits in v0.1.0

- **Reordering is arrow buttons, not drag.**
- **Block types are code only.** Creating them from the panel is not built.
- **Arabic shares the section order with English.** One tree, translated text. Deliberate.
- **No revisions UI.** Publishing overwrites the published copy.
- **No sitemap and no JSON-LD.** Meta, canonical, hreflang and Open Graph are in.
- **No contact form handling.** Wire a route yourself.
