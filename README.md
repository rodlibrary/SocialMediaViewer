# Social Media Viewer

A working prototype, styled with University of Northern Iowa / Rod Library branding (Panther Purple and Goldenrod, Proxima Nova with an Arial fallback, Bookmania with a Georgia fallback), of a Blacklight-style discovery interface for archived social media (Instagram, Facebook, Twitter/X and YouTube) held in archival collections.

> **Sample data only.** The university, collections, accounts and posts in this prototype are fictional.

## Running it

It is a single self-contained page with no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

It also works as-is on GitHub Pages (Settings → Pages → deploy from the `main` branch, root folder).

## What it shows

- **Search** – keyword search (all fields, post text, account, hashtag, collection), with facets for platform, collection, account, year posted (histogram and range), media type, hashtag, access and rights. Includes removable filter chips, sorting, and paging.
- **Item view** – the post as it appeared on the platform, with engagement counts at the time of capture and sample comments. Comments are redacted where the collection's privacy terms require it. Beside the post is its archival context: collection, call number, series, accession, finding aid, original URL, capture method, capture date, package path, SHA-256, rights and access. The view also has a copyable citation and related posts.
- **Analytics** – posts per year by platform, top hashtags, accounts and mentions, all computed from the current result set. Clicking any bar filters the search.
- **Data model** – how each platform's export fields map to Solr fields, an excerpt of the `CatalogController` configuration, and the proposed ingest path.

## Accessibility

The page targets **WCAG 2.1 AA** and was checked with axe-core (no violations in light or dark mode, on every view), keyboard-only walkthroughs, and reflow at 320px width. In summary:

- Text, badges and labels on platform-colored tiles meet 4.5:1 contrast in both color schemes.
- There is a skip link, landmarks (`header`, `nav`, `main`, `aside`), and one `h1` per view.
- Every form control has a label. The year range shows an error message and sets `aria-invalid` on bad input.
- Keyboard focus stays on the facet you toggled. When the focused control goes away, focus moves to the results heading. On a view change, focus moves to the new view's heading, and the page title updates.
- Result counts, sorting and paging are announced through a polite live region.
- Every chart has text equivalents: bar labels include their counts, and "posts per year" has a data table.

Manual testing with a screen reader (NVDA, JAWS or VoiceOver) is still recommended before production.

## Moving to a production Blacklight app

The prototype mirrors standard Blacklight conventions so it can be moved to Rails + Solr directly:

| Prototype feature | Blacklight / Solr |
| --- | --- |
| Facets | `config.add_facet_field` on `*_ssim` fields |
| Year histogram and range | `blacklight_range_limit` on `pub_year_isi` |
| Fielded search | `config.add_search_field` with `qf` per field |
| Sort options | `config.add_sort_field` |
| Item archival context | `config.add_show_field` |
| Access levels | `access_ssim`, enforced with a Solr filter or `blacklight-access_controls` |

Proposed ingest path: one adapter per source (platform JSON exports, X `tweets.js`, yt-dlp `info.json`, WACZ web captures) → common normalized JSON record per post, merged with collection data from ArchivesSpace → Traject or Ruby indexer → Solr → Blacklight, with replay links to ReplayWeb.page for WACZ captures.

## License

GPL-3.0. See [LICENSE](LICENSE).
