# Using the calendar

This page describes the front end that visitors see. It is the same for
every instance; only colours, logo, texts and content differ. The interface
texts are currently German, so German labels are quoted here as they appear.

![The calendar in dark mode](assets/img/weissensee-dark.png)

## Toolbar and periods

Below the header, the toolbar summarises what is shown:
`[‹] [date] [›] … [active filters] [Filter]`.

- The arrows step through the selected period; the date opens the native
  date picker.
- Swiping the list does the same: swipe left for the next day, weekend or
  seven days, swipe right for the previous one. On a keyboard, the left and
  right arrow keys work too. While a search is active, the list covers all
  dates, so swiping and the arrows do nothing. See
  [Swiping](?page=usage#swiping).
- The calendar starts on today and never shows earlier days.
- The date label always shows weekday and date (for example "Sa, 21.11." or
  "21.–27.11."), so its width stays the same while paging.
- Active filters appear as small icons. Tapping one removes that filter.
  The *Filter* button shows how many filters are active and opens the filter
  panel. If space runs out, the icons are hidden first.

## Filters

The filter panel has four groups:

- **Period:** a day, the weekend, or seven days from the selected date. The
  period is part of the URL (`#tag/2026-11-22`, `#wochenende/…`, `#woche/…`),
  so a view can be shared. If the period is empty, "Nächster Termin" (next
  event) jumps to the next day with matching events.
- **Nearby** ("In der Nähe"): events within 1, 3 or 10 km of the visitor,
  and "Nach Entfernung" to sort each day by distance. See
  [Nearby](?page=usage#nearby).
- **Categories** from the instance's `categories.json`. A category can belong
  to a group (for example cinema, theatre and music in *Kultur*). Selecting
  the group selects all its members; selecting a member while the group is
  active narrows the choice to that member. See
  [Categories](?page=categories#category-groups).
- **Attributes:** free entry, family-friendly, ticket required, registration
  required.

Each group has a reset link, and Escape closes the panel.

### Nearby

The "In der Nähe" group filters and sorts events by their distance from the
visitor:

- **Asking for the location:** the browser asks for the location only when
  the visitor taps a radius chip or "Nach Entfernung", never when the page
  loads.
- **Radius:** 1 km, 3 km or 10 km. Tapping the active chip again turns the
  filter off.
- **Sorting:** "Nach Entfernung" sorts the events of each day by distance,
  nearest first; the days stay in order. It works with or without a radius.
  While it is on, the list starts at the top instead of scrolling to the
  current time.
- **Distance on cards and details:** once the location is known, cards and
  the event details show the distance ("750 m", "2,4 km", "12 km").
- **Where the coordinates come from:** the event's own coordinates from the
  source (iCal `GEO`, or the mapping rules `locationLat` and `locationLng`;
  see [Field mapping](?page=field-mapping)). If the event has none, the
  coordinates of its matched [place](?page=places) are used.
- **Events without coordinates:** while a radius is active, they are hidden.
  The line above the list says how many were hidden, with a link
  "Entfernung aus" that turns the distance filter off in one tap.
- **Errors:** if the visitor denies access, the position is unavailable,
  locating takes too long, or the page is not served over HTTPS, a German
  hint below the chips explains why.
- **Reset:** "zurücksetzen" turns off radius and sorting and forgets the
  location; the next tap asks again.

The group is missing when the browser cannot locate at all or the site's
[Permissions-Policy](?page=setup#security-headers) forbids it. The
[embedded list](?page=embed) has no nearby filter.

> **Privacy:** the location stays on the visitor's device. The browser
> calculates the distances itself; the location is not sent to the server
> or anyone else, not stored in the browser and not written to the URL
> (only the period is). It is kept in the page's memory until the visitor
> resets the filter or closes the page. Locating itself is done by the
> browser and operating system, which may use their own location services;
> that is outside openLitfass. A hint below the chips tells visitors this.

## The event list

Events are listed by day; the day headings stick below the toolbar.

- **Several days side by side:** as many columns as fit at a minimum of
  260 px each, but no more than the days in the period. On a tablet in
  portrait this is the weekend, in landscape four days, and from about
  1950 px the whole week. The cards then become compact.
- **Today's status:** events in progress are tinted green and labelled
  "Läuft" (in progress); finished events are dimmed. An event without an
  end time counts as in progress for two hours, an all-day event for the
  whole day. The list scrolls to the first event that has not yet finished,
  and the status is refreshed every minute.
- **Cancelled events** stay in the list, marked "Abgesagt" with a
  struck-through title, so that nobody turns up in vain. See
  [Cancelled events](?page=sources#cancelled-events). Postponed events are
  marked "Verschoben" in the same way.
- **Sold-out events** stay in the list with the label "Ausverkauft"; the
  detail view says that no places are left
  ([Sold-out events](?page=sources#sold-out-events)).

## Search

The magnifier icon opens the search. It covers all upcoming events, not just
the selected period, and ignores accents (ß matches ss).

From two characters on, it suggests:

- **Ort:** venues and their individual words (for example "Brotfabrik" and
  "Kino" from "KINO Brotfabrik");
- **Typ:** categories; choosing one sets the category filter;
- **Termin:** event titles,

each with the number of upcoming events. Arrow keys, Enter and Escape work as
expected.

## Event details

Tapping an event opens its details with a shareable URL (`/#<event-id>`):

- description, time, place, price, organiser and source ("Quelle: …"; with
  several sources "Quellen: A, B");
- the event image from the source, if the source provides one
  ([Event images](?page=sources#event-images)): by default a button "Bild
  von … laden" (load image from …), loaded only after a click;
- a map link (OpenStreetMap) and, when coordinates are known, a "Karte
  anzeigen" (show map) button. Map tiles are loaded only after a click, as
  plain images without cookies, no iframe and no map library. Both can be
  set to load always or never in the [settings](?page=settings);
- "In Kalender" downloads the event as an `.ics` file
  ([Calendar feeds](?page=calendar-feeds));
- "Teilen" opens the system share sheet on mobile devices (Web Share API,
  only over HTTPS) or copies the link;
- a link to the event's place, if it has one ([Places](?page=places)).

Addresses in descriptions become map links. External links open in a new tab.

The buttons ‹ and › next to the star open the previous and next event;
swiping left (next) and right (previous) or the left and right arrow keys do
the same. The order is that of the view the event was opened from: the list
with the active filters and search, continuing past the selected period;
"Gemerkt"; or the place page. An event opened from a shared link pages
through all upcoming events. Paging replaces the URL instead of adding a
history entry, so "Zurück" still returns to the list.

### Swiping

Swiping works in the list and in the event details, as described above. It
reacts only to mainly horizontal movements, so scrolling is unaffected.
Touches that start right at the screen edge are left to the system's back
gesture. Pinch-zoom keeps working; while zoomed in, a horizontal swipe moves
the zoomed page instead of paging. With "reduce motion" set on the device,
the content changes without sliding.

> **Note:** the map loads tiles from `tile.openstreetmap.org`, which receives
> the visitor's IP address. Mention this in the instance's privacy policy.

## Saved events

Every card has a star. A filled star means the event is saved ("Gemerkt").
Saved events are stored only in the visitor's browser; no account is needed
and nothing is sent anywhere.

## Subscribing

"Termine abonnieren" in the filter panel and "Abonnieren" on a place page
offer the matching [calendar feeds](?page=calendar-feeds): all events, the
selected category, or the place. Calendar apps keep subscribed events up to
date.

## Places

If the instance has a `places.json`, a tab "Orte" appears next to
"Termine". It lists venues, parks, sights and markets by type, each with
description, address, map, opening hours and the upcoming events held there.
See [Places](?page=places).

## About page

The "Über" (about) page shows the instance's `about` text, the list of
sources with their websites, "Termin melden" (submit an event), links to the
issue trackers, the legal notice and the privacy policy. All of it comes from
[instance.json](?page=configuration#instancejson).

## Light and dark mode

Without a choice, the system setting applies. The moon/sun switch in the
header sets the scheme and remembers it in the browser. If the choice matches
the system setting again, the page follows the system once more. The same
choice is in the settings.

## Settings

"Einstellungen" (settings, in the footer, `/#einstellungen`) holds what a
visitor can choose on their device: colour scheme, and whether maps and event
images from other servers load after a click, always or never. It also lists
everything the calendar has stored in the browser and deletes it. Nothing
leaves the device and no cookies are used. Details: [Settings on the
device](?page=settings).

## Install and offline use

The calendar is a progressive web app (PWA): it can be installed on the home
screen, and the service worker keeps the page and the most recently loaded
events available offline. Installable icons need `site/icon-192.png` and
`site/icon-512.png` in the instance ([Theming](?page=theming#icons)).

## Without JavaScript

With [static pages](?page=seo) enabled, the start page already contains
today's events in its HTML, and `termine/` lists all upcoming events with a
page per event. Visitors without JavaScript and search engines see those.
