# Monitoring

openLitfass reports the state of an instance in three places: the
`status` field of every source file, the `/healthz` endpoint and Prometheus
metrics at `/metrics`. The last two are provided by `serve`, that is, when
the instance runs as a container.

Anyone who can reach the site can also reach its port, so the public port
tells them only whether the site is up. Everything else (version, source
names, errors, metrics) is served on a second port that you switch on with
`OL_METRICS_ADDR` and do not publish:

| | Public port (`OL_LISTEN_ADDR`, 8080) | Metrics port (`OL_METRICS_ADDR`) |
|---|---|---|
| `/healthz` | `200` or `503`, `{"serving":true}` | `200` or `503`, full status |
| `/metrics` | `404` | Prometheus metrics |

Without `OL_METRICS_ADDR` the second port does not exist: there are no
metrics and no detailed status, only the log. `serve` says which case
applies in one log line at start.

## Switching endpoints off

Each of the three endpoints can be switched off, in `instance.json` or with
an `OL_` variable, which wins when both are set
([Precedence](?page=configuration#precedence)). All three are on by
default.

| `instance.json` | Variable | Switched off |
|---|---|---|
| `publicHealthz` | `OL_PUBLIC_HEALTHZ` | `/healthz` on the public port answers `404`, like any missing page |
| `metrics` | `OL_METRICS` | `/metrics` on the metrics port answers `404` |
| `detailedStatus` | `OL_DETAILED_STATUS` | `/healthz` on the metrics port answers `404` |

```json
{
  "publicHealthz": false,
  "detailedStatus": false
}
```

`metrics` and `detailedStatus` only matter when `OL_METRICS_ADDR` opens the
metrics port. With both off, `serve` does not open it at all. The address
itself is set only in the environment, since it belongs to the container
and its published ports, not to the instance.

Switching off `publicHealthz` hides the endpoint from visitors without
breaking the image's `HEALTHCHECK`, which asks the port of `OL_HEALTH_ADDR`
(see [Health endpoint](?page=monitoring#health-endpoint)). Checks from
outside the container that ask the public port, such as a reverse proxy or
an uptime monitor, need another target first: the metrics port, with
`detailedStatus` left on. If `OL_HEALTH_ADDR` is set to nothing as well,
no `/healthz` is left: `serve` still starts, but logs a warning, and the
`HEALTHCHECK` reports the container as unhealthy.

## Source status

Whether a source still works is written into its own file after every
attempt (`lastAttempt`, `lastSuccess`, `lastError`); see
[Health status](?page=sources#health-status). With the GitHub Actions
workflow, the status is committed together with the data, so the history of
a source is in Git:

```sh
git log -p -- sources/brotfabrik.json
```

A quick overview of all sources that failed on their last attempt:

```sh
grep -l '"lastError"' sources/*.json
```

## Health endpoint

On the public port, `GET /healthz` answers what a health check needs and
nothing more:

```json
{"serving":true}
```

It answers `503 Service Unavailable` with `{"serving":false}` until the
first build is online, then `200`. A failing source does not make the
instance unhealthy.

The site's port holds a limited number of connections
([Connection limit](?page=setup#connection-limit)), so a health check on
it waits with the visitors when the site is full. `OL_HEALTH_ADDR` opens
a third port that answers the same `/healthz`, nothing else, and is not
part of the limit. The image sets it to `127.0.0.1:8081`, reachable only
from inside the container, and its `HEALTHCHECK` asks there, so
`docker ps` shows whether the container is healthy however busy the site
is. Checks from outside the container (a reverse proxy, Kubernetes
probes, an uptime monitor) keep using the site's port, or the metrics
port where they can reach it. If `8081` is taken, which can happen with
host networking, set `OL_HEALTH_ADDR` to another `host:port`, or to
nothing: then the port is not opened and the `HEALTHCHECK` uses the
site's port.

On the metrics port, `GET /healthz` returns the full state of `serve` with
the same status codes:

```json
{
  "instance": "weissens.ee",
  "serving": true,
  "lastFetch": "2026-11-23T20:37:46Z",
  "lastFetchOk": true,
  "events": 412,
  "failedSources": ["kiezkalender"],
  "lastBuild": "2026-11-23T20:37:47Z",
  "nextFetch": "2026-11-24T02:37:46Z"
}
```

| Field | Meaning |
|---|---|
| `serving` | a build is online |
| `lastFetch`, `nextFetch` | time of the last and the next fetch run |
| `lastFetchOk` | the last fetch run succeeded |
| `lastError` | error of the last run, if any |
| `events` | number of published events |
| `failedSources` | sources whose last attempt failed |
| `lastBuild` | time of the last successful build |

```sh
curl http://127.0.0.1:9090/healthz
```

## Prometheus metrics

`/metrics` serves metrics in the Prometheus text format on the metrics port.
Set `OL_METRICS_ADDR` and publish that port only where Prometheus can reach
it, not to the internet:

```sh
docker run -d … -p 8080:8080 -p 127.0.0.1:9090:9090 -e OL_METRICS_ADDR=:9090 ghcr.io/schreibtischhelden/openlitfass:0.4
```

Without `OL_METRICS_ADDR` there are no metrics; `/metrics` on the main port
answers `404`.

### Migrating from 0.10 and earlier

Up to 0.10, `/metrics` was also served on the main port when
`OL_METRICS_ADDR` was not set, and `/healthz` there returned the full
status. Both showed the version and the names and errors of the sources to
every visitor. From 0.11 on:

- If Prometheus scrapes `/metrics` on the main port, set
  `OL_METRICS_ADDR=:9090`, publish that port for Prometheus only (for
  example `-p 127.0.0.1:9090:9090`) and change the scrape target to it.
- If a script or dashboard reads fields such as `failedSources` or
  `lastError` from `/healthz`, point it at `/healthz` on the metrics port.
- Health checks that only look at the status code of `/healthz`, including
  the image's `HEALTHCHECK`, keep working unchanged.

| Metric | Type | Meaning |
|---|---|---|
| `openlitfass_info{version,instance}` | gauge | always 1; carries the version and the instance name |
| `openlitfass_up` | gauge | 1 = the site is being served |
| `openlitfass_fetch_interval_seconds` | gauge | configured fetch interval |
| `openlitfass_last_fetch_timestamp_seconds` | gauge | last fetch (Unix time) |
| `openlitfass_next_fetch_timestamp_seconds` | gauge | next fetch (Unix time) |
| `openlitfass_last_build_timestamp_seconds` | gauge | last build (Unix time) |
| `openlitfass_fetch_runs_total{result}` | counter | fetch runs: `ok`, `partial` (some sources failed), `failed`, `nothing`, `error` |
| `openlitfass_builds_total{result}` | counter | builds: `ok`, `failed` |
| `openlitfass_http_requests_total{code}` | counter | requests by status class (`2xx`, `4xx`, …) |
| `openlitfass_http_connections` | gauge | connections open on the site's port |
| `openlitfass_http_connections_limit` | gauge | most connections held open at a time ([Connection limit](?page=setup#connection-limit)) |
| `openlitfass_http_idle_connections_closed_total` | counter | idle connections closed to make room for new ones |
| `openlitfass_http_connections_refused_total` | counter | connections turned away with a `503` because their client address already held `maxConnectionsPerClient` connections while the site's port was crowded |
| `openlitfass_fetch_duration_seconds` | gauge | duration of the last fetch run |
| `openlitfass_source_up{source}` | gauge | 1 = the source's last attempt succeeded |
| `openlitfass_source_last_success_timestamp_seconds{source}` | gauge | last success of the source |
| `openlitfass_source_fetch_duration_seconds{source}` | gauge | duration of the source's last fetch |
| `openlitfass_source_fetched_events{source}` | gauge | events from the source in the last run, before merging |
| `openlitfass_source_carried_events{source}` | gauge | events kept from the previous run because the source failed |
| `openlitfass_source_blocked{source,reason}` | gauge | 1 = a publisher signal stopped the source in the last run; `reason`: `robots` ([robots.txt](?page=sources#user-agent-and-robotstxt)), `tdm` (TDM reservation), `noindex` (noindex/noarchive) or `auth` (401/403 without credentials) ([other opt-out signals](?page=sources#other-opt-out-signals)), all with events removed, or `rate-limit` ([429 or 503 with Retry-After](?page=sources#request-throttling), events kept) |
| `openlitfass_source_http_cache_hits{source}` | gauge | responses of the source in the last run that the server confirmed unchanged (304) and that came from the [HTTP cache](?page=sources#http-cache) |
| `openlitfass_events` | gauge | published events |
| `openlitfass_events_cancelled` | gauge | published cancelled events |
| `openlitfass_events_merged` | gauge | events merged from several sources |
| `openlitfass_events_by_source{source}` | gauge | published events per source |
| `openlitfass_events_by_category{category}` | gauge | published events per category |

The per-source metrics are taken from the `status` fields, so they are also
correct when a CI workflow does the fetching and `serve` only serves
(`OL_FETCH_INTERVAL=0`).

### Scrape configuration

```yaml
scrape_configs:
  - job_name: openlitfass
    static_configs:
      - targets: ["calendar-host:9090"]
```

### Example alerts

```yaml
groups:
  - name: openlitfass
    rules:
      - alert: OpenLitfassSourceDown
        expr: time() - openlitfass_source_last_success_timestamp_seconds > 86400
        labels: { severity: warning }
        annotations: { summary: "Source {{ $labels.source }} has not succeeded for more than a day" }
      - alert: OpenLitfassNoFetch
        expr: time() - openlitfass_last_fetch_timestamp_seconds > 2 * openlitfass_fetch_interval_seconds and openlitfass_fetch_interval_seconds > 0
        labels: { severity: warning }
        annotations: { summary: "{{ $labels.instance }}: no fetch for two intervals" }
      - alert: OpenLitfassDown
        expr: openlitfass_up == 0
        for: 5m
        labels: { severity: critical }
```

## Logs

All commands log to standard output and standard error: every source with
its number of events or its error, skipped files, unknown categories,
unresolved place references, and a warning when a newer release is
available ([Update check](?page=updating#update-check)). With Docker:

```sh
docker logs --since 6h my-calendar
```

With GitHub Actions, the log of each run is in the *Actions* tab.
