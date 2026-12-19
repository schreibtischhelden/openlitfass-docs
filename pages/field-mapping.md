# Field mapping

`rss`, `json` and `html` sources describe in a `mapping` object how one item
of the source becomes an event. `ical` and `wcs` sources need no mapping.

```json
"mapping": {
  "title": { "path": "name" },
  "start": { "path": "startDateTime", "format": "RFC3339" },
  "locationAddress": { "template": "{venue.address}, {venue.zip} {venue.city}" },
  "price": { "amountPath": "cost", "unknownIfMissing": true }
}
```

## Rules

Each entry in `mapping` is a rule with these fields:

| Field | Meaning |
|---|---|
| `path` | where the value comes from: dot path into the JSON item (`location.title`, `tags.0`), RSS tag name, or `extract` name |
| `template` | instead of `path`: combine several values, `"{street}, {zip} {city}"` |
| `regex` | extract part of the value |
| `format` | `start` and `end` only: time layout for parsing |
| `default` | used when `path` or `template` yields nothing |
| `equals` | attribute rules only: texts that count as true |

### Paths

- **JSON:** dot path into one item; numbers index arrays (`tags.0` is the
  first tag). `itemsPath` in the source file selects the array of items.
- **RSS:** the lower-case tag name of a child of `<item>`, without namespace
  (`content:encoded` → `encoded`).
- **HTML:** a name defined in `extract`, or `section` with
  `sectionSelector`.

### Templates

`template` replaces every `{dot.path}` with its value and tidies separators
next to empty values: if the street is missing,
`"{street}, {zip} {city}"` gives "13086 Berlin", not ", 13086 Berlin".
`{a|b}` takes the first non-empty value, for example `{beginn|einlass}`.

### Extracting with regex

`regex` is applied to the value from `path` or `template` (Go syntax) and
yields:

1. the group named `value`, if there is one: `"Beginn (?P<value>\\d{2}:\\d{2})"`;
2. otherwise **all non-empty groups**, joined with spaces;
3. without groups, the whole match;
4. without a match, nothing, and `default` applies.

Rule 2 makes alternatives possible: `(\d+)\s*€|Eintritt (frei)` gives "27"
or "frei". It also combines parts from different fields, for example the
date from the title and the time from the text:

```json
"start": {
  "template": "{title} | {encoded}",
  "regex": "(?s)(\\d{1,2}\\.\\d{1,2}\\.\\d{2,4}).*?[|](?:.*?(\\d{1,2}(?::\\d{2})?)\\s*Uhr)?",
  "format": "2.1.06 15:04|2.1.06 15|2.1.06"
}
```

For "21.11.26 Jazz … | &lt;h4&gt;20 Uhr, Aula&lt;/h4&gt;…" this yields
"21.11.26 20"; without a time, the event is all-day. `[|]` instead of `\|`
saves one level of escaping in JSON. The same rules apply to `regex` in the
`extract` block of HTML sources.

## Target fields

All target fields are optional, but an event needs at least a title and a
date.

| Field | Content |
|---|---|
| `sourceId` | stable ID within the source, for example the RSS `guid` |
| `title` | title |
| `description` | description; paragraphs are kept, truncated at 1,200 characters |
| `category` | category, translated with `categoryMap` ([Categories](?page=categories)) |
| `organizer` | organiser |
| `url` | link to the event; only plain `http`/`https` URLs (or `mailto:`) are kept, a link with user information such as `https://user:pass@host/` is dropped and the event falls back to its own page |
| `image` | URL of the event image; kept only with `"images": true` on the source ([Event images](?page=sources#event-images)) |
| `locationName`, `locationAddress` | venue and address |
| `locationLat`, `locationLng` | coordinates of the venue in decimal degrees, for [`area`](?page=sources#area) ([Coordinates](#coordinates)) |
| `placeRef` | place reference for sources with several venues ([Places](?page=places)) |
| `start`, `end` | timestamps with `format` (recommended) |
| `date`, `startTime`, `endTime` | alternatively the parts, already as `YYYY-MM-DD` and `HH:MM` |
| `price` | [price object](#price) |
| `ticketRequired`, `registrationRequired`, `familyFriendly`, `cancelled`, `postponed`, `soldOut` | [attribute rules](#attributes) |

**Text is always cleaned:** HTML tags are removed, entities decoded
(`&#8211;` → `–`), soft hyphens and zero-width characters removed and
whitespace collapsed.

## Coordinates

`locationLat` and `locationLng` give the event its own coordinates, so
[`area`](?page=sources#area) doesn't need a place in `places.json` for it:

```json
"locationLat": { "path": "venue.geo.lat" },
"locationLng": { "path": "venue.geo.lng" }
```

- The value may be a JSON number or text with a decimal point (`"52.553"`).
  A decimal comma (`52,553`) is not read. `regex` picks the value out of
  longer text, for example the latitude out of a map link with
  `"regex": "q=(-?[\\d.]+),"`.
- In RSS, a tag such as `<geo:lat>` has the path `lat`. In HTML, extract
  the values first, for example `"lat": { "attr": "data-lat" }`.
- The values count only as a pair: latitude between −90 and 90, longitude
  between −180 and 180, and not both 0. Otherwise the event has no
  coordinates of its own, as with an invalid iCalendar `GEO`.

## Times

The recommended way is `start` (and optionally `end`) with a `format`. The
timestamp is parsed and converted into the instance's time zone
(`instance.json` → `timezone`); `date`, `startTime` and `endTime` are derived
from it. This works for timestamps with an explicit offset and for "naive"
local times.

`format` is a Go reference layout or one of the aliases:

| Alias | Layout | Typical source |
|---|---|---|
| `RFC3339` | `2006-01-02T15:04:05Z07:00` | JSON APIs |
| `RFC1123Z` | `Mon, 02 Jan 2006 15:04:05 -0700` | RSS `pubDate` |
| `RFC1123` | `Mon, 02 Jan 2006 15:04:05 MST` | RSS |

A Go layout writes the reference time *Mon Jan 2 15:04:05 2006* in the form
the source uses: `02.01.2006 15:04` for "21.11.2026 20:00",
`2 Jan 2006` for "21 Nov 2026".

- **Several layouts** are separated with `|` and tried in order:
  `"2 Jan 2006 15:04|2 Jan 2006"`. If only a layout without a time matches,
  the event is all-day.
- **German month names** and abbreviations ("Nov.", "März", "Dezember") are
  understood in layouts with month names.
- **Without a year** (`"2.1. 15:04"` for "Fr | 20.11."), the nearest year is
  used: the current year, unless the date is more than a month in the past,
  then the next year.

If a source already delivers `date` (`YYYY-MM-DD`), `startTime` and `endTime`
(`HH:MM`) separately in exactly this form, map them directly; they are taken
over without conversion.

## Price

`price` is an object of its own:

| Field | Meaning |
|---|---|
| `amountPath` | path to the amount in euros, also as text; `0` or missing = free |
| `amountRegex` | extract the amount from free text at `amountPath` |
| `freePath` | path to an explicit Boolean; takes precedence |
| `unknownIfMissing` | `true`: a missing amount means "price unknown" instead of free |
| `advancePath`, `advanceRegex` | advance-sale price (Vorverkauf), like `amountPath`/`amountRegex` |
| `doorPath`, `doorRegex` | box-office price (Abendkasse), like `amountPath`/`amountRegex` |

Free text, for example "Eintritt frei" or "12,50 €":

```json
"price": {
  "amountPath": "costs",
  "amountRegex": "(?i)eintritt\\W{0,3}(frei)|(\\d+(?:,\\d+)?)\\s*€",
  "unknownIfMissing": true
}
```

"frei" counts as free; no match counts as missing. Use `unknownIfMissing` for
sources that leave the price out when they do not know it; otherwise those
events would show as free.

### Advance and door prices

`amountPath` is a price without a kind; the calendar shows it as "12 €".
When a source says which price it gives, map the advance-sale and
box-office prices instead. The calendar then shows "VVK 11,34 € · AK 15 €",
or only the one that is known:

```json
"price": {
  "advancePath": "vvk",
  "advanceRegex": "(\\d+(?:[.,]\\d+)?)",
  "doorPath": "ak",
  "doorRegex": "(\\d+(?:[.,]\\d+)?)",
  "unknownIfMissing": true
}
```

- An event has either the price without a kind or advance and door prices.
  If a mapping sets `amountPath` next to `advancePath` or `doorPath`, only
  the advance and door prices are used, and every run logs a warning for
  the source.
- A price of `0` next to a price above `0` means "not given", not free:
  some pages show "Abendkasse 0,00 €" when there is only an advance sale.
  The event is free only when every price found is `0`, or `freePath` says
  so.
- Without a regex, a value that is not a number (such as "Ausverkauft")
  counts as missing. With a regex, an extracted text that is not a number
  ("frei") counts as `0`.
- `unknownIfMissing` and `freePath` work as for `amountPath`. If `freePath`
  is `false` and no price is found, the price is unknown.

## Attributes

`ticketRequired`, `registrationRequired`, `familyFriendly`, `cancelled`,
`postponed` and `soldOut` read the value at `path` as a Boolean. With
`equals`, they are true when the value matches one of the texts instead
(case-insensitive, separated by `|`):

```json
"cancelled": { "path": "status", "equals": "cancelled|canceled" },
"postponed": { "path": "status", "equals": "verschoben" },
"soldOut": { "path": "status", "equals": "ausverkauft" },
"registrationRequired": { "path": "meta.anmeldung" }
```

Several rules may read the same value. For an HTML source, a status in an
attribute of the item itself is extracted without a selector, for example
`"status": { "attr": "data-status" }` for `<li class="card-event"
data-status="ausverkauft">`.

If `path` is missing or does not resolve, the attribute is `false`. A
postponed event is always also cancelled. Cancellations and postponements
are also detected from markers in the title, see
[Cancelled events](?page=sources#cancelled-events); a sold-out event is
only detected by its rule.

## Testing a mapping

1. Look at the raw data first:

   ```sh
   curl -sL "https://example.org/api/events" | python3 -m json.tool | head -50
   ```

2. Run `fetch` against the instance (see
   [Development](?page=development#running-locally)) and check the source's
   `status` and its events in `data/events.json`.
3. Compare a few events with the website: date, time, price and venue.
