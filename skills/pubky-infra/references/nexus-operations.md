# Operate the Nexus indexer

Nexus is the read-side indexer for the Pubky social graph. It ingests homeserver event streams
into Neo4j and Redis and serves a read-only REST API: `/v1` (current) and `/v0` (frozen). It never
accepts content writes. The write-to-homeserver / read-from-Nexus split and the `/events/` /
`/events-stream` contract are canonical in
[`concepts.md`](../../pubky/references/concepts.md#homeserver-write-vs-nexus-read). This file
covers operations only. To **consume** the API, see
[`nexus-api.md`](../../pubky/references/nexus-api.md).

> **Pre-1.0 and drift-prone.** No release covers this surface. `/v0` is **frozen** (fixes only, no
> new routes or fields) and is removed once every client is on `/v1`; that date is open. `/v1`
> gets every new feature and carries no stability promise: treat both as breaking-change-prone.
> The `/pub` path layout the watcher parses is not stabilized, and the data contract is moving:
> Nexus now reads the `pubky.app` and `social/v1` namespaces through
> [`pubky-social-specs`](https://github.com/pubky/pubky-social-specs), a git dependency that
> replaced `pubky-app-specs`. Config keys, job names and instrument names drift between builds.
> Guardrail: [`shipped-vs-planned.md`](../../pubky/references/shipped-vs-planned.md). Source of
> truth: [`pubky-nexus`](https://github.com/pubky/pubky-nexus).

## Versions: what you are actually running

- **No release matches this surface.** The latest tag is still `v0.3.1` (2025-02-20). All four
  crates (`nexusd`, `nexus-common`, `nexus-watcher`, `nexus-webapi`) declare `0.4.1`. This file is
  pinned to `main` @ [`9a69379`](https://github.com/pubky/pubky-nexus/tree/9a69379ec72c)
  (2026-12-01, #1253). `main` has since moved one commit, to `e3911d9f` (#1262, 2026-12-02), which
  changes only the [key republisher](#the-api-keypair-and-key-republisher).
- **Nexus is not 1.0.0.** Since #1248 the root
  [`Cargo.toml`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/Cargo.toml#L12-L15) has
  `[workspace.package] version = "1.0.0"`, but no crate inherits it. Builds and `/info` still
  report `0.4.1`.
- **Production and staging** (checked 2026-12-02) report `0.4.1` @ `2e0b09bd` (#1129,
  2026-11-18), 17 commits behind the pin. Check any deployment with `GET /v0/info` or
  `GET /v1/info` (same body): `name`, `description`, `homepage`, `license`, `repository`,
  `version`, `commit_hash`, `last_index_snapshot` and `base_file_url` (prod
  `/home/pubky/static/files`, staging `/home/pubky-stag/static/files`).
- **Dependencies at the pin** (`Cargo.lock`): `pubky` 0.18.0, `pkarr` 8.1.0, `neo4rs` 0.8.0,
  `pubky-social-specs` 1.0.0 from git rev `3224ce2c`. The deployed `2e0b09bd` uses `pubky` 0.10.0
  and specs rev `acde362` (1.0.0-alpha.5).
- **Build the image yourself from a pinned commit** with the repo `Dockerfile` (see
  [Deploying](#deploying)). `cargo build` needs network access to `github.com`, because
  `pubky-social-specs` is a git dependency (the builder stage already installs `git`).
- **Do not pull `synonymsoft/pubky-nexus` from Docker Hub.** It has only three stale commit
  builds, not releases: `latest` and `716b64fc561a…` (both pushed 2026-05-29) and `ca5ea6391c8f…`
  (pushed 2025-11-27). They did not come from
  [`docker.yml`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/.github/workflows/docker.yml),
  which runs only on `v*.*.*` tag pushes and tags the image with the git tag name and `latest`.

**(main-only)** below means the change is **not** in the deployed `2e0b09bd`
([compare](https://github.com/pubky/pubky-nexus/compare/2e0b09bd42c3...9a69379ec72c)). Main-only
at the pin:

- **watcher:** event lines stored with their homeserver key (#1227); content fetched from the
  homeserver that delivered the event (#1253); homeserver 4xx not retried (#1233); per-user read
  re-checks the mapping after the fetch (#1246); a retry is dropped when the user is mapped to
  another homeserver (#1252); deleted users stay on read lists (#1239)
- **data and API:** user details read from the graph, `User:Details` cache retired, user search
  state (#1153); resource changes feed and its seed jobs (#1189); external post references
  (#1185); reads no longer re-cache a follow while it is being deleted (#1257); API-only changes
  #1232, #1238, #1241, #1242 (see [`nexus-api.md`](../../pubky/references/nexus-api.md))
- **config and build:** the API's pkarr client follows `[stack.net] testnet` (commits `3541ff8b`,
  `80265b4a`); `pubky` 0.18 (#1248)
- **migrations:** the six newest (see [Migrations at the pin](#migrations-at-the-pin))

Already deployed, so untagged: #1222 (event lines split at the first space), #1225 (resolver
`NoRecord` / `IgnoredOlder`), #1200, #1230, #1231 (post uniqueness per author), #1129
(`pubky-social-specs`, `pubky` 0.10, the per-user epoch pipeline, the `/v1` API), #1226, #1235,
#1236.

## Architecture

| Crate | Role |
| :-- | :-- |
| `nexus-webapi` | REST API server (`/v1` current, `/v0` frozen) |
| `nexus-watcher` | ingests homeserver events into the graph |
| `nexus-common` | shared DB connectors, models, queries, config |
| `nexusd` | runs the components, jobs, DB migrations, reindexing |

Stores: **Neo4j** (graph, complex queries) and **Redis** (cache, RediSearch indexes). Treat
**both** as durable (see [Redis is state](#redis-is-state-not-just-cache)).

Neo4j constraints and indexes are created idempotently at startup by
[`setup_graph`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-common/src/db/graph/setup.rs#L13-L49);
a new index needs no migration. Since #1231 it:

- runs `DROP CONSTRAINT uniquePostId IF EXISTS`, then creates `uniquePostUri`
  (`(p:Post) REQUIRE p.uri IS UNIQUE`) and `postIdIndex` on `(:Post).id`. Post ids are per-author
  timestamps, so a post is unique per (author, id), which its `uri` encodes.
- no longer creates `taggedAppIndex` (a tag's `app` folder is no longer stored).

The other constraints and indexes (`uniqueUserId`, `uniqueFileId`, `uniqueHomeserverId`,
`uniqueResourceId`, `uniqueTakedownUri`, `postLockIndex`, …) are in the linked function.

## nexusd CLI

The binary is `nexusd` (clap name `pubky-nexus`). `-c/--config-dir` is **global**: put it before or
after any subcommand (a test checks both). The default is `$HOME/.pubky-nexus`. A leading `~` is
expanded. Relative paths are accepted. The directory need not exist, but a path to an existing file
is rejected.

| Command | Does |
| :-- | :-- |
| _(none)_ / hidden `run` | Runs the API, the watcher and the job scheduler. Reads `config.toml` and validates every `[jobs.*]` section first, then runs all three via `try_join!` on one shutdown channel (Ctrl-C). Returns when one errors or all have shut down. |
| `api` | API only (same `config.toml`) |
| `watcher` | watcher only (same `config.toml`) |
| `jobs list` / `jobs run <name>` | list registered jobs / run one now |
| `db clear --yes` | **Destructive.** `FLUSHDB`s the configured Redis logical DB and deletes **every** Neo4j node (`MATCH (n) CALL { WITH n DETACH DELETE n } IN TRANSACTIONS OF 10000 ROWS`). Without `--yes` it prints a warning and exits `1`. |
| `db mock [--mock-type redis\|graph]` | **Destructive, no `--yes` gate.** Default: wipes Neo4j, runs `$CONTAINER_RUNTIME exec neo4j bash /test-graph/run-queries.sh` (`CONTAINER_RUNTIME` defaults to `docker`), then `FLUSHDB`s Redis and reindexes it from the graph. `graph`: only wipes Neo4j and runs the script. `redis`: only `FLUSHDB`s and rebuilds Redis from the graph (no container needed). The script needs a running container named exactly `neo4j` with `./test-graph` mounted (the dev compose provides one) and hard-codes `cypher-shell -u neo4j -p 12345678`. It also stores `hide_unranked_authors = true` in Redis whatever the config says, until the watcher next starts. **Never run it against real data.** |
| `db migration new <NAME>` / `run` / `check` | see [Migration Manager](#migration-manager) |

> **A wrong `--config-dir` wipes localhost.** `db clear --yes` and `db mock` load the config with
> `read_or_create_config_file`. If `<config-dir>/config.toml` is missing (for example, a typo in the
> path), they first write the default config (`redis://127.0.0.1:6379`, `bolt://localhost:7687`) and
> then wipe whatever databases are running on localhost. Check the config path before you run
> either command.

```bash
# Run with defaults values. The config file will default from $HOME/.pubky-nexus/config.toml
cargo run -p nexusd
# Run from config file
cargo run -p nexusd -- --config-dir="custom/config/folder"
# There is also an option to run services individually
# Useful to run a database clear command before start running the watcher
# cargo run -p nexusd -- db clear --yes
cargo run -p nexusd -- watcher
cargo run -p nexusd -- api
```

Upstream README, verbatim. Checked at the pin for argument parsing only (`--help` on each command
line, and `--config-dir="custom/config/folder" jobs list`, all exit `0`; an unknown flag exits
`2`); the daemons were not started. **Keep the `--` before `--config-dir`**: without it cargo
rejects the flag (`unexpected argument '--config-dir'`).

## config.toml

nexusd reads only `<config-dir>/config.toml`. If that file is missing, nexusd creates the directory
and writes the embedded
[`nexusd/default.config.toml`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/default.config.toml)
unchanged. A file that exists but is invalid causes an error and is never overwritten. **Read that
file for the full annotated key list**; it is not copied here. Upstream's per-key tuning guide for
the watcher keys is
[`docs/decentralization.md`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/decentralization.md)
(its `pubky` 0.9.3 notes are stale; see [the resolver](#user-homeserver-resolver)).

> **Moved (#1102):** the daemon default is `nexusd/default.config.toml`;
> `nexus-common/default.config.toml` no longer exists. `nexus-webapi/default.api-config.toml` and
> `nexus-watcher/default.watcher-config.toml` are a flattened layout used only by the library
> `start_from_path` and the [example binaries](#example-binaries), not by `nexusd`.

- **Required:** `[stack]` with `log_level`, `files_path`, `[stack.db].redis`, and
  `[stack.db.neo4j]` `uri` + `password`.
- **Defaulted:** `[api]`, `[watcher]`, `[jobs.<name>]`, `[trust_rank]`, `[features]`,
  `[stack.otlp]`, `[stack.net]` and `[stack.media]` can be left out. A `[stack.otlp]` table you
  write must include `name`.
- **Unknown keys are silently ignored**, except in `[jobs.<name>]`, `[trust_rank]` and
  `[features]` (`deny_unknown_fields`). A mistyped or moved key raises no error.
- There is one shared `[stack]`. The API and watcher config accessors replace any per-section
  stack with the top-level `[stack]`, and the watcher also receives the top-level `[features]`.
- **Load failures** (#1157) are a typed `ConfigError` (`Read`, `Parse`, `WriteDefault`), exported
  from `nexus_common::file` alongside `ConfigLoader`. nexusd logs
  `Failed to load config file: {e}` with the config path and the underlying I/O or TOML error.

### Change before production

| Key | Shipped value | Why |
| :-- | :-- | :-- |
| `[api].public_ip` | `127.0.0.1` | Advertised in the API's pkarr packet. Set the real public IP. |
| `[api].public_addr` / `pubky_listen_socket` | `127.0.0.1:8080` / `127.0.0.1:8081` | Plain HTTP (for a reverse proxy) / HTTPS with Pkarr TLS. Loopback is unreachable from outside a container. |
| `[watcher].homeserver` | `8um71us3fyw6h8wbcxb5ar3rwusy1a6u49956ikzojg3gcwd1dty` ("Synonym homeserver") | Primary homeserver. The in-code `HOMESERVER_PUBKY` (`8pinxxgqs41n4aididenw5apqp1urfmzdztr8jt4abrkdn435ewo`, testnet) applies only when `[watcher]` is absent. Always set it. |
| `[watcher].moderation_id` | `uo7jgkykft4885n8cruizwy6khw71mnu5pq3ay9i8pw1ymcn85ko` | The config comment calls it a "test user key". Set your own moderator. |
| `[stack.db.neo4j].password` | `12345678` | Dev default |
| `[stack.otlp].endpoint` | commented out | Export off (see [Observability](#observability)) |
| `[stack].files_path`, `[trust_rank].report_dir` | `~/.pubky-nexus/...` | These do **not** follow `--config-dir` (see below) |

All pubkeys in config are raw z-base-32 (`PubkyId`) with **no `pubky` prefix**. See
[public-key string formats](../../pubky/references/concepts.md#public-key-string-formats).

> **Paths that ignore `--config-dir`.** `[stack].files_path` ships as
> `~/.pubky-nexus/static/files`, and the in-code default trust `report_dir` is
> `$HOME/.pubky-nexus/trust-reports`. Under Docker without `--config-dir`, that is
> `/root/.pubky-nexus`. When you move the config dir, set both paths explicitly and mount them.

### The API keypair and key republisher

- **`<config-dir>/secret` is the Nexus API identity, and a secret.** It lives under
  `--config-dir`, not `$HOME`. nexusd reads it, or generates a random one if it is missing. **Back
  the file up and restrict its permissions. Losing it changes the Nexus pubky identity.** For PKARR
  itself, see [`concepts.md`](../../pubky/references/concepts.md#pkarr-resolution).
- With the key republisher on (the default), the API publishes a pkarr `SignedPacket` at startup
  and then every hour: an HTTPS/SVCB record on `.` with the `pubky_listen_socket` port and an
  ipv4/ipv6 hint of `public_ip`, plus an A/AAAA record pointing to `public_ip`, TTL 3 h.
- Logs
  ([`key_republisher.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-webapi/src/key_republisher.rs#L36-L60)):
  success is info `Published the service's pkarr packet to the DHT.` with a `stored_on` field (the
  number of nodes that stored it). Failure is warn
  `Failed to publish the service's pkarr packet to the DHT: {e}`.
- **A failed first publish stops nexusd** (at the pin and on the deployed `2e0b09bd`; upstream
  #1163). `KeyRepublisher::start` returns the error, so `NexusApi::start` fails and `nexusd run`
  exits, watcher and jobs included. This happens on mainnet too, for example when the DHT has not
  bootstrapped yet. Supervise the process with a restart policy.
- **Fixed on `main` after the pin** (#1262, `e3911d9f`, not in any deployed build): a failed first
  publish is retried in the background (1 s, doubling to 60 s), then hourly; a `NotMostRecent`
  error ends the retries.

### [api]

- In a present `[api]` table, only `public_ip`, `public_addr` and `pubky_listen_socket` are
  required.
- `request_timeout_secs` (default `30`): longer requests get a 408. Values below 1 are clamped to
  1, so `0` means a 1 s timeout, **not** disabled.
- `max_body_size_bytes` defaults to `1048576`.
- `[api.rate_limit]` is **off** by default (`enabled = false`). Buckets: `default_bucket` 300/min
  burst 50, `expensive_bucket` 20/min burst 5. `/v0` and `/v1` share one bucket: every route is
  declared once and mounted under both prefixes.
  - **Keep `trust_proxy_headers = false` unless you are behind a known reverse proxy.** Otherwise
    clients can spoof `X-Forwarded-For` / `X-Real-IP`.

### [watcher]

- **Required in a present `[watcher]` table:** `homeserver`, `events_limit` (1..=1000),
  `monitored_homeservers_limit`, `primary_hs_monitoring_interval_ms` (alias `watcher_sleep`),
  `moderation_id` and `moderated_tags`. With the table absent, the in-code defaults apply
  (`DEFAULT_EVENTS_LIMIT = 1000`). The shipped file sets `events_limit = 50`.
- **Defaulted:** `key_based_events_limit` 50 (1..=100); `external_hs_monitoring_interval_ms`
  5000; `hs_resolver_interval_ms` 10000 (alias `hs_resolver_sleep`); `hs_resolver_ttl` 3600000 ms;
  `initial_backoff_secs` 60 / `max_backoff_secs` 3600; `retry_processor_interval_ms` 10000;
  `max_file_size` = the v0 blob size cap declared by `pubky-social-specs`
  (`legacy_v0::VALIDATION_LIMITS.max_blob_size_bytes`).
- **`[watcher.retry]` defaults:** `max_retries` 10, `max_dependency_retries` 50,
  `initial_backoff_secs` 10, `max_backoff_secs` 3600, `initial_missing_dep_backoff_secs` 60,
  `max_missing_dep_backoff_secs` 3600.
- Any `*_interval_ms = 0` is a parse error.
- **Never set `initial_backoff_secs > max_backoff_secs`.** The config parses, but
  `HomeserverBackoff::new` **panics** (`Invalid config: initial_backoff_secs > max_backoff_secs`)
  when the watcher starts.

### [stack.net]

- `testnet` (default `false`); `testnet_host` (default `"localhost"`, used only when
  `testnet = true`).
- **`testnet` / `testnet_host` belong under `[stack.net]`.** Under `[watcher]` they are silently
  ignored.
- `pubky_http_request_timeout_secs` (default 300; `0` is rejected): the total deadline for every
  Pubky-client HTTP request, including reading the body. Keep it long enough to download a file of
  `max_file_size`. **It does not bound pkarr lookups**: pkarr's `minimum_ttl` / `maximum_ttl` and
  its DHT and relay request timeouts are not configurable (an upstream TODO).
- `external_hs_pk_blacklist = []` (`PubkyId`s): homeservers whose users are not indexed.
- **The API also uses `[stack.net]`** (#1177). `nexusd api` initializes the Pubky client with
  `testnet_host` and `pubky_http_request_timeout_secs`, because the ingest route looks users up on
  PKDNS. If the client cannot be built, the API logs
  `Pubky client not initialised; ingest will fail` and keeps serving reads. **Alert on that
  warning**: ingest is broken while reads look healthy.
- **`testnet = true` also governs the API's own pkarr client** (main-only;
  [`api_context.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-webapi/src/api_context.rs#L8-L40)).
  The key republisher then targets the local testnet: DHT bootstrap `<testnet_host>:6881`, pkarr
  relay `http://<testnet_host>:15411`, and an ephemeral DHT port, so the API never takes the
  testnet's port 6881. **On the deployed `2e0b09bd` the API always publishes to mainnet**: with
  `testnet = true` and no internet DHT, its first publish fails and nexusd exits at startup.

### [stack.db]

- `redis` is a URL string. `ft_search_timeout_ms` (default 50) caps RediSearch `FT.SEARCH`. On
  timeout, the search returns **partial results** (`ON_TIMEOUT RETURN`).
- `[stack.db.neo4j]`: `uri`; `password`; `user` (default `neo4j`; Community Edition needs only the
  password); `slow_query_logging_threshold_ms` (unset = off, `0` = warn on every query; shipped
  `100`); `slow_query_logging_include_cypher` (default `false`).
- Since #1099, connection strings are logged with credentials redacted (`***`).

### [stack.media]

Used by the API's media variant pipeline (ImageMagick; the image has no ffmpeg).

- `max_concurrency`: defaults to the CPU core count, minimum 4 (the config comment suggests
  cores/2 as a starting point). `process_timeout_secs`: default 180. Both reject `0`.
- Keep `process_timeout_secs` **above** ImageMagick's own 30 s time limit
  (`docker/imagemagick/policy.xml`) and below the 1 h `.tmp` sweep.
- **Trade-off with `[api].request_timeout_secs`:** set it below `request_timeout_secs` if callers
  should get the result rather than a 408. The shipped defaults (180 vs 30) do **not**, and the
  30 s ImageMagick limit leaves no value that meets both bounds at the default request timeout. By
  default, a caller of a slow conversion gets a 408 while the variant still publishes.
- The Docker image sets ImageMagick caps (6000x6000, list-length 300, memory/map/disk 1GiB,
  time 30) via `MAGICK_CONFIGURE_PATH=/etc/nexus/imagemagick`.

### [features]

- `hide_unranked_authors` (default `false`, #1117): hides posts by authors outside the trust
  ranking from the shared global and per-tag streams. It has no effect without a ranking, and a
  ranking needs `trust-recompute` and `[trust_rank].seed`.
- **Only the watcher reads `[features]`.** At startup it stores the switch in Redis, and the API and
  jobs follow the stored value. In a split deployment, set it in the watcher's config.
- To apply a change, restart the watcher (or `nexusd run`). **Wiping Redis turns the feature off**
  until the watcher next starts. **`db mock` turns it on** until the watcher next starts.
- `deny_unknown_fields`.

## Scheduled jobs

`nexusd jobs list` at the pin shows 12 jobs:
`hot-tags-cache-{today,this-week,this-month,all-time}`,
`influencers-cache-{today,this-week,this-month,all-time}`, `most-followed-cache`,
`trust-recompute`, and (main-only) `resource-changes-seed` and `resource-changes-seed-empty`. The
deployed `2e0b09bd` has the first 10.

- Configure each job as `[jobs.<name>]`, with `cron` as the **only** key (`deny_unknown_fields`).
  `cron` is **seconds-first, in UTC**: `sec min hour dom month dow [year]`. For example,
  `cron = "0 0 3 * * *"` runs every day at 03:00 UTC.
- **Scheduling rule:**

  | Config | Result |
  | :-- | :-- |
  | no `[jobs.<name>]` section | built-in `default_cron`, if the job has one; else unscheduled |
  | section with `cron` | that schedule (**rejected** for an on-demand-only job) |
  | section **without** `cron` | unscheduled; still runnable with `jobs run <name>` |

- Only two jobs have built-in crons: `influencers-cache-all-time` (`0 4 2 * * *`, 02:04 UTC) and
  `most-followed-cache` (`0 6 4 * * *`, 04:06 UTC). The shipped config comment that calls
  `influencers-cache-all-time` "the one exception" is out of date. Each job is the **only
  writer** of its ranking: `Sorted:Users:Influencers` (the default `source=influencers` user
  stream) and `Sorted:Users:MostFollowed` (`source=most_followed`). **An empty section turns the
  job off, and its ranking stops changing.**
- All other cache jobs ship commented out. `[jobs.trust-recompute]` ships present with `cron`
  commented out, so it runs only on demand.
- **On-demand-only jobs** (main-only): `resource-changes-seed` and `resource-changes-seed-empty`
  return `Job::schedulable() == false` and have no `default_cron`. See
  [below](#resource-changes-seed-main-only).

> **Scheduled jobs run only under `nexusd run`** (the Docker image's default `CMD`). A deployment
> that runs `nexusd api` and `nexusd watcher` separately gets **no scheduled jobs**, so the AllTime
> influencers and most-followed rankings never refresh. Switch to a single `nexusd run`, or call
> `nexusd jobs run <name>` from an external cron.

- **Validation:** only `nexusd run` and `jobs run` validate `[jobs.*]`; `api` and `watcher` never
  read it. Three failures stop both commands
  ([`registry.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/jobs/registry.rs#L124-L127)):

  | Error | Cause |
  | :-- | :-- |
  | `UnknownJobConfig` | the section names no registered job |
  | `InvalidCron` | malformed cron |
  | `UnschedulableJob` (main-only) | a `cron` on an on-demand-only job. Message: ``[jobs.<job>]: this job runs only on demand (`nexusd jobs run <job>`); remove its cron`` |

- **Before you roll back `nexusd run` to an older binary, comment out any job sections it does not
  know.** For example, the deployed `2e0b09bd` has no `resource-changes-seed`, so its `nexusd run`
  and `jobs run` refuse a config with that section active. Split `api`/`watcher` processes still
  start.
- **Run lock:** a cross-process Redis lock serializes each job's runs. `MAX_RUN` is 3600 s, and a
  run is abandoned at that deadline. The lease adds a 60 s margin (`LOCK_TTL_SECS` = 3660), so it
  frees itself after a crash. Lock I/O is capped at 5 s. An on-demand `jobs run` takes the same lock
  and **errors** (`AlreadyRunning`; it does not skip) if the lock is held.
- **Abandoning a run only drops the `run()` future.** Work spawned onto its own task keeps going,
  and so do server-side GDS calls.

### resource-changes-seed (main-only)

Rebuilds the resource changes feed (Redis list `Event:ResourceChanges`, served at
`GET /v1/resources/changes`) from the graph, keeps the lines the watcher appended meanwhile, and
publishes it under a **new epoch**. Design and delivery contract:
[ADR 0001](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/adr/0001-resource-changes-feed.md#L129-L181)
(status: Proposed).

- **Every run resets every consumer to cursor zero.** That is why a `cron` is refused. Run it only
  after the feed was lost (Redis cleared or replaced) or a writer missed lines.
- It refuses to replace a feed that holds lines with an empty snapshot, as an empty or wrong graph
  would give. `resource-changes-seed-empty` is the same job allowed to publish an empty feed. Use
  it only when every reference really was deleted.
- **Mechanics:** builds a temporary list `Event:ResourceChanges:Seed:<token>` in batches of 1000.
  One Lua operation then copies the old list's live suffix, swaps the lists and increments
  `Event:ResourceChanges:Epoch`. That final copy holds Redis for work proportional to the live
  suffix: **prefer a quiet period for a very large rebuild.**
- A shared lease `Event:ResourceChanges:SeedLock` (3660 s) prevents overlapping job and migration
  seeds. The build has a one-hour deadline. If the process dies, the temporary keys and the lease
  expire and the old feed stays intact.
- A seed gives current references, not past deletions. The ordering guarantees hold for **one**
  watcher process per Neo4j + Redis pair.
- Success logs `Resource changes feed seeded; epoch advanced` with a `lines` field.

```bash
nexusd --config-dir /path/to/config db migration run

nexusd --config-dir /path/to/config jobs run resource-changes-seed
```

ADR 0001 commands, verbatim. The first seeds the feed once through the
`ResourceChangesSeed1792071211` migration (with every other pending migration: read
[Migrations at the pin](#migrations-at-the-pin) first). The second is the later, intentional
rebuild. Both ran at the pin against throwaway Redis and Neo4j (GDS) containers: the migration
completed its backfill, and the job logged `Resource changes feed seeded; epoch advanced lines=0`.
Neither the job nor the migration exists on the deployed `2e0b09bd`.

### trust-recompute

Runs a seeded personalized PageRank over the follow graph through the **Neo4j Graph Data Science
(GDS)** plugin (`gds.pageRank.mutate`) and writes the result to `u.trust`.

`[trust_rank]` (`deny_unknown_fields`):

| Key | Default |
| :-- | :-- |
| `seed` | `[]`. **The job refuses to run until it is set, or when none of the seeds exists as a User in the graph.** Duplicates are removed. |
| `alpha` | `0.35`, range (0,1]; GDS `dampingFactor = 1 - alpha` |
| `max_iterations` / `tolerance` | `200` (>=1) / `1e-7` |
| `report_enabled` / `report_dir` / `report_limit` | `false` / `~/.pubky-nexus/trust-reports` (CSV `trust-report-<UTC>.csv`) / `10000` |
| `max_projection_bytes` | optional; caps the GDS projection estimate |

`trust.recompute.max_iterations_reached` counts runs that did not converge.

**Neo4j requirements.** Stock `neo4j:5.26` Community Edition does not include GDS, and GDS 2.13 is
the only series that supports Neo4j 5.26. Production Neo4j needs the settings that the dev image
**plus** the dev compose file provide. **Building only the image gives you none of the procedure,
heap or timeout settings.**

- Image
  ([`docker/neo4j/Dockerfile`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docker/neo4j/Dockerfile),
  on `neo4j:5.26.27-community`): only bakes `neo4j-graph-data-science-2.13.10.jar` into
  `/var/lib/neo4j/products/` (sha256
  `d3d842653fede3f83d6c7e2a6fafb73ac5b7dce98e2e234c18e755852e432e14`).
- Compose environment
  ([`docker/docker-compose.yml#L29-L49`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docker/docker-compose.yml#L29-L49);
  in production, `neo4j.conf` or the equivalent env vars):
  - `NEO4J_PLUGINS='["graph-data-science"]'`
  - `dbms.security.procedures.unrestricted=gds.*`, and an allowlist of `gds.graph.project`,
    `gds.graph.project.estimate`, `gds.graph.drop`, `gds.graph.list`, `gds.pageRank.mutate`,
    `gds.graph.nodeProperty.stream`
  - heap for GDS projections (dev: heap 2G, pagecache 1G)
  - **`db.transaction.timeout` set on the server** (dev: 15m). It is the only bound on GDS calls
    abandoned at `MAX_RUN`, because `neo4rs` 0.8 has no per-query transaction timeout.

Trust scores also order external-homeserver polling: by `sum(coalesce(u.trust,0))` DESC, then
user count DESC. With an empty seed every sum is 0, so the order falls back to user count.

## Watcher: event ingestion

`NexusWatcher::start` first calls `Homeserver::persist_if_unknown([watcher].homeserver)`. It then
runs four periodic tasks, each on its own tokio interval with `MissedTickBehavior::Skip`, sharing
one `HomeserverClient` (#1141), one event handler and one retry scheduler. At startup the builder
also stores the `[features]` switches and initializes `PubkyConnector` with `testnet_host` and
`pubky_http_request_timeout_secs`.

| Task | Interval key | Does |
| :-- | :-- | :-- |
| primary-homeserver | `primary_hs_monitoring_interval_ms` | cursor-paged `/events/` from `[watcher].homeserver` |
| external-homeservers | `external_hs_monitoring_interval_ms` | per-user `/events-stream` from other homeservers |
| user-hs-resolver | `hs_resolver_interval_ms` | maps users to their homeserver |
| retry-processor | `retry_processor_interval_ms` | replays failed events |

- A task error is logged and the loop continues. A task **panic** cancels the other tasks after
  their current iteration.
- **No hard run timeout (#1133).** Each processor run is spawned and awaited. A run longer than
  `SLOW_RUN_THRESHOLD` (3600 s; for external homeservers, the 8-min budget + 900 s) is only logged
  as slow, and logged again after each further threshold. **A run that never returns blocks its
  loop permanently.** The thresholds are compile-time constants.

### Event pipeline: two namespaces, one epoch per user

Since #1129 (deployed) the watcher indexes both the `pubky.app` and the `social/v1` namespace.
The layouts are the data contract: see [`app-specs.md`](../../pubky/references/app-specs.md) and
[`pubky-social-specs`](https://github.com/pubky/pubky-social-specs). Design:
[ADR 0003](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/adr/0003-per-user-migration-to-social-v1.md)
(its status still reads "Proposed" although the code is deployed). Only the operational
consequences are kept here.

Every event runs through: **route** (namespace → `Legacy` `pubky.app` | `Social` `social/v1` |
`UnsupportedEpoch` | `Malformed`) → **classify** (index, or skip before any fetch) → **gate** →
**flip** → **fetch** (PUT only) → **translate** into Nexus-owned inputs → one handler per
operation for both namespaces.

**Gate.** Each `:User` node carries `epoch` (`v0` or `v1`; missing = `v0`). It is read from the
graph on every event, with no cache
([`gate.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/gate.rs#L12-L45)).

| User epoch | Event | Result |
| :-- | :-- | :-- |
| `v0` | `pubky.app` | handled (a DEL is **deferred** while the user's flip is queued) |
| `v0` | `social/v1/profile.json` PUT | **flip** |
| `v0` | any other `social/v1` event | ignored (the migrator's copies); deferred while the flip is queued |
| `v1` | `pubky.app` | ignored |
| `v1` | `social/v1` | handled |

An ignored event is a skip: no fetch, no stored event line, no retry, and the cursor advances.

> **Deploy order.** The watcher and API with this pipeline must be live **before** any client
> writes `social/v1`. Otherwise those events are lost and need a re-index.

**Skipped before any fetch** (no GET, no retry entry, no stored event line;
[`classify.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/classify.rs#L37-L83)):

| Event | Reason | Log | Counted |
| :-- | :-- | :-- | :-- |
| `pubky.app` last-read, feed, blob, mute | `LegacyNotIndexed` | none | no |
| a tag in another app's folder, `/pub/<app>/tags/{id}` | `AppFolderTag` | debug | no |
| a `social/v1` resource with no handler | `EpochNotIndexed` | debug | yes |
| a `social/vN` epoch this build's spec crate does not speak | `UnsupportedEpoch` | warn `Skipped event of a spec epoch this build does not speak` | yes |

An unknown `pubky.app` resource is `InvalidEventLine`. A non-canonical address (for example
`/pub/pubky.app/posts/ID/extra`) is `UnrecognizedUri` (warn `Unrecognized event URI`).

> **Breaking for other apps (deployed since #1129): tags in another app's folder are no longer
> indexed**, PUT and DEL alike. Only `pubky.app/tags/` and `social/v1/tags/` are read. Edges
> indexed from app folders earlier stay, and a DEL there never removes one. ADR 0003 names loopky,
> pubky-rooms, mapky.app, vibes and eventky.app as affected until they write to `social/v1/tags/`.
> `?app=` on `/stream/resources` and `/stream/resources/ids` now answers 400.

"Counted" means the counter `watcher.epoch.skipped{epoch, resource, reason}` (labels never carry
a user or object id;
[`epoch_metrics.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/epoch_metrics.rs#L43-L84)):

- `reason=not_indexed`: an epoch or resource Nexus does not index. Here `epoch` is `v1`..`v255`
  or `unknown`.
- `reason=gated`: the event's epoch is not the one its user is read through. `epoch` is the
  event's own epoch, `v0` (`pubky.app`) or `v1` (`social/v1`): a `v1` user's `pubky.app` event
  counts as `epoch=v0`.
- `reason=deferred`: held while the user's flip is queued; `epoch` is `v0` or `v1` as for
  `gated` (a deferred `pubky.app` DEL is `epoch=v0`). It counts **holds, not events**: one event
  adds up to 51 (the first attempt plus 50 dependency retries, about two days).

### The flip: a user's one-way move to social/v1

A `v0` user's `social/v1` profile PUT moves that user to `v1`. The flip runs **inline in the
watcher** (span `user.migrate`): steps files → copy → posts → tags in batches, then the epoch
write, then the profile is fetched and indexed as a `v1` profile PUT
([`v0_to_v1/mod.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/v0_to_v1/mod.rs#L1-L40)).

- **Files:** each legacy blob's `main` is copied to `<files_path>/v1/<owner>/{hash}.{ext}/main`
  (hash-checked, temp file, sync, rename). Legacy folders and `File` nodes stay.
- **Failure:** any failure in the migration or the epoch write is `FlipFailed { step, source }`.
  It is always queued with the transient backoff, never stops the batch, and has **no attempt
  limit while the user is still `v0`**. A Neo4j or Redis outage or a full disk delays the flip
  instead of losing it. `MigrationDiskFailed` only surfaces wrapped in `FlipFailed`.
- **While a flip is queued**, that user's `pubky.app` DELs and other `social/v1` writes are held
  as `MissingDependency` on the flip's profile URI.

Costs and limits (ADR 0003, "Consequences"):

- **One-way door.** After any user flips, their posts, tag edges and files carry `social/v1`
  addresses in the graph and under `files_path/v1/`, which a v0-only binary cannot read.
  **Rolling back to a pre-#1129 build is only possible before any flip.**
- **Disk:** up to 8.1 GB more until the legacy folders are deleted. No nexusd job deletes them
  yet.
- **Latency:** a flip has no time limit and holds up the events behind it (largest hosted user:
  6,396 posts, 6,255 tags, 765 files). File variants are rebuilt on first request, so expect a
  surge.
- **Losses:** a held write dead-letters after the dependency limit (50 attempts, about two days).
  A `pubky.app` PUT waiting in the retry queue across the flip is lost. A migrator copy that
  reaches Nexus after the flip is taken for an edit (repliers are notified). A flip pinned by a
  migration-query bug retries until a release fixes it.

### Primary homeserver

Polls `GET https://<homeserver z32>/events/?cursor=<cursor>&limit=<events_limit>`.

- **Transport** (main-only, #1253): the poll goes through the SDK's `request_async`, so it falls
  back to the homeserver's ICANN domain when the direct endpoint is unreachable. On the deployed
  build, a homeserver reachable only over its domain delivers nothing on this path.
- **A non-2xx response fails the poll** (#1119; error body capped at 4 KiB) instead of being parsed
  as events.
- The body is capped at 5 MiB (`TooLarge`, plus `watcher.fetch.rejected{reason=size_exceeded}`).
  `cursor: ` lines are extracted wherever they appear, and the last one wins.
- Each event line is split at the **first** space only (#1222): `<PUT|DEL> <uri>`. Homeservers
  write stored file names unencoded, so a URI can contain spaces. A line with no space is
  `InvalidEventLine`.
- The cursor is validated **before** any handler runs, and persisted to Redis **only after the
  whole batch succeeds**. A shutdown mid-batch replays the batch.
- A rejected cursor skips the whole batch and keeps the stored cursor. Alert on any sustained
  non-zero rate of:
  - `watcher.primary_hs.cursor.invalid{hs_id}`: the cursor is unparseable, would rewind, or comes
    from an idle response and differs from the stored one.
  - `watcher.primary_hs.cursor.stalled{hs_id}`: events are present but the cursor does not advance,
    or there is no cursor line.
- A Redis infrastructure error fails the run.
- The primary homeserver has **no per-HS backoff**.
- **Which users are indexed from it** (#1200;
  [`homeserver.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/service/indexer/homeserver.rs#L208-L311)):

  | User's mapping | Result |
  | :-- | :-- |
  | non-stale `HOSTED_BY` to this homeserver | processed |
  | stale `HOSTED_BY` to this homeserver | skipped; warn `User's homeserver mapping is stale; skipping event` |
  | `HOSTED_BY` to another homeserver | skipped; warn `User is hosted on a different homeserver; skipping event` |
  | no edge; the user publishes this homeserver, or none | processed |
  | no edge; the user publishes **another** homeserver | skipped; warn `User is hosted on a different homeserver; skipping event` |
  | no edge; lookup error or an answer signed by another key | processed; warn `PKDNS lookup failed; treating the user as publishing no homeserver` |

  The no-edge lookup is cached per run.

### External homeservers

- **Targets** (from Neo4j): homeservers with users on non-stale `HOSTED_BY` edges, ordered by
  hosted trust, then user count. Deleted (tombstoned) users count too (main-only, #1239), so a
  profile re-written after a delete is seen again; the deployed build filters them out. The
  primary and blacklisted homeservers are excluded. Homeservers in backoff are skipped **before**
  the list is truncated to `monitored_homeservers_limit`, so they do not count toward it (#1100).
- **Fetch:** for each user, a non-live
  `/events-stream?user=<pk>:<cursor>&limit=<key_based_events_limit>&path=/pub/`, resuming from the
  per-user Redis cursor (`UserHsCursor`). Events beyond the limit are dropped and logged.
- **Mapping re-check after the fetch** (main-only, #1246): if the user is no longer mapped to this
  homeserver with a non-stale edge, the fetched events are left unread and the cursor is **not**
  advanced (info, `action = "skip_user"`). A user with no new events costs no extra read.
- **Run budget:** `KEY_BASED_RUN_BUDGET` is 8 min per homeserver run, checked after each user and
  each event (not a hard timeout). When it is spent, the run keeps the cursors it reached and
  records a resume point, so the next run starts at the next user. The run ends with `BudgetSpent`
  and backs the homeserver off as it would for a failure.
- **Safety checks:**
  - Any event cursor at or below the floor (the stored cursor, or an earlier event in the batch)
    rejects the **whole** per-user batch with `EventCursorOutOfOrder` and increments
    `watcher.external_hs.cursor.out_of_order{hs_id}`. This aborts the homeserver run and triggers
    per-HS backoff.
  - An event owned by a different user is rejected (`UserIdMismatch`), and the cursor does not
    advance.
  - A homeserver id that is format-valid but not a curve point stops that run with
    `SpecValidation` (`<hs_id> is not a valid public key`).
- **Failures on `/events-stream`:**

  | Response | Effect |
  | :-- | :-- |
  | 429 | retried after 1, 2, 3 s, then `HsEventsStreamRateLimitExhausted`; aborts the HS run |
  | 5xx (#1111) | `HsEventsStreamServerError`; aborts the HS run and backs it off. A 5xx on a resource or blob fetch stays per-event. |
  | transport failure / timeout | aborts the HS run |
  | 404 | that user skips 1, 2, … up to 10 subsequent runs (in memory) |
  | other 4xx | skips the user for this run |

- **Per-HS backoff:** `min(initial_backoff_secs * 2^n, max_backoff_secs)`, held in memory and reset
  by an `Ok` run.

### User homeserver resolver

- Each tick selects users that have no `HOSTED_BY` edge, or whose `resolved_at` is older than
  `hs_resolver_ttl`. Deleted users are included (main-only, #1239). Unbound users whose lookup
  returned nothing are backed off in memory (60 s, doubling up to the TTL; #1112).
- Resolves via PKDNS/DHT **one user at a time**, in bisection order of the sorted keys. For PKARR
  itself, see [`concepts.md`](../../pubky/references/concepts.md#pkarr-resolution).
- **Outcomes**
  ([`Resolution`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/service/user_hs_resolver.rs#L402-L427)):

  | Resolution | When | Graph effect |
  | :-- | :-- | :-- |
  | `Unbound` | no edge; nothing published, or the record names no homeserver | untouched; unbound backoff applies |
  | `Bound` | no edge; the record names a homeserver | creates `(:User)-[:HOSTED_BY]->(:Homeserver)` |
  | `Confirmed` | the record names the stored homeserver | clears `stale` |
  | `Diverged` | the signed record names no homeserver, or a different one | sets `stale` |
  | `NoRecord` | bound, and genuinely no record found | flag and record stand; only `resolved_at` moves |
  | `IgnoredOlder` | the record is older than the edge's `record_ts` (a replay or lagging answer) | flag and record stand; only `resolved_at` moves |
  | `LookupFailed` | DHT or relay failure, or an answer signed by another key | untouched |

- **Only a signed record that names no homeserver, or a different one, marks a mapping stale.** A
  missing record does not, and neither does a PKDNS outage.
- **A DHT or relay failure is a lookup error, not "no record"** (`pubky` 0.10+, so both the
  deployed build and the pin). Lookup failures fail closed: a file whose source homeserver cannot
  be looked up is queued for retry instead of being downloaded without the blacklist check.
- **Stale upstream text:** `docs/decentralization.md`, the `HsMapping::Unresolved` doc comment and
  several `user_hs_resolver.rs` comments still say that on `pubky` 0.9.3 DHT and relay failures
  surface as "no record". No current build uses 0.9.3. Trust the code.
- **The edge keeps the record it was applied from** (#1176;
  [`put.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-common/src/db/graph/queries/put.rs#L492-L556)).
  `r.record` is the signed PKARR packet, lowercase hex (`StoredRecord::verify(user)` checks its
  signature). `r.record_ts` is the packet timestamp in **microseconds**, readable from Cypher.
  Both are written with `coalesce`, so a write with no record keeps the old values. `r.resolved_at`
  is refreshed with `timestamp()` on every write.
- **Switching homeservers is not implemented.** The mapping is never switched: a stale user is
  indexed nowhere until a record names the stored homeserver again.

### Event dispatch

- **PUT:** checks takedowns first, then fetches the resource (capped at 2 MiB) and translates it.
  A validation failure is `SpecValidation` and is never retried. The event then goes to the user,
  post, follow, bookmark, tag or file handler. File blobs are capped at `max_file_size`.
- **Where content is fetched** (main-only, #1253;
  [`client.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/homeserver/client.rs#L136-L182)):
  from the homeserver that **delivered** the event, at
  `https://<homeserver z32>/storage/<owner>/<path>`. The SDK picks the transport (direct endpoint,
  else the homeserver's ICANN domain). For a homeserver that does not advertise path-addressed
  storage, it rewrites to the legacy `/pub/...` path with a `pubky-host: <owner>` header. Another
  user's file blob is still read through the owner's record
  (`https://_pubky.<owner>/storage/<owner>/...`). A non-2xx status is checked by the watcher (error
  body capped at 4 KiB).
  - **On the deployed `2e0b09bd`** content is fetched by the owner's `pubky://` address through
    their PKARR record. After a user changes homeserver, a fetch can hit the wrong one, get a 404
    (never retried), and the cursor moves past the event.
- **Tags** are indexed by what they tag, from either folder: a post or user → post or user tag; a
  foreign resource or a file → `Resource` tag; a tag or anything else → `UnsupportedTarget`.
- **DEL:** goes to the matching delete handler.
- **Post index recovery** (#1194): when a post write commits but indexing fails, the retry runs
  `recover_post_index_state`. It re-sends the mention, reply and repost notifications before
  `PostDetails` is indexed. These use `ZADD NX`, so a replayed event neither duplicates a
  notification nor moves it to the top. A tombstone notifies nobody.
- **Stored event lines.** Every handled event is appended to the Redis list `Event:Events`.
  Main-only (#1227), each line is `<hs_pk> PUT pubky://<pk>/<path>`: the z32 key of the homeserver
  the event was **read from** comes first, then the line as the homeserver sent it
  ([`EventLine`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-common/src/models/event/mod.rs#L8-L61)).
  - A line is keyed when its first field is a valid `PubkyId`. Older lines get a key from the
    [backfill migration](#migrations-at-the-pin); some stay keyless for good.
  - The key is a hint, not proof of hosting.
  - `GET /v0/events` and `/v1/events` strip the key unless `?homeserver=true`. Cursors, limits
    and offsets are the same in both modes.

**Moderation.** When `moderation_id` tags content with a label in `moderated_tags` (shipped:
`hatespeech`, `harassement` (sic), `terrorism`, `violence`, `illegal_activities`,
`il_adult_nu_sex_act`), the tag takes the takedown path whatever it tags, and the target is
removed. A post is hard-deleted if it has no edges, and tombstoned otherwise. Since #1139:

- A **user profile** target is deleted but not remembered, so the user can come back with a new
  profile.
- A **post, tag or file** target is recorded as a permanent `:Takedown {uri, tag_uri}` node. Any
  later or replayed PUT for that URI is dropped (`watcher.events.taken_down`). The check runs
  before the fetch and again after the write.
- **A `pubky.app` takedown does not reach the post's `social/v1` versions.** The moderation
  service must tag the post again at its `social/v1` address. The moderator key never migrates. A
  `social/v1` post version is keyed by its versionless post address, and a file by its blob.
- **Lifting a takedown is not implemented**, not even by deleting the moderator's tag.

### Retry queue

Redis prefix `RetryManagerV2` (sorted set `events` + JSON `state`), keyed by hash(URI) with a
per-entry nonce, so a newer event for the same URI replaces an in-flight retry. Each entry carries
its origin homeserver (`origin_homeserver_id`) and is handled as read from it. The exact
classification is in
[`should_enqueue_related_event`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/retry/scheduler.rs#L51-L93)
and
[`should_not_retry_now`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/errors.rs#L262-L293).
The variants change between builds.

- **Never retried:** `InvalidEventLine`, `SkipIndexing`, `SpecValidation`, `UnsupportedTarget`,
  `PostParentChanged`, `HsBlacklisted`, `Homeserver` (a request that could not be built),
  `HsEventsStreamRateLimitExhausted`, `FetchSizeExceeded`, `DataAnomaly`, `UserIdMismatch`,
  `EventCursorOutOfOrder`, and the client errors `NotFound404`, `RequestRejected`,
  `AuthenticationFailed`, `CredentialRefreshFailed`, `BuildFailed`, `ParseFailed`. Fix these at
  the source; replaying does not help.
- **Retried:** client `NotInitialized`, `TooManyRequests429`, `ServerError5xx`, `RequestFailed`,
  `PkarrFailed`; `FlipFailed` (always); `StaleWrite`; and everything else by default. Up to 100
  ready events are processed per batch, with backoff `min(initial * 2^n, max)`:
  - `MissingDependency`: from `initial_missing_dep_backoff_secs`, up to `max_dependency_retries`.
  - Others: from `initial_backoff_secs`, up to `max_retries`.
- **A homeserver 4xx is not retried** (main-only, #1233). A 4xx other than 404, 408 and 429 is
  `RequestRejected { status, message }`. 408, 3xx and transport failures stay `RequestFailed` and
  are retried. On the deployed build such a 4xx (for example a 403 from a host in front of a
  homeserver) is retried up to the cap with a warn per attempt, then dropped.
- **An entry is dropped when its user moved** (main-only, #1252). If the user's `HOSTED_BY`
  mapping now points to **another** homeserver than the entry's origin, the entry is removed (info
  `User is mapped to another homeserver than the one this event was read from; not retrying it`).
  A stale mapping or no mapping is still retried. Known limit: a dropped DEL of something the user
  did not take along is lost, and the item stays indexed.
- **Removed without a retry:** entries skipped by design (debug), an unrecognized URI, a corrupted
  line, or an origin homeserver that is no public key (warn `Corrupted retry entry …`).
- **Exhausted budget = dropped.** The entry is removed from Redis. There is **no dead-letter
  store** to inspect or replay. Logs:
  - warn `Event {uri} exceeded max retries ({n}), dead-lettering: {e}`
  - **error** `social/v1 profile PUT {uri} exceeded max retries ({n}), dead-lettering: {e}`: a
    flip lost to an error other than `FlipFailed`. **Alert on this line**: it strands the user at
    `v0`.
- **Rescheduled without spending budget, and the batch stops:** `should_not_retry_now` errors:
  `GraphQueryFailed(true)`, `IndexOperationFailed(true)` (Neo4j or Redis outages), and
  `/events-stream` transport, 5xx and exhausted-429 errors. A failed mapping read during a retry
  also stops the batch and leaves the entry due.
- **A Neo4j constraint violation is a per-event error** (#1231;
  [`graph/error.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-common/src/db/graph/error.rs#L36-L58)):
  it no longer stops the batch. Other query failures and an uninitialized connection still do; a
  query timeout does not. Before #1231, a second author's post with an existing id hit the global
  `uniquePostId` constraint, and the watcher re-failed on that event forever.

### Redis is state, not just cache

- The primary HS cursor lives **only in Redis**. If Redis lacks the `Homeserver` key while Neo4j
  has the node, `persist_if_unknown` re-seeds cursor `0`, and the watcher **re-indexes that
  homeserver from the start**. Restoring a snapshot that is behind resumes from that snapshot's
  cursor.
- `Homeserver::get_by_id` has no graph fallback. A Redis miss fails the HS run rather than writing
  cursor 0.
- The per-user external cursors (`UserHsCursor`), the retry queue and the `[features]` switch are
  also stored only in Redis.
- **Main-only state:**
  - `Event:ResourceChanges` and `Event:ResourceChanges:Epoch`. After losing Redis, run the
    [seed job](#resource-changes-seed-main-only); the random initial epoch tells consumers the
    feed was re-initialized.
  - `User:Search:Names` (hash) and `User:Search:Deleted` (set), beside `Sorted:Users:Name` and
    `Sorted:Users:ID`.
  - `Event:Events_old`, left by the event line backfill until you delete it.
  - **Retired:** the `User:Details:*` JSON documents (#1153). User details are read from the
    `:User` node; nothing reads or writes the documents.
- **Run Redis with persistence** (the dev compose mounts `.database/redis/data`).

## Migration Manager

Runs phased data migrations across Neo4j and Redis. Each migration's status is stored in a
`(:Migration {id, phase, created_at, updated_at})` node. Phases:
`dual_write → backfill → cutover → cleanup → done`. Definition and phase docs:
[`manager.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/migrations/manager.rs).

| Phase | Meaning |
| :-- | :-- |
| DualWrite | The data layer calls `MigrationManager::dual_write::<T>(data)`. No handler runs. Waits until the id is listed in `backfill_ready`. |
| Backfill | Copy old → new; afterwards new must be consistent with old. |
| Cutover | Reads switch to new. Redis: usually `RENAME` new key → old key. Graph: an app-code change plus removing the `dual_write` calls. |
| Cleanup | Delete old keys / nodes. |

**`db migration run`:**

1. Sets **every** stored migration whose id is in `backfill_ready` to `Backfill`, whatever its
   current phase.
2. For each registered migration, **in registration order**:
   - **Not yet stored:** MERGE it at its initial phase. A multi-staged migration starts at
     `dual_write` and is skipped this run. A single-staged one starts at `backfill` and runs now.
   - **`Done`:** skip.
   - **Otherwise:** run the current phase's handler, then advance. Multi-staged migrations move one
     step; single-staged ones go straight to `Done`.

All 21 migrations registered at the pin are single-staged, so one `run` applies every pending one
in registration order. The deployed `2e0b09bd` has 15.

> **Bugs reported in upstream #967 (now closed) and still present at the pin:**
>
> - **Remove ids from `backfill_ready` as soon as their backfill finishes, and never list a
>   completed single-stage migration.** Step 1 resets a listed migration in **any** phase,
>   including `Done`. A single-staged migration then re-runs its backfill on every `run` (for
>   `ResourceChangesSeed`, a new epoch that resets every consumer), and a multi-staged one loops
>   Backfill → Cutover and never reaches cleanup. `check` treats `Done` as terminal, so it reports
>   nothing pending while `run` still re-runs a listed `Done` migration.
> - **Never run `db migration run` from parallel deploy replicas.** `store_new_migration` MERGEs on
>   `{id, phase, created_at: timestamp(), updated_at: 0}`, so two concurrent first-time runs can
>   create duplicate `:Migration` nodes.

**Use `db migration check` as a deploy gate.**

| Outcome | Output | Exit |
| :-- | :-- | :-- |
| pending | `<id> (<phase>)` per migration (`new` if never stored), then `N pending migration(s)` | `10` |
| nothing pending | `No pending migrations` | `0` |
| config / DB error | error | non-zero: `1` for an `Err` from `main`; `101` on a panic, such as a malformed or unreadable `migrations/config.toml` |

Pending means one of: never stored; in `DualWrite` and listed in `backfill_ready`; or in Backfill,
Cutover or Cleanup.

> **`check` can silently check localhost.** If `<config-dir>/migrations/config.toml` is missing,
> `check` creates it from the embedded default, which points at localhost Redis and Neo4j. On a
> fresh container it then checks localhost, not your production databases. Mount the migrations
> config before you gate on it.

```bash
nexusd --config-dir /etc/pubky-nexus db migration check
case $? in
  0)  echo "no pending migrations" ;;
  10) echo "pending migrations: run 'nexusd --config-dir /etc/pubky-nexus db migration run'"; exit 1 ;;
  *)  echo "migration check failed (config/DB error)"; exit 1 ;;
esac
```

Run at the pin against throwaway `redis:8.0.6-alpine` and Neo4j (GDS) containers, with only the
config dir changed. All three branches fired: a fresh DB listed `21 pending migration(s)` (exit
`10`), a DB after `db migration run` printed `No pending migrations` (exit `0`), and a malformed
`migrations/config.toml` made `check` exit `101`.

### Migrations at the pin

Six migrations are new and **main-only**. They run in this registration order
([`catalog/mod.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/migrations/catalog/mod.rs#L29-L62)),
after `UserCountsKeysRetire1792418266`. **Read each file's header before you upgrade from the
deployed build**: several need the watcher or the whole previous build stopped.

| Migration | Does | Constraint |
| :-- | :-- | :-- |
| `OverwrittenProfileRestore1795036051` | restores profiles that key discovery overwrote with a stub, from the still-present `User:Details` documents | **Every watcher stopped.** Must run before the next two (registration order handles it). Safe to re-run. |
| `UserSearchStateBackfill1792157548` | builds `User:Search:Names` and `User:Search:Deleted`, then removes unvouched members from `Sorted:Users:Name` and `Sorted:Users:ID` | **Every watcher stopped**, after the new binaries are deployed. A profile event that lands during the walk can be overwritten with the older name. Safe to re-run. |
| `UserDetailsCacheRetire1792160000` | deletes every `User:Details:*` key | Run **after** this change's API and watcher are deployed; deploy the API before the watcher. **Rollback past it is unsupported** (below). |
| `PostContentIndexSortSetup1795086590` | drops and recreates the RediSearch index `postContentIdx` (adds `$.indexed_at NUMERIC SORTABLE`) | **Stop → migrate → start.** The index is absent between drop and create, and `FT.CREATE` rescans every `PostDetails` document. Idempotent. |
| `EventLineHomeserverBackfill1794005092` | rewrites `Event:Events` with a homeserver key per line | **Hard cutover** (below) |
| `ResourceChangesSeed1792071211` | seeds the resource changes feed (`ResourceChange::reseed(false)`) | Run after **all** writers are upgraded; older watchers do not append to the feed. Never replaces a feed that holds lines with an empty one. |

> **`EventLineHomeserverBackfill` is a hard cutover.** Stop **every** instance of the previous
> build (API and watcher), run `nexusd db migration run`, then start this build. The steps must
> not overlap: a previous API running after the swap serves keyed lines to readers that expect
> `PUT`/`DEL` first.
>
> - It builds `Event:Events_new` line for line at the same offsets (pages of 500), prefixing each
>   keyless line with the homeserver of its user's `HOSTED_BY` edge (the stale flag is ignored; a
>   user with no edge keeps a keyless line). One script then renames `Event:Events` →
>   `Event:Events_old` and the copy → `Event:Events`. Offsets are kept, so `/v0/events` cursors
>   stay valid.
> - Resumable. Once `Event:Events_old` exists, a run does nothing.
> - **`Event:Events_old` is never deleted**: the lines are stored twice until an operator runs
>   `DEL Event:Events_old`.
> - **Rollback:** stop the watcher, append to `Event:Events_old` the lines `Event:Events` holds
>   past its length (each without its key), then rename it to `Event:Events`.

> **`UserDetailsCacheRetire` cannot be rolled back.** The previous build's list reads treat a
> missing document as a deleted user. A rollback empties the user streams and evicts every user
> from the most-followed and influencers rankings as pages are read. Nothing on the old build
> rebuilds the documents short of `db mock`, which flushes Redis.

Upstream gives one constraint per migration, not a combined runbook, and a single
`db migration run` applies all six. Stopping the whole previous build (API and every watcher),
running the migrations with the pin's binary, and only then starting the pin's build appears to
satisfy every row above. That is an inference from the file headers, not an upstream procedure:
confirm it against the headers and rehearse on a copy first.

### Migration config (separate file)

- Path: `<config-dir>/migrations/config.toml`. It honors `--config-dir`.
- Auto-created from the embedded
  [`nexusd/src/migrations/default.config.toml`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/migrations/default.config.toml),
  which the README points to. **Edit the runtime copy.**
- It holds `backfill_ready = [ids]` plus a **full, independent `[stack]`**: `log_level = "debug"`,
  `files_path = "./static/files"`, otlp name `nexusd.migration`, and its own `[stack.db]` with
  `redis://localhost:6379` and `bolt://localhost:7687` / `12345678`. **Point its Redis and Neo4j at
  the same databases as `config.toml`.**
- The loader **panics** on a parse error (`Error with migration config file`), which exits 101.

### Adding a migration

```bash
cargo run -p nexusd -- db migration new TagCountsReset

cargo run -p nexusd -- db migration run
```

From the upstream README. Both ran at the pin from the repo root of a throwaway copy, with
`--config-dir` added to `run` so it hit throwaway databases: `new` wrote
`nexusd/src/migrations/catalog/tag_counts_reset_<unix_ts>.rs`, and `run` exited `0` (with the
compiler warning that the new struct is never constructed, because it was not yet registered). **As
written (no `--config-dir`), `run` uses `~/.pubky-nexus/migrations/config.toml`, which defaults to
localhost.**

1. **Scaffold** from the **repo root**: `MIGRATION_PATH` (`nexusd/src/migrations/catalog/`) is
   relative. No DB or config is needed. The command writes `catalog/<snake_name>_<unix_ts>.rs` and
   appends `pub mod …;` to `catalog/mod.rs`.
2. **Register** `Box::new(YourStruct)` in `import_migrations` in `catalog/mod.rs`. **Unregistered
   migrations never run**, and registration order is execution order.
3. **Implement** the `#[async_trait]` `Migration` trait: `id() -> &'static str`,
   `is_multi_staged() -> bool` (`false` = only backfill runs), the associated function
   `dual_write(data: Box<dyn Any + Send + 'static>)` (`where Self: Sized`), and
   `backfill` / `cutover` / `cleanup(&self)`, all returning `Result<(), DynError>`. The
   `/examples/migration.rs` that the README mentions does not exist. Copy a real single-stage file
   instead, such as
   [`catalog/users_by_pk_reindex_1751635096.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/migrations/catalog/users_by_pk_reindex_1751635096.rs).

## Observability

- **Export:** OTLP export is disabled when `[stack.otlp].endpoint` is omitted. Setting it (for
  example `endpoint = "http://localhost:4317"` with `name = "nexusd"`) turns on OTLP/gRPC (tonic)
  export of **traces, logs and metrics** (exporter timeout 3 s, metrics every 30 s).
- `service.name` is `[stack.otlp].name`. It overrides any `service.name` in
  `[stack.otlp.resource_attributes]`; the other attributes are added. Shipped names: `nexusd`
  (daemon) and `nexusd.migration` (migrations). The in-code default is `nexus`.
- **Logs always go to stdout as well** (compact format). Without an endpoint, metrics are disabled.
- **Log filtering:** `RUST_LOG` (`EnvFilter`) overrides `log_level`. HTTP/TLS crates are always
  capped. `mainline` / `pkarr` / `pubky` are capped at info / warn / warn unless
  `log_level = "trace"`.
- Each process gets one stack config. `StackManager::setup` errors if a second, different
  `StackConfig` is set up in the same process.

**Local stack** (`docker/docker-compose.observability.yml`, separate from the DB compose):
otel-collector-contrib 0.115.1 (`127.0.0.1:4317` gRPC / `4318` HTTP) feeds Tempo 2.6.1 (traces),
Prometheus v2.55.1 (`127.0.0.1:9090`, 24 h retention, remote-write receiver,
`--web.enable-lifecycle`) and Loki 3.3.0 (`127.0.0.1:3100`). Grafana 11.4.0 runs on
`127.0.0.1:3000`. SigNoz is still supported: point `endpoint` at its OTLP port (dashboard
`http://localhost:3301`).

> **Grafana runs with anonymous Admin access and no login form** (`GF_AUTH_ANONYMOUS_ENABLED=true`,
> `GF_AUTH_ANONYMOUS_ORG_ROLE=Admin`, `GF_AUTH_DISABLE_LOGIN_FORM=true`). The ports bind to
> `127.0.0.1`. **Never expose this compose file as-is.**

```bash
docker compose -f docker/docker-compose.observability.yml up -d

curl -X POST http://localhost:9090/-/reload

docker run --rm -v "$PWD/docker/otel:/rules:ro" --entrypoint promtool prom/prometheus:v2.55.1 check rules /rules/alerts.yaml
```

Upstream README commands; run from the repo root. Executed at the pin: the stack came up
(Prometheus, Tempo and Loki healthy), the reload returned HTTP 200, and `promtool` reported
`SUCCESS: 2 rules found`. **Docker Desktop and colima on macOS** mount an empty directory for
binds under `/private/tmp` or `/var/folders`, so run from a clone under your home directory.

- **Alert rules** are mounted from `${PROMETHEUS_ALERTS_FILE:-./otel/alerts.yaml}` (relative to
  `docker/`). Shipped rules: `NexusNeo4jQueryErrors` (`sum(rate(neo4j_query_errors_total[5m])) > 0`
  for 5m) and `NexusWatcherCursorStalled` (`increase(watcher_primary_hs_cursor_stalled_total[15m]) > 0`).
- Prometheus remote-write turns dots into underscores, appends `_total` to counters, and maps
  `service.name` to the `service_name` label.
- **Worth alerting on, beyond the shipped rules:** the error log
  `social/v1 profile PUT … exceeded max retries` (a lost flip), the warn
  `Pubky client not initialised; ingest will fail`, the warn
  `Failed to publish the service's pkarr packet to the DHT`, and a sustained
  `watcher.epoch.skipped` rate with `reason=deferred` (events held behind queued flips; do not
  filter it on `epoch=v1..v255`, see [the labels](#event-pipeline-two-namespaces-one-epoch-per-user)).

**Instruments at the pin.** The names are unstable. Confirm them against the meter builder call
sites (for example
[`user_hs_resolver.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/service/user_hs_resolver.rs#L684-L725))
for the binary you run.

| Meter | Instruments |
| :-- | :-- |
| `nexus.watcher` | counters `watcher.primary_hs.cursor.{invalid,stalled}{hs_id}`, `watcher.external_hs.cursor.out_of_order{hs_id}`, `watcher.fetch.rejected{reason}`, `watcher.events.taken_down`, `watcher.epoch.skipped{epoch, resource, reason}`; gauges `watcher.external_hs.{monitored_limit,indexed}` |
| `hs-resolver-meter` | histograms `nexus.task.hs-resolver.{total,failed}`; counters `.resolutions`, `.marked_stale` (active-to-stale transitions only), `.ignored_older_record`; gauges `.mapped_users`, `.stale_users` (users with a `HOSTED_BY` mapping; main-only, deleted ones included), `.heartbeat_timestamp` |
| `neo4j` | `neo4j.query.{duration,execute_duration,rows,requests,errors,slow}` |
| `nexus` | `http.rate_limit.rejected.total`, `http.server.requests`, `http.server.request.duration` |
| `nexus.jobs` | `jobs.run.{attempts,completed,skipped}`, `jobs.scheduler.stopped`, `jobs.lock.{operations,duration}` |
| `nexus.trust` / `nexus.media` | `trust.recompute.max_iterations_reached` / `media.subprocess.timeout` |
| `wot` / `search.posts.by_content` | `wot.post_stream.{requests,empty,query_duration,returned_posts,errors}` / `search.posts.by_content.reach.authors` |

Upstream's table of the resolver metrics and how to monitor stale mappings:
[`docs/decentralization.md`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/decentralization.md#L220-L240).

**Watcher trace spans**
([`indexer/mod.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/service/indexer/mod.rs#L190-L235)).
Span names change between builds.

- Top level: `event_processor.run` with `service` and `homeserver`. The retry processor's span has
  `service=RetryProcessor` and no `homeserver` field.
- Per event: `event.process` with `event.resource`, `event.uri`, `event.type`, `event.user_id`,
  `event.resource_id`, `otel.status_code` and `otel.status_message`. An event filtered out by
  `HOSTED_BY` records `otel.status_code = "UNSET"` and `otel.status_message = "SKIPPED"`.
- Others: `events.poll`, `event.index.write`, `user.migrate` (the flip).

## Deploying

**Production image** (repo
[`Dockerfile`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/Dockerfile)): the builder is
`rust:1.99.0-alpine3.22`; `rust-toolchain.toml` pins 1.99.0. The build uses static OpenSSL and
`cargo build --release --bin nexusd`, and strips the binary. **The build needs network access to
`github.com`** for the `pubky-social-specs` git dependency. The runtime is `alpine:3.22` with
`ca-certificates`, imagemagick plus webp/heic/svg/jpeg/tiff/raw plugins, and the ImageMagick policy
at `/etc/nexus/imagemagick`. **There is no ffmpeg**, and the video processor is marked unused.

- **No `ENTRYPOINT`.** `WORKDIR /usr/local/bin`, `CMD ["nexusd"]` (API + watcher + jobs).
  A command override replaces `nexusd`, so include the binary name:
  `docker run IMAGE nexusd --config-dir=/config db migration check`.
- **Without `--config-dir`**, the config dir is `/root/.pubky-nexus`.
- **Only `8080` is `EXPOSE`d.** To serve Pkarr TLS, publish `pubky_listen_socket` (8081)
  yourself.
- **In a container,** bind `public_addr` / `pubky_listen_socket` to a non-loopback address. Mount
  `<config-dir>` (`config.toml`, `secret`, `migrations/`) **and `files_path`**. Flipped users'
  files live under `files_path/v1/`.
- **Use a restart policy** (`restart: unless-stopped` or your orchestrator's equivalent): at the
  pin a failed first DHT publish [exits nexusd](#the-api-keypair-and-key-republisher).

**Dev dependencies** (`docker/docker-compose.yml`) are **databases only; `nexusd` is not
included.** All ports bind to `127.0.0.1`. The file pins `name: pubky-nexus` and fixed container
names (`neo4j`, `redis`, `postgres`), so `up` recreates or collides with any existing containers of
those names.

| Service | Details |
| :-- | :-- |
| Neo4j | `pubky-nexus/neo4j:5.26.27-gds2.13.10`, built locally from `docker/neo4j` on first `up`; 7474 browser, 7687 bolt; pagecache 1G, heap 2G; `db.transaction.timeout` 15m; telemetry off; data/conf/logs bind-mounted under `docker/.database/neo4j/` |
| Redis | `redis:8.0.6-alpine`, 6379, `/data` bind-mounted at `.database/redis/data` |
| RedisInsight | `redis/redisinsight:3.0.3`, 5540 |
| Postgres | `postgres:18-alpine`, 5432, only with `--profile tests` or `COMPOSE_PROFILES=tests` |

```bash
cd docker
cp .env-sample .env

# Lean stack: Neo4j + Redis + Redis Insight
docker compose up -d

# With Postgres (for watcher tests)
docker compose --profile tests up -d
```

Upstream README, verbatim. Validated at the pin without starting containers: `docker compose config`
lists `neo4j`, `redis` and `redisinsight`, `--profile tests` adds `postgres`, and
`--profile tests up -d --dry-run` exits `0`. To always start Postgres without `--profile tests`,
uncomment `COMPOSE_PROFILES=tests` in `.env`.

> **Neo4j Community Edition:** the DB name and the username must both be `neo4j`; `.env-sample`
> sets `NEO4J_PASSWORD=12345678`. The compose comment says that changing auth has no effect once
> the config files exist, and suggests `docker compose down -v`. However, data is **bind-mounted**
> under `docker/.database/neo4j/{conf,data,logs}`, and `down -v` does not delete bind mounts. A real
> reset probably also requires deleting those directories (not confirmed upstream).

**Local UIs:** Swagger at `http://localhost:8080/swagger-ui` offers three OpenAPI documents:
`/api-docs/v1/openapi.json`, `/api-docs/v0/openapi.json` and, for the `/static` file routes that go
with `/v0`, `/api-docs/static/openapi.json`. RedisInsight at `http://localhost:5540/0/browser`; on
first run, dismiss an error popup and a TOS popup. Neo4j Browser at
`http://localhost:7474/browser/`. Hosted Swagger:
[production](https://nexus.pubky.app/swagger-ui/) ·
[staging](https://nexus.staging.pubky.app/swagger-ui/).

To run Nexus with a homeserver, relays and the app as one stack, see
[`local-stack.md`](local-stack.md) (pubky-docker).

### Example binaries

- `cargo run --bin api_example [-- --config=<dir>]` and `watcher_example` read
  `<dir>/api-config.toml` / `<dir>/watcher-config.toml`. These use a **flattened** layout (top-level
  keys plus `[rate_limit]` / `[retry]`), **not** the daemon's `[api]` / `[watcher]` tables.
- If the file is missing, the default is written there first. **An invalid file is an error**, with
  no fallback to `config.toml`. Without `--config`, the examples run with built-in defaults.
- The API example serves on `127.0.0.1:8081` (Pubky TLS on 8082).
- Library signatures: `NexusWatcher::start_from_path(config_dir: PathBuf, shutdown_rx:
  Option<Receiver<bool>>)`, and the tuple struct `NexusWatcherBuilder(pub WatcherConfig)` with
  `.start(shutdown_rx)`. `NexusWatcher::builder()` exists (it returns
  `NexusWatcherBuilder::default()`) but has **no `.run()`**, so call `.start(None)`. The one-arg
  `start_from_path(path)` in `nexus-watcher/README.md` does not exist.

## Tests

> **`db mock` first wipes the configured Neo4j graph and `FLUSHDB`s Redis**, and it leaves
> `hide_unranked_authors = true` in Redis. Run it only against the local dev compose databases.

```bash
# If you're using podman instead of docker, set this env variable before importing mock data
# export CONTAINER_RUNTIME=podman
cargo run -p nexusd -- db mock

cargo nextest run -p nexus-common --no-fail-fast

cargo nextest run -p nexus-webapi --no-fail-fast

# nexus-watcher tests need Postgres (docker compose --profile tests up -d) and
# TEST_PUBKY_CONNECTION_STRING from docker/.env-sample
# export TEST_PUBKY_CONNECTION_STRING=postgres://test_user:test_pass@localhost:5432/postgres
cargo nextest run -p nexus-watcher --no-fail-fast

# nexusd trust-rank tests require the GDS plugin baked into the neo4j image
# (docker/neo4j/Dockerfile); the docker compose stack builds it automatically.
cargo nextest run -p nexusd --no-fail-fast
```

Upstream README "Running Tests", verbatim; the commands match CI (`.github/workflows/test.yml`).
Checked at the pin without running the suites: `db mock --help` parses, and each package's test
targets compile and accept `-p <pkg> --no-fail-fast` (cargo-nextest 0.9.137, toolchain 1.99.0,
with an empty filter). `db mock` itself was not run.

- **`TEST_PUBKY_CONNECTION_STRING` lost its `?pubky-test=true` suffix** (#1248: the homeserver
  stopped reading it in 0.12). `docker/.env-sample` now sets
  `postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@localhost:${POSTGRES_PORT}/${POSTGRES_DB}`. CI
  sources that file and exports the variable.
- **`db mock` load order** (`docker/test-graph/run-queries.sh`, run inside the `neo4j` container):
  `skunk`, tags, hot-tags, posts, files, resources, wot, search-reach, recommended,
  tag-relationship, `discovery-stub`, then trust last. The mock graph is test data only. It
  includes a discovery-stub user (named after its key, no `uri`), a post of kind `unknown`, and a
  collection post stored under a `social/v1` address.
- **Isolation rules in `.config/nextest.toml`** matter for local runs:
  - the `event-lines` test group runs with `max-threads = 1`;
  - the feed rebuild tests and the `HOSTED_BY` mapping-count test run alone;
  - `api_context::tests::key_republisher_publishes_to_the_local_testnet` runs alone, because it
    starts a `StaticTestnet` on fixed ports (DHT bootstrap 6881, pkarr relay 15411). **Any other
    pkarr or mainline client holding 6881 keeps it from starting.**
- `cargo bench -p nexus-webapi` comes from the README's Benchmarking section; CI does not run it.
- Running cargo in the clone auto-installs toolchain 1.99.0 (from `rust-toolchain.toml`).

## Upstream references

- [pubky-nexus README](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/README.md) (pinned) ·
  [releases](https://github.com/pubky/pubky-nexus/releases)
- [`nexusd/default.config.toml`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/default.config.toml): every daemon config key, annotated ·
  [`docs/decentralization.md`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/decentralization.md): watcher keys, offline-HS backoff, the HS blacklist, record order, monitoring stale mappings
- ADRs ([process](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/adr/README.md)):
  [0001 resource changes feed](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/adr/0001-resource-changes-feed.md) ·
  [0002 external post references](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/adr/0002-external-post-references.md) ·
  [0003 per-user migration to `social/v1`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docs/adr/0003-per-user-migration-to-social-v1.md) (gate table, flip, what Nexus requires from others, costs)
- [`nexusd/src/cli.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/cli.rs) ·
  [`migrations/manager.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/migrations/manager.rs) ·
  [`migrations/catalog/`](https://github.com/pubky/pubky-nexus/tree/9a69379ec72c/nexusd/src/migrations/catalog) ·
  [`jobs/catalog/`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexusd/src/jobs/catalog/mod.rs#L25-L70) ·
  [`events/retry/scheduler.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/retry/scheduler.rs#L51-L93)
- [`2e0b09bd...9a69379` compare](https://github.com/pubky/pubky-nexus/compare/2e0b09bd42c3...9a69379ec72c): what main-only means ·
  [`b043426...9a69379`](https://github.com/pubky/pubky-nexus/compare/b0434269cbdd...9a69379ec72c): changes since the previous pin ·
  [`9a69379...main`](https://github.com/pubky/pubky-nexus/compare/9a69379ec72c...main): changes after the pin
- [`user_hs_resolver.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/service/user_hs_resolver.rs#L397-L427) ·
  [`graph/setup.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-common/src/db/graph/setup.rs#L13-L49) ·
  [`events/classify.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/classify.rs#L9-L24) ·
  [`events/epoch_metrics.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/epoch_metrics.rs#L43-L84) ·
  [`retry/processor.rs`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/nexus-watcher/src/events/retry/processor.rs#L106-L140)
- [`docker-compose.yml`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docker/docker-compose.yml) ·
  [`docker-compose.observability.yml`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docker/docker-compose.observability.yml) ·
  [`docker/neo4j/Dockerfile`](https://github.com/pubky/pubky-nexus/blob/9a69379ec72c/docker/neo4j/Dockerfile)
- Issues: [#967](https://github.com/pubky/pubky-nexus/issues/967) (closed; its migration findings are still present at the pin) ·
  [#1163](https://github.com/pubky/pubky-nexus/issues/1163) (a failed first pkarr publish exits nexusd)
- Canonical (don't restate): [`concepts.md`](../../pubky/references/concepts.md#homeserver-write-vs-nexus-read) ·
  [`app-specs.md`](../../pubky/references/app-specs.md) ·
  [`shipped-vs-planned.md`](../../pubky/references/shipped-vs-planned.md) ·
  [`nexus-api.md`](../../pubky/references/nexus-api.md)
