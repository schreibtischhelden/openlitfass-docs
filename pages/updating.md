# Updating

An instance contains no code, so updating openLitfass means using a newer
container image. The instance directory stays as it is, unless the release
notes say otherwise.

## Choosing an image tag

The image tag decides how closely an instance follows the core:

| Tag | Gets | For |
|---|---|---|
| `:latest` | every commit on `main` | trying new features early |
| `:0.4` | every patch release of 0.4 | servers that pull by themselves |
| `:0.4.0` | exactly this release | fully reproducible runs |
| `:sha-<commit>` | exactly one build of `main` | pinning an unreleased state |

A tag can be moved to another image; a digest (`@sha256:…`) cannot. The
template's GitHub Actions workflow therefore pins both, in
`.github/openlitfass/Dockerfile` (recommended):

```dockerfile
FROM ghcr.io/schreibtischhelden/openlitfass:0.4.0@sha256:…
```

The workflow reads the image from this line; nothing is built. Dependabot
(`.github/dependabot.yml`, ecosystem `docker`) checks it weekly and opens a
pull request with the new version and digest, 7 days after a release
(cooldown: a compromised release is usually found and pulled by then). Without
Dependabot, look up the digest with
`docker buildx imagetools inspect ghcr.io/schreibtischhelden/openlitfass:0.4.0`.

For a container on your own server, set the tag in the `docker run` command
or Compose file.

## Verifying an image

Every image pushed from `main` or a version tag comes with a signed
build-provenance attestation: a statement, signed through Sigstore with the
identity of the GitHub Actions run, that this repository's `image.yml`
workflow built exactly this image from a given commit. To check an image
before you use it, run the [GitHub CLI](https://cli.github.com/):

```sh
gh attestation verify oci://ghcr.io/schreibtischhelden/openlitfass:0.4 \
  -R schreibtischhelden/openlitfass
```

The command looks up the image's digest, fetches the attestation and checks
its signature, the repository and the workflow. It ends with a success
message and lists the commit and workflow that built the image; it fails if
the image was not built by this repository. Add `--format json` for the full
statement, for example to read the commit (`sourceRepositoryDigest`).

To make sure a pinned image is the one you checked, pin it by digest, for
example `ghcr.io/schreibtischhelden/openlitfass@sha256:…`; the digest is
printed by `docker pull`.

The image index also carries an SPDX software bill of materials (SBOM) and
BuildKit provenance for each platform. Read them with Docker Buildx:

```sh
docker buildx imagetools inspect ghcr.io/schreibtischhelden/openlitfass:0.4 \
  --format '{{ json .SBOM }}'
docker buildx imagetools inspect ghcr.io/schreibtischhelden/openlitfass:0.4 \
  --format '{{ json .Provenance }}'
```

Images built before 0.13.0 have no attestation and no SBOM. Every pushed
image is also scanned with Trivy for both platforms; the result is in the
run of the [Image workflow](https://github.com/schreibtischhelden/openlitfass/actions/workflows/image.yml).

## Updating to a new release

1. Read the release notes of every version between yours and the new one:
   [releases](https://github.com/schreibtischhelden/openlitfass/releases).
   Changes that require action in an instance are listed under *Breaking
   changes*.
2. Make those changes in the instance, if any.
3. GitHub Actions: merge the Dependabot pull request, or change the `FROM`
   line in `.github/openlitfass/Dockerfile` (version and digest) yourself.
   Container: change the image tag, for example from `:0.3` to `:0.4`.
4. GitHub Actions: the next run uses the new image; the push of the
   `Dockerfile` starts one. Container: pull and restart:

   ```sh
   docker pull ghcr.io/schreibtischhelden/openlitfass:0.4
   docker stop my-calendar && docker rm my-calendar
   docker run -d --name my-calendar … ghcr.io/schreibtischhelden/openlitfass:0.4
   ```

   With Compose: `docker compose pull && docker compose up -d`.
5. Check `data/events.json`, the source status and the site.

The version in use is reported by the metric `openlitfass_info{version}` and
in the first log line of `serve`.

## Upgrade notes

### 0.13.0

- The image no longer contains `git` or `nodejs`; the shell (busybox) stays.
  The template workflow is not affected: it starts the image with
  `docker run` and runs `git` on the runner. If you used the image as a job
  container with `actions/checkout`, you now need an image of your own with
  `git` and `nodejs`, for example built on top of this one.

## Update check

A release build of openLitfass checks for a newer release and writes the
result to the log only:

```text
warning: openLitfass 0.11.0 is available, this instance runs 0.10.0 - see https://github.com/schreibtischhelden/openlitfass/releases/tag/v0.11.0
```

- `serve` checks a minute after it starts and then once a day; `fetch`
  checks once per run.
- It asks the GitHub releases API
  (`api.github.com/repos/schreibtischhelden/openlitfass/releases/latest`)
  with the User-Agent `openLitfass/<version> (+https://openlitfass.org)`,
  without the instance's address. No token is needed.
- Nothing is shown to visitors: a public hint would tell everyone which
  instances run an outdated release.
- A failed check (no network, GitHub rate limit) only logs
  `update check failed: …` and is tried again with the next check. Fetching
  and serving are not affected.
- Development builds (version `dev`, images built from `main` such as
  `:latest` and `:sha-<commit>`) do not check.
- `OL_UPDATE_CHECK=false` switches the check off, for example for an
  instance without internet access besides its sources.

## Version in the footer

The site does not show which version it runs. To show it, set
`"showVersion": true` in `instance.json`; the footer of the app and of the
static pages then reads "openLitfass 0.10.0". It is off by default for the
same reason as above.

## What versions mean

openLitfass uses [Semantic Versioning](https://semver.org/):

- **Major** (`2.0.0`): an instance has to change something, for example a
  renamed field in `instance.json` or a changed event schema.
- **Minor** (`0.5.0`): new features that existing instances can ignore.
- **Patch** (`0.4.1`): fixes only.

Before `1.0.0`, a minor version may also contain breaking changes; they are
always listed under *Breaking changes* in the release notes.

## Visitors after an update

The service worker of the front end is stamped with a new build ID on every
build, so browsers pick up a new front end on their next visit. Visitors
with the installed app may need to close and reopen it once.

## Security fixes

Security fixes go into `main` and the next release. Instances on `:latest`
receive them with the next run; instances on a pinned tag should move to the
newest release. With the template's workflow, Dependabot proposes a release
only after 7 days (cooldown); for a security release, change the `FROM` line
in `.github/openlitfass/Dockerfile` yourself instead of waiting. See the
[security policy](https://github.com/schreibtischhelden/openlitfass/security/policy).
