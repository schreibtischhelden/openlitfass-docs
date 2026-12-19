# Places

An optional `places.json` in the instance adds a tab **"Orte"** (places) next
to "Termine" (events): sights, parks, venues, meeting points, markets, the
things in a neighbourhood that have no date. Each place lists the upcoming
events held there. Without `places.json`, the tab is hidden. The
[config UI](https://config.openlitfass.org/?page=places) edits `places.json`
with a form.

## places.json

```json
{
  "types": [
    { "name": "Kultur & Bühne", "icon": ["M…"] },
    { "name": "Park", "icon": ["M…"] }
  ],
  "places": [
    {
      "id": "theater-im-delphi",
      "name": "Theater im Delphi",
      "type": "Kultur & Bühne",
      "description": "Theater in einem ehemaligen Stummfilmkino.",
      "address": "Gustav-Adolf-Straße 2, 13086 Berlin",
      "lat": 52.5519,
      "lon": 13.4312,
      "url": "https://theater-im-delphi.de",
      "openingHours": "Kasse eine Stunde vor Vorstellungsbeginn",
      "season": "",
      "hours": "Tu-Sa 18:00-23:00; PH off",
      "match": ["Delphi"],
      "refs": ["osm:way/123456"],
      "origin": {
        "hours": { "name": "OpenStreetMap", "url": "https://www.openstreetmap.org/way/123456", "checked": "2026-11-22" }
      }
    }
  ],
  "publicHolidays": "feiertage"
}
```

| Field | Meaning |
|---|---|
| `types` | the place types, with icons as in [categories.json](?page=categories#categoriesjson); their order is the order of the type chips |
| `id` | required; lower-case letters, digits and hyphens; part of the URL |
| `name` | required |
| `type` | required; one of the `types` |
| `description`, `address`, `url` | shown on the place page; `url` must be a plain `http` or `https` address without user information (`user:pass@host`), otherwise the file is rejected |
| `lat`, `lon` | coordinates for the map link, the map snippet and the [`area`](?page=sources#area) of sources |
| `openingHours`, `season` | free text |
| `hours` | opening hours in OpenStreetMap syntax, see [Opening hours](#opening-hours) |
| `match` | terms that link events by their location; default: the name |
| `refs` | further identifiers of the place, see below |
| `origin` | where single details come from, see [Sources of place details](#sources-of-place-details) |
| `publicHolidays` | top level: the day list in `holidays.json` that `PH` in `hours` stands for |

`build-site` checks the file and writes `data/places.json`. A broken
`places.json` stops the build with an error that names the problem.

## The place page

The *Orte* view lists the places by type, with type chips as a filter. Each
place page shows the description, the address with a map link
(OpenStreetMap, at `lat`/`lon` if given), the map snippet, opening hours,
season, website, a share button and the **upcoming events held there**.

## Opening hours

`hours` holds a place's opening hours in a subset of the OpenStreetMap
[`opening_hours`](https://wiki.openstreetmap.org/wiki/Key:opening_hours)
syntax, so values can often be copied from OpenStreetMap:

```json
"hours": "Apr-Sep Mo-Fr 09:00-17:30; Oct-Mar Mo-Fr 09:00-16:30; Sa,Su,PH 09:00-16:00; Dec 24-26 off"
```

Rules are separated by `;`. A later rule replaces earlier ones on the days it
applies to, so exceptions go last. A rule that follows a time span after `,`
adds to the earlier ones instead (`Mo-Fr 10:00-12:00, We 14:00-18:00`). Each
rule is `[year] [dates] [weekdays] [times] [modifier] [comment]`:

| Part | Examples |
|---|---|
| weekdays | `Mo`, `Mo-Fr`, `Fr-Mo`, `Sa,Su`; `PH` for public holidays |
| times | `09:00-18:00`, `10:00-13:00,14:00-18:00`, `22:00-02:00` (past midnight), `24/7` |
| dates | `Jul`, `Apr-Sep`, `Oct-Mar` (across the new year), `Dec 24`, `Dec 24-26`, `Dec 24-Jan 02`, `Apr 15-Sep 30` |
| year | `2026 Dec 31 10:00-14:00`: only in that year |
| modifier | `off` or `closed`, `open`, `unknown` |
| comment | `"nach Vereinbarung"` |

A rule without weekdays applies every day; one without times means open all
day. Days that no rule covers are closed. Hours with only a comment
(`"nach Vereinbarung"`) count as unknown.

Not supported: school holidays (`SH`), sunrise and sunset, week numbers, the
n-th weekday of a month (`Su[1]`), open ends (`+`), fallback rules (`||`),
`easter` and year ranges (a date range across one new year is fine:
`2026 Dec 24-2027 Jan 02 off`). `build-site` stops with an error that names
the place and the unsupported part. For such cases, describe the hours in
`openingHours` instead.

**Public holidays:** `PH` needs `"publicHolidays"` at the top level of
`places.json`, naming a [day list in holidays.json](?page=inbox#day-lists-holidaysjson)
(for example `"feiertage"`). `build-site` writes the days of that list for
this and the next year into the built site. Without `publicHolidays`, `PH` is
an error.

**Display:** the place page shows the hours as a week per season, with the
current season marked, and lines for exceptions such as `Dec 24-26 off`. The
app also shows whether the place is open now ("Jetzt geöffnet · bis 18:00
Uhr", "Geschlossen · öffnet morgen um 10:00 Uhr"), computed in the browser
in the instance's `timezone`. The static place page shows the week without
the live status. `openingHours` and `season` are still shown as before, for
example for notes such as "Kasse eine Stunde vor Vorstellungsbeginn".

## Sources of place details

`origin` says where a place's details come from, so visitors can judge how
reliable they are and where to check them. It maps a field name to its
source:

```json
"origin": {
  "hours": {
    "name": "OpenStreetMap",
    "url": "https://www.openstreetmap.org/way/123456",
    "checked": "2026-11-22",
    "unconfirmed": true
  },
  "openingHours": { "name": "Notice at the entrance", "checked": "2026-10-01" }
}
```

| Field | Meaning |
|---|---|
| key | the detail the source is for: `address`, `description`, `hours`, `openingHours`, `season` or `url` |
| `name` | required; the source, at most 100 characters |
| `url` | optional; a link to the source, an absolute `http` or `https` URL |
| `checked` | optional; the day (`YYYY-MM-DD`) the detail was last compared with the source |
| `unconfirmed` | optional; `true` marks a detail that nothing else backs up yet |

If several details share a source, repeat it for each of them. `build-site`
stops with an error that names the place and the key if the key is not one of
the above, the place has no value for that field, `name` is missing, `url` is
not an absolute `http(s)` URL or `checked` is not a valid date. `checked` may
not lie in the future; one day of tolerance (in the instance's `timezone`)
allows builds just after midnight or on runners in another time zone.

**Display:** the place page in the app and the static place page show a small
line under the detail, for example "Quelle: OpenStreetMap, geprüft am
22.11.2026", with the name linked to `url`. An `unconfirmed` detail is marked
"Unbestätigt" in front of it. Sources for the description and the website are
shown below the buttons ("Website – Quelle: …"). Prefer `unconfirmed` over
writing "not confirmed" into the text itself.

## Which place an event belongs to

`build-site` decides this for every event and writes the result as `placeId`
into the built site. The event details then link to the place ("Mehr über
diesen Ort"), and the place lists the event. In this order:

1. **Explicit reference** from the source: the event's own reference
   (mapping rule `placeRef`, or `"place"` in an inbox file), otherwise
   `"place"` in the source file. A reference is a place's `id` or one of its
   `refs`.
2. **Match terms:** the first place (in file order) one of whose `match`
   terms occurs in the event's location name or address, ignoring case and
   accents (ß = ss).
3. Otherwise the event has no place.

Choose match terms that are specific enough: `"Antonplatz"` would also catch
every event at "Antonplatz 1". When two places share an address (a workshop
inside a community centre), use explicit references instead.

A reference that no place has is logged as a warning, and the event falls
back to the match terms.

## References (refs)

`refs` are further identifiers of a place, typically its entry in another
directory:

- `osm:way/20130679` (OpenStreetMap)
- `vow:5809` (offene-werkstaetten.org)
- `geoportal:…`

The prefix is a convention; openLitfass does not interpret it. Refs are
compared exactly and must be unique: a ref used by two places, or equal to a
place's `id`, is an error.

Refs let sources with many venues point to the right place:

```json
"mapping": {
  "placeRef": { "template": "brotfabrik:{venue.id}" }
}
```

and give a future import a stable key against duplicates.

## Static place pages

With [static pages](?page=seo) enabled, `build-site` also writes
`orte/index.html` and `orte/<id>.html` (with a schema.org `Place` and the
upcoming events) and adds them to the sitemap. Hours with only weekdays and
times also become the place's schema.org `openingHours`.
