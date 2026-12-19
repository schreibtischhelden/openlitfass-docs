# Embedding the calendar

Associations, venues and local media can show an instance's events on
their own website. The instance publishes `embed.html`, a slim event list
made to be shown in an `<iframe>`, optionally filtered by category or
place. This is **off by default**.

| Variable | `instance.json` | Flag | Generates |
|---|---|---|---|
| `OL_EMBED=true` | `"embed": true` | `-embed` | `embed.html` |

The variable overrides `instance.json`
([Precedence](?page=configuration#precedence)). In the GitHub Actions
workflow, pass it to `build-site` like the [SEO options](?page=seo#enabling):
`-e OL_EMBED` with `OL_EMBED: "true"` under `env`.

## Embedding

Paste this into the other website, with the instance's address and the
filters you need:

```html
<iframe src="https://weissens.ee/embed.html?kategorie=Kultur&tage=14"
        title="Veranstaltungen in Weißensee"
        style="width:100%;height:600px;border:0" loading="lazy"></iframe>
```

The iframe has a fixed height and scrolls. To let it grow with the list,
add this script below it; it accepts the height only from the instance's
address:

```html
<script>
addEventListener("message", function (e) {
  if (e.origin !== "https://weissens.ee" || !e.data || e.data.type !== "openlitfass:height") return;
  document.querySelector('iframe[src^="https://weissens.ee/embed.html"]').style.height = e.data.height + "px";
});
</script>
```

The message carries only the page height in pixels, nothing else.

## URL parameters

| Parameter | Example | Effect |
|---|---|---|
| `kategorie` | `kategorie=Musik` | only events of this main category; may be repeated (`kategorie=Musik&kategorie=Kino`); a [category group](?page=categories) includes its members. Not case-sensitive |
| `ort` | `ort=brotfabrik` | only events at this [place](?page=places) (its `id`), or whose venue name contains the text |
| `tage` | `tage=14` | only the next n days (at most the 60 days the page contains) |
| `anzahl` | `anzahl=10` | at most n events |
| `design` | `design=dunkel` | `hell`, `dunkel` or `auto` (default: the visitor's system setting) |
| `akzent` | `akzent=%23B4532A` | accent colour of the category labels, `#rgb` or `#rrggbb`; write `#` as `%23`, or leave it out |

The parameter names are German, like the rest of the calendar's addresses
(`#orte`, `#tag/…`). Unknown parameters and invalid values are ignored.
Without JavaScript the list shows all events of the page, unfiltered.

## What the page contains

- The events of the next **60 days** (at most 500), grouped by day, with
  the same cards as the calendar. Days that have passed since the last
  build are hidden.
- The instance's own colours: `embed.html` loads `css/theme.css` like the
  calendar ([Theming](?page=theming)).
- Links open the event in the full calendar in a new tab; a footer links
  to the whole calendar.
- A subscribe link in the footer adds the events to the visitor's calendar
  app ([calendar feeds](?page=calendar-feeds)). It offers the feed of the
  one category (`kategorie`) or place (`ort` with a place `id`) the embed
  is filtered by, else all events; `tage` and `anzahl` don't change it.
  Without calendar feeds, for example before the first fetch, there is no
  link.

`build-site` renders the list when it builds the site, so it is as current
as the last fetch, and it works on static hosting such as
[GitHub Pages](?page=github-pages).

## Privacy and security

- `embed.html` loads no [instance script](?page=theming#custom-script)
  (`custom-script.js`, for example statistics): on another website it
  would track that site's visitors. It loads nothing from third parties,
  sets no cookies, stores nothing in the browser and registers no service
  worker.
- `embed.html` has no [nearby filter](?page=usage#nearby) and never asks
  for the visitor's location; `serve` sends it with
  `Permissions-Policy: geolocation=()`.
- The page is marked `noindex`, so search engines don't list it next to the
  calendar.
- The other website runs none of the instance's code: the iframe keeps the
  two pages apart, and the host needs no exception in its own Content
  Security Policy.
- `serve` sends `frame-ancestors *` in the Content Security Policy of
  `embed.html`, so any website may show it. All other pages may only be
  framed by the site itself (`frame-ancestors 'self'`,
  `X-Frame-Options: SAMEORIGIN`; see
  [Security headers](?page=setup#security-headers)). If you serve the site
  with your own web server, make sure it doesn't forbid framing
  `embed.html` (`X-Frame-Options` or `frame-ancestors`).
