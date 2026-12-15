# Configuration reference

An instance is configured by files in its directory and, when it runs as a
container, by environment variables. This page lists every setting.

The [config UI](https://config.openlitfass.org) builds the JSON files with
forms in the browser and can import an existing file to change it. It can
also load a whole instance, from its folder, a ZIP or a public git repository
(GitHub, Codeberg, GitLab, Forgejo or Gitea), and give it back as a ZIP.

| File | Purpose | Page |
|---|---|---|
| `instance.json` | name, texts, time zone, links | [below](#instancejson) |
| `sources/*.json` | one file per source | [Sources](?page=sources), [below](#source-files) |
| `inbox/*.json` | single events added by hand | [Event inbox](?page=inbox) |
| `categories.json` | categories and icons | [Categories](?page=categories) |
| `places.json` | optional: venues, parks, sights | [Places](?page=places) |
| `holidays.json` | optional: named day lists | [Event inbox](?page=inbox#day-lists-holidaysjson) |
| `site/` | styling, logo, icons, legal pages | [Theming](?page=theming) |

## instance.json

```json
{
  "name": "weissens.ee",
  "title": "weissens.ee – Events in Weißensee",
  "description": "Der Event-Kalender für Berlin-Weißensee.",
  "baseUrl": "https://weissens.ee",
  "timezone": "Europe/Berlin",
  "language": "de",
  "themeColor": "#17383D",
  "shortName": "weissens.ee",
  "about": "Paragraph 1 …\n\nParagraph 2 …",
  "imprintUrl": "impressum.html",
  "privacyUrl": "datenschutz.html",
  "submitUrl": "mailto:termine@weissens.ee",
  "issuesUrl": "https://github.com/weissensee/weissens.ee/issues"
}
```

| Field | Default | Meaning |
|---|---|---|
| `name` | required | short name; the wordmark in the header |
| `title` | `name` | the page `<title>` |
| `description` | – | `<meta name="description">` and link previews |
| `baseUrl` | – | public address of the site; needed for the sitemap and canonical URLs, and the fallback link (`baseUrl/#<id>`) for events without their own URL |
| `timezone` | `Europe/Berlin` | IANA time zone of all event times |
| `language` | `de` | `<html lang>` |
| `themeColor` | – | browser theme colour and PWA colours; also the background of the generated favicon |
| `shortName` | `name` | name below the app icon when installed (about 12 characters) |
| `about` | – | text of the About page; plain text, blank lines separate paragraphs |
| `imprintUrl` | – | legal notice (*Impressum*); absolute URL or a page in `site/` |
| `privacyUrl` | – | privacy policy; absolute URL or a page in `site/` |
| `submitUrl` | – | where people report a missing event ("Termin melden"): a form or a `mailto:` link |
| `issuesUrl` | – | the instance's own issue tracker for wrong events, missing sources or places |
| `staticPages` | `false` | static event and place pages, pre-rendered start page ([SEO](?page=seo)); `OL_STATIC_PAGES` overrides it |
| `sitemap` | `false` | `sitemap.xml` and `robots.txt`; needs `baseUrl` ([SEO](?page=seo)); `OL_SITEMAP_GENERATOR` overrides it |
| `embed` | `false` | `embed.html`, an event list for iframes on other websites ([Embedding](?page=embed)); `OL_EMBED` overrides it |
| `fetchIntervalMinutes` | `360` | `serve`: minutes between fetch runs; `0` = only serve; `OL_FETCH_INTERVAL` overrides it |
| `fetchTimeoutMinutes` | `5` | time limit of a whole fetch run; the sources run one after another, so raise it for many or paced (`requestDelaySeconds`) sources; `OL_FETCH_TIMEOUT` overrides it |
| `userAgentContact` | `baseUrl` | URL or `mailto:` address added to the [User-Agent](?page=sources#user-agent-and-robotstxt) of every source request, so site operators can see which instance fetches; `OL_USER_AGENT_CONTACT` overrides it |
| `httpCache` | `true` | keep source responses in `cache/http/` and ask the servers whether they changed ([HTTP cache](?page=sources#http-cache)); `OL_HTTP_CACHE` overrides it |
| `httpCacheMaxMB` | `256` | size limit of `cache/http/` in MiB; after every fetch run the entries used longest ago are deleted until it fits ([HTTP cache](?page=sources#http-cache)); `OL_HTTP_CACHE_MAX_MB` overrides it |
| `allowPrivateAddresses` | `false` | let sources connect to loopback, private and link-local addresses, for sources in your own network ([Private and internal addresses](?page=sources#private-and-internal-addresses)); `OL_ALLOW_PRIVATE_ADDRESSES` overrides it |
| `maxEventsPerSource` | `5000` | most events one source may contribute to a fetch run; a source with more keeps the ones with the earliest dates ([Limits per source](?page=sources#limits-per-source)); `OL_MAX_EVENTS_PER_SOURCE` overrides it |
| `maxConnections` | `256` | `serve`: most connections held open on the site's port at a time ([Connection limit](?page=setup#connection-limit)); `OL_MAX_CONNECTIONS` overrides it |
| `maxConnectionsPerClient` | `16` | `serve`: most connections one public client address may hold on the site's port while it is crowded; further ones get a `503` at once ([Connection limit](?page=setup#connection-limit)). `0` switches the limit off: set it behind Cloudflare, another CDN or a proxy on another host; `OL_MAX_CONNECTIONS_PER_CLIENT` overrides it |
| `publicHealthz` | `true` | `serve`: `/healthz` on the site's port; the image's health check keeps working without it ([Switching endpoints off](?page=monitoring#switching-endpoints-off)); `OL_PUBLIC_HEALTHZ` overrides it |
| `metrics` | `true` | `serve`: `/metrics` on the metrics port, if `OL_METRICS_ADDR` opens one ([Switching endpoints off](?page=monitoring#switching-endpoints-off)); `OL_METRICS` overrides it |
| `detailedStatus` | `true` | `serve`: the detailed `/healthz` on the metrics port, if `OL_METRICS_ADDR` opens one ([Switching endpoints off](?page=monitoring#switching-endpoints-off)); `OL_DETAILED_STATUS` overrides it |
| `showVersion` | `false` | show the running openLitfass version in the footer ([Version in the footer](?page=updating#version-in-the-footer)) |
| `fuzzyMerge` | `false` | also merge events from different sources whose titles are worded differently ([Differently worded titles](?page=sources#differently-worded-titles)) |

The About page always links the openLitfass issue tracker for problems with
the software. `issuesUrl` adds the instance's tracker for problems with its
content. If it is a GitHub URL ending in `/issues`, the page links straight to
the issue forms `bug.yml` and `feature.yml`, so add them to the instance's
`.github/ISSUE_TEMPLATE/` (copy them from the core and adapt the wording).

## Source files

Common fields are explained in [Sources](?page=sources#fields-for-every-source),
type-specific ones in [Source types](?page=source-types).

| Field | Types | Meaning |
|---|---|---|
| `type` | all | `rss`, `json`, `ical`, `html`, `wcs`, `openlitfass` |
| `url` | all | feed, API, page, or site base URL (`wcs`, `openlitfass`) |
| `preset`, `params` | all | [preset](?page=source-types#presets) and its parameters |
| `name` | all | identifier; default: file name |
| `label` | all | display name |
| `homepage` | all | organiser's website |
| `priority` | all | merge priority, default `0` |
| `disabled` | all | skip the source |
| `daysAhead` | all | time window in days |
| `categorySeparator` | all | split the source's category value into [several categories](?page=categories#several-categories-per-event) |
| `categoryFilter` | all | `{ "deny", "allow", "include", "exclude" }`, by the source's category names ([details](?page=categories#filtering-by-category)) |
| `categoryAttributes` | all | `{ "Kinder": { "familyFriendly": true } }`, attributes by source category |
| `categoryMap` | all | source category → instance category |
| `categoryRules` | all | `[{ "field": …, "regex": …, "category": … }]`, first match wins |
| `categories` | all | deprecated: category allowlist, use `categoryFilter` |
| `include`, `exclude` | all | `[{ "field": …, "regex": … }]`; the field `category` is deprecated |
| `area` | all | `{ "lat": …, "lng": …, "radiusKm": … }`, keep only events within the radius ([details](?page=sources#area)) |
| `place` | all | place `id` or ref for every event |
| `familyFriendly` | `ical`, `wcs` | every event is family-friendly |
| `organizer` | `ical`, `wcs` | organiser if the source has none |
| `locationDefault` | `ical`, `wcs` | `"Venue, Street 1, 12345 City"` |
| `icalUTCAs` | `ical` | `"+01:00"` or `"local"` for exporters that mark local times as UTC |
| `itemsPath` | `json` | dot path to the array of items |
| `nextPath` | `json` | dot path to the next page's URL |
| `maxPages` | `json` | page limit, default `10` |
| `steps` | all but `wcs` | [requests before the main one](?page=source-types#steps) that collect variables |
| `forEach` | all but `wcs` | repeat the main request per value, batch or [month](?page=source-types#month-paged-exports) |
| `maxRequests` | all but `wcs` | request limit for `forEach`, default `20` |
| `timeoutSeconds` | all | time limit of the source, default `20`, at most `180`; per request with `requestDelaySeconds` |
| `requestDelaySeconds` | all but `wcs` | [minimum time between requests](?page=source-types#request-pacing) of a source with `steps` or `forEach` |
| `ignoreRobots` | all | skip the [robots.txt check](?page=sources#user-agent-and-robotstxt); only with the publisher's permission |
| `ignoreTdm` | all | skip the [TDM reservation check](?page=sources#other-opt-out-signals); only with the publisher's permission |
| `ignoreNoindex` | all | skip the [noindex/noarchive check](?page=sources#other-opt-out-signals); only with the publisher's permission |
| `permission` | all | note on why the source may be used; [not read by openLitfass](?page=sources#recording-permission) |
| `authEnv` | all | name of the environment variable (`OL_AUTH_…`) holding the credentials the publisher granted, `https` URLs only; never the credentials themselves ([details](?page=sources#sources-with-credentials)) |
| `itemSelector` | `html` | CSS selector of one event |
| `sectionSelector` | `html` | headings that group events |
| `extract` | `html` | named values per event |
| `mapping` | `rss`, `json`, `html` | [field mapping](?page=field-mapping) |
| `wcsTypeIds` | `wcs` | plugin type IDs to request |
| `status` | all | written by the pipeline; do not edit |

## Environment variables

All variables start with `OL_`. Optional features are off by default. Most
variables have a matching command-line flag.

| Variable | Flag | Default | Meaning |
|---|---|---|---|
| `OL_INSTANCE_DIR` | argument | `.` (image: `/instance`) | instance directory |
| `OL_WEB_DIR` | `-web` | `/opt/openlitfass/web` (set in the image) | core front end |
| `OL_FETCH_INTERVAL` | `-interval` | `instance.json` `fetchIntervalMinutes` (`6h`) | `serve`: fetch interval (`30m`, `2h`, …); `0` = only serve |
| `OL_FETCH_TIMEOUT` | – | `instance.json` `fetchTimeoutMinutes` (`5m`) | `fetch`, `serve`: time limit of a whole fetch run (`10m`, `90s`, …) |
| `OL_LISTEN_ADDR` | `-addr` | `:8080` | `serve`: listen address |
| `OL_METRICS_ADDR` | `-metrics-addr` | empty | `serve`: address for `/metrics` and the detailed `/healthz`, for example `:9090`; do not make it public. Empty: neither is served ([Monitoring](?page=monitoring)) |
| `OL_HEALTH_ADDR` | `-health-addr` | empty (image: `127.0.0.1:8081`) | `serve`: address (`host:port`) for a second `/healthz` that is not part of the [connection limit](?page=setup#connection-limit); the image's `HEALTHCHECK` uses it. Empty: only the site's own `/healthz` ([Health endpoint](?page=monitoring#health-endpoint)) |
| `OL_PUBLIC_DIR` | `-public` | `<instance>/.openlitfass-serve` | `serve`: build directory |
| `OL_STATIC_PAGES` | `-static-pages` | `instance.json` `staticPages` (`false`) | static event and place pages, pre-rendered start page ([SEO](?page=seo)) |
| `OL_SITEMAP_GENERATOR` | `-sitemap` | `instance.json` `sitemap` (`false`) | `sitemap.xml` and `robots.txt`; needs `baseUrl` ([SEO](?page=seo)) |
| `OL_EMBED` | `-embed` | `instance.json` `embed` (`false`) | `embed.html`, an event list for iframes on other websites ([Embedding](?page=embed)) |
| `OL_HTTP_CACHE` | – | `instance.json` `httpCache` (`true`) | `fetch`, `serve`: HTTP cache on or off ([HTTP cache](?page=sources#http-cache)) |
| `OL_HTTP_CACHE_MAX_MB` | – | `instance.json` `httpCacheMaxMB` (`256`) | `fetch`, `serve`: size limit of the HTTP cache in MiB ([HTTP cache](?page=sources#http-cache)) |
| `OL_USER_AGENT_CONTACT` | – | `instance.json` `userAgentContact` (`baseUrl`) | `fetch`, `serve`: contact in the [User-Agent](?page=sources#user-agent-and-robotstxt), for example when a fork or a hosting service runs the fetch |
| `OL_ALLOW_PRIVATE_ADDRESSES` | – | `instance.json` `allowPrivateAddresses` (`false`) | `fetch`, `serve`: sources may connect to loopback, private and link-local addresses ([Private and internal addresses](?page=sources#private-and-internal-addresses)) |
| `OL_MAX_EVENTS_PER_SOURCE` | – | `instance.json` `maxEventsPerSource` (`5000`) | `fetch`, `serve`: most events one source may contribute to a run ([Limits per source](?page=sources#limits-per-source)) |
| `OL_MAX_CONNECTIONS` | – | `instance.json` `maxConnections` (`256`) | `serve`: most connections held open on the site's port at a time ([Connection limit](?page=setup#connection-limit)) |
| `OL_MAX_CONNECTIONS_PER_CLIENT` | – | `instance.json` `maxConnectionsPerClient` (`16`) | `serve`: most connections one public client address may hold on the site's port while it is crowded; `0` switches the limit off, needed behind Cloudflare, another CDN or a proxy on another host ([Connection limit](?page=setup#connection-limit)) |
| `OL_PUBLIC_HEALTHZ` | – | `instance.json` `publicHealthz` (`true`) | `serve`: `/healthz` on the site's port ([Switching endpoints off](?page=monitoring#switching-endpoints-off)) |
| `OL_METRICS` | – | `instance.json` `metrics` (`true`) | `serve`: `/metrics` on the metrics port ([Switching endpoints off](?page=monitoring#switching-endpoints-off)) |
| `OL_DETAILED_STATUS` | – | `instance.json` `detailedStatus` (`true`) | `serve`: the detailed `/healthz` on the metrics port ([Switching endpoints off](?page=monitoring#switching-endpoints-off)) |
| `OL_UPDATE_CHECK` | – | `true` | `fetch`, `serve`: look for a newer release and log it ([Update check](?page=updating#update-check)) |
| `OL_AUTH_<NAME>` | – | – | `fetch`, `serve`: credentials of a source that names the variable in `authEnv`, as `basic:<user>:<password>` or `bearer:<token>`; one variable per source ([Sources with credentials](?page=sources#sources-with-credentials)) |

Invalid values (`OL_STATIC_PAGES=yes`, `OL_FETCH_INTERVAL=6`) are ignored
with a log line, and the value from `instance.json` or the default applies.
Booleans accept `true`/`false` and `1`/`0`; durations need a unit; the two
limits need a whole number of at least 1.

## Precedence

These settings can be set both in `instance.json` and as an `OL_` variable:
static pages, sitemap, embedding, fetch interval, fetch timeout, HTTP cache,
User-Agent contact, private addresses, events per source and connections. Each command takes the first of these that is set:

1. the command-line flag (`-static-pages`, `-sitemap`, `-embed`, `-interval`);
2. the `OL_` variable (set means not empty);
3. the field in `instance.json`;
4. the default.

The environment wins so that one Compose file can align several instances,
while each `instance.json` holds the rest. When a variable and
`instance.json` both set a value and the two differ, the log shows a
warning naming both values and the one in effect. Every command also logs
one line with the effective values and where each comes from:

```text
settings: static pages true (instance.json staticPages), sitemap true (OL_SITEMAP_GENERATOR), fetch interval 6h0m0s (default), fetch timeout 5m0s (default), http cache true (default), user-agent contact "https://weissens.ee" (instance.json baseUrl)
```

The image sets none of these variables itself, so an instance that sets
them only in `instance.json` gets its own values. The other variables
(directories and listen addresses) stay environment-only; content fields
such as `name` and `timezone` stay in `instance.json`.

## Commands

The image contains three commands. Without arguments it runs
`serve /instance`.

### fetch

```sh
fetch [instance-dir]
```

Fetches all sources and the inbox and writes `data/events.json`,
`data/categories.json` and `data/sources.json`. It also writes the `status` of
each source and deletes expired inbox files. It writes nothing while there is
no active source and no inbox event, and it never replaces existing data with
an empty list.

### build-site

```sh
build-site [-web dir] [-out dir] [-static-pages] [-sitemap] [-embed] [instance-dir]
```

Builds the static site into `-out` (default `<instance>/public`) from the
core front end, the instance's `site/` and `data/`. It empties the output
directory first, but only if it created it itself (marker file
`.openlitfass-build`).

### serve

```sh
serve [-addr :8080] [-interval 6h] [-metrics-addr addr] [-health-addr addr] [-public dir] [-web dir] [-static-pages] [-sitemap] [-embed] [instance-dir]
```

Fetches and builds in a loop and serves the site and a minimal `/healthz`;
with `-metrics-addr`, `/metrics` and the detailed `/healthz` on that
address; with `-health-addr`, the minimal `/healthz` on that address as
well.
See [Setup](?page=setup#run-as-a-container) and [Monitoring](?page=monitoring).

### Running the commands in the image

```sh
docker run --rm -v "$PWD:/instance" -w /instance ghcr.io/schreibtischhelden/openlitfass:0.4 fetch .
docker run --rm -v "$PWD:/instance" -w /instance ghcr.io/schreibtischhelden/openlitfass:0.4 build-site -out public .
```
