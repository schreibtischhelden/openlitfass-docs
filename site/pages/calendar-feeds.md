# Calendar feeds

Every instance publishes its events as iCalendar feeds. Visitors can
subscribe to them in a calendar app (Apple Calendar, Thunderbird, Outlook,
Google Calendar and others), and the app keeps the events up to date. There
is nothing to configure: `build-site` writes the feeds whenever the instance
has events (`data/events.json`).

## Feeds

| Path | Content |
|---|---|
| `kalender/alle.ics` | all upcoming events |
| `kalender/kategorie/<slug>.ics` | the events of one category from [`categories.json`](?page=categories); a group includes its members, as in the category filter |
| `kalender/ort/<place-id>.ics` | the events at one place from [`places.json`](?page=places) |
| `kalender/termin/<event-id>.ics` | a single event, behind the "In Kalender" button |

The slug of a category is its name in lower case, with umlauts written out
and every other character between words replaced by `-`: "Natur & Umwelt"
becomes `natur-umwelt.ics`, "Bühne" becomes `buehne.ics`. Every category and
every place gets a feed, an empty one too, so a subscription keeps working
while nothing is on. A feed for a category or place that is removed
disappears with it.

`data/site.json` lists the feeds for the app under `feeds`
([Data formats](?page=data-formats#sitejson)), and `index.html` links
`kalender/alle.ics` as `<link rel="alternate" type="text/calendar">`.

Any combination of filters would need a server that builds feeds on
request. openLitfass sites are static, so there are only these fixed files.

## Subscribing

- **Filter panel:** "Kalender → Termine abonnieren" offers "Alle Termine",
  and the chosen category first if exactly one category is selected.
- **Place page:** "Abonnieren" offers the place's feed.
- **[Embedded calendar](?page=embed):** the footer links to the feed that
  matches the embed's filter, as a `webcal://` link.

Each feed has two buttons. "In Kalender-App öffnen" opens a `webcal://` link,
which the system hands to the default calendar app. "Link kopieren" copies
the `https://` address; Google Calendar needs it under "Other calendars → From
URL".

Feeds ask calendar apps to reload every six hours
(`REFRESH-INTERVAL` and `X-PUBLISHED-TTL`). Many apps use their own
interval instead.

## What is in a feed

- **Range:** the events in `data/events.json` from today on, up to the
  sources' `daysAhead`. Past events are not in the data, so they also
  disappear from subscribed calendars.
- **UIDs:** `<event-id>@<host>`, where host is the host of `baseUrl` (or
  `openlitfass` without one). Event IDs do not depend on the source
  ([merging](?page=architecture)), so the UID stays the same when a second
  source reports the event. For an event joined by a
  [fuzzy merge](?page=sources#differently-worded-titles), the UID is the
  smallest of its id and its aliases, so it stays the same when another
  source wins the merge.
- **Cancelled events** stay in the feed with `STATUS:CANCELLED` and
  "Abgesagt: " in front of the title, so subscribers see the cancellation.
  A [postponed event](?page=sources#postponed-events) gets "Verschoben: "
  instead.
- **Sold-out events** have no iCalendar status; their description starts
  with "Ausverkauft." ([Sold-out events](?page=sources#sold-out-events)).
- **Time zone:** times use the instance's `timezone` (`TZID`). The feed
  contains a matching `VTIMEZONE`, built from the actual changes between
  standard and summer time. All-day events are dates without a time.
- **Links:** the event's own `url` if it is an `http(s)` address, otherwise
  its page in the app (`<baseUrl>/#<event-id>`, only with `baseUrl`).
- **No `SEQUENCE` or `LAST-MODIFIED`:** openLitfass keeps no history of
  changes. `DTSTAMP` is the time of the last fetch (`generatedAt`).
  Calendar apps match events by UID and take over changes on reload.

### Daily repeats

Some sources report exhibitions or opening hours as one event per day. In
the app they stay separate events; in a feed they become one entry:

- Events with the same title, place, start and end time on at least three
  days, with no more days missing between the first and the last day than
  take place, are written as one daily series (`RRULE:FREQ=DAILY`). Missing
  days are `EXDATE`s, e.g. a weekend when a place opens Monday to Friday.
- All-day events on consecutive days without a gap become one entry that
  spans the days.
- A cancelled day is not part of a series. It appears on its own, as a
  cancelled event.
- Sold-out days and days with tickets left form separate series.
- The series takes its description and link from its first day. Its UID is
  `serie-<hash>@<host>` and stays the same as days pass.

Weekly repeats are not combined. The files for single events
(`kalender/termin/`) never combine anything.

## Serving

`serve` sends `.ics` files as `text/calendar; charset=utf-8`. Another web
server should do the same; most already know the type. GitHub Pages does.
