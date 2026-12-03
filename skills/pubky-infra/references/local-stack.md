# Full local stack (pubky-docker)

[`pubky-docker`](https://github.com/pubky/pubky-docker) is a Docker Compose setup for a **local** Pubky Social stack: **Homeserver** ([pubky-homeserver](https://github.com/pubky/pubky-homeserver)), **Nexus** ([pubky-nexus](https://github.com/pubky/pubky-nexus)), **Homegate** ([homegate](https://github.com/pubky/homegate)) and **Pubky App** (`pubky-app` service, [pubky-app](https://github.com/pubky/pubky-app)). Postgres, Neo4j, Redis, Redis Insight and WireMock come from public registries. Compose pins their versions, except `wiremock/wiremock:latest`.

The [README](https://github.com/pubky/pubky-docker/blob/main/Readme.md) is the maintained source for commands, profiles and tags. This file covers only compose and ops gotchas, checked against pubky-docker `main` at `7af018f` (2026-11-19). For the protocol model, see [`concepts.md`](../../pubky/references/concepts.md): [homeserver model](../../pubky/references/concepts.md#the-homeserver-model), [PKARR resolution](../../pubky/references/concepts.md#pkarr-resolution), [homeserver-write vs Nexus-read](../../pubky/references/concepts.md#homeserver-write-vs-nexus-read).

## Local development only

> **Not production hosting.** README: *"This project is intended for local development and experimentation only. It is not production hosting infrastructure. Do not use it to run public, production, or mission-critical Pubky services; production deployments require infrastructure that is hardened, monitored, maintained, and operated for that purpose."* The guardrails in [`shipped-vs-planned.md`](../../pubky/references/shipped-vs-planned.md) also apply.

- **Don't run the full stack just to build an app.** The README calls it "overkill" for app-only development. Use the client libraries instead: JS [`@synonymdev/pubky`](https://www.npmjs.com/package/@synonymdev/pubky) or Rust [`pubky`](https://crates.io/crates/pubky), through the **`pubky`** skill (web/server) or the **`pubky-mobile`** skill (native), with the lighter [standalone testnet](../../pubky/references/testing-and-testnet.md#standalone-local-testnet). The README reserves the full stack for experimenting with the whole system, especially the Nexus indexer and the social frontend. The knowledge base's pubky-docker page also presents it as a disposable testnet for a first app. Either way, it is local-only.
- **Every port is published on all host interfaces.** Each `ports:` entry uses short syntax (`5432:5432`), which [binds to all interfaces](https://docs.docker.com/engine/network/port-publishing/). The homeserver admin API (password `admin`), Postgres, Neo4j, Redis (no `requirepass`) and Redis Insight (no auth configured) are reachable by anyone who can reach the host. All credentials are hardcoded (see [Credentials](#credentials-and-signups)). Use a firewalled workstation, or bind to loopback with an override.
- **`container_name` is hardcoded on every service.** A second checkout, or another project, collides with the containers of a running stack.

To bind to loopback, create `docker-compose.override.yml`. Compose loads it automatically when `docker compose` runs without `-f`. Use `!override`: a plain `ports:` list is **merged** with the base list, so the all-interfaces binding stays and a `127.0.0.1` one is added. Repeat for every service in [Ports](#ports-and-topology).

```bash
# Authored for this reference; run as written on 2026-12-01 (Compose 5.3.1) in an isolated copy
# at 7af018f. `config` only, not a full stack run.
cat > docker-compose.override.yml <<'EOF'
services:
  nexus-redis:
    ports: !override
      - "127.0.0.1:6379:6379"
EOF
docker compose config nexus-redis   # ports should show only 127.0.0.1
```

`pubky-docker-cli.sh` and `list-component-versions.sh` pass `--file <dir>/docker-compose.yml` explicitly, so **neither loads the override** (verified). A stack started by the CLI is still published on all interfaces.

## Quick start (public images)

You don't need to clone or build the service repos. You need only the compose files and a configured `.env`.

```bash
# From the README (verbatim); checked with `docker compose --dry-run` (Compose 5.3.1) on 2026-12-01.
# Without --dry-run this starts real containers.
cp .env-sample .env

# Full stack
docker compose up -d --no-build

# Backend only
docker compose --profile backend up -d --no-build
```

Pubky images come from [Docker Hub `synonymsoft`](https://hub.docker.com/u/synonymsoft), with tag `latest` by default.

> **`synonymsoft/pubky-nexus:latest` probably can't parse the bundled config (inferred from source, not run).** On 2026-12-01, `latest` (digest `sha256:720dceb2e9a5…`, pushed 2026-05-29) was the same image as tag `716b64fc561a06dc3394a12eabe8c57ec6d6b074`. That tag is a pubky-nexus commit from 2026-05-15, which predates the move of network settings to `[stack.net]` (`a795745`, 2026-07-09). At that commit, `WatcherConfig` has plain `testnet: bool` and `testnet_host: String` fields under `[watcher]`. pubky-docker's testnet config sets them only under `[stack.net]`, so nexusd will very likely fail to parse its config and exit. **No newer image exists to pin.** Docker Hub has only `latest`, `716b64fc…` and the older `ca5ea639…` (pushed 2025-11-27). If it fails, build nexusd from source with `../pubky-nexus` at or after `a795745` (see [Build from source](#build-from-source)).

## Compose profiles

Each service has exactly one profile.

| Profile | Services |
| :-- | :-- |
| `backend` | postgres, homeserver, nexusd, nexus-neo4j, nexus-redis, nexus-redisinsight, homegate-db-init, homegate-prelude, homegate (9 services) |
| `pubky-app` | pubky-app (frontend only) |

`.env-sample` (lines 5–9):

```bash
# Full stack on `docker compose up`; use `docker compose --profile backend up` for backend only
COMPOSE_PROFILES=backend,pubky-app

# mainnet or testnet network
NETWORK=testnet # mainnet
```

Rules (checked with Compose 5.3.1):

- **With no active profile, `docker compose up` starts nothing.** A bare `up` gets the full stack only because `.env` sets `COMPOSE_PROFILES`. Without a `.env`, `docker compose config --services` prints no services, only unset-variable warnings for `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB`.
- **`--profile` replaces `COMPOSE_PROFILES`; the two are not merged.** Even with the `.env` above, `--profile backend` selects only the 9 backend services, and `--profile pubky-app` selects only pubky-app.
- To run your own frontend, use `--profile backend` and point the frontend at the [host ports](#ports-and-topology).

```bash
# Run as written on 2026-12-01 (Compose 5.3.1) with `.env` copied from `.env-sample`
docker compose --profile backend config --services   # 9 backend services, no pubky-app
docker compose --profile '*' config --services       # every service
```

## Image tags, registry and NETWORK

None of these variables is in `.env-sample`. Add them to `.env` to override the `${VAR:-default}` expansions in compose.

| `.env` variable | Default | Image reference in compose |
| :-- | :-- | :-- |
| `REGISTRY` | `synonymsoft` | all Pubky images |
| `HOMESERVER_TAG` | `latest` | `${REGISTRY}/homeserver-${HOMESERVER_ENV:-testnet}` |
| `PUBKY_NEXUS_TAG` | `latest` | `${REGISTRY}/pubky-nexus` |
| `PUBKY_APP_TAG` | `latest` | `${REGISTRY}/pubky-app` |
| `HOMEGATE_TAG` | `latest` | `${REGISTRY}/homegate` |

- **`HOMESERVER_ENV` (default `testnet`) is undocumented.** It is not in the README or `.env-sample`. It sets both the homeserver image suffix and the build arg `BUILD_TARGET`.
- **Leave `HOMESERVER_ENV=testnet`.** `HOMESERVER_ENV=homeserver` resolves to `synonymsoft/homeserver-homeserver`, which doesn't exist (the plain image is `synonymsoft/homeserver`). The plain binary also has no `--homeserver-config` flag (it has only `-d/--data-dir` and an `init` subcommand, checked at v0.18.0), so it fails under the default entrypoint path.
- **Use `pubky-app`, not `pubky-app-testnet`.** `pubky-app-testnet:latest` is `v1.4.0` and was last pushed 2026-05-29.
- **Pin tags instead of using `latest`** (for example, `HOMESERVER_TAG=v0.18.0`). Every Pubky image has full-commit-SHA tags. `homeserver`, `homeserver-testnet`, `pubky-app` and `homegate` also have `vX.Y.Z` tags. **`pubky-nexus` has SHA tags only.** On 2026-12-01, `latest` pointed to these versions: `homeserver-testnet` and `homeserver` `v0.18.0`, `pubky-app` `v1.15.0`, `homegate` `v0.3.1`. Re-check the [registry](https://hub.docker.com/u/synonymsoft).

`NETWORK` (`testnet` by default, or `mainnet`) does two things:

1. Selects the Nexus config mount: `./pubky-nexus-config-${NETWORK:-testnet}.toml` → `/config/config.toml` (run as `nexusd --config-dir=/config`).
2. Drives `homeserver.entrypoint.sh`. With `mainnet`, it runs `exec homeserver` with no config flag. With anything else, it runs `exec homeserver --homeserver-config=/config.toml`.

> **Treat `NETWORK=mainnet` as unsupported locally.** Only `pubky-nexus-config-testnet.toml` exists in the repo. With `mainnet`, the short-syntax bind of the missing `./pubky-nexus-config-mainnet.toml` mounts an empty directory at `/config/config.toml`, so nexusd can't load a config. Native Linux Docker also creates that directory on the host. The homeserver image is still the testnet binary, because `HOMESERVER_ENV` is unchanged. Without the config flag, it falls back to its built-in default test config. That config has no `database_url`, so the homeserver tries `postgres://localhost:5432/postgres`, which isn't reachable inside the container. It most likely fails to start and restart-loops (inferred from v0.18.0 source, not run). Either way, it is not a mainnet homeserver. The testnet `PUBKY_RUNTIME_*` values also stay.

### pubky-app runtime config

The frontend reads `PUBKY_RUNTIME_*` variables at runtime. `NEXT_PUBLIC_DB_VERSION=2`, `NEXT_PUBLIC_DB_NAME=franky` and `NEXT_PUBLIC_DEBUG_MODE=false` are build args. The testnet block in `.env-sample` sets:

- `PUBKY_RUNTIME_HOMESERVER=8pinxxgqs41n4aididenw5apqp1urfmzdztr8jt4abrkdn435ewo` (the local homeserver key, hardcoded in the testnet binary)
- `PUBKY_RUNTIME_HOMESERVER_URL=http://localhost:6286`, `PUBKY_RUNTIME_NEXUS_URL=http://localhost:8080` and `PUBKY_RUNTIME_HOMEGATE_URL=http://localhost:6300`
- `PUBKY_RUNTIME_TESTNET=true` and `PUBKY_RUNTIME_DEFAULT_HTTP_RELAY=http://localhost:15412/link/`
- `PUBKY_RUNTIME_PKARR_RELAYS` (the sample's comment says it is ignored on testnet)
- `PUBKY_RUNTIME_PLAUSIBLE=false` (a no-op; see the list of no-ops below)

`.env-sample` also has commented-out Mainnet and Staging blocks. The Staging block uses homeserver `ufibwbmed6jeq9k4p583go95wofakh9fwpp4k734trq79pd9u1uy` and `https://nexus.staging.pubky.app`.

Compose defaults for unset variables include:

- `PUBKY_RUNTIME_ENV=staging`. **Keep it `staging` for the local testnet:** pubky-app v1.15.0 accepts only `production` or `staging`.
- `PUBKY_RUNTIME_CDN_URL=http://localhost:8080/static`
- `PUBKY_RUNTIME_DEFAULT_HTTP_RELAY=http://localhost:15412/inbox/` (`.env-sample` overrides it to `/link/`)
- `PUBKY_RUNTIME_MODERATION_ID` empty, `PUBKY_RUNTIME_MODERATED_TAGS=["nudity"]` and `PUBKY_RUNTIME_MAX_STREAM_TAGS=5`

pubky-app v1.15.0 requires nine variables: `PUBKY_RUNTIME_NEXUS_URL`, `_CDN_URL`, `_HOMESERVER`, `_HOMESERVER_URL`, `_HOMEGATE_URL`, `_DEFAULT_HTTP_RELAY`, `_PKARR_RELAYS`, `_TESTNET` and `_ENV`. Compose gives all nine a default, so the required config is satisfied without extra `.env` entries (inferred from source, not run).

**These variables are no-ops for pubky-app v1.15.0**, the current `latest` image. Its runtime config doesn't read them, so don't set them:

- `PUBKY_RUNTIME_PLAUSIBLE` (`.env-sample`) and `PUBKY_RUNTIME_ENABLE_PLAUSIBLE` (compose). Plausible is configured by `PUBKY_RUNTIME_PLAUSIBLE_DOMAIN` and `PUBKY_RUNTIME_PLAUSIBLE_SCRIPT_URL`, and stays off while they are unset.
- `PUBKY_RUNTIME_SHOP_URL` (compose). v1.15.0 reads `PUBKY_RUNTIME_MARKETPLACE_URL` instead, which pubky-docker does not set.
- `PUBKY_RUNTIME_SYNC_TTL` (compose).

The full list changes often, so read it from [`docker-compose.yml`](https://github.com/pubky/pubky-docker/blob/main/docker-compose.yml).

## Build from source

The compose `build:` contexts are sibling directories: `../pubky-homeserver`, `../pubky-nexus`, `../homegate` and `../pubky-app`. The `homeserver` build passes `BUILD_TARGET: ${HOMESERVER_ENV:-testnet}`, so `docker compose build` and `pubky-docker-cli.sh` both build the **testnet** target by default. You don't need `--build-arg BUILD_TARGET=testnet`.

- The pubky-homeserver [Dockerfile](https://github.com/pubky/pubky-homeserver/blob/main/Dockerfile) defaults to `ARG BUILD_TARGET=homeserver` (`homeserver` | `testnet`). It builds `--bin pubky-$BUILD_TARGET` and installs it as `/usr/local/bin/homeserver` (checked at v0.18.0).
- The testnet binary accepts `--homeserver-config <path>`, plus an optional `persist <data_dir>` subcommand. It runs `StaticTestnet` with the fixed key `8pinxx…` and fixed ports (see [Ports](#ports-and-topology)). That is why it matches `homeserver.entrypoint.sh`, `.env-sample` and the Nexus config.
- The Dockerfile also has `ARG BUILD_PROFILE=release` (`debug` | `release`; any other value fails the build). Compose doesn't pass it.

### pubky-docker-cli.sh

The README says to use it "if you need specific commits, are working on service code, or cannot rely on the registry".

```bash
# From the README. --help/-h run for real on 2026-12-01; the other two forms were traced with stubbed git/docker.
# Without --help, the script clones the service repos, builds from source and runs a foreground `up`.
./pubky-docker-cli.sh                 # clone refs, build from source, start full stack
./pubky-docker-cli.sh --backend-only  # skip the pubky-app frontend service
./pubky-docker-cli.sh --help          # also -h
```

There are no other options. Anything else fails with `Error: Unknown option: <arg>`.

Flow:

1. Checks for `git`, `docker` and `docker compose version` (Compose v2 required).
2. Copies `.env-sample` to `.env` **only if `.env` is missing**. Otherwise, it logs `Using existing .env.`
3. If `.build-state` has a commit for every selected service, prints them (12 characters each) and asks `[s] Start stack now  [c] Choose refs`. Any answer except `c` or `choose` (case-insensitive), including Enter, starts the stack immediately and skips the GitHub check.
4. Otherwise, checks GitHub access (`git ls-remote https://github.com/pubky/pubky-homeserver.git HEAD`). Then it prompts `Commit, tag, or branch for <name> [<default-branch>]` for pubky-nexus, pubky-homeserver, homegate and pubky-app, in that order (pubky-app is skipped with `--backend-only`). Empty input uses the default branch, which comes from `git ls-remote --symref <url> HEAD` and falls back to `main`.
5. Clones or updates `../<name>`, beside the pubky-docker directory whatever its name. Then it runs `git fetch --tags origin`, followed by `git checkout --detach origin/<ref>` if that remote branch exists, or `git checkout --detach <ref>` if not. Checkouts are always detached HEADs.
6. Builds only the services (`nexusd`, `homeserver`, `homegate`, `pubky-app`) whose HEAD differs from `.build-state`. If it built at least one, it records the commits of **all** prepared services. If none changed, it logs `No Pubky source changes detected; skipping image build.`
7. Runs `docker compose --project-directory <dir> --file <dir>/docker-compose.yml --profile backend [--profile pubky-app] up` **in the foreground, without `-d`**.

CLI gotchas:

- **A dirty clone aborts the run** with `<dir> has local changes. Commit, stash, or clean them before changing refs.` A target path that exists but isn't a Git repository aborts it too.
- **`.build-state` tracks commits only.** It has one `<service> <full-commit>` line per service and lives in the pubky-docker directory. Changing `.env` or build args, including `HOMESERVER_ENV`/`BUILD_TARGET`, doesn't trigger a rebuild, so run `docker compose build <service>` yourself. `.build-state` isn't in `.gitignore`.
- **CLI-built images reuse the Docker Hub image names** (`synonymsoft/...:latest`), because each service has both `image:` and `build:`. A later `docker compose pull` replaces them, and the CLI won't notice or rebuild.
- **The CLI does not load `docker-compose.override.yml`** (see [Local development only](#local-development-only)).

### Manual build (siblings already checked out)

This requires `../pubky-homeserver`, `../pubky-nexus`, `../homegate` and `../pubky-app` to be cloned and checked out already. **Run `docker compose build` first.** Every Pubky service sets both `image:` and `build:`. When no image is present locally, a plain `up` pulls the Docker Hub image and builds only if the pull fails, so the explicit build step is what guarantees source-built images.

```bash
# From the README (verbatim); checked with `docker compose --dry-run` (Compose 5.3.1) on 2026-12-01.
# Builds the Pubky images from the sibling checkouts.
cp .env-sample .env
docker compose build

# Full stack
docker compose up -d

# Backend only (run your own frontend separately)
docker compose --profile backend up -d
```

## Ports and topology

All services share the bridge network `pubky` (`172.18.0.0/16`, `enable_ipv6: false`), with a fixed IPv4 address for each service. Every host port below is published on all interfaces (see [Local development only](#local-development-only)). `homegate-db-init` and `homegate-prelude` publish no host ports.

| Service | Host ports |
| :-- | :-- |
| postgres | 5432 |
| homeserver | 6286 (ICANN HTTP, `PUBKY_RUNTIME_HOMESERVER_URL`), 6287 (Pubky HTTPS), 6288 (admin), 15411 (pkarr relay), 15412 (HTTP relay) |
| nexusd | 8080 (API, `public_addr`), 8081 (`pubky_listen_socket`) |
| nexus-neo4j | 7474, 7687 |
| nexus-redis | 6379 |
| nexus-redisinsight | 5540 |
| pubky-app | 3000 |
| homegate | 6300 |

The homeserver port roles come from [`pubky-testnet/src/static_testnet.rs`](https://github.com/pubky/pubky-homeserver/blob/main/pubky-testnet/src/static_testnet.rs) (checked at v0.18.0), not from pubky-docker. The testnet's DHT bootstrap port 6881 is **not** published to the host. For operations, see [`homeserver.md`](homeserver.md), [`dns-and-relays.md`](dns-and-relays.md) and [`http-relay.md`](http-relay.md).

- **Homeserver config** (`homeserver.config.toml`, mounted at `/config.toml`): DSN `postgres://test_user:test_pass@172.18.0.9:5432/pubky_homeserver?pubky_test=true`, `[pkdns] icann_domain = "localhost"`, `public_ip = "172.18.0.4"`, and `[admin]` enabled on `0.0.0.0:6288`.
  - **`StaticTestnet` overrides parts of this file** (v0.18.0). It forces the listen sockets to `0.0.0.0:6286` (ICANN), `0.0.0.0:6287` (Pubky) and `0.0.0.0:6288` (admin), and forces `admin.enabled = true`. It also points the DHT bootstrap at the local testnet nodes and clears the DHT relay nodes. Editing the listen sockets or disabling `[admin]` has no effect in this stack. `admin_password` is still read from the file.
  - **`[derive] testnet_host = "homeserver"` is inert** (inferred from source, not run). The homeserver config at v0.18.0 has no `derive` section, so the homeserver presumably ignores it. Don't copy it into a real homeserver config.
- **Startup order:** the homeserver waits for a healthy postgres (`pg_isready`). `homegate-db-init` also waits for a healthy postgres, then creates the `pubky_homegate` database if it doesn't exist. homegate starts once `homeserver` has started, `homegate-db-init` has completed successfully and `homegate-prelude` has started. nexusd depends on nexus-neo4j and nexus-redis with no health condition, and **does not wait for the homeserver**.
- **Nexus testnet config** (`pubky-nexus-config-testnet.toml`): `[watcher]` sets homeserver `8pinxx…`, `monitored_homeservers_limit = 0` and `moderation_id = xw4fdy5kpc9aoowabmhqmd7wnuz3pqg7z1usse877tawtu8x7zdy`. `[stack.net]` sets `testnet = true` and `testnet_host = "homeserver"`. Nexus connects to `redis://nexus-redis:6379` and `bolt://nexus-neo4j:7687`. See [`nexus-operations.md`](nexus-operations.md).

To check component versions on a running stack:

```bash
# From the README (verbatim); needs a running stack. Exercised 2026-12-01 with `docker exec` blocked.
./list-component-versions.sh
```

- The script lists services with `docker compose --profile '*' config --services` and skips `homegate-db-init`. It reads versions with `docker exec` inside each container:
  - homeserver: admin `/info`, with `X-Admin-Password` taken from `/config.toml`
  - nexusd: `/v0/info` (Nexus `/v0` is unstable)
  - redisinsight: `/api/info`
  - the rest: `--version` or `package.json`

  It also prints each image's build date and lists the containers that are not running.
- Its only option is `--help` (or `-h`). Any other argument fails with `This script does not accept service arguments.`
- **Gotcha:** if Compose can't find a service's container, the script falls back to the label `com.docker.compose.service=<svc>`, then to the name `^/<svc>$`. Neither fallback is scoped to this Compose project, so either can match another project's container and report its version. This happened in verification: the script selected an unrelated project's `postgres`.

## Credentials and signups

All values below are hardcoded dev values. Never reuse them.

| Where | Credential |
| :-- | :-- |
| postgres | `test_user` / `test_pass` (`.env-sample`; repeated in the homeserver and Homegate DSNs) |
| homeserver admin API | `admin_password = "admin"`, on `0.0.0.0:6288` |
| Neo4j | `NEO4J_AUTH=neo4j/12345678` (`neo4j.env`; the Nexus config uses the same password) |
| Redis / Redis Insight | none (no `requirepass` in `redis.conf`; Redis Insight is configured only with the Redis host and port) |
| Homegate → homeserver admin | `admin_password = "admin"` in `homegate.config.toml`, calling `http://homeserver:6288` |

- **Signup is open:** `homeserver.config.toml` sets `signup_mode = "open"`. Its comment `Default: "token_required"` describes the homeserver's own default, not this stack. For token-gated signup, see [`signup-gating.md`](signup-gating.md) and [`operator-cli.md`](operator-cli.md).
- **WireMock fakes Homegate's SMS provider.** `homegate-prelude` (`wiremock/wiremock:latest`, `--global-response-templating`, mappings from `./homegate-prelude`) stands in for Prelude. **SMS verification works only with the number `+12345678912` and the code `123456`.** Any other number gets a response with status `blocked` and reason `in_block_list`. Any other code gets status `failure`. Both stub bodies also echo an `id`. `homegate.config.toml` whitelists the same number (`limit_whitelist`).
- **Lightning verification is disabled.** Homegate opens a PhoenixD websocket at startup, so a fake PhoenixD URL would make it exit.
- **The bundled `homegate.config.toml` still matches Homegate v0.3.1**, the current `latest` image (inferred from source, not run). It doesn't configure the Google and Apple ID-token verification or the metrics listener added in v0.3.x. See [`signup-gating.md`](signup-gating.md).

## Data, persistence and reset

- Bind mounts live under **`./.storage/`**: `postgres/data`, `neo4j/{conf,data,logs}`, `redis/data`, `homegate` and `static`. `.gitignore` lists only `.env`, `storage` and `.storage`.
- nexus-neo4j also mounts `./pubky-nexus/docker/db-graph`, a path inside pubky-docker, not the sibling `../pubky-nexus`.
- Compose declares the `backend_storage` named volume, but no service mounts it.

> **Homeserver state does not survive a restart (inferred from pubky-homeserver source at v0.18.0 `3b615c3`, not run).** The entrypoint runs the testnet binary without the `persist <data_dir>` subcommand, so `StaticTestnet` runs an in-memory homeserver (`MockDataDir`). Its database mode is always `EphemeralTest`: every start creates a fresh `pubky_test_<uuid>` Postgres database (the `?pubky_test=true` DSN parameter doesn't decide this) and keeps files in a temp dir. Every restart begins with **no users or data**.
> - The ephemeral database is dropped only on SIGINT (Ctrl-C). `docker compose stop` and `down` send SIGTERM (compose sets no `stop_signal`), so old `pubky_test_*` databases very likely pile up in `./.storage/postgres`.
> - Nexus (Neo4j/Redis) and Homegate (`pubky_homegate` database) **do** persist. After a restart, they keep users the homeserver no longer has. Reset them too to keep the stack consistent.

- **`docker compose down -v` does not wipe data.** It [removes named and anonymous volumes, not bind mounts](https://docs.docker.com/reference/cli/docker/compose/down/). `neo4j.env` says to run `down -v` after changing Neo4j auth, but the old state stays in `./.storage/neo4j`.
- **To reset:** stop the stack and delete `./.storage`. This destroys all Nexus, Homegate and Postgres data, including leftover `pubky_test_*` databases. Homeserver state is already lost on every restart.

## Where to go next

| Topic | Read |
| :-- | :-- |
| Homeserver config / admin API | [`homeserver.md`](homeserver.md) |
| Nexus API/watcher, Neo4j + Redis | [`nexus-operations.md`](nexus-operations.md) |
| Homegate SMS/Lightning/IP gating | [`signup-gating.md`](signup-gating.md) |
| pkdns / pkarr-relay | [`dns-and-relays.md`](dns-and-relays.md) |
| http-relay | [`http-relay.md`](http-relay.md) |
| Signup/invite tokens via pubky-cli | [`operator-cli.md`](operator-cli.md) |
| Other self-hosting paths | [`testing-and-testnet.md`](../../pubky/references/testing-and-testnet.md#full-self-hosted-stack) |

Upstream: [pubky-docker README](https://github.com/pubky/pubky-docker/blob/main/Readme.md) · [docker-compose.yml](https://github.com/pubky/pubky-docker/blob/main/docker-compose.yml) · [.env-sample](https://github.com/pubky/pubky-docker/blob/main/.env-sample) · [pubky-docker-cli.sh](https://github.com/pubky/pubky-docker/blob/main/pubky-docker-cli.sh) · [list-component-versions.sh](https://github.com/pubky/pubky-docker/blob/main/list-component-versions.sh) · [pubky-homeserver Dockerfile](https://github.com/pubky/pubky-homeserver/blob/main/Dockerfile) · [static_testnet.rs](https://github.com/pubky/pubky-homeserver/blob/main/pubky-testnet/src/static_testnet.rs) · [synonymsoft registry](https://hub.docker.com/u/synonymsoft)
