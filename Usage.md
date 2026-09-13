# Usage

## The flow

**Pages** in the panel nav → a page row → its **settings** → **Edit page content** → the builder, full screen in a new tab.

Settings and content are deliberately separate screens. Slug and SEO are things you set once; content is what you come back to.

## Page settings

- **Title.** Internal name, and the fallback for the meta title.
- **A tab per locale**, each holding:
  - **Slug.** Leave empty to generate one from the title.
  - **Meta title** and **meta description.**
  - **Social share image.** 1200 by 630 is the safe size.
  - **Hide from search engines**, which adds `noindex` and drops the URL from the sitemap.
  - **Tell search engines not to follow its links**, independent of the above.
  - **Canonical URL.** Empty means the page's own URL.

Above the tabs, page-wide: the **title**, and a **Layout** dropdown when layouts are
registered. Both are shared across locales, because a layout is structure and the title is
an internal name. See **[SEO](SEO)** for what each field does to the page.

Header buttons: **Edit page content**, **View live** (published pages only), **Publish**, **Unpublish** (published pages only) and **Delete**.

## The builder

Full screen, outside the panel chrome.

**Left rail** switches between the section list, the inspector and the pages list.

**Sidebar** shows one of three things:

- The **section list**: every section, labelled by its own heading rather than "Block 4". Drag a row by its icon to reorder, or hover it for move up, move down and settings. **Add section** at the bottom opens the picker, grouped by category.
- The **inspector** for the selected section: its fields, with move, duplicate, hide, delete in the header and a back chevron to the list.
- **Pages**: every page on the site, grouped by type, with a search box. Click one to edit it without leaving the builder. The address bar follows, so refresh and the back button behave.

**Middle** is the live preview. It renders the real page through the public layout and the public stylesheet, so it is not an approximation. Click a section in the preview to select it, and click a link in it to start editing the page it points at. A link Atelier does not own opens in a new tab instead, and forms inside the preview do not submit.

**Toolbar**:
- Back arrow to the Pages list
- Status badge: Draft, Published, or Published with unpublished changes
- Desktop, tablet and mobile widths, at fixed sizes rather than whatever the pane happens to be
- Locale switcher
- Open the preview in a new tab, as a signed link that expires
- **Publish**

## Draft and published

Editing writes the draft, always. The live page reads a separate column and cannot change until you press **Publish**. An unpublished page 404s on the public site, so a half-finished page can't leak.

Hiding a section keeps it in the editor and removes it from the public page. It's the reversible alternative to deleting.

Publishing also snapshots the tree into a revision, and the toolbar's share link opens the draft for someone with no panel login. **[Publishing](Publishing)** covers both, plus unpublishing and restoring.

## Layouts

A page can be wrapped in whichever shell suits it: a navbar and footer for marketing, a
sidebar for documentation. Register them in the panel provider and the client picks one from
a **Layout** dropdown in page settings, which hides itself when no layouts are registered.
See **[Layouts](Layouts)**.

## Writing your own block

One PHP class and one Blade view, registered in your panel provider. Nothing inside the
plugin changes.

**[Blocks](Blocks)** covers the contract, a worked example, the shared controls a block can
opt into, what the view receives, and the five things that bite people.

## The blocks that ship

Hero, features, rich text, image, gallery, logo wall, testimonials, FAQ, collection and
call to action. `DefaultBlocks::all()` registers all ten; pass a subset to cherry-pick.
Details and notes per block are on **[Blocks](Blocks#the-blocks-that-ship)**.

## Pages with their own fields

Services, products, case studies: a kind of page can have its own sidebar entry, its own
custom fields and its own starter sections, defined in one class. The client fills the
fields in on the page settings screen and lists them anywhere with the **Collection**
block. See **[Page types](Page-types)**.

## Working on the package itself

Only if you're changing Atelier, not when consuming it:

```bash
npm run build                    # rebuild the editor's own stylesheet
cd example && php artisan filament:assets
```

The editor's utilities ship compiled in `resources/dist/atelier.css` and are registered through `FilamentAsset`, so consumers never run a build.
