# Page types

A page type is a kind of page you define in code: a service, a product, a case study. It
gets its own entry in the panel sidebar, its own custom fields, its own starter sections
and its own set of usable blocks.

Underneath it is still a row in `atelier_pages`, so a typed page inherits all of it for
free: slugs, redirects, revisions, drafts, preview, SEO, the sitemap.

Added in v0.5.0.

## The shortest one that works

```php
namespace App\PageTypes;

use Safi\Atelier\PageTypes\BasePageType;

class ServiceType extends BasePageType
{
    public static function type(): string
    {
        return 'service';
    }

    public static function label(): string
    {
        return 'Service';
    }
}
```

Register it next to your blocks:

```php
use App\PageTypes\ServiceType;
use Safi\Atelier\AtelierPlugin;
use Safi\Atelier\Blocks\DefaultBlocks;

AtelierPlugin::make()
    ->blocks(DefaultBlocks::all())
    ->pageTypes([ServiceType::class]),
```

That gives you **Services** in the sidebar at `/admin/services`, listing only services.
Pages keeps everything else. `type()` and `label()` are the only required methods.

## The contract

Everything below `label()` has a default on `BasePageType`, so write only what differs.

| Method | What it decides |
|---|---|
| `type()` | The registry key, and the value stored in the page's `type` column |
| `label()` | Singular, for the create button and the breadcrumb |
| `pluralLabel()` | The sidebar entry. Defaults to the plural of `label()` |
| `icon()` | Heroicon name for the sidebar |
| `navigationSort()` | Where it sits in the sidebar |
| `slug()` | The panel URL segment. Defaults to the plural of `type()` |
| `fields()` | The type's custom properties, as a plain Filament schema |
| `translatable()` | Which of those fields are stored per locale |
| `template()` | The block tree a new page of this kind opens with |
| `blocks()` | Block keys the section picker offers. Null for all of them |
| `cardView()` | The Blade partial a listing renders each item through |
| `prefix()` | Slug prefix prefilled on a new page, per locale or one for all |
| `schemaType()` | The schema.org type a page of this kind defaults to |
| `indexView()` | A Blade view served at the prefix root, e.g. `/services` |

## Custom fields

`fields()` returns Filament components. Any component works, and the package never learns
what you called them.

```php
use Filament\Forms\Components\FileUpload;
use Filament\Forms\Components\Repeater;
use Filament\Forms\Components\Textarea;
use Filament\Forms\Components\TextInput;

public static function fields(): array
{
    return [
        Textarea::make('excerpt')->rows(2)->columnSpanFull(),

        FileUpload::make('card_image')
            ->image()
            ->disk(config('atelier.media.disk'))
            ->visibility('public'),

        TextInput::make('starting_price')->numeric()->prefix('AED'),

        Repeater::make('tiers')
            ->schema([
                TextInput::make('name')->required(),
                TextInput::make('price')->numeric()->required(),
            ])
            ->collapsed(),
    ];
}

public static function translatable(): array
{
    return ['excerpt'];
}
```

They render in a section named after the type on the page settings screen, above the
locale tabs. Translated fields get their own tabs inside it.

### Reading them back

```blade
{{ $page->data('starting_price') }}
{{ $page->data('excerpt', $locale) }}
{{ $page->data('tiers', default: []) }}
```

`data()` unwraps a translated value and falls back to the first configured locale, so a
card with no Arabic excerpt shows the English one rather than a gap.

### Where the values live

One `data` JSON column. Untranslated at `data.{key}`, translated at `data.{locale}.{key}`,
which is the shape the `seo` column already uses:

```json
{
  "starting_price": 2500,
  "tiers": [{ "name": "Standard", "price": 450 }],
  "en": { "excerpt": "Sites that load fast." },
  "ar": { "excerpt": "مواقع سريعة." }
}
```

⚠️ **Custom fields are not drafted.** Everything else on that screen saves immediately
too: title, slugs, SEO, structured data. `data` joins them. Editing a price changes the live page at
once, while the page's sections still need publishing.

## Starter sections

```php
public static function template(): array
{
    return [
        ['type' => 'hero'],
        ['type' => 'features'],
        ['type' => 'cta'],
    ];
}
```

A new page of this type opens on those, each carrying its block's own defaults, rather than
an empty canvas. Give a node an `attributes` key to override the defaults for that one.

## Narrowing the picker

```php
public static function blocks(): ?array
{
    return ['hero', 'features', 'gallery', 'faq', 'cta'];
}
```

Only those appear in **Add section** on this type. A block already on a page keeps working
and keeps its settings after it leaves the list: only the picker narrows, because deleting
a client's content over an edit to a PHP array is not a trade worth making.

## Listing them

The **Collection** block lists pages of one type and renders each through that type's
`cardView()`. The card is the only file that knows your field names.

```blade
{{-- resources/views/services/card.blade.php, given $page and $locale --}}
<a href="{{ $page->url($locale) }}" class="...">
    <h3>{{ $page->title }}</h3>
    <p>{{ $page->data('excerpt', $locale) }}</p>
</a>
```

In the editor the block asks for the type, whether to show everything published or a
hand-picked list you drag into order, how many and how many columns. A type with no
`cardView()` falls back to a shipped card of title and link.

Listings show published pages only, in the editor preview as well as on the live page.

## URLs

`prefix()` prefills the slug when a page is created:

```php
public static function prefix(): array|string|null
{
    return ['en' => 'services', 'ar' => 'خدمات'];
}
```

A service called Web design lands at `/services/web-design`. It is a default, not a rule:
the client can change the slug afterwards on the settings screen, and changing it writes a
301 the way it always has.

Declare `indexView()` as well and the type serves a listing at the prefix root:

```php
public static function indexView(): ?string
{
    return 'services.index';
}
```

The view receives `$pages` (published pages of the type), `$type` (the class) and
`$locale`, and renders inside your configured layout.

**A real page always wins.** Build a page whose slug is `services`, publish it, and it
serves instead, which is what you want as soon as someone asks for copy above the list. So
does a redirect left behind by a page that used to live there. The generated index is a
fallback, not a squatter, and it appears in the sitemap only once the type has something
published.

## Structured data

`schemaType()` sets the default for the **Type for search engines** select on the settings
screen, so a client is not asked a question the type already answers. Everything on
**[Structured data](Structured-data)** still applies.

## What happens when you delete a type class

Its pages keep working. They stay published, keep their URLs, and appear under **Pages** in
the panel rather than vanishing, because a page that is live and invisible to the person
managing it is the worst of both. `$page->data()` returns raw values for keys it can no
longer tell are translated.

## A worked example

`example/` in the repository is a small cleaning company: two page types, three services
with pricing tiers, three products with variations, listings on the homepage, and forms
that write to the app's own table. `example/DEMO.md` is a tour.
