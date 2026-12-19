# Development

This page is for people who work on the core:
[schreibtischhelden/openlitfass](https://github.com/schreibtischhelden/openlitfass).

## Repository layout

```
openlitfass/
  backend/
    cmd/fetch/            entry point: fetch sources, write JSON
    cmd/build-site/       entry point: assemble the static site
    cmd/serve/            entry point: fetch, build and serve in a loop
    internal/app/         shared logic of the commands (environment, serve, metrics, static pages)
    internal/instance/    loads <instance>/instance.json, knows the paths
    internal/model/       event schema, instance time zone (model.Local)
    internal/config/      loads <instance>/sources/*.json, writes the status back
    internal/mapping/     dot paths and the field-mapping engine
    internal/htmlsel/     small CSS selector engine for html sources
    internal/sources/     Source interface, RSS/JSON/iCal/HTML/wcs fetchers, inbox,
                          timeouts, panic recovery, filters
    internal/categories/  category registry and icons
    internal/places/      places.json
    internal/writer/      validation, merging, sorting, stable IDs, JSON output
  web/                    front end: index.html, js/, css/, templates/, sw.js
  example-instance/       template instance, also used by the CI smoke test
  pages/                  project website openlitfass.org
  scripts/check.sh        all checks, as run by CI
  Containerfile
```

The front end is plain JavaScript, HTML and CSS with no framework, no npm
and no build step. The back end depends only on the Go standard library and
`golang.org/x/net`. New dependencies need a good reason.

The site's Content Security Policy (`backend/internal/app/csp.go`) allows
no inline scripts: put scripts in `web/js/`, never in `<script>` blocks or
`on…` attributes of the pages or of HTML built in JavaScript. A test fails
when a generated page contains an inline `<script>` block.

## Running locally

With Go installed:

```sh
cd backend
go run ./cmd/fetch ../example-instance
go run ./cmd/build-site -web ../web ../example-instance      # → example-instance/public/
go run ./cmd/serve -web ../web -interval 0 ../example-instance   # → http://localhost:8080
```

Without Go, with Docker or Podman only (build context: repository root):

```sh
docker build -t openlitfass -f Containerfile .
docker run --rm -v "$PWD/example-instance:/instance" -p 8080:8080 -e OL_FETCH_INTERVAL=0 openlitfass
```

`fetch` changes the instance directory (status fields, deleted inbox
files). Check `git status` of the instance before committing, and leave such
changes out unless they are wanted. Against the example instance, `fetch`
writes nothing, because it has only templates.

To try changes against a real instance, mount it instead of
`example-instance`, for example a clone of
[weissens.ee](https://github.com/weissensee/weissens.ee).

> **Note:** after changing front-end files, the service worker may keep
> serving the old `app.js`. Unregister it and clear the site data in the
> browser's developer tools, then reload.

## Checks before pushing

`scripts/check.sh` runs every check in Docker (no local Go or Node needed) and is
exactly what CI runs: a green local run means a green CI run. It works from
any directory, in Git Bash on Windows as well.

```sh
scripts/check.sh              # everything, in this order:
scripts/check.sh fmt          # gofmt
scripts/check.sh vet          # go vet
scripts/check.sh lint         # golangci-lint, configured in .golangci.yml
scripts/check.sh test         # go test -race
scripts/check.sh js           # front-end unit tests, node --test
scripts/check.sh smoke        # build-site against example-instance/
scripts/check.sh vuln         # govulncheck

scripts/check.sh workflows    # actionlint and zizmor on all workflows
scripts/check.sh image        # build the image, Trivy scan of it and of the Containerfile
scripts/check.sh pushed       # Trivy scan of a pushed image, amd64 and arm64 (CHECK_IMAGE)
scripts/check.sh fuzz         # every fuzz target for 30 seconds, see Fuzzing
```

`workflows`, `image`, `pushed` and `fuzz` are not part of the default run.
`pushed` scans the image named in `CHECK_IMAGE`, for example
`CHECK_IMAGE=ghcr.io/schreibtischhelden/openlitfass:latest scripts/check.sh pushed`. The Go version
follows `backend/go.mod`; golangci-lint and govulncheck are pinned at the
top of the script, the other tool images (actionlint, zizmor, Trivy, Node)
by digest in `scripts/check-tools/Dockerfile`.

`.golangci.yml` enables, besides the standard linters, `gosec`, `bodyclose`,
`noctx`, `errorlint`, `revive`, `unconvert`, `gocritic`, `perfsprint` and
`prealloc`. An intentional finding is silenced on its line with
`//nolint:<linter> // <reason>`; the reason is required.

Run the fast checks before every push:

```sh
printf '#!/bin/sh\nexec scripts/check.sh fmt vet lint test\n' > .git/hooks/pre-push
chmod +x .git/hooks/pre-push
```

## Tests

Go tests live next to the code (`*_test.go`); fixtures such as a real `.ics`
export or a saved HTML page go into `testdata/`. Write tests in the
arrange, act, assert pattern and cover new behaviour, including the error
paths.

### Front-end tests

Pure functions of the front end, without DOM access, live in a file of
their own in `web/js/` (for example `distance.js` for the
[nearby filter](?page=usage#nearby)) and have unit tests next to them in
`<name>.test.js`. They run with Node's built-in test runner, with no npm
packages and no `package.json`:

```sh
scripts/check.sh js                    # in Docker, as CI runs it
node --test "web/js/*.test.js"         # with Node 22 or later installed
```

A file that is also loaded in the browser exports its functions for Node
with `module.exports` and otherwise sets a `window.openLitfass…` global.
`build-site` leaves `*.test.js` out of the published site. Everything that
touches the page (rendering, events, the geolocation prompt) has no
automated tests; check it in the browser against the dev server.

### Verified against real sources

Beyond the automated checks, the source types have been verified against
real data:

- `json`: Brotfabrik (WordPress "The Events Calendar", four pages, 192 events
  in 30 days), with pagination, a template address, `categoryMap` and HTML
  cleaning.
- `ical`: an Events Manager export (Freilichtbühne Weißensee), kept as a test
  fixture, plus tests for time zones, all-day events, `RRULE`, `EXDATE` and
  `RECURRENCE-ID`.
- `wcs`: Familienzentrum Weißensee, 95 events, with status field and
  `sources.json`; an inbox event included in the same run.
- `rss`: KuBiZ Raoul Wallenberg in weissens.ee.
- `html`: a fixture modelled on a Joomla JEvents list: selector engine,
  German month names, all-day events, cancellation markers in titles.
- `build-site` against the example instance and weissens.ee: complete site
  including manifest, `site.json` and stamped service worker.

## Fuzzing

The parsers that read untrusted input from the web have native Go fuzz
tests (`fuzz_test.go` in `internal/htmlsel`, `internal/mapping` and
`internal/sources`): selectors and matching, text cleaning, regexes and
time layouts of the field mapping, iCalendar files, HTML pages, the collect
rules and URL templates of steps, inbox files and the WCS fields. They look
for panics, hangs and broken invariants, such as an iCalendar event outside
the fetch window.

Every `go test` replays the seed inputs and the failing inputs kept in
`testdata/fuzz/`, so CI checks them on every push. To search for new
inputs:

```sh
scripts/check.sh fuzz                                   # every target, 30 seconds each
FUZZ_TIME=10m FUZZ_TARGET=FuzzParseICal scripts/check.sh fuzz
```

A failing input is written to `testdata/fuzz/<target>/` next to the package.
Fix the bug and commit that file with the fix: it then guards against the
regression. `security.yml` fuzzes every target for 30 seconds once a week
and keeps failing inputs as a workflow artifact.

## Benchmarks

Benchmarks cover the expensive paths: HTML extraction, iCalendar parsing of
a real export and of recurring series, and building a site with 500 events.

```sh
scripts/check.sh bench                         # against origin/main
BENCH_BASE=v0.4.0 scripts/check.sh bench       # against any ref
BENCH_COUNT=20 BENCH_THRESHOLD=10 scripts/check.sh bench
```

It runs every benchmark several times on the base and the working tree,
prints the `benchstat` comparison and warns about time regressions above the
threshold (default 15 %). It never fails; timings on shared machines vary.
Results stay in `.bench/`. On a pull request, the label `benchmark` runs the
same comparison in CI.

## A source with custom Go code

For formats that no source type covers (logins, POST requests,
authentication):

1. Copy `internal/sources/example.go` as a template.
2. Implement the `Source` interface: `Name()` and
   `Fetch(ctx) ([]model.Event, error)`.
3. Register it at the end of `All()` in `internal/sources/source.go` with
   `append(all, harden(withCommonFilters(...)))`, so it gets the same
   timeout, panic recovery, filters and status tracking as the built-in
   types.
4. Use `model.LocalParts(t)` for times, and always set `Price` explicitly:
   the zero value would show as "null €".

Prefer extending a generic type (a new mapping option, a selector feature)
over a source for a single website: the core contains no location-specific
code.

## Continuous integration

| Workflow | Runs | Does |
|---|---|---|
| `ci.yml` | every push and pull request | `scripts/check.sh` |
| `security.yml` | pull requests touching code, image or workflows; weekly | actionlint, zizmor, Trivy; weekly also govulncheck and fuzzing |
| `codeql.yml` | pushes to `main`, pull requests, weekly | CodeQL for Go, JavaScript and workflows |
| `scorecard.yml` | weekly | OpenSSF Scorecard |
| `bench.yml` | pull requests with the label `benchmark` | benchmark comparison |
| `image.yml` | pushes to `main` that change code; `v*` tags | Trivy gate, multi-arch image with SBOM and attestation to ghcr.io, Trivy scan of the pushed image |
| `release.yml` | `v*` tags | GitHub release ([Releases](?page=releases)) |
| `pages.yml` | pushes to `main` that change `pages/` | project website |

- Every workflow grants the `GITHUB_TOKEN` only `contents: read`; write
  permissions are set on the single job that needs them.
- Every action is pinned to a commit SHA with its version as a comment.
  Dependabot proposes updates weekly for Go modules, base images and
  actions, after a seven-day cooldown.

### Container image

`image.yml` builds `linux/amd64` and `linux/arm64` and pushes to
`ghcr.io/schreibtischhelden/openlitfass`:

| Tag | When |
|---|---|
| `latest` | every build of `main` |
| `sha-<short>` | every build |
| `1.2.3`, `1.2` | Git tag `v1.2.3` |

The Go stage cross-compiles on the build machine's architecture, which is
much faster than emulation. The runtime image is Alpine without `git` or
`nodejs`, runs as `65532:65532` and has a `HEALTHCHECK`. Both base images
are pinned by digest, and Dependabot updates them. The Go stage comes from
the layer cache; the runtime stage is always built fresh, so every push gets
current Alpine packages.

Before the push, a Trivy gate scans a local build; fixable CRITICAL or HIGH
vulnerabilities stop the push. BuildKit adds an SPDX SBOM and provenance
(`mode=max`) for each platform to the image index, and
`actions/attest-build-provenance` signs a build-provenance attestation for
the pushed digest and stores it with the repository and in the registry.
The job holds `id-token: write` and `attestations: write` for that, besides
`packages: write`. Last, `scripts/check.sh pushed` scans the pushed image by
digest for both platforms. How to check an image:
[Verifying an image](?page=updating#verifying-an-image).

## Contributing

1. Open an issue first, or comment on an existing one.
2. Branch from `main` (`feat/…`, `fix/…`, `docs/…`).
3. Commit messages and pull-request titles follow
   [Conventional Commits](https://www.conventionalcommits.org/):
   `type(scope): description`, for example
   `fix(web): keep the date bar on today after midnight`. Common scopes:
   `sources`, `inbox`, `places`, `categories`, `config`, `backend`, `web`,
   `pages`, `image`, `example`, `ci`, `deps`.
4. Run `scripts/check.sh`.
5. Open a pull request with `Closes #<issue>` and a label (`bug`,
   `enhancement`, `documentation`, `breaking`); the label decides the section
   in the release notes.

Documentation, comments, commits and issues are written in British English;
the interface texts stay German.

## The project website

`pages/` contains the website [openlitfass.org](https://openlitfass.org), a
single static page. `pages.yml` copies it (plus `web/logo.svg`) into the
branch `pages` on every push to `main` that changes it; GitHub Pages serves
that branch with the custom domain from `PAGES_DOMAIN`. DNS works as
described in [Publishing on GitHub Pages](?page=github-pages#2-dns).

## This documentation

The documentation lives in
[schreibtischhelden/openlitfass-docs](https://github.com/schreibtischhelden/openlitfass-docs):
Markdown files in `site/`, rendered in the browser by
[markdown-pages.js](https://github.com/schreibtischhelden/markdown-pages.js).
On every push to `main`, a workflow takes markdown-pages.js as it is at
that moment (the script and the libraries it ships in `assets/vendor/`),
adds `site/` and publishes the result to the branch `pages`. The site loads
nothing from other hosts.

- A page is `site/pages/<name>.md`, reachable as `?page=<name>`; the
  navigation is `site/header.md`. Links between pages use `?page=<name>#<heading-id>`.
- The rendered HTML is sanitised (DOMPurify) and the page has a Content
  Security Policy: `<script>`, `<style>`, `<iframe>` and inline event
  handlers in Markdown are removed. Behaviour belongs in
  `site/assets/docs.js`, styles in `site/assets/docs.css`.
- `scripts/preview.sh` builds the same site locally and serves it at
  <http://localhost:8000> (Docker).
- Update the documentation in the same pull request cycle as the feature:
  open a pull request in openlitfass-docs alongside the one in the core.
