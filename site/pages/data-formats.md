# Data formats

`fetch` and `build-site` write JSON files that the front end reads. They are
also useful for anything else that wants the events of an instance: they are
public files of the built site, for example `https://weissens.ee/data/events.json`.

## events.json

```json
{
  "format": 1,
  "generatedAt": "2026-07-05T15:40:00Z",
  "events": [
    {
      "id": "flohmarkt-am-antonplatz-3f9a1b2c",
      "title": "Flohmarkt am Antonplatz",
      "description": "…",
      "category": "Markt",
      "date": "2026-07-07",
      "startTime": "10:00",
      "endTime": "16:00",
      "location": { "name": "Antonplatz", "address": "Antonplatz, 13086 Berlin" },
      "price": { "free": true, "amount": null },
      "organizer": "Kiezinitiative",
      "url": "https://example.org/flohmarkt",
      "image": "https://example.org/img/flohmarkt.jpg",
      "source": "kiezkalender",
      "sources": ["kiezkalender"],
      "ticketRequired": false,
      "registrationRequired": false,
      "familyFriendly": false,
      "cancelled": false,
      "place": "osm:way/123456"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `format` | version of this file format, currently `1`; missing in files written before v0.13.0, which are format 1 |
| `generatedAt` | time of the run; ignored by the front end |
| `id` | stable ID ([Event IDs](?page=architecture#event-ids)) |
| `title`, `description` | text; the description keeps its paragraphs |
| `category` | the main category ([Categories](?page=categories)) |
| `categories` | optional: every category of the event, translated with `categoryMap` ([several categories](?page=categories#several-categories-per-event)) |
| `date` | `YYYY-MM-DD`, in the instance's time zone |
| `startTime`, `endTime` | `HH:MM`, in the instance's time zone; empty start time = all-day |
| `location` | `name`, `address`, optionally `lat` and `lng` in degrees: from the source (iCalendar `GEO`) or, for an event taken over from another instance, from its place there |
| `price` | `free`, and the amounts in euros: `amount` (a price without a kind, `null` if not set), or `advance` (Vorverkauf) and `door` (Abendkasse), each left out if not set; never `amount` together with `advance`/`door`. `free: false` without any amount = unknown. Instances that [import](?page=source-types#openlitfass-instances) the file read all of them |
| `organizer`, `url` | optional |
| `image` | optional `https` URL of the image at the source (only for sources with `"images": true`) |
| `source` | the source whose version is shown |
| `sources` | all contributing sources, the shown one first |
| `aliases` | optional: earlier ids of events that a [fuzzy merge](?page=sources#differently-worded-titles) joined with this one; links to them lead here |
| `ticketRequired`, `registrationRequired`, `familyFriendly`, `cancelled` | always set |
| `postponed` | only present, as `true`, when the event was moved to another date ([Postponed events](?page=sources#postponed-events)); such an event is always also `cancelled` |
| `soldOut` | only present, as `true`, when the source reports the event as sold out ([Sold-out events](?page=sources#sold-out-events)) |
| `place` | optional place reference from the source |
| `imported` | only present, as `true`, on events taken over from another instance ([openLitfass instances](?page=source-types#openlitfass-instances)) that no other source of this instance reports |

Events are sorted by date and start time. Past events are not included.

`format` changes only when a change would make an older reader misread the
file, for example a field that changes its meaning. New optional fields
don't change it, so readers should ignore fields they don't know. An
instance that reads another instance's file refuses a newer format with an
error instead of guessing.

In the built site, `build-site` adds **`placeId`**, the resolved place
([Places](?page=places#which-place-an-event-belongs-to)). The file in the
instance's `data/` does not contain it.

## categories.json

```json
{
  "generatedAt": "2026-07-15T08:00:00Z",
  "categories": [
    { "name": "Kultur", "icon": ["M12 21a9 9 0 0 1 0 -18…", "…"] },
    { "name": "Kino", "group": "Kultur", "icon": ["…"] }
  ]
}
```

All categories of the instance's registry in its order, followed by unknown
categories found in the current events. `icon` holds SVG path data for a
24 × 24 box. Written from the same final event list as `events.json`, so the
two never diverge.

## sources.json

```json
{
  "generatedAt": "2026-11-23T20:37:46Z",
  "sources": [
    {
      "name": "brotfabrik",
      "label": "Brotfabrik",
      "homepage": "https://brotfabrik-berlin.de",
      "lastSuccess": "2026-11-23T20:37:32Z"
    }
  ]
}
```

The public part of the source files, for the "Quelle: …" line and the list of
sources on the About page. Feed URLs and errors are not included.

## places.json

The checked content of the instance's `places.json`, with `types` and
`places` as described in [Places](?page=places#placesjson). Written by
`build-site`, only if the instance has places.

## site.json

The content of `instance.json`, for the front end. Written by `build-site`.
If the instance has events, `feeds` lists the [calendar
feeds](?page=calendar-feeds), with paths relative to the site root:

```json
"feeds": {
  "all": "kalender/alle.ics",
  "categories": { "Natur & Umwelt": "kalender/kategorie/natur-umwelt.ics" },
  "places": "kalender/ort/",
  "events": "kalender/termin/"
}
```

`places` and `events` are directories: the feed of a place or event is
`<directory><id>.ics`. `places` is missing without places.

## iCalendar files

The feeds and the "In Kalender" files are iCalendar (RFC 5545), written by
`build-site`: [Calendar feeds](?page=calendar-feeds).
