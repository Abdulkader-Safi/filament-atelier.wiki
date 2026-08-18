# SEO

Server-rendered Blade is the whole reason Atelier is shaped the way it is, so the SEO layer
is not an add-on. This page covers what ships, what you configure, and how to put URLs in
the sitemap that Atelier knows nothing about.

## What every page emits

Rendered into the head, per locale, with no configuration:

- `<title>`, falling back to the page title when no meta title is set
- `<meta name="description">`
- `<link rel="canonical">`, the page's own URL unless you override it
- `<link rel="alternate" hreflang>` between every locale
- Open Graph: `og:type`, `og:title`, `og:description`, `og:url`, `og:image`
- Twitter: `summary_large_image` when there is a share image, `summary` when there is not

Previews carry `noindex, nofollow` as both a meta tag and an `X-Robots-Tag` header, and are
never cached.

⚠️ **If you use your own layout, include the partials.** All of the above lives in
`atelier::partials.meta`. Point `atelier.layout` at your own Blade view without including
it and every page renders perfectly with no head at all. See
[Using your own layout](Installation#using-your-own-layout).

## Per-page fields

Page settings, a tab per locale:

| Field | Notes |
|---|---|
| Meta title | Around 60 characters. Falls back to the page title. |
| Meta description | Around 155 characters. |
| Social share image | 1200 by 630 is the safe size. |
| Hide from search engines | Adds `noindex` and drops the URL from the sitemap. |
| Tell search engines not to follow its links | Adds `nofollow`. Independent of the above. |
| Canonical URL | Empty means the page's own URL. |

The robots tag is only emitted when it has something to say. `index, follow` is what every
crawler assumes, so a tag repeating it is noise.

**Indexing is decided per locale, not per page.** An English page can be listed while its
Arabic translation is hidden, and the `hreflang` alternate pointing at the hidden one drops
with it, because an alternate pointing at a noindexed URL is the same mistake as listing it.

## Sitemap

`/sitemap.xml`, generated per request from the pages table. Every published, indexable page
in every locale, with `xhtml:link` alternates and `lastmod` from the publish time. Drafts,
unpublished pages and previews never appear.

Open it in a browser and a stylesheet renders it as a table of URLs, dates and locales.
Crawlers ignore the stylesheet and read the XML underneath.

There is no cache to clear and nothing to regenerate on publish.

## Adding URLs Atelier does not own

A real client site is rarely only Atelier pages. There is usually a blog, a services
catalogue or a careers section with its own model, its own panel resource and its own
routes. Those URLs belong in the same sitemap, and Atelier cannot discover them, so you
hand them over.

### A worked example: a blog

Say the site has a `Post` model with its own Filament resource, on its own nav tab, with
routes that have nothing to do with Atelier:

```php
// routes/web.php
Route::get('/blog/{post:slug}', [BlogController::class, 'show'])->name('blog.show');
```

```php
// app/Models/Post.php
public function scopePublished(Builder $query): void
{
    $query->whereNotNull('published_at')->where('published_at', '<=', now());
}
```

Register a source when you register the plugin:

```php
// app/Providers/Filament/AdminPanelProvider.php
use App\Models\Post;
use Safi\Atelier\AtelierPlugin;
use Safi\Atelier\Blocks\DefaultBlocks;

->plugins([
    AtelierPlugin::make()
        ->blocks(DefaultBlocks::all())
        ->sitemap([
            fn () => Post::published()->get()->map(fn (Post $post) => [
                'loc' => route('blog.show', $post),
                'lastmod' => $post->updated_at,
            ]),
        ]),
])
```

That is the whole feature. Every published post now appears in `/sitemap.xml` alongside the
Atelier pages, with its own last-modified date.

### The shapes a source can return

The short form is a plain URL string, which is enough for a handful of fixed routes:

```php
->sitemap([
    fn () => [
        route('pricing'),
        route('contact'),
    ],
])
```

The long form adds `lastmod` and per-locale `alternates`:

```php
->sitemap([
    fn () => Post::published()->get()->map(fn (Post $post) => [
        'loc' => route('blog.show', $post),
        'lastmod' => $post->updated_at,
        'alternates' => [
            'en' => route('blog.show', $post),
            'ar' => route('blog.show', ['post' => $post, 'locale' => 'ar']),
        ],
    ]),
])
```

`lastmod` takes a string or any `DateTimeInterface`, and is normalised to the ATOM format
sitemaps expect. Anything falsy is left out rather than emitted empty.

### Once it needs a real query

A closure in a panel provider stops being the right home quickly. Pass the name of an
invokable class instead, resolved from the container, so it can take dependencies and be
tested on its own:

```php
->sitemap([
    App\Sitemap\PostUrls::class,
    App\Sitemap\ServiceUrls::class,
])
```

```php
namespace App\Sitemap;

use App\Models\Post;

class PostUrls
{
    public function __invoke(): iterable
    {
        return Post::published()
            ->latest('published_at')
            ->cursor()
            ->map(fn (Post $post) => [
                'loc' => route('blog.show', $post),
                'lastmod' => $post->updated_at,
            ]);
    }
}
```

### Four things worth knowing

1. **Sources run when the sitemap is requested, never at boot.** Registering one costs
   nothing until somebody asks for `/sitemap.xml`, so a source is free to query.
2. **Atelier does not filter your entries.** It will not check whether a post is published,
   indexable or reachable, because only your model knows that. Filter in the source. The
   `published()` scope above is doing the real work.
3. **URLs deduplicate on `loc`, first one wins.** Listing something Atelier already knows
   about is harmless.
4. **A source that throws takes the sitemap down with it.** That is deliberate. A sitemap
   quietly missing half a site looks fine and stops your blog being indexed; one that fails
   is a bug somebody notices.

### Where these show up in the panel

Nowhere, today. Sources are code, and their URLs appear only in the XML. Open
`/sitemap.xml` in a browser to check a source is returning what you expect.

## Structured data

Every page emits one `<script type="application/ld+json">` holding a graph of linked nodes:

- `Organization`, or the LocalBusiness subtype set on **Settings → Site details**, with its
  logo, social profiles, address, geo, telephone and areas served
- `WebSite`, pointing at it
- `WebPage` for this page, with its language and dates
- `BreadcrumbList` when the slug is nested
- Whatever page type the page picked, and whatever its blocks or its settings contribute

Nodes reference each other by `@id` rather than repeating the organisation, and nothing is
stored: the graph is built at render from the page you already filled in. Previews emit
nothing, since they are `noindex` anyway.

### Page type

A select on the page settings screen, under **Structured data**. Standard page, about,
contact, listing, article, service, product, event or person. Choosing one reveals the few
fields that type needs, and none of them repeat a field the page already has: the name comes
from the meta title, the description from the meta description, the image from the share
image.

The distinction that matters: **page-shaped** types (about, contact, listing) refine the
`WebPage` node itself, because an About page *is* a web page. **Thing-shaped** types (article,
service, product, event, person) become their own node linked through `mainEntity`, because
a page about a product is not a product. Marking a page as `@type: Product` is the most
common structured data mistake and validators do not catch it.

The type is page-level, not per locale. A page that is a Service in English is a Service in
Arabic.

### FAQ and breadcrumbs

Two ways in, and a real site uses both.

**A block can describe itself.** The shipped `FaqBlock` turns its questions into `FAQPage`
automatically, because the data is already the right shape. Any block can, by implementing
`structuredData()`. See **[Blocks](Blocks#contributing-structured-data)**.

**Or you type it**, under **Structured data**, in a tab per schema type, per locale. This is
not a fallback: on a site whose blocks you wrote yourself, a custom FAQ section has no schema
unless somebody remembered to add it, and nobody should edit a PHP class to get an FAQ into
the head.

Typed entries win over derived ones, so typing a question a block already provides replaces
it rather than listing it twice.

⚠️ **Google expects FAQ data to correspond to something a visitor can see.** Typed questions
are for content that is on the page in another form, prose most often, not for questions
that appear nowhere on it.

Breadcrumbs take a mode instead of a toggle:

| Mode | What it does |
|---|---|
| From the slug path | The default. `services/web-design` gives Home › Services › Web design. |
| Typed here | For a page whose slug is not its hierarchy. A step with no URL means this page. |
| None | For a page that should claim no position at all. |

### Where it stops earning rich results

Worth knowing before promising a client an accordion in the search listing, because most
advice online is out of date:

- **FAQ rich results were restricted in August 2023** to well-known government and health
  sites. The markup is still worth emitting, for Bing and for answer engines that read it,
  but it will not put an accordion under a normal client's listing.
- **HowTo rich results were dropped in September 2023.**
- **The sitelinks search box was deprecated in November 2024**, so `WebSite` `SearchAction`
  is not emitted.
- **Still earning them:** Breadcrumb, Product with Offer, Event, Video, JobPosting, Course,
  Recipe, Q&A, and Article in a limited way.

Verify against Google's current documentation before building a client's expectations on it.

## robots.txt

Served at `/robots.txt`, pointing at the sitemap and disallowing the preview route and the
panel:

```
User-agent: *
Disallow: /atelier/preview/
Disallow: /admin/

Sitemap: https://example.com/sitemap.xml
```

Set the panel path with `atelier.robots.disallow_panel`, or `null` to leave it crawlable.

⚠️ **Laravel ships a real `public/robots.txt`, and a file on disk is served by the web
server before any route runs.** So this route does nothing until you delete that file, or
copy the `Sitemap:` line into it. A package cannot tell which one you meant.

## Renaming a slug

Changing a published page's slug writes a 301 from the old URL, and the public route
consults those before it 404s. Nothing to configure.

The redirect stores the page rather than a target slug, so a page renamed twice sends both
old URLs to wherever it lives now, with no chain to follow. A new page claiming a freed
slug drops the redirect from it, because whoever claims a slug owns it. An unpublished
target 404s instead: sending someone to a 404 is worse than the 404 itself.

## Bilingual

Every page exists at `/{slug}` and `/{locale}/{slug}`, with `hreflang` pointing between
them and `dir="rtl"` plus the Arabic font stack on the RTL side. One tree, one section
order, translated text.

`hreflang="x-default"` is not emitted yet.

## Not built yet

- **`Review` and `AggregateRating`.** The testimonials block could produce them, and
  deliberately does not: Google ignores reviews a business publishes about itself, and the
  block has no rating field to aggregate.
- **`openingHoursSpecification`** on a LocalBusiness. Needs a day-and-time repeater.
- **Nodes from your own models.** A blog resource cannot yet contribute `Article` nodes for
  its own routes, the way it can already contribute sitemap URLs.
- **`x-default`** on the hreflang set.
- **A sitemap index.** One sitemap, and the format's limit is 50,000 URLs.
- **`changefreq` and `priority`.** Deliberate: Google has said publicly it ignores both.
