# Configuration

Everything lives in `config/atelier.php`, published with:

```bash
php artisan vendor:publish --tag=filament-atelier-config
```

Every key has a working default, so publishing the config is optional until you want to
change something. Republishing after an upgrade never overwrites your file, which means new
keys fall back to their packaged defaults rather than appearing in your copy.

## Reference

| Key | Default | What it does |
|---|---|---|
| `locales` | `en`, `ar` | Which languages exist. The first is the default and has no URL prefix. |
| `menus` | `[]` | Coming soon. Named menu locations, the same shape as `locales`. |
| `layout` | `atelier::layouts.site` | The Blade layout wrapping rendered blocks, used when a page names none. |
| `tokens` | `[]` | Design token overrides, merged over the shipped set. |
| `preview.debounce` | `500` | Milliseconds after typing stops before the preview refreshes. |
| `preview.link_expiry_minutes` | `1440` | How long a shareable preview link stays valid. |
| `preview.widths` | `null`, `820`, `390` | Pixel widths for the desktop, tablet and mobile switcher. |
| `media.disk` | `public` | Disk for uploads. Must be publicly readable. |
| `media.directory` | `atelier` | Folder within that disk. |
| `revisions.keep` | `20` | Snapshots kept per page, pruned on every publish. |
| `robots.disallow_panel` | `/admin` | Panel path to disallow in `robots.txt`. `null` leaves it crawlable. |
| `experimental.menus` | `false` | Turns the menu manager page on. See [Experimental features](#experimental-features). |

## locales

```php
'locales' => [
    'en' => ['label' => 'English', 'dir' => 'ltr'],
    'ar' => ['label' => 'العربية', 'dir' => 'rtl'],
],
```

Order matters: the first entry is the default locale and lives at `/{slug}` with no prefix,
the editor opens on it, and a missing translation falls back to it. `label` is what the
language switcher shows, and `dir` is `ltr` or `rtl` and drives the html `dir` attribute
plus the RTL font swap.

The set is yours: one locale, four, in any language. The two shipped are a starting point.

Swapping the order is how you change which language is the default. Put the second entry
first and it serves from `/{slug}` while the old default moves to `/{locale}/{slug}`, with
nothing else to change. On a site that already has pages that rewrites every URL and writes no redirects,
because the slugs themselves did not change. See
**[Multi-language and RTL](Multi-language-and-RTL#changing-the-default)**.

⚠️ **Decide before creating pages.** Changing the set later means migrating the per-locale
maps inside every block tree. A single locale is fine, and the switcher hides itself. See
**[Multi-language and RTL](Multi-language-and-RTL)**.

## menus

🚧 **Coming soon**, on a branch, not in a release. Named menu locations, the same idea as
`locales` right above: a fixed set a developer decides, not something a client adds.

```php
'menus' => [
    'primary' => ['label' => 'Primary'],
    'footer' => ['label' => 'Footer', 'depth' => 2],
],
```

`depth` is how many levels of children a location's items may nest, 1 (one level) when left
out. `AtelierPlugin::make()->menuLocations([...])` in a panel provider adds to this rather
than replacing it, for a location that only makes sense inside one panel, the way
`menuSources()` registers Eloquent models a client can pick as an item.

What a client edits is a location's items, in the Menus page, not the set of locations
itself, same split as blocks: the type is code, the content is the panel.

To style a menu, write your own view rather than overriding the package's: a `partials/nav.blade.php`
in your own app, calling `Safi\Atelier\Models\Menu::treeFor('primary')` and `Menu::label($item, $locale)`
directly, included from your layout like any other partial. That is what `example/resources/views/partials/nav.blade.php`
does. `@include('atelier::partials.menu', ['location' => 'primary'])` still exists as a bare,
unstyled default if you want it, and overriding it at `resources/views/vendor/atelier/partials/menu.blade.php`
still works the normal Laravel package way, but a view in your own app is the one most people
reach for.

## layout

The site-wide shell. Point it at your own Blade view to give a client site its own
navigation and footer, and include `atelier::partials.meta` and `atelier::partials.tokens`
in it or you silently lose the head and every design token.

For several shells with a per-page choice, register them instead. See **[Layouts](Layouts)**.

## tokens

Overrides merge group key by group key over `Safi\Atelier\Tokens::defaults()`:

```php
'tokens' => [
    'color' => ['primary' => '#0f766e'],
    'font' => ['arabic' => '"IBM Plex Sans Arabic", sans-serif'],
],
```

Anything omitted keeps its shipped value. See **[Design tokens](Design-tokens)**.

## preview.debounce

How long the editor waits after the last keystroke before refreshing the iframe. Lower feels
more immediate and costs a render per keystroke burst; higher feels laggy. 500ms is the
tuned value, and a twelve-section page renders in about 16ms, so the render is not what you
are trading against.

## preview.widths

```php
'widths' => [
    'desktop' => null,   // null means unconstrained
    'tablet' => 820,
    'mobile' => 390,
],
```

Fixed pixel widths, not percentages of the pane, so "mobile" means the same thing on your
laptop and your external monitor.

## media.disk

**Must be publicly readable.** With the default `public` disk you also need:

```bash
php artisan storage:link
```

Without the symlink every image in the builder and on the live site is broken, with nothing
in the log to say why.

On S3, make sure objects are publicly readable. Atelier uploads with public visibility, so a
bucket policy that blocks public reads gives you working uploads and 403ing images.

## revisions.keep

Snapshots kept per page, pruned on every publish. Set it to `0` or a negative number to
disable pruning entirely and keep everything, which is fine for a site that publishes
occasionally and a growing table for one that does not.

See **[Publishing](Publishing)**.

## robots.disallow_panel

The panel path written into `/robots.txt` as a `Disallow:` line. Set it to your actual panel
path if it is not `/admin`, or `null` to leave the panel crawlable.

⚠️ Laravel ships a real `public/robots.txt`, and a file on disk is served before any route
runs, so this only takes effect once you delete that file. See **[SEO](SEO)**.

## Experimental features

```php
'experimental' => [
    'menus' => false,
],
```

Off by default. A flag here is something still being proven out, not yet trusted the way the
rest of the package is: the menu manager is the first one, since it registers a real page in
your panel's own sidebar, and there's no clean way to un-ship a page a client already
clicked into. Turn it on in config, or per panel with
`AtelierPlugin::make()->experimental(['menus' => true])`, which overrides config rather than
only adding to it, so a panel can turn something off that config turned on just as easily as
the other way round.

Turning a flag off pulls the page and its route out of the panel entirely, not merely out of
the sidebar: visiting its URL 404s, because the route was never registered in the first
place, not because something caught the request and hid it.

## Registered in code, not config

Three things are registered in your panel provider rather than the config file, because they
are code:

```php
AtelierPlugin::make()
    ->blocks(DefaultBlocks::all())       // block types
    ->layouts([...])                     // shells a page can pick
    ->sitemap([...]);                    // URLs from outside Atelier
```

- **[Blocks](Blocks)**, the section types the client can add
- **[Layouts](Layouts)**, the shells wrapped around them
- **[SEO](SEO#adding-urls-atelier-does-not-own)**, extra sitemap URLs from your own models

## Not in config at all

**Settings → Site details** in the panel holds the organisation behind the site: its name,
logo, social profiles, address, opening hours and contact points. That is client-owned data
which changes without a deploy, so it lives in the database rather than in a file. It feeds
the structured data on every page. See **[Structured data](Structured-data#site-details)**.

## Publishing views

```bash
php artisan vendor:publish --tag=filament-atelier-views
```

Copies every package Blade view into `resources/views/vendor/atelier/`, where your edits
override the shipped ones. Useful for changing what a shipped block renders, and a fork you
then maintain against every upgrade, so prefer writing your own block.

Rebuild your CSS afterwards: published views live in your app, so the `@source` line
pointing at the vendor directory no longer covers them.
