# Testing and the local testnet

App-dev testing uses the `pubky-testnet` harness. Pick the surface that matches how your client connects:

| Surface | Use it for | Entry point |
| :-- | :-- | :-- |
| In-process Rust tests | `#[tokio::test]` against an isolated DHT and homeserver. Offline, safe to run in parallel. | `EphemeralTestnet` (library) |
| Standalone local testnet | Browsers, JS/WASM, mobile, example scripts, manual debugging, on fixed ports | Released: `cargo install pubky-testnet --version 0.18.0`, then `pubky-testnet` (no checkout needed). From a checkout: `cargo run -p pubky-testnet` or `npm run testnet`. A `main` checkout runs **unreleased** code; see [Released vs main](#released-vs-main). |
| Shell or script-driven app flows | Scripted signup, put, get, session management | The upstream example programs ([below](#scripting-app-dev-flows)). `pubky-cli` is **deprecated**. |

For a real, persistent deployment (compose, homeserver config, admin API, signup tokens), see [Full self-hosted stack](#full-self-hosted-stack).

**Versions (checked 2026-12-01):**
- Latest release: **0.18.0** (2026-11-09) on crates.io (`pubky-testnet`, `pubky`, `pubky-homeserver`), GitHub releases, and npm (`@synonymdev/pubky` `latest`). Previous: 0.17.1 (2026-10-26), 0.16.2. No 0.17.0 was published.
- Ignore the npm `next` (0.6.0-rc.7) and `alpha` (0.10.0-alpha.0) dist-tags: both are older than `latest`.
- **MSRV: Rust 1.91+** for the crates.io dependency, `cargo install`, and a checkout.
- Pubky is pre-1.0: expect breaking changes.

Upstream is authoritative and changes often:
[`pubky-testnet` README](https://github.com/pubky/pubky-homeserver/blob/main/pubky-testnet/README.md) (describes `main`, not 0.18.0) ·
[docs.rs/pubky-testnet 0.18.0](https://docs.rs/pubky-testnet/0.18.0/pubky_testnet/) ·
[`docs/TESTING.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/TESTING.md) (contributor guide).

## Released vs main

At `ebc4e28` (`v0.18.0-46-gebc4e28`), the commit this file was checked against, upstream `main` was 46 commits past `v0.18.0` and changed testnet behaviour. **None of it is released.** The workspace version on `main` is still `0.18.0`, so the version number does not tell you which behaviour you have. What matters is how the binary or dependency was built:

| Tag in this file | You have it when you use |
| :-- | :-- |
| **[0.18.0]** released | `cargo install pubky-testnet --version 0.18.0`, a `pubky-testnet = "0.18"` dependency, the Docker Hub image `synonymsoft/homeserver-testnet` (`v0.18.0`, `latest`), or a checkout of the `v0.18.0` tag |
| **[main]** unreleased | A `main` checkout: `cargo run -p pubky-testnet`, `npm run testnet`, the example programs, an image built from that checkout, or a git dependency |

What differs on **[main]**:

- **Database selection:** a new `PUBKY_TESTNET_DATABASE_URL` env var for `persist`, and `database_url` is no longer read in ephemeral mode. See [PostgreSQL is required](#postgresql-is-required) and [Database per mode](#database-per-mode).
- **Rust API removals and renames:** see [API changes on main](#api-changes-on-main).
- **Dependencies:** pkarr 8.1 → 9, pkarr-relay 2 → 3, http-relay 0.7 → 0.8, axum-server 0.8 → 0.9. A git dependency on `main` next to your own `pkarr` 8 gives you two incompatible `pkarr` versions.
- **npm is unchanged for testnet use:** `npm run testnet` is the same script in the published 0.18.0 `package.json` and on `main`.

The **[main]** behaviours here come from upstream source and tests at `ebc4e28`. They were not run end to end for this reference and can change before the next release. **Default to [0.18.0]** unless the user is working in a `main` checkout.

## Rust in-process tests (`EphemeralTestnet`)

- **`EphemeralTestnet`**: for automated tests. Random ports; each instance gets its own DHT and homeserver, so tests run in parallel. Starts **no pkarr relay**.
- **`StaticTestnet`**: interactive use on fixed ports. See [Standalone local testnet](#standalone-local-testnet).
- **Re-exports:** `pubky`, `pubky_common`, `pubky_homeserver`, `drop_test_databases` and the `test` macro (both from `pubky_test_utils`), and `EphemeralTestnet`, `StaticTestnet`, `Testnet` and their builders. Default features are `[]`. The `docker_postgres` module needs the `docker-postgres` feature (pulls in testcontainers). Full list: [docs.rs](https://docs.rs/pubky-testnet/0.18.0/pubky_testnet/).

```rust
use pubky_testnet::EphemeralTestnet;

#[tokio::test]
#[pubky_testnet::test] // Cleans up ephemeral Postgres databases after the test
async fn my_test() {
    // Note: both attributes are required — #[tokio::test] provides the async
    // runtime, #[pubky_testnet::test] registers a cleanup hook for test DBs.
    let testnet = EphemeralTestnet::builder().build().await.unwrap();

    // Create a Pubky Http Client from the testnet.
    let client = testnet.client().unwrap();

    // Use the homeserver
    let homeserver = testnet.homeserver_app();
}
```

<sub>Source: [`pubky-testnet/README.md`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-testnet/README.md#L68-L84) (unchanged since 0.18.0; `rust,no_run` upstream). Compiled and passed with `cargo test` on released `pubky-testnet` 0.18.0 against a local Postgres; the macro dropped its test DB. Needs a reachable Postgres server ([PostgreSQL is required](#postgresql-is-required)). `client` and `homeserver` are unused placeholders: they produce two `unused_variables` warnings, so prefix them with `_` under `-D warnings`.</sub>

**`EphemeralTestnetBuilder`**: `build()` returns `anyhow::Result<EphemeralTestnet>`. Signatures are the same on [0.18.0] and [main].

| Method | Effect / default |
| :-- | :-- |
| `.config(ConfigToml)` | Defaults to `ConfigToml::minimal_test_config()`: **admin and metrics disabled**. **[main]:** `build()` fails if the config sets a non-default `general.database_url`; use `.postgres(..)`. |
| `.keypair(Keypair)` | Defaults to `Keypair::from_secret(&[0; 32])`, a deterministic keypair (`8pinx…`). |
| `.postgres(ConnectionString)` | Uses this Postgres server. |
| `.with_http_relay()` | Starts an HTTP relay. **Off** by default. |
| `.with_docker_postgres()` | Starts a dedicated Postgres container for this testnet. Needs the `docker-postgres` feature. |

Setting both `.postgres()` and `.with_docker_postgres()` makes `build()` **error**: `Cannot use both docker postgres and a custom connection string. Use either .with_docker_postgres() or .postgres(), not both.`

**Signup tokens:** `minimal_test_config()` and `default_test_config()` both set `signup_mode = Open`, so **`EphemeralTestnet` and the default in-memory static testnet need no token**. A static testnet started with `persist` or `--homeserver-config` *does*; see [Signup tokens](#signup-tokens).

**Accessor gotchas** ([docs.rs](https://docs.rs/pubky-testnet/0.18.0/pubky_testnet/struct.EphemeralTestnet.html)):

- `client() -> Result<PubkyHttpClient, BuildError>` and `sdk() -> Result<Pubky, BuildError>`, both already wired to this testnet. Unwrap or `?`.
- `homeserver_app() -> &HomeserverApp`.
- `http_relay()` **panics** (`no http relay configured - use .with_http_relay() when building`) unless built with `.with_http_relay()`.
- Only `StaticTestnet` has `pkarr_relay()` and `bootstrap_nodes()`. `StaticTestnet::is_persistent()` exists on **[0.18.0] only**.
- Extra homeservers: `create_random_homeserver()` or `create_random_homeserver_with_config(Option<ConfigToml>)`. They use `Keypair::random()` (not `8pinx…`) and default to `minimal_test_config()`. **[main]:** a `Some(cfg)` with a non-default `database_url` fails.
- The testnet client calls `no_default_network()`, bootstraps only from the local DHT, sets `ReportPolicy::testnet()`, and uses **100 ms** `dht_request_timeout` and `relay_request_timeout`. Test-only settings: **don't copy them into production client config.**

> **Use the builders, not the deprecated constructors.** `EphemeralTestnet::start()` (deprecated since 0.5.0) is **not** `builder().build()`: it uses `default_test_config()` (admin enabled) and also starts an HTTP relay. Also deprecated:
> - `start_with_custom_postgres` and `start_minimal*`
> - `StaticTestnet::start_with_homeserver_config` (since 0.9.0)
> - `with_embedded_postgres`, the `embedded_postgres` module and the `embedded-postgres` feature: aliases for the `docker-postgres` equivalents (since 0.9.0)

Offline app roundtrip. Run from `examples/rust` with `cargo run --bin testnet`. The examples crate enables `docker-postgres` by default, so Docker must be running; add `-- --external-postgres` to use `TEST_PUBKY_CONNECTION_STRING` or the default server instead. Rust `signin` takes a `ClientId`.

```rust
use clap::Parser;
use pubky_testnet::{
    pubky::{ClientId, Keypair},
    EphemeralTestnet,
};

#[derive(Parser)]
struct Args {
    /// Use an external PostgreSQL instance instead of the Docker-managed one.
    /// Connects to TEST_PUBKY_CONNECTION_STRING env var if set,
    /// otherwise defaults to postgres://postgres:postgres@localhost:5432/postgres
    #[arg(long)]
    external_postgres: bool,
}

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    #[allow(unused_variables)]
    let args = Args::parse();

    // Spin up ephemeral DHT + homeserver with minimal config
    #[allow(unused_mut)]
    let mut builder = EphemeralTestnet::builder();

    #[cfg(feature = "docker-postgres")]
    let builder = if !args.external_postgres {
        builder.with_docker_postgres()
    } else {
        builder
    };

    let testnet = builder.build().await?;
    let homeserver = testnet.homeserver_app();

    // Intantiate a Pubky SDK wrapper that uses this testnet's preconfigured client for transport
    let pubky = testnet.sdk()?;

    // Create a random signer and sign up
    let signer = pubky.signer(Keypair::random());
    signer.signup(&homeserver.public_key(), None).await?;
    let session = signer.signin(ClientId::new("testnet.example")?).await?;

    // Write a file
    session
        .storage()
        .put("/pub/my-cool-app/hello.txt", "hi")
        .await?;

    // Read it back
    let txt = session
        .storage()
        .get("/pub/my-cool-app/hello.txt")
        .await?
        .text()
        .await?;
    assert_eq!(txt, "hi");

    println!("Roundtrip succeeded: {txt}");
    Ok(())
}
```

<sub>Source: [`examples/rust/8-testnet/main.rs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/examples/rust/8-testnet/main.rs#L1-L60) (verbatim; unchanged since 0.18.0). Run on released 0.18.0 on both the Docker Postgres and `--external-postgres` paths: printed `Roundtrip succeeded: hi`; the Docker path left no container or volume behind. It starts its own `EphemeralTestnet`, so it needs no running testnet. It never calls `drop_test_databases()`, so each external-Postgres run **leaks one `pubky_test_{uuid}` database** (observed).</sub>

> **Upstream doc drift on the Postgres fallback:**
> - The `--external-postgres` doc comment above and the example's README say `postgres://postgres:postgres@…`. Still wrong on [main].
> - The docs.rs 0.18.0 `EphemeralTestnetBuilder` rustdoc says it falls back to an "in-memory" database. None exists (fixed on [main]).
>
> The real default is `postgres://localhost:5432/postgres`, **with no credentials**. If your Postgres needs a password, set `TEST_PUBKY_CONNECTION_STRING` or call `.postgres(..)`.

### API changes on main

Only relevant if you build against a `main` revision. Code written for **[0.18.0]** keeps working against the 0.18.0 crates; don't use the [main] column unless the project pins a git revision.

| [0.18.0] ([docs.rs](https://docs.rs/pubky-testnet/0.18.0/pubky_testnet/struct.StaticTestnet.html)) | [main] (unreleased) |
| :-- | :-- |
| `StaticTestnet::is_persistent() -> bool` | Removed |
| `Testnet::create_homeserver_app_with_mock(MockDataDir)` | Removed. Use `Testnet::create_homeserver_with(config: ConfigToml, keypair: Keypair) -> Result<&HomeserverApp>`: it forces the testnet's bootstrap nodes and relays plus in-memory storage, and uses a throwaway database on the testnet's Postgres server. |

`pubky_homeserver` internals also change on [main]: `MockDataDir`, the `DataDir` trait and the `start_with_*_data_dir` constructors are removed, `AppContext` gets new constructors, and `AppContextConversionError` is renamed `AppContextBuildError`. Read them from [`app_context.rs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-homeserver/src/app_context.rs) or the [`v0.18.0...ebc4e28` compare](https://github.com/pubky/pubky-homeserver/compare/v0.18.0...ebc4e284b6381f4f5ca062c410beaad661bed0f9) rather than coding against a snapshot here.

On [main], `default_test_config()` and `minimal_test_config()` set a placeholder `pkdns.dht_bootstrap_nodes` (`127.0.0.1:9`), so a test homeserver never reaches the public DHT or default relays. A testnet overwrites it with its own bootstrap nodes.

<sub>Source: [`pubky-testnet/src/testnet.rs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-testnet/src/testnet.rs#L77-L124) and [`config_toml.rs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-homeserver/src/data_directory/config_toml.rs#L288-L325). Read from source; not compiled for this reference.</sub>

## PostgreSQL is required

Every testnet needs a reachable **Postgres server**. For tests (`EphemeralTestnet`, `Testnet::create_homeserver*`) and the in-memory static testnet, the homeserver **always** creates a fresh `pubky_test_{uuid}` database on that server. `persist` differs: see [Database per mode](#database-per-mode).

Server resolution order:

| # | [0.18.0] | [main] (unreleased) |
| :-- | :-- | :-- |
| 1 | Explicit URL: builder `.postgres(..)`, Docker Postgres, or `database_url` in the config | Explicit server: builder `.postgres(..)` or Docker Postgres. **`database_url` in the config is not a source.** |
| 2 | `TEST_PUBKY_CONNECTION_STRING` env var | Same |
| 3 | `postgres://localhost:5432/postgres` (no credentials) | Same |

- **An invalid `TEST_PUBKY_CONNECTION_STRING` is an error, not a fallback.**
  - [0.18.0]: `Invalid TEST_PUBKY_CONNECTION_STRING: {raw}. Error: {e}`. It **echoes the raw value, including any password**: keep it out of shared CI logs.
  - [main]: `Invalid TEST_PUBKY_CONNECTION_STRING: <parse error>`. Value not echoed.
- **[main] rejects a custom `database_url` in ephemeral mode.** `None` and the built-in default (`postgres://localhost:5432/pubky_homeserver`) are accepted and ignored. Anything else fails with `AppContextBuildError::DatabaseResolution`: ``ephemeral mode does not read `general.database_url`; pass the Postgres server as `db_server` or set TEST_PUBKY_CONNECTION_STRING``. Hits `EphemeralTestnet::builder().config(cfg)`, `create_random_homeserver_with_config(Some(cfg))` and in-memory `pubky-testnet --homeserver-config file.toml`.
- **Portable on both versions:** in tests, leave `database_url` unset and name the server with `.postgres(..)` or `TEST_PUBKY_CONNECTION_STRING`.

> **Leaked databases:** dropping a testnet only *registers* its test DB for cleanup. It is deleted only by `#[pubky_testnet::test]`, or by calling `pubky_testnet::drop_test_databases().await` **after** the testnet is dropped. Otherwise `pubky_test_{uuid}` databases pile up. A failed drop is only printed (`pubky_test_utils: Failed to drop test database …`).

**(A) Your own Postgres:**

```bash
docker run --name pubky-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -p 127.0.0.1:5432:5432 \
  -d postgres:18

TEST_PUBKY_CONNECTION_STRING='postgres://postgres:postgres@localhost:5432/postgres' \
  cargo test -p my-crate
```

<sub>Source: [`pubky-testnet/README.md`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-testnet/README.md#L11-L17) (container) and [Postgres for tests](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-testnet/README.md#L86-L115) (test invocation). Valid on [0.18.0] and [main]. Run on 0.18.0 with a unique container name and host port `54329` (5432 was taken): tests passed and their DBs were dropped. **If a local Postgres already holds 5432, change the host port in both `-p` and the URL.** Replace `my-crate` with your crate.</sub>

**(B) Docker-managed Postgres (testcontainers):**
- Add `pubky-testnet = { version = "0.18", features = ["docker-postgres"] }` to dev-dependencies. **Docker must be running.**
- Containers are removed on drop, on SIGINT/SIGTERM (testcontainers watchdog), and, for the shared container, at normal process exit (an `atexit` hook runs `docker rm -f -v <id>`). **`kill -9` still leaves containers behind.**
- Each `.with_docker_postgres()` starts its **own** container, which is slow across a suite. Share one container instead; each testnet still gets its own isolated database inside it.

```rust
use pubky_testnet::EphemeralTestnet;
use pubky_testnet::docker_postgres::DockerPostgres;

#[tokio::test]
async fn test_one() {
    let pg = DockerPostgres::shared().await;
    let testnet = EphemeralTestnet::builder()
        .postgres(pg.connection_string().unwrap())
        .build()
        .await
        .unwrap();
    // ... test code
}
```

<sub>Source: [`pubky-testnet/README.md`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-testnet/README.md#L151-L179) (first test; unchanged since 0.18.0). Compiled and passed with `cargo test` on released 0.18.0 with Docker running; no containers or volumes left behind. `testnet` is an unused placeholder (one warning under `-D warnings`).</sub>

- The snippet above omits `#[pubky_testnet::test]`. **Add it**, or test DBs pile up inside the shared container for the whole run.
- `DockerPostgres::shared() -> &'static DockerPostgres` **panics if Docker isn't running** (`Failed to start shared Docker postgres. Is Docker running?`). To handle the error, use `DockerPostgres::start() -> anyhow::Result<Self>`.
- `connection_string() -> anyhow::Result<ConnectionString>`, of the form `postgres://postgres:postgres@host:port/postgres`.
- **Volume leak in 0.9.0–0.16.2 only:** removing the shared container at exit leaves its anonymous volumes behind (clean with `docker volume prune`). Fixed (`docker rm -f -v`, #710) in 0.17.1; upgrade.

## Standalone local testnet

`pubky-testnet` runs a `StaticTestnet` on fixed ports so clients in other processes can connect. Start it with the installed binary ([0.18.0]) or `cargo run -p pubky-testnet` from a checkout ([main] unless you checked out `v0.18.0`).

- **CLI:** `pubky-testnet [--homeserver-config <PATH>] [persist <data_dir>]`. `--homeserver-config` is a top-level flag: it must come **before** `persist` (the reverse order fails with `unexpected argument '--homeserver-config'`).
- **Readiness:** logs `Testnet running`, then the DHT bootstrap nodes, pkarr relay, HTTP relay, ICANN HTTP and Pubky HTTPS URLs, and admin URL (metrics URL **only if metrics are enabled**). **Wait for `Testnet running` before connecting.**

| Component | Port / value |
| :-- | :-- |
| DHT bootstrap | `6881` |
| Pkarr relay | `15411` |
| HTTP relay | `15412` |
| Homeserver ICANN HTTP | `6286` |
| Homeserver Pubky HTTPS | `6287` |
| Homeserver admin | `6288` (**forced on**) |
| Homeserver public key (z32) | `8pinxxgqs41n4aididenw5apqp1urfmzdztr8jt4abrkdn435ewo` |

> **Security:** the ICANN, Pubky, admin, HTTP-relay and pkarr-relay listeners all bind to **`0.0.0.0`**, and the HTTP relay allows all CORS origins. Admin is forced on at `6288` with default password **`admin`**. Don't run the static testnet on an untrusted or shared network; if you must, firewall these ports (at minimum `6288`).

The homeserver key comes from `Keypair::from_secret(&[0; 32])`: the same `8pinx…` key on every run, except when `EphemeralTestnetBuilder::keypair()` overrides it, `create_random_homeserver()` is used, or a `persist` data dir already has a `secret` file (that key is kept).

The display form is `pubky8pinx…`. Use the right string format per call; see [`concepts.md`: public-key string formats](concepts.md#public-key-string-formats).

### Database per mode

**In-memory mode (default, no `persist`).** Valid on [0.18.0] and [main]:

```bash
TEST_PUBKY_CONNECTION_STRING='postgres://postgres:postgres@localhost:5432/postgres' \
  cargo run -p pubky-testnet
```

<sub>Source: [`pubky-testnet/README.md`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-testnet/README.md#L40-L47). Run from a `pubky-homeserver` checkout; with an installed binary, replace `cargo run -p pubky-testnet` with `pubky-testnet`. Invocation parse-checked (`--help`) at `ebc4e28`, and the same binary was observed running in this mode (`Testnet running`); not started from this exact command because the fixed ports were in use. The credentials assume container (A).</sub>

- `TEST_PUBKY_CONNECTION_STRING` names the Postgres **server**. A `pubky_test_{uuid}` database is created on it at startup and dropped on Ctrl+C.
- Config: the `--homeserver-config` file deep-merged over `config.default.toml`, or `default_test_config()` without the flag. Fixed ports, DHT and admin overrides are applied on top either way.
- **With `--homeserver-config`**, the merge gives `signup_mode = "token_required"` unless your file overrides it (both versions). The database server differs:

| In-memory + `--homeserver-config` | [0.18.0] | [main] (unreleased) |
| :-- | :-- | :-- |
| Server used | The merged `database_url` (default `postgres://localhost:5432/pubky_homeserver`, no credentials), treated as an explicit URL | `TEST_PUBKY_CONNECTION_STRING`, or `localhost:5432` if unset |
| `TEST_PUBKY_CONNECTION_STRING` | **Silently ignored** | Used |
| Custom `database_url` in the file | Used as the server; the only way to pass credentials | **Rejected**: `Failed to run in-memory homeserver: …` |

So a config file with a custom `database_url` is version-specific: required for credentials on [0.18.0], rejected on [main].

**`persist <data_dir>`:**

- **First run:** creates `config.toml`, `secret` and `data/files/`. With no `secret` file it seeds the deterministic `8pinx…` keypair (log: `Seeded deterministic keypair (pubkey …) at …`). An existing `secret` is kept.
- **`--homeserver-config`** is copied to `<data_dir>/config.toml`. If that exists, it errors: `config.toml already exists at …` with hint `Remove --homeserver-config to use the existing config, or delete the file to replace it.`
- Fixed ports, DHT and admin overrides are applied on top of the on-disk config at every start.
- **Database:** connects **directly** to one database. No `pubky_test_{uuid}` database, and it does not create the database for you. Rows live in Postgres, not the data dir, so **deleting the data dir does not reset them**.
- **Shutdown:** nothing is cleaned up, on disk or in the database.

| `persist` database | [0.18.0] | [main] (unreleased) |
| :-- | :-- | :-- |
| Source | `database_url` from `<data_dir>/config.toml` merged over `config.default.toml`. Default: `postgres://localhost:5432/pubky_homeserver` (no credentials). | `PUBKY_TESTNET_DATABASE_URL` if set (read on every startup, **overrides** `database_url`); otherwise `database_url` as on 0.18.0. |
| `PUBKY_TESTNET_DATABASE_URL` | Does not exist; ignored | Used |
| `TEST_PUBKY_CONNECTION_STRING` | **Ignored.** The 0.18.0 README says it overrides the on-disk `database_url`; that is wrong. | **Ignored** |
| Diagnostics | Expect Postgres auth errors or a missing `pubky_homeserver` database (inferred from the code path, not an upstream statement). | Logs ``Using database `<name>` from PUBKY_TESTNET_DATABASE_URL`` (or `from database_url in config.toml`). **Warns**, without failing, when the database is the `postgres` maintenance DB. Bad env value: `Invalid PUBKY_TESTNET_DATABASE_URL: …` (value not echoed). |

- **Portable on both versions:** create a dedicated database, put its full URL (with credentials) in `[general] database_url` in `<data_dir>/config.toml` (or the file you seed with `--homeserver-config`), then run `pubky-testnet persist ./my-testnet-data`.
- **[main] only**, with the env var:

```bash
docker exec pubky-postgres createdb -U postgres pubky_testnet  # first run only
PUBKY_TESTNET_DATABASE_URL='postgres://postgres:postgres@localhost:5432/pubky_testnet' \
  cargo run -p pubky-testnet -- persist ./my-testnet-data

PUBKY_TESTNET_DATABASE_URL='postgres://postgres:postgres@localhost:5432/pubky_testnet' \
  cargo run -p pubky-testnet -- --homeserver-config my-config.toml persist ./my-testnet-data
```

<sub>Source: [`pubky-testnet/README.md`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-testnet/README.md#L21-L38) on `main`. **Unreleased.** At `ebc4e28`: `createdb` run against a Postgres 18 container (a second run fails with `already exists`, hence "first run only"); both invocations parse-checked with `--help`; env-over-config behaviour confirmed by upstream's `docker_postgres_persistent_testnet_connects_to_env_database` test. A persistent testnet was not started. The released 0.18.0 binary and Docker Hub image ignore `PUBKY_TESTNET_DATABASE_URL` and fall back to `database_url`. The second command seeds a custom config on the first run and errors if `config.toml` exists. `pubky-postgres` is container (A). Resolution logic: [`database_mode.rs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-homeserver/src/persistence/sql/database_mode.rs#L70-L143).</sub>

### Signup tokens

**Persistent and custom-config testnets require signup tokens**: `config.default.toml` sets `signup_mode = "token_required"`. Pass a token or set `signup_mode = "open"` in your config. Errors: `400 Token required` (no token), `401 Invalid token`, `401 Token already used`. Mint a token with `homeservercli` against the testnet admin endpoint (password `admin`, sent as `X-Admin-Password`):

```bash
PUBKY_HOMESERVER_ADMIN_PASSWORD=admin \
PUBKY_HOMESERVER_ADMIN_ENDPOINT=http://localhost:6288 \
  homeservercli signup-tokens generate
```

<sub>Derived from [`homeservercli/src/config.rs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/homeservercli/src/config.rs#L28-L39). Run verbatim against a local static testnet built from `main` at `ebc4e28` (workspace version 0.18.0), with `homeservercli` built from the same checkout (unchanged since v0.18.0, so the result carries over): it printed one token such as `1YZB-F2GS-YXC0`. A wrong password gives `Error: missing or invalid admin password`. `homeservercli` is **not on crates.io**: don't suggest `cargo install homeservercli`. Install from a `pubky-homeserver` checkout with `cargo install --path homeservercli`, or run `cargo run -p homeservercli -- …`. Pass password and endpoint as flags or env vars as shown; with no `config.toml` in its config dir (default `~/.pubky`) it errors `Missing admin password…`. Operator usage: [`operator-cli.md`](../../pubky-infra/references/operator-cli.md#homeservercli).</sub>

### `npm run testnet` and installing without a checkout

- **`npm run testnet`** in the JS SDK package (`pubky-sdk/bindings/js/pkg`) is literally `cargo run -p pubky-testnet`. **It is not a JS server.** It needs Rust 1.91+, a `pubky-homeserver` checkout and Postgres; run it from `pubky-sdk/bindings/js/pkg`. It runs whatever the checkout contains, so a `main` checkout has [main] database behaviour.
- **Without a checkout** (JS or mobile developers): `cargo install pubky-testnet --version 0.18.0`, then `pubky-testnet`. Still needs Rust 1.91+ and Postgres. [0.18.0] behaviour.

### Pointing clients at it

- **Defaults** connect to `localhost`: Rust `Pubky::testnet()` / `PubkyHttpClient::testnet()`, JS `Pubky.testnet()` / `Client.testnet()`.
- **Testnet on another host or in a container:** the ports above must be reachable from the client.
  - JS: `Pubky.testnet("docker-host")` (a hostname or IP, not a URL).
  - Rust: `testnet_with_host` exists **only on `PubkyHttpClientBuilder`**; there is no `Pubky::testnet_with_host`. Build a client, then wrap it:

    ```rust
    let client = PubkyHttpClient::builder().testnet_with_host("192.168.1.50").build()?;
    let pubky = Pubky::with_client(client);
    ```

    <sub>Authored for this file from [`core.rs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/pubky-sdk/src/client/core.rs#L112-L176) (`testnet_with_host(&mut self, host: &str)`, `build(&self)`); not compiled or run. Imports: `use pubky::{Pubky, PubkyHttpClient};`, in a fn returning `pubky::Result`.</sub>

  - It sets the pkarr bootstrap to `<host>:6881` (native only) and the relay to `http://<host>:15411`; on `wasm32` it also stores the host to rewrite URLs.

For facade construction and client options, see [`sdk-rust.md`: client setup](sdk-rust.md#client-setup) and [`sdk-js.md`](sdk-js.md).

### Docker image

Build a testnet image from the repo root:

```bash
docker build --build-arg BUILD_TARGET=testnet --build-arg BUILD_PROFILE=release -t pubky-testnet:release .
docker run --rm --network none pubky-testnet:release homeserver --help
```

<sub>Source: [`docs/TESTING.md`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/docs/TESTING.md#L163-L189). The full image was **not built here**; the build args were validated against the Dockerfile's own checks, and the second line ran against the published `synonymsoft/homeserver-testnet:v0.18.0` image (same Dockerfile). The binary inside is `homeserver`, not `pubky-testnet`. The image sets `CMD ["homeserver"]` with no `ENTRYPOINT`, so any arguments replace the command. It declares `EXPOSE 6287` only: publish the other ports yourself. An image built from a `main` checkout has [main] behaviour.</sub>

Release CI also publishes [`synonymsoft/homeserver-testnet`](https://hub.docker.com/r/synonymsoft/homeserver-testnet/tags) (tags `v0.18.0`, `v0.17.1`, `latest`, commit SHAs; amd64 and arm64), built with `BUILD_TARGET=testnet` on `v*` tags only. The newest is 0.18.0 with **[0.18.0] database behaviour** (ignores `PUBKY_TESTNET_DATABASE_URL`). Not documented upstream for app developers: pin a version tag and still provide Postgres.

### JS against the local testnet

JS examples: [`examples/javascript`](https://github.com/pubky/pubky-homeserver/tree/main/examples/javascript). Node 20+ (`.nvmrc` is `24`); the Vite examples (`2-auth-flow`, `5-browser-session-persistence`) need Node `^20.19.0 || >=22.12.0`.

1. Build the SDK: `cd pubky-sdk/bindings/js/pkg && npm install && npm run build`. `build` runs `cargo run --bin bundle_npm`, so it needs Rust. The examples depend on this local build (`file:../../pubky-sdk/bindings/js/pkg`), not the npm registry.
2. `cd examples/javascript && npm install`
3. From the repo root, `cargo run -p pubky-testnet`; wait for `Testnet running`.
4. Run **`node 6-check-testnet.mjs` first**. Expected: `Testnet is available, roundtrip succeeded.`

```js
import { Pubky, Keypair, PublicKey } from "@synonymdev/pubky";

const TESTNET_HOMESERVER =
  "8pinxxgqs41n4aididenw5apqp1urfmzdztr8jt4abrkdn435ewo";

// 1) Build Pubky SDK facade for local testnet host
const pubky = Pubky.testnet();

// 2) Make a random keypair, bind it to a signer and sign up on the given homeserver
const keypair = Keypair.random();
const signer = pubky.signer(keypair);
const homeserver = PublicKey.from(TESTNET_HOMESERVER);
await signer.signup(homeserver);

// 3) Sign in to create a grant-backed session for storage access
const session = await signer.signin("my-cool-app.example");

// 4) Write then read a file under /pub/<your.app>/
const path = "/pub/my-cool-app/hello.txt";
await session.storage.putText(path, "hi");

const roundtrip = await session.storage.getText(path);
await session.signout();
```

<sub>Adapted from [`examples/javascript/6-check-testnet.mjs`](https://github.com/pubky/pubky-homeserver/blob/ebc4e284b6381f4f5ca062c410beaad661bed0f9/examples/javascript/6-check-testnet.mjs#L1-L51) (unchanged since 0.18.0): `try/catch` body unwrapped, `TESTNET_HOMESERVER` inlined from `_testnet.mjs`. Type-checked (`tsc --noEmit`, strict) and run end to end with `@synonymdev/pubky` 0.18.0 on Node 24 against a local in-memory static testnet built from `main` at `ebc4e28`; `roundtrip` was `"hi"` on three runs. Needs open signup (the default in-memory mode).</sub>

**JS signatures that break older code** (`@synonymdev/pubky` 0.18.0 `pubky.d.ts`):

- `signer.signup(homeserver: PublicKey, signup_token?: string | null): Promise<void>`. Token optional; it **returns no session**, so call `signin(clientId)` next.
- `signer.signin(client_id: string): Promise<Session>` takes a client ID.
- `Pubky.testnet(host?: string | null): Pubky`.
- `PublicKey.from(...)` also accepts the display form `pubky8pinx…`. The CI-verified [knowledge-base snippet](https://github.com/pubky/pubky-knowledge-base-v2/blob/9b6ee9de312d4c47efc350af37a95195964817e4/snippets/js/src/developer-guide.ts#L16-L36) (pinned to 0.18.0) passes the display form with `signup(homeserver, null)`, then calls `signin("myapp.example")`.
- **Signup token failures:** 400 `Token required`, 401 `Invalid token` / `Token already used`. To branch on them, follow [`auth.md`: signup tokens](auth.md#signup-tokens) and [`sdk-js.md`: error handling](sdk-js.md#error-handling).
- **pubky-ai-kit's "Testing Strategies" is stale.** It does `const session = await signer.signup(homeserver, null)` and asserts on the return value, which is `void`, and uses a placeholder homeserver key. Rewrite as signup, then `signin(clientId)`, against `8pinx…`. Its `Pubky.testnet()` and `session.storage.putJson/getJson/delete` calls are still current.

**Troubleshooting:**

| Symptom | Cause |
| :-- | :-- |
| `ECONNREFUSED` | Testnet not running or still starting. |
| `PkarrError: No HTTPS endpoints found` | Testnet not ready, or the key isn't published/resolvable yet. Run `6-check-testnet` first. |
| `401` on storage | No valid session (e.g. a write after `signout()`) or the wrong user. On 0.18.0 that write throws `CredentialRefreshError` (`statusCode` 401), observed. |
| `403` | Path outside `/pub/` and `/priv/` (`/priv` is alpha; see [Writing correct tests](#writing-correct-tests)), another user's path, or no capability covers it. |
| Signup 400 `Token required` | `persist` or `--homeserver-config` testnet (`token_required`) and no token passed. |
| Signup 401 `Invalid token` / `Token already used` | Token wrong or already consumed. |
| Startup error contains `` ephemeral mode does not read `general.database_url` `` | [main] only: your `--homeserver-config` file or test config sets a custom `database_url`. Remove it; use `TEST_PUBKY_CONNECTION_STRING` or `.postgres(..)`. |
| `persist` ignores `PUBKY_TESTNET_DATABASE_URL` | You are on the released 0.18.0 binary or image. Set `database_url` in `<data_dir>/config.toml`. |

Don't use `3-storage.mjs` (an addressed public read) as your first smoke test: PKDNS publication can lag.

## Scripting app-dev flows

> **`pubky-cli` is deprecated and its GitHub repo is archived** (README: development moved to `homeservercli`). The only crates.io release is `0.1.0-rc.1` (2025-10-23), pinning `pubky 0.6.0-rc.6`, far behind 0.18. **Don't recommend it for app-dev scripting.** `homeservercli` does **not** replace it: it is admin-only, with no user signup, put or get. Legacy operator notes: [`operator-cli.md`: pubky-cli (legacy)](../../pubky-infra/references/operator-cli.md#pubky-cli-legacy-archived).

To script app flows against a running standalone testnet, use the upstream example programs; they track the current SDK. Pass `--testnet` to target the local testnet.

- **JS** (`examples/javascript`): `1-signup`, `2-authenticator`, `3-storage`, `4-request`, `8-session-management`, for example `node 1-signup.mjs --testnet`. `1-signup` accepts `--signup-code <code>`. Default recovery file: `../sample_recovery.key` (empty passphrase).
- **Rust** (`examples/rust`): bins `signup`, `authenticator`, `auth_client`, `storage`, `request`, `events_stream`, `sessions`, `logging`, `testnet`, `keygen`, for example `cargo run --bin signup -- --testnet`. `signup` accepts `--signup-code`.
  - The default `examples/sample_recovery.key` (empty passphrase, used by examples 1, 2, 3 and 6) is **testnet only**: without `--testnet` those examples panic and require `--recovery-file`.
  - `logging` and `testnet` start their own `EphemeralTestnet` and need no running testnet.

Exact arguments: [Rust examples README](https://github.com/pubky/pubky-homeserver/blob/main/examples/rust/README.md), [JS examples README](https://github.com/pubky/pubky-homeserver/blob/main/examples/javascript/README.md). For anything more involved, write a short SDK program; see [`sdk-js.md`](sdk-js.md) or [`sdk-rust.md`](sdk-rust.md).

## Writing correct tests

- **Storage paths:** write under `/pub/<your.app>/`. The `/pub` layout is **not stabilized** (pre-1.0). Paths outside `/pub/` and `/priv/` return `403`. See [`concepts.md`: storage roots and access](concepts.md#storage-roots-and-access).
- **`/priv` is ALPHA (v0.10.0+), not for production.** Access-controlled but *not* encrypted: the operator can read it. Test it only with that caveat stated. See [`shipped-vs-planned.md`](shipped-vs-planned.md).
- **Don't test planned features** (encrypted/guarded data as a general primitive, homeserver mirroring, backup restore, cloud backup, two-way sync). See [`shipped-vs-planned.md`](shipped-vs-planned.md).
- **Don't test [main]-only behaviour** (`PUBKY_TESTNET_DATABASE_URL`, `create_homeserver_with`, `AppContextBuildError`) unless the project pins a `main` revision. See [Released vs main](#released-vs-main).
- **Contributors to `pubky-homeserver` itself** (not app developers): see [`docs/TESTING.md`](https://github.com/pubky/pubky-homeserver/blob/main/docs/TESTING.md) for the workspace, `e2e`, `docker-postgres` and storage-backend (`cargo nextest`, ignored GCS) test commands.

## Full self-hosted stack

For a real, persistent deployment instead of a throwaway testnet, use the **`pubky-infra`** skill:

- [`local-stack.md`](../../pubky-infra/references/local-stack.md): local compose stack.
- [`homeserver.md`](../../pubky-infra/references/homeserver.md): real homeserver config and the admin API.
- [`signup-gating.md`](../../pubky-infra/references/signup-gating.md): signup tokens and invite gating.
- [`operator-cli.md`](../../pubky-infra/references/operator-cli.md): `homeservercli` (default) and legacy `pubky-cli`.
- [`dns-and-relays.md`](../../pubky-infra/references/dns-and-relays.md), [`http-relay.md`](../../pubky-infra/references/http-relay.md), [`nexus-operations.md`](../../pubky-infra/references/nexus-operations.md): relays and Nexus.
