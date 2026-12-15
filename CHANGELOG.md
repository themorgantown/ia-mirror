# Changelog

## [1.2.6] - 2026-12-14

### Dependencies
- Bump `internetarchive` 5.12.1 → 5.13.0. The `ia` subcommand list is unchanged. The `IA_PYPI_VERSION` build-arg in `docker/Dockerfile`, `release-buildx.yml` and the README now also read 5.13.0. On `main` they had been left at 5.12.1 while `docker/requirements.txt` already moved. The Dockerfile declares this argument but does not use it, so the installed version always came from `docker/requirements.txt` and no image was affected.
- Bump `python-socketio` 5.18.1 → 5.20.0 (5.19.0 landed on `main` since v1.2.5). `Flask-SocketIO` 5.7.2 still requires only `python-socketio>=5.12.0`. The vendored Socket.IO client stays on the 4.x protocol.
- Bump `pip` 26.3 → 26.3.1 (build-time only; pip is removed from the final image).
- Bump the base image `python:3.15.2-alpine3.24` → `python:3.15.3-alpine3.25`. The Alpine minor bump brings newer OS packages, which is how OS-level CVE fixes reach the image.
- `Flask` 3.1.3, `Flask-CORS` 6.0.5, `Flask-SocketIO` 5.7.2, `gunicorn` 27.0.1, `pytest` 9.2.0, `pytest-flask` 1.3.0, vendored Socket.IO client 4.8.4 and vendored Bootstrap 5.3.9 are already at their latest releases. They are unchanged.

### CI/CD
- Bump `anchore/sbom-action` 0.24.3 → 0.24.4. Upstream updates Syft to 1.57.2 and remediates 12 vulnerabilities in the action's own dependencies. Its inputs are unchanged.
- Bump `peter-evans/create-issue-from-file` 6.0.0 → 6.1.0. Upstream adds an optional `type` input, which the workflows here do not use.
- `actions/checkout` 7.0.1, `actions/setup-python` 7.1.0, `actions/upload-artifact` 7.0.2, `docker/build-push-action` 7.4.0, `docker/login-action` 4.8.0, `docker/setup-buildx-action` 4.4.1, `docker/setup-qemu-action` 4.4.0, `hadolint/hadolint-action` 3.5.0 and `peter-evans/dockerhub-description` 5.0.0 are already at their latest releases. All actions remain pinned to immutable commit SHAs.

## [1.2.5] - 2026-11-23

### Fixed
- Downloads of files inside item subfolders (for example `Mozart/Volume 1(CD01).flac`) no longer fail with `[Errno 13] Permission denied`. Given a file object, `internetarchive`'s `File.download()` still creates the file's parent folders relative to the working directory, and the image's working directory `/app` is not writable. ia-mirror now asks the library for the HTTP response and writes the file itself.
- Interrupted downloads resume instead of restarting from zero. Each file downloads to `<name>.part`. A retry, or the next run, requests only the missing bytes with an HTTP `Range` header and restarts cleanly if the server ignores it. Large files on unreliable connections previously failed every attempt.
- A finished download is checked against the item's size (and MD5 with checksum verification) before it replaces the destination. Previously a dropped connection during the library's internal retry could leave a truncated file in place.
- The per-file retry loop now honors `--retries`/`IA_RETRIES` (default 5) unless `IA_DOWNLOAD_RETRIES` is set.
- `docker stop` now ends a CLI run within a few seconds and removes `.ia_status/lock.json`. Previously the stop timeout often expired first. SIGTERM now interrupts stalled downloads instead of waiting for the read timeout (900 s by default). Download status is saved at most every 2 seconds, where it was rewritten once per file, which on a network share fell minutes behind on large items. The speed sampler no longer delays exit.
- A lock left by a killed container no longer blocks the next run for 24 hours. Every container has a new hostname, so its PID cannot be checked. A running fetcher now refreshes a `heartbeat` in `lock.json` every 30 seconds, and a lock from another host whose heartbeat is older than `IA_LOCK_HEARTBEAT_STALE_SECONDS` (default 120) is replaced. Locks without a heartbeat keep the old `IA_LOCK_STALE_SECONDS` rule.
- `report.json` is written to a temporary file and then renamed. Opening it directly right after a rename over it failed with `[Errno 2]` on network shares, so the final report was lost.
- The entrypoint no longer runs `chown -R` on `/downloads`, which rewrote ownership of every file in a mounted music or media library. It now skips the chown when the `app` user can already write `/downloads`, which is the case on Docker Desktop and most network mounts. Otherwise it changes ownership of the top-level folder only.
- The healthcheck reports CLI-mode containers as healthy. It probed the Web UI port, which only runs in Web UI mode, so every CLI container showed `unhealthy`.
- SIGTERM during the startup size estimate no longer waits for it to stat every local file.

## [1.2.4] - 2026-11-15

### Dependencies
- Bump `gunicorn` 26.2.0 → 27.0.1. Gunicorn 27 fixes request handling on kept-alive connections during `gthread` worker shutdown.
- Bump the base image from `python:3.14.10-alpine3.24` to `python:3.15.2-alpine3.24` after verifying the application and tests on Python 3.15.
- Bump vendored Bootstrap CSS and JavaScript 5.3.8 → 5.3.9.
- Changes already on `main` since v1.2.3: `pip` 26.2.2 → 26.3, `Flask-SocketIO` 5.7.0 → 5.7.2, `python-socketio` 5.17.1 → 5.18.1, and the Python base image 3.14.9 → 3.14.10 before this release's Python 3.15 update.
- `internetarchive` 5.12.1, `Flask` 3.1.3, `Flask-CORS` 6.0.5, `pytest` 9.2.0, `pytest-flask` 1.3.0, and vendored Socket.IO client 4.8.4 are current and unchanged.

### CI/CD
- `docker/login-action` 4.6.0 → 4.8.0 was merged since v1.2.3. All GitHub Actions pins were checked against their latest releases and remain pinned to immutable commit SHAs.

## [1.2.3] - 2026-11-01

### Dependencies
- Bump `python-socketio` 5.17.0 → 5.17.1
- Bump `pytest` 9.1.1 → 9.2.0 (test-only)
- `internetarchive` 5.12.1, `pip` 26.2.2, `Flask` 3.1.3, `Flask-CORS` 6.0.5, `Flask-SocketIO` 5.7.0, `gunicorn` 26.2.0 and `pytest-flask` 1.3.0 are already at their latest releases. They are unchanged

## [1.2.2] - 2026-10-23

### Dependencies
- Bump `internetarchive` 5.11.1 → 5.12.1. Upstream now declares `certifi>=2026.10.19`, which drops trust in the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2), and its dependency floors pull in `urllib3` 2.8.0 past CVE-2026-97687, CVE-2026-97688 and CVE-2026-97689. The image now ships `certifi` 2026.10.19 and `urllib3` 2.8.0. `ia --insecure` now warns on every call; `ia-mirror` never passes it. The `ia` subcommand list is unchanged
- Bump `pip` 26.2.1 → 26.2.2 (build-time only; pip is removed from the final image)
- Bump base image `python` 3.14.8-alpine3.24 → 3.14.9-alpine3.24. The 3.14 line is still held; a patch release is not the place to move to 3.15.1
- `Flask` 3.1.3, `Flask-CORS` 6.0.5, `Flask-SocketIO` 5.7.0, `gunicorn` 26.2.0, `python-socketio` 5.17.0, `pytest` 9.1.1, `pytest-flask` 1.3.0, vendored `Socket.IO` client 4.8.4, and vendored `Bootstrap` 5.3.8 are already at their latest releases. They are unchanged

### CI/CD
- Bump `actions/setup-python` 7.0.0 → 7.1.0. Upstream adds `mirror` inputs and clearer error messages; `ci.yml` uses neither
- All actions remain pinned to immutable commit SHAs

## [1.2.1] - 2026-10-15

### Dependencies
- Bump `Flask-SocketIO` 5.6.1 → 5.7.0. Upstream improves error handling in class-based namespaces, replaces a bare `except`, and integrates better with pytest. `ia-mirror` registers plain function handlers, not class-based namespaces, so app behavior is unchanged. 5.7.0 still requires `python-socketio>=5.12.0`, which the pinned 5.17.0 satisfies
- Base image stays on `python` 3.14.8-alpine3.24. Python 3.15.0 is now final, but a patch release is not the place to move to a new interpreter minor, so the 3.14 line is held
- `internetarchive` 5.11.1, `Flask` 3.1.3, `Flask-CORS` 6.0.5, `gunicorn` 26.2.0, `python-socketio` 5.17.0, `pip` 26.2.1, `pytest` 9.1.1, `pytest-flask` 1.3.0, vendored `Socket.IO` client 4.8.4, and vendored `Bootstrap` 5.3.8 are already at their latest releases. They are unchanged

### CI/CD
- Bump `actions/upload-artifact` 7.0.1 → 7.0.2 (supersedes Dependabot #63). It retries artifact transfers on HTTP 429 and honors `Retry-After`
- `actions/checkout` 7.0.1, `actions/setup-python` 7.0.0, `anchore/sbom-action` 0.24.3, `docker/build-push-action` 7.4.0, `docker/login-action` 4.6.0, `docker/setup-buildx-action` 4.4.1, `docker/setup-qemu-action` 4.4.0, `hadolint/hadolint-action` 3.5.0, `peter-evans/create-issue-from-file` 6.0.0, and `peter-evans/dockerhub-description` 5.0.0 are already at their latest releases
- All actions remain pinned to immutable commit SHAs

## [1.2.0] - 2026-10-05

### Added
- **Collection detection in the Web UI.** Pasting a collection URL or identifier (for example `https://archive.org/details/hvconnectdrone`) now asks "Collection detected, do you want to download all items in that collection?" before starting, and shows the item count. **Download all items** runs the job in collection mode; **Metadata only** keeps the old behavior of fetching just the collection's own page files. Previously a pasted collection silently downloaded only that metadata unless you had found the Collection Mode checkbox under Advanced. Collection mode stays off unless you choose it.
- **Filtered collection URLs.** A collection URL that carries archive.org search filters (`?and[]=subject:"Poughkeepsie"`, `not[]=...`, `query=...`) now downloads only the matching items. Filters are translated with archive.org's own semantics: several values of one field are ORed and different fields are ANDed. This was checked against archive.org, where Poughkeepsie + Summer on `hvconnectdrone` gives 380 results, the OR count. Item counts come from archive.org's search engine, which matches subject phrases a little more loosely than the website's facet checkboxes, so multi-word subjects can be off by a few items.
- **Search-page URLs.** Pasting an `archive.org/search?query=...` URL, facet filters included, downloads every matching item into `/downloads/search-<query>/<item>/` (for example `search-poughkeepsie-drone`). The UI confirms the result count first. On the CLI this is `fetcher.py --search QUERY`, where the identifier only names the folder. A search with no results fails the run. Full-text, TV-caption and radio searches (`sin=`) are rejected, because `ia search` cannot query those indexes.
- `fetcher.py --query QUERY` narrows `--collection` to items matching a search query. It requires `--collection`, and a query that matches nothing fails the run instead of falling back to downloading the collection's own item.
- `POST /api/inspect` reports, per input line, the identifier, URL filter, whether it is a collection or a search page, and the matching item count. `/api/queue/add` and `/api/job/start` accept `collection_ids` to choose which collections to expand.
- **Live Log panel.** It appears as soon as a job starts writing and streams the log over the existing `log_line` Socket.IO event. The UI previously received that event but never displayed it. Lines are color-coded by level, with a warnings-and-errors filter, text search, Follow (pauses when you scroll up), Copy, and a download link for the job's `ia_download.log`. A page reload mid-job restores the recent lines without duplicates, keyed by log line id. It keeps the newest 2,000 lines.
- **Collection progress.** The progress console now shows `searching collection`, then `fetching metadata` with an `N / total items` counter and the last item fetched, while a collection or search job lists its items and fetches their manifests. Before, it sat at 0% for this whole phase, which takes about 80 seconds for 90 items.
- Collection and search runs fetch item manifests `--concurrency` at a time instead of one by one. The gain is modest: archive.org's metadata API answers a short burst at once, then about one request per second per client (measured 2026-10-05). So this mostly shortens the start of a large collection, and big runs still take roughly a second per item.

### Fixed
- Every fetcher log line was printed twice, once as `INFO:root:...`. That doubled the Web UI log and container output. The health-check server logged before logging was configured, which made Python install a default stderr handler, and `init_logging` now clears it.
- Batch input split archive.org URLs at commas, breaking filters such as `subject:"Hudson, NY"`. URLs are now kept whole.
- The progress console now resets when the next queued job starts, instead of carrying the previous job's file counts over.
- Progress console labels are aligned (`QUEUE` and `CURRENT FILE` were one column short).
- Collection runs overwrote `.ia_status/metadata.json` once per item, so it ended up holding the last item's manifest. It is now written only for the identifier being mirrored, which also keeps the parallel manifest fetches from writing it concurrently.

### Dependencies
- Bump base image `python` 3.14.7-alpine3.24 → 3.14.8-alpine3.24 (Alpine 3.24.2). Python 3.15.0 is still at rc2, so the 3.14 line is held
- Bump `python-socketio` 5.16.4 → 5.17.0. Upstream now refuses to let a client join another client's private `sid` room. `ia-mirror`'s socket handlers never join rooms, so app behavior is unchanged. `Flask-SocketIO` 5.6.1 requires `python-socketio>=5.12.0`, which 5.17.0 satisfies
- Bump vendored `Socket.IO` client 4.8.3 → 4.8.4 (`docker/static/vendor/socket.io.min.js`). The client stays on the 4.x line that the 5.x `python-socketio` server speaks
- `internetarchive` 5.11.1, `Flask` 3.1.3, `Flask-CORS` 6.0.5, `Flask-SocketIO` 5.6.1, `gunicorn` 26.2.0, `pip` 26.2.1, `pytest` 9.1.1, `pytest-flask` 1.3.0, and vendored `Bootstrap` 5.3.8 are already at their latest releases. They are unchanged

### CI/CD
- Bump `docker/setup-qemu-action` 4.2.0 → 4.4.0. Dependabot took it to 4.3.0 in #58 and this release takes it to 4.4.0
- Bump `docker/build-push-action` 7.3.0 → 7.4.0 (Dependabot, #62)
- Bump `docker/setup-buildx-action` 4.3.0 → 4.4.1. 4.4.0 pre-pulls the BuildKit image before it creates the builder, and 4.4.1 skips that pre-pull for explicit endpoints
- Bump `anchore/sbom-action` 0.24.0 → 0.24.3. These are maintenance releases with no input changes
- `actions/checkout` 7.0.1, `actions/setup-python` 7.0.0, `actions/upload-artifact` 7.0.1, `docker/login-action` 4.6.0, `hadolint/hadolint-action` 3.5.0, `peter-evans/create-issue-from-file` 6.0.0, and `peter-evans/dockerhub-description` 5.0.0 are already at their latest releases
- All actions remain pinned to immutable commit SHAs

### Documentation
- Re-audited "What ia-mirror Adds Beyond `internetarchive`" against `internetarchive` 5.11.1 and the code:
  - The Web UI row claimed a file browser, job history, and queue reorder/delete controls. Those exist only as REST endpoints, and the row now says so.
  - The backoff row said ia-mirror backs off on HTTP 429/5xx. It actually backs off on any failed download attempt, timeouts included. The row also omitted that upstream already retries each request on 429/500-504 with exponential backoff.
  - "Unraid-oriented defaults" is dropped, because the repo ships no Unraid template.
  - `WEB_*` variables are server settings, not env-to-argument injection.
  - A new row covers collection, filtered-collection, and search-page URLs, against upstream's `ia download --search`.
- Documented collection prompts, filtered and search-page URLs, the live log, `/api/inspect`, `collection_ids`, and `--collection --query` / `--search` CLI examples.

## [1.1.8] - 2026-08-24

### Dependencies
- Bump base image `python` 3.14.6-alpine3.24 → 3.14.7-alpine3.24
- Bump `internetarchive` 5.11.0 → 5.11.1 — task-log retrieval now goes to `archive.org` instead of `catalogd.archive.org`, which is VPN-restricted; `ia tasks --get-task-log` previously timed out for everyone outside Archive.org
- Bump `gunicorn` 26.0.0 → 26.2.0 — includes an HTTP/2 security fix. The new cleartext-HTTP/2 (`http2_cleartext`) option defaults to `off`, so the served protocol is unchanged
- Bump vendored `Socket.IO` client 4.8.1 → 4.8.3 (`docker/static/vendor/socket.io.min.js`)
- `ARG IA_PYPI_VERSION` in `docker/Dockerfile`, the `IA_PYPI_VERSION` build arg in `release-buildx.yml`, and the README build example all track `requirements.txt` at 5.11.1
- `Flask` 3.1.3, `Flask-CORS` 6.0.5, `Flask-SocketIO` 5.6.1, `python-socketio` 5.16.4, `pip` 26.2.1, `pytest` 9.1.1, `pytest-flask` 1.3.0, and vendored `Bootstrap` 5.3.8 are already at their latest releases — unchanged

### CI/CD
- Bump `hadolint/hadolint-action` 3.4.0 → 3.5.0 (ships hadolint 2.15.1). `docker/Dockerfile` lints clean against 2.15.1 with the existing `DL3008` ignore
- Bump `docker/setup-buildx-action` 4.2.0 → 4.3.0
- Bump `actions/setup-python` 6.3.0 → 7.0.0. The major bump drops the `pip-install` input, which `ci.yml` never used
- All actions remain pinned to immutable commit SHAs

### Tooling
- Fix three developer commands and the matching VS Code task that could never have worked: `docker run ia-mirror:local --print-effective-config` and the `test-item` dry-run both hang forever, because `entrypoint.sh` defaults `WEB_ENABLED=true` and in that mode `exec`s Gunicorn and discards the CLI arguments. All now pass `-e WEB_ENABLED=false`.
- Fix the "Run pip audit" VS Code task. It shelled into the image to `pip install pip-audit`, but pip was removed from the image in v1.1.7, so the task silently produced no output and no failure. It now audits `docker/requirements.txt` from an isolated host venv, matching `ci.yml`.
- Replace hardcoded `/Users/daniel/...` paths in `.vscode/tasks.json` with `${workspaceFolder}`.
- Add `/upgrade`, `/increment-version`, and `/release-prep` slash commands, and rewrite the five existing ones with frontmatter, explicit success criteria, and the build-cache and `WEB_ENABLED` gotchas documented inline.
- Correct a CHANGELOG heading typo: the v1.1.6 section was labelled `[1.1.16] - 2026-08-3`, which sorted out of order and named a version that was never tagged.

### Documentation
- Re-audit the "What ia-mirror Adds Beyond `internetarchive`" table against `internetarchive` 5.11.1; several "Not native" claims had gone stale:
  - Upstream's command list now includes `flag` and `simplelists`, which the intro paragraph omitted.
  - "Estimate and cost reporting — Not native" was wrong: `ia download --dry-run` exists. Only the size/time/cost estimation is additive.
  - "Verify-only mirror checks" now names upstream's `-C/--checksum` and `--checksum-archive`, which skip during a download; the standalone verify pass is still the additive part.
  - "Polite global backoff controls" now notes upstream honors `Retry-After` (added in 5.6.0).
  - "Built-in parallel mirror workers" now distinguishes upstream's `range_jobs` (5.10.0), which parallelizes byte ranges within one file, from multi-item concurrency, which upstream still lacks.
  - The table now states which `internetarchive` version it compares against.
- Note two inherited upstream behaviors: downloads have not counted toward archive.org view counts since 5.9.0 (`cnt=0` by default, and `ia-mirror` does not expose the `--count-views` opt-in), and `--range`/`--stdout` partial fetches are upstream-only.
- Document `IA_USER_AGENT_SUFFIX`. `docker/entrypoint.sh` has supported it since `internetarchive` 5.7.2 — writing it to the `[general]` section of `ia.ini` in both runtime modes — but neither the README nor `docker/example.env` mentioned it. Both now document it.

## [1.1.7] - 2026-08-16

### Security
- Bump base image `python` 3.14.6-alpine3.23 → 3.14.6-alpine3.24. Alpine 3.23 ships `sqlite-libs` 3.51.2-r0, which has no fixed release for CVE-2026-11822 and CVE-2026-11824 (both High, reported by Docker Scout in #43 and #49). Alpine 3.24 ships 3.53.2-r0, above the `<=3.51.2-r0` affected range for both. Docker Scout rates the 3.24 base at 0 critical / 0 high / 0 medium / 0 low.
- Remove `pip` and `ensurepip` from the final image. After the sqlite fix, pip's vendored dependency SBOM (`pip/_vendor/bom.cdx.json`, declaring msgpack 1.1.2 and setuptools 70.3.0) was the only remaining source of High findings — CVE-2026-57585 / GHSA-6v7p-g79w-8964 and CVE-2025-47273. pip 26.2.1 still vendors both, so there is no version to upgrade to. Nothing at runtime imports pip, so it is uninstalled after `requirements.txt` is installed. The published image now scans 0C / 0H / 0M / 0L and is 35 MB instead of 42 MB.
  - Consequence: `pip install` no longer works inside a running container. Add packages to `docker/requirements.txt` and rebuild.

### Dependencies
- Bump `pip` 26.2 → 26.2.1 and `python-socketio` 5.16.3 → 5.16.4 (automated biweekly update, commit 58437f4 — landed on `main` unreleased)

### Fixed
- `VERSION` and `ARG PROJECT_VERSION` in `docker/Dockerfile` were left at 1.1.4 through the v1.1.5 and v1.1.6 tags, so the `org.opencontainers.image.version` label on those images was wrong. Both now read 1.1.7.
- The Web UI integration test (`tests/runtests.sh`) never actually ran. It published the container port but did not pass `WEB_HOST=0.0.0.0`, so Gunicorn stayed bound to the container's loopback and every request from the host timed out — the whole test reported as "Container failed to start".
- With that fixed, the same test exposed a race: it waited for `queue_length` to reach 0 before checking job history, but a job leaves the queue when it *starts* running, not when it finishes. It now polls `/api/jobs` for a terminal (`completed`/`failed`) status.

## [1.1.6] - 2026-08-03

### Fixed
- **Web UI jobs were silently rewritten by leftover CLI environment variables.** `fetcher.py` applied `IA_*` settings on top of arguments it had already been given, and the boolean switches were one-way — nothing on the command line could turn one back off. A stale `IA_RESUMEFOLDERS=1` in `docker/live.env` therefore forced every queued download into resumefolders mode, which only ever matches `*.zip`; any item without a zip failed with `❌ No matching files.` and exit code 1 while the UI showed the job's glob as `*`. `IA_COLLECTION=1` leaked the same way, sending single items down the collection lookup path first.
- Job-configuring `IA_*` variables are now stripped from the fetcher subprocess in Web UI mode (`web/jobs.py`, `JOB_CONFIG_ENV_VARS`). A job's own config is the only thing that describes it. Credentials and operational tuning the UI does not expose (`IA_ACCESS_KEY`, `IA_SECRET_KEY`, `IA_LOG_LEVEL`, `IA_DOWNLOAD_RETRIES`, `IA_BACKOFF_*`, timeouts) still pass through.
- On the command line, `IA_*` variables are now strictly *defaults*: an explicitly passed argument always wins (`--glob '*'` beats `IA_GLOB=*.zip`). Options left unspecified are still seeded from the environment, so existing CLI setups behave as before.
- Correct the placeholder-identifier error message, which told Web UI users to edit `IA_IDENTIFIER` in `docker-compose.yml` — a variable that no longer affects their jobs.

### Changed
- Extract `build_parser()` out of `main()` in `fetcher.py` so tests exercise the real options and dests instead of a hand-maintained copy.
- `docker/example.env` marks the download-settings block CLI-mode-only; it previously advertised that those values "can also seed Web UI job defaults", which is exactly the behaviour that caused the bug.
- README documents that Web UI jobs ignore `IA_*` job settings, and that explicit CLI arguments beat the environment.

## [1.1.4] - 2026-08-03

### Dependencies
- Bump base image `python` 3.14.5-alpine3.23 → 3.14.6-alpine3.23
- Bump `pip` 26.1.2 → 26.2
- Bump `internetarchive` 5.9.0 → 5.11.0
- Bump `python-socketio` 5.16.2 → 5.16.3
- Bump `pytest` 9.1.0 → 9.1.1
- Bump vendored `Bootstrap` 5.3.0 → 5.3.8 (`docker/static/vendor/`)

### CI/CD
- Bump `actions/checkout` 6.0.3 → 7.0.1 (runs on the Node 24 runner)
- Bump `actions/setup-python` 6.2.0 → 6.3.0
- Bump `docker/login-action` 4.2.0 → 4.6.0
- Bump `docker/setup-qemu-action` 4.1.0 → 4.2.0
- Bump `docker/setup-buildx-action` 4.1.0 → 4.2.0
- Bump `docker/build-push-action` 7.2.0 → 7.3.0
- Bump `hadolint/hadolint-action` 3.3.0 → 3.4.0
- All actions remain pinned to immutable commit SHAs

### Fixed
- `VERSION` was stuck at 1.0.3 and `ARG PROJECT_VERSION` in `docker/Dockerfile` was stuck at 1.0.3 — both now track the released version, so the `org.opencontainers.image.version` label on default builds is no longer wrong
- `ARG IA_PYPI_VERSION` in `docker/Dockerfile`, the `IA_PYPI_VERSION` build arg in `release-buildx.yml`, and the build example in the README were all pinned to 5.8.0 while `requirements.txt` had moved on — all now read 5.11.0
- Rewrite the `HEALTHCHECK` command in JSON exec form (`["sh", "-c", ...]`) — hadolint 3.4.0 promoted `DL3025` to a CI failure on the previous shell form. Behaviour is unchanged: the probe still exits 0 when the API answers and 1 when it does not

## [1.1.3] - 2026-06-15

### Fixed
- Replace `curl` with a Python `urllib` call in the container `HEALTHCHECK` — the Alpine base image ships no `curl`, so the healthcheck was failing on every probe
- Remove `coreutils` from the Dockerfile package list and pin `pip` in `requirements.txt`

## [1.1.2] - 2026-06-15

### CI/CD
- Bump `peter-evans/create-issue-from-file` from 5.0.1 to 6.0.0 in Docker Scout monitor workflow

## [1.1.1] - 2026-06-15

### Dependencies
- Bump `internetarchive` 5.8.0 → 5.9.0
- Bump `Flask-CORS` 6.0.2 → 6.0.5
- Bump `python-socketio` 5.16.1 → 5.16.2
- Bump `pytest` 9.0.3 → 9.1.0

## [1.1.0] - 2026-06-12

### Security
- Default `WEB_HOST` to `127.0.0.1` instead of `0.0.0.0` in `entrypoint.sh` — prevents accidental network exposure when running without a reverse proxy
- Redact `ia_access_key` and `ia_secret_key` from `GET /api/config` responses — credentials no longer leak through the status API
- Pin all GitHub Actions workflows to exact commit SHAs — hardens supply chain against tag-mutable third-party actions
- Add `CODEOWNERS` file requiring review on all workflow file changes
- Add HTTP security headers to every response: `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`
- Add `.gitleaks.toml` with IA credential scanning rules to catch accidental secret commits

### Features
- **Job log persistence**: Store up to 500 log lines per job in a new `job_logs` SQLite table — clients that refresh mid-job or reconnect can retrieve buffered output instead of missing it
- **New endpoint** `GET /api/jobs/<id>/logs` — returns buffered log lines for any job, live or completed
- **Orphaned job recovery**: On worker startup, reset any jobs stuck in `running` state to `failed` with message "Interrupted: worker restarted" — prevents silently blocked queues after crashes or container restarts
- **Per-file retry with exponential backoff**: `download_single_file` retries failed downloads up to `IA_DOWNLOAD_RETRIES` times (default 3), with delay doubling from `IA_RETRY_BACKOFF_BASE` seconds (default 5s); respects shutdown signal during sleep
- **CORS support**: Web API now accepts cross-origin requests via `Flask-CORS`
- Improved path validation across file browser API endpoints
- **Configurable host download directory**: `GET /api/config` returns `host_download_dir` (derived from `DOWNLOAD_DIR` env); `POST /api/config` persists a desired-next value; UI settings modal shows the current path, accepts a new value, and displays a restart-required snippet with a copy button — clarifies that changing the mount requires editing `.env` and restarting
- Add `.env.example` for `DOWNLOAD_DIR`/`DATA_DIR`; `docker-compose.yml` uses these vars for volume mounts

### UI
- Switch from dark terminal aesthetic to a clean light theme throughout the web UI
- Fix operation dropdown visibility — was invisible against the dark custom background; now uses standard browser `<select>` appearance with visible arrow
- All form controls (inputs, selects, buttons) use standard browser styling: white background, gray border, blue focus ring
- Buttons use 4px border-radius with proper solid and ghost variants
- Terminal and progress output areas intentionally retain dark styling for readability
- Remove `data-bs-theme=dark` from modals
- Update brand kicker text

### Fixed
- `docker-compose.yml` now sets `WEB_HOST=0.0.0.0` inside the container and publishes the UI on `127.0.0.1:17865` — without this, the new `WEB_HOST` hardening default left the published port unreachable while the healthcheck still passed

### Documentation
- Expand README with a detailed feature comparison between ia-mirror and the base `internetarchive` library
- Add new environment variable examples to `example.env` (`IA_DOWNLOAD_RETRIES`, `IA_RETRY_BACKOFF_BASE`)
- Full README review: corrected `IA_CONCURRENCY` default (4, not 5) and `WEB_HOST` default (`127.0.0.1`); documented the `DOWNLOAD_DIR`/`.env` download-location workflow with macOS/Windows/Linux examples; added Windows shell notes, missing API endpoints (job logs, unlock, watcher, clear-history), and a troubleshooting entry for the healthy-but-unreachable UI case; moved the project description above the comparison table

### CI/CD
- Pin `docker-scout-monitor.yml`, `release-buildx.yml`, `sync-readme-to-dockerhub.yml`, and `ci.yml` workflow actions to immutable commit SHAs

---

## [1.0.3] - 2026-05-17

### Features
- **Enhanced Recent Downloads panel**: default look-back window expanded from 7 → 30 days; panel now shows only `completed` jobs (not queued/running); job cards display identifier, file size, destination path, and completion date
- **Switch to Alpine base image**: smaller Docker footprint, faster pulls

### Fixed
- `update_worker_state()` used `None` as a sentinel, making it impossible to explicitly clear the active job field; replaced with an `_UNSET` sentinel object
- Fixed `isRunning` assignment on queue-add in the JS client
- Fixed a null-guard missing on `percentEl` in the JS progress renderer
- Missing newline at end of `Dockerfile`

### Documentation
- Expand README with a detailed feature comparison between ia-mirror and the base `internetarchive` library

## [1.0.2] - 2026-05-15

### Testing
- **Test suite overhaul**: Replaced `test_ui.py`, `test_file_browser.py`, and `test_watcher.py` with structured new files — `test_fetcher.py`, `test_file_browser_api.py`, `test_watcher_service.py`, and `test_web_backend.py`; reworked `runtests.sh` for improved reliability
- Add `tests/test_web_backend.py` with coverage for the recent downloads API endpoint

### Developer Experience
- Add `scripts/check_dependencies.py` — validates all runtime Python dependencies are importable and reports missing packages
- Add `.vscode/tasks.json` with tasks for hadolint Dockerfile linting and Python syntax checking (`python -m py_compile`)
- Add `docker/example.env` listing all supported environment variables with comments
- Add `README_webui.md` with dedicated web UI documentation
- Add `.DS_Store` to `.gitignore`

### CI/CD
- **Enhanced Docker Scout workflow**: CVE and recommendations output written to structured files; exit code 2 treated as "vulnerabilities found" rather than a hard failure; issue creation conditioned on `vulns_found` output; recommendations wrapped in fenced block with empty/null handling
- Bump GitHub Actions versions across all workflows
- Dockerfile: use `--no-install-recommends` for system package installs

## [0.4.0] - 2025-12-19

### Architecture
- **Native Python API**: Replaced `ia` CLI subprocesses with direct `internetarchive` library usage for better performance and control.
- **Native Throttling**: Implemented Token Bucket algorithm for bandwidth limiting, removing `trickle` dependency.
- **Metadata Caching**: Local caching of item metadata in `.ia_status/metadata.json` to reduce API calls.

### Features
- **Advanced Sync**: New `--sync` / `IA_SYNC` mode to delete local files not present in the remote item.
- **Health Check Server**: New HTTP server (default port 8080) exposing real-time `report.json`.
- **Expanded API Support**: Added `--source`, `--on-the-fly`, `--xml-names`, `--ignore-existing`, `--no-directories`.
- **Verification Levels**: Added `--verify-mode` (`exists`, `size`, `checksum`).

### Security & Maintenance
- **Base Image**: Updated to `python:3.14-slim`.
- **Docker Scout**: Added monthly vulnerability scanning workflow.
- Bump hadolint/hadolint-action from 3.2.0 to 3.3.0
- Bump anchore/sbom-action from 0.20.5 to 0.20.6
- Bump docker/login-action from 3.5.0 to 3.6.0
- Bump peter-evans/dockerhub-description from 4.0.2 to 5.0.0

### Documentation
- Update version examples to v0.4.0 in CLAUDE.md

## [0.3.0] - 2025-10-28

### Features
- Add multi-glob include support (`-g/--glob` repeatable and comma-separated)
- Add exclude filters (`-x/--exclude`) and extension filters (`-f/--format`)
- Add lockfile safety (default on) stored under `.ia_status/lock.json` with PID/host/uuid; `--no-lock` and `IA_NO_LOCK` to disable
- Emit structured `report.json` for `--dry-run` and `--estimate-only` with counts/sizes/ETA
- Implement polite exponential backoff with jitter on HTTP 429/5xx; defaults enabled and tunable via `--backoff-*` and env vars

### Behavior
- Bandwidth caps remain opt-in only; no throttling unless `--max-mbps` (or `IA_MAX_MBPS`) is set
- `resumefolders` continues to operate on `.zip` files and now honors excludes

### Configuration
- New envs: `IA_EXCLUDE`, `IA_FORMAT`, `IA_NO_LOCK`, `IA_NO_BACKOFF`, `IA_BACKOFF_BASE`, `IA_BACKOFF_MAX`, `IA_BACKOFF_MULTIPLIER`, `IA_BACKOFF_JITTER`

### Documentation
- README: document new flags/envs, lockfile location, and structured report behavior
- example.env: add commented examples for filters, lock override, and clarify bandwidth cap is off by default

## [0.3.1] - 2025-10-28

### Features
- Optional batch mode: `--use-batch-source` to process a two-column CSV (`source,destdir`) running multiple mirrors sequentially
- Env support: `IA_USE_BATCH_SOURCE`, `IA_BATCH_SOURCE_PATH`

### Documentation
- README: add batch mode usage and CSV example
- Add `batch_source.csv` example to repository root

## [0.2.2] - 2025-10-19

### Security
- Upgrade internetarchive from 5.5.1 to 5.7.0
- Fix critical directory traversal vulnerability
- Add automatic filename sanitization and path resolution checks

### Development
- Enhanced Claude AI workspace configuration
- Consolidated development documentation into CLAUDE.md
- Added custom slash commands for Docker workflows
- Removed obsolete development.md and dev_guidelines_for_ai.md files

## [0.2.1] - 2025-10-09

### Features
- Add IA_LOG_LEVEL and stream logs to stdout
- Status files moved to destination (`.ia_status/`) and snapshot `report.json` on exit or interruption
- Entrypoint now supports creating `~/.config/ia/ia.ini` from `IA_ACCESS_KEY`/`IA_SECRET_KEY` env vars

### Docker
- Dockerfile: pinned `internetarchive` via build ARG `IA_PYPI_VERSION`; set HOME/XDG_CONFIG_HOME
- Add Docker Compose support for local development
- Update Dockerfile to fix vulnerability

### Documentation
- README expanded with usage, buildx example, and config docs

### Dependencies
- Bump actions/checkout from 4 to 5
- Bump hadolint/hadolint-action from 3.1.0 to 3.2.0
- Bump actions/setup-python from 5.6.0 to 6.0.0

## [0.2.0] - 2025-09-18

### Features
- Improve logging in `fetcher.py` and `entrypoint.sh` to provide more context and aid in debugging
- Add dynamic ETA calculation and speed sampling for downloads

### Documentation
- Overhaul README.md to be more comprehensive and user-friendly
- Update version to 0.2.0
- Delete temporary logging documentation files

## [0.1.5] - 2025-09-18

### Features
- Update glob patterns in documentation
- Add Python tools for analysis and ZIP processing

### Tools
- Add parallel_ia_resume.py for resuming downloads
- Add zip_audio_archive_processor.py for audio archive processing

## [0.1.4] - 2025-09-05

### Security
- Rebuild with internetarchive 5.5.1 to address CVE-2025-58438

## [0.1.2] - 2025-09-03

### CI/CD
- Push Docker Hub tags (including 0.1.2) and remove GitHub release step
- Fix CI ignore patterns
- Update README synchronization

## [0.1.1] - 2025-09-02

### Initial Release
- Initial Docker implementation with Internet Archive CLI wrapper
- Basic CI/CD pipeline setup
- GitHub Actions workflows for multi-arch builds
- Docker Hub README synchronization
- Basic documentation and configuration files
