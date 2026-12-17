# Sources

A **source** is anything openLitfass fetches events from: an RSS feed, a JSON
API, an iCalendar export, an HTML page or a WordPress calendar. Each source
is **one JSON file** in the instance's `sources/` directory. Adding,
changing or removing a source touches exactly one file: a clean Git diff and
no merge conflicts in a shared list.

## How sources are loaded

On every run, `fetch` reads all `*.json` files in `sources/`, in alphabetical
order, and builds one fetcher per file according to its `type`:

| `type` | For | Details |
|---|---|---|
| `rss` | RSS feeds | [RSS](?page=source-types#rss) |
| `json` | JSON APIs, including paginated ones | [JSON](?page=source-types#json) |
| `ical` | iCalendar exports (`.ics`) | [iCalendar](?page=source-types#icalendar) |
| `html` | web pages without a feed | [HTML](?page=source-types#html) |
| `wcs` | WordPress "Weekly Class Schedule" plugin | [Weekly Class Schedule](?page=source-types#weekly-class-schedule-wcs) |

- Files ending in **`.example.json`** are templates and are not loaded. The
  example instance has one per type.
- The file name without `.json` becomes the **source name**, unless the file
  sets `"name"`. The name identifies the source in logs, metrics and
  `data/events.json`; keep it stable.
- A file with invalid JSON is skipped with a log line; the other sources
  still run.

## Adding a source

1. Find out what the website offers: a feed, an `.ics` export, an API, or
   only HTML. [Finding sources](?page=source-discovery) has search patterns
   and the feed URLs of common platforms.
2. Copy the matching template from the example instance into `sources/`, for
   example `beispiel-ical.example.json` → `freilichtbuehne.json`. Or let the
   [source wizard](https://config.openlitfass.org/?page=source) of the config
   UI build the file, including field mapping and filters.
3. Set `url`, `label` and `homepage`, and for `rss`, `json` and `html` the
   [field mapping](?page=field-mapping).
4. Run `fetch` (or push and let the workflow run) and check the source's
   [status](#health-status) and its events in `data/events.json`.

A complete iCalendar source needs only a few lines:

```json
{
  "type": "ical",
  "url": "https://example.org/events.ics",
  "label": "Freilichtbühne",
  "homepage": "https://example.org",
  "daysAhead": 120,
  "categoryMap": { "Konzert": "Kultur" }
}
```

## Fields for every source

| Field | Default | Meaning |
|---|---|---|
| `type` | required | `rss`, `json`, `ical`, `html`, `wcs` or `openlitfass` |
| `url` | required | the feed, API or page to fetch (`wcs`: the site's base URL) |
| `name` | file name | stable identifier of the source |
| `label` | `name` | display name, shown as "Quelle: …" and on the About page |
| `homepage` | – | the organiser's website, linked in the list of sources |
| `priority` | `0` | which version wins when sources overlap ([Merging](#the-same-event-from-several-sources)) |
| `disabled` | `false` | `true` skips the source without deleting the file |
| `daysAhead` | – | keep only events up to N days ahead |
| `categorySeparator` | – | split the source's category value into several categories ([Categories](?page=categories#several-categories-per-event)) |
| `categoryFilter` | – | drop events or categories by the source's category names ([Categories](?page=categories#filtering-by-category)) |
| `categoryAttributes` | – | set attributes such as `familyFriendly` by source category |
| `categoryMap` | – | translate the source's categories to the instance's |
| `categoryRules` | – | set the category by regular expression ([Categories](?page=categories#splitting-a-coarse-category)) |
| `categories` | – | deprecated: keep only these categories; use `categoryFilter` |
| `include`, `exclude` | – | keep or drop events by regular expression |
| `area` | – | keep only events within a radius around a point ([Area](#area)) |
| `place` | – | link every event to one place of `places.json` |
| `familyFriendly` | `false` | mark every event as family-friendly (`ical`, `wcs`) |
| `organizer` | – | organiser for every event (`wcs`; `ical` if `ORGANIZER` is missing) |
| `locationDefault` | – | venue for events without one (`wcs`, `ical`) |
| `icalUTCAs` | – | `ical` only: read wrong UTC times as `"+01:00"` or `"local"` ([details](?page=source-types#icalendar)) |
| `images` | `false` | keep the event images the source provides ([Event images](#event-images)) |
| `ignoreRobots` | `false` | skip the robots.txt check, only with the publisher's permission ([User-Agent and robots.txt](#user-agent-and-robotstxt)) |
| `ignoreTdm` | `false` | skip the TDM reservation check, only with the publisher's permission ([Other opt-out signals](#other-opt-out-signals)) |
| `ignoreNoindex` | `false` | skip the noindex/noarchive check, only with the publisher's permission ([Other opt-out signals](#other-opt-out-signals)) |
| `permission` | – | free-text note on why the source may be used (licence, or who allowed what and when); not read by openLitfass ([Recording permission](#recording-permission)) |
| `authEnv` | – | name of the environment variable (`OL_AUTH_…`) with the credentials the publisher granted, https URLs only; never the credentials themselves ([Sources with credentials](#sources-with-credentials)) |
| `status` | written by the pipeline | [Health status](#health-status); do not edit |

Type-specific fields (`itemsPath`, `nextPath`, `itemSelector`, `extract`,
`mapping`, `wcsTypeIds`, …) are described in [Source types](?page=source-types).
The full list: [Source files](?page=configuration#source-files).

## Filters

Filters apply after fetching and mapping, the same way for every source type.

```json
{
  "daysAhead": 30,
  "categoryFilter": { "deny": ["Sport"] },
  "categoryMap": { "Kino": "Kultur", "Lesung": "Kultur" },
  "include": [{ "field": "location", "regex": "(?i)weißensee|1308[68]" }],
  "exclude": [{ "field": "title", "regex": "(?i)geschlossene gesellschaft" }]
}
```

- **`daysAhead`** drops events more than N days in the future (in the
  instance's time zone). Without it, everything the source delivers is kept.
  For `wcs` sources it also sets the window of the request, for paginated
  `json` sources the end of pagination, and for `ical` sources the window in
  which recurrences are expanded.
- **`categoryMap`** translates the source's category names into the
  instance's vocabulary from `categories.json`. Keys are matched
  case-insensitively; unmapped values are kept as they are. See
  [Categories](?page=categories).
- **`categoryRules`** sets the category from the title or another field,
  after `categoryMap`. See
  [Splitting a coarse category](?page=categories#splitting-a-coarse-category).
- **`categoryFilter`** drops events by the source's own category names
  (`deny`, with exceptions in `allow`) and decides which categories an event
  keeps (`include`, `exclude`), before `categoryMap`. See
  [Filtering by category](?page=categories#filtering-by-category).
- **`categories`** (deprecated, use `categoryFilter`) is an allowlist for the
  main category, applied after `categoryMap` and `categoryRules`.
- **`include`** keeps only events where at least one rule matches;
  **`exclude`** drops events where any rule matches. Fields: `title`,
  `location` (name and address), `organizer`, `description` and
  (deprecated, use `categoryFilter`) `category`.
  Regular expressions use Go syntax; `(?i)` makes them case-insensitive.
  Invalid rules are logged and skipped.
- **Past events are always dropped.** This is not configurable.

The `include` example above takes, from a city-wide calendar, only what
happens in one neighbourhood.

### Area

`area` keeps only events within a circle around a point:

```json
{
  "area": { "lat": 52.553, "lng": 13.462, "radiusKm": 2 }
}
```

- `lat` and `lng` are the centre in degrees, `radiusKm` is the radius in
  kilometres. A value out of range, or a radius that isn't greater than 0,
  fails the source file.
- An event counts with its own coordinates (`location.lat`/`lng`), else with
  those of its place in `places.json`, found the same way as for the
  calendar: by place reference, else by the place's match terms
  ([Places](?page=places#which-place-an-event-belongs-to)). Events bring
  their own coordinates from iCalendar (`GEO`), from
  [other openLitfass instances](?page=source-types#openlitfass-instances)
  and from the mapping rules `locationLat` and `locationLng` of `rss`,
  `json` and `html` sources
  ([Coordinates](?page=field-mapping#coordinates)); otherwise, give the
  places `lat` and `lon`.
- **Events without coordinates are dropped** while `area` is set. For each
  source, the log says how many events were dropped outside the area and
  how many for lack of coordinates.
- `area` applies after `include` and `exclude`; an event has to pass all of
  them. The fetch run applies it, the test mode of the config UI doesn't.

## Linking events to places

`"place": "brotfabrik"` links every event of the source to that place in
`places.json` (by `id` or one of its `refs`). Use it for sources with a single
venue. For sources with several venues, set the reference per event with the
mapping rule `placeRef`. See [Places](?page=places#which-place-an-event-belongs-to).

## The same event from several sources

When the venue publishes an event and an aggregator calendar lists it too,
openLitfass merges them into **one** event.

- **Matching** uses date, start time and the normalised title (lower case,
  umlauts unified, punctuation and notes in square brackets such as
  `[AUSVERKAUFT!]` ignored). The location is not part of the key, because
  every source names venues differently; but two events with different
  postcodes are never merged.
- **The version shown** comes from the source with the highest `priority`.
  Give the venue's own source a higher value (for example `10`) than an
  aggregator (`0` or negative).
- **Empty fields are filled in** from the other sources: description, link,
  address, price, end time, category instead of the fallback, place
  reference. If any source reports a cancellation, the event counts as
  cancelled.
- The details show all contributing sources ("Quellen: A, B").
- Events of one and the same source are never merged with each other.

By default, matching is exact: rephrased titles ("Kiezchor: Weihnachtskonzert"
and "Weihnachtskonzert des Kiezchors") are not recognised as the same event.

### Differently worded titles

Aggregators and venues often word the same event differently: "Sweeney Todd"
at the theatre, "Sweeney Todd: Kaisersaal-Spezial" in the city's culture
calendar. With `"fuzzyMerge": true` in `instance.json`, openLitfass also
merges such events. It is off by default, because every fuzzy rule can merge
two events that only look alike.

The fuzzy merge only compares events from **different sources** with the
**same date and start time**, and never merges across different postcodes.
It compares the significant words of the titles: lower case, umlauts unified,
without articles and prepositions ("der", "und", "im" …), without words that
only name the kind of event ("Konzert", "Premiere", "Lesung", "Spezial" …), and
with a plural or genitive "s" ignored ("Kiezchors" = "Kiezchor"). Two events
are the same when:

1. one title is contained in the other and has at least two words:
   "Hänsel und Gretel" and "Hänsel und Gretel: Kaisersaal-Spezial";
2. they share at least two words and at least half of all their words:
   "Kiezchor: Weihnachtskonzert" and "Weihnachtskonzert des Kiezchors";
3. they share one word **and** the location agrees: the same postcode, the
   same place reference, or one location name contains the other.
   "Konzert Kirchenmusik der Universität" and "Frühbarocke Kirchenmusik" at
   "Dom St. Nikolai" are merged; "Weihnachtskonzert" in the Marienkirche and
   "Weihnachtskonzert des Gospelchors" in the Jacobikirche are not.

If a match is not unique, nothing is merged. For example, "Führung" from one
source would match both "Führung Altstadt" and "Führung Dom" from another.
A duplicate is better than a lost event.

The shown version follows `priority` as above. The id of the merged event is
the one the winning source's event had. The ids the other events had before
are kept as `aliases` in `data/events.json`, so links that were shared and
events people starred keep working: the app opens the merged event for them,
and with [static pages](?page=seo) `termine/<alias>.html` forwards to the
event's page. If the winning source later stops listing the event while
another source still does, the event takes the remaining event's id, and the
former id stays as an alias. No id published for an upcoming event stops
working. Aliases go when their event is past.

## Cancelled events

Cancelled events are **not** removed. They are published with
`"cancelled": true` and clearly marked, so that people who planned to go find
out. A cancellation is detected from:

| Source | Signal |
|---|---|
| `ical` | `STATUS:CANCELLED`, also for a single occurrence of a series |
| `wcs` | hidden occurrence (`visible: false`) |
| `rss`, `json`, `html` | mapping rule `cancelled`, for example `{"path": "status", "equals": "cancelled\|canceled"}` |
| inbox | `"cancelled": true` |
| all | a marker in the title: `ABGESAGT: …`, `Abgesagt! …`, `+++ Entfällt +++ …`, `[abgesagt] …`, `… (abgesagt)`, `… – ABGESAGT`, `… - fällt aus!`, `… [VERSCHOBEN!]` |

The title is never changed; only the flag is derived from it. A marker needs a
separator, brackets or capital letters at the start, so "Abgesagt – ein
Theaterstück" stays an ordinary title. Notes in the title such as
"ausverkauft" (sold out) or "Zusatztermin" (additional date) are
deliberately ignored.

## Postponed events

A postponed event counts as cancelled on its original date: it is published
with `"cancelled": true` and, in addition, `"postponed": true`. Everything
that only knows "cancelled" (filters, the `STATUS:CANCELLED` of calendar
feeds, older instances that import events) treats it as before. The app
and the static pages say "Verschoben" (postponed) instead of "Abgesagt",
calendar feeds put "Verschoben: " in front of the title, and the JSON-LD
status is `EventPostponed`. The new date, if known, is usually a separate
event at the source.

A postponement is detected from the mapping rule `postponed` (for example
`{"path": "status", "equals": "verschoben"}`), `"postponed": true` in the
inbox, or a title marker with "verschoben" or "postponed" (`… [VERSCHOBEN!]`,
`Postponed: …`). Before v0.14.0, such title markers only marked the event as
cancelled.

## Sold-out events

A sold-out event takes place and stays listed, marked "Ausverkauft". It is
detected only from the mapping rule `soldOut`, for example
`{"path": "status", "equals": "ausverkauft"}`, or `"soldOut": true` in the
inbox, never from the title. It is published with `"soldOut": true`; static
pages give the JSON-LD `offers.availability` `https://schema.org/SoldOut`,
and calendar feeds start the description with "Ausverkauft.". A cancelled
event is shown as cancelled, not as sold out.

## Event images

Many sources publish an image per event. openLitfass never copies such an
image; it only keeps its URL and references it:

- static event pages name it in `og:image` and `twitter:image`, so link
  previews in messengers show it ([Static pages and SEO](?page=seo));
- the app and the static pages show it only as far as the visitor's
  [image setting](?page=settings) allows: after a click (default), always or
  never.

Images are **off by default**, because their licence varies. Turn them on per
source only where the source allows the use:

```json
{
  "type": "ical",
  "url": "https://example.org/events.ics",
  "images": true
}
```

Where the image comes from: `IMAGE` or `ATTACH` in [iCalendar](?page=source-types#icalendar),
the `image` rule in the [mapping](?page=field-mapping#target-fields) for `rss`,
`json` and `html` (in RSS, for example, `enclosure@url`), and the `image`
field in [inbox files](?page=inbox) (always kept). Only absolute `https`
URLs without user information are kept; anything else is dropped silently. When several sources report
the same event, the image comes from the shown version, otherwise from the
next source that has one.

> **Note:** some messengers (for example WhatsApp and iMessage) build link
> previews on the sharing person's device, which then requests the image from
> the source's server. Mention this in the privacy policy (the example
> instance's `site/datenschutz.html` has a template).

## User-Agent and robots.txt

Every request a source makes (feeds, APIs, pages, `steps`, `forEach`,
redirects) identifies openLitfass and the instance:

```text
openLitfass/0.9.0 (+https://openlitfass.org; +https://weissens.ee)
```

The second URL is `userAgentContact` from
[instance.json](?page=configuration#instancejson), or `baseUrl` if it is not
set; the variable `OL_USER_AGENT_CONTACT` overrides both, for example when a
fork or a hosting service runs the fetch. It lets site operators see who is
fetching and whom to contact.

Before the first request to a site, openLitfass reads its `robots.txt`
([RFC 9309](https://www.rfc-editor.org/rfc/rfc9309)):

- rules for `openLitfass` apply (case-insensitive); without such a group, the
  rules for `*` apply;
- no `robots.txt` (4xx) means no restrictions;
- a `robots.txt` that cannot be read – a server error (5xx), no answer
  within 15 seconds, a file that breaks off or cannot be parsed – means no
  restrictions either, and the log says so once per host and run;
- a redirect of `robots.txt` to another host is not followed
  ([Redirects](?page=source-types#redirects)) and counts as no file;
- the file is kept for 24 hours; after a failed attempt it is requested
  again 15 minutes later.

Only a `robots.txt` that was actually read can disallow. This is a deliberate
deviation from RFC 9309, section 2.3.1.4, which asks crawlers to treat an
unreachable `robots.txt` as "everything disallowed": a source that is
skipped for `robots.txt` loses its events for that run (see below), so a
short outage of that one file would empty the publisher's part of the
calendar, while an outage of the feed itself would not.

A request that `robots.txt` disallows is not made. The source is **skipped
for that run**: its events are removed from the calendar instead of being
kept from the previous run, the log says why, `lastError` in its
[status](#health-status) names the rule, and the metric
`openlitfass_source_blocked{reason="robots"}` is 1
([Monitoring](?page=monitoring#prometheus-metrics)).

If a publisher has given permission to fetch despite their `robots.txt`, set
`"ignoreRobots": true` in the source file and
[record that permission](#recording-permission). Such a source's
`robots.txt` is not read at all, so its `Crawl-delay` does not apply either
(see [below](#request-throttling)).

Site operators who want to exclude openLitfass can add to their `robots.txt`:

```text
User-agent: openLitfass
Disallow: /
```

## Other opt-out signals

Besides `robots.txt`, openLitfass honours three more signals. Each one
skips the source for that run in the same way as `robots.txt` (no events
from the previous run, a log line, `lastError`, and
`openlitfass_source_blocked` with the reason in brackets below).

**Text and data mining reservation (`tdm`).** Publishers can reserve text
and data mining rights with the W3C
[TDMRep](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240510/)
protocol:

- `/.well-known/tdmrep.json`, read once per site and kept for 24 hours like
  `robots.txt`; the first rule whose `location` matches the request path
  applies. A missing, unreachable or invalid file reserves nothing;
- the response header `tdm-reservation: 1`, which overrides the file;
- `<meta name="tdm-reservation" content="1">` in an HTML page, which
  overrides both.

A value of `0` in the header or meta tag lifts a reservation of the file.

**noindex and noarchive (`noindex`).** The directives `noindex`, `none` and
`noarchive` in the `X-Robots-Tag` header or in `<meta name="robots">` stop
the pages an `html` source or an `html` step scrapes. Feeds, APIs and iCal
exports are not affected by these generic directives: content management
systems often send `X-Robots-Tag: noindex` on such endpoints by default,
which only keeps the endpoint itself out of search results. Directives
addressed to openLitfass apply to every response:

```text
X-Robots-Tag: openlitfass: noindex
```

```html
<meta name="openlitfass" content="noindex">
```

Directives for other crawlers (`googlebot: noindex`) are ignored.

**Access restrictions (`auth`).** A `401 Unauthorized` or `403 Forbidden`
answer skips a source without credentials. openLitfass never works around
an access restriction; there is no override. If the publisher grants access
with credentials, see [Sources with credentials](#sources-with-credentials).

If a publisher has allowed openLitfass to use their content despite a
reservation or a noindex, set `"ignoreTdm": true` or
`"ignoreNoindex": true` in the source file. Each override switches off only
its own signal; `robots.txt` and `auth` still apply.

The HTTP cache does not change this: the signals are checked on every
response, including one confirmed by `304 Not Modified`, and a blocked
response is removed from the cache.

## Recording permission

Keep a record of why a source may be used in its `permission` field: the
licence of the data, or who allowed what and when. openLitfass does not read
the field; it keeps the reason next to the override it justifies.

```json
{
  "name": "beispiel-verein",
  "type": "html",
  "url": "https://beispiel-verein.example/termine",
  "ignoreNoindex": true,
  "permission": "Allowed by the board (e-mail of 2026-12-01) despite meta robots noindex"
}
```

## Sources with credentials

Some publishers keep their feed behind a login and give openLitfass access
to it with credentials of its own. Try first to get a public feed or an iCal
export; credentials are for the cases where the publisher prefers to grant
access instead.

The source names an environment variable in `authEnv`. The credentials
themselves are never written into a source file or `instance.json`: instance
repositories are usually public. Each source can have its own variable.

```json
{
  "name": "veranstalter",
  "type": "ical",
  "url": "https://veranstalter.example/intern/termine.ics",
  "authEnv": "OL_AUTH_VERANSTALTER",
  "permission": "Login granted by the publisher (e-mail of 2026-12-15), for openLitfass only"
}
```

The variable holds the scheme, then the credentials:

| Value | Sent as |
|---|---|
| `basic:<user>:<password>` | `Authorization: Basic …` ([RFC 7617](https://www.rfc-editor.org/rfc/rfc7617)); the password may contain `:` |
| `bearer:<token>` | `Authorization: Bearer <token>` ([RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)) |

The scheme is required and case-insensitive. A value without one, such as a
bare `user:password`, is an error, so a token is never mistaken for a user
name. A trailing line break is dropped.

Rules:

- **Names start with `OL_AUTH_`**, followed by `A`–`Z`, `0`–`9` and `_`.
  Source files may come from contributors; the prefix keeps them from
  naming any other variable of the environment, such as a CI token.
- **https only.** A source with `authEnv` needs an `https://` URL; the
  source file is rejected otherwise.
- **Only to the source's host.** The credentials go only with requests to
  the exact host and port of the source's `url`. A redirect, a
  `nextPath` page or a link collected by a [step](?page=source-types#steps)
  that leads to another host, `www.` twin included, goes without them.
  `robots.txt` and `tdmrep.json` are requested without them too.
- **Never stored or shown.** Requests with credentials bypass the
  [HTTP cache](#http-cache). The value appears in no log line, error or
  source `status`; they show only the variable's name.
- **No fetch without them.** If the variable is not set, empty or not in
  one of the formats above, the source fails with a message that names the
  variable, and no request is made.
- **`401` or `403` with credentials** is a failure, not a block: the status
  says *credentials rejected*, and the events of the last successful run
  stay. Check the value with the publisher. If the answer came from a host
  the credentials are not sent to, the message says so.

The opt-out signals still apply: `robots.txt`, TDM reservations and
noindex are checked as for any other source, unless the publisher's grant
covers them as well ([overrides](#other-opt-out-signals)).

Record the grant in `permission`: who granted access, when and for what.
How to pass the variable to the container:
[Credentials in GitHub Actions](?page=setup#credentials-for-sources) and
[Environment variables](?page=configuration#environment-variables).

The [config UI](https://config.openlitfass.org) has a field for the
variable's name; its test mode cannot fetch with credentials.

## Request throttling

openLitfass keeps its load on each site low, for every source and without
any setting:

- **One request at a time per host.** Sources on the same site never fetch
  in parallel; a request counts until its response has been read. Sources
  of different sites may run at the same time, at most four.
- **`Crawl-delay`.** If the site's `robots.txt` sets a `Crawl-delay` for
  `openLitfass` (or `*`), requests to that host start at least that many
  seconds apart, also across sources and redirects. Values above 60 seconds
  are treated as 60, with a log line. For sources with `steps` or `forEach`,
  the larger of `Crawl-delay` and
  [`requestDelaySeconds`](?page=source-types#request-pacing) applies.
- **Rate limits.** If a site answers `429 Too Many Requests`, or
  `503 Service Unavailable` with a `Retry-After` header, openLitfass does
  not retry. The source fails for that run, and no further requests go to
  that host in the same run. A later run asks again once `Retry-After` has
  passed (at most 24 hours). A `503` without `Retry-After` is an ordinary
  error.

A rate-limited source is a temporary problem, not an opt-out: unlike a
`robots.txt` block, it **keeps its events from the previous run**. The log
and `lastError` in its [status](#health-status) name the response, and the
metric `openlitfass_source_blocked{reason="rate-limit"}` is 1
([Monitoring](?page=monitoring#prometheus-metrics)).

A `Crawl-delay` wait counts against the source's time limit (`timeoutSeconds`,
default 20 seconds). If the next allowed start lies beyond it, the source
fails at once with a log line naming the delay; raise `timeoutSeconds` for
that source. With `requestDelaySeconds`, the wait comes before each request's
own time limit starts.

## HTTP cache

openLitfass keeps the last response of every source request in
`cache/http/` in the instance directory, together with its `ETag` and
`Last-Modified` headers. On the next run it sends them back
(`If-None-Match`, `If-Modified-Since`). If the server answers
`304 Not Modified`, the stored response is used and nothing is downloaded
again; the source is parsed as if it had been fetched in full. This saves
the publisher's bandwidth and yours.

- Only `GET` requests whose response carries `ETag` or `Last-Modified` are
  stored. Responses with `Cache-Control: no-store`, requests with
  credentials, and responses over 4 MiB are not: for those a conditional
  request saves little next to the disk space.
- The `robots.txt` check comes first: a [blocked](#user-agent-and-robotstxt)
  source is never served from the cache.
- A revalidation is still a request: [throttling](#request-throttling)
  (`Crawl-delay`, one request per host, rate limits) applies to it as well.
- Every entry is checked against a checksum when it is read. A damaged entry
  is deleted and the request is made in full.
- After a run in which every source was tried, entries that the run did not
  use are deleted, so the cache only holds what the sources currently fetch.
  After a run that ended at its time limit (`fetchTimeoutMinutes`), the
  sources that did not get their turn keep their entries; only entries that
  were not used for seven days are deleted.
- After every run, complete or not, the cache is kept below its size limit
  of 256 MiB: the entries used longest ago go first, those of the current
  run last. Set the limit in MiB with `"httpCacheMaxMB"` in
  [instance.json](?page=configuration#instancejson) or with
  `OL_HTTP_CACHE_MAX_MB`. If the responses of a single run alone exceed it,
  the log warns: raise the limit, or the next run downloads some of them in
  full again.
- The log says how many responses of a source came from the cache, and so
  does the metric `openlitfass_source_http_cache_hits`
  ([Monitoring](?page=monitoring#prometheus-metrics)).

The cache is on by default. Switch it off with `"httpCache": false` in
[instance.json](?page=configuration#instancejson), or with the environment
variable `OL_HTTP_CACHE=false`
([Environment variables](?page=configuration#environment-variables)). The
environment variable wins; if the two differ, the log says so.

`cache/` is neither published nor meant to be committed: add `cache/` to the
instance's `.gitignore`. `serve` keeps it in the mounted instance directory.
A GitHub Actions run starts from a fresh checkout, so the workflow restores
the cache with `actions/cache` before *Fetch events* (the example instance
does this):

```yaml
      - uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
        with:
          path: cache/http
          key: openlitfass-http-cache-${{ github.run_id }}
          restore-keys: openlitfass-http-cache-
```

How much the cache helps depends on the publishers' servers: many pages and
APIs send neither `ETag` nor `Last-Modified`, or a `Last-Modified` that is
always the current time. For those every run is a full download, as without
the cache.

## Private and internal addresses

A source URL is not the only address a source requests: a server can answer
with a redirect, a json source follows `nextPath`, and a source with steps
requests the links it collected from a page. Whoever controls a publisher's
feed could point one of these at a service that is only reachable from where
the instance runs – a cloud metadata endpoint, a router, an admin interface
in the same Docker network – and its answer would end up in the public
calendar.

openLitfass therefore refuses to connect to addresses that are not public:

- loopback (`127.0.0.0/8`, `::1`) and the unspecified address,
- private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`,
  `fc00::/7`),
- link-local addresses (`169.254.0.0/16`, `fe80::/10`),
- carrier-grade NAT (`100.64.0.0/10`) and multicast.

The check looks at the IP address the connection actually goes to, after the
host name was resolved. It applies to every request of a source, to each
redirect, and to the `robots.txt` and `tdmrep.json` requests. A host name
that resolves to an internal address is refused as well.

A refused request is an ordinary failure of the source, not an opt-out of
the publisher: the events of the previous run are kept
([Fault tolerance](#fault-tolerance)), and `status.lastError` names the
address:

```text
refusing to connect to 192.168.1.20: not a public address (loopback, private or link-local); set allowPrivateAddresses in instance.json or OL_ALLOW_PRIVATE_ADDRESSES=true if the source is in your own network
```

If a source really is in your own network (an intranet calendar, a service
in the same Compose project), allow it with `"allowPrivateAddresses": true`
in [instance.json](?page=configuration#instancejson) or with the environment
variable `OL_ALLOW_PRIVATE_ADDRESSES=true`
([Environment variables](?page=configuration#environment-variables)). The
environment variable wins; if the two differ, the log says so. The switch
applies to all sources of the instance, so only set it when you trust every
publisher among them not to point at your internal services.

With an HTTP proxy configured (`HTTP_PROXY`, `HTTPS_PROXY`), openLitfass
connects to the proxy only: the proxy's address is checked, and the proxy
decides which targets can be reached.

## Health status

Every fetch attempt writes a `status` block back into the source's own file:

```json
"status": {
  "lastAttempt": "2026-07-13T08:00:12Z",
  "lastSuccess": "2026-07-06T08:00:09Z",
  "lastError": "fetch https://example.org/feed.xml: unexpected status 404 Not Found"
}
```

- `lastAttempt`: the last attempt, successful or not.
- `lastSuccess`: the last **successful** fetch. A failure does not update it,
  so it shows how long a source has been broken.
- `lastError`: the error of the last attempt; absent on success.

A source that broke silently (a redesign breaks the mapping, a feed moves)
shows up in `git diff` of the source file, without searching CI logs. The
workflow commits the status together with the data.

> **Note:** when the status is written back, the file is re-serialised: the
> fields appear in a fixed order and **unknown keys are removed**. Keep notes
> about a source in a separate file, not in unknown JSON fields.

To pause a source, set `"disabled": true`: no fetch attempt and no status
update take place until you remove it.

## Fault tolerance

A single broken source never breaks the run:

- each source has its own timeout (20 seconds, `timeoutSeconds` raises it),
  and up to four hosts are fetched at the same time, so a hanging server
  does not use up the time of the others;
- once a source of a host runs into its timeout, the host's remaining
  sources are skipped for that run: they fail with a log line
  (`skipped: … did not answer source … in time earlier in this run`), count
  as failed in the [status](#health-status) and the metrics, and keep their
  events from the previous run; the next run tries the host again;
- a response may be at most 16 MiB, counted after decompression; a larger
  one is an error of that source and nothing of it is read into memory;
- what one source contributes to a run is limited
  ([Limits per source](#limits-per-source));
- a crash inside a source (a panic caused by unexpected data) becomes a
  logged error of that source;
- a source that fails keeps its events from the previous run, unless its
  publisher blocked it ([robots.txt](#user-agent-and-robotstxt) or
  [another opt-out](#other-opt-out-signals));
- events without a title or with an implausible date are dropped with a
  warning;
- if **all** sources fail, `data/events.json` is left untouched instead of
  being overwritten with an empty list.

More in [How it works](?page=architecture#fault-tolerance).

## Limits per source

The size limit bounds what is read from a source, not what it turns into: a
small response can describe hundreds of thousands of items, a recurring
calendar entry can stand for thousands of dates, and one over-long field
ends up in the `data/events.json` that every visitor downloads. So each
source is limited in what it contributes to a fetch run. No ordinary
source comes near these limits. A source over a limit is either cut or
fails; the run and the other sources go on either way.

| Limit | Value | Over the limit |
|---|---|---|
| Events of one source in a run, after the [filters](#filters) | `maxEventsPerSource`, default 5,000 | cut: the events with the earliest dates are kept |
| Items of one source in a run, before the filters (including past dates and items that are dropped later; for sources with steps across all requests) | ten times `maxEventsPerSource` | the source fails |
| Size of one response | 1,000,000 JSON values, 1,000,000 XML tags, 250,000 HTML tags, 500,000 iCal lines | the source fails |
| Title | 300 characters | cut |
| Description | 1,200 characters | cut, ends in "…" |
| Location name, organiser, place | 200 characters | cut |
| Address | 300 characters | cut |
| Category name | 100 characters, 20 categories per event | cut |
| Link, image address | 2,048 bytes | the field is dropped |
| New categories from one source in a run | 50 | further unknown categories become the fallback category |

A source that fails keeps its events from the previous run, like after any
other error, and shows the reason in its [health status](#health-status).
Cuts are logged with one line per source and run:

```text
source "big-calendar": 7312 events, keeping the 5000 with the earliest dates (maxEventsPerSource)
```

`maxEventsPerSource` in `instance.json` (or `OL_MAX_EVENTS_PER_SOURCE`)
raises or lowers the event limit for all sources of the instance; the item
limit follows it. The other limits are fixed. Events from the
[inbox](?page=inbox) are written by the instance's own editors and are not
limited.

## Sources that need code

Formats that fit none of the types (login forms, POST requests, APIs with
other authentication than Basic or Bearer) need a small Go implementation
in the core. That is the exception; see
[Development](?page=development#a-source-with-custom-go-code).
