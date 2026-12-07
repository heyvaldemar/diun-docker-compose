# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- **ShellCheck 0.12.0 no longer fails this repository's CI.** The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.0.10] - 2026-11-22

### Changed

- **Diun 4.33.1 → 4.34.0** (`ghcr.io/crazy-max/diun:4.34.0`). Read by hand: the [v4.34.0 release notes](https://github.com/crazy-max/diun/releases/tag/v4.34.0) and the [v4.33 to v4.34 migration notes](https://github.com/crazy-max/diun/blob/v4.34.0/docs/migration/v4.33-to-v4.34.md) they point to, plus `internal/db` at both tags. What they mean here:
  - The migration notes ask for one thing: `watchRepo` becomes `watchMode` (`true` → `all`, `false` → `tag`). This compose file sets neither; the README's label recipe for exact pins used `diun.watch_repo=true` and now says `diun.watch_mode=all`. The old label keeps working, with a deprecation warning.
  - The database: the first start on 4.34.0 adds one bucket to `/data/diun.db` for each platform's manifest state (migration 3). Where that state is missing, Diun reads the history it already had, so images seen before the upgrade are not reported as new again. The backups service keeps copies of `/data` from before.
  - The Slack notifier, which this template uses for any Slack-format webhook, moved to the `slack-go/slack` library. CI still requires a JSON POST to arrive at its test receiver.
  - Also new: `watchMode: semver` for newer stable versions of an exactly pinned tag (the README names it), `assumeImmutableTags`, retries for transient registry errors, Matrix access tokens, custom ntfy headers. The 386 and `linux/arm/v5` images are gone. The image is now built on Go 1.27 and Alpine 3.24, and its user, entrypoint, command, volumes and health check are the same as 4.33.1's.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.0.9] - 2026-11-07

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:2e0b81d60597…` to `sha256:bfe7ceb9f09e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.8] - 2026-10-25

### Changed

- **`ghcr.io/crazy-max/diun:4.33.0` moved to `ghcr.io/crazy-max/diun:4.33.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.7] - 2026-10-23

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:d406446bc05b…` to `sha256:2e0b81d60597…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.6] - 2026-10-22

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:5291449c3df7…` to `sha256:d406446bc05b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.0.5] - 2026-09-23

### Fixed

- **CI had never run the restore script.** The test restored with its own
  copy of the commands. The script read `DATA_PATH` and `DATA_BACKUPS_PATH`
  from the shell that ran it rather than from `.env` or the stack, so a path
  set in `.env` was not the one it listed or cleared, and it cleared with
  `rm -rf dir/*`, which leaves every dotfile of the newer state in place. It
  now takes every path and name from the running backups container, accepts
  the backup file name as an argument, starts the application again whatever
  happens, and CI runs it: a file written before a backup and deleted after it
  must be back once that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.0.4] - 2026-09-19

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:365499d9dccb…` to `sha256:5291449c3df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.3] - 2026-09-18

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:14358309a308…` to `sha256:365499d9dccb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.2] - 2026-09-12

### Fixed

- **The delivery test, properly this time.** v1.0.1 claimed the cause and was
  wrong, so the test went on failing. Two real faults, both found by capturing
  what actually crossed the wire instead of reasoning about it.

  Diun was posting before the sink could accept. `depends_on: service_started`
  means the container was launched, not that anything is listening, and Diun's
  first scan fires within a second of its own start. Every notification in that
  burst came back "connection refused", and because a first check happens once
  there was nothing to retry: the test then waited six minutes for a message
  that would never be sent again. The sink now has a healthcheck and Diun waits
  for `service_healthy`. The check reads the listening socket with `netstat`
  rather than connecting to it, because connecting to a listener that serves
  one request at a time consumes the accept the real notification needs.

  And the accepted request was reaching the sink whole but not reaching the
  log. Teeing nc's output to a file showed all 669 bytes of Diun's POST,
  headers and body, and the old `tr -d '\r' | sed 's/^/SINK /'` printed every
  line of that file. Live, with nc still holding the pipe open, only the
  request line ever appeared, so the step looked for a `Content-Type` that had
  arrived and been swallowed between two processes. A shell read loop writes
  each line as it reads it, and the whole request reaches the log.

  The `-w` removal from v1.0.1 stays. A listen timeout counts from the moment
  nc starts listening rather than from the moment a connection arrives, so it
  can cut an accepted request part way through. It was a real hazard; it was
  not this one.

## [1.0.1] - 2026-09-11

### Fixed

- **The delivery test could fail on a notification that had arrived
  perfectly well.** Two races, both in the test rather than in the template.

  The sink listened with `nc -l -w 5`, and that timeout counts from the moment
  nc starts listening rather than from the moment a connection arrives. A
  notification landing late in the window was cut off part way through being
  read: the request line reached the log and the headers never did. The loop
  restarts nc anyway and the CI step has its own timeout, so the only thing
  `-w` contributed was a way to truncate the evidence.

  And the step waited for `SINK POST` and then immediately asserted on
  `SINK Content-Type`. The sink's output reaches the log through a buffered
  pipeline, so the first line can be visible a moment before the ones that
  followed it. It now waits for the line it is going to assert on.

## [1.0.0] - 2026-09-11

First release. A production deployment of Diun, built to the fleet standard
established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

No Traefik and no certificate: Diun has no web interface.

### Added

- **Diun 4.33 with a read-only Docker socket proxy.** Three images pinned by
  `tag@sha256:<digest>` in the compose `x-images` block. Diun's job is to read
  what is running and report on it — it never pulls, recreates or restarts —
  so it has no business holding a socket that could do any of those, and `:ro`
  on a socket mount would not stop it. The proxy forwards `CONTAINERS` and
  `IMAGES` only, with `POST` denied.
- **A test that a notification actually leaves the building.**
  `tests/webhook-sink.yml` receives one, and CI asserts it arrived. This is the
  test nobody writes and the one that matters most here: a notifier that
  discovers updates and cannot deliver them is, from the outside,
  indistinguishable from one that found nothing. Both are silent, and silence
  is what you expect most days.
- **Watch-by-default, against upstream's own default.** Opt-in per container
  means a new stack is unwatched until somebody remembers to label it, and
  nobody remembers — coverage stays at zero for months while the tool reports
  itself healthy. Watching by default means coverage starts the moment a
  container does; exclude a noisy one with `diun.enable=false`.
- **First-check notification off.** With watch-by-default, the first scan
  discovers everything you run at once, and the alternative empties all of it
  into your chat in one go. Diun still records them; only real changes notify.
- **The four labels an exactly-pinned image needs**, documented with the
  reasoning rather than as a recipe. Digest-watching never reports a new
  version for an exact pin, because 10.11.12 is not a re-push of 10.11.11 — the
  pin keeps working and you simply stop hearing about releases.
- **A backup loop that reads its own archive back before naming it a backup**,
  an end-to-end suite requiring `diun.db` in the archive by name, a restore
  script, `update.sh`, `cap_drop: ALL`, resource limits and reservations, and
  OpenSSF Scorecard.

### Notes

- **`IMAGES` has to be on the proxy's allow-list, and leaving it off fails
  quietly.** Diun lists containers and then inspects each image to learn its
  digest. With `CONTAINERS` alone, the listing succeeds, every inspect gets a
  403, and the log says "No image found" — a stack that is healthy, running and
  watching nothing. Found by pointing the first draft at a proxy and reading
  what Diun made of it rather than what the proxy answered. CI asserts the
  discovery count is greater than zero for exactly this reason.
- **The first scan runs the instant Diun starts, and can beat the proxy to
  readiness.** On a stack coming up together that produces `added=0 failed=0` —
  a scan that found nothing because there was nothing to talk to yet. The first
  CI run judged that first scan and called it a defect. The check waits for a
  scan that discovers something instead: racing startup is expected, never
  discovering anything is not.
- **Diun ignores `DOCKER_HOST`.** Its own setting is
  `DIUN_PROVIDERS_DOCKER_ENDPOINT`, and a proxy configured the other way is
  silently bypassed in favour of a unix socket that is not mounted: every scan
  ends with "Cannot create Docker client".
- **`max_tags` must be 1 for an exactly-pinned image.** With a larger window
  Diun reports every tag in it, including versions older than the one running,
  each reading as an invitation to downgrade.
- **`watch_repo` on a rolling tag is wrong.** Its digest is already watched;
  the labels only add a card per tag in the window. On one host that produced
  twenty cards in a minute.
- **A shell pipeline cannot begin a line with `|`.** The webhook sink's command
  was first written across a folded YAML scalar with the pipes leading each
  continuation line. It died instantly, restarted forever, and dropped out of
  Docker's DNS as it went — so Diun reported "no such host" for the sink, which
  reads like a network problem and was a shell one. The command is one line
  now, in exec form.
- **The sink serves one connection at a time.** BusyBox `nc` has no
  concurrency, and the first scan posts one notification per image within the
  same second, so the rest are refused while it restarts between accepts. That
  is the instrument's limit rather than a defect in delivery, and the test
  asserts what it can honestly assert: a POST arrived, and it was JSON.
- **The healthcheck is a subcommand, not a flag.** `diun healthcheck`;
  `diun --healthcheck` is what people write and it is not a thing.

[Unreleased]: https://github.com/heyvaldemar/diun-docker-compose/compare/v1.0.10...HEAD
[1.0.10]: https://github.com/heyvaldemar/diun-docker-compose/compare/v1.0.9...v1.0.10
[1.0.4]: https://github.com/heyvaldemar/diun-docker-compose/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/heyvaldemar/diun-docker-compose/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/heyvaldemar/diun-docker-compose/releases/tag/v1.0.2
[1.0.1]: https://github.com/heyvaldemar/diun-docker-compose/releases/tag/v1.0.1
[1.0.0]: https://github.com/heyvaldemar/diun-docker-compose/releases/tag/v1.0.0
